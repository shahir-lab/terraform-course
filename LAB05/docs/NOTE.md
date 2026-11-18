# Lab 05 — Virtual Network and Subnet Carving with `cidrsubnet`

## What this lab builds

The full `main.tf`, in order:

```hcl
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.application_name}-${var.environment_name}"
  location = var.primary_location
}

resource "azurerm_virtual_network" "main" {
  name                = "vnet-${var.application_name}-${var.environment_name}"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  address_space       = [var.base_address_space]
}

locals {
  alpha_address_space   = cidrsubnet(var.base_address_space, 2, 0)
  bravo_address_space   = cidrsubnet(var.base_address_space, 2, 1)
  charlie_address_space = cidrsubnet(var.base_address_space, 2, 2)
  delta_address_space   = cidrsubnet(var.base_address_space, 2, 3)
}

resource "azurerm_subnet" "alpha" {
  name                 = "snet-alpha"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [local.alpha_address_space]
}
# ...same shape for bravo, charlie, delta
```

- Same resource group pattern as every prior lab: name built from `application_name`/`environment_name`.
- `base_address_space = "10.39.0.0/22"` (from `terraform.tfvars`) is the VNet's single CIDR block, then split into four equal subnets.

## What I Learned

This lab is about carving one IP address range into smaller, non-overlapping pieces instead of hand-typing four separate CIDR blocks. `cidrsubnet()` does that math for me, and an `azurerm_virtual_network` is really just a reserved IP range — the actual usable network segments come from the `azurerm_subnet` resources inside it.

## Key Concepts

- `azurerm_virtual_network.address_space` takes a **list** of CIDR blocks — here just one (`var.base_address_space`), but a VNet can have multiple disjoint ranges.
- `cidrsubnet(prefix, newbits, netnum)` takes a base CIDR and carves out one subnet of it:
  - `newbits` = how many extra bits to borrow for subnetting (`2` here means split into `2^2 = 4` equal pieces).
  - `netnum` = which of those pieces to return (0-indexed).
  - With `base_address_space = "10.39.0.0/22"` and `newbits = 2`, each piece becomes a `/24`: `netnum 0` → `10.39.0.0/24`, `netnum 1` → `10.39.1.0/24`, `netnum 2` → `10.39.2.0/24`, `netnum 3` → `10.39.3.0/24`.
- The four `locals` values are computed once and referenced by each `azurerm_subnet`, rather than repeating the `cidrsubnet(...)` call inline — keeps the four subnet resources easy to scan and keeps the subnetting math in one place.
- Each `azurerm_subnet` needs both `resource_group_name` and `virtual_network_name` — a subnet always belongs to exactly one VNet, and that relationship is expressed by name reference, not by nesting the subnet inside the VNet resource block.
- `address_prefixes` on a subnet is also a list, even though this lab only ever gives it one CIDR per subnet.

## Important Notes

- `cidrsubnet` does pure math on the CIDR string — it doesn't check Azure, doesn't know what's already deployed, and won't warn about overlaps with some *other* VNet's range. Overlap-safety only comes from choosing `base_address_space` carefully up front.
- Changing `newbits` changes how many pieces the range splits into, not the size of the original block. `newbits = 2` always yields exactly 4 subnets of equal size from whatever block is passed in — a `/22` splits into four `/24`s, but a `/16` with the same `newbits = 2` would split into four `/18`s instead.
- Azure reserves 5 IP addresses per subnet (network address, broadcast, gateway, and two DNS endpoints), so the usable host count per subnet is always a bit less than the raw CIDR math suggests — not visible from the Terraform code itself, just an Azure platform behavior worth remembering.
- The four subnet names (`alpha`/`bravo`/`charlie`/`delta`) are just resource labels for this lab — they don't need to mean anything functionally; a real design would name subnets after their purpose (e.g. `snet-web`, `snet-data`).

## Example

```hcl
# 10.39.0.0/22 split into four /24s
cidrsubnet("10.39.0.0/22", 2, 0) # -> 10.39.0.0/24
cidrsubnet("10.39.0.0/22", 2, 1) # -> 10.39.1.0/24
cidrsubnet("10.39.0.0/22", 2, 2) # -> 10.39.2.0/24
cidrsubnet("10.39.0.0/22", 2, 3) # -> 10.39.3.0/24
```

## Restricting SSH with a `http` Data Source and an NSG

Added an `azurerm_network_security_group` with one inbound rule that allows SSH (port 22) only from *my* current public IP, then associated it with the `alpha` subnet.

```hcl
data "http" "my_ip" {
  url = "https://ifconfig.me/ip"
}

resource "azurerm_network_security_group" "remote_access" {
  name                = "nsg-${var.application_name}-${var.environment_name}-remote-access"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  security_rule {
    name                       = "ssh"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = chomp(data.http.my_ip.body)
    destination_address_prefix = "*"
  }
}

resource "azurerm_subnet_network_security_group_association" "alpha_remote_access" {
  subnet_id                 = azurerm_subnet.alpha.id
  network_security_group_id = azurerm_network_security_group.remote_access.id
}
```

### What I Learned

The `http` provider's `data "http"` block lets Terraform call out to a plain HTTP endpoint at plan/apply time and use the response inside my config — here, hitting `ifconfig.me/ip` to discover my own public IP so the NSG rule can be scoped to just me instead of `0.0.0.0/0`.

### Key Concepts

- `data "http" "my_ip"` sends a GET to `url` and exposes the response body as `data.http.my_ip.body` (a string) — this is a *data source* for an arbitrary external HTTP call, not an Azure resource.
- `chomp()` strips the trailing newline that `ifconfig.me` returns, since `source_address_prefix` expects a clean IP string.
- An NSG (`azurerm_network_security_group`) is a separate Azure resource, not a property of the VNet or subnet. `security_rule` blocks nested inside it define the actual allow/deny rules (here: Inbound, TCP, port 22, from my IP only).
- The NSG only takes effect on a subnet once explicitly linked via `azurerm_subnet_network_security_group_association` — creating the NSG alone does nothing until it's associated.

### Important Notes

- `data.http.my_ip.body` is only re-read on `terraform plan`/`apply` — if my public IP changes between applies, the NSG rule becomes stale until the next apply re-evaluates the data source.
- Scoping `source_address_prefix` to a single IP (vs. `*`/`0.0.0.0/0`) is a basic least-privilege practice for any inbound management rule like SSH/RDP.
- Noticed `versions.tf`'s `required_providers` block doesn't list the `http` provider even though `main.tf` uses it — Terraform still resolves it (and it shows up in `.terraform.lock.hcl`), but leaving it undeclared means no explicit version constraint is pinned for it, unlike `azurerm` and `random`. Worth adding an entry for `http` there for consistency.

## Remote backend and the `.debug-dev.sh` script

Same setup as [Lab 03](../../LAB03/docs/NOTE.md)/[Lab 04](../../LAB04/docs/NOTE.md): `versions.tf` declares an empty `backend "azurerm" {}`, and `.debug-dev.sh` fills it in at `terraform init` time with `-backend-config` flags, then runs Terraform and tears down the local `.terraform` cache. `application_name` and `environment_name` are supplied by the script (`TF_VAR_application_name`, `TF_VAR_environment_name`) rather than `.tfvars`, which is why `env/dev.tfvars` is empty here — only `primary_location` and `base_address_space` come from the committed `terraform.tfvars`.

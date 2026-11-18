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

## Remote backend and the `.debug-dev.sh` script

Same setup as [Lab 03](../../LAB03/docs/NOTE.md)/[Lab 04](../../LAB04/docs/NOTE.md): `versions.tf` declares an empty `backend "azurerm" {}`, and `.debug-dev.sh` fills it in at `terraform init` time with `-backend-config` flags, then runs Terraform and tears down the local `.terraform` cache. `application_name` and `environment_name` are supplied by the script (`TF_VAR_application_name`, `TF_VAR_environment_name`) rather than `.tfvars`, which is why `env/dev.tfvars` is empty here — only `primary_location` and `base_address_space` come from the committed `terraform.tfvars`.

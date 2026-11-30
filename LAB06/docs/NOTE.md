# Lab 06 — Linux VM, Generated SSH Key, and Cross-Lab Data Sources

## What this lab builds

The full `main.tf`, in order:

```hcl
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.application_name}-${var.environment_name}"
  location = var.primary_location
}

resource "azurerm_public_ip" "vm1" {
  name                = "pip-${var.application_name}-${var.environment_name}-vm1"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  allocation_method   = "Static"
}

data "azurerm_subnet" "alpha" {
  name                 = "snet-alpha"
  virtual_network_name = "vnet-network-dev"
  resource_group_name  = "rg-network-dev"
}

resource "azurerm_network_interface" "vm1" {
  # ... ip_configuration references data.azurerm_subnet.alpha.id and azurerm_public_ip.vm1.id
}

resource "tls_private_key" "vm1" {
  algorithm = "RSA"
  rsa_bits  = 4096
}

resource "azurerm_linux_virtual_machine" "vm1" {
  # ... admin_ssh_key.public_key = tls_private_key.vm1.public_key_openssh
}
```

## What I Learned

This lab builds my first compute resource — a Linux VM — and plugs it into the network from Lab 05 using a `data` source instead of hard-coding IDs or chaining Terraform state between configs. It also introduces generating an SSH key pair *inside* Terraform rather than supplying one of my own.

## Key Concepts

- `data "azurerm_subnet" "alpha"` looks up an existing subnet by name/VNet/resource group. This is a different cross-lab pattern than `terraform_remote_state`: instead of reading another config's *state file*, it just asks Azure directly for a resource that happens to already exist. Looser coupling — this lab doesn't need to know anything about how Lab 05 provisioned that subnet, only its name and the VNet/RG it lives in.
- `tls_private_key` generates an RSA key pair and stores it as a resource — its public half (`public_key_openssh`) is fed straight into `azurerm_linux_virtual_machine.admin_ssh_key.public_key`, so the VM is provisioned with a key Terraform itself created, no pre-existing key file needed.
- `azurerm_network_interface` ties together the subnet (via `subnet_id`) and the public IP (via `public_ip_address_id`) — the NIC is the thing that actually attaches both to the VM.
- `azurerm_public_ip` with `allocation_method = "Static"` reserves a fixed public IP rather than one that can change on restart.

## Important Notes

- **The private key only lives in Terraform state.** `tls_private_key.vm1.private_key_pem` is never written to an output, so right now there's no way to actually retrieve it and SSH into the VM — it exists in state but isn't exposed anywhere. `outputs.tf` is empty. To actually use this VM, I'd need to add a `sensitive = true` output for the private key (or switch to an existing public key I control).
- Because the private key is Terraform-managed, it's sitting in the remote state file in plain form (`tls_private_key` resources are not encrypted by Terraform itself) — another reminder that state needs to be treated as sensitive data, not just a syncing mechanism.
- This VM's subnet (`snet-alpha` in Lab 05's network) already has an NSG associated with it from Lab 05 that restricts inbound SSH to my own public IP. I didn't have to do anything in this lab to get that protection — it comes "for free" by attaching to that existing subnet. If I pointed this VM at a different subnet without an NSG, it would have no inbound restriction at all.
- `versions.tf` declares `azurerm` and `random` in `required_providers`, but `random` isn't actually used anywhere in `main.tf` (looks like it was carried over from the Lab 05 template), and `tls` *is* used but isn't declared at all — same gotcha I noted in Lab 05 with the `http` provider: Terraform still resolves and locks it (visible in `.terraform.lock.hcl`), but there's no explicit version constraint pinning it.

## Remote backend and the `.debug-dev.sh` script

Same setup as [Lab 03](../../LAB03/docs/NOTE.md)/[Lab 04](../../LAB04/docs/NOTE.md)/[Lab 05](../../LAB05/docs/NOTE.md): `versions.tf` declares an empty `backend "azurerm" {}`, and `.debug-dev.sh` fills it in at `terraform init` time with `-backend-config` flags using `TF_VAR_application_name="linuxvm"` / `TF_VAR_environment_name="dev"`, then runs Terraform and tears down the local `.terraform` cache. Only `primary_location` comes from the committed `terraform.tfvars` here.

# Terraform & HashiCorp Vault Quick Reference (Azure)

Infrastructure as Code (IaC) for Azure (`azurerm`) with Terraform and secrets/KMS/PKI management with HashiCorp Vault.

---

## 1. Core Terraform CLI Commands

```bash
terraform version
terraform fmt -recursive                          # format .tf files
terraform init                                    # download providers/modules & init backend
terraform validate                                # validate syntax & config
terraform plan -out=tfplan                        # preview execution plan
terraform apply tfplan                            # apply planned changes
terraform apply -replace="azurerm_linux_virtual_machine.web"  # force recreate (replaces deprecated taint)
terraform destroy                                 # destroy managed infra

# State & Workspaces
terraform state list
terraform state show azurerm_resource_group.main
terraform state rm azurerm_resource_group.main    # untrack without destroying
terraform import azurerm_resource_group.main /subscriptions/<sub-id>/resourceGroups/my-rg
terraform output
terraform graph | dot -Tpng > graph.png
terraform workspace new dev
terraform workspace list
terraform workspace select dev
```

---

## 2. Providers, Multi-Subscription Aliases & Remote Backend

### Remote State Backend (Azure Blob Storage with Native Blob Leases)

```hcl
terraform {
  required_version = "~> 1.9.0"

  backend "azurerm" {
    resource_group_name  = "tfstate-rg"
    storage_account_name = "mytfstateacct01"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
    use_azuread_auth     = true
  }

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

### Multi-Subscription / Multi-Region Aliases

```hcl
provider "azurerm" {
  alias           = "sub_prod"
  subscription_id = "11111111-1111-1111-1111-111111111111"
  features {}
}

resource "azurerm_resource_group" "eu" {
  provider = azurerm.sub_prod
  name     = "rg-prod-westeurope"
  location = "West Europe"
}
```

---

## 3. Data Sources, Locals, Conditionals & Loops

### Data Sources & Cross-Referencing

```hcl
data "azurerm_client_config" "current" {}

data "azurerm_resource_group" "shared" {
  name = "rg-shared-network"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-app"
  location            = data.azurerm_resource_group.shared.location
  resource_group_name = data.azurerm_resource_group.shared.name
  address_space       = ["10.10.0.0/16"]
  tags                = local.common_tags
}

output "tenant_id" {
  value = data.azurerm_client_config.current.tenant_id
}
```

### `locals` & Conditional Expressions

```hcl
locals {
  common_tags = {
    Service = "forum"
    Owner   = "platform-team"
  }
}

# Conditional resource creation using count
resource "azurerm_mssql_server" "example" {
  count                        = var.create_db ? 1 : 0
  name                         = "my-sql-srv-01"
  resource_group_name          = azurerm_resource_group.main.name
  location                     = azurerm_resource_group.main.location
  version                      = "12.0"
  administrator_login          = "sqladmin"
  administrator_login_password = var.sql_password
}
```

### `for_each` & `dynamic` Blocks

```hcl
resource "azurerm_resource_group" "envs" {
  for_each = {
    dev  = "East US"
    prod = "West US 2"
  }
  name     = "rg-${each.key}"
  location = each.value
}

resource "azurerm_network_security_group" "web_sg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  dynamic "security_rule" {
    for_each = var.allowed_ports
    content {
      name                       = "Allow-${security_rule.value}"
      priority                   = 100 + security_rule.key
      direction                  = "Inbound"
      access                     = "Allow"
      protocol                   = "Tcp"
      source_port_range          = "*"
      destination_port_range     = tostring(security_rule.value)
      source_address_prefix      = "*"
      destination_address_prefix = "*"
    }
  }
}
```

---

## 4. `lifecycle` Meta-Arguments, Modules, `import` & `moved`

```hcl
resource "azurerm_linux_virtual_machine" "app" {
  name                = "vm-app"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  size                = "Standard_B2s"
  admin_username      = "azureuser"
  network_interface_ids = [azurerm_network_interface.nic.id]

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = false
    ignore_changes        = [tags]
    replace_triggered_by  = [terraform_data.trigger]
  }
}

# Declarative import (Terraform 1.5+) and refactor move block
import {
  to = azurerm_resource_group.imported
  id = "/subscriptions/<sub-id>/resourceGroups/existing-rg"
}

moved {
  from = azurerm_virtual_network.old_name
  to   = module.network.azurerm_virtual_network.new_name
}
```

---

## 5. Provisioners (`local-exec` & `remote-exec`)

Use only as a last resort (prefer `custom_data` / cloud-init / Ansible).

```hcl
resource "azurerm_linux_virtual_machine" "example" {
  # ...
  provisioner "local-exec" {
    command = "echo ${self.public_ip_address} >> inventory.txt"
  }

  connection {
    type        = "ssh"
    user        = "azureuser"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip_address
  }

  provisioner "remote-exec" {
    inline = ["sudo apt-get update", "sudo apt-get install -y nginx"]
  }
}
```

---

## 6. HashiCorp Vault Setup & Operations

### Install, Initialize & Unseal

```bash
curl -O https://releases.hashicorp.com/vault/1.17.0/vault_1.17.0_linux_amd64.zip
unzip vault_1.17.0_linux_amd64.zip && sudo mv vault /usr/local/bin/
vault --version

# Start server with config (use `vault server -dev` only for local dev)
vault server -config=/etc/vault.d/config.hcl
export VAULT_ADDR='http://127.0.0.1:8200'

vault operator init
vault operator unseal <unseal-key-1>
vault operator unseal <unseal-key-2>
vault operator unseal <unseal-key-3>
```

Minimal `/etc/vault.d/config.hcl`:

```hcl
storage "raft" {
  path    = "/opt/vault/data"
  node_id = "node1"
}
listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = 1
}
ui = true
```

### KV Secrets, Transit (KMS), & PKI

```bash
# KV Secrets Engine
vault secrets enable -path=secret kv-v2
vault kv put secret/mysecret key1="value1" key2="value2"
vault kv get secret/mysecret
vault kv delete secret/mysecret

# Transit (Encryption as a Service)
vault secrets enable transit
vault write -f transit/keys/my-key
vault write transit/encrypt/my-key plaintext=$(base64 <<< "my secret data")
vault write transit/decrypt/my-key ciphertext="vault:v1:..."
vault write -f transit/keys/my-key/rotate

# PKI Certificates
vault secrets enable pki
vault secrets tune -max-lease-ttl=8760h pki
vault write pki/root/generate/internal common_name="example.com" ttl=8760h
vault write pki/config/urls issuing_certificates="http://127.0.0.1:8200/v1/pki/ca" \
  crl_distribution_points="http://127.0.0.1:8200/v1/pki/crl"
vault write pki/roles/example-dot-com allowed_domains="example.com" allow_subdomains=true max_ttl="72h"
vault write pki/issue/example-dot-com common_name="test.example.com"
```

### Vault Policies & Terraform Integration

```hcl
# terraform-policy.hcl
path "secret/data/myapp/*" { capabilities = ["read", "list"] }
path "azure/creds/*"        { capabilities = ["read"] }
```

```bash
vault policy write terraform-policy terraform-policy.hcl
```

```hcl
provider "vault" {
  address = "https://vault.example.com"
}

resource "vault_policy" "db_read" {
  name   = "db-read-policy"
  policy = file("terraform-policy.hcl")
}

data "vault_kv_secret_v2" "db_password" {
  mount = "secret"
  name  = "db_password"
}

output "db_password" {
  value     = data.vault_kv_secret_v2.db_password.data["password"]
  sensitive = true
}
```

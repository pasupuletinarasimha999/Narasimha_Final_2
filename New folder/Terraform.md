# Terraform & HashiCorp Vault Quick Reference

Infrastructure as Code (IaC) with Terraform and secrets/KMS/PKI management with HashiCorp Vault.

---

## 1. Core Terraform CLI Commands

```bash
terraform version
terraform fmt -recursive                 # format .tf files
terraform init                           # download providers/modules & init backend
terraform validate                       # validate syntax & config
terraform plan -out=tfplan               # preview execution plan
terraform apply tfplan                   # apply planned changes
terraform apply -replace="aws_instance.web"  # force recreate (replaces deprecated taint)
terraform destroy                        # destroy managed infra

# State & Workspaces
terraform state list
terraform state show aws_instance.web
terraform state rm aws_instance.web      # untrack without destroying
terraform import aws_instance.web i-abcd1234
terraform output
terraform graph | dot -Tpng > graph.png
terraform workspace new dev
terraform workspace list
terraform workspace select dev
```

---

## 2. Providers, Multi-Region Aliases & Remote Backend

### Remote State Backend (S3 + Locking)

```hcl
terraform {
  required_version = "~> 1.9.0"

  backend "s3" {
    bucket         = "my-tf-state-bucket"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

### Multi-Region / Cross-Account Aliases

```hcl
provider "aws" {
  alias  = "acc1"
  region = "eu-central-1"
  assume_role {
    role_arn = "arn:aws:iam::111111111111:role/DeployRole"
  }
}

resource "aws_instance" "eu" {
  provider      = aws.acc1
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
}
```

---

## 3. Data Sources, Locals, Conditionals & Loops

### Data Sources & Cross-Referencing

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
  tags          = local.common_tags
}

output "azs" {
  value = [for az in data.aws_availability_zones.available.names : az]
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
resource "aws_db_instance" "example" {
  count          = var.create_db ? 1 : 0
  engine         = "mysql"
  instance_class = "db.t3.micro"
}
```

### `for_each` & `dynamic` Blocks

```hcl
resource "aws_iam_user" "users" {
  for_each = toset(["alice", "bob"])
  name     = each.key
}

resource "aws_security_group" "web_sg" {
  name = "web-sg"
  dynamic "ingress" {
    for_each = var.ingress_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

---

## 4. `lifecycle` Meta-Arguments, Modules, `import` & `moved`

```hcl
resource "aws_instance" "app" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = false
    ignore_changes        = [tags]
    replace_triggered_by  = [terraform_data.trigger]
  }
}

# Declarative import (Terraform 1.5+) and refactor move block
import {
  to = aws_instance.imported
  id = "i-abcd1234"
}

moved {
  from = aws_instance.old_name
  to   = module.compute.aws_instance.new_name
}
```

---

## 5. Provisioners (`local-exec` & `remote-exec`)

Use only as a last resort (prefer cloud-init / Ansible / user_data).

```hcl
resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo ${self.public_ip} >> inventory.txt"
  }

  connection {
    type        = "ssh"
    user        = "ubuntu"
    private_key = file("~/.ssh/id_rsa")
    host        = self.public_ip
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
path "aws/creds/*"          { capabilities = ["read"] }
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

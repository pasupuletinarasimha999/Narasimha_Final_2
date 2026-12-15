## Storage Account

```hcl
resource "azurerm_storage_account" "sa" {
  name                     = ""
  resource_group_name      = ""
  location                 = ""
  account_tier             = "Standard"
  account_replication_type = "LRS"
  account_kind             = "StorageV2"
  access_tier              = "Hot"

  public_network_access_enabled = false
  min_tls_version               = "TLS1_2"
}
```

## SQL Database

```hcl
resource "azurerm_mssql_server" "sql" {
  name                          = ""
  resource_group_name           = ""
  location                      = ""
  version                       = "12.0"
  administrator_login           = var.sql_username
  administrator_login_password  = var.sql_password
  public_network_access_enabled = false
}

resource "azurerm_mssql_database" "db" {
  name        = ""
  server_id   = azurerm_mssql_server.sql.id
  sku_name    = "S0"
  max_size_gb = 10
}
```

## Virtual Machine (Linux)

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  name                = ""
  resource_group_name = ""
  location            = ""
  size                = "Standard_B2s"
  admin_username      = "azureuser"
  network_interface_ids = [azurerm_network_interface.nic.id]

  admin_ssh_key {
    username   = "azureuser"
    public_key = var.ssh_public_key
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts-gen2"
    version   = "latest"
  }

  identity {
    type = "SystemAssigned"
  }
}
```

## App Service (Linux)

```hcl
resource "azurerm_service_plan" "plan" {
  name                = ""
  resource_group_name = ""
  location            = ""
  os_type             = "Linux"
  sku_name            = "P1v3"
}

resource "azurerm_linux_web_app" "app" {
  name                = ""
  resource_group_name = ""
  location            = ""
  service_plan_id     = azurerm_service_plan.plan.id
  https_only          = true

  site_config {
    application_stack {
      node_version = "22-lts"
    }
  }

  app_settings = {}

  identity {
    type = "SystemAssigned"
  }
}
```

## Custom Role

```hcl
resource "azurerm_role_definition" "custom" {
  name        = ""
  scope       = var.scope_id
  description = ""

  permissions {
    actions          = ["Microsoft.Compute/virtualMachines/read"]
    not_actions      = []
    data_actions     = []
    not_data_actions = []
  }

  assignable_scopes = [var.scope_id]
}
```

## AKS

```hcl
resource "azurerm_kubernetes_cluster" "aks" {
  name                = ""
  resource_group_name = ""
  location            = ""
  dns_prefix          = ""

  default_node_pool {
    name           = "system"
    vm_size        = "Standard_D4s_v5"
    node_count     = 2
    vnet_subnet_id = azurerm_subnet.aks.id
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin      = "azure"
    network_plugin_mode = "overlay"
    load_balancer_sku   = "standard"
  }
}
```

## Application Gateway

```hcl
resource "azurerm_application_gateway" "agw" {
  name                = ""
  resource_group_name = ""
  location            = ""

  sku {
    name     = "Standard_v2"
    tier     = "Standard_v2"
    capacity = 2
  }

  gateway_ip_configuration {
    name      = "gateway-ip"
    subnet_id = azurerm_subnet.agw.id
  }

  frontend_ip_configuration {
    name                 = "frontend-ip"
    public_ip_address_id = azurerm_public_ip.agw.id
  }

  frontend_port {
    name = "http-port"
    port = 80
  }

  http_listener {
    name                           = "listener"
    frontend_ip_configuration_name = "frontend-ip"
    frontend_port_name             = "http-port"
    protocol                       = "Http"
  }

  request_routing_rule {
    name                       = "rule"
    rule_type                  = "Basic"
    priority                   = 100
    http_listener_name         = "listener"
    backend_address_pool_name  = "backend-pool"
    backend_http_settings_name = "backend-settings"
  }

  backend_address_pool {
    name         = "backend-pool"
    ip_addresses = ["10.0.2.4"]
  }

  backend_http_settings {
    name                  = "backend-settings"
    cookie_based_affinity = "Disabled"
    port                  = 80
    protocol              = "Http"
    request_timeout       = 30
    probe_name            = "health-probe"
  }

  probe {
    name                = "health-probe"
    protocol            = "Http"
    host                = "127.0.0.1"
    path                = "/health"
    interval            = 30
    timeout             = 30
    unhealthy_threshold = 3
  }
}
```

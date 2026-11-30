# Azure Advanced Services, Entra ID/OIDC, Governance & Pipelines

Crisp guide to Azure Functions, ExpressRoute, Private Link, Bicep/ARM, Storage Tiers, Azure Pipelines, Service Bus + Functions, Entra ID/Managed Identity, and Azure Policy/Management Groups.

---

## 1. Azure Functions Hosting Plans & Limits

- **Plans & Limits**:
  - **Consumption / Flex Consumption**: Event-driven auto-scale, pay-per-execution (5–10 min timeout).
  - **Premium (EP1–EP3)**: Pre-warmed instances, VNet integration, 30–60+ min timeout.
  - **Dedicated (App Service Plan)**: Predictable billing, unlimited execution duration.
- **Triggers & Bindings**: HTTP, Timer, Blob Storage, Queue Storage, Service Bus, Event Grid, Event Hubs, Cosmos DB.
- **VNet Integration**: Route outbound calls from Functions into private VNets (SQL, Redis, AKS).

---

## 2. Networking: ExpressRoute, Virtual WAN & Private Link

### Azure ExpressRoute

Dedicated private fiber connection from on-premises to Azure (bypassing public internet):
1. Create an **ExpressRoute Circuit** (provider, peering location, bandwidth) -> share the **Service Key** with your connectivity provider.
2. Configure **Azure Private Peering** (BGP ASN, `/30` subnets) to reach VNets, or **Microsoft Peering** for PaaS/M365.
3. Link the circuit to an **ExpressRoute Virtual Network Gateway** (or Virtual WAN Hub).

### Azure Private Link & Service Endpoints

- **Private Endpoint** *(recommended)*: Assigns a private IP from your VNet subnet to an Azure PaaS resource (Storage, Key Vault, SQL, ACR) so traffic stays entirely on the Microsoft backbone and works over VPN/ExpressRoute.
- **Service Endpoint**: Extends VNet identity to the Azure service's public endpoint over the backbone (no private IP; VNet-only).

```bash
az network private-endpoint create \
  --name pe-storage --resource-group my-rg --vnet-name my-vnet --subnet pe-subnet \
  --private-connection-resource-id <storage-account-id> --group-id blob --connection-name blob-conn
```

---

## 3. Infrastructure as Code: Bicep & ARM Templates

**Bicep** compiles cleanly to ARM JSON and provides modular, readable Azure IaC.

### Bicep Lifecycle & CLI

`Author (.bicep) -> Build/Lint -> Preview (what-if) -> Deploy`

```bicep
// main.bicep
param location string = resourceGroup().location
param storageName string

resource stg 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    minimumTlsVersion: 'TLS1_2'
  }
}
```

```bash
az deployment group what-if --resource-group my-rg --template-file main.bicep --parameters storageName=mystg001
az deployment group create --resource-group my-rg --template-file main.bicep --parameters storageName=mystg001
```

---

## 4. Azure Storage Types & Blob Access Tiers

- **Block (SAN)**: **Azure Managed Disks** (OS/data disks for VMs/AKS).
- **File (NAS)**: **Azure Files** (managed SMB/NFS shares) & **Azure NetApp Files**.
- **Object**: **Azure Blob Storage**.

| Blob Access Tier | Min Retention | Redundancy Options | Best For |
| :--- | :---: | :--- | :--- |
| **Hot** | None | LRS, ZRS, GRS, GZRS | Frequently accessed active data |
| **Cool** | 30 days | LRS, ZRS, GRS, GZRS | Infrequent access, short-term backups |
| **Cold** | 90 days | LRS, ZRS, GRS, GZRS | Rarely accessed data needing fast reads |
| **Archive** | 180 days | LRS, GRS | Long-term compliance archives (offline; requires rehydration) |

> **Azure RBAC** (e.g., `Storage Blob Data Contributor`) is preferred over Shared Access Signatures (SAS) or account keys.

---

## 5. CI/CD: Azure Pipelines (`azure-pipelines.yml`)

Replaces `buildspec.yml` / `appspec.yml` with a unified multi-stage CI/CD pipeline targeting ACR and AKS/App Service.

```yaml
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

variables:
  acrConnection: my-acr-svc-conn
  imageRepo: my-app
  tag: $(Build.BuildId)

stages:
  - stage: BuildAndPush
    jobs:
      - job: Build
        steps:
          - task: NodeTool@0
            inputs:
              versionSpec: '20.x'
          - script: npm ci && npm test
            displayName: Install and Test
          - task: Docker@2
            inputs:
              command: buildAndPush
              containerRegistry: $(acrConnection)
              repository: $(imageRepo)
              tags: $(tag)

  - stage: DeployAKS
    dependsOn: BuildAndPush
    jobs:
      - deployment: Deploy
        environment: production
        strategy:
          runOnce:
            deploy:
              steps:
                - task: KubernetesManifest@1
                  inputs:
                    action: deploy
                    kubernetesServiceConnection: my-aks-svc-conn
                    manifests: k8s/deployment.yaml
                    containers: myacr.azurecr.io/$(imageRepo):$(tag)
```

---

## 6. Integrating Azure Service Bus with Azure Functions

1. Create a **Service Bus Namespace** and **Queue** (or Topic/Subscription).
2. Enable **System-Assigned Managed Identity** on the Function App.
3. Assign the **`Azure Service Bus Data Receiver`** RBAC role on the Service Bus namespace to the Function App's identity (passwordless—no connection string secret needed).

```python
import logging
import azure.functions as func

app = func.FunctionApp()


@app.service_bus_queue_trigger(
    arg_name="msg",
    queue_name="orders-queue",
    connection="ServiceBusConnection",  # uses ServiceBusConnection__fullyQualifiedNamespace with Managed Identity
)
def process_order(msg: func.ServiceBusMessage):
    logging.info("Processed message: %s", msg.get_body().decode("utf-8"))
```

---

## 7. Microsoft Entra ID, Managed Identities & Workload Identity (OIDC)

- **Managed Identity** (replaces static credentials/IAM keys):
  - **System-assigned**: Tied to one Azure resource lifecycle (VM, Function, App Service).
  - **User-assigned (UAMI)**: Independent identity shared across multiple resources (used by AKS Workload Identity).
- **Workload Identity Federation (OIDC)**: Lets external workloads (GitHub Actions, AKS Pods) exchange short-lived OIDC tokens for Entra ID access tokens with zero stored secrets.
- **Enterprise Federation (SAML / OIDC)**: Configure under **Entra ID -> Enterprise Applications** for SSO.

### Python `azure-identity` & `az` CLI

```python
from azure.identity import DefaultAzureCredential
from azure.storage.blob import BlobServiceClient

# Automatically uses Managed Identity / Workload Identity in Azure, or `az login` locally
credential = DefaultAzureCredential()
blob_client = BlobServiceClient(account_url="https://mystorage.blob.core.windows.net", credential=credential)
print([c.name for c in blob_client.list_containers()])
```

```bash
az ad signed-in-user show
az identity federated-credential create \
  --name gh-oidc --identity-name my-uami --resource-group my-rg \
  --issuer https://token.actions.githubusercontent.com \
  --subject repo:owner/repo:ref:refs/heads/main \
  --audience api://AzureADTokenExchange
```

---

## 8. Azure Management Groups & Azure Policy

- **Hierarchy**: `Tenant Root Group -> Management Groups (Prod / Dev / Platform) -> Subscriptions -> Resource Groups -> Resources`.
- **Azure Policy** enforces organizational guardrails (allowed regions, required tags, deny public IPs/storage) across Management Groups or Subscriptions.

### Policy Example: Restrict Allowed Locations (Dev Management Group)

```json
{
  "properties": {
    "displayName": "Allowed locations for Dev",
    "mode": "Indexed",
    "parameters": {
      "listOfAllowedLocations": {
        "type": "Array",
        "defaultValue": ["eastus", "westus2"]
      }
    },
    "policyRule": {
      "if": {
        "field": "location",
        "notIn": "[parameters('listOfAllowedLocations')]"
      },
      "then": {
        "effect": "deny"
      }
    }
  }
}
```

```bash
az policy assignment create \
  --name restrict-dev-regions \
  --scope "/providers/Microsoft.Management/managementGroups/dev-mg" \
  --policy e56962a6-4747-49cd-b67b-bf8b01975c4c \
  --params '{"listOfAllowedLocations":{"value":["eastus","westus2"]}}'
```

# Azure Core Services, Architecture & Operations Notes

Crisp reference covering Azure networking, compute, storage, databases, CI/CD, DR failover, Azure DMS migration, and API Management.

---

## 1. Networking & Security Basics

- **Resource Scopes**: Virtual Networks (VNets), Subnets, Network Security Groups (NSGs), Application Security Groups (ASGs), and Managed Disk Snapshots are regional/resource-group scoped.
- **NSG vs Azure Firewall**:

| Feature | Network Security Group (NSG) | Azure Firewall |
| :--- | :--- | :--- |
| **Layer** | L3/L4 (IP, port, protocol) | L3–L7 stateful firewall + FQDN/IDPS |
| **Scope** | Subnet or VM NIC | Central hub VNet (`AzureFirewallSubnet`) |
| **Rules** | Priority-ordered Allow/Deny rules | Firewall Policies (DNAT, Network, Application rule collections) |

- **Azure Virtual WAN (vWAN) / Hub-and-Spoke**: Connects multiple VNets, VPNs, and ExpressRoute circuits centrally via Virtual Hubs (or VNet Peering with User-Defined Routes).
- **Cross-Subscription / Cross-Tenant Sharing**:
  - **VNet Peering**: Works across subscriptions and Microsoft Entra tenants.
  - **Azure Lighthouse**: Delegated resource management across different Entra tenants.
  - **Private Link Service**: Expose internal Load Balancer services privately across subscriptions/tenants.

---

## 2. Compute, Load Balancing, Storage & Databases

| Service | Key Configuration Points |
| :--- | :--- |
| **AKS / Container Apps** | Managed Kubernetes (AKS) or serverless containers (ACA); Entra Workload Identity, CNI Overlay, node pools, ACR integration |
| **Azure Load Balancer (L4)** | Public/Internal SKU (Standard = zone-redundant), Frontend IP, Backend Pool, Health Probes, Load Balancing Rules |
| **Application Gateway (L7)** | HTTP/HTTPS routing, SSL/TLS termination, **WAF**, URL path rules -> Backend Pools (VMs, VMSS, AKS AGIC, App Service) |
| **VM Scale Sets (VMSS)** | VM SKU, OS image, availability zones, NSG, autoscale rules (CPU/metric/schedule), attached to Load Balancer/App Gateway |
| **Managed Disks** | Ultra Disk, Premium SSD v2/v1, Standard SSD/HDD; live resize up, incremental snapshots, CMK encryption via Disk Encryption Set |
| **Azure SQL / Flexible Server** | Azure SQL DB or PostgreSQL/MySQL Flexible Server; Zone-Redundant HA, automated backups (up to 35 days), maintenance window, TDE/CMK |
| **Azure App Service** | Managed PaaS (Docker, Java, Node, Python, Go, .NET); **Deployment Slots** for zero-downtime blue/green swaps, built-in autoscale |
| **Azure Blob Storage** | Access Tiers (Hot, Cool, Cold, Archive), Lifecycle Management, Versioning, Soft Delete, CORS, RBAC/SAS, Object Replication |

---

## 3. Security, Monitoring, Messaging & Config

- **Azure Key Vault**: Stores Keys (CMK), Secrets, and Certificates; supports **Azure RBAC** (recommended) or Access Policies, soft-delete, and purge protection.
- **Microsoft Defender for Cloud**: Threat detection & CSPM across Storage, AKS, SQL, Key Vault, and VMs; integrates with Logic Apps/Functions for auto-remediation.
- **Azure App Configuration**: Centralized feature flags and non-secret config (links to Key Vault references for secrets).
- **Azure Monitor & Log Analytics**: Metric Alerts, Activity Logs, **KQL** queries in Log Analytics Workspaces, Action Groups (Email, SMS, Webhook, Logic App), cross-subscription querying.
- **Azure Service Bus & Event Grid**:
  - **Service Bus Queues & Topics/Subscriptions**: Enterprise messaging with FIFO **Sessions**, dead-letter queues, duplicate detection, and scheduled delivery.
  - **Event Grid**: Serverless event routing from Azure services (Blob created, Resource changes) to Functions/Webhooks.

---

## 4. Azure CI/CD (Azure Pipelines & GitHub Actions)

- **Azure Pipelines (`azure-pipelines.yml`)**: Multi-stage YAML pipelines running on Microsoft-hosted or self-hosted agents; builds artifacts/Docker images, pushes to **Azure Container Registry (ACR)**, and deploys to AKS, App Service (slot swap), or VMSS with Environment manual approvals.
- **Deployment Strategies**: Blue/Green via App Service Deployment Slots or AKS Service/Ingress traffic shifting; Rolling/Canary via AKS or VMSS rolling upgrade policies.

---

## 5. Disaster Recovery (DR) Failover Architecture

1. **Primary Region**: Multi-AZ VNet, AKS / VMSS across Availability Zones, Zone-Redundant Azure SQL / PostgreSQL Flexible Server.
2. **DR Region (Paired Region)**: Secondary VNet linked via **Global VNet Peering** or **Virtual WAN**, **Azure SQL Failover Groups** / Read Replicas, **GRS / RA-GRS Blob Storage**.
3. **Automated Failover**:
   - **Intra-region**: Availability Zones + Zone-Redundant DB/Storage.
   - **Cross-region HTTP/HTTPS**: **Azure Front Door** (global L7 anycast + health probes + WAF).
   - **Cross-region DNS**: **Azure Traffic Manager** (Priority routing profile with health probes).

---

## 6. Database Migration Using Azure DMS

1. **Register Provider**: Ensure `Microsoft.DataMigration` is registered on the subscription.
2. **Create DMS Instance**: Create an **Azure Database Migration Service** instance inside a VNet that can reach both source and target DBs.
3. **Target Database**: Provision target Azure SQL Database / SQL Managed Instance / Flexible Server.
4. **Migration Project**: Create a migration project -> select Source & Target types -> choose **Offline** (one-time) or **Online (CDC)** migration -> select tables -> run and monitor cutover.

---

## 7. Azure API Management (APIM) & Service Mesh (Istio on AKS)

- **Azure API Management (APIM)** handles north-south ingress (OAuth2/JWT validation, rate limiting, caching, OpenAPI policies).
- **Istio Service Mesh (AKS Add-on)** handles east-west pod-to-pod traffic (mTLS, retries, circuit breaking, distributed telemetry).

### Request Lifecycle

`DNS Resolution -> Azure Front Door / App Gateway -> APIM Gateway -> AKS Ingress / Istio -> Backend Pod -> Response`

### APIM Policy Snippet (JWT Validation + Rate Limit)

```xml
<policies>
  <inbound>
    <base />
    <rate-limit calls="100" renewal-period="60" />
    <validate-jwt header-name="Authorization" failed-validation-httpcode="401">
      <openid-config url="https://login.microsoftonline.com/<tenant-id>/v2.0/.well-known/openid-configuration" />
    </validate-jwt>
  </inbound>
</policies>
```

---

## 8. Essential Azure CLI (`az`) Quick Commands

```bash
az account show
az network vnet list -o table
az storage blob list --account-name mystorage --container-name data --auth-mode login -o table
az sql db list --resource-group my-rg --server my-sql-srv -o table
az dms list -o table
```

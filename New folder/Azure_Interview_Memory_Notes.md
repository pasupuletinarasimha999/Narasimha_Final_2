# Azure Interview Memory Notes

> **Revision method:** Remember the resource skeleton first, then the portal path, then the traffic flow and exceptions. Examples use placeholder names and IDs; portal labels and available options vary by SKU, region and feature support.

## 0. One-page memory map

| Service | Remember |
|---|---|
| Service principal | App registration + credential + RBAC |
| Managed identity | Enable/create + attach + RBAC |
| Custom role | Name + permissions + assignable scopes |
| Federated identity | Issuer + subject + audience + RBAC |
| Key Vault | Tenant + SKU + access model + network + protection |
| Storage | Kind + performance + redundancy + access tier + network + protection + encryption |
| Private endpoint | Target + subresource + VNet/subnet + private IP + DNS + approval |
| Service endpoint | Source subnet + service endpoint + target firewall |
| Private DNS | Zone + A record + VNet link + resolver |
| App Service | App + plan + runtime + settings + identity + inbound/outbound network |
| ADF | IR → linked service → dataset → pipeline → trigger |
| ABAC | RBAC + condition (action + attribute + operator + value) |
| Azure Policy | Definition (IF → THEN) + assignment + compliance + remediation |
| Standard Load Balancer | Frontend + backend pool + probe + rule + optional outbound rule |
| Application Gateway | Subnet + frontend + listener + rule + backend settings + pool + probe |
| WAF | Policy + mode + managed rules + custom rules + association |

---

## 1. Service principal (SP)

**Why?** Give an application, automation script or external CI/CD pipeline its own non-human identity to authenticate to Azure and receive limited permissions.

**Remember:** App registration = application definition; service principal = its identity in a tenant (Enterprise applications).

### Creation workflow

1. Portal → Microsoft Entra ID → App registrations → New registration → `app-01` → Register (typically single tenant).
2. App registrations → app-01 → Overview → copy Application (client) ID and Directory (tenant) ID.
3. app-01 → Certificates & secrets → Client secrets → New client secret → expiry → Add → copy **Value**, not Secret ID (shown only once). Certificate or federation is preferable where supported.
4. Target **Subscription / Resource group / Resource** → Access control (IAM) → Add role assignment → Contributor (example) → User, group, or service principal → app-01 → Review + assign.
5. Application uses tenant ID + client ID + credential to obtain access token; Azure checks RBAC at target scope.

| Identifier | Purpose |
|---|---|
| Client ID | Identifies application to authenticate |
| Tenant ID | Identifies Entra tenant |
| Service principal Object ID | Identifies tenant-local principal for role assignment |
| Secret value | Credential; rotate before expiry |
| Subscription ID | Target Azure subscription, not a credential |

**Interview traps:** Entra directory roles ≠ Azure resource RBAC. Contributor manages resources but cannot normally assign roles; it does not automatically grant data-plane access. Assign narrower roles wherever possible.

## 2. Managed identity (MI)

**Why if SP exists?** MI is a special service principal managed by Azure. No application-maintained secret/certificate, expiry rotation or credential storage. Azure-hosted workloads obtain tokens using their assigned identity; permissions still require RBAC.

| | System-assigned | User-assigned |
|---|---|---|
| Creation | Enable on supported resource | Separate Managed Identity resource |
| Principal | Unique to that resource | Same principal shared by attached resources |
| Lifecycle | Deleted with parent or when disabled | Independent; survives app deletion |
| Use | One app with dedicated access | Shared identity, pre-created permissions, redeployments |

### System-assigned: App Service → Key Vault

1. App Service → Identity → System assigned → On → Save.
2. Key Vault → Access control (IAM) → Add role assignment → **Key Vault Secrets User** → Managed identity → select App Service → Assign (vault uses Azure RBAC).
3. App → use `DefaultAzureCredential` / managed identity SDK or Key Vault reference.
4. If vault is private: App Service outbound VNet integration + reachable vault PE + DNS.

**Correction:** Key Vault Reader reads metadata, not secret values. Secrets User reads values; Secrets Officer manages secrets.

### User-assigned

1. Portal → Managed Identities → Create → subscription + RG + region + name.
2. Target resource → IAM → Add role assignment → Managed identity → select UAMI (or Managed Identity → Azure role assignments → Add).
3. App Service → Identity → User assigned → Add → select identity.
4. SDK selects UAMI client ID when necessary. For App Service Key Vault references with UAMI, set `keyVaultReferenceIdentity` to UAMI resource ID (ARM/CLI).

**Choice shortcut:** Azure workload → MI; external CI/CD → federated SP/UAMI; legacy external app → certificate/secret SP when necessary.

## 3. Custom RBAC role

**Remember:** WHO (principal) + WHAT (role) + WHERE (assignment scope).

**Creation:** Subscription/RG → IAM → Add → Add custom role → Basics (name, description, start from scratch/clone/import JSON) → Permissions → Assignable scopes → JSON → Review + create.

Then target scope → IAM → Add role assignment → custom role → member → Assign.

### Azure CLI role-definition JSON example: VM reader + restart

```json
{
  "Name": "VM Read and Restart",
  "IsCustom": true,
  "Description": "Read and restart virtual machines",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/restart/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": ["/subscriptions/<subscription-id>"]
}
```

`az role definition create --role-definition role.json`

| Field | Meaning |
|---|---|
| Actions | Management/control-plane operations |
| NotActions | Subtract from Actions (not an explicit deny) |
| DataActions | Data-plane operations |
| NotDataActions | Subtract from DataActions |
| AssignableScopes | Where role is available for assignment, not where permission is automatically granted |

Actual assignment can be narrower (e.g., one VM). Inherited or additional roles can still grant access. Portal/ARM JSON schema differs from the CLI file above.

## 4. Key Vault

**Purpose:** Centralized secrets (passwords), keys (crypto operations), certificates (TLS).

**Portal → Key vaults → Create**

| Tab | Key fields/options |
|---|---|
| Basics | Subscription, RG, globally unique name, region, Standard/Premium (HSM-backed keys in Premium), soft-delete retention, purge protection |
| Access configuration | Azure RBAC (recommended) or vault access policies (legacy); optional resource deployment permissions when needed |
| Networking | Public all networks / selected networks / disabled; private endpoint; firewall and trusted service exception as applicable |
| Tags | Owner, application, environment, cost center |
| Review + create | Validate and deploy |

### After creation

- Objects → Secrets / Keys / Certificates → Generate/Import; versions and expiration.
- IAM → grant correct data-plane role to workload identity.
- Key Vault Contributor = manage vault; Key Vault Reader = metadata; Secrets User = read values; Secrets Officer = manage secrets; Key Vault Administrator = broad data-plane access.
- Soft delete = recover deleted objects/vault; purge protection = prevent permanent deletion before retention period (cannot be disabled once enabled).
- Private DNS: `privatelink.vaultcore.azure.net`; application uses `https://kv-prod.vault.azure.net/`.
- Diagnostic settings → Log Analytics/Storage/Event Hub for audit.

**Memory:** Identity + permission + network + DNS; all four must work.

## 5. Private endpoint (PE), VNet and DNS

**Purpose:** Expose a supported PaaS subresource through a private IP in your VNet using Private Link. The PaaS service itself is not deployed into your subnet.

### Build from scratch: VM → Storage Blob

1. Portal → Virtual networks → Create → `vnet-prod` → address space `10.10.0.0/16`.
2. VNet → Subnets → Add `snet-app` (`10.10.1.0/24`) and `snet-pe` (`10.10.2.0/24`).
3. VM → Create → Networking → vnet-prod / snet-app → VM IP e.g., `10.10.1.4`.
4. Storage account → Create → `stprodexample01` → Networking → private access as required.
5. Storage → Networking → Private endpoint connections → + Private endpoint (or search Private endpoints → Create).
6. Basics: subscription, RG, endpoint name `pe-storage-blob`, region (same as endpoint VNet).
7. Resource: storage account → target subresource `blob`.
8. Virtual network: vnet-prod → snet-pe → dynamic/static IP as supported (e.g., `10.10.2.5`).
9. DNS: Integrate with private DNS zone → Yes → `privatelink.blob.core.windows.net` → review/create.
10. Verify PE connection Approved; private DNS zone group and VNet link exist; grant Storage Blob Data Reader/Contributor; disable public network access if appropriate.

### Must VM, DB and PE share the same subnet?

**No.** They need routable connectivity, correct DNS and authorization, not a common subnet.

- VM and PE can share subnet where supported, but separate subnets simplify IP planning and security.
- Azure SQL Database is PaaS: only its PE NIC is placed in the VNet. Some other database deployment models require delegated/dedicated subnets.
- App Service VNet integration uses a dedicated/delegated integration subnet, not its PE subnet.
- PE subnet network policies can be enabled as needed to support NSG/UDR behavior for private endpoints.

### Peered VNet scenario

```text
VM in VNet-B (10.20.1.4)
     → VNet peering → PE in VNet-A (10.10.2.5)
     → Private Link → Storage Blob
```

- Non-overlapping CIDRs; peering connectivity allowed; NSG/UDR/firewall allow required flows.
- Link VNet-B to same private DNS zone, or use a central DNS resolver/forwarder that resolves it.
- Peering provides connectivity, **not automatic private DNS zone links**, nor automatic transitive routing.
- A separate PE in VNet-B is not necessary if shared endpoint is reachable and authorized.

### DNS creation and resolution

```text
stprodexample01.blob.core.windows.net
    CNAME → stprodexample01.privatelink.blob.core.windows.net
    A     → 10.10.2.5 (private DNS zone)
```

- Automatic: PE → DNS configuration → private DNS zone group → creates/manages A records; verify VNet link.
- Manual: Private DNS zones → Create zone → Recordsets → + A (`stprodexample01`, `10.10.2.5`) → Virtual network links → Add VNet (auto-registration off for PE zones).
- One zone per service namespace can contain many account/endpoint records; not one zone per account.
- Zone group = endpoint-to-zone association; VNet link = VNet-to-zone visibility.
- Custom/on-prem DNS: conditional forwarding through Azure DNS Private Resolver inbound endpoint or Azure DNS forwarder VM; `168.63.129.16` is Azure platform DNS for Azure VNets, not a directly reachable on-prem resolver.
- Test normal service FQDN: `nslookup stprodexample01.blob.core.windows.net`; then `Test-NetConnection stprodexample01.blob.core.windows.net -Port 443`.

### Private DNS zones to memorize (Azure public cloud)

| Service/subresource | Zone |
|---|---|
| Blob | privatelink.blob.core.windows.net |
| ADLS Gen2 DFS | privatelink.dfs.core.windows.net |
| Files | privatelink.file.core.windows.net |
| Queue | privatelink.queue.core.windows.net |
| Table | privatelink.table.core.windows.net |
| Static website | privatelink.web.core.windows.net |
| Key Vault | privatelink.vaultcore.azure.net |
| App Service | privatelink.azurewebsites.net |
| Azure SQL Database | privatelink.database.windows.net |
| ADF factory | privatelink.datafactory.azure.net |
| ADF portal | privatelink.adf.azure.com |
| Service Bus / Event Hubs | privatelink.servicebus.windows.net |
| Container Registry | privatelink.azurecr.io |

## 6. Storage account

**Memory:** Basics → Advanced → Network → Protection → Encryption → Tags.

### Portal → Storage accounts → Create

| Tab | Options to remember |
|---|---|
| Basics | Subscription, RG, globally unique name, region, preferred storage type if shown, Standard/Premium, redundancy |
| Advanced | Secure transfer (HTTPS), minimum TLS, anonymous blob access, shared key access, default Entra authorization in portal, SAS expiry policy, hierarchical namespace, SFTP/NFS options, default blob access tier as supported |
| Networking | Public access (all/selected/disabled), VNet/subnet/IP firewall rules, private endpoints, routing preference where supported |
| Data protection | Blob/container/file share soft delete as supported, versioning, change feed, point-in-time restore, immutability options |
| Encryption | Microsoft-managed or customer-managed keys; Key Vault/key + identity for CMK; optional infrastructure encryption |
| Tags / Review | Classification, validation, deployment |

### Account types

| Kind / performance | Services / purpose |
|---|---|
| Standard GPv2 (`StorageV2`) | Blob, File, Queue, Table, ADLS Gen2 with HNS; general purpose |
| Premium BlockBlobStorage | Low-latency block/append blob workloads (feature support varies) |
| Premium FileStorage | High-performance Azure file shares |
| Premium StorageV2 | Premium page blob scenarios |
| GPv1 / legacy BlobStorage | Older types; prefer GPv2 for general new workloads |

### Redundancy: L = local, Z = zones, G = geo, RA = read access

| Type | Primary region | Secondary region | Secondary access before failover |
|---|---|---|---|
| LRS | 3 synchronous copies in one location | None | N/A |
| ZRS | Synchronous copies across 3 AZs | None | N/A |
| GRS | LRS | Async geo-copy; secondary LRS | Not directly readable/writable |
| RA-GRS | LRS | Async geo-copy; secondary LRS | **Read-only** (supported services) |
| GZRS | ZRS | Async geo-copy; secondary LRS | Not directly readable/writable |
| RA-GZRS | ZRS | Async geo-copy; secondary LRS | **Read-only** (supported services) |

- Read endpoint example: `stprodexample01-secondary.blob.core.windows.net`.
- Writes remain primary until supported failover promotes secondary; async geo replication can lose recent writes during unplanned failover.
- RA does not mean active-active writes; Azure Files does not support RA secondary reads.

### Blob access tiers

| Tier | Use | Minimum recommended retention / early deletion charge period |
|---|---|---|
| Hot | Frequent access | None |
| Cool | Infrequent access | 30 days (GPv2) |
| Cold | Rare access, still online | 90 days |
| Archive | Long-term offline archive | 180 days; rehydrate before content read |

These are billing/retention guidelines, not automatic age thresholds. Archive supported on LRS/GRS/RA-GRS, not ZRS/GZRS/RA-GZRS. Tiering applies to supported block blobs; not all account types.

### Lifecycle management

Storage → Data management → Lifecycle management → Add a rule → rule name → scope (all blobs or filters) → blob type/subtype → base blobs/versions/snapshots → conditions (age since modification/access where supported) → actions → Add.

Example: prefix `reports/` (container prefix syntax e.g., `reports/2026/`) → cool after 30 days → cold after 90 → archive after 180 → delete after 365. Use eligible redundancy and blob type; policy runs asynchronously. Early deletion charges can apply if transitions occur before minimum time **in the tier**.

### Shared access signature (SAS)

**SAS = delegated scoped time-limited access via signed URL.**

Storage → Security + networking → Shared access signature (account SAS):
- Allowed services: Blob/File/Queue/Table.
- Resource types: Service/Container/Object.
- Permissions: Read/Write/Delete/List/Create/Add etc. (depends on service).
- Start + expiry UTC; allowed IP (optional); HTTPS only; signing key key1/key2 → Generate SAS and connection string.
- For one blob/container: Storage → Containers → select item → Generate SAS; prefer **user delegation SAS** for Blob/ADLS when supported.

| SAS | Signing mechanism / scope |
|---|---|
| Account | Account key; one or multiple services/resource types |
| Service | Account key; scoped to a resource within a service |
| User delegation | Entra-authorized user delegation key; Blob/ADLS Gen2 |

SAS is not firewall bypass; use minimum permissions/expiry, never log full URL. Disabling Shared Key blocks account/service SAS for affected services; user delegation SAS uses Entra authorization. Keys are under Storage → Access keys; rotate key1/key2 safely.

### Protection shortcuts

| Feature | Protects against |
|---|---|
| Blob soft delete | Deleted blobs; retention-based recovery |
| Container soft delete | Deleted containers and contents |
| Blob versioning | Overwrite/delete by retaining previous versions (not supported with HNS) |
| Point-in-time restore | Restore supported block blobs to prior time; requires versioning + change feed + soft delete; HNS not supported |
| Azure Backup | Operational/vaulted backup options for supported blobs/file shares; configure via Backup Center/vault as appropriate |
| Resource lock | CanNotDelete / ReadOnly on ARM resource; not a data-plane blob deletion control |
| Immutability | WORM retention/legal hold for supported blobs |

### Storage roles

| Role | Permission |
|---|---|
| Storage Account Contributor | Manage account; can access keys, not direct Entra blob data permission |
| Storage Blob Data Reader | Read/list blob data |
| Storage Blob Data Contributor | Read/write/delete blob data |
| Storage Blob Data Owner | Full blob data permissions, including ADLS ACL management |
| Storage File Data SMB Share Reader/Contributor | SMB share read or read/write/delete; NTFS ACLs also matter |
| Storage File Data SMB Share Elevated Contributor | Includes SMB ACL modification |
| Storage Queue Data Contributor | Queue/message data operations |
| Storage Table Data Contributor | Table/entity data operations |

### ADLS Gen2: Blob vs DFS

- Enable Hierarchical namespace (HNS) in Advanced → Data Lake Storage Gen2.
- `blob.core.windows.net` = object/blob API; `dfs.core.windows.net` = filesystem/directory API and ACL operations.
- Both can read/write files via supported APIs. DFS is not exclusively write; Blob is not exclusively read.
- For private ADLS access, normally create **both blob and dfs PEs**; operations may redirect between endpoints.
- Separate PE for each required storage account/subresource (blob/file/queue/table/dfs/web); same service DNS zone reusable across accounts.

## 7. Service endpoint vs private endpoint

### Service endpoint workflow

1. VNet → Subnets → select source subnet → Service endpoints → add `Microsoft.Storage` → Save (`Microsoft.Storage.Global` for supported cross-region requirements).
2. Storage account → Networking → Public network access enabled from selected networks → Virtual networks → Add existing VNet/subnet → Save.
3. Grant data-plane authorization (RBAC/SAS etc.).

**Why use it?** Without endpoint, a client accesses the public service address and firewall rules may depend on public egress IP. With endpoint, the subnet identity is recognized by Storage and traffic uses Azure backbone routing; firewall can allow specific source subnets. DNS remains public; no PE IP needed.

| | Service endpoint | Private endpoint |
|---|---|---|
| Configured on | Source subnet + service firewall | PE NIC in consumer subnet + target connection |
| Destination IP | Public service IP | Private VNet IP |
| DNS | Normal public resolution | Private zone/custom DNS |
| Public access setting | Selected networks, not disabled | Can disable public access |
| On-prem access | Not direct via VPN/ER using subnet service identity | Via routed VPN/ER + DNS |
| Peering | Enable/allow each source subnet requiring service endpoint access | Reach shared PE if routed + DNS |
| Cost | No separate endpoint charge | PE hourly/data charges |

**Memory:** Service endpoint = secure subnet identity to public PaaS endpoint. Private endpoint = private IP to specific PaaS subresource. Neither grants data permissions.

## 8. App Service

**Purpose:** Managed PaaS hosting for web applications and APIs.

### Create

Portal → App Services → Create → Web App.

| Tab | Key fields |
|---|---|
| Basics | Subscription, RG, name, publish Code/Container, runtime stack/version, OS, region, App Service Plan, SKU, zone redundancy where supported |
| Deployment | Continuous deployment / GitHub integration, authentication settings if offered |
| Networking | Public access, optional VNet integration/PE depending on SKU and wizard |
| Monitoring | Application Insights |
| Tags / Review | Metadata and validation |

### Important settings after creation

| Portal menu | What to configure |
|---|---|
| Environment variables | App settings + connection strings, Key Vault references, slot-specific settings |
| Configuration / General settings | Runtime, startup command, HTTPS/TLS, Always On, HTTP version (as supported) |
| Backups | Automatic/custom backup depending on plan; restore settings |
| Identity | System-assigned and user-assigned MI |
| Custom domains | DNS validation (TXT/CNAME/A), hostname binding, certificate/TLS binding |
| App Service Plan | Region + OS + SKU + shared compute capacity |
| Scale up/down | Change compute SKU/size (vertical) |
| Scale out/in | Change instance count (horizontal); manual/autoscale where supported |
| Deployment Center | Repository, branch, build/deployment provider, credentials |
| Deployment slots | Staging → test → swap; supported plans only |
| Networking | Inbound PE/access restrictions; outbound VNet integration |

### Networking: direction is everything

```text
Client / Application Gateway → App Service PE → Web App   (inbound)
Web App → VNet integration subnet → Key Vault/Storage PE   (outbound)
```

- Incoming: App Service → Networking → Private endpoints → Add → VNet + PE subnet + `sites` + DNS zone `privatelink.azurewebsites.net`.
- Outgoing: App Service → Networking → VNet integration → Add VNet → integration subnet delegated to `Microsoft.Web/serverFarms` (same region as app; dedicated to compatible integration workloads).
- PE and integration must use different subnets. For outbound public traffic routing via VNet, configure outbound routing/Route All as needed.
- Configure both inbound app and SCM/Kudu private DNS records for private deployments: `myapp` and `myapp.scm` in `privatelink.azurewebsites.net`.
- Public outbound PaaS access does not inherently require VNet integration; private targets generally do.
- Cross-region access to a private target works when network routing, DNS and permission are correct.
- Storage/Key Vault IAM authorization alone does not open a network firewall.

## 9. Azure Data Factory (ADF)

**ETL:** Extract → Transform → Load (transform before loading destination).

**ELT:** Extract → Load → Transform (transform on destination compute, e.g., SQL/Synapse).

**Create:** Portal → Data factories → Create → subscription + RG + name + region + version V2 + Git/network settings as needed → Review. Open ADF Studio.

### Dependency chain

```text
Integration Runtime (WHERE work runs / HOW it connects)
    ↓ referenced by
Linked Service (CONNECTION + AUTHENTICATION)
    ↓ referenced by
Dataset (WHICH data / FORMAT / PATH)
    ↓ used by
Pipeline + Activity (WHAT to do / SOURCE → SINK)
    ↓ optionally invoked by
Trigger (WHEN)
```

**Important:** A default `AutoResolveIntegrationRuntime` already exists; creating a new IR is not mandatory. Many linked services reference default IR automatically; some linked service types don't require an explicit IR selection. Activities such as Copy can also use inline datasets where supported.

### Configuration fields

| Component | ADF Studio path | Fields |
|---|---|---|
| Integration runtime | Manage → Integration runtimes → New | Name, type (Azure / Self-hosted / Azure-SSIS), region, managed VNet option, compute/TTL as applicable; SHIR registration key and installed host |
| Linked service | Manage → Linked services → New | Name, connector (Blob/SQL/SFTP etc.), connect via IR, endpoint/account/server/database, authentication (MI/SP/key/credential), test connection |
| Dataset | Author → Datasets → New | Name, connector + format (CSV/JSON/Parquet), linked service, container/folder/file or SQL table, schema, parameters, delimiter/header for CSV |
| Pipeline | Author → Pipelines → New pipeline | Name, activities (Copy/Data Flow/Stored Procedure etc.), activity dependencies, parameters, retry/timeout |
| Copy source | Copy activity → Source | Source dataset, query/path, filters, recursive options, format settings |
| Copy sink | Copy activity → Sink | Destination dataset, write mode, folder/table, mapping, partitioning options |
| Trigger | Add trigger → New/Edit | Schedule/event/tumbling window, start time, recurrence, pipeline parameters |

- Publish All → Trigger Now → Monitor → Pipeline runs / Activity runs.
- Source and sink usually have their own linked services and datasets. IR choice must support both endpoints; the effective IR executes the copy.
- Azure IR = cloud copy/data flow; Self-hosted IR = private/on-prem access through installed host; Azure-SSIS IR = SSIS package execution.

### Private endpoint: ADF copies CSV from source Blob to destination Blob

1. Enable factory MI; grant Storage Blob Data Reader at source and Storage Blob Data Contributor at sink.
2. ADF Studio → Manage → Integration runtimes → New Azure IR → enable managed virtual network (factory-managed, not your own VNet).
3. Manage → Managed private endpoints → New → Azure Blob Storage → select source account → target `blob` → Create; repeat for sink.
4. Each storage → Networking → Private endpoint connections → approve corresponding request.
5. Create both Blob linked services with managed VNet IR + managed identity authentication; test.
6. Create source CSV dataset and sink dataset; Copy activity → source/sink → Publish → Trigger.

```text
Source storage ← Private Link ← Azure IR in ADF-managed VNet
                                  │ copy bytes
                                  └─ Private Link → Sink storage
```

- Managed PE lives in ADF-managed VNet; ADF manages DNS in that network.
- ADF's own inbound PE is different: it provides private connectivity to the factory/portal, not automatic private access from ADF to storage.
- For self-hosted IR, use a reachable VM/host with customer VNet routing and private DNS.

## 10. ABAC (attribute-based access control)

**RBAC = role; ABAC = additional condition on that role assignment.**

Scenario: user should read only `reports/sales.csv` in container `finance`, not `reports/payroll.csv`.

1. Storage → Containers → finance → IAM → Add role assignment → Storage Blob Data Reader → select user.
2. Conditions tab → Add condition → choose blob read action → target read blob content (not list).
3. Attribute source Resource → Blob path → StringEquals → `reports/sales.csv`.
4. Review + assign; test direct blob URL using Entra token.

Illustrative advanced condition (also blocks listing for this grant):

```text
(
  (!(ActionMatches{'Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read'}))
  OR
  (
    (!(SubOperationMatches{'Blob.List'}))
    AND
    (@Resource[Microsoft.Storage/storageAccounts/blobServices/containers/blobs:path]
      StringEquals 'reports/sales.csv')
  )
)
```

- Use portal condition builder and verify generated expression; container scope already restricts to finance.
- Blob path is relative to container. Use StringLike `reports/*.csv` for a pattern if needed.
- Blob listing is a separate suboperation; a content-read condition does not automatically filter list results. Deny listing if file names must not be visible; clients must know exact path.
- No other unconditioned role/key/SAS should grant access to other blobs. Use Entra auth, consider disabling Shared Key. With HNS, protect against rename-based bypass and consider ACLs.

## 11. Federated identity credential (GitHub → Azure)

**Why?** GitHub exchanges a short-lived OIDC token for Azure token; no long-lived Azure client secret stored in GitHub.

### Setup workflow

1. Entra ID → App registrations → New registration → `github-deploy`.
2. Certificates & secrets → Federated credentials → Add credential → GitHub Actions deploying Azure resources.
3. Choose organization, repository, entity type (branch/tag/environment/pull request), name → Add.
4. Target RG → IAM → Add role assignment → suitable deployment role → service principal `github-deploy`.
5. Copy client ID, tenant ID, subscription ID.
6. GitHub repo → Settings → Secrets and variables → Actions → Variables → add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` (IDs are not secrets; can also use secrets context if stored there).

| Entra federated credential field | Example / meaning |
|---|---|
| Name | github-main (administrative label) |
| Issuer | `https://token.actions.githubusercontent.com` — trusted token issuer |
| Subject | `repo:myorg/myrepo:ref:refs/heads/main` — exact trusted workload |
| Audiences | `api://AzureADTokenExchange` — intended token exchange audience |

Environment subject example: `repo:myorg/myrepo:environment:prod`. Match the actual GitHub subject, including case. Entra verifies signed JWT, issuer, subject, audience and token validity before exchange. UAMI also supports federation.

### GitHub workflow: recommended OIDC (no secret creation)

```yaml
name: Azure login
on:
  workflow_dispatch:
permissions:
  id-token: write
  contents: read
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - run: az account show
```

Run from the trusted branch/environment matching the configured subject. Restrict workflow access and use protected environments for production. Action versions are example versions, not a claim of latest versions.

### Alternative: legacy client-secret login (not federation)

Entra → App registrations → app → Certificates & secrets → New client secret → copy Value. Assign Azure RBAC. GitHub → Settings → Secrets and variables → Actions → New repository secret → `AZURE_CREDENTIALS`:

```json
{
  "clientId": "<app-client-id>",
  "clientSecret": "<secret-value>",
  "subscriptionId": "<subscription-id>",
  "tenantId": "<tenant-id>"
}
```

```yaml
- uses: azure/login@v2
  with:
    creds: ${{ secrets.AZURE_CREDENTIALS }}
```

**Memory:** OIDC = issuer + subject + audience; secret authentication = client ID + tenant + secret. Both need RBAC. Never combine the two thinking a secret is required for OIDC.

## 12. Azure Policy

**Purpose:** enforce/audit Azure resource configuration at scale. RBAC controls who can act; Policy controls which resource configuration is compliant/allowed.

### Create and assign

1. Portal → Policy → Definitions → + Policy definition.
2. Definition location (subscription/management group) + Name + Description + Category + Mode + JSON rule + Parameters → Save.
3. Policy → Assignments → Assign policy → Scope + exclusions + definition + parameters + enforcement → Create.
4. For Modify/DeployIfNotExists: configure assignment managed identity and necessary roles; remediation task for existing resources.
5. Policy → Compliance → check noncompliant resources; review exemptions where authorized.

### Skeleton: MODE + PARAMETERS + IF + THEN

Policy definition properties example (deny resource types matching Storage accounts when public network access is not Disabled):

```json
{
  "mode": "All",
  "parameters": {},
  "policyRule": {
    "if": {
      "allOf": [
        {
          "field": "type",
          "equals": "Microsoft.Storage/storageAccounts"
        },
        {
          "field": "Microsoft.Storage/storageAccounts/publicNetworkAccess",
          "notEquals": "Disabled"
        }
      ]
    },
    "then": {
      "effect": "deny"
    }
  }
}
```

Portal editor may present the rule/properties separately. For ARM deployments, wrap in resource `properties` with metadata/displayName. Use valid resource aliases; test in a sandbox before broad assignment.

| Effect | Remember |
|---|---|
| Audit | Record noncompliance; allow operation |
| Deny | Block matching create/update requests |
| Append | Add fields to incoming request where applicable |
| Modify | Add/change/remove supported properties; remediate existing resources with identity |
| AuditIfNotExists | Audit missing/incorrect related resource |
| DeployIfNotExists | Deploy missing/incorrect related resource; requires MI/permissions |
| Disabled | Skip policy evaluation |
| DenyAction | Block supported actions, e.g., delete, where applicable |
| Manual | Attestation/manual compliance assessment |

- `All` vs `Indexed`: All evaluates supported resource types; Indexed is mainly for resources supporting tags/location. Other resource-provider modes exist.
- Initiative = group of policies; assignment = where enforced; exemption = approved exception; remediation = correct existing resources where supported.
- Deny does not automatically fix/delete existing noncompliant resources. Use Audit first for impact analysis.

## 13. Azure Standard Load Balancer (L4)

**Memory:** Frontend IP + Backend pool + Health probe + Load-balancing rule (+ optional inbound NAT/outbound rule).

### Creation workflow

Portal → Load balancers → Create → Basics (name, RG, region, Standard SKU, Public/Internal, regional/global tier where supported) → Frontend IP configuration → Backend pools → Inbound rules (probe + rule) → Outbound rules if public and needed → Review + create.

| Component | Fields / function |
|---|---|
| Frontend IP | Name, public IP or VNet/subnet/private IP; client destination |
| Backend pool | Name, VNet, NIC/IP configuration or supported IP-based backend addresses |
| Health probe | Name, TCP/HTTP/HTTPS, port, path for HTTP(S), interval and threshold settings; checks availability |
| LB rule | Frontend IP, TCP/UDP, frontend port, backend pool + port, health probe, session persistence, idle timeout, TCP reset, floating IP, outbound SNAT setting (public LB) |
| Inbound NAT rule | Map frontend port or port range to a particular backend instance (e.g., admin access; restrict sources) |
| Outbound rule | Public frontend IP(s) + backend pool + protocol + SNAT allocation |

Example: frontend `20.1.1.10:443` → TCP rule → backend `10.0.1.4:443` / `10.0.1.5:443` → TCP probe 443. Allow app ports and probe traffic (`AzureLoadBalancer` service tag / 168.63.129.16 for IPv4 probes) in NSG and host firewall.

### Standard LB vs Application Gateway: handshake / TLS / crash

| | Standard LB | Application Gateway |
|---|---|---|
| Layer | L4 TCP/UDP | L7 HTTP(S) reverse proxy for typical web workloads |
| TCP handshake | Client establishes session with selected backend through LB; no independent proxy TCP session | Client establishes TCP to gateway; gateway uses separate backend connection (may reuse pooled connections) |
| TLS termination | Backend server; LB does not decrypt TLS | HTTPS listener terminates TLS; optional separate HTTPS/TLS session to backend |
| Routing | Flow hash (default 5-tuple; optional affinity) | Host/path/listener/routing rules |
| Client source | Normally preserved on inbound flow | Backend TCP source is gateway; original client info via X-Forwarded-For |
| Backend failure | Probe removes unhealthy VM from new flows; existing TCP flow is not migrated and may fail | Probe removes unhealthy backend from new requests; in-flight request may fail; if none healthy, typically 502 |

```text
L4: Client SYN → LB → VM; VM SYN-ACK → Client; Client ACK → VM
L7: Client ⇄ TCP/TLS ⇄ App Gateway ⇄ separate TCP/(TLS) ⇄ VM
```

**Scenario:** VM1 crashes. New connections go to VM2 after failed probes; existing connections on VM1 cannot seamlessly shift. Client retry/reconnect needed; application state should be shared/external. If all backends are unhealthy, Standard LB does not provide a healthy destination for new flows; it does not generate an HTTP 502 response itself.

## 14. Public LB outbound SNAT

**SNAT = source IP + often source port rewritten so private VM can initiate internet connection.**

Example internet service `203.0.113.20:443`, public LB IP `20.1.1.10` (illustrative only):

| Stage | Source | Destination |
|---|---|---|
| VM1 sends | 10.0.1.4:51000 | 203.0.113.20:443 |
| Public LB SNAT | 20.1.1.10:40001 | 203.0.113.20:443 |
| VM2 sends after SNAT | 20.1.1.10:40002 | 203.0.113.20:443 |
| Return to LB | 203.0.113.20:443 | 20.1.1.10:40001 |
| Reverse translation | 203.0.113.20:443 | 10.0.1.4:51000 |

### Configure outbound rule

Public Standard LB → Settings → Outbound rules → + Add:

```text
Name                : outbound-internet
Frontend IP         : public-frontend (20.1.1.10)
Protocol            : All (TCP/UDP) or TCP or UDP
Backend pool        : pool-egress
Port allocation     : manual or default allocation (if offered)
Ports per instance  : e.g., 1024 (manual; size for expected flows)
Idle timeout        : e.g., 15 minutes
TCP reset           : Enabled
```

- For explicit outbound rule using same frontend as an inbound LB rule, disable implicit outbound SNAT on that inbound rule first.
- Backend pool controls participating VMs; NAT Gateway applies at **subnet level**. For just one VM, use a dedicated outbound backend pool or isolate VM into its own NAT Gateway subnet.
- SNAT ports finite; exhaustion → intermittent outbound failures. Use NAT Gateway for scalable predictable egress where appropriate.
- TCP reset sends RST on idle timeout when enabled, not a cure for application failures.
- **Why ping fails?** LB outbound NAT supports TCP/UDP, not ICMP. Test TCP: `Test-NetConnection example.com -Port 443` or `curl https://example.com`.
- **Why public LB only?** Explicit internet outbound rules require public frontend IP to serve as internet-routable source. Internal LB uses private frontend; it doesn't provide public outbound SNAT. Use NAT Gateway, firewall/NVA SNAT or instance public IP for egress instead.
- Not all SNAT belongs to public LB: NAT Gateway, firewalls and other NAT devices also perform SNAT. Inbound reply translation is different from independently initiated outbound traffic.
- Do not rely on implicit/default outbound access for production; explicitly design egress and verify effective routes/NSGs.

## 15. Floating IP (LB rule)

**Memory:** normal rule changes destination IP to backend IP; floating IP preserves frontend IP at backend.

Azure LB uses direct-server-return flow topology with or without Floating IP; the setting controls IP mapping behavior, not whether LB is a proxy.

| | Floating IP OFF | Floating IP ON |
|---|---|---|
| Incoming destination observed by VM | Backend private IP + backend port | Frontend VIP + matching port for typical floating-IP rule |
| Guest OS configuration | App listens on NIC IP/all interfaces | Configure frontend VIP on loopback; app binds VIP; OS routing/weak-host settings as appropriate |
| Common use | Normal load-balanced apps | SQL Always On listener, multiple VIPs using same backend port |

### Example: two applications on same VMs, same port 443

```text
Frontend VIP-A: 10.0.0.10:443 → pool (VM1, VM2):443
Frontend VIP-B: 10.0.0.11:443 → same pool:443
```

- Without floating IP, both requests target same backend IP:443; cannot use separate destination VIP bindings and same-port rule reuse is restricted.
- With floating IP enabled on relevant rules, configure both VIPs on loopback on each backend and bind App-A to VIP-A:443, App-B to VIP-B:443.
- Portal → Load Balancer → Frontend IP configurations → add VIPs → Load balancing rules → add rules → Floating IP = Enabled → configure guest OS loopbacks/firewall → test each VIP.
- Floating IP is not VM IP failover itself, not an outbound SNAT mechanism, and does not replace health probes. Use primary NIC IP for outbound as documented.

## 16. Application Gateway (L7)

**Memory:** Frontend → Listener → Routing rule → Backend settings + Backend pool → Backend server. Health probe controls eligible targets; WAF optionally inspects HTTP requests.

### Creation workflow

1. VNet → Subnets → Add dedicated `snet-appgw` (e.g., `/24` recommended for v2 scaling where feasible).
2. Portal → Application gateways → Create → Basics: name/RG/region, Standard_v2 or WAF_v2, autoscaling min/max or fixed capacity, zones, VNet + dedicated subnet.
3. Frontends: public/private frontend IP as supported; public Standard static IP for public frontend.
4. Backends: named pools with VM/NIC, IP or FQDN targets.
5. Configuration: add routing rule → priority → listener (IP, port, protocol, hostname, cert) → backend target (pool + backend settings) → path rules if needed.
6. Review/create. Health probes → add custom probe → associate backend settings. Diagnostic settings → logs/metrics.

### Traffic flow configuration fields

| Component | Fields |
|---|---|
| Frontend IP | Public/private IP client connects to |
| Listener | Name, frontend IP, frontend port, HTTP/HTTPS, basic/multi-site, hostnames, TLS certificate/SNI if HTTPS |
| Routing rule | Name, unique priority (lower evaluated first), listener, basic/path-based rule, backend target or redirect |
| Backend settings (HTTP settings) | HTTP/HTTPS, backend port, timeout, cookie affinity, connection draining, host header override/SNI, trusted root cert when required, probe |
| Backend pool | Name + targets (IP/FQDN/VM etc.) |
| Health probe | HTTP/HTTPS, host, port, path `/health`, interval, timeout, unhealthy threshold, expected status range (normally 200–399) |

### Host-based vs path-based routing

| Example | Where configured |
|---|---|
| `api.example.com` → api pool | Listeners → Add multi-site listener → hostname → Rules → bind listener to api pool/settings |
| `shop.example.com` → shop pool | Separate multi-site listener → rule → shop pool/settings |
| `example.com/api/*` → api pool | Rules → routing rule → Path-based routing/path mappings → `/api/*` + pool/settings |
| `example.com/images/*` → images pool | Same path map → `/images/*` + pool/settings; define default backend |

Standard Azure LB cannot route by HTTP hostname/path (L4 only). Use Application Gateway or another L7 proxy. URL rewrite is separate from choosing a backend based on path.

### X-Forwarded headers

- `X-Forwarded-For`: preserves/appends original client address info (may include port); backend TCP connection originates from gateway.
- `X-Forwarded-Proto`: original request protocol HTTP/HTTPS.
- `X-Forwarded-Port`: original listener port.
- Trust headers only from known proxies; don't blindly trust user-supplied XFF.
- `Host` header determines virtual host; backend host override can affect TLS validation and app routing.

### Why dedicated subnet?

Application Gateway deploys managed proxy instances that consume private subnet addresses and scale; dedicated subnet supports service-specific infrastructure/network requirements. Standard LB is distributed Azure networking, not proxy VMs deployed into a dedicated subnet (internal LB still needs a frontend subnet/IP).

| Service | Subnet requirement |
|---|---|
| Application Gateway | Dedicated subnet; no unrelated workloads |
| VPN Gateway / ExpressRoute virtual network gateway | `GatewaySubnet` (typically /27 or larger; sizing depends on SKU/coexistence) |
| Azure Firewall | `AzureFirewallSubnet` (at least /26); `AzureFirewallManagementSubnet` where required for management NIC |
| Azure Bastion | `AzureBastionSubnet` (normally /26 or larger for new dedicated deployments) |
| DNS Private Resolver | Separate delegated inbound/outbound endpoint subnets (each /28 minimum) |
| App Service VNet integration | Delegated integration subnet; separate from PE subnet |
| Private Endpoint | No universal dedicated-subnet requirement; separate subnet often preferred |
| Standard Load Balancer / NAT Gateway | No dedicated subnet required; NAT Gateway associates with workload subnet |

### HTTP error code quick memory

| Code | Typical interpretation / first check |
|---|---|
| 200 | OK; backend served request |
| 301/302 | Redirect; listener/rule/redirect or backend config |
| 400 | Bad request; malformed HTTP/host/header |
| 401 | Authentication missing/invalid; app auth |
| 403 | Forbidden; WAF block, backend authorization or access restrictions |
| 404 | Not found; path/default backend/app route |
| 408 | Request timeout; inspect client/gateway/backend logs |
| 413 | Payload too large; request/file size policy or backend limit |
| 429 | Rate limiting/throttling; identify WAF/backend source |
| 499 | Client closed connection before response (may appear in gateway logs) |
| 500 | Internal server error; inspect backend and gateway logs |
| 502 | Bad gateway; unhealthy backend, DNS, connectivity, backend TLS/host/probe mismatch |
| 503 | Service unavailable; backend/service capacity or gateway availability |
| 504 | Gateway timeout; backend response exceeded timeout (v2 typical) |

Troubleshoot: App Gateway → Backend health → pool/settings/probe → DNS resolution → NSG/UDR → backend port/cert/SNI → access/WAF logs. Error code alone does not prove which component produced it.

## 17. WAF policy (Application Gateway)

**Purpose:** Protect HTTP applications against SQL injection, XSS, malicious requests and other web attacks. Not a replacement for NSG/Azure Firewall or app authentication.

### Creation

Portal → Web Application Firewall policies → Create → policy type Application Gateway WAF → Basics (subscription, RG, region, policy name) → Policy settings → Managed rules → Custom rules → Association → Review + create.

| Section | Remember |
|---|---|
| Policy settings | Enabled/disabled, Detection/Prevention, request body inspection/enforcement, request/file upload limits, log scrubbing where supported |
| Managed rules | Microsoft-managed DRS/OWASP rulesets, bot rules where applicable, exclusions, rule overrides |
| Custom rules | Priority + match/rate-limit rule type + conditions + action |
| Association | WAF_v2 Application Gateway globally, per listener or per path where supported |

- Detection = log matches, no WAF blocking. Prevention = enforce blocking rules and log.
- Custom rules run by priority before managed rules; lower number first. Allow/Block can stop further rule evaluation, so avoid broad Allow rules. Log rules permit continued evaluation.

### Sample custom rule: block admin path from untrusted networks

WAF policy → Custom rules → Add custom rule:

```text
Name             : block-admin-external
Priority         : 10
Rule type        : Match
Condition 1      : RequestUri / BeginsWith / /admin
Condition 2      : RemoteAddr / IPMatch / 198.51.100.0/24 / Negate = Yes
Action           : Block
Mode             : Prevention
```

`198.51.100.0/24` is a documentation placeholder; replace with actual trusted client ranges. Multiple conditions in this rule use AND; adjust for proxy topology and URI patterns. Detection mode would log rather than block. Enable diagnostics and validate before production enforcement.

---

## 18. Final interview drill — one-line answers

| Question | Answer |
|---|---|
| SP vs MI? | Both tenant identities; Azure manages MI credentials/lifecycle, SP credentials or federation configured by you. |
| SP Contributor enough to read blob? | No direct data permission; use Blob Data Reader/Contributor plus network access. |
| Key Vault Reader enough to get secret? | No; Secrets User. |
| Role definition vs assignment? | WHAT available vs WHO + WHAT + WHERE actually granted. |
| PE created but 403? | Check DNS/public vs private destination, PE approval, firewall, correct RBAC/token/SAS. |
| Peering solves private DNS? | No; link zone or configure resolver. |
| Storage has 3 subresources? | Create PE for each required subresource; reuse appropriate DNS zones. |
| RA-GZRS secondary? | LRS, async replication, read-only before failover. |
| Service endpoint vs PE? | Public endpoint + subnet identity vs private IP + Private Link. |
| App Service inbound vs outbound? | PE for inbound; integration for outbound private connectivity. |
| ADF connection vs file vs execution? | Linked service / dataset / IR; pipeline orchestrates activities. |
| ADF PE vs managed PE? | Private inbound factory connectivity vs private outbound from managed IR. |
| ABAC vs RBAC? | Condition limits a particular role assignment based on attributes. |
| Federated credential needs secret? | No; OIDC token exchange. |
| Azure Policy vs IAM? | Resource compliance vs identity authorization. |
| L4 vs L7 load balancer? | Pass-through flow distribution vs HTTP reverse proxy. |
| VM down, connections migrate? | No; new flows use healthy targets; retry failed existing sessions. |
| Outbound SNAT applied where? | Public LB backend pool; NAT Gateway subnet. |
| Why ping through LB outbound rule fails? | No ICMP outbound NAT support. |
| Floating IP? | Preserve frontend destination VIP; configure VIP on guest. |
| Host/path routing? | Multi-site listener / path map in Application Gateway routing rule. |
| WAF detection vs prevention? | Log only vs enforce blocking. |
| App Gateway 502? | Start with backend health, DNS, probe, connectivity, TLS and host header. |

## Microsoft Learn references (for verification)

- [Managed identities and Key Vault authentication](https://learn.microsoft.com/en-us/azure/key-vault/general/authentication) · [Key Vault RBAC roles](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) · [Custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles-portal)
- [Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) · [Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) · [Storage private endpoints](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints) · [Storage network security](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/networking/storage-network-security-faq)
- [Private endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns) · [App Service PE](https://learn.microsoft.com/en-us/azure/app-service/networking/private-endpoint) · [App Service VNet integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration)
- [ADF integration runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime) · [ADF managed VNet and managed PE](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint)
- [Storage ABAC examples](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-auth-abac-examples) · [ABAC security considerations](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-auth-abac-security)
- [GitHub OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect) · [GitHub secret authentication](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-secret)
- [Policy definition structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure-basics) · [Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics)
- [Load Balancer settings](https://learn.microsoft.com/en-us/azure/load-balancer/manage) · [Outbound rules](https://learn.microsoft.com/en-us/azure/load-balancer/outbound-rules) · [Floating IP](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-floating-ip)
- [Application Gateway components](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-components) · [Routing rules](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-request-routing-rules) · [Infrastructure](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-infrastructure)
- [WAF policy](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/create-waf-policy-ag) · [WAF custom rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/custom-waf-rules-overview)

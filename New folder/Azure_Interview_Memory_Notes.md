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
| App Service subnet security | Integration OUT + delegated subnet / PE IN + NSG policies |
| Front Door | Profile + endpoint + route + origin group + origin + domain |
| Azure DNS Private Resolver | Inbound IP + outbound subnet + ruleset + VNet links |
| ExpressRoute | GatewaySubnet + ER gateway + circuit + private peering + connection |
| Site-to-Site VPN | GatewaySubnet + VPN gateway + LNG + connection + PSK |
| Azure Firewall | Firewall subnet + IP + policy + rule collection groups + UDR |
| Service Bus | Namespace + queue OR topic + subscription + filter + client |
| Event Grid | Event source + topic + event subscription + filter + handler |
| Event Hubs | Namespace + hub + partitions + consumer group + consumer + checkpoint |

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

** Every Managed Identity creates a clinet ID and App(Tenant) ID. Azure automatically creates a corresponding Service Principal(Client ID and Principle ID) in Microsoft Entra ID.
## Creation of Federated credentials for AKS to use.
1. Portal → Managed Identities -> name -> Settings -> Federated Credentials
2. Provide the Cluster Issuer URL, Namespace, Service Account 
3. Create service account URL with annotation 
 annotations:
    azure.workload.identity/client-id: "<CLIENT_ID>"
4. Assign role to principle id of the user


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

- **Additive:** When multiple roles are assigned to a user, their permissions are combined. Example: Reader + Contributor = Contributor permissions at the same scope.
- **Inheritance:** Permissions assigned at a parent scope are inherited by all child scopes. Example: Reader at Subscription level provides read access to all Resource Groups and resources within it.
- **Scope:** Permissions apply only to the assigned scope and its descendants. Example: Contributor on RG1 allows resource management in RG1 but not in RG2.
- **Combined Example:** Reader at Subscription + Contributor at RG1 = Read access across the subscription and create, modify, and delete access within RG1.
- **Exception:** Deny assignments can override allowed RBAC permissions, and Azure Policy can restrict resource operations.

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
- **Link VNet-B to same private DNS zone**, or use a central DNS resolver/forwarder that resolves it.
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


---

## 19. App Service — integration subnet vs private endpoint subnet

**Memory:** Integration = OUT; Private Endpoint = IN. Both are independent; both may be required for one app.

| | VNet integration subnet | Private endpoint subnet |
|---|---|---|
| Purpose | App Service initiates connections to VNet, peered VNet, on-prem or private PaaS | Clients initiate connections to a PaaS resource over its private IP |
| Example | App → Key Vault / Storage | VM / App Gateway → App Service |
| Subnet | `snet-app-integration` — `10.1.1.0/26` | `snet-pe` — `10.1.2.0/24` |
| Delegation | `Microsoft.Web/serverFarms` (regional App Service integration) | No incompatible service delegation; enable PE network policies as required |
| IP | App workers consume addresses from integration subnet | PE NIC receives private IP |
| NSG | Outbound rules for app-initiated traffic | Inbound rules for clients reaching PE, when PE NSG policies enabled |
| UDR | Controls traffic routed into VNet by app | Enable PE route-table policies when overriding PE routes for inspection |

- Integration subnet: /28 minimum for existing subnet in supported configurations; /26 or larger recommended for scaling. Plan worker scaling and temporary extra IP consumption during upgrades.
- App Service cannot use the same subnet for its VNet integration and PE. A PE subnet can host multiple private endpoints; it need not be one subnet per service.
- VNet integration does not make the app private inbound. A PE does not give the app outbound VNet access.

### Portal configuration

1. VNet → Subnets → Add → `snet-app-integration` → address range → delegate to `Microsoft.Web/serverFarms` → Save.
2. VNet → Subnets → Add → `snet-pe` → address range → no delegation → set PE network policy for NSG if filtering is required.
3. App Service → Networking → VNet integration → Add → select VNet and integration subnet.
4. App Service → Networking → Private endpoints → Add → subresource `sites` → PE subnet → integrate with `privatelink.azurewebsites.net` → approve if necessary.
5. App Service → Networking → Public network access → Disable if private-only ingress required. Include SCM private DNS record for private deployment access.
6. For private downstream services, create their own PEs, DNS records and permissions; enable all-traffic routing (Route All / outbound routing) if internet egress must also follow the integration subnet routes.

### NSG configuration example

```text
VNet:                    10.1.0.0/16
Application Gateway:     10.1.0.0/24
App integration subnet:  10.1.1.0/26
App Service PE:          10.1.2.5
Key Vault PE:            10.1.2.6
Storage Blob PE:         10.1.2.7
```

Portal → Network security groups → Create → Inbound / Outbound security rules → Add → NSG → Subnets → Associate (or select NSG on VNet subnet).

| NSG | Direction / priority | Source → destination | Port / action |
|---|---|---|---|
| nsg-integration | Outbound 100 | 10.1.1.0/26 → 10.1.2.6, 10.1.2.7 | TCP 443 Allow |
| nsg-integration | Outbound 110 | 10.1.1.0/26 → custom DNS / resolver IP, if used | UDP/TCP 53 Allow |
| nsg-integration | Outbound 400 | 10.1.1.0/26 → other destinations | Deny only after required dependencies allowed |
| nsg-pe | Inbound 100 | 10.1.0.0/24 → 10.1.2.5 | TCP 443 Allow |
| nsg-pe | Inbound 110 | 10.1.1.0/26 → 10.1.2.6, 10.1.2.7 | TCP 443 Allow |
| nsg-pe | Inbound 400 | Any → protected PE IPs | Deny |

- PE subnet → Network policy for private endpoints → enable Network security groups (or both NSG + route tables). Otherwise the NSG does not filter PE traffic.
- NSGs are stateful; allowed request automatically permits its response. Integration subnet inbound NSG is not an inbound firewall for App Service.
- Preserve required platform, DNS, deployment, monitoring and application dependencies before adding outbound deny. NSGs use IPs/service tags, not arbitrary FQDNs. RBAC is still required at Key Vault/Storage.

```text
Client → App Gateway → App PE → App Service
                                   ↓ outbound
                           Integration subnet
                                   ↓
                           Key Vault / Blob PE
```

## 20. Azure Front Door (AFD)

**Memory:** Profile → Endpoint → Route → Origin Group → Origin; Domain + TLS + WAF optional/configured as needed.

| | Front Door Standard/Premium | Application Gateway v2 |
|---|---|---|
| Scope | Global edge HTTP(S) reverse proxy | Regional HTTP(S) reverse proxy in VNet |
| Entry | Public anycast edge | Public or private regional frontend IP |
| Use | Multi-region failover, edge TLS, caching, acceleration, global WAF | Regional private/public ingress, VNet backend routing, WAF |
| Subnet | No customer frontend subnet required | Dedicated Application Gateway subnet |
| Private origin | Premium Private Link for supported origin types | VNet-reachable private backend |

**Why both?** AFD handles global ingress; App Gateway handles regional ingress. Can use AFD alone for supported origins or AFD → regional App Gateways → apps. Restrict direct origin access using supported Private Link or public origin access controls (AzureFrontDoor.Backend service tag + validate `X-Azure-FDID` where applicable).

### Step 1 — Create profile and endpoint

Portal → Front Door and CDN profiles → Create → Azure Front Door → Custom create (or Quick create for simple configuration).

| Field | Example / meaning |
|---|---|
| Subscription / RG | `rg-global-web` |
| Profile name | `afd-prod` |
| Tier | Standard (delivery, caching, custom WAF rules); Premium (managed WAF rules, supported Private Link origins, advanced security) |
| Endpoint name | `web-prod` — Azure generates endpoint hostname |
| Origin type / host | Quick create may ask for App Service, custom host, etc. |
| Caching / WAF | Enable as required; configure security policy and route |

AFD is global; origin resources have regions. A profile can host multiple endpoints.

### Step 2 — Create origin group and origins

Front Door profile → Origin groups → Add → `og-web` → Add an origin.

| Origin group setting | Meaning |
|---|---|
| Name | Logical pool of backends |
| Session affinity | Stick a client to an origin when necessary |
| Health probes | HTTPS / HEAD or GET / `/health` / interval; endpoint must respond successfully |
| Sample size / successful samples | Number of recent probes and success threshold used to determine health |
| Additional latency | Allowed latency difference in milliseconds for eligible origins |
| Origins | Origin endpoints with priority, weight, host and ports |

| Origin field | Example |
|---|---|
| Name / type | `origin-us` / App Service or custom |
| Host name | `web-us.azurewebsites.net` |
| Origin host header | `web-us.azurewebsites.net` (backend expected HTTP Host) |
| HTTP/HTTPS ports | 80 / 443 |
| Certificate subject name validation | Enabled; backend TLS certificate must match origin hostname |
| Priority | 1 = primary; 2 = failover, when priority 1 unavailable |
| Weight | 1000; distributes eligible traffic between origins of same priority/latency eligibility |
| Enabled | Yes |
| Private Link | Premium only, supported origin; select target, region, subresource, approve connection at origin |

Add `origin-eu` using `web-eu.azurewebsites.net`, priority 1 for active-active or 2 for failover.

**Origin selection:** Healthy → lowest numeric priority → latency eligibility → weight. Session affinity may keep existing clients on selected healthy origins.

### Step 3 — Create route (mandatory to carry traffic)

Front Door manager → endpoint → Add route:

```text
Name:                     route-web
Endpoint:                 web-prod
Domains:                  default endpoint domain (and custom domains later)
Patterns to match:        /*
Accepted protocols:       HTTP, HTTPS
Redirect HTTP to HTTPS:   Enabled
Origin group:             og-web
Forwarding protocol:      HTTPS only
Origin path:              blank unless rewrite/prefix required
Caching:                  enabled only for suitable cacheable content
Rule sets:                optional URL/header processing
```

**Which URL?** Front Door profile → Overview / Front Door manager → endpoint hostname, e.g. `https://web-prod-<generated-suffix>.z01.azurefd.net/`. Copy actual generated URL; don't construct it manually. Origin URL is not the intended public entry once AFD configured.

### BGP / anycast / latency — interview answer

- BGP chooses network routes to IP prefixes; it cannot select healthy HTTP origins by URL, terminate TLS, cache content or apply WAF rules.
- AFD announces shared edge IP prefixes using anycast; internet routing takes the client to an appropriate nearby edge. The edge then proxies HTTP to the selected origin; origin selection is separate from BGP.
- Direct access can also use BGP and edge routers, but if destination is a US server, the TCP/TLS session typically spans the long distance to the US. AFD terminates client connections at an edge and uses Microsoft's backbone and reusable origin connections.

| Illustrative India → US case | Direct | Through AFD |
|---|---|---|
| Client connection RTT | ~200 ms to US | ~20 ms to nearby edge |
| TCP + TLS | Long-distance handshake RTTs | Short edge handshake RTTs; separate origin connection |
| Dynamic request | Travels to US origin | Still travels to US if that origin selected; backbone/connection reuse may help |
| Cached response | US origin or other cache | Can be served at edge, avoiding origin trip |
| Origin failure | App/DNS must handle | AFD health probes and origin failover |

Numbers are illustrative, not measured or guaranteed. AFD cannot eliminate distance for uncached origin requests; it may add overhead for clients already close to origin.

### Step 4 — Custom domain

Front Door profile → Domains → Add → `www.contoso.com` → select DNS management type → AFD-managed certificate or BYOC (Key Vault certificate where supported).

1. Copy validation TXT **record name and value** from domain validation screen (not a TXT file).
2. Public authoritative DNS → add TXT such as `_dnsauth.www` = generated validation token → wait for Approved.
3. Public DNS → add CNAME `www` → actual `*.azurefd.net` endpoint hostname.
4. Front Door → Domains → associate custom domain with endpoint and route → ensure HTTPS certificate deployed.
5. Test `https://www.contoso.com`. For root/apex domain use supported alias/flattening method rather than ordinary CNAME at apex.

**Memory:** TXT proves ownership; CNAME directs traffic; association tells AFD which route serves the domain; certificate enables TLS.

## 21. Azure DNS and Private DNS zones

### Record types

| Type | Purpose / example |
|---|---|
| A | Name → IPv4: `app` → 10.1.1.4 |
| AAAA | Name → IPv6 |
| CNAME | Alias → another DNS hostname |
| MX | Mail exchanger + preference (lower preferred) |
| TXT | Verification, SPF, arbitrary text |
| NS | Authoritative name servers / delegation (public DNS) |
| SOA | Zone authority and administrative metadata |
| PTR | Reverse IP → hostname in reverse lookup zone |
| SRV | Service target + port + priority + weight |
| CAA | Which certificate authorities can issue certificates (public DNS) |

Record support differs between Azure DNS public and private zones. Private DNS zones are Azure resources, not subnets or VNets; VNet links control visibility to Azure-provided DNS.

### Create private DNS zone → record → VNet link

1. Portal → Private DNS zones → Create → Subscription + RG + zone name `privatelink.blob.core.windows.net` → Review + create (global resource).
2. Zone → Recordsets → Add → Name `ktclusterstorage` → Type A → TTL e.g. 300 seconds → IP `10.2.2.5` → Save.
3. Zone → Virtual network links → Add → link name `link-vnet-a` → select subscription + VNet-A → auto registration Disabled for PE zone → Create.
4. Prefer PE → DNS configuration → private DNS zone group: associates PE with zone and manages relevant A records automatically. Do not create a duplicate manual record for the same PE.

### Peered VNet example

```text
VNet-A: 10.2.0.0/16     Storage blob PE: 10.2.2.5
VNet-B: 10.3.0.0/16     VM-B: 10.3.1.4
VNet-A ↔ VNet-B: peering, virtual network access enabled
Zone: privatelink.blob.core.windows.net
A record: ktclusterstorage → 10.2.2.5
```

- VNet peering provides network reachability; it does not share private DNS zone links automatically.
- If both VNets use Azure-provided DNS, link the zone to **both** VNets (or use central resolver architecture below).
- VM-B resolves the normal storage FQDN `ktclusterstorage.blob.core.windows.net` → public CNAME to `ktclusterstorage.privatelink.blob.core.windows.net` → private A record `10.2.2.5`.
- VM-B then connects over peering to 10.2.2.5:443; PE connects to Storage via Private Link. Storage authentication/RBAC remains separate.
- If zone only linked to A, B may resolve public IP or fail depending on DNS configuration; peering alone does not fix it. If custom DNS configured, forward relevant queries to a resolver that can see zone.

```text
nslookup ktclusterstorage.blob.core.windows.net
Test-NetConnection ktclusterstorage.blob.core.windows.net -Port 443
```

**Remember:** Azure-provided DNS `168.63.129.16` is a platform virtual IP, not a DNS server that on-prem clients can directly query over VPN/ER.

## 22. Azure DNS Private Resolver — hybrid DNS

**Memory:** On-prem → INBOUND endpoint; Azure → OUTBOUND endpoint + forwarding ruleset. Resolver changes DNS resolution, not application packet routing.

### Step 1 — Create resolver

Portal → DNS private resolvers → Create:

```text
Subscription / RG:  rg-network-hub
Name:               dnspr-hub
Region:             same region as hub VNet
Virtual network:    vnet-hub (10.0.0.0/16)
```

Managed DNS service; no DNS VM required. Prepare two dedicated subnets (one per endpoint), delegate to `Microsoft.Network/dnsResolvers`:

```text
snet-dns-in:   10.0.10.0/28
snet-dns-out:  10.0.11.0/28
```

/28 minimum for each endpoint, up to /24 per supported subnet range. No unrelated workloads; cannot reuse a subnet for multiple endpoints.

### On-prem → Azure private service (inbound)

1. DNS private resolver → Inbound endpoints → Add:
   - Name `in-hub`, subnet `snet-dns-in`, IP allocation Static/Dynamic; use static IP e.g. `10.0.10.4` for stable conditional forwarder.
2. Private DNS zone `privatelink.blob.core.windows.net` → Virtual network links → Add → **vnet-hub** (resolver VNet). Zone may exist in another RG/subscription; link is what matters.
3. Zone → A record `ktclusterstorage` → storage PE IP `10.2.2.5` (prefer automatic PE DNS zone group).
4. Ensure ExpressRoute private peering **or** S2S VPN provides connectivity from on-prem to resolver inbound IP and separately to storage PE. Allow UDP and TCP 53 to inbound IP, TCP 443 to PE; verify routing/firewalls/peering.
5. On-prem DNS (e.g. Windows DNS Manager → Conditional Forwarders → New Conditional Forwarder) → zone `blob.core.windows.net` → master IP `10.0.10.4` → Save. Use public service suffix for Azure PE resolution; repeat for other required service suffixes.

```text
On-prem client → On-prem DNS → VPN/ER → Inbound endpoint 10.0.10.4
                                            ↓
                                 Azure DNS → linked private zone
                                            ↓
                                  answer: 10.2.2.5
On-prem client → VPN/ER → Storage PE 10.2.2.5:443 (separate data flow)
```

**Same VNet required?** A private DNS zone does not live inside a VNet. Link it to the resolver's VNet for direct resolution through that inbound endpoint. PE can be in another reachable VNet; no need to colocate the PE or zone resource with resolver. A separate resolver/forwarding path is also possible.

### Azure → on-prem DNS (outbound)

1. DNS private resolver → Outbound endpoints → Add → name `out-hub` → `snet-dns-out` (dedicated delegated subnet). No inbound listener IP to configure on an outbound endpoint.
2. Portal → DNS forwarding rulesets → Create:
   - Subscription, RG, name `rules-hub`, region same as outbound endpoint.
   - Select DNS private resolver `dnspr-hub` and outbound endpoint `out-hub` (may be shown as outbound endpoint selection directly).
3. Ruleset → Rules → Add:

```text
Rule name:       corp-onprem
Domain name:     corp.contoso.com.   (DNS suffix, trailing dot where required)
Destination IP:  172.16.10.10       (on-prem DNS)
Destination port:53
Second target:   172.16.10.11:53     (optional redundant DNS server)
Rule state:      Enabled
```

4. Ruleset → Virtual network links → Add → link VNet(s) whose Azure-provided DNS queries should use these rules (hub and/or spokes as designed).
5. Ensure outbound subnet has reachability to on-prem DNS via ER/VPN; allow UDP/TCP 53; on-prem DNS must host/resolve `corp.contoso.com`.

```text
Azure VM → Azure-provided DNS → linked ruleset (corp.contoso.com.)
         → outbound endpoint → VPN/ER → on-prem DNS → 172.16.20.5
Azure VM → VPN/ER → 172.16.20.5 (application traffic)
```

**Ruleset link ≠ private zone link.** Zone link exposes zone records; ruleset link enables conditional forwarding. If a VNet uses custom DNS, the ruleset is not automatically applied to those custom DNS queries; configure forwarding explicitly.

### 100 spokes + 20 zones: central DNS architecture

| Approach | Configuration count (illustrative) |
|---|---|
| Directly link each zone to each spoke | 100 × 20 = 2,000 zone links |
| Hub resolver + spoke custom DNS | 20 hub zone links + 100 spoke DNS settings; no 2,000 links |
| Hub resolver + distributed forwarding | 20 hub zone links + 100 spoke ruleset links + approximately 20 forwarding rules for zone suffixes (plus any required on-prem suffixes) |

**Option A — centralized custom DNS:** Link all 20 zones to hub VNet → configure each spoke VNet DNS server to hub inbound endpoint IP → peer/routably connect spokes to hub → renew DHCP/restart clients where needed. Link on-prem forwarding ruleset to hub for hybrid DNS if needed. Every DNS query may traverse hub inbound endpoint.

**Option B — Azure-provided DNS + ruleset:** Link 20 zones to hub → create rules forwarding relevant Azure service suffixes to hub inbound VIP → link ruleset to 100 spoke VNets in same region → keep spoke Azure-provided DNS. Matching queries go via outbound endpoint to hub inbound endpoint. **Never link a ruleset that forwards to hub's own inbound endpoint to that hub VNet** (loop risk); use a separate on-prem forwarding ruleset for hub if necessary.

- Ruleset supports up to 500 VNet links and 1,000 rules under documented limits; regional scope and DNS query throughput must be planned. Use additional resolver instances/regions for scale and resilience.
- DNS success does not imply spoke-to-spoke reachability: hub peering is not transitive; use direct peering or routed hub/NVA architecture for application traffic as needed.

### DNS error codes (one line each)

| RCODE / symptom | Meaning |
|---|---|
| NOERROR (0) | Query succeeded; may have no answer records (NODATA) |
| FORMERR (1) | Malformed DNS query |
| SERVFAIL (2) | Resolver/server failed to resolve; check forwarding, DNSSEC, upstream, loops |
| NXDOMAIN (3) | Queried DNS name does not exist |
| NOTIMP (4) | Requested operation not implemented |
| REFUSED (5) | DNS server refuses query due to policy/permissions |
| Timeout | No response (not an RCODE); check UDP/TCP 53, routing, DNS server health |

## 23. ExpressRoute (ER)

**Memory:** VNet + GatewaySubnet → ER Gateway; Circuit + Provider + Private Peering (BGP) → Connection linking gateway and circuit.

**Purpose:** Private connectivity between on-premises WAN and Microsoft network through a connectivity provider (or ExpressRoute Direct). Not an internet VPN; traffic is not IPsec-encrypted by default. BGP exchanges routes. Private peering reaches VNet private IPs; Microsoft peering reaches supported Microsoft public services under its own routing requirements.

### Step 1 — VNet and gateway subnet

Portal → Virtual networks → Create → region + name `vnet-hub` + CIDR `10.0.0.0/16` → Subnets → Add:

```text
Name: GatewaySubnet   (exact reserved name)
Address: 10.0.255.0/27   (/27 or larger recommended; size for future gateways)
```

Only gateway resources use this subnet; avoid attaching NSG or unsupported UDRs to GatewaySubnet. Example CIDRs must not overlap on-prem address space.

### Step 2 — ExpressRoute virtual network gateway

Portal → Virtual network gateways → Create:

| Field | Meaning / example |
|---|---|
| Subscription / RG / name | `ergw-hub` |
| Region | Same as VNet |
| Gateway type | ExpressRoute (not VPN) |
| SKU | Standard/HighPerformance/UltraPerformance or zone-redundant ErGw SKUs; scalable SKU where available; choose throughput, availability and FastPath needs |
| VNet | `vnet-hub` (uses GatewaySubnet) |
| Public IP | Create/select if required by selected SKU/workflow; not an internet VPN endpoint |
| Availability zones / scale units | As supported by gateway SKU |

Gateway is the VNet-side attachment for circuits. The provider circuit may be ordered in parallel.

### Step 3 — Create circuit and order provider connectivity

Portal → ExpressRoute circuits → Create:

| Field | Meaning |
|---|---|
| Name / RG / region | `erc-hyd`; region for circuit resource management |
| Port type | Provider or ExpressRoute Direct (different provisioning workflow) |
| Provider | Contracted connectivity provider |
| Peering location | Physical Microsoft/provider interconnect metro; distinct from Azure VNet region |
| Bandwidth | Contracted circuit capacity, e.g. 1 Gbps; supported options vary |
| SKU / tier | Local, Standard, Premium — geographical reach and limits differ |
| Billing / metering | Metered or Unlimited as supported by SKU/location |
| Resiliency options | Choose supported redundancy/location design |

After creation → Circuit Overview → Service key → share securely with selected provider to provision connectivity. Wait for provider status `Provisioned` and circuit status `Enabled`. Service key is a provisioning identifier, not the VPN shared key or BGP authentication key.

### Step 4 — Private peering / BGP

Circuit → Peerings → Azure private peering → configure (provider may manage these settings in L3 service):

| Field | Example / source |
|---|---|
| Peer ASN | 65010 — organization's/provider's BGP ASN, agreed with provider |
| Primary IPv4 subnet | 192.168.100.0/30 — primary point-to-point BGP link |
| Secondary IPv4 subnet | 192.168.100.4/30 — secondary redundant BGP link |
| VLAN ID | 200 — agreed with provider; same peering VLAN across redundant links |
| Shared key | Optional BGP MD5 authentication, coordinate both ends |
| IPv6 | Separate supported IPv6 peering prefixes if required |

- Customer/provider network team supplies nonoverlapping transit prefixes, ASN, VLAN and routing details; Microsoft-side BGP ASN is 12076.
- IPv4 example: primary customer `.1`, Microsoft `.2`; secondary customer `.5`, Microsoft `.6`. Configure both BGP sessions on CE/provider routers; verify actual details against circuit.
- Peering prefixes are link networks, not workload/on-prem LAN ranges. Advertise on-prem prefixes using BGP; receive Azure VNet prefixes after gateway connection.

### Step 5 — Link circuit to VNet gateway

Virtual network gateway → Connections → Add (or Circuit → Connections → Add):

```text
Name: conn-er-hub
Connection type: ExpressRoute
Virtual network gateway: ergw-hub
ExpressRoute circuit: erc-hyd
Routing weight: 100 (example; higher preferred for competing ER connections)
FastPath: optional, supported gateway/circuit combinations
Authorization: circuit owner authorization key if connecting across applicable subscriptions
```

**FastPath:** Bypasses gateway in supported data paths to improve performance; gateway still required for control plane.

```text
On-prem LAN → CE/provider → Primary/Secondary MSEE BGP peers
             → ER circuit → ER gateway (or FastPath data path) → VNet workloads
```

Verify: Provider provisioned → BGP peers up → learned/advertised routes → gateway connection status → effective VM routes → DNS + TCP connectivity. Two BGP links in a circuit protect link/router failure; separate circuits/peering locations protect against broader failure domains.

## 24. Site-to-Site VPN

**Memory:** VNet + GatewaySubnet → VPN Gateway → Local Network Gateway (remote site definition) → Connection + PSK → configure on-prem VPN device.

### Step 1 — VNet

Portal → Virtual networks → Create → `vnet-hub` / `10.0.0.0/16` → create `GatewaySubnet` /27 or larger recommended (e.g. `10.0.255.0/27`). Avoid overlap with on-prem. If ER and VPN coexist, plan subnet size and both gateway resources.

### Step 2 — Virtual network gateway

Portal → Virtual network gateways → Create:

| Field | Meaning / example |
|---|---|
| Name / region | `vpngw-hub`, same region as VNet |
| Gateway type | VPN |
| VPN type | Route-based recommended; policy-based for specific legacy supported scenarios |
| SKU / generation | VpnGw1AZ or suitable SKU/generation; determines throughput, tunnels, BGP and features |
| Virtual network | vnet-hub; uses GatewaySubnet |
| Public IP | Standard public IP for supported current SKUs; create/select per workflow |
| Active-active | Two gateway instances/public IPs and tunnels if enabled; configure both on-prem |
| Configure BGP | Optional; ASN (e.g. Azure default 65515), BGP peering IP settings as needed |
| Availability zone | Zone-redundant where supported |

### Step 3 — Local network gateway (LNG)

Portal → Local network gateways → Create:

```text
Name: lng-office
Region / RG: as required
Endpoint: IP address or supported FQDN
Remote VPN device public IP: 203.0.113.10
Address spaces: 172.16.0.0/16 (on-prem LAN prefixes)
BGP settings: enable if needed; remote ASN 65010 + remote BGP peer IP
```

**Why LNG?** Azure needs to know the remote VPN endpoint and what networks exist behind it. LNG is an Azure configuration object, not a deployed router. For BGP, dynamic prefixes are learned from peer; include required remote BGP reachability/configuration as documented.

### Step 4 — Connection

VPN gateway → Connections → Add:

| Field | Example / purpose |
|---|---|
| Name | `conn-office` |
| Connection type | Site-to-site (IPsec) |
| Virtual network gateway | `vpngw-hub` (Azure side) |
| Local network gateway | `lng-office` (on-prem side) |
| Authentication | Shared key (PSK); use strong secret agreed by both teams |
| IKE protocol | IKEv2 preferred where supported |
| Enable BGP | Match intended gateway/LNG settings |
| IPsec/IKE policy | Default or custom matched encryption/integrity/DH/PFS/lifetimes |
| DPD timeout / connection mode | Defaults or supported requirements (route-based) |
| NAT rules / traffic selectors | Optional for supported scenarios; e.g. overlapping networks with NAT |

### Step 5 — On-prem firewall/router

Configure an IPsec/IKE tunnel with Azure VPN gateway public IP as remote peer; use the **same PSK you configured**, not a key automatically generated by Azure.

```text
Local peer:     203.0.113.10
Remote peer:    actual Azure VPN gateway public IP
Local network:  172.16.0.0/16
Remote network: 10.0.0.0/16
IKE/IPsec:      match connection policy
PSK:            same secret on both sides
Routing:        static routes via tunnel or BGP
```

Allow IKE UDP 500, NAT-T UDP 4500 and ESP (IP protocol 50) where applicable; permit intended application traffic after decryption. Verify tunnel/SA status and routes. PSK must be stored securely.

| | ExpressRoute | S2S VPN |
|---|---|---|
| Path | Provider/private circuit | Usually public internet |
| Encryption | Not IPsec by default | IPsec encrypted |
| Routing | BGP required for peering | Static prefixes or BGP |
| Remote representation | Circuit + peering | Local network gateway |
| Cost/performance | Provider + circuit + gateway; more predictable path | Gateway + internet; path variability |

**Without BGP:** Azure uses LNG address prefixes to choose the connection; on-prem configures corresponding static routes to Azure VNet through tunnel. No need for dynamic route exchange.

**ER + VPN backup:** With both connected and equivalent prefixes, Azure prefers ER; configure on-prem local preference consistently and verify BGP/failover behavior. Longest-prefix matches and route policies can change the chosen path.

## 25. Azure Firewall

**Memory:** VNet + AzureFirewallSubnet + Firewall + IP + Policy + Rules + UDR + Logs.

### Step 1 — Network and firewall

1. Portal → VNet → Subnets → Add `AzureFirewallSubnet` (exact name), `/26` or larger, e.g. `10.0.1.0/26`.
2. If SKU/deployment requires management NIC or forced tunneling, add `AzureFirewallManagementSubnet` `/26` or larger and separate management public IP. Basic requires management NIC; Standard/Premium support it. Management NIC/subnet/public IP are firewall deployment properties, not rule policy.
3. Portal → Firewalls → Create:

| Field | Example / purpose |
|---|---|
| Subscription / RG / name / region | `fw-hub`, same region as VNet |
| Tier | Basic (simpler filtering), Standard (FQDN/network rules, threat intelligence), Premium (TLS inspection, IDPS, URL filtering) |
| Firewall management | Firewall Policy recommended |
| Policy | Create/select `fwp-hub`, compatible tier |
| VNet | `vnet-hub`, AzureFirewallSubnet |
| Public IP | Create/select Standard static PIP for internet egress/ingress as applicable |
| Management NIC | Enable/configure when required; management subnet + PIP |
| Zones | Choose supported zone-resilient deployment |

4. Note firewall private IP from Overview (e.g. `10.0.1.4`), public IP (`203.0.113.20` example); enable Diagnostic settings → Log Analytics.

### Step 2 — Firewall Policy and rule collection groups

Portal → Firewall Policies → Create → name + region + tier + optional parent policy + DNS/threat intelligence/IDPS/TLS settings as supported → Create → associate policy with firewall.

```text
Firewall Policy: fwp-hub
  └─ Rule Collection Group: rcg-workloads (priority 200)
       ├─ DNAT collection: rc-dnat (priority 100, DNAT)
       │    └─ Rule: publish-web
       ├─ Network collection: rc-net (priority 200, Allow)
       │    └─ Rule: allow-sql
       └─ Application collection: rc-app (priority 300, Allow)
            └─ Rule: allow-storage
```

Portal → Firewall Policy → Rule collection groups → Add → name/priority → Add rule collection → collection name/type/priority/action → add individual rules (portal may expose collections on Rules page).

| Field | DNAT | Network rule | Application rule |
|---|---|---|---|
| Use | Inbound publishing / translation | L3/L4 IP, port, protocol filtering | L7 HTTP(S)/supported app FQDN filtering |
| Example rule | publish-web | allow-sql | allow-storage |
| Source | 198.51.100.10 (trusted client) | 10.1.1.0/24 | 10.1.1.0/24 |
| Protocol | TCP | TCP | HTTPS |
| Destination | FW public IP 203.0.113.20 | SQL private IP 10.2.1.4 | ktclusterstorage.blob.core.windows.net |
| Port | 443 | 1433 | 443 |
| Translated destination | 10.2.2.10:8443 | N/A | N/A |
| Collection action | DNAT | Allow | Allow |

- Network rules can also use supported FQDNs for TCP/UDP with DNS proxy enabled; use application rules for HTTP(S) host-based filtering.
- Application rule checks HTTP Host or TLS SNI for HTTPS without TLS inspection. Premium TLS inspection enables deeper supported inspection; requires appropriate CA/certificate trust setup.
- Policy DNS settings → DNS proxy Enable if needed; configure upstream DNS resolution (e.g. private resolver) and clients to use firewall proxy where required.

### Rule processing order

```text
Threat intelligence deny (if configured/applicable)
    ↓
DNAT rules → Network rules → Application rules → implicit deny
```

- Rule types evaluated in this order regardless of collection/group priority. Within each rule type, parent policy takes precedence over child; lower numeric group and collection priorities first.
- Matching DNAT translates and permits the flow; no separate allow network rule needed for that same DNAT flow. Matching network rule can prevent application rule evaluation; don't allow broad TCP 443 if FQDN filtering is required.
- Stateful firewall allows corresponding return traffic. Premium IDPS can additionally alert/block according to configured inspection mode.

### Packet flow — Internet → Azure VM (DNAT + SNAT)

Example uses documentation public IPs and illustrative source ports. Azure Firewall inbound DNAT also translates the source to a firewall private IP, so backend does not see original client IP in this flow.

| Stage | Source | Destination |
|---|---|---|
| Client → firewall | 198.51.100.10:53000 | 203.0.113.20:443 |
| Firewall → web VM | Firewall private IP:translated port (if needed) | 10.2.2.10:8443 |
| VM → firewall | 10.2.2.10:8443 | Firewall private IP:corresponding port |
| Firewall → client | 203.0.113.20:443 | 198.51.100.10:53000 |

Backend NSG must allow translated traffic from firewall private IP range; check server listener on 8443. Firewall reverses translation on return. L4 DNAT does not insert `X-Forwarded-For`; use appropriate HTTP proxy architecture if app needs original client IP, and trust headers only from trusted proxies.

### Packet flow — VM → Internet (outbound SNAT)

| Stage | Source | Destination |
|---|---|---|
| VM → firewall | 10.1.1.4:51000 | 198.51.100.50:443 |
| Firewall → Internet | 203.0.113.20:allocated port | 198.51.100.50:443 |
| Return to firewall | 198.51.100.50:443 | 203.0.113.20:allocated port |
| Firewall → VM | 198.51.100.50:443 | 10.1.1.4:51000 |

Network rules normally SNAT outbound public destinations, not RFC1918/RFC6598 destinations (configurable private ranges). Application rules proxy and SNAT even for private destinations. Exact source IP/port varies with firewall instance and NAT configuration; NAT Gateway integration or forced tunneling can change internet egress IP.

### Step 3 — UDR to force traffic through firewall (VM → Internet / private endpoint)

**Why UDR?** Creating a firewall/policy does not redirect packets automatically. Azure system routes may send traffic directly to Internet, peered VNet or PE. UDR selects firewall as next hop; firewall policy then decides allow/deny.

Portal → Route tables → Create `rt-app` → Routes → Add:

| Route name | Destination | Next hop type | Next hop IP |
|---|---|---|---|
| default-via-fw | 0.0.0.0/0 | Virtual appliance | 10.0.1.4 |
| storage-via-fw | 10.2.2.5/32 | Virtual appliance | 10.0.1.4 |

Route table → Subnets → Associate → VNet + **source workload/integration subnet**, e.g. `snet-app` (`10.1.1.0/24`). Do not associate blindly with GatewaySubnet or AzureFirewallSubnet.

For private endpoint inspection:

1. VNet hosting PE → Subnets → PE subnet → Network policy for private endpoints → enable Route tables (or both route tables + NSG).
2. Source subnet → associate route table containing PE `/32` or supported overriding prefix to firewall. `0.0.0.0/0` alone does not override specific PE route.
3. Firewall Policy → Application collection → allow HTTPS to storage FQDN (preferred for supported HTTP/S scenarios; SNAT keeps return symmetric). For network rules, plan SNAT/return path to avoid bypass/asymmetry.
4. Firewall must resolve storage hostname to PE IP via private DNS; source client must resolve same destination. Ensure firewall can reach PE and peering permits forwarded traffic as needed.
5. Check VM NIC → Effective routes / Network Watcher Next hop → firewall private IP; test TCP 443; inspect firewall logs and target RBAC.

```text
VM 10.1.1.4 → UDR → Firewall 10.0.1.4 → PE 10.2.2.5 → Storage
```

**Memory:** DNS determines destination IP; UDR determines next hop; firewall rule determines permission; RBAC determines data access.

## 26. Azure Service Bus

**Memory:** Namespace → Queue OR Topic → Subscription → Filter; Producer sends, Consumer receives and completes.

| Queue | Topic + subscription |
|---|---|
| One logical message consumed by one competing receiver | Each matching subscription gets its own message copy |
| Work distribution / commands | Pub/sub for independent business processes |
| `orders` → one worker | `order-events` → billing + shipping + audit |

### Step 1 — Create namespace

Portal → Service Bus → Create:

| Field | Meaning |
|---|---|
| Subscription / RG / region | `rg-messaging`, supported region |
| Namespace name | `sb-orders-prod` (globally unique; generates `sb-orders-prod.servicebus.windows.net`) |
| Pricing tier | Basic: queues only; Standard: queues/topics and advanced messaging; Premium: dedicated messaging capacity, private networking and higher predictable performance |
| Messaging units | Premium capacity units; size to workload |
| Networking | Public/selected networks/private endpoint where supported (Premium for private endpoint) |
| Local authentication | Disable SAS/shared-key auth when all clients support Entra RBAC |
| Zone redundancy | As supported by tier/region |

Namespace holds entities; it is not itself a queue or topic.

### Step 2 — Create queue

Service Bus namespace → Entities → Queues → + Queue:

| Field | Example / meaning |
|---|---|
| Name | `orders` |
| Max queue size | 1 GB or other supported capacity; stored messages quota, not individual message limit |
| Default message TTL | 1 day; expires messages after configured lifetime (message TTL can be shorter) |
| Lock duration | 1 minute; exclusive PeekLock processing window, renewable by client |
| Max delivery count | 10; repeated failed/abandoned deliveries move message to DLQ when limit exceeded |
| Dead lettering on expiration | Enable to retain expired messages in DLQ instead of dropping them |
| Duplicate detection | Enable at creation where supported; tracks MessageId within history window to discard duplicates |
| Sessions | Enable for grouped ordered processing by SessionId; consumer must support sessions |
| Partitioning | Optional where supported; distributes entity load |
| Auto delete on idle | Deletes inactive entity after configured period, not same as message TTL |
| Forward messages / DLQ | Optional forwarding to supported same-namespace entities |

**PeekLock:** Receive → process → Complete (delete); Abandon → retry; DeadLetter → DLQ; lock expiry → eligible for redelivery. ReceiveAndDelete removes on receipt and risks loss if processing fails. Design idempotent consumers; duplicate detection is not exactly-once end-to-end processing.

### Step 3 — Topic and subscription

Service Bus namespace → Entities → Topics → + Topic:

```text
Name: order-events
Max topic size: 1 GB (example)
Default message TTL: 1 day
Duplicate detection: Enabled (if needed; choose history window)
Partitioning / ordering / auto-delete: as supported/required
```

Topic → Subscriptions → + Subscription:

| Field | Meaning / example |
|---|---|
| Name | `shipping` |
| Default message TTL | 1 day (bounded by topic/message TTL) |
| Lock duration | 1 minute |
| Max delivery count | 10 |
| Dead-letter on expiration | Enabled if expired messages must be inspected |
| Dead-letter on filter evaluation exceptions | Optional; catches filter evaluation failures |
| Sessions | Require only when producer uses SessionId and ordered processing needed |
| Forward to / dead-letter forward to | Optional destination entity |
| Auto delete on idle | Optional lifecycle control |

Create additional subscriptions `billing`, `audit` as required. Receivers read from **subscription**, not directly from topic.

### Step 4 — Configure subscription rules / filters

Topic → Subscriptions → `shipping` → Filters → Add filter/rule (or use CLI/SDK):

```text
Rule name: shipping-created
Filter type: SQL filter
Expression: eventType = 'OrderCreated' AND region = 'IN'
Optional SQL action: SET department = 'shipping'
```

- Producer must set `eventType` and `region` as **application properties**, not merely fields inside JSON body. SQL filters inspect message properties, not message body.
- Remove default `$Default` TrueFilter when only filtered messages should arrive; otherwise it still matches everything. Use correlation filter for simple equality matches.
- Filters apply to new messages; not retroactive to copies already queued.

### Step 5 — Where producer / consumer input and output are configured

**Not in the queue/topic itself.** Configure application code, Function trigger/output binding, Logic App connector or other integration. Namespace defines broker; sender and receiver configure entity paths and authentication.

| Component | Sender (order app) | Receiver (shipping app) |
|---|---|---|
| Namespace | sb-orders-prod.servicebus.windows.net | Same |
| Entity | `order-events` | `order-events` + subscription `shipping` |
| Credential | Managed Identity / Entra credential | Managed Identity / Entra credential |
| RBAC | Azure Service Bus Data Sender | Azure Service Bus Data Receiver |
| Operation | Send message + MessageId + application properties | Receive → process → Complete |

Queue variant: both use `orders`, no subscription. Use AMQP (5671 TLS) or AMQP over WebSockets (443), depending on client/network. Service Bus Explorer can test send/receive in portal if permissions/network allow.

## 27. Azure Event Grid — Storage → Azure Function

**Memory:** Event source → System Topic → Event Subscription (filter + endpoint) → Event handler. Event Grid delivers notification, not full blob contents.

### Step 1 — Prepare source and handler

1. Portal → Storage accounts → Create/select `ktclusterstorage` → Containers → create `incoming`.
2. Portal → Function App → Create → RG + name + region + hosting plan + runtime + host storage as required.
3. Deploy function `ProcessBlobEvent` with **Event Grid trigger** (SDK/template). Enable Function App managed identity and grant Storage Blob Data Reader if code must read the uploaded blob. Configure Function outbound VNet integration/private DNS if storage is private.

### Step 2 — Create event subscription

Storage account → Events → + Event Subscription (creates/uses system topic for storage resource):

| Field | Example / meaning |
|---|---|
| Name | `sub-process-csv` |
| Event schema | Event Grid Schema or CloudEvents, match function binding |
| System topic name | `st-storage-events` (if prompted; represents storage source) |
| Event types | `Microsoft.Storage.BlobCreated` |
| Endpoint type | Azure Function |
| Endpoint | Select subscription → RG → Function App → slot if applicable → `ProcessBlobEvent` |
| Subject begins with | `/blobServices/default/containers/incoming/blobs/` |
| Subject ends with | `.csv` |
| Advanced filters | Optional event data filters, e.g. storage API operation where needed |
| Retry policy | Event TTL and max delivery attempts |
| Dead-letter destination | Optional storage container; configure authorization if needed |

Create → confirm endpoint and delivery configuration. For locked-down networks, verify Event Grid push delivery supports the handler networking/authentication design; function VNet integration alone does not expose inbound delivery.

### Step 3 — Test

```text
Upload incoming/orders.csv
  → Storage publishes BlobCreated event
  → Event Grid system topic
  → Subscription filters match .csv and incoming container
  → Azure Function invoked with event metadata (subject, event ID, blob URL)
  → Function uses SDK + MI to read actual blob and process it
```

- Event Grid uses at-least-once delivery; duplicates and out-of-order delivery possible. Use event ID/blob version/ETag as appropriate for idempotency.
- Event subscription is where source event and destination are linked. Function code is where business logic resides. For Event Grid trigger, no polling loop is required.
- Alternative: event-based Blob trigger is a distinct Azure Functions binding; follow its own setup rather than mixing trigger types.

## 28. Azure Event Hubs

**Memory:** Namespace → Event Hub → Partitions → Consumer Group → Consumer application + Checkpoint store.

**Use:** High-throughput telemetry, logs, streaming events; append-only partitioned log. Reading does not delete events; retention governs expiry. Ordering is per partition, not across the entire hub.

### Step 1 — Create namespace

Portal → Event Hubs → Create:

| Field | Meaning / example |
|---|---|
| Subscription / RG / name | `rg-logging`, `eh-network-prod` (globally unique) |
| Region | Workload/availability requirement |
| Pricing tier | Basic/Standard (throughput units), Premium (processing units), Dedicated (capacity units); feature/limit differences |
| Capacity | e.g. Standard 1 TU initially; namespace capacity shared across hubs |
| Auto-inflate | Standard: automatically increases TU count up to configured maximum when demand requires; does not automatically scale back down |
| Maximum TUs | e.g. 5; budget and throughput planning |
| Networking | Public/private access and firewall as supported by tier |
| Local authentication | Disable SAS when Entra-only access is feasible |
| Zone redundancy | As supported |

Namespace FQDN: `eh-network-prod.servicebus.windows.net` (same DNS suffix as Service Bus; different service/API).

### Step 2 — Create Event Hub entity

Event Hubs namespace → Entities → Event Hubs → + Event Hub:

| Field | Example / meaning |
|---|---|
| Name | `firewall-logs` |
| Partition count | 4; independent ordered streams and parallelism; ability to increase later depends on tier |
| Cleanup policy | Delete (age-based expiry) or Compact (retain latest event per key, supported tiers; tombstone cleanup) |
| Retention | 3 days example on supported Standard configuration; limits vary by SKU and cleanup policy |
| Capture | Optional automatic export to Blob Storage/ADLS Gen2, configured with destination, interval, size and authorization |
| Status | Active / supported disabled states |

**Partition key:** Producer can set e.g. `firewall-id` so events with same key map to same partition, preserving order within that partition. Avoid uneven hot partitions. Consumers may replay while data is retained.

### Step 3 — Create consumer group

Event Hubs namespace → Event Hubs → `firewall-logs` → Consumer groups → + Consumer group → `security-monitoring` → Create.

- `$Default` group exists automatically; use separate groups for independent applications (e.g. security, analytics) so each has its own logical reading position.
- Consumer group is not a destination IP, queue, running process or webhook. Creating it alone does not receive events.
- Within one group, coordinated processors typically allocate partitions among active instances; extra consumers beyond partition count may be idle. Use a shared checkpoint store for coordinated processing, and separate checkpoint state per group.

### Step 4 — Where to configure producer details

**At the producer/source application** or supported Azure service integration (not under Consumer groups).

Example for Azure Firewall diagnostic logs:

1. Azure Firewall → Diagnostic settings → Add diagnostic setting.
2. Select supported firewall log categories.
3. Destination → Stream to an event hub → choose subscription, namespace, hub `firewall-logs`, and required authorization policy/configuration for diagnostic settings.
4. Save. For a custom application, use Event Hubs SDK or Kafka/AMQP-compatible integration and grant Azure Event Hubs Data Sender.

### Step 5 — Where to configure consumer details (important interview question)

**In the consumer application**, Azure Functions trigger configuration, Stream Analytics input, or another supported receiver (not on the Event Hub consumer group blade).

| Consumer setting | Example |
|---|---|
| Fully qualified namespace | `eh-network-prod.servicebus.windows.net` |
| Event hub name | `firewall-logs` |
| Consumer group | `security-monitoring` |
| Authentication | Managed Identity / Entra credential |
| RBAC | Azure Event Hubs Data Receiver at required scope |
| Checkpoint store | Blob container `eh-checkpoints` (for coordinated SDK processing) |
| Checkpoint permissions | Storage Blob Data Contributor at checkpoint container |
| Starting position | Earliest (`-1` in Python SDK example) or latest, when no existing checkpoint |
| Output destination | SIEM / database / storage, configured in consumer code or connector |

**Python SDK consumer — minimal interview skeleton** (install `azure-eventhub`, `azure-identity`, `azure-eventhub-checkpointstoreblob`; assumes MI/Entra credential and reachable resources):

```python
from azure.identity import DefaultAzureCredential
from azure.eventhub import EventHubConsumerClient
from azure.eventhub.extensions.checkpointstoreblob import BlobCheckpointStore

credential = DefaultAzureCredential()
checkpoint_store = BlobCheckpointStore(
    blob_account_url="https://checkpointstorage.blob.core.windows.net",
    container_name="eh-checkpoints",
    credential=credential,
)
client = EventHubConsumerClient(
    fully_qualified_namespace="eh-network-prod.servicebus.windows.net",
    eventhub_name="firewall-logs",
    consumer_group="security-monitoring",
    credential=credential,
    checkpoint_store=checkpoint_store,
)

def on_event(partition_context, event):
    print(event.body_as_str())  # replace with successful durable processing
    partition_context.update_checkpoint(event)

with client:
    client.receive(on_event=on_event, starting_position="-1")
```

- Checkpoint after successful processing; in production consider batching, retries, idempotency and appropriate error handling. Checkpoint stores position, not event payloads. Existing checkpoints override starting position for corresponding partitions.
- Azure Functions alternative: configure Event Hubs trigger with event hub name, consumer group and connection setting; identity-based connection setting uses namespace FQDN (e.g. `EventHubConnection__fullyQualifiedNamespace`). Function host manages trigger checkpointing using its configured storage; output configured separately.
- Stream Analytics alternative: job → Inputs → Add stream input → Event Hub → namespace/entity/group/auth → query → Outputs → Start.

### Service Bus vs Event Grid vs Event Hubs

| | Service Bus | Event Grid | Event Hubs |
|---|---|---|---|
| Memory | Reliable work/commands | Event notification/routing | Streaming telemetry/logs |
| Example | Process order | Blob created → function | Firewall logs → SIEM |
| Entity | Queue / topic / subscription | Topic / event subscription | Hub / partition / consumer group |
| Consumption | Receiver pulls, completes | Push delivery in system topic example | Consumer reads stream / checkpoints |
| After processing | Completed message removed | Delivery acknowledged | Event retained until cleanup |
| Replay | DLQ/resend or app design | Not a retained event stream in this example | Within retention window |
| Filtering | Topic subscription rules on properties | Event type/subject/advanced filter | Consumer-side filtering of events |

---

## 29. Additional rapid interview drill

| Question | Memory answer |
|---|---|
| App Service integration vs PE? | Outbound vs inbound; separate subnets; delegation on integration, PE policies on PE subnet. |
| NSG on PE subnet not blocking? | Enable PE NSG network policies and check priority/source/destination. |
| AFD vs App Gateway? | Global edge reverse proxy vs regional VNet reverse proxy. |
| Front Door origin group vs route? | Backend selection pool vs domain/path-to-pool mapping. |
| Custom domain TXT vs CNAME? | Ownership validation vs traffic routing; associate domain with route. |
| BGP alone replaces AFD? | No; BGP routes packets, AFD handles L7 routing, TLS, caching and failover. |
| Does AFD remove India-US latency? | No; reduces edge connection overhead/cache hits avoid origin, dynamic requests still travel. |
| VNet peering shares private DNS? | No; zone links or central resolver. |
| Resolver inbound vs outbound? | On-prem queries Azure vs Azure forwards queries to on-prem. |
| Need ER AND VPN for resolver? | No; any suitable routed connectivity is sufficient. |
| 100 spokes × 20 zones? | 20 hub zone links + spoke custom DNS or forwarding ruleset links. |
| ER service key vs VPN PSK? | Circuit provisioning identifier vs tunnel authentication secret. |
| ER private peering needs BGP? | Yes; redundant sessions. |
| VPN without BGP? | LNG prefixes + static on-prem routes. |
| Why LNG? | Defines remote VPN endpoint and routing details. |
| Firewall rule order? | DNAT → Network → Application → Deny. |
| DNAT backend sees client IP? | Azure Firewall DNAT also SNATs to firewall private IP. |
| Firewall created; traffic bypasses? | Check UDR association on source subnet, effective routes and PE network policies. |
| Queue vs topic? | One competing receiver vs one copy per matching subscription. |
| Topic subscription gets all messages despite filter? | Check/remove default TrueFilter. |
| Service Bus filter reads JSON body? | No; filters use message metadata/properties. |
| Event Grid delivers full blob? | No; metadata event; function reads blob separately. |
| Event Hub consumer group receives automatically? | No; run consumer app/trigger with namespace, hub, group, auth and checkpoint config. |
| Event Hub checkpoint removes message? | No; stores read position, retention controls cleanup. |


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

### Additional references (sections 19–29)

- [App Service VNet integration](https://learn.microsoft.com/en-us/azure/app-service/overview-vnet-integration) · [App Service private endpoints](https://learn.microsoft.com/en-us/azure/app-service/networking/private-endpoint) · [Private endpoint network policies](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy)
- [Front Door creation](https://learn.microsoft.com/en-us/azure/frontdoor/create-front-door-portal) · [Origins](https://learn.microsoft.com/en-us/azure/frontdoor/how-to-configure-origin) · [Routing methods](https://learn.microsoft.com/en-us/azure/frontdoor/routing-methods) · [Traffic acceleration](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-traffic-acceleration) · [Custom domains](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-add-custom-domain)
- [Private DNS VNet links](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links) · [DNS Private Resolver overview](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview) · [Endpoints and rulesets](https://learn.microsoft.com/en-us/azure/dns/private-resolver-endpoints-rulesets) · [Resolver architecture](https://learn.microsoft.com/en-us/azure/dns/private-resolver-architecture) · [Resolver throughput planning](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-scale-qps)
- [ExpressRoute private peering and gateway connection](https://learn.microsoft.com/en-us/azure/expressroute/configure-expressroute-private-peering) · [Circuits and peering](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-circuit-peerings) · [S2S VPN portal tutorial](https://learn.microsoft.com/en-us/azure/vpn-gateway/tutorial-site-to-site-portal) · [Gateway configuration](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpn-gateway-settings)
- [Firewall creation and policy](https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal-policy) · [Rule processing](https://learn.microsoft.com/en-us/azure/firewall/rule-processing) · [Firewall packet flow (including DNAT)](https://learn.microsoft.com/en-us/azure/firewall/packet-capture) · [SNAT behavior](https://learn.microsoft.com/en-us/azure/firewall/snat-private-range) · [Firewall inspection design](https://learn.microsoft.com/en-us/azure/networking/design-guide/azure-firewall) · [PE route policies](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy)
- [Service Bus namespace/queue](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-create-namespace-portal) · [Topics and subscriptions](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-tutorial-topics-subscriptions-portal) · [Filter examples](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-filter-examples) · [Duplicate detection](https://learn.microsoft.com/en-us/azure/service-bus-messaging/enable-duplicate-detection)
- [Event Grid subscription creation](https://learn.microsoft.com/en-us/azure/event-grid/subscribe-through-portal) · [Azure Functions Event Grid trigger](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos)
- [Event Hubs creation](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-create) · [Event Hub properties](https://learn.microsoft.com/en-us/azure/event-hubs/configure-event-hub-properties) · [Auto-inflate](https://learn.microsoft.com/en-us/azure/event-hubs/enable-auto-inflate) · [Consumer SDK quickstart](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-python-get-started-send) · [Azure Functions Event Hubs trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-trigger)

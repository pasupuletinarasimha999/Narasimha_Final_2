# Azure Interview – Quick Memorize Notes

> Short points only. ⚠️ = a correction to your original notes or a common interview trap.

---

## 1. Service Principal (SP)

**Why?**
- It is an identity for an **app, script or pipeline** (not a human) to log in to Azure.
- No user password is shared. Access is limited by RBAC roles.
- Used by: CI/CD (GitHub, Azure DevOps), Terraform, scripts, tools running **outside Azure**.

**Creation steps**
1. Portal → **Entra ID** → **App registrations** → **New registration** → Name: `app01` → Register
   - This creates the **App object** (the blueprint) and the **Service Principal** (the identity in your tenant).
   - Note the **Tenant ID** and the **Client (Application) ID**.
2. ⚠️ **App registrations → app01 → Certificates & secrets** → New client secret → description + expiry → Add
   - **Copy the Value right away. It is shown only once.**
3. ⚠️ Role is assigned at the **resource scope**, not in Entra ID:
   - Subscription / RG / Resource → **Access control (IAM)** → Add role assignment → Role: **Contributor** → Members: *User, group, or service principal* → select `app01` → Review + assign

**Login needs:** Tenant ID + Client ID + Secret (or a certificate, or a federated credential).

---

## 2. Why Managed Identity (MI) if we already have SP?

| Service Principal | Managed Identity |
|---|---|
| You create, store and **rotate the secret** | **No secret**. Azure handles the credentials |
| A secret can leak (code, config, logs) | Nothing to leak |
| Secret expires, so the app can break | Credential rotates automatically |
| Works from anywhere (GitHub, on-prem) | Works **only for Azure resources** |
| Manual cleanup | System-assigned is deleted with the resource |

**Justification line:** *"For Azure-to-Azure access, MI removes secret management, so it is more secure and needs no maintenance. SP is still needed for things outside Azure, like GitHub, on-prem or 3rd-party tools."*

---

## 3. Managed Identity Types

| | System-assigned | User-assigned |
|---|---|---|
| Created | By enabling it on the resource | As a separate Azure resource |
| Lifecycle | Deleted with the resource | Independent |
| Sharing | 1 identity ↔ 1 resource | 1 identity ↔ many resources |
| Principal ID | Unique per resource | Same ID across all resources it is attached to |
| Use case | Single app needs access | Many VMs/apps need the same access, or pre-created RBAC |

**System-assigned example (App Service → Key Vault)**
1. Portal → App Service → **Identity** → System assigned → **Status: On** → Save (gives an Object/Principal ID)
2. Portal → Key Vault → **Access control (IAM)** → Add role assignment → **Key Vault Secrets User** → Members: *Managed identity* → select the App Service → Save
   - ⚠️ **Key Vault Reader** = reads metadata only, **not secret values**. To read secrets use **Key Vault Secrets User**.
   - This works only if the vault uses the **Azure RBAC** permission model. With the old *Access policy* model, add an access policy (Get, List) instead.

**User-assigned example**
1. Portal → **Managed Identities** → Create → Sub, RG, Region, Name → Create
2. Managed Identity → **Azure role assignments** → Add role (scope + role)
3. Portal → App Service → **Identity** → **User assigned** tab → **+ Add** → select the identity

---

## 4. Custom Role

**Steps:** Portal → Subscription / RG → **Access control (IAM)** → + Add → **Add custom role**
- **Basics:** Name, Description, Baseline permissions → *Clone a role / Start from scratch / Start from JSON*
- **Permissions:** + Add permissions / Exclude permissions (Actions, DataActions)
- **Assignable scopes:** subscription / RG
- **JSON:** review or edit → **Review + create**

**Template (CLI format: `az role definition create --role-definition role.json`)**
```json
{
  "Name": "Custom VM Operator",
  "IsCustom": true,
  "Description": "Can start, stop and restart VMs only",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": ["/subscriptions/<sub-id>"]
}
```
- **Actions** = control plane (manage the resource)
- **DataActions** = data plane (read the blob or secret data)
- **NotActions** = removes permissions from Actions (it is not a deny)

**RBAC Inheritance**
- **Additive:** When multiple roles are assigned to a user, their permissions are combined. Example: Reader + Contributor = Contributor permissions at the same scope.
- **Inheritance:** Permissions assigned at a parent scope are inherited by all child scopes. Example: Reader at Subscription level provides read access to all Resource Groups and resources within it.
- **Scope:** Permissions apply only to the assigned scope and its descendants. Example: Contributor on RG1 allows resource management in RG1 but not in RG2.
- **Combined Example:** Reader at Subscription + Contributor at RG1 = Read access across the subscription and create, modify, and delete access within RG1.
- **Exception:** Deny assignments can override allowed RBAC permissions, and Azure Policy can restrict resource operations.

**Owner = Manage(create/delete/update) + Assign Roles | Contributor = Manage(create/delete/update) | Reader = View**

### Management Plane vs Data Plane

- **Management Plane:** Controls the Azure resource itself. Example: Create a Storage Account, configure networking, change redundancy or delete the Storage Account.
- **Management Plane Roles:** Owner, Contributor and Reader.
- **Data Plane:** Controls access to the data stored inside an Azure resource. Example: Read, upload, modify or delete blobs.
- **Data Plane Roles:** Storage Blob Data Reader, Storage Blob Data Contributor and Storage Blob Data Owner.
- **Example:** A user with Owner access to a Storage Account can manage its configuration but cannot directly read blobs using Microsoft Entra authentication.
- **Solution:** Assign Storage Blob Data Reader for read-only access or Storage Blob Data Contributor for read, write and delete access.
- **Important:** An Owner can assign themselves a data-plane role, but Owner alone does not grant direct blob data access through Entra authentication.

**Remember:** Management Plane = Manage the resource | Data Plane = Access the data inside the resource.


### Azure RBAC Important CLI Commands

| Purpose | Command |
| --- | --- |
| List all roles | `az role definition list` |
| List custom roles | `az role definition list --custom-role-only true` |
| View specific role | `az role definition list --name "Contributor"` |
| Create custom role | `az role definition create --role-definition role.json` |
| Update custom role | `az role definition update --role-definition role.json` |
| Delete custom role | `az role definition delete --name "CustomRole"` |
| List role assignments | `az role assignment list --all` |
| Check user permissions | `az role assignment list --assignee <user-id> --all` |
| Assign role | `az role assignment create --assignee <user-id> --role "Reader" --scope <scope>` |
| Remove role assignment | `az role assignment delete --assignee <user-id> --role "Reader" --scope <scope>` |
| List provider operations | `az provider operation show --namespace Microsoft.Storage` |
| Check current identity | `az account show` |
---

## 5. Key Vault

**Create:** Portal → Key vaults → Create

| Tab | Key options |
|---|---|
| **Basics** | Sub, RG, Name (globally unique), Region, **Pricing tier**: Standard / Premium (HSM-backed keys), **Soft delete** (always on, 7–90 days retention), **Purge protection** (cannot purge until retention ends; cannot be turned off once on) |
| **Access configuration** | Permission model: **Azure RBAC (recommended)** / Vault access policy. Resource access: VMs for deployment, ARM template deployment, Azure Disk Encryption |
| **Networking** | Public access: All networks / Selected networks / Disabled. **Private endpoint**. Allow trusted Microsoft services |
| **Tags** | Owner, env, cost center |
| **Review + create** | Validate → Create |

**Stores:** Secrets, Keys, Certificates.
**Common roles:** Key Vault Administrator, Secrets Officer, **Secrets User**, Crypto User, Certificates Officer, Reader.


### Key Vault Permission Models

Azure Key Vault supports two permission models for data-plane access:

- **Azure RBAC:** Uses Azure role assignments to control access to secrets, keys and certificates. Example: Assign Key Vault Secrets User to a Managed Identity to retrieve secrets.
- **Vault Access Policy (Legacy):** Uses individual access policies to grant specific permissions such as Get, List, Set and Delete.
- **Important:** If Key Vault uses the Access Policy model, Azure RBAC data-plane roles will not authorize secret retrieval.

### Secure AKS to Key Vault Integration

- **Recommended Approach:** Microsoft Entra Workload Identity with Azure Key Vault Secrets Store CSI Driver.
- **Workload Identity:** Allows AKS pods to authenticate to Azure resources without storing client secrets or passwords.
- **OIDC Issuer:** Allows Microsoft Entra ID to validate Kubernetes service account tokens.
- **User-Assigned Managed Identity:** Provides an Azure identity for the application running inside AKS.
- **Federated Identity Credential:** Establishes trust between the Kubernetes Service Account and Managed Identity using Issuer, Subject and Audience.
- **CSI Driver:** Retrieves secrets from Azure Key Vault and mounts them as files inside the pod.
- **SecretProviderClass:** Defines the Key Vault name, identity and secrets to retrieve.
- **RBAC:** Assign Key Vault Secrets User to the Managed Identity when the vault uses Azure RBAC.
- **Network Security:** Use Private Endpoint and Private DNS to access Key Vault privately.

  ### Implementation Steps

  1. Enable AKS OIDC Issuer.
  2. Enable AKS Workload Identity.
  3. Enable Key Vault Secrets Store CSI Driver.
  4. Create a User-Assigned Managed Identity.
  5. Assign Key Vault Secrets User to the Managed Identity.
  6. Create a Federated Identity Credential with Issuer, Subject and Audience.
  7. Create a Kubernetes Service Account.
  8. Annotate the Service Account with `azure.workload.identity/client-id`.
  9. Add the pod label `azure.workload.identity/use: "true"`.
  10. Create SecretProviderClass with Key Vault and Managed Identity details.
  11. Configure the CSI volume and mount it inside the pod.
  12. Validate network connectivity, DNS resolution and secret retrieval.

### Azure App Service Integration with Key Vault

- **Managed Identity:** Allows App Service to authenticate to Key Vault without storing credentials.
- **RBAC:** Assign `Key Vault Secrets User` to the Managed Identity if Key Vault uses Azure RBAC.
- **Key Vault Reference:** Allows App Service to retrieve secrets directly from Key Vault through application settings.
- **VNet Integration:** Enables outbound private connectivity from App Service to Key Vault through a Private Endpoint.
- **Private DNS:** Resolves the Key Vault hostname to its private IP address.

  ### Implementation Steps

  1. Enable System-Assigned or User-Assigned Managed Identity on App Service.
  2. Assign Key Vault Secrets User to the Managed Identity.
  3. Create the required secret in Key Vault.
  4. Navigate to App Service → Settings → Environment variables.
  5. Add an application setting with the Key Vault reference.
  6. Configure the identity for Key Vault references if using User-Assigned Managed Identity.
  7. Configure VNet Integration, Private Endpoint and Private DNS for private connectivity.
  8. Validate DNS, routing and secret retrieval.

  ### Example Application Setting

  ```plaintext
  Name: DB_PASSWORD
  Value: @Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/db-password/)
  ```

### Azure Storage Account Encryption with Customer-Managed Key (CMK)

  1. Create an Azure Key Vault.
  2. Ensure Soft Delete and Purge Protection are enabled.
  3. Create a supported RSA or RSA-HSM encryption key.
  4. Configure a System-Assigned or User-Assigned Managed Identity on the Storage Account.
  5. Assign `Key Vault Crypto Service Encryption User` to the Managed Identity.
  6. Navigate to Storage Account → Security + networking → Encryption.
  7. Select Customer-managed keys.
  8. Select the Key Vault, encryption key and Managed Identity.
  9. Validate key permissions and network accessibility.
  10. Configure a Key Vault rotation policy and automatic key version updates.

### Customer-Managed Key (CMK) Rotation

- **Key Rotation:** Creates a new version of an existing encryption key in Azure Key Vault.
- **Version-Specific Reference:** Uses a specific key version. Requires manually updating the dependent service to use the new version.
- **Versionless Reference:** References the key without specifying a version, allowing supported Azure services to automatically adopt newer versions.
- **Rotation Policy:** Defines when Key Vault should automatically generate a new key version.
- **Previous Key Versions:** Must remain enabled and accessible until all dependent services have successfully transitioned to the new version.

### Version-Specific vs Versionless Reference

| Feature | Version-Specific | Versionless |
| --- | --- | --- |
| Key version | Fixed version | Automatically adopts newer versions where supported |
| Rotation adoption | Manual | Automatic |
| Configuration update | Required | Not required |
| Control | Higher manual control | Reduced operational overhead |

### Example Key References

- **Version-Specific:** `https://myvault.vault.azure.net/keys/storage-key/version123`
- **Versionless:** `https://myvault.vault.azure.net/keys/storage-key`


---

## 6. Private Endpoint – VNet to Storage (full flow)

**Step 1 – VNet + subnets**
- Portal → Virtual networks → Create → Name `vnet-01`, address space `10.0.0.0/16`
- Subnets: `snet-vm 10.0.1.0/24`, `snet-pe 10.0.2.0/24` (dedicated to private endpoints)

**Step 2 – Storage account** → create (see section 7) → Networking: public access **Disabled**

**Step 3 – Private endpoint**
- Storage → Networking → **Private endpoint connections** → + Private endpoint
- Name, Region → Resource: the storage account → **Sub-resource: blob** → VNet `vnet-01`, Subnet `snet-pe` → **Integrate with private DNS zone: Yes** → Create
- The PE gets a NIC with a private IP, for example `10.0.2.4`

**Step 4 – DNS**
- Private DNS zone: `privatelink.blob.core.windows.net`
- **A record:** `mystorageacc` → `10.0.2.4`
- **Virtual network link:** zone ↔ `vnet-01` (and every VNet that must resolve it)
- Resolution: `mystorageacc.blob.core.windows.net` → CNAME `mystorageacc.privatelink.blob.core.windows.net` → A `10.0.2.4`

**Does the VM, DB and PE need to be in the same subnet?** ⚠️ **No.**
- A PE is just a private IP in the VNet. Any subnet in the **same VNet** can reach it (routes are system-wide).
- **Peered VNet** can also reach it, if:
  1. The private DNS zone is **linked to the peered VNet** too (or a central DNS / DNS Private Resolver is used)
  2. NSG / firewall allows the traffic
- On-prem can reach it via VPN/ExpressRoute plus DNS forwarding.
- Best practice is a **dedicated PE subnet**, for clean NSG rules and IP planning.
- Peering is **not transitive** (A↔B, B↔C does **not** mean A↔C).

---

## 7. Storage Account

**Create:** Portal → Storage accounts → Create

| Tab | Options |
|---|---|
| **Basics** | Sub, RG, Name (3–24 chars, lowercase + numbers, globally unique), Region, **Performance**: Standard (HDD) / Premium (SSD: block blobs, file shares, page blobs), **Redundancy**: LRS/ZRS/GRS/GZRS (+ RA-) |
| **Advanced** | Require secure transfer (HTTPS), Allow anonymous blob access, Enable storage account key access, Default to Entra auth in portal, **Minimum TLS 1.2**, Permitted scope for copy, **Hierarchical namespace (ADLS Gen2)**, SFTP, NFS v3, Cross-tenant replication, **Default access tier: Hot / Cool / Cold**, Large file shares |
| **Networking** | Public access: All networks / Selected VNets & IPs / Disabled. Private endpoint. **Routing preference**: Microsoft network / Internet |
| **Data protection** | Point-in-time restore, Soft delete (blobs, containers, file shares), Versioning, Change feed, Version-level immutability |
| **Encryption** | **MMK** (Microsoft-managed key) / **CMK** (customer key in Key Vault), CMK scope (Blobs & files only / All services), **Infrastructure encryption** (double encryption; set at creation only) |
| **Tags → Review + create** | |

### Storage account types
| Type | Use |
|---|---|
| **Standard general-purpose v2** | Default. Blob, File, Queue, Table, ADLS |
| **Premium block blobs** | Low latency, high transaction count |
| **Premium file shares** | Enterprise file shares, SMB + NFS |
| **Premium page blobs** | VM disks (unmanaged) |

(Legacy: GPv1, BlobStorage. Upgrade them to GPv2.)

### Redundancy
| Type | Copies | Where | Survives |
|---|---|---|---|
| **LRS** | 3 | 1 datacenter | Disk/rack failure (11 nines) |
| **ZRS** | 3 | 3 Availability Zones | Datacenter (zone) failure (12 nines) |
| **GRS** | 6 | LRS primary + **LRS secondary** (paired region) | Region failure (16 nines) |
| **GZRS** | 6 | ZRS primary + **LRS secondary** | Zone + region failure |
| **RA-GRS** | same as GRS | + **read access on secondary** | |
| **RA-GZRS** | same as GZRS | + **read access on secondary** | |

- ⚠️ **The secondary region is always LRS**, even in GZRS or RA-GZRS.
- ⚠️ In RA-GRS / RA-GZRS the **secondary is READ-ONLY** (`<name>-secondary.blob.core.windows.net`). You cannot write to it until failover.
- Copy to the secondary is **asynchronous**, so some data loss (RPO usually under 15 min) is possible.
- Failover: customer-initiated (or Microsoft-managed). After failover the account becomes LRS in the new primary.

### Blob access tiers
| Tier | Min days kept | Use | Note |
|---|---|---|---|
| **Hot** | none | Frequent access | Highest storage cost, lowest access cost |
| **Cool** | **30** | Infrequent | |
| **Cold** | **90** | Rare | |
| **Archive** | **180** | Long-term backup | **Offline**. Rehydrate first: Standard up to 15 hrs, High priority under 1 hr |

- Deleting or moving before the minimum days = **early deletion charge**.
- Archive is set at blob level only (not the account default).

---

## 8. Lifecycle Management

**Steps:** Storage account → **Data management** → **Lifecycle management** → + Add a rule
- **Details:** Rule name, Scope (all blobs / limit with filters), Blob type (Block / Append), Subtype (Base blobs / Snapshots / Versions)
- **Base blobs:** *If* last modified (or last accessed) **more than X days ago** → *Then* move to cool / cold / archive / delete
- **Filter set:** prefix, e.g. `logs/`, blob index tag
- Runs **once a day**. A new rule can take **up to 24–48 hrs** to take effect.

**Example rule**
```json
{
  "rules": [{
    "name": "logs-tiering",
    "enabled": true,
    "type": "Lifecycle",
    "definition": {
      "filters": { "blobTypes": ["blockBlob"], "prefixMatch": ["logs/"] },
      "actions": {
        "baseBlob": {
          "tierToCool":    { "daysAfterModificationGreaterThan": 30 },
          "tierToArchive": { "daysAfterModificationGreaterThan": 90 },
          "delete":        { "daysAfterModificationGreaterThan": 365 }
        },
        "snapshot": { "delete": { "daysAfterCreationGreaterThan": 90 } }
      }
    }
  }]
}
```

---

## 9. SAS Token

**Steps:** Storage → Security + networking → **Shared access signature**
- **Allowed services:** Blob / File / Queue / Table
- **Allowed resource types:** Service / Container / Object
- **Permissions:** Read, Write, Delete, List, Add, Create, Update, Process, Immutable storage, Permanent delete
- **Start & expiry date/time**
- **Allowed IP addresses** (single IP or range)
- **Allowed protocols:** HTTPS only / HTTPS and HTTP
- **Signing key:** key1 / key2 → **Generate SAS and connection string**

**SAS types**
| Type | Signed with | Note |
|---|---|---|
| **User delegation SAS** | Entra ID credentials | **Most secure**. Blob only |
| **Service SAS** | Account key | One service |
| **Account SAS** | Account key | Many services |

- To revoke: use a **stored access policy** (service SAS) or **rotate the key**.

---

## 10. Private Endpoint per Sub-resource

⚠️ **Each sub-resource needs its own PE and its own DNS zone.**
- blob, file, queue, table, **dfs**, web → separate PE for each
- ADLS Gen2 needs **both blob and dfs** PEs (ADF, Synapse and Databricks call both endpoints)

---

## 11. Data Protection

| Feature | What it does |
|---|---|
| **Blob soft delete** | Deleted blob kept for 1–365 days, can be undeleted |
| **Container soft delete** | Deleted container kept for 1–365 days |
| **Blob versioning** | Every overwrite keeps the old version |
| **Point-in-time restore** | Restore block blobs to an earlier time (needs versioning + change feed + soft delete) |
| **Change feed** | Log of all blob changes |
| **Azure Backup** | Operational (local) / vaulted backup for blobs and file shares |
| **Immutability (WORM)** | Time-based retention / legal hold. Cannot modify or delete |
| **Resource lock** | **CanNotDelete** (read + modify allowed) / **ReadOnly**. Protects the **account**, not the data inside |

---

## 12. Storage Roles

**Control plane** (manage the account):
- **Owner / Contributor**. ⚠️ Contributor can *List keys*, which means indirect data access.
- **Storage Account Contributor**: manage the account, including keys
- **Reader**: view the config only, no data

**Data plane** (access the data):
| Role | Access |
|---|---|
| Storage Blob Data **Reader** | Read / list blobs |
| Storage Blob Data **Contributor** | Read / write / delete blobs |
| Storage Blob Data **Owner** | Full access + **set POSIX ACLs** (ADLS Gen2) |
| Storage File Data SMB Share Reader / Contributor / Elevated Contributor | File shares |
| Storage Queue Data Reader / Contributor / Message Sender / Message Processor | Queues |
| Storage Table Data Reader / Contributor | Tables |

---

## 13. DFS Endpoint / ADLS Gen2

- Enable **Hierarchical namespace** (at creation, or a one-way upgrade later). The account becomes **ADLS Gen2**.
- Two endpoints on the **same data**:
  - `blob.core.windows.net`: Blob API (flat, object style)
  - `dfs.core.windows.net`: Data Lake API (real **folders**, rename/move a directory in one step, **ACLs**)
- ⚠️ Better wording: *"Both endpoints read and write the same files. Directory operations and ACLs use **dfs**. Many tools and services still call **blob**, so for private access create PEs for both."*

---

## 14. Service Endpoint

**Steps**
1. Portal → VNet → **Subnets** → select the subnet → **Service endpoints** → add `Microsoft.Storage` → Save
2. Storage account → **Networking** → Firewall: *Enabled from selected virtual networks and IP addresses* → + Add existing VNet → select the VNet/subnet → Save

**Why service endpoint?**
- **Without:** VM traffic goes out with a **public source IP** to the storage public endpoint. The storage firewall can only allow by public IP, which is hard for private VMs.
- **With:** Traffic stays on the **Azure backbone**. Storage sees the **VNet/subnet identity**, so you can lock storage to that subnet only.
- Storage **still uses its public IP** (no private IP). Free.

| | Service Endpoint | Private Endpoint |
|---|---|---|
| IP of service | Public | **Private IP in your VNet** |
| On-prem / peered access | ❌ | ✅ |
| DNS change | No | Yes (private DNS zone) |
| Cost | Free | Paid (per hour + per GB) |
| Data exfiltration protection | Weak (whole service type) | Strong (one specific resource) |

---

## 15. Private DNS Zones per Service

| Service | Zone |
|---|---|
| Blob | `privatelink.blob.core.windows.net` |
| File | `privatelink.file.core.windows.net` |
| Queue | `privatelink.queue.core.windows.net` |
| Table | `privatelink.table.core.windows.net` |
| ADLS (dfs) | `privatelink.dfs.core.windows.net` |
| Static web | `privatelink.web.core.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Azure SQL | `privatelink.database.windows.net` |
| App Service / Functions | `privatelink.azurewebsites.net` |
| Data Factory | `privatelink.datafactory.azure.net` (portal: `privatelink.adf.azure.com`) |
| ACR | `privatelink.azurecr.io` |
| Cosmos DB (SQL) | `privatelink.documents.azure.com` |
| Service Bus / Event Hub | `privatelink.servicebus.windows.net` |
| AKS API | `privatelink.<region>.azmk8s.io` |
| Synapse SQL | `privatelink.sql.azuresynapse.net` |

---

## 16. App Service

**Create:** Portal → App Services → Create → Web App
| Tab | Options |
|---|---|
| **Basics** | Sub, RG, Name (`name.azurewebsites.net`), Publish: Code / Container, **Runtime stack** (.NET, Java, Node, Python, PHP), **OS** (Linux/Windows), Region, **App Service Plan** + pricing tier |
| **Database** | Optional DB creation |
| **Deployment** | Continuous deployment (GitHub Actions), basic auth on/off |
| **Networking** | Public access on/off. **VNet integration** (outbound). **Private endpoint** (inbound) |
| **Monitoring** | Application Insights |
| **Tags → Review + create** | |

**Key settings**
- **Environment variables:** App settings + Connection strings. Shown to the app as env vars. Key Vault reference: `@Microsoft.KeyVault(SecretUri=https://kv.vault.azure.net/secrets/db-pass/)`
- **Configuration:** stack version, 32/64-bit, **Always On**, **HTTPS only**, min TLS, FTP state, **ARR affinity** (sticky session), startup command
- **Backup:** Basic tier and up. Custom backup needs a storage account. Automatic backups on Standard and up
- **Identity:** system / user-assigned MI
- **Custom domains:** add domain → DNS **CNAME** (or A record + **TXT `asuid`** for verification) → bind TLS cert (free App Service Managed Cert, or a cert from Key Vault)
- **App Service Plan:** the compute behind the app. Tiers: Free, Shared, Basic, Standard, Premium v3, Isolated v2 (ASE)
- **Scale up** = bigger SKU (vertical: more CPU/RAM). **Scale out** = more instances (horizontal: manual or **autoscale rules**, Standard and up)
- **Deployment center:** source = GitHub / Azure DevOps / Bitbucket / Local Git / Container registry. **Deployment slots** (Standard and up) for blue-green and swap
- **Networking:**
  - **Inbound:** Access restrictions (IP/VNet rules), **Private endpoint** (app gets a private IP)
  - **Outbound:** **VNet integration**, needs a **dedicated subnet delegated to `Microsoft.Web/serverFarms`** (min /28, /26 recommended)

---

## 17. Azure Data Factory (ADF)

**ETL vs ELT**
- **ETL** = Extract → **Transform** (in a middle engine, e.g. ADF Data Flow / SSIS) → Load. Clean data reaches the target.
- **ELT** = Extract → Load raw → **Transform inside the target** (Synapse, Databricks, Snowflake). Better for big data and a cloud DW.

**Dependency chain (each needs the one before it)**
```
Integration Runtime → Linked Service → Dataset → Activity (in Pipeline) → Trigger
   (compute)          (connection)     (data shape/path)   (what to do)    (when)
```
- A **Linked Service** always runs "connect via IR". ⚠️ The default `AutoResolveIntegrationRuntime` already exists, so you only create an IR for private/on-prem/managed VNet access.
- A **Dataset** cannot exist without a Linked Service.
- A **Copy activity** cannot exist without a source dataset and a sink dataset.

**IR types**
| IR | Use |
|---|---|
| **Azure IR** | Cloud-to-cloud. Optional **Managed VNet** (private endpoints) |
| **Self-hosted IR** | On-prem or a private VNet. Install on a VM, register with an **auth key** |
| **Azure-SSIS IR** | Run SSIS packages |

**Fields to fill**
| Component | Fields |
|---|---|
| **IR** | Name, Type (Azure / Self-hosted), Region (auto-resolve or fixed), **Virtual network config (Managed VNet on/off)**, Data flow runtime (compute type, cores, TTL). Self-hosted: name → copy auth key → install on VM → register |
| **Linked service** | Name, **Connector** (Azure Blob / ADLS Gen2 / SQL …), **Connect via IR**, **Auth method** (account key, SAS, SP, system MI, user MI), Subscription + account name, **Test connection** |
| **Dataset (source/sink)** | Name, Connector type, **Format** (DelimitedText, Parquet, JSON …), Linked service, **File path** (container / folder / file), First row as header, Import schema, Parameters |
| **Pipeline – Copy activity** | **General:** name, timeout, retry · **Source:** source dataset, file path type (wildcard), recursive, filter by last modified, delete after copy · **Sink:** sink dataset, copy behavior (preserve hierarchy / flatten / merge), pre-copy script (SQL) · **Mapping:** column mapping · **Settings:** DIU, parallel copies, fault tolerance, staging |
| **Then** | Validate → Debug → **Publish** → **Trigger** (Schedule / Tumbling window / Storage event / Custom event) |

**ADF → Storage via Private Endpoint (short example)**
- **Option A – Managed VNet IR**
  1. ADF → Manage → Integration runtimes → New Azure IR → **Virtual network: Enable**
  2. ADF → Manage → **Managed private endpoints** → New → Azure Blob Storage → select the account
  3. Storage → Networking → **Private endpoint connections** → **Approve**
  4. Linked service → Connect via the Managed VNet IR. Traffic flow: ADF → managed PE → storage (no public internet)
- **Option B – Self-hosted IR**
  - SHIR on a VM in a VNet → storage has a PE in that VNet → private DNS resolves to `10.x` → data moves privately

---

## 18. ABAC (Attribute-Based Access Control)

- **Conditions** added on top of an RBAC role assignment (Blob / ADLS Gen2 / Queue data actions).
- **Steps:** Storage → IAM → Add role assignment → **Storage Blob Data Reader** → Members → **Conditions** tab → + Add condition → Action: *Read a blob* → Build expression → Save

**Example: user can read only `.csv` files in the `reports` container**
```
(
 (
  !(ActionMatches{'Microsoft.Storage/storageAccounts/blobServices/containers/blobs/read'}
    AND NOT SubOperationMatches{'Blob.List'})
 )
 OR
 (
  @Resource[Microsoft.Storage/storageAccounts/blobServices/containers:name] StringEquals 'reports'
  AND
  @Resource[Microsoft.Storage/storageAccounts/blobServices/containers/blobs:path] StringLike '*.csv'
 )
)
```
- Meaning: *"If the action is blob read, then allow only when container = reports AND file ends with .csv."*
- Other attributes you can use: **blob index tags** (e.g. `Project = Finance`), encryption scope, version ID.

---

## 19. Federated Credential (GitHub OIDC, no secret)

**Workflow**
1. **Entra ID → App registrations → New registration** → Name `gh-deploy-app` → Register (note Client ID, Tenant ID)
2. App → **Certificates & secrets** → **Federated credentials** → + Add credential
   - Scenario: *GitHub Actions deploying Azure resources*
   - Organization, Repository, **Entity type** (Branch / Environment / Pull request / Tag), Branch e.g. `main`, Credential name → Add
3. Subscription / RG → **IAM** → assign role (e.g. Contributor) to `gh-deploy-app`
4. GitHub repo → Settings → **Secrets and variables → Actions** → add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`
   - ⚠️ With federated credentials there is **no client secret** to create. (The old secret method stored the secret in `AZURE_CREDENTIALS`.)

**Workflow snippet**
```yaml
name: deploy
on:
  push:
    branches: [main]

permissions:
  id-token: write      # needed to request the OIDC token
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Azure login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Run Azure CLI
        run: az group list -o table
```

**What Entra ID stores and checks**
| Field | Value (GitHub) | Meaning |
|---|---|---|
| **Issuer** | `https://token.actions.githubusercontent.com` | Who issued the token |
| **Subject** | `repo:myorg/myrepo:ref:refs/heads/main` (or `:environment:prod`, `:pull_request`) | Which repo/branch/env is allowed |
| **Audience** | `api://AzureADTokenExchange` | Who the token is meant for |

**Flow:** GitHub creates a short-lived JWT → `azure/login` sends it to Entra → Entra checks **issuer + subject + audience** match → returns an Azure access token. If anything mismatches → `AADSTS70021` (no matching federated identity).

---

## 20. Azure Policy

**Flow:** Definition → (Initiative = group of definitions) → **Assignment** (scope) → Evaluation → Compliance → Remediation

**Steps**
1. Portal → **Policy** → Definitions → + Policy definition → Location (mgmt group/sub), Name, Category, **Policy rule JSON** → Save
2. Definition → **Assign** → Scope (MG / Sub / RG), Exclusions, Parameters, **Remediation** (needs a managed identity for DINE/Modify), Non-compliance message → Review + create

**Effects**
| Effect | What it does |
|---|---|
| **Deny** | Blocks create/update |
| **Audit** | Allows, marks non-compliant |
| **Append** | Adds fields (e.g. tags) |
| **Modify** | Adds/changes tags/properties (remediation possible) |
| **AuditIfNotExists** | Audits if a related resource is missing |
| **DeployIfNotExists (DINE)** | Deploys the missing resource (e.g. diagnostics) |
| **DenyAction** | Blocks actions, e.g. delete |
| **Disabled** | Turns the policy off |
| **Manual** | Manual attestation |

**Template – only allow certain regions**
```json
{
  "properties": {
    "displayName": "Allowed locations",
    "policyType": "Custom",
    "mode": "Indexed",
    "parameters": {
      "allowedLocations": { "type": "Array", "metadata": { "displayName": "Allowed locations" } }
    },
    "policyRule": {
      "if": {
        "not": { "field": "location", "in": "[parameters('allowedLocations')]" }
      },
      "then": { "effect": "deny" }
    }
  }
}
```
- Policy = **what resources look like** (compliance). RBAC = **who can do what**.

---

## 21. Azure Load Balancer (Layer 4)

**Create:** Portal → Load balancers → Create
- **Basics:** Sub, RG, Name, Region, **SKU: Standard** (Basic retired Sep 2025) / Gateway, **Type: Public / Internal**, Tier: Regional / Global
- → **Frontend IP** → **Backend pool** → **Inbound rules** (LB rules + inbound NAT rules) → **Outbound rules** → Tags → Create

| Item | Explanation |
|---|---|
| **Frontend IP** | The IP clients hit. Public IP (public LB) or private IP from a subnet (internal LB) |
| **Backend pool** | VMs / VMSS (NIC or IP based) in the **same VNet** that receive traffic |
| **Health probe** | TCP / HTTP / HTTPS, port, path, interval (default 5 s). Failed probe = no new flows to that VM |
| **LB rule** | Frontend IP:port → backend pool:port + protocol + probe + **session persistence** (None / Client IP / Client IP + protocol) + idle timeout (4–100 min) + TCP reset + **Floating IP** + outbound SNAT option |
| **Inbound NAT rule** | Port forward to a specific VM (e.g. `pip:50001` → VM1:3389) |
| **HA ports** | Internal LB only: all ports, all protocols (used for NVAs/firewalls) |

### Handshake + SSL: LB vs App Gateway
| | **Standard LB (L4)** | **Application Gateway (L7)** |
|---|---|---|
| TCP handshake | **Pass-through**. Client SYN → LB rewrites destination (DNAT) → **VM completes the 3-way handshake directly with the client** | **Two connections**: client ↔ AppGW, and AppGW ↔ backend |
| Source IP seen by VM | **Original client IP** | **AppGW private IP** (client IP is in `X-Forwarded-For`) |
| SSL termination | ❌ Not possible. **Cert lives on the VM**. TLS is end-to-end client ↔ VM | ✅ **Cert on the listener** (from Key Vault). Decrypts, inspects, routes. Optional **re-encrypt** to backend (end-to-end TLS) |
| Looks at | IP, port, protocol | URL, host, headers, cookies |

**VM crash scenario**
- **LB:** probe fails → VM marked unhealthy → **new flows** go to healthy VMs. **Existing TCP sessions to the dead VM break**. The client must reconnect and lands on a healthy VM.
- **AppGW:** probe fails (default 30 s interval × 3 unhealthy threshold) → VM removed from pool. In-flight requests get **502**. If **all** backends are down → **502 Bad Gateway** for every request. Use **connection draining** for planned removal.

### SNAT (Source NAT, outbound)
VMs with only a private IP use the LB's **public frontend IP** to reach the internet. The LB swaps the **source IP:port**.

| VM (private) | → Translated to (LB public IP) | Destination | Return traffic |
|---|---|---|---|
| 10.0.1.4 : 50001 | **20.10.10.10 : 1024** | 142.250.1.1 : 443 | 20.10.10.10:1024 → back to 10.0.1.4:50001 |
| 10.0.1.5 : 50001 | **20.10.10.10 : 1025** | 142.250.1.1 : 443 | 20.10.10.10:1025 → back to 10.0.1.5:50001 |
| 10.0.1.4 : 50002 | **20.10.10.10 : 1026** | 52.1.1.1 : 443 | → 10.0.1.4:50002 |

- The LB keeps a mapping table. The **unique port** tells it which VM gets the reply.
- 1 public IP = **~64,000 SNAT ports**. Running out (**SNAT exhaustion**) → outbound connections fail. Fix: more frontend IPs, connection reuse, or **NAT Gateway** (recommended for outbound).

**Why ping does not work:** SNAT maps **ports**. ICMP (ping) has **no ports**, and LB rules only forward **TCP/UDP**. So ping to the internet via LB outbound fails, and ping to the frontend does not reach the backend VM. Test with TCP instead: `Test-NetConnection -Port 443`, `curl`, `tcping`.

**Outbound rule (public LB):** Load balancer → Settings → **Outbound rules** → + Add
- Name, IP version, **Frontend IP**, **Protocol** (TCP / UDP / All), Idle timeout, **TCP reset**, **Backend pool**, **Port allocation** (default / manual), **Ports per instance** (or max number of backend instances)
- ⚠️ On the LB rule, set *Outbound SNAT* = **Use outbound rules** (turn off default SNAT)

**Why SNAT only on a public LB?**
- SNAT exists to translate a private IP to a **public IP** for internet access.
- An **internal LB** has a **private frontend**, so there is nothing public to translate to. Internal LB backends need **NAT Gateway / public IP / firewall** for internet access.

### Floating IP (Direct Server Return)
- **Normal:** LB changes the destination IP from the frontend IP to the VM IP.
- **Floating IP on:** LB **does NOT change the destination IP**. The packet reaches the VM with the **frontend IP** as destination.
- VM setup: add a **loopback interface with the frontend IP** (+ weak host model). The app binds to that IP.
- **Use cases:**
  - **Multiple apps on the same VM on the same port** (e.g. App1 on FE-IP1:443, App2 on FE-IP2:443 → both use backend port 443). Without floating IP, two rules **cannot reuse the same backend port**.
  - **SQL Always On availability group listener**, clustered apps
- **Steps:** LB rule → **Floating IP: Enabled** → configure the loopback IP inside the VM → allow the port in the OS firewall.

---

## 22. Application Gateway (Layer 7)

**Create:** Portal → Application gateways → Create
- **Basics:** Name, Region, **Tier: Standard v2 / WAF v2**, Autoscaling (min/max instances), Availability zones, HTTP/2, **VNet + dedicated subnet**
- **Frontends:** Public / Private / Both
- **Backends:** backend pool targets: IP / FQDN / VM / VMSS / App Service
- **Configuration:** Add **routing rule** = Listener + Backend targets
- **Tags → Review + create**

**Request flow**
```
Client → Frontend IP → Listener → Routing rule → Backend settings → Backend pool
```
| Component | Explanation |
|---|---|
| **Frontend IP** | Public/private IP the client connects to |
| **Listener** | Frontend IP + **port** + **protocol** (HTTP/HTTPS) + **SSL cert** + type: **Basic** (one site) / **Multi-site** (host names) |
| **Routing rule** | Links listener → backend. Type **Basic** or **Path-based** (URL path map) |
| **Backend settings** | Backend protocol/port, **cookie affinity**, **connection draining**, request timeout, **override host name**, custom probe, trusted root cert (end-to-end TLS) |
| **Backend pool** | The servers that serve the request |

**X-Forwarded headers:** the backend sees the AppGW IP, so AppGW adds:
- `X-Forwarded-For`: **original client IP** (and port)
- `X-Forwarded-Proto`: http / https
- `X-Forwarded-Port`, `X-Original-Host`
- Apps use these for logging, geo/IP checks and redirects.

**Why a separate subnet?**
- AppGW instances scale in and out and need many private IPs. Only AppGWs can live in that subnet. v2 → **/24 recommended**.

**Other services needing a dedicated subnet**
| Service | Subnet |
|---|---|
| VPN / **ExpressRoute** gateway | `GatewaySubnet` (exact name, /27+) |
| Azure Firewall | `AzureFirewallSubnet` (/26) (+ `AzureFirewallManagementSubnet`) |
| Bastion | `AzureBastionSubnet` (/26+) |
| Route Server | `RouteServerSubnet` |
| App Service VNet integration | Delegated `Microsoft.Web/serverFarms` |
| SQL Managed Instance | Delegated subnet |
| APIM (VNet mode), Databricks (2 subnets), Container Apps, NetApp Files, DNS Private Resolver | Dedicated / delegated |

**Host-based vs path-based rules**
- ⚠️ These are configured in the **Application Gateway**, **not the Azure Load Balancer** (an L4 LB cannot see host or URL).
- **Host-based:** **Listener** → type **Multi-site** → host names (`app1.contoso.com`, `app2.contoso.com`) → each listener has its own rule/pool
- **Path-based:** **Routing rule** → Backend targets → **Add multiple targets to create a path-based rule** → `/images/*` → pool A, `/api/*` → pool B, default → pool C

---

## 23. WAF Policy

**Create:** Portal → **Web Application Firewall policies** → Create
- **Basics:** Policy for: **Regional WAF (Application Gateway)** / Global WAF (Front Door). Sub, RG, Name, Location, **Policy state: Enabled**, **Policy mode: Detection** (log only) / **Prevention** (block)
- **Managed rules:** rule set **DRS 2.1** (or OWASP CRS 3.2) + **Bot Manager**. Disable or exclude specific rules (false positives)
- **Policy settings:** mode, request body inspection on/off, **max request body size**, **file upload limit**, **block response status code** (default 403), custom block response body, exclusions
- **Custom rules** → **Association** (AppGW / listener / path) → Review + create

**Custom rule:** Policy → Custom rules → + Add custom rule
- Name, Status, **Rule type: Match / Rate limit**, **Priority** (lower = evaluated first; custom rules run **before** managed rules)
- **Condition:** Match type (IP address / Geo location / String / Size), Match variable (RemoteAddr, RequestUri, RequestHeaders …), Operation (is / is not), Value
- **Then:** Allow / **Deny** / Log

**Sample: block all countries except India**
```json
{
  "name": "AllowOnlyIndia",
  "priority": 10,
  "ruleType": "MatchRule",
  "action": "Block",
  "matchConditions": [{
    "matchVariables": [{ "variableName": "RemoteAddr" }],
    "operator": "GeoMatch",
    "negationConditon": true,
    "matchValues": ["IN"]
  }]
}
```
- Rate limit example: more than 100 requests per minute from one client IP → **Block**.

---

## 24. Application Gateway HTTP Error Codes (one line each)

| Code | Meaning |
|---|---|
| **400** | Bad request. Bad header/URL, or HTTP sent to an HTTPS listener |
| **403** | Forbidden. **WAF blocked** it (check WAF logs) |
| **404** | No matching path/listener, or the backend returned 404 |
| **408** | Client was too slow sending the request |
| **413** | Request body or file is larger than the WAF / AppGW limit |
| **500** | Internal error on the backend or AppGW |
| **502** | **Bad Gateway**. Backend unhealthy, probe failing, NSG/UDR blocking, cert mismatch, DNS failure |
| **503** | Service unavailable. Backend overloaded or no capacity |
| **504** | **Gateway Timeout**. Backend did not reply within the request timeout (default 20 s) |

**502 checklist:** Backend health blade → NSG on AppGW subnet (allow **65200–65535** from `GatewayManager` for v2) → probe path/host → backend cert (CN/trusted root) → DNS of backend FQDN.

---

## 25. Integration Subnet vs Private Endpoint Subnet

| | **Integration subnet** (VNet integration) | **Private endpoint subnet** |
|---|---|---|
| Direction | **Outbound**: App Service / Function → into the VNet | **Inbound**: clients → service via a private IP |
| What lives there | Nothing visible. Subnet **delegated to `Microsoft.Web/serverFarms`** | PE NICs (storage, KV, SQL, the web app's own PE) |
| Shared? | One integration subnet per App Service plan. No other resources | Many PEs can share one subnet |
| Size | Min /28, **/26 recommended** (scale-out uses IPs) | Depends on how many PEs |
| Example | Web app calls SQL over a private IP | Users/VMs reach the web app or storage privately |

**Why separate:** different direction, the delegation blocks other resources, and you get clean NSG rules and IP planning.

**Flow example:** Web App → (integration subnet `10.0.3.0/26`) → Storage PE (`10.0.2.4` in PE subnet `10.0.2.0/24`)

**NSG – integration subnet** (only **outbound** rules matter; nobody connects *into* this subnet)
| Rule | Dest | Port | Action |
|---|---|---|---|
| To PE subnet | 10.0.2.0/24 | 443, 1433 | Allow |
| To AzureMonitor / KV service tags | Service tag | 443 | Allow |
| To Internet | Internet | * | Deny (if all egress must be controlled) |

**NSG – private endpoint subnet** (**inbound** rules)
| Rule | Source | Port | Action |
|---|---|---|---|
| From integration subnet | 10.0.3.0/26 | 443 / 1433 | Allow |
| From VM subnet / on-prem | 10.0.1.0/24, 192.168.0.0/16 | 443 | Allow |
| Everything else | VirtualNetwork | * | Deny |

- ⚠️ NSG/UDR on PEs work only if **Private endpoint network policies = Enabled** on the PE subnet (Subnet → *Network policy for private endpoints*).

---

## 26. Azure Front Door (AFD)

**Why Front Door when we have App Gateway?**
| | **App Gateway** | **Front Door** |
|---|---|---|
| Scope | **Regional** (lives in your VNet) | **Global** (Microsoft edge, 190+ POPs) |
| Entry IP | One regional IP | **Anycast**: user hits the **nearest POP** |
| Multi-region failover | ❌ | ✅ Priority/latency routing across regions |
| CDN caching | ❌ | ✅ |
| WAF | ✅ Regional | ✅ Global (blocks at the edge) |
| Common combo | **AFD (global) → AppGW (regional) → VMs** | |

**Tiers:** **Standard** (CDN + routing + basic WAF) / **Premium** (+ managed WAF rules, bot protection, **Private Link to origins**). (Classic is being retired.)

**1) Create:** Portal → **Front Door and CDN profiles** → Create → Azure Front Door → Quick / **Custom create**
- **Basics:** Sub, RG, **Name**, **Tier** (Standard / Premium)
- **Endpoint:** endpoint name → gives `myfd-<hash>.z01.azurefd.net`
- Then: add **origin group** + **route** (+ WAF policy) → Review + create

**2) Origin group** (Endpoint → + Add origin group, or Front Door manager)
| Tab/Field | Meaning |
|---|---|
| Name | e.g. `og-web` |
| **Origins** | The backends (see below) |
| **Health probes** | On/off, **Path** (`/health`), Protocol (HTTP/HTTPS), Method (**HEAD**/GET), Interval (e.g. 100 s) |
| **Load balancing** | Sample size (4), Successful samples required (3), **Latency sensitivity** (ms: origins within this latency band share traffic) |
| Session affinity | Sticky to the same origin (cookie) |

**Add origin – fields**
- Name, **Origin type** (App Service / Storage / Application Gateway / Custom), **Host name**, **Origin host header**, HTTP/HTTPS ports, **Priority** (1–5, lower = primary), **Weight** (1–1000), Private Link (Premium), Enabled

**Example:**
| Origin | Host | Priority | Weight |
|---|---|---|---|
| web-india | `app-in.azurewebsites.net` | 1 | 50 |
| web-sea | `app-sea.azurewebsites.net` | 1 | 50 |
| web-dr-eu | `app-eu.azurewebsites.net` | **2** (only used if both priority-1 origins are down) | 100 |

**Route:** domains, patterns `/*`, accepted protocols, **Redirect HTTP→HTTPS**, origin group, forwarding protocol, **caching** on/off → **Add**

**Which URL to use?** Front Door profile → **Overview / Front Door manager** → **Endpoint hostname** `myfd-abc123.z01.azurefd.net`. Use this (or your custom domain CNAMEd to it), **not** the origin URL. Lock the origin to accept only AFD (`AzureFrontDoor.Backend` service tag + check the `X-Azure-FDID` header).

**"Why Front Door if we can connect to servers directly (BGP/ExpressRoute)?"**
- BGP/ExpressRoute/VPN = **private links for your own offices/DCs**. Internet users across the world can't use them.
- Without AFD, a global user crosses **many public internet hops** to reach the origin region.
- With AFD: **anycast** → nearest POP. **TCP + TLS handshake ends at the POP** (split TCP). POP → origin uses the **Microsoft backbone** with **already-open (warm) connections**. Plus caching, edge WAF, DDoS protection and regional failover.

**Latency example: user in London, app in Central India (~140 ms round trip)**
| Step | Without AFD | With AFD |
|---|---|---|
| TCP handshake | 140 ms (to India) | ~5 ms (London POP) |
| TLS handshake | 140–280 ms | ~5–10 ms |
| Request → response | 140 ms + server time | ~120 ms over backbone (warm connection) |
| **First byte (approx.)** | **~450–550 ms** | **~150 ms** |
| Cached static content | same as above | **~10–20 ms** (served from POP) |

**3) Custom domain**
1. AFD → **Domains** → + Add → DNS management (Azure DNS / **All other DNS**) → Custom domain `www.contoso.com` → **Certificate**: AFD managed / Bring your own (Key Vault) → Add
2. Status = *Pending* → click it → copy the **TXT record**: `_dnsauth.www` = `<validation-token>` → add it at your DNS provider → status becomes **Approved**
3. **Associate** the domain with the endpoint + route
4. At DNS: **CNAME** `www` → `myfd-abc123.z01.azurefd.net`
- ⚠️ For the **apex** (`contoso.com`) a CNAME isn't allowed. Use an Azure DNS **alias record** (or the provider's ALIAS/ANAME).

---

## 27. DNS

**Record types**
| Type | Use | Example |
|---|---|---|
| **A** | Name → IPv4 | `web` → 20.1.1.1 |
| **AAAA** | Name → IPv6 | |
| **CNAME** | Name → another name (not at apex) | `www` → `myfd.azurefd.net` |
| **MX** | Mail server | `@` → `mail.contoso.com` (pref 10) |
| **TXT** | Verification, SPF, DKIM | `_dnsauth`, `v=spf1 …` |
| **NS** | Name servers of the zone | |
| **SOA** | Zone authority info (serial, TTLs) | auto-created |
| **PTR** | IP → name (reverse) | |
| **SRV** | Service + port | `_sip._tcp` |
| **CAA** | Which CA can issue certs | |
| **Alias** (Azure) | Points to an Azure resource (PIP, AFD, TM); allowed at apex | |

- Private DNS zones support: A, AAAA, CNAME, MX, PTR, SOA, SRV, TXT.

**1) Create private DNS zone:** Portal → **Private DNS zones** → Create → Sub, RG, **Name** (e.g. `privatelink.blob.core.windows.net` or `corp.internal`) → Review + create (location = global)

**2) Create record:** Zone → **+ Record set** → Name (`mystorageacc`), Type (**A**), TTL (e.g. 10 s / 3600 s), IP (`10.1.2.4`) → OK
- PE with *DNS integration = Yes* creates this record automatically.

**3) Link VNet:** Zone → **Virtual network links** → + Add → Link name, Sub, **VNet**, **Enable auto-registration** (VMs' A records are added automatically; a VNet can auto-register into **only one** zone) → (optional *Fallback to internet*) → OK

### Scenario: PE in VNet-A, VM in peered VNet-B
- Storage PE in **VNet-A** (`10.1.2.4`). VM in **VNet-B** (`10.2.1.5`). A↔B are peered.

| Step | Zone linked to **VNet-A only** | Zone linked to **A and B** |
|---|---|---|
| VM-B asks Azure DNS (168.63.129.16) for `mystorageacc.blob.core.windows.net` | CNAME → `…privatelink.blob…` | same |
| Can VNet-B see the private zone? | ❌ No link → resolves the **public IP** | ✅ Resolves **10.1.2.4** |
| Traffic | Goes to the public endpoint → **blocked** (403 / timeout, public access disabled) | Over **peering** to the PE ✅ |

- **Lesson:** peering gives the **route**, the zone link gives the **name resolution**. You need both.

### Azure DNS Private Resolver (on-prem → Azure)
**1) Create:** Portal → **DNS private resolvers** → Create
- Sub, RG, **Name**, **Region**, **Virtual network** (usually the **hub**; same region; **one resolver per VNet**)
- Tabs: Inbound endpoints, Outbound endpoints, Ruleset, Tags → Create

**2) Inbound endpoint:** Resolver → **Inbound endpoints** → + Add
- **Name**, **Subnet**: **dedicated**, min **/28**, delegated to **`Microsoft.Network/dnsResolvers`**, nothing else in it (create it first, or create it from here), **IP: Dynamic / Static** → gets e.g. **10.0.10.4**
- This IP is what **on-prem DNS forwards to**.

**3) Link the private DNS zone** to the **resolver's VNet** (hub).
**4) Add record:** `mystorageacc` A `10.1.2.4` in `privatelink.blob.core.windows.net`.
**5) Connectivity:** ExpressRoute / S2S VPN from on-prem to the hub (port **53 TCP/UDP** to the inbound IP allowed).
**6) On-prem DNS:** **conditional forwarder** `blob.core.windows.net` → **10.0.10.4**
- ⚠️ Forward the **public zone** (`blob.core.windows.net`), not `privatelink…`, because clients query the normal name.

**Flow:** On-prem PC → on-prem DNS → (forward) 10.0.10.4 → Azure DNS → linked private zone → **10.1.2.4** → traffic over ER/VPN to the PE.

**Do the resolver and private DNS zone need to be in the same VNet?**
- ⚠️ A private DNS zone is **global**, not "inside" a VNet. It must be **linked to the resolver's VNet**. That is the only requirement.
- The PE itself can sit in any spoke. The resolver VNet just needs the zone link, and the PE needs to be routable (peering/ER) from on-prem.

### Azure → On-prem (Outbound)
**Outbound endpoint:** Resolver → **Outbound endpoints** → + Add → **Name**, **Subnet** (another **dedicated /28**, delegated to `Microsoft.Network/dnsResolvers`; **not** the inbound subnet)

**Forwarding ruleset:** Portal → **DNS forwarding rulesets** → Create
- **Basics:** Sub, RG, Name, Region (same as the resolver), **Outbound endpoint(s)** ← needs **resolver + outbound endpoint** first
- **Rules:** + Add
| Field | Example |
|---|---|
| Rule name | `onprem-corp` |
| **Domain name** | `corp.contoso.com.` (trailing dot) |
| **Rule state** | Enabled / Disabled |
| **Destination IP : port** | `192.168.1.10:53`, `192.168.1.11:53` (up to 6 targets) |
- **Virtual network links:** link the ruleset to the VNets (hub + spokes) whose VMs must resolve on-prem names.

**Flow:** Azure VM → Azure DNS → ruleset matches `corp.contoso.com` → outbound endpoint → on-prem DNS 192.168.1.10 → answer.

### 100 spokes × 20 zones: avoid 2000 links
- ❌ Linking every zone to every spoke = 100 × 20 = **2000 VNet links** (hard to manage).
- ✅ **Central design:**
  1. Link the 20 zones **only to the hub VNet** = **20 links**
  2. Resolver **inbound endpoint** in the hub (e.g. 10.0.10.4)
  3. Each spoke VNet → **DNS servers = Custom → 10.0.10.4** (or link a ruleset that forwards to it)
  4. Spoke VM query → hub resolver → hub's zone links → private IP
- A new zone = **1 link**. A new spoke = **1 DNS setting**.

### DNS error codes (one line)
| Code | Meaning |
|---|---|
| **NOERROR** | Success (if no answer = **NODATA**: the name exists but not that record type) |
| **NXDOMAIN** | Name **does not exist** (typo, missing record, wrong zone link) |
| **SERVFAIL** | Server **failed** to answer (forwarder down, DNSSEC fail, loop) |
| **REFUSED** | Server **refused** (not allowed to query / recursion off) |
| **FORMERR** | Malformed query |
| **NOTIMP** | Query type not supported |
| **Timeout** | No reply (port 53 blocked by NSG/firewall, no route) |

---

## 28. ExpressRoute

**1) VNet + subnet:** VNet `vnet-hub 10.0.0.0/16` → subnet named exactly **`GatewaySubnet`** (**/27** or bigger)

**2) Virtual network gateway:** Portal → **Virtual network gateways** → Create
| Field | Value |
|---|---|
| Name, Region | Same region as the VNet |
| **Gateway type** | **ExpressRoute** |
| **SKU** | ErGw1AZ / ErGw2AZ / ErGw3AZ (zone-redundant), ErGwScale, (legacy Standard / HighPerformance / UltraPerformance): bigger = more throughput & routes |
| Virtual network | `vnet-hub` (uses GatewaySubnet) |
| Public IP | Auto-managed by Azure for ER |
- Deployment takes **~30–45 min**.

**3) ExpressRoute circuit:** Portal → **ExpressRoute circuits** → Create
| Field | Meaning |
|---|---|
| Region, Name | |
| **Port type** | **Provider** (via a telco like Airtel/Tata/Equinix) / **Direct** (10/100 Gbps own ports) |
| **Provider** | Connectivity partner |
| **Peering location** | The meet-me city, e.g. Chennai, Mumbai |
| **Bandwidth** | 50 Mbps – 10 Gbps (provider) |
| **SKU** | **Local** (nearby regions only) / **Standard** (geo-political region) / **Premium** (global + more routes) |
| **Billing** | **Metered** (pay per outbound GB) / **Unlimited** |
- After creating → copy the **Service key (s-key)** → **share it with the provider** → wait for *Provider status = **Provisioned***.

**4) Private peering:** Circuit → **Peerings** → **Azure private**
| Field | Meaning / where you get it |
|---|---|
| **Peer ASN** | **Your (customer/provider edge) BGP ASN**, from your network team / provider (Azure side is 12076) |
| **Primary subnet** | **/30** for link 1 (e.g. 172.16.0.0/30), from your IP plan, must not overlap |
| **Secondary subnet** | **/30** for link 2 (e.g. 172.16.0.4/30): ER always has **2 links for redundancy** |
| **VLAN ID** | Agreed with the provider (tag on the link) |
| Shared key | Optional **MD5** for the BGP session |
- With a **Layer-3 provider**, the provider usually configures peering for you.

**5) Connection:** Virtual network gateway → **Connections** → + Add
| Field | Meaning |
|---|---|
| Connection type | **ExpressRoute** |
| **Virtual network gateway** | Gateway from step 2 |
| **ExpressRoute circuit** | Circuit from step 3 (other subscription: use **authorization key + resource URI**) |
| **Routing weight** | When **multiple circuits** learn the same prefixes, the **higher weight is preferred** |
| FastPath | Bypasses the gateway on the data path (high-perf SKUs) |

**Chain:** GatewaySubnet → VNet gateway (ER) → Circuit (s-key → provider) → Private peering (BGP) → **Connection** (gateway ↔ circuit)

---

## 29. Site-to-Site VPN

**1) VNet + `GatewaySubnet`** (/27+)

**2) Virtual network gateway:** Portal → Virtual network gateways → Create
| Field | Meaning |
|---|---|
| Name, Region | |
| **Gateway type** | **VPN** |
| **SKU / Generation** | VpnGw1–5 (AZ) / Gen1–Gen2: throughput + tunnel count. (Basic = legacy, no BGP) |
| VPN type | **Route-based** (default; supports BGP, IKEv2) |
| Virtual network | Picks the GatewaySubnet |
| **Public IP** | New/existing (Standard SKU) |
| **Active-active** | 2 instances, 2 public IPs (HA) |
| **BGP + ASN** | Optional (Azure default ASN **65515**) |
- Takes **30–45 min**. Note the **gateway public IP** (needed on-prem).

**3) Local network gateway:** Portal → Local network gateways → Create
| Field | Meaning |
|---|---|
| Name, Region | |
| **Endpoint** | **On-prem firewall public IP** (or FQDN) |
| **Address space** | **On-prem subnets** (e.g. 192.168.0.0/16) |
| BGP settings | On-prem ASN + BGP peer IP (if using BGP) |
- **Why:** it's how Azure **represents your on-prem device**: *where* to build the tunnel and *which prefixes* to send through it.

**4) Connection:** Virtual network gateway → **Connections** → + Add
| Field | Meaning |
|---|---|
| Type | **Site-to-site (IPsec)** |
| **Virtual network gateway** | From step 2 (Azure side) |
| **Local network gateway** | From step 3 (on-prem side) |
| **Shared key (PSK)** | Same secret on both sides |
| IKE protocol | **IKEv2** (recommended) |
| Use BGP | If configured on both sides |
| IPsec/IKE policy | Default / Custom (encryption, integrity, DH group, SA lifetime) |
| Policy-based traffic selectors / DPD timeout | For policy-based on-prem devices / dead peer detection |
- **Link:** Connection = Azure gateway (step 2) + on-prem representation (step 3) + PSK.

**5) On-prem firewall config**
- Peer IP = **Azure VPN gateway public IP**
- **PSK** = same shared key
- IKEv2, proposals that match Azure (e.g. AES256 / SHA256 / DH group 14)
- Local subnets = on-prem. Remote subnets = Azure VNet (10.0.0.0/16)
- Route to the Azure range via the tunnel
- Tip: Connection → **Download configuration** (vendor template).
- Check: Connection status = **Connected**.

---

## 30. Azure Firewall

**Create:** Portal → **Firewalls** → Create
- Sub, RG, Name, Region, Availability zones
- **Tier:** Basic / Standard / **Premium** (TLS inspection, IDPS, URL filtering)
- **Firewall management:** **Firewall Policy** (new) (Classic rules = legacy)
- **VNet:** subnet named **`AzureFirewallSubnet` (/26)**
- **Public IP**
- Forced tunneling → needs `AzureFirewallManagementSubnet` (/26)

**Policy structure**
```
Firewall Policy
 └── Rule Collection Group (priority 100–65000)
      └── Rule Collection (type: DNAT / Network / Application, priority, action Allow/Deny)
           └── Rules
```

**Rule types side by side**
| | **DNAT rule** | **Network rule** | **Application rule** |
|---|---|---|---|
| Layer | L3/L4 inbound port forward | L3/L4 | **L7 (FQDN / URL)** |
| Matches | Dest = FW **public IP:port** | Source/Dest **IP, port, protocol**, service tags, IP groups | Source IP → **FQDN / FQDN tag / web category** on HTTP/HTTPS/MSSQL |
| Example | `Any → 20.1.1.1:3389` translate to `10.0.1.4:3389` (RDP to jump VM) | `10.0.1.0/24 → 10.2.0.0/16 TCP 1433` Allow (app → DB) | `10.0.1.0/24 → *.microsoft.com, github.com` HTTPS 443 Allow |
| Action | Translate (+ auto allow) | Allow / Deny | Allow / Deny |

**Rule processing order**
1. Parent policy before child policy
2. **Rule Collection Group priority** (lower number first)
3. Inside an RCG: **DNAT → Network → Application**
4. Within each type: rule collection priority
- **First match wins.** If a **network rule matches, application rules are not checked**. Nothing matches → **default deny**.

**Packet flow: Internet → VM via DNAT**
| Hop | Source | Destination |
|---|---|---|
| Client → Firewall | 203.0.113.5:50000 | **20.1.1.1:8443** (FW public IP) |
| Firewall → VM (after **DNAT + SNAT**) | **10.0.0.4** (FW private IP) | **10.0.1.4:443** (VM) |
| VM → Firewall (reply) | 10.0.1.4:443 | 10.0.0.4 |
| Firewall → Client (un-NAT) | **20.1.1.1:8443** | 203.0.113.5:50000 |
- DNAT changes the **destination**. Azure Firewall also **SNATs inbound DNAT traffic** to its private IP so the reply comes back through the firewall (symmetric).

**Outbound VM → Internet**
| Hop | Source | Destination |
|---|---|---|
| VM → FW (via UDR) | 10.0.1.4 | 142.250.1.1:443 |
| FW → Internet (**SNAT**) | **20.1.1.1** (FW PIP) | 142.250.1.1:443 |
- Private ranges (RFC1918) are **not SNATed** by default.

**Why a UDR is needed**
- Azure **system routes** send traffic **directly** (VNet↔VNet, peering, 0.0.0.0/0 → Internet). The firewall is **not in the path automatically**.
- **Route table** on the VM subnet: `0.0.0.0/0` → Next hop **Virtual appliance** → `10.0.0.4` (FW private IP). Add spoke-to-spoke prefixes too.
- ⚠️ **Private endpoints** add a **/32 system route**, which beats a broader UDR. To force VM → PE traffic via the firewall: add a **/32 UDR** for the PE IP, or enable **private endpoint network policies (route tables)** on the PE subnet.
- Use a return route too (symmetric path), or the firewall drops the reply.

---

## 31. Service Bus

**1) Namespace:** Portal → **Service Bus** → Create
| Field | Meaning |
|---|---|
| Sub, RG, **Namespace name** | → `name.servicebus.windows.net` |
| Location | |
| **Pricing tier** | **Basic** (queues only) / **Standard** (+ **topics**, transactions) / **Premium** (dedicated, **messaging units**, VNet/PE, messages up to 100 MB, CMK, AZ) |
| Advanced | Min TLS, **Local auth (SAS keys)** on/off |
| Networking | Public / Private access (PE = Premium) |

**2) Queue:** Namespace → Entities → **Queues** → + Queue
| Option | Meaning |
|---|---|
| Name | `orders-q` |
| **Max queue size** | 1–5 GB (Standard), up to 80/100 GB (Premium) |
| **Message time to live** | Message expires after this (default **14 days**) |
| **Lock duration** | Peek-lock time to process before the message comes back (default **30 s**, max 5 min) |
| **Max delivery count** | Failed tries before **dead-letter** (default **10**) |
| **Dead-lettering on expiration** | Expired messages go to the DLQ (`orders-q/$deadletterqueue`) |
| **Duplicate detection** | Drops the same `MessageId` within the window (default 10 min). **Set at creation only** |
| Sessions | FIFO per session ID |
| Partitioning / Auto-delete on idle / Forward to | Scale / cleanup / chaining |

**3) Topic:** Namespace → Entities → **Topics** → + Topic
- Name (`order-events`), **Max topic size**, **Message TTL**, **Enable duplicate detection** (+ window), Partitioning, Support ordering

**Subscription:** Topics → `order-events` → **+ Subscription**
- Name (`india-orders`), **Max delivery count**, Lock duration, Message TTL, **Dead-letter on expiration**, **Dead-letter on filter evaluation errors**, **Sessions**, Auto-delete on idle, **Forward messages to** queue/topic

**Rules / filters:** Subscription → **Filters** (Rules) → + Add
| Filter type | Example |
|---|---|
| **SQL filter** | `region = 'IN' AND amount > 1000` |
| **Correlation filter** | `Label = 'OrderCreated'`, `ContentType = 'application/json'` (faster) |
| **True / False filter** | All / none |
| **Action** (optional) | `SET priority = 'high'` |
- ⚠️ Every subscription has a **`$Default` rule (1=1, receives everything)**. **Delete it** or the filter won't restrict anything.
```bash
az servicebus topic subscription rule create -g rg --namespace-name sbns \
  --topic-name order-events --subscription-name india-orders \
  --name HighValueIN --filter-sql-expression "region = 'IN' AND amount > 1000"
```
- **Queue** = 1 message → 1 receiver. **Topic** = 1 message → many subscriptions (pub/sub).

---

## 32. Event Grid (Storage → Azure Function)

**Flow:** Blob uploaded → **System topic** (storage) → **Event subscription** (filter) → **Function** runs

**Steps**
1. Create a **Function App** → add a function with the **Event Grid trigger** (e.g. `ProcessUpload`)
2. Storage account (GPv2) → **Events** → **+ Event Subscription**
   - **Name**, **Event schema** (Event Grid / **CloudEvents v1.0**)
   - **System topic name** (auto-created for the storage account)
   - **Filter to event types:** `Blob Created` (and/or `Blob Deleted`)
   - **Endpoint type:** **Azure Function** → select the Function App + function
3. **Filters** tab: Subject begins with `/blobServices/default/containers/uploads/`, Subject ends with `.csv`
4. **Additional features:** **Retry policy** (max attempts 30, TTL 1440 min), **Dead-lettering** → storage container
5. Create → upload a CSV → the function runs
- Pre-req: resource provider **`Microsoft.EventGrid`** registered.

```python
import azure.functions as func, logging
def main(event: func.EventGridEvent):
    logging.info(f"New blob: {event.subject}  url={event.get_json()['url']}")
```
- **Event Grid** = reacts to *events* (something happened, push). **Service Bus** = business *messages* (orders, commands). **Event Hub** = high-volume *streams* (logs, telemetry).

---

## 33. Event Hub

**1) Namespace:** Portal → **Event Hubs** → Create
| Field | Meaning |
|---|---|
| Sub, RG, **Name** | → `name.servicebus.windows.net` |
| Location | |
| **Pricing tier** | **Basic** (1 consumer group, 1-day retention) / **Standard** (20 consumer groups, Kafka, Capture) / **Premium** / **Dedicated** |
| **Throughput units** | Standard: 1 TU = 1 MB/s (1000 events/s) in, 2 MB/s out |
| **Auto-inflate** | Auto-adds TUs up to a **max** when traffic grows (Standard). Does **not** scale back down |
| Availability zones | |

**2) Event hub:** Namespace → Entities → **Event Hubs** → + Event Hub
| Option | Meaning |
|---|---|
| Name | `firewall-logs` |
| **Partition count** | Parallel lanes (1–32 Standard). ⚠️ **Can't be decreased** (and can't change in Standard). Plan it at creation |
| **Cleanup policy** | **Delete** (remove after retention) / **Compact** (keep the latest event per key) |
| **Retention time** | Hours (Basic 1 day, Standard 7 days, Premium/Dedicated 90 days) |
| Capture | Auto-save to Blob/ADLS (Avro / Parquet) |

**3) Consumer group:** Event hub `firewall-logs` → **Consumer groups** → + Consumer group → **Name** (`splunk-cg`)
- `$Default` exists already. **One consumer group per reading app** so each app keeps its own position (offset).

**Where to configure consumer details (to receive data)?**
- In the **receiving app / tool**, not in Event Hub:
| Setting | Value |
|---|---|
| Namespace / connection string | SAS policy with **Listen** (or Entra role **Azure Event Hubs Data Receiver**) |
| Event hub name | `firewall-logs` |
| **Consumer group** | `splunk-cg` |
| Checkpoint store | **Storage account + container** (saves the offset per partition) |
- Examples: **Splunk / Sentinel / Logstash** input plugin, **Azure Function** Event Hub trigger (`eventHubName`, `consumerGroup`, `connection`), **Stream Analytics** input, Databricks.
- **Producer side** (e.g. Firewall → **Diagnostic settings** → *Stream to an event hub*): namespace, event hub name, SAS policy with **Send**.

```python
from azure.eventhub import EventHubConsumerClient
from azure.eventhub.extensions.checkpointstoreblob import BlobCheckpointStore

store = BlobCheckpointStore.from_connection_string(STORAGE_CONN, "checkpoints")
client = EventHubConsumerClient.from_connection_string(
    EH_CONN, consumer_group="splunk-cg",
    eventhub_name="firewall-logs", checkpoint_store=store)

def on_event(pc, event):
    print(event.body_as_str()); pc.update_checkpoint(event)

with client:
    client.receive(on_event=on_event, starting_position="-1")
```

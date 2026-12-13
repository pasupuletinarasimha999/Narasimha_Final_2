# Azure DevOps – Complete Notes (Interview + Work)

> Org used in examples: `dev.azure.com/WBA` · Project: **WAF** (Walgreens)
> Style: what to create → mandatory fields → what to link → ⚠️ gotchas.
> ⚠️ = interview trap or common mistake. **(confirm)** = check in your ADO before saying it in an interview.

---

## 0. The Memory Picture (one look = whole Azure DevOps)

```
 ORGANIZATION  (dev.azure.com/WBA )  ── backed by Entra ID tenant, billing, users, access levels
 │
 ├── PROJECT  (WAF)  ── one security + settings boundary
 │    │
 │    ├── 📋 BOARDS     → Epics → Features → User Stories → Tasks / Bugs   (Sprints, Backlogs)
 │    ├── 📁 REPOS      → Git repos → branches → PRs → branch policies
 │    ├── 🚀 PIPELINES  → YAML / Classic build → Release → Environments
 │    │        └── LIBRARY: variable groups, secure files
 │    ├── 🧪 TEST PLANS → manual test cases, test runs
 │    ├── 📦 ARTIFACTS  → feeds (NuGet, npm, Maven, Python, Universal)
 │    └── ⚙️ PROJECT SETTINGS → teams, permissions, service connections, agent pools, repos settings
 │
 └── ORGANIZATION SETTINGS → users, billing, policies, agent pools (org level), Entra connection, auditing
```

**The flow in one line (remember this order):**
`User story (Boards) → branch + commit (Repos) → PR + policy build → CI pipeline → artifact (Artifacts/pipeline artifact) → CD to Dev → SIT → Perf → Prod (Environments + approvals) using a Service Connection → Azure`

**The 4 "links" that make it all work**
| Link | Connects | Where you set it |
|---|---|---|
| **Service connection** | Pipeline → Azure / ACR / AKS / SonarQube / other repo | Project settings → Service connections |
| **Agent pool** | Pipeline → machine that runs the job | Project/Org settings → Agent pools |
| **Variable group** | Pipeline → shared values & secrets (or Key Vault) | Pipelines → Library |
| **Environment** | Deploy job → approvals/checks + deployment history | Pipelines → Environments |

---

## 1. Organization & Project

### 1.1 Create an organization
`dev.azure.com` → **New organization**
| Field | Notes |
|---|---|
| **Name** | `WBA` → URL `dev.azure.com/WBA` |
| **Region** | Where data is stored (e.g. United States) |
| Directory | Org settings → **Microsoft Entra** → *Connect directory* (company tenant). Then users sign in with company accounts |

### 1.2 Create a project
Org home → **+ New project**
| Field | Options |
|---|---|
| **Project name** | `WAF` |
| Description | |
| **Visibility** | **Private** (normal) / Public (if org policy allows) |
| Advanced → **Version control** | **Git** (default) / TFVC (old) |
| Advanced → **Work item process** | **Agile** (User Story) / **Scrum** (Product Backlog Item) / **CMMI** (Requirement) / **Basic** (Issue) |

- ⚠️ **One project vs many?** Prefer **one big project with many repos + teams** (like WAF: 150+ pipelines). Separate projects only when security or process must be fully separate (e.g. *IT Services* project holds the shared **CCP** pipeline `ccp-ent-infra-build`).
- Cross-project use is possible: YAML templates from another project (`PlatformX-Toolchain/pipeline-templates`), pipeline in IT Services triggered by a script from WAF.

---

## 2. Users, Access Levels, Groups, Permissions & Roles

### 2.1 Three layers – don't mix them up
| Layer | Question it answers | Examples |
|---|---|---|
| **Access level** (license) | *Which features can you open?* | Stakeholder, Basic, Basic + Test Plans, Visual Studio Subscriber |
| **Security group / permission** | *What can you do in the org/project?* | Project Administrators, Contributors, Readers |
| **Object security role** | *What can you do on THIS object?* | Service connection **User**, Variable group **Administrator**, Feed **Contributor** |

### 2.2 Access levels
| Access level | Gets |
|---|---|
| **Stakeholder** (free) | Boards (limited), view pipelines/releases, approve releases. ❌ no Repos |
| **Basic** (paid, first 5 free) | Boards, **Repos**, Pipelines, Artifacts |
| **Basic + Test Plans** | + Test Plans (manual testing) |
| **Visual Studio Subscriber** | Auto from VS subscription |

**Add a user:** Org settings → **Users** → **Add users** → email → **Access level** → **Add to projects** → **Azure DevOps Groups** (e.g. Contributors) → Add.
- Better: add an **Entra ID group** (Org settings → Permissions / *Group rules*) so joiners/leavers are automatic.

### 2.3 Built-in groups
**Organization level** (Org settings → Permissions)
| Group | Power |
|---|---|
| **Project Collection Administrators** | Everything in the org |
| Project Collection Build Administrators | Manage build stuff org-wide |
| Project Collection Valid Users | Everyone in the org (auto) |
| **Project Collection Build Service (WBA)** | Identity a pipeline uses when job scope = *collection* |

**Project level** (Project settings → Permissions)
| Group | Power |
|---|---|
| **Project Administrators** | Everything in the project (settings, security) |
| **Contributors** | Create/edit code, work items, pipelines; run pipelines. ❌ no project settings |
| **Readers** | View only |
| **Build Administrators** | Manage pipelines & build security |
| Release Administrators *(older projects)* | Manage releases |
| **Endpoint Administrators / Endpoint Creators** | Manage / create service connections |
| Project Valid Users | Everyone in the project (auto) |
| **WAF Build Service (WBA)** | Identity a pipeline uses (`System.AccessToken`) when job scope = *project* |

- Permission values: **Allow / Deny / Not set** (Not set = inherited or no). ⚠️ **Deny wins** over Allow (except for Project Collection Admins in some cases).
- Permissions **inherit** downward (project → repo → branch; folder → pipeline).

### 2.4 Object-level security roles (very common interview question)
| Object | Where | Roles | Meaning |
|---|---|---|---|
| **Service connection** | Project settings → Service connections → (sc) → ⋯ → **Security** | **User**, **Administrator** (+ **Creator** at "all connections" level) | User = can use it in a pipeline. Admin = edit/share/delete |
| **Variable group** | Pipelines → Library → (group) → **Security** | **Reader**, **User**, **Administrator** | User = link it in a pipeline. Reader = view only |
| **Secure file** | Library → Secure files → Security | Reader, User, Administrator | |
| **Agent pool (project)** | Project settings → Agent pools → (pool) → Security | Reader, **User**, Creator, Administrator | User = select pool in a pipeline |
| **Agent pool (org)** | Org settings → Agent pools → Security | Reader, **Service Account**, Administrator | Service Account = the account an agent registers with |
| **Environment** | Pipelines → Environments → ⋯ → Security | Reader, User, Creator, Administrator | User = deploy to it |
| **Feed** | Artifacts → feed → ⚙️ → Permissions | **Feed Reader**, **Feed and Upstream Reader (Collaborator)**, **Feed Publisher (Contributor)**, **Feed Owner** | Publisher = push packages |
| **Repo / branch** | Project settings → Repositories → (repo) → Security | Permissions: Read, Contribute, Create branch, **Bypass policies**, Force push, Manage permissions… | |
| **Pipeline** | Pipeline → ⋯ → Manage security | Queue builds, Edit pipeline, Delete, Manage build queue… | |

**Real WAF example (access problems I hit and fixed)**
| Problem | Fix |
|---|---|
| Can't link `NPROD-RXMF-SPA` to my Perf release | Need **User** role on that variable group |
| Can't pick `WBA-WAF-AgentPool-1` | Need **User** role on the agent pool (project level) |
| "Existing SIT service connection" not visible | Need **User** role on that service connection |
| Pipeline fails "not authorized to use resource" | Admin clicks **Permit** on the run, or *Pipeline permissions → +* add the pipeline |

### 2.5 Pipeline permissions (resource authorization)
Every protected resource (service connection, variable group, secure file, agent pool, environment, repo) has **Pipeline permissions**:
- **Open access** (all pipelines can use it) – ⚠️ avoid for prod
- or **+ add specific pipelines**
- First run of a new pipeline shows **"This pipeline needs permission to access a resource" → Permit**.

---

## 3. Boards (short – how it links to code)

| Item | Agile process | Used for |
|---|---|---|
| Epic → Feature → **User Story** → Task | Agile | Work breakdown |
| Bug | | Defects |
- **Sprints**: Project settings → Team configuration → Iterations. **Area paths** = team/component.
- **Link code to a story:** commit / PR message `AB#2083258` or "Development" section → link branch/PR. PR completes → story can auto-close.
- WAF examples: **2083258** "Nexia – ADO Pipeline Setup", **2083260** "ICP – ADO Pipeline Setup".
- **WIQL** = query language for work items (used by the `mfs-cdc-adf-digitising-pdf-automation` pipeline to build a Boards report).

---

## 4. Repos

### 4.1 Create / import a repo
Repos → repo dropdown → **+ New repository**
| Field | Notes |
|---|---|
| Type | **Git** |
| **Repository name** | `mfs-monitoring-app` |
| Add a README | ✅ |
| **.gitignore** | e.g. Node / VisualStudio / Maven |
- **Import repository**: from GitHub/Bitbucket URL (+ credentials if private).
- Clone: **Clone** button → HTTPS URL → *Generate Git credentials* or use **PAT** / Git Credential Manager (SSO).

### 4.2 Branching strategy (Git-flow as used in WAF / MFS)
```
feature/*  ──PR──►  develop  ──PR──►  release/*  ──PR──►  master
  (dev env)         (SIT env)          (perf/UAT)          (PROD)
hotfix/*  ── from master ──► master + develop
```
| Branch | Deploys to (MFS logic in YAML) |
|---|---|
| `feature/*`, `Feature/Azurepipeline` | **dev** |
| `develop` | **sit** |
| `*perf*` branch | **perf** (my Dec 2026 rule on the Perf releases) |
| `master` | **prod** |
- Team also has an `rxf-gitflow-release` pipeline: **SimulateRelease** (dry run) → **Release** (creates release branch/tag).

### 4.3 Branch policies (protect `master` / `develop`)
Repos → **Branches** → (branch ) ⋯ → **Branch policies**
| Policy | Typical value |
|---|---|
| **Require a minimum number of reviewers** | 1–2, *allow requestors to approve* = No, *reset votes on new push* |
| **Check for linked work items** | Required |
| **Check for comment resolution** | Required |
| **Limit merge types** | Squash merge only (clean history) |
| **Build validation** | + Add build policy → pipeline, trigger Automatic, **Required**, expiry 12 h |
| **Status checks** | e.g. SonarQube / external tool |
| **Automatically included reviewers** | Leads for path `/pipelines/*` |
- ⚠️ Policies make the branch **PR-only**: no direct push. People with **Bypass policies** permission can override (keep that list tiny).
- Cross-repo policy: Project settings → Repositories → **Policies** (applies to all repos / default branch).

### 4.4 Pull requests
Repos → Pull requests → **New pull request**: source → target, title, description, **reviewers**, **work items**, tags → Create.
- Votes: Approve / Approve with suggestions / Wait for author / Reject.
- **Complete** → merge type: **Merge (no fast-forward)** / **Squash** / **Rebase and fast-forward** / **Semi-linear** → ✅ *Delete source branch*, ✅ *Complete linked work items*.
- **Auto-complete**: merges itself when all policies pass.
- **Abandon**: Complete dropdown → Abandon.

### 4.5 Repo settings & security
Project settings → **Repositories** → (repo)
- **Settings:** forks, commit mention linking, *case enforcement*, max file size, **disable repository**.
- **Security:** per user/group: Read, Contribute, Create branch, Create tag, Force push, **Bypass policies when pushing/completing PR**, Manage permissions, Delete repo.
- Build service needs **Contribute** if a pipeline pushes tags/commits back (`persistCredentials: true`).

### 4.6 Git commands to know
```bash
git clone https://dev.azure.com/WBA/WAF/_git/mfs-monitoring-app
git checkout -b Feature/Azurepipeline        # new branch
git add . && git commit -m "Add perf deploy stage AB#2083258"
git push -u origin Feature/Azurepipeline
git fetch && git rebase origin/develop        # update branch
git tag v1.4.0 && git push origin v1.4.0
git revert <sha>                              # safe undo on shared branch
git cherry-pick <sha>                         # copy a fix to another branch
```

### 4.7 Code search
`https://dev.azure.com/WBA/_search?text=rxmfmfsperf01cusstr&type=code` → finds which file defines a resource (how I found the CCP parameter file in `rxmf-env-provisioning`).

---

## 5. Pipelines

### 5.1 Types
| Type | Where | Notes |
|---|---|---|
| **YAML pipeline** | `azure-pipelines.yml` in repo | Code-reviewed, versioned, multi-stage CI + CD. ✅ Recommended |
| **Classic build** | UI designer | Old style |
| **Classic release** | Pipelines → **Releases** | UI stages, artifacts, approvals. Still used in WAF (`mfs-monitoring-app-*-release`) |

### 5.2 Create a YAML pipeline
Pipelines → **New pipeline** → **Where is your code?** (Azure Repos Git / GitHub / Bitbucket) → **Select repo** → **Configure** (Starter / Existing YAML file / template like Node.js, Maven, .NET) → **Review** → **Save and run** (choose commit to branch or new branch + PR).
- Rename/move: ⋯ → Rename/move → folder (e.g. `\mfs-us-deployment-nprod`).

### 5.3 YAML structure (hierarchy)
```yaml
trigger: none                 # CI trigger
pr: none                      # PR trigger (GitHub/Bitbucket; Azure Repos uses branch policy)
schedules: []                 # cron runs
parameters: []                # runtime choices (shown on Run screen)
variables: []                 # values / groups
resources:                    # other repos, pipelines, containers
  repositories: []
  pipelines: []
pool: { name: WBA-WAF-AgentPool-1 }
stages:                       # Stage → Job → Step
- stage: Build
  jobs:
  - job: BuildUI
    steps:
    - task: NodeTool@0
    - script: npm ci
- stage: Deploy
  dependsOn: Build
  jobs:
  - deployment: DeployDev       # special job type that targets an Environment
    environment: rxmf-dev
    strategy:
      runOnce:
        deploy:
          steps: [ ... ]
```
| Level | Runs on | Notes |
|---|---|---|
| **Stage** | logical group | Sequential by default; `dependsOn: []` = parallel; `condition:` |
| **Job** | **one agent** | Jobs in a stage run in **parallel** unless `dependsOn`. Files are NOT shared between jobs → use artifacts |
| **Step** | inside the job | `task:`, `script:`, `bash:`, `pwsh:`, `powershell:`, `checkout:`, `download:`, `publish:`, `template:` |

### 5.4 Triggers
| Trigger | YAML | Example |
|---|---|---|
| **CI** | `trigger:` | `trigger: { branches: { include: [master, develop] }, paths: { exclude: [docs/*] } }` |
| **None** (manual) | `trigger: none` | Most WAF pipelines (manual runs) |
| **PR** | branch policy → Build validation (Azure Repos) | |
| **Scheduled** | `schedules: - cron: "0 2 * * 1-5"` (UTC) + `branches` + `always: true` | nightly |
| **Pipeline completion** | `resources.pipelines: - pipeline: build  source: mfs-monitoring-app  trigger: true` | CD after CI |
| Classic release CD | ⚡ on the artifact (+ branch filter `*perf*`) | Perf releases |

### 5.5 Variables, parameters & expressions
**Define**
```yaml
variables:
- group: NPROD-RXMF-SPA          # variable group (Library)
- name: buildConfiguration
  value: Release
- name: environment              # runtime-calculated from branch
  ${{ if eq(variables['Build.SourceBranchName'], 'master') }}:
    value: prod
  ${{ elseif eq(variables['Build.SourceBranchName'], 'develop') }}:
    value: sit
  ${{ else }}:
    value: dev
```
**3 syntaxes (classic interview question)**
| Syntax | Evaluated | Use |
|---|---|---|
| `${{ variables.x }}` / `${{ parameters.x }}` | **Compile time** (before run) | templates, `if`, `each`, stage/job names |
| `$(x)` | **Runtime macro**, just before a task runs | task inputs, scripts |
| `$[ variables.x ]` | **Runtime expression** | conditions, `dependencies.X.outputs[...]` |

**Parameters** (typed, shown on Run screen)
```yaml
parameters:
- name: targetEnvironment
  type: string
  default: auto
  values: [auto, dev, sit, perf, prod]
- name: runICPlus
  type: boolean
  default: false
```
**Secrets:** mark 🔒 in UI or variable group → masked in logs. ⚠️ Secrets are **not** auto env vars in scripts: map them
```yaml
- bash: az login --service-principal -u $(CLIENT_ID) -p "$SP_SECRET" --tenant $(TENANT_ID)
  env:
    SP_SECRET: $(CLIENT_SECRET)
```
**Set a variable from a script / output variable**
```yaml
- bash: echo "##vso[task.setvariable variable=runFolder;isOutput=true]$(date +%Y-%m-%d_%H%M%S)"
  name: setFolder
# other job:  $[ dependencies.Build.outputs['setFolder.runFolder'] ]
```
**Precedence (high → low):** queue-time value (if *settable at queue time*) → job → stage → pipeline (root) → variable group order.

**Useful predefined variables**
| Variable | Value |
|---|---|
| `Build.SourceBranch` / `Build.SourceBranchName` | `refs/heads/develop` / `develop` |
| `Build.Repository.Name` | `waf-bulk-bottle` (used for storage folder) |
| `Build.BuildId` / `Build.BuildNumber` | run id / name |
| `Build.ArtifactStagingDirectory` | where to put files to publish |
| `Pipeline.Workspace` | where downloaded artifacts land |
| `System.DefaultWorkingDirectory` / `Build.SourcesDirectory` | checked-out code |
| `Agent.OS`, `Agent.Name` | `Windows_NT`, `NEXIA-QA-01` |
| `System.AccessToken` | token of the Build Service identity |
| `Build.Reason` | `Manual`, `IndividualCI`, `PullRequest`, `Schedule` |

### 5.6 Conditions & dependencies
```yaml
condition: succeeded()                           # default
condition: succeededOrFailed()                   # run even if previous failed (publish results)
condition: always()
condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/master'))
condition: eq('${{ parameters.runNEXiA }}', 'true')
${{ if eq(parameters.runICPlus, true) }}:        # compile-time: step not even added
```

### 5.7 Templates (reuse – how big teams keep pipelines short)
| Kind | Example |
|---|---|
| **Step template** | `steps: - template: templates/npm-build.yml` |
| **Job / stage template** | `- template: templates/deploy-webapp.yml  parameters: { env: sit }` |
| **Extends template** (enforced) | `extends: template: secure-base.yml@templates` + *Required template* check |
| **From another repo/project** | `resources.repositories: - repository: templates  type: git  name: PlatformX-Toolchain/pipeline-templates  ref: refs/heads/feature/mfs-deploy` → `template: helm/deploy-umbrella-template.yml@templates` |
- Loop: `${{ each env in parameters.envs }}:` → one stage per env.

### 5.8 Environments, approvals & checks
Pipelines → **Environments** → **New environment** → Name (`rxmf-perf`), Description, Resource: **None** / Kubernetes / Virtual machines.
- Use with a **deployment job** (`environment: rxmf-perf`) → full deployment history per env.
- Environment ⋯ → **Approvals and checks**:
| Check | Use |
|---|---|
| **Approvals** | Approvers (user/group), min number, *requester can't approve*, timeout |
| **Branch control** | Only `refs/heads/master`, `refs/heads/release/*` may deploy to prod |
| **Business hours** | Deploy only in a window |
| **Exclusive lock** | One run at a time |
| **Required template** | Pipeline must extend an approved template |
| Invoke REST API / Azure Function | ServiceNow CR check etc. |
| Query Azure Monitor alerts | Block if alerts firing |
- Same checks can be put on **service connections, variable groups, agent pools, repos**.
- Classic release equivalent: **Pre-deployment conditions** → Approvals / Gates (WAF prod releases: **2 approvers**).

**Deployment strategies**
| Strategy | Hooks |
|---|---|
| `runOnce` | preDeploy → **deploy** → routeTraffic → postRouteTraffic → on success/failure |
| `rolling` | VMs in batches (`maxParallel`) |
| `canary` | `increments: [10, 50]` then full |

### 5.9 Agents & agent pools
| | **Microsoft-hosted** | **Self-hosted** |
|---|---|---|
| Machine | Fresh VM each job (`ubuntu-latest`, `windows-latest`, `macOS-latest`) | Your VM / container, stays between runs |
| Network | Internet only | ✅ Company network (Artifactory, private endpoints, on-prem) |
| Software | Pre-installed list | Whatever you install (capabilities) |
| Cost | Parallel jobs (1 free) | Free per agent (needs self-hosted parallel jobs) |
| WAF example | `windows-latest` builds WPF in waf-bulk-bottle | `WBA-WAF-AgentPool-1`, `WAF-QE-automation` (NEXIA-QA-01), `anacadoad1la001-01` |

**Why WAF uses self-hosted:** npm/maven pull from internal **OneIT Artifactory**; storage accounts are behind firewall/private endpoints. Hosted agents can't reach them.

**Create a pool & install an agent**
1. Org settings → **Agent pools** → **Add pool** → *Self-hosted* → Name → ✅ Grant access to all pipelines (or not) → Create (auto-added to projects).
2. Pool → **New agent** → download for Windows/Linux.
3. On the VM:
```powershell
mkdir C:\agent; cd C:\agent; Expand-Archive vsts-agent-win-x64-*.zip .
.\config.cmd   # URL: https://dev.azure.com/WBA  | Auth: PAT (scope Agent Pools: Read & manage)
               # Pool: WAF-QE-automation | Agent name: NEXIA-QA-01
               # Run as service? Y/N  | Logon account: DOMAIN\svc-account
```
4. **Service vs interactive** ⚠️: service runs in **session 0** (no desktop) → GUI tests (PyAutoGUI) fail. For GUI tests run **interactive** with auto-logon (`config.cmd --runAsAutoLogon`) and a non-expiring domain service account (what we did for NEXIA-QA-01).
5. **Capabilities**: system (env vars) + user-defined (e.g. `AgentRole = WBA-WAF-CustomRepos-AgentCore`). Pipelines select with **demands**:
```yaml
pool:
  name: WBA-WAF-AgentPool-1
  demands:
  - AgentRole -equals WBA-WAF-CustomRepos-AgentCore
  - Agent.Name -equals NEXIA-QA-01      # pin one agent
```
- Other options: **VM Scale Set agents** (auto-scale), **Managed DevOps Pools** (Microsoft-managed self-hosted in your VNet), container jobs.
- Agent states: Online / Offline / Busy. Update: pool → ⋯ → *Update all agents*.

### 5.10 Library (variable groups & secure files)
Pipelines → **Library**
**Variable group:** + Variable group → **Name** (`NPROD-RXMF-SPA`) → Description → ✅ *Allow access to all pipelines* (avoid) → **Variables** (name/value, 🔒 for secrets) → Save.
- **Link secrets from Azure Key Vault**: toggle on → **Azure subscription (service connection)** → **Key vault name** → Authorize → **+ Add** secrets. Values are fetched at run time. SC identity needs **Get/List** (access policy) or **Key Vault Secrets User** (RBAC).
- WAF groups: `NPROD-RXMF-SPA` / `PROD-RXMF-SPA` (SP login), `Artifactory-Svc-Account`, `SonarToken`, `NVD-API-Details`, `MFC_PATIENT_SERVICE_WEBAPP_FTPS_CREDENTIALS_<ENV>`, `configtool-helm`, `configtool-docker`.

**Secure files:** + Secure file → upload (`.npmrc`, `.pfx`, `kubeconfig`, `.p12`). Use:
```yaml
- task: DownloadSecureFile@1
  name: npmrc
  inputs: { secureFile: .npmrc }
- bash: cp $(npmrc.secureFilePath) $(Build.SourcesDirectory)/.npmrc
```

### 5.11 Classic release pipeline (still used in WAF)
Pipelines → Releases → **+ New** → template (*Empty job* / *Azure App Service deployment*)
| Area | What to set |
|---|---|
| **Artifacts** → + Add | Source type **Build**, project, **source pipeline** (`mfs-monitoring-app`), **default version** (Latest / *Latest from specific branch with tags* = `develop` / Specify at release time), **source alias** (`_mfs-monitoring-app` → folder name on agent) |
| ⚡ **Continuous deployment trigger** | On/off + **branch filters** (e.g. `*perf*`) |
| **Stages** | + Add → name (dev/sit/perf/prod) → **Pre-deployment conditions**: trigger (After release / After stage / **Manual only**), approvals, gates, artifact filters |
| **Tasks** (per stage) | **Agent job**: pool + **demands**, artifact download. Tasks: Bash / Azure CLI / Azure App Service deploy … |
| **Variables** | Pipeline vars + **Variable groups → Link** (scope release or stage) |
| Retention / Options / History | Keep N releases, name format `Release-$(rev:r)`, audit of edits |
- **Clone** a release (⋯ → Clone) = fastest way to make Perf from Dev (what I did for `mfs-monitoring-app-perf-release` and `mfc-patient-service-perf-release`).
- Run: **Create release** → pick stages/artifact version → Deploy. Failed → **Redeploy**.

### 5.12 Most-used tasks
| Task | Purpose |
|---|---|
| `NodeTool@0`, `UseDotNet@2`, `JavaToolInstaller@0`, `UsePythonVersion@0` | Install runtime |
| `Npm@1`, `Maven@3`, `DotNetCoreCLI@2`, `NuGetCommand@2` | Build |
| `SonarQubePrepare@7 / Analyze@7 / Publish@7` | Code quality gate |
| `dependency-check-build-task@6` | OWASP vulnerability scan |
| `PublishTestResults@2`, `PublishCodeCoverageResults@2` | Test tab |
| `ArchiveFiles@2`, `CopyFiles@2` | Package |
| `PublishPipelineArtifact@1` / `DownloadPipelineArtifact@2` | Pass files between jobs/stages/pipelines |
| `PublishBuildArtifacts@1` / `DownloadBuildArtifacts@1` | Older version (classic releases use these) |
| `AzureCLI@2` | Run `az` with a **service connection** |
| `AzureWebApp@1`, `AzureRmWebAppDeployment@4` | Deploy to App Service |
| `AzureResourceManagerTemplateDeployment@3` | ARM/Bicep |
| `Docker@2`, `HelmDeploy@0`, `KubernetesManifest@1` | Containers / AKS |
| `AzureKeyVault@2` | Pull secrets into variables |
| `UniversalPackages@0`, `NuGetAuthenticate@1`, `npmAuthenticate@0` | Azure Artifacts |
| `Cache@2` | Cache npm / maven / NVD data |

### 5.13 Pipeline settings & run options
- Pipeline ⋯ → **Settings**: YAML path, **Processing of new run requests** (Enabled / Paused / Disabled).
- ⋯ → **Triggers** (override YAML), **Variables** (UI vars, *settable at queue time*), **Manage security**, **Status badge**.
- **Run pipeline** screen: branch/tag, parameters, *Stages to run*, variables, *Enable system diagnostics* (`system.debug = true`) for detailed logs.
- Run page: **Rerun failed jobs**, **Retain**, download logs, **Tests**, **Code coverage**, **Artifacts** (published).

---

## 6. Service Connections

### 6.1 What it is
A **saved, secured login** from Azure DevOps to an outside system. Pipelines refer to it **by name**; secrets never appear in YAML.

| Type | For |
|---|---|
| **Azure Resource Manager** | Deploy to Azure (most common) |
| Docker Registry (ACR) | Push/pull images |
| Kubernetes | AKS / any cluster (kubeconfig, SA token, or Azure sub) |
| Generic / Azure Repos-Azure DevOps | Other org/project (e.g. `rxr-rxf-Renewalaccess` for templates repo) |
| SonarQube | Quality gate (`sonarServiceConnection`) |
| GitHub, Bitbucket, SSH, npm, NuGet, Maven | Code / feeds / servers |

### 6.2 Azure Resource Manager – authentication options
| Method | How it logs in | Secret? | Notes |
|---|---|---|---|
| **Workload identity federation – automatic** ✅ | ADO creates an **App registration** + **federated credential** and assigns **Contributor** on the scope | **No secret** (OIDC token) | Default now. Needs you to have Owner/User Access Admin + app-create rights |
| **Workload identity federation – manual** | You give existing app/managed identity ID; you add the federated credential (issuer + subject) in Entra | No | Used in locked-down companies |
| **Service principal (secret) – manual** | App ID + **client secret** + tenant | ⚠️ Yes, expires | Rotate before expiry (CCP SC failed with expired secret) |
| **Managed identity** | Self-hosted agent VM's identity | No | Only on Azure VM agents |
| Publish profile | App Service only | Yes | |

### 6.3 Create one (step by step)
Project settings → **Service connections** → **New service connection** → **Azure Resource Manager** → Next
| Field | Value / example |
|---|---|
| **Identity type** | App registration (automatic) / App registration or managed identity (manual) / Managed identity |
| **Credential** | **Workload identity federation** / Secret |
| **Scope level** | **Subscription** / Management group / Machine Learning workspace |
| **Subscription** | `rpu-nprod-rxrenewal-07` **(confirm)** |
| **Resource group** | Optional – limits the role assignment to one RG ✅ least privilege |
| **Service connection name** | e.g. `nprod-selflog-arm-sc` (naming: `<env>-<app>-arm-sc`) |
| Description | |
| **Security** | ☐ *Grant access permission to all pipelines* (leave unticked for prod) |
→ **Save** → ⋯ **Verify**.

**Manual WIF – fields you get from ADO and put in Entra**
| ADO shows | Put in Entra → App registration → Certificates & secrets → **Federated credentials** → *Other issuer* |
|---|---|
| **Issuer** | `https://vstoken.dev.azure.com/<org-guid>` |
| **Subject identifier** | `sc://WBA/WAF/<service-connection-name>` |
| Audience | `api://AzureADTokenExchange` |
Then in Azure: give the app an **RBAC role** on the scope.

### 6.4 After creating – security & RBAC
- **⋯ → Security**: add users/groups as **User** (can use) or **Administrator**; **Pipeline permissions** → add pipelines.
- **⋯ → Approvals and checks**: approvals / branch control for prod connections.
- **⋯ → Manage service principal / App registration**: jump to Entra app.
- **Azure side RBAC** – give the SC identity only what it needs:
| Task in pipeline | Role |
|---|---|
| `az storage blob upload-batch --auth-mode login` | **Storage Blob Data Contributor** (data plane!) |
| `az webapp deploy / stop / start` | **Website Contributor** on the web app/RG |
| ARM/Bicep deploy | **Contributor** on RG |
| Assign roles in a template | + **User Access Administrator** / RBAC Admin |
| Read Key Vault secrets | **Key Vault Secrets User** |
| Push to ACR | **AcrPush** |
| AKS deploy | **AKS Cluster User** + Kubernetes RBAC |
- ⚠️ **Contributor ≠ data access**: Contributor can manage the storage account but `--auth-mode login` upload still needs **Storage Blob Data Contributor**.

### 6.5 Using it in YAML
```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: nprod-selflog-arm-sc     # the service connection NAME
    scriptType: bash
    scriptLocation: inlineScript
    addSpnToEnvironment: true                   # exposes servicePrincipalId / idToken to script
    inlineScript: |
      az account show
      az storage blob upload-batch --account-name nprodselflgitstrg \
        -d dotnet-packages --destination-path "$(Build.Repository.Name)/$(runFolder)" \
        -s "$(Pipeline.Workspace)/dotnet-package" --auth-mode login --overwrite true
```
- ⚠️ `azureSubscription` value can't come from a **runtime** variable — use a literal, a `${{ }}` parameter, or a compile-time variable.

### 6.6 Old way vs new way (WAF reality)
| Old (MFS releases) | New (recommended) |
|---|---|
| SP **client secret** in variable group `NPROD-RXMF-SPA` + `az login --service-principal` in Bash | **ARM service connection with WIF** + `AzureCLI@2` |
| Secret visible to anyone with group *User* role, must be rotated | No secret, scoped per pipeline, approvals possible |

---

## 7. Azure Artifacts

### 7.1 Three different "artifacts" – don't confuse
| Name | What | Lifetime |
|---|---|---|
| **Pipeline artifact** (`PublishPipelineArtifact`) | Files of one run (zip, dist, jar) for later jobs/releases | Run retention |
| **Build artifact** (`PublishBuildArtifacts`) | Older version of the same | Run retention |
| **Azure Artifacts feed** | Package repository (NuGet, npm, Maven, Gradle, Python, Cargo, **Universal**) with versions | Until deleted / retention policy |

### 7.2 Create a feed
Artifacts → **+ Create Feed**
| Field | Options |
|---|---|
| **Name** | `waf-pdf-automation-board-report` |
| **Visibility** | Members of the org / specific people |
| **Upstream sources** | ✅ *Include packages from common public sources* (npmjs, nuget.org, Maven Central, PyPI) |
| **Scope** | **Project** (WAF) ✅ recommended / **Organization** |
- ⚙️ Feed settings: **Permissions**, **Views**, **Upstream sources**, **Retention** (max versions per package, delete packages not downloaded in N days).

### 7.3 Feed roles
| Role | Can |
|---|---|
| Feed Reader | Read/download |
| **Feed and Upstream Reader (Collaborator)** | + save packages from upstream |
| **Feed Publisher (Contributor)** | + **publish** packages |
| Feed Owner | + settings, permissions, delete |
- ⚠️ Pipeline publishing fails with 403 → add **`WAF Build Service (WBA)`** as **Feed Publisher (Contributor)**.

### 7.4 Views & upstreams
- Views: `@local` (all), `@prerelease`, `@release` → **promote** a tested version so consumers only see good ones.
- Upstream = proxy + cache of public registries → one URL in `.npmrc`/`nuget.config`, packages are kept even if removed upstream.

### 7.5 Use in pipelines
```yaml
# npm
- task: npmAuthenticate@0
  inputs: { workingFile: .npmrc }
- script: npm ci && npm publish

# NuGet
- task: NuGetAuthenticate@1
- script: dotnet nuget push *.nupkg --source WAF-feed --api-key az

# Universal package (real WAF example: Boards report)
- task: UniversalPackages@0
  inputs:
    command: publish
    publishDirectory: $(Build.ArtifactStagingDirectory)/report
    vstsFeedPublish: WAF/waf-pdf-automation-board-report
    vstsFeedPackagePublish: azure-boards-report
    versionOption: custom
    versionPublish: 1.0.$(Build.BuildId)
```
- WAF note: npm/maven mostly come from **OneIT Artifactory** (JFrog) via a secure `.npmrc` + `Artifactory-Svc-Account` group, not Azure Artifacts.

---

## 8. Test Plans (short)
Test Plans → **+ New Test Plan** → test suites (static / requirement-based / query-based) → **test cases** (steps + expected result) → **Execute** → mark Pass/Fail → create bug.
- Needs **Basic + Test Plans** access. Automated results from pipelines appear in the run's **Tests** tab (`PublishTestResults@2`) – the QE e2e pipeline publishes `e2e-results`.

---

## 9. Project Settings – every section

| Section | Item | What you do there |
|---|---|---|
| **General** | Overview | Name, description, visibility, **turn services on/off** (Boards/Repos/Pipelines/Test Plans/Artifacts), project admins |
| | Teams | Create teams (own backlog, area path, sprints) |
| | **Permissions** | Groups, users, membership, permissions (2.3) |
| | Notifications | Email subscriptions (build failed, PR assigned) |
| | **Service hooks** | Send events to Teams, Slack, ServiceNow, Jenkins, webhooks |
| | Dashboards | Who can edit dashboards |
| **Boards** | Project configuration | **Iterations** (sprints) & **Areas** |
| | Team configuration | Backlog levels, working days, bugs behaviour |
| | GitHub connections | Link GitHub repos to Boards |
| **Pipelines** | **Agent pools** | Project view of pools, security (User role) |
| | Parallel jobs | Hosted / self-hosted concurrency (bought at org level) |
| | **Settings** | ✅ *Limit job authorization scope to current project*, ✅ *Protect access to repositories in YAML*, *Disable creation of classic pipelines*, *Publish metadata from pipelines*, status badge anonymous access |
| | Test management | Flaky test detection |
| | Release retention | Days/releases to keep |
| | **Service connections** | Create/secure connections (section 6) |
| | XAML build services | Legacy |
| **Repos** | **Repositories** | Create, rename, delete, **security**, **policies** (all repos), settings |
| **Artifacts** | Storage | Feed storage usage |
| **Test** | Retention | Test result retention |

**Organization settings (org admin only)**: Users, **Billing** (parallel jobs, Basic licenses), Auditing (who changed what), **Global notifications**, Usage, Extensions (Marketplace: SonarQube, OWASP, etc.), **Microsoft Entra** (connect tenant), **Policies** (block PATs scope, allow public projects, **Third-party OAuth**, SSH), **Permissions**, **Agent pools** (create pools), Settings, **Pipelines settings** (same toggles at org level).

---

## 10. Security Best Practices (say these in an interview)
1. **Least privilege**: Contributors for devs, Project Admins only for leads; scope SC to RG, not subscription.
2. **No secrets in YAML**: service connections (WIF), Key Vault-linked variable groups, 🔒 secret variables.
3. **Protect prod**: branch policies on `master`, environment **approvals + branch control**, separate **prod service connection** and **prod agent** (`...AgentCore-Prod`).
4. **Pipeline permissions**: don't tick *grant access to all pipelines*; authorize per pipeline.
5. **Job scope** limited to project; *Protect access to repositories in YAML* on.
6. **PATs**: short expiry, minimal scope; prefer Entra / managed identities.
7. **Scanning**: SonarQube quality gate, OWASP Dependency-Check, (optional) Defender for DevOps / GHAS for Azure DevOps (secret & code scanning).
8. **Audit**: Org settings → Auditing; release History tab.

---

## 11. Common Errors & Fixes
| Error | Cause | Fix |
|---|---|---|
| *No agent found in pool X which satisfies demands* | Demand doesn't match any online agent | Check capabilities / agent online / spelling of `AgentRole` |
| *Not authorized to use resource / needs permission* | Pipeline not allowed on SC / VG / pool / env | **Permit** on run, or add pipeline in *Pipeline permissions* |
| *AADSTS7000222: client secret expired* | SP secret expired (seen on CCP SC) | Rotate secret / move to WIF (SC admin team) |
| *AuthorizationFailed … does not have authorization to perform action* | SC identity lacks Azure RBAC | Assign role on scope |
| *This request is not authorized to perform this operation using this permission* (storage 403) | Missing **data-plane** role or storage firewall | Storage Blob Data Contributor; run from self-hosted agent inside network |
| *npm ERR! 401 / E404 from Artifactory* | `.npmrc` not copied or token wrong | DownloadSecureFile + CopyFiles before `npm install` |
| *Could not find window / PyAutoGUI FailSafe* | Agent running as service (session 0) | Interactive agent with auto-logon |
| *'charmap' codec can't encode* | Windows console encoding | `PYTHONIOENCODING: utf-8` |
| *TF402455: Pushes to this branch are not permitted* | Branch policy | Create PR |
| *Variable group not found / can't link* | No **User** role on group | Library → group → Security |
| Release deploys old build | Artifact default version / branch filter | Set *Latest from specific branch* |
| Jar upload fails / app keeps old code | File locked by running app | Stop web app → upload → start (or `az webapp deploy --type jar`) |

---

## 12. BIG PROJECT – RxMF / MFS Monitor App (Walgreens WAF) end to end

### 12.1 What the project is
**Rx Micro-Fulfillment (RxMF) – MFS Monitor App**: a web app used to monitor pharmacy micro-fulfillment. It has:
| Part | Repo | Tech | Hosted on |
|---|---|---|---|
| **Frontend** | `mfs-monitoring-app` | **Angular 9**, Node 14 | **Storage static website** (`$web`) – Perf: `rxmfmfsperf01cusstr` |
| **Backend API** | `mfs-patient-service` | **Java 17 / Spring Boot / Maven** (`app.jar`) | **Azure App Service (Linux)** in `rxmf-mfs-<env>-01-cus-rg` |
| **Infra** | `rxmf-env-provisioning` | ARM JSON parameter files | Deployed by shared **CCP** pipeline `ccp-ent-infra-build` (IT Services project) |
| Other MFS microservices | `mfs-us-deployment-nprod` | Helm umbrella chart | **AKS** (namespace `sit-02`) + App Configuration |

**Environments:** Dev → SIT → **Perf** (I built this) → Prod.

### 12.2 Architecture picture
```
 Developer ──push──► Azure Repos (feature/* → develop → master)
                          │ PR + build validation (Sonar, OWASP, unit tests)
                          ▼
              ┌──────── CI (self-hosted WBA-WAF-AgentPool-1) ────────┐
              │ npm/ng build  ◄── OneIT Artifactory (.npmrc)          │
              │ mvn install   ◄── Artifactory (settings)              │
              │ SonarQube gate · OWASP Dependency-Check · tests       │
              │ publish artifacts: ui-dist.zip , api-app.jar          │
              └───────────────────────────────────────────────────────┘
                          │ (pipeline artifacts)
                          ▼
     Deploy Dev ─► Deploy SIT ─► Deploy Perf ─► [2 approvers] ─► Deploy Prod
        │ ARM service connection (nprod / prod) → Azure
        ├─ UI : az storage blob upload-batch → <storage>/$web
        └─ API: az webapp deploy --type jar → <web app>  (Key Vault refs for secrets)

 Infra: rxmf-env-provisioning (JSON) ─► New-CcpDeployment.ps1 ─► ccp-ent-infra-build (IT Services)
        ─► ARM incremental deploy: RG, App Service plan + web app, Storage, Key Vault, App Insights
```

### 12.3 How it is set up TODAY (real)
| Item | Real setup |
|---|---|
| CI | YAML `mfs-monitoring-app` (26453) and `mfs-patient-service` (26554), `trigger: none`, env from branch |
| CD | **Classic releases** per env: `*-dev-release` (CD), `*-sit-release` (CD), **`*-perf-release` (manual / `*perf*` branches, mine)**, `*-prod-release` (2 approvals) |
| Agent | `WBA-WAF-AgentPool-1` + demand `AgentRole -equals WBA-WAF-CustomRepos-AgentCore` (prod: `...-Prod`) |
| Azure login | SP secret in `NPROD-RXMF-SPA` / `PROD-RXMF-SPA` + `az login --service-principal` |
| UI deploy | unzip `dist` bundle → `az storage blob upload-batch -d '$web' --auth-mode login` |
| API deploy | stop web app → **FTPS** `lftp mput app.jar` (`*_FTPS_CREDENTIALS_*` group) → start web app |
| Quality | SonarQube (`WBA:WAF:mfs-monitoring-app`), OWASP Dependency-Check (NVD key), JUnit results |
| Infra | CCP pipeline (ARM incremental) from `rxmf-env-provisioning` JSON (e.g. `allowSharedKeyAccess` fix) |
| My work | Perf releases for UI + API, `Feature/Azurepipeline` branch with a parameterised YAML (`targetEnvironment` incl. `perf`), `*perf*` branch rule |

### 12.4 Target design – one multi-stage YAML (how I present it)
Improvements over today: **one YAML for CI + CD**, **templates**, **Environments with approvals**, **ARM service connections (WIF)** instead of SP secrets, **`az webapp deploy`** instead of FTPS.

> Names of Dev/SIT/Prod resources and service connections below are **placeholders – (confirm)** before using. Perf names are real.

**Repo layout**
```
mfs-monitoring-platform-pipeline/          (or inside each repo)
├── azure-pipelines.yml
└── templates/
    ├── build-angular.yml
    ├── build-java.yml
    ├── deploy-ui-storage.yml
    └── deploy-api-webapp.yml
```

#### azure-pipelines.yml
```yaml
# RxMF MFS Monitor App – CI + CD (UI + API) for dev / sit / perf / prod
name: mfs-monitor-$(Date:yyyyMMdd)$(Rev:.r)

trigger:
  branches:
    include: [develop, master, 'release/*', '*perf*']
pr: none                                   # PRs validated via branch policy

parameters:
- name: targetEnvironment
  displayName: Deploy up to
  type: string
  default: auto
  values: [auto, dev, sit, perf, prod]

resources:
  repositories:
  - repository: ui
    type: git
    name: WAF/mfs-monitoring-app
    ref: ${{ variables['Build.SourceBranch'] }}   # same branch name in both repos (runtime $() not allowed here)
  - repository: api
    type: git
    name: WAF/mfs-patient-service
    ref: ${{ variables['Build.SourceBranch'] }}   # same branch name in both repos (runtime $() not allowed here)

variables:
- group: Artifactory-Svc-Account
- group: SonarToken
- group: NVD-API-Details
- name: isMaster
  value: ${{ eq(variables['Build.SourceBranch'], 'refs/heads/master') }}
- name: isDevelop
  value: ${{ eq(variables['Build.SourceBranch'], 'refs/heads/develop') }}
- name: isPerf
  value: ${{ contains(variables['Build.SourceBranch'], 'perf') }}

pool:
  name: WBA-WAF-AgentPool-1
  demands:
  - AgentRole -equals WBA-WAF-CustomRepos-AgentCore

stages:
# ─────────────────────────── CI ───────────────────────────
- stage: Build
  displayName: Build & quality gates
  jobs:
  - template: templates/build-angular.yml
    parameters:
      repoAlias: ui
      sonarProjectKey: WBA:WAF:mfs-monitoring-app
  - template: templates/build-java.yml
    parameters:
      repoAlias: api
      sonarProjectKey: WBA:WAF:mfs-patient-service

# ─────────────────────────── CD ───────────────────────────
- stage: Deploy_Dev
  dependsOn: Build
  condition: and(succeeded(), or(eq('${{ parameters.targetEnvironment }}','dev'), and(eq('${{ parameters.targetEnvironment }}','auto'), eq(variables.isMaster,'False'), eq(variables.isDevelop,'False'), eq(variables.isPerf,'False'))))
  jobs:
  - template: templates/deploy-ui-storage.yml
    parameters: { env: dev, serviceConnection: nprod-rxmf-arm-sc, storageAccount: rxmfmfsdev01cusstr }
  - template: templates/deploy-api-webapp.yml
    parameters: { env: dev, serviceConnection: nprod-rxmf-arm-sc, resourceGroup: rxmf-mfs-dev-01-cus-rg, webApp: rxmf-sfmonapp-dev-01-app-service1 }

- stage: Deploy_SIT
  dependsOn: Build
  condition: and(succeeded(), or(eq('${{ parameters.targetEnvironment }}','sit'), and(eq('${{ parameters.targetEnvironment }}','auto'), eq(variables.isDevelop,'True'))))
  jobs:
  - template: templates/deploy-ui-storage.yml
    parameters: { env: sit, serviceConnection: nprod-rxmf-arm-sc, storageAccount: rxmfmfssit01cusstr }
  - template: templates/deploy-api-webapp.yml
    parameters: { env: sit, serviceConnection: nprod-rxmf-arm-sc, resourceGroup: rxmf-mfs-sit-cus-rg, webApp: rxmf-sfmonapp-sit-dev-app-service1 }

- stage: Deploy_Perf
  dependsOn: Build
  condition: and(succeeded(), or(eq('${{ parameters.targetEnvironment }}','perf'), and(eq('${{ parameters.targetEnvironment }}','auto'), eq(variables.isPerf,'True'))))
  jobs:
  - template: templates/deploy-ui-storage.yml
    parameters: { env: perf, serviceConnection: nprod-rxmf-arm-sc, storageAccount: rxmfmfsperf01cusstr }
  - template: templates/deploy-api-webapp.yml
    parameters: { env: perf, serviceConnection: nprod-rxmf-arm-sc, resourceGroup: rxmf-mfs-perf-01-cus-rg, webApp: rxmf-sfmonapp-perf-01-app-service1 }

- stage: Deploy_Prod
  dependsOn: Build
  condition: and(succeeded(), eq(variables.isMaster,'True'), in('${{ parameters.targetEnvironment }}','auto','prod'))
  pool:
    name: WBA-WAF-AgentPool-1
    demands:
    - AgentRole -equals WBA-WAF-CustomRepos-AgentCore-Prod
  jobs:
  - template: templates/deploy-ui-storage.yml
    parameters: { env: prod, serviceConnection: prod-rxmf-arm-sc, storageAccount: rxmfmfsprod01cusstr }
  - template: templates/deploy-api-webapp.yml
    parameters: { env: prod, serviceConnection: prod-rxmf-arm-sc, resourceGroup: rxmf-mfs-prod-01-cus-rg, webApp: rxmf-sfmonapp-prod-01-app-service1 }
# Prod approvals (2 approvers) + branch control (master only) live on the
# Environment "rxmf-prod" – not in YAML.
```

#### templates/build-angular.yml
```yaml
parameters:
- name: repoAlias
  type: string
- name: sonarProjectKey
  type: string

jobs:
- job: BuildUI
  displayName: Build Angular UI
  steps:
  - checkout: ${{ parameters.repoAlias }}
    fetchDepth: 0

  - task: DownloadSecureFile@1          # Artifactory login for npm
    name: npmrc
    inputs: { secureFile: .npmrc }
  - bash: cp "$(npmrc.secureFilePath)" "$(Build.SourcesDirectory)/.npmrc"
    displayName: Place .npmrc

  - task: NodeTool@0
    inputs: { versionSpec: 14.x }

  - task: Cache@2
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      path: $(Pipeline.Workspace)/.npm

  - task: SonarQubePrepare@7
    inputs:
      SonarQube: $(sonarServiceConnection)
      scannerMode: cli
      configMode: manual
      cliProjectKey: ${{ parameters.sonarProjectKey }}
      extraProperties: sonar.javascript.lcov.reportPaths=coverage/boilerplate/lcov.info

  - bash: |
      export NODE_OPTIONS=--max_old_space_size=6144
      npm ci --cache $(Pipeline.Workspace)/.npm
      npx ng test --watch=false --code-coverage
      npx ng build --prod
    displayName: npm ci, test, build

  - task: dependency-check-build-task@6
    inputs:
      projectName: mfs-monitoring-app
      scanPath: package-lock.json
      format: JUNIT
      additionalArguments: --nvdApiKey $(NVD_API_KEY)
  - task: PublishTestResults@2
    condition: succeededOrFailed()
    inputs: { testResultsFiles: '**/dependency-check-junit.xml' }

  - task: SonarQubeAnalyze@7
  - task: SonarQubePublish@7
    inputs: { pollingTimeoutSec: '300' }

  - task: ArchiveFiles@2
    inputs:
      rootFolderOrFile: dist
      includeRootFolder: false
      archiveFile: $(Build.ArtifactStagingDirectory)/ui-dist.zip
  - publish: $(Build.ArtifactStagingDirectory)/ui-dist.zip
    artifact: ui
```

#### templates/build-java.yml
```yaml
parameters:
- name: repoAlias
  type: string
- name: sonarProjectKey
  type: string

jobs:
- job: BuildAPI
  displayName: Build Java API
  steps:
  - checkout: ${{ parameters.repoAlias }}
    fetchDepth: 0

  - task: JavaToolInstaller@0
    inputs: { versionSpec: '17', jdkArchitectureOption: x64, jdkSourceOption: PreInstalled }

  - task: SonarQubePrepare@7
    inputs:
      SonarQube: $(sonarServiceConnection)
      scannerMode: other
      extraProperties: sonar.projectKey=${{ parameters.sonarProjectKey }}

  - task: Maven@3
    displayName: mvn clean verify (unit tests + Sonar)
    inputs:
      mavenPomFile: pom.xml
      goals: clean verify
      options: -s settings.xml -Dartifactory.user=$(ARTIFACTORY_USER) -Dartifactory.password=$(ARTIFACTORY_PASSWORD)
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'
      javaHomeOption: JDKVersion
      jdkVersionOption: '1.17'
      sonarQubeRunAnalysis: true

  - task: SonarQubePublish@7
    inputs: { pollingTimeoutSec: '300' }

  - bash: |
      JAR=$(find target -name 'mfc-patient-service-*.jar' ! -name '*.original' | head -1)
      cp "$JAR" "$(Build.ArtifactStagingDirectory)/app.jar"
    displayName: Pick runnable jar
  - publish: $(Build.ArtifactStagingDirectory)/app.jar
    artifact: api
```

#### templates/deploy-ui-storage.yml
```yaml
parameters:
- name: env
  type: string
- name: serviceConnection
  type: string
- name: storageAccount
  type: string

jobs:
- deployment: DeployUI_${{ parameters.env }}
  displayName: UI → ${{ parameters.storageAccount }}/$web
  environment: rxmf-${{ parameters.env }}          # approvals/checks live here
  strategy:
    runOnce:
      deploy:
        steps:
        - download: current
          artifact: ui
        - bash: unzip -o "$(Pipeline.Workspace)/ui/ui-dist.zip" -d "$(Pipeline.Workspace)/dist_out"
          displayName: Unzip dist
        - task: AzureCLI@2
          displayName: Upload to static website
          inputs:
            azureSubscription: ${{ parameters.serviceConnection }}   # WIF – no secret
            scriptType: bash
            scriptLocation: inlineScript
            inlineScript: |
              az storage blob upload-batch \
                --account-name ${{ parameters.storageAccount }} \
                --destination '$web' \
                --source "$(Pipeline.Workspace)/dist_out" \
                --overwrite --auth-mode login
              # SC identity needs: Storage Blob Data Contributor
```

#### templates/deploy-api-webapp.yml
```yaml
parameters:
- name: env
  type: string
- name: serviceConnection
  type: string
- name: resourceGroup
  type: string
- name: webApp
  type: string

jobs:
- deployment: DeployAPI_${{ parameters.env }}
  displayName: API → ${{ parameters.webApp }}
  dependsOn: DeployUI_${{ parameters.env }}
  environment: rxmf-${{ parameters.env }}
  strategy:
    runOnce:
      deploy:
        steps:
        - download: current
          artifact: api
        - task: AzureCLI@2
          displayName: Deploy jar (replaces stop → FTPS → start)
          inputs:
            azureSubscription: ${{ parameters.serviceConnection }}
            scriptType: bash
            scriptLocation: inlineScript
            inlineScript: |
              set -e
              az webapp deploy -g ${{ parameters.resourceGroup }} -n ${{ parameters.webApp }} \
                --src-path "$(Pipeline.Workspace)/api/app.jar" --type jar --restart true
              # SC identity needs: Website Contributor on the web app / RG
      postRouteTraffic:
        steps:
        - bash: |
            for i in {1..10}; do
              code=$(curl -s -o /dev/null -w '%{http_code}' https://${{ parameters.webApp }}.azurewebsites.net/actuator/health)
              [ "$code" = "200" ] && echo "Healthy" && exit 0
              sleep 15
            done
            echo "##vso[task.logissue type=error]Health check failed"; exit 1
          displayName: Smoke test /actuator/health
```

### 12.5 One-time setup for this project (what to create & link)
| # | Create | Where | Link / note |
|---|---|---|---|
| 1 | Repos `mfs-monitoring-app`, `mfs-patient-service` + branch policies on `develop`/`master` | Repos | Build validation = this pipeline |
| 2 | Secure file `.npmrc`, groups `Artifactory-Svc-Account`, `SonarToken`, `NVD-API-Details` | Library | Pipeline permissions → this pipeline |
| 3 | Service connections `nprod-rxmf-arm-sc`, `prod-rxmf-arm-sc` (ARM, **WIF**, scoped to RGs) **(confirm names)** | Project settings → Service connections | Azure RBAC: Storage Blob Data Contributor + Website Contributor |
| 4 | SonarQube service connection | Service connections | `sonarServiceConnection` variable |
| 5 | Environments `rxmf-dev`, `rxmf-sit`, `rxmf-perf`, `rxmf-prod` | Pipelines → Environments | Prod: **2 approvers + branch control (master)** + exclusive lock |
| 6 | Agent pool access `WBA-WAF-AgentPool-1` (User role) | Project settings → Agent pools | demand `AgentRole` |
| 7 | Infra per env via CCP JSON | `rxmf-env-provisioning` → `New-CcpDeployment.ps1` | Storage static website on, web app Java 17, Key Vault + managed identity |
| 8 | Pipeline from YAML | Pipelines → New → Existing YAML | First run → **Permit** resources |

### 12.6 How I explain it in 60 seconds
*"Our RxMF Monitor App has an Angular UI and a Java Spring Boot API. Code is in Azure Repos with Git-flow: feature → develop → master, protected by branch policies with build validation. CI runs on our self-hosted pool because packages come from internal Artifactory; it runs unit tests, a SonarQube quality gate and OWASP Dependency-Check, then publishes the UI dist zip and the API jar as pipeline artifacts. CD deploys per environment – the branch decides Dev, SIT or Perf, and master goes to Prod through an environment with two approvers. The UI goes to a storage static website with `az storage blob upload-batch`, the API to App Service. Infra is created through our CCP pipeline from JSON parameter files. Today releases log in with a service principal from a variable group; I'm moving them to ARM service connections with workload identity federation so no secret is stored. I personally built the Perf environment pipelines and the .NET package and QE automation pipelines."*

---

## 13. Interview Questions – Quick Answers

| Question | Answer |
|---|---|
| Org vs project? | Org = top container (users, billing, Entra). Project = security & settings boundary holding Boards/Repos/Pipelines/Artifacts |
| Access level vs permission? | Access level = which features (license). Permission = what you can do (groups/roles) |
| How do you give a dev access to deploy to SIT? | Contributors group + **User** on SIT service connection / environment / variable group + pipeline permission |
| Stage vs job vs step? | Stage = phase, Job = runs on one agent, Step = one task/script |
| How to share files between jobs? | `publish` / `download` pipeline artifacts (jobs may run on different agents) |
| `$()` vs `${{ }}` vs `$[ ]`? | Runtime macro / compile time / runtime expression |
| Parameter vs variable? | Parameter = typed, compile-time, chosen at queue; variable = string, can change at runtime |
| Hosted vs self-hosted agent? | Hosted = clean MS VM, internet only. Self-hosted = your VM, private network access, keep caches |
| How do you secure secrets? | Key Vault-linked variable groups, secret variables, secure files, WIF service connections, never in YAML |
| What is WIF? | OIDC token exchange: ADO proves its identity to Entra via a federated credential – no client secret to store or rotate |
| How do you enforce approvals in YAML? | Environment → Approvals and checks (not in YAML) + deployment job |
| How to reuse pipelines across 10 repos? | Templates (step/job/stage/extends) in a shared repo, `resources.repositories` |
| Release (classic) vs YAML multi-stage? | Classic = UI, separate from code. YAML = versioned, reviewed, templates, environments. Prefer YAML |
| Rollback? | Redeploy previous run / release, or `az webapp deployment slot swap` back |
| Zero-downtime deploy? | App Service **deployment slots** (deploy to staging → warm-up → swap) |
| Pipeline artifact vs Azure Artifacts? | Run output vs versioned package feed |
| Pipeline fails with 403 on storage? | Data-plane RBAC missing or storage firewall – use self-hosted agent + Storage Blob Data Contributor |
| How to run tests that need a desktop? | Self-hosted Windows agent in **interactive** mode with auto-logon |
| How to trigger CD after CI? | `resources.pipelines` trigger, or classic release CD trigger on artifact |
| Branch policy bypass? | Only via *Bypass policies* permission – keep minimal |

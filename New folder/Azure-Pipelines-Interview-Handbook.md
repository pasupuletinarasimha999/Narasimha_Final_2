# Azure DevOps Pipelines — Interview & Memory Handbook

> **WAF project | Azure Web App + AKS | CI/CD, authentication, security and troubleshooting**  
> Study order: **Memory map → Authentication → YAML → Project examples → Interview scenarios**

This handbook condenses the four pipelines in `WAF-Pipelines-WebApp-and-AKS.md` (source dated 5 December 2026). The project facts below come from that file. Explanations, simplified YAML and recommended improvements are interview preparation, not claims that the changes were implemented. The snippets are learning skeletons, not drop-in replacements for production pipelines.

---

## 1. One-page memory map — revise before every interview

```text
                         AZURE DEVOPS
                               │
           Trigger → Resources → Variables → Stages
                               │
                    Stage → Job → Step → Task
                               │
                         AGENT / POOL
                               │
                Checkout → Build → Test → Package
                         ┌─────┴─────┐
                         │           │
                      WEB APP       AKS
                         │           │
                        ZIP      Docker image + Helm chart
                         │           │
                    ADO artifact    ACR (OCI registry)
                         │           │
                  Approval/checks before deployment
                         │           │
                     Download     az aks get-credentials
                     App settings kubelogin + ACR login
                     AzureWebApp  helm upgrade --install
                         │           │
                       /health    kubectl rollout status

### 30-second project answer

> In the WAF project, we have two App Service pipelines and two AKS pipelines. The App Service pipelines build Python or Angular plus FastAPI, publish a ZIP and deploy using an Azure Resource Manager service connection. The AKS pipelines use shared Java and Node templates, build and push Docker images and Helm charts to ACR, then deploy using Helm. Azure DevOps uses its job token for Git operations and Azure service connections for Azure access. For AKS, we retrieve the kubeconfig and use kubelogin with Azure CLI authentication. We verify Web Apps using health checks and AKS deployments using rollout status. Deployment environments provide a place to configure approvals and track releases.

---

**Repository pattern:** Java and Node pipelines import `dev-ci-cd-template.yml` and `node-dev-ci-cd-template.yml` respectively from `waf-order-hub-infra`, under `rpu-nprod-waf/pipelines/` on `develop`. Both read `waf-mfs-dev-01-infrastructure` variable group. The Node caller overrides the ACR and namespace.

### 3.2 What happens when `AzureCLI@2` runs?

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: 'rpu-np-uami-service-connection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az account show --query '{tenant:tenantId,subscription:id}' -o json
      az group show --name my-resource-group
```

```text
ADO resolves the service connection and checks pipeline permission
           ↓
Azure task authenticates as the connection's configured identity
           ↓
Microsoft Entra issues Azure access token(s)
           ↓
Azure CLI selects the configured subscription/context
           ↓
ARM or target service validates token and authorizes the action
           ↓
Script runs with the resulting CLI session
```

- `azureSubscription` means **service connection name**, not subscription ID.
- `scriptType: bash` selects the shell; `scriptLocation: inlineScript` selects script source; `inlineScript: |` starts a multiline YAML string. Use `scriptPath` for a checked-in script instead.
- No manual `az login` is normally required within this task. A plain Bash task does not automatically receive the Azure CLI task's session. Keep dependent Azure commands within that task or authenticate each Azure task separately.
- `addSpnToEnvironment: true` can expose `servicePrincipalId`, `tenantId`, and either `servicePrincipalKey` or `idToken` to the script for applicable connection types. These are sensitive credentials; never log them. Most Azure CLI commands do not need this option.

**How to create a WIF service connection from scratch — remember I-D-F-R-V-A**

1. **Identity:** Azure portal → App registrations → New registration, or Managed Identities → Create UAMI. Copy client ID and tenant ID.
2. **Draft:** ADO → Project settings → Service connections → New → Azure Resource Manager → manual app registration/managed identity + WIF → enter identity details, scope and connection name; keep as draft.
3. **Federate:** copy issuer and subject from ADO. App registration → Certificates & secrets → Federated credentials, or UAMI → Federated credentials → add trust using exact values.
4. **Role:** Azure resource/RG → Access control (IAM) → Add role assignment → assign least-privilege role to identity.
5. **Verify:** return to ADO → finish setup → verify and save.
6. **Authorize:** allow the required pipeline to use this connection; configure approvals/checks separately when needed.

Automatic app registration + WIF setup can create the identity and federation when the operator has suitable permissions. Subscription Owner alone does not necessarily grant Entra app-registration permissions. WIF removes secret rotation, not the need for restricted RBAC and approvals.

### 3.6 ACR + AKS: three independent authorization gates

```text
Pipeline identity ── az acr login ──→ ACR: image/chart push + chart pull
Pipeline identity ── get-credentials ─→ ARM: retrieve cluster user kubeconfig
Pipeline identity ── kubelogin ───────→ AKS API: deploy resources (RBAC)
AKS kubelet identity ─────────────────→ ACR: pull container image at runtime
```

`az aks get-credentials` obtains kubeconfig; it does not grant deploy permission. `kubelogin convert-kubeconfig -l azurecli` configures token acquisition through the active CLI context for an Entra-integrated AKS cluster. Azure RBAC for Kubernetes authorization or native K8s RBAC checks the actual requested resource action. Helm additionally needs permissions for its release storage (normally Secrets). `az acr login` authenticates the agent, **not the AKS node**. For ABAC-enabled registries, use explicit repository-reader assignment instead of `--attach-acr`. [Kubelogin](https://learn.microsoft.com/en-us/azure/aks/kubelogin-authentication) · [ACR integration](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration)

---

## 4. YAML skeleton — write it from memory

**PTRVS → SJST.** Parameters and resources are optional. `pool` can be declared at pipeline, stage or job level.

```yaml
parameters:
- name: deploy
  type: boolean
  default: true

trigger:
  branches:
    include: [main]

resources:
  repositories:
  - repository: templates
    type: git
    name: waf-order-hub-infra
    ref: refs/heads/develop

variables:
- group: waf-mfs-dev-01-infrastructure
- name: artifactName
  value: drop

stages:
- stage: Build
  jobs:
  - job: BuildJob
    pool:
      vmImage: ubuntu-latest
    steps:
    - checkout: self
    - bash: echo "Build and test here"

- stage: Deploy
  dependsOn: Build
  condition: and(succeeded(), ${{ eq(parameters.deploy, true) }})
  jobs:
  - deployment: DeployJob
    pool:
      vmImage: ubuntu-latest
    environment: development
    strategy:
      runOnce:
        deploy:
          steps:
          - bash: echo "Deploy and verify here"
```

| Keyword | Answer in an interview |
|---|---|
| `trigger` | CI on branch/path changes; `none` disables CI trigger, not necessarily every other trigger |
| `pr` | YAML PR trigger for supported repos such as GitHub; Azure Repos Git uses branch policy build validation |
| `resources` | Other repositories, pipelines or supported external resources |
| `variables` | String configuration, secrets, variable groups, predefined variables |
| `parameters` | Typed inputs resolved during template parsing; no secret support |
| `dependsOn` | Dependency graph; independent jobs/stages may run concurrently subject to capacity |
| `condition` | Runtime execution gate; include `succeeded()` when previous success is required |
| `pool` | Agent selection; `vmImage` for Microsoft-hosted, `name` for named pools |
| `demands` | Match required capabilities on agents in a named pool |
| `job` | Unit of work executed on an agent; different jobs may have different machines |
| `deployment` | Special job tracking deployment history against an ADO environment |
| `environment` | Logical deployment target / protected resource in ADO; not itself an Azure RG or K8s namespace |
| `runOnce` | Single deployment strategy lifecycle; `deploy.steps` executes deployment steps |
| `task: Name@2` | Task name and major version, not app version |

### 4.1 Variables, parameters, expressions

| Syntax | When / why | Example |
|---|---|---|
| `${{ }}` | Expand templates, parameters, conditional stages, jobs and steps(**Compile Time**) | `${{ parameters.serviceConnection }}` |
| `$( )` | Build ID, resource names, service connections and image tags | `$(Build.BuildId)` |
| `$[ ]` | Previous stage outputs, dependencies and runtime variables(**Runtime Evalution**) | `$[ stageDependencies.Build.BuildJob.outputs['version.tag'] ]` |
| `$VAR` / `${VAR}` | Shell environment expansion inside Bash | `$SYSTEM_ACCESSTOKEN` |

### 4.2 Pass variables between stages — NAME, OUTPUT, READ

```yaml
stages:
- stage: Build
  jobs:
  - job: BuildAndPush
    steps:
    - bash: |
        echo "##vso[task.setvariable variable=imageTag;isOutput=true]1.2.3"
      name: docker

- stage: Deploy
  dependsOn: Build
  variables:
    imageTag: $[ stageDependencies.Build.BuildAndPush.outputs['docker.imageTag'] ]
  jobs:
  - job: DeployJob
    steps:
    - bash: echo "Deploy image $(imageTag)"
```

- Within same job: set normal variable using `task.setvariable`; consume in a subsequent step with `$(name)`. A named output step uses `$(step.variable)` within that job.
- Across jobs: `$[ dependencies.JobName.outputs['step.variable'] ]`.
- Across stages (job variable mapping): `$[ stageDependencies.Stage.Job.outputs['step.variable'] ]` plus dependency.
- Variables carry small metadata, not ZIP files or images. Use artifacts/registry for those.

### 4.3 Paths and agent memory

| Variable | Purpose |
|---|---|
| `$(Build.SourcesDirectory)` | Checkout source root; multi-repo checkout usually creates child directories |
| `$(Build.ArtifactStagingDirectory)` | Prepare files before publication |
| `$(Pipeline.Workspace)` | Pipeline working root, common location for downloaded artifacts |
| `$(Build.BuildId)` | Unique run ID |
| `$(Build.BuildNumber)` | Display/build number; may be customized |
| `$(Build.SourceBranch)` | Full branch ref (e.g. `refs/heads/feature/test`) |
| `$(Build.SourceVersion)` | Commit SHA |
---
## 5. Web App deployment — Zip, Set, Ship, Check

### 5.2 Simplified Web App YAML — core deployment skeleton

This teaching version uses pipeline artifacts consistently and builds vendored dependencies; replace the sample resource values, agent setup and health response expectations for your environment.

```yaml
trigger:
  branches:
    include: [main]

variables:
  webAppName: rpu-nonprod-vivid-dashboard-service
  resourceGroup: rpu-nprod-vivid
  appDir: $(Build.SourcesDirectory)/VIVID/services/vivid-dashboard-service

pool:
  vmImage: ubuntu-latest

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - checkout: self
    - task: UsePythonVersion@0
      inputs:
        versionSpec: '3.13'
    - bash: |
        set -euo pipefail
        cd "$(appDir)"
        python -m pip install -r requirements.txt -t .python_packages/lib/site-packages
    - task: ArchiveFiles@2
      inputs:
        rootFolderOrFile: $(appDir)
        includeRootFolder: false
        archiveType: zip
        archiveFile: $(Build.ArtifactStagingDirectory)/app.zip
    - publish: $(Build.ArtifactStagingDirectory)/app.zip
      artifact: drop

- stage: Deploy
  dependsOn: Build
  condition: succeeded()
  jobs:
  - deployment: DeployJob
    environment: nprod-vivid
    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: drop
          - task: AzureCLI@2
            inputs:
              azureSubscription: vivid-service-connection
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                az webapp config appsettings set \
                  -g "$(resourceGroup)" -n "$(webAppName)" \
                  --settings SCM_DO_BUILD_DURING_DEPLOYMENT=false \
                  ENABLE_ORYX_BUILD=false \
                  PYTHONPATH=/home/site/wwwroot/.python_packages/lib/site-packages \
                  --output none
          - task: AzureWebApp@1
            inputs:
              azureSubscription: vivid-service-connection
              appType: webAppLinux
              appName: $(webAppName)
              package: $(Pipeline.Workspace)/drop/app.zip
              runtimeStack: 'PYTHON|3.13'
              startUpCommand: 'gunicorn -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000'
          - task: AzureCLI@2
            inputs:
              azureSubscription: vivid-service-connection
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                set -e
                HOST=$(az webapp show -g "$(resourceGroup)" \
                  -n "$(webAppName)" --query defaultHostName -o tsv)
                curl --fail --silent --show-error --retry 12 \
                  --retry-delay 10 --retry-all-errors --max-time 15 \
                  "https://$HOST/health"
```

The original uses `PublishBuildArtifacts@1` + `DownloadPipelineArtifact@2` (supported in Azure DevOps Services); new examples use pipeline artifacts for consistency. Add gating tests before archiving and validate Python dependencies, runtime and startup command. The real health logic additionally checks HTTP status and, for the Python service, JSON fields.


## 6. AKS deployment — Build, Push, Chart, Tag, Helm

### 6.1 Caller + shared template architecture

```text
Service repository             Infrastructure repository
azure-pipelines.yml            waf-order-hub-infra
       │                             │
       ├─ variable group             ├─ Java / Node pipeline templates
       └─ template parameters ──────►├─ Helm charts
                                     └─ Environment values files
```

Caller from the Java service (essential parameters retained):

```yaml
trigger:
  branches:
    include: [develop]

resources:
  repositories:
  - repository: templates
    type: git
    name: waf-order-hub-infra
    ref: refs/heads/develop

variables:
- group: waf-mfs-dev-01-infrastructure

stages:
- template: rpu-nprod-waf/pipelines/dev-ci-cd-template.yml@templates
  parameters:
    serviceName: ic-plus-adaptor
    moduleId: ic-plus-adaptor
    buildPath: ic-plus-adaptor
    dockerfilePath: Dockerfile
    pomPath: pom.xml
    jdkVersion: '1.17'
    poolName: $(poolName)
    acrName: $(acrName)
    aksCluster: $(aksCluster)
    resourceGroup: $(resourceGroup)
    namespace: $(namespace)
    serviceConnection: $(serviceConnection)
    subscription: $(subscription)
    enableSonarQube: true
    sonarQubeServiceConnection: $(sonarQubeServiceConnection)
```

The Node caller changes template to `node-dev-ci-cd-template.yml`, service to `hdnet-ui`, ACR to `wafhddev01eu2acr`, namespace to `waf-hd`, and omits Java/Sonar parameters. The full Java caller also specifies Sonar project and branch configuration. For new templates, prefer compile-time literal/parameter service connection names for reliable protected-resource checks.

### 6.2 Build stage — what differs and what stays the same

| Step | Java template | Node template |
|---|---|---|
| Checkout | Service + infra repos | Same |
| Version | Maven `pom.xml` | Node `package.json` |
| Commit identity | `git rev-parse --short=8 HEAD` | Same |
| Version gate | Check Git tag `serviceName/vVERSION` does not exist | Same |
| Build | `mvn clean package` (reactor: `-pl module -am`) | `npm ci` → `npm test -- --watch=false` → `npm run build` |
| Dependency auth | Azure Artifacts Maven feed | No private npm authentication shown |
| Code quality | Sonar prepare/analysis/publish if enabled | Not shown |
| Artifact | JAR incorporated into image | `dist` incorporated into image |
| Common release | Docker image push → Helm chart package/push → Git tag → publish `buildInfo` | Same |

Maven authentication excerpt:

```yaml
- task: Maven@4
  inputs:
    mavenPomFile: pom.xml
    goals: clean package
    options: '-pl ic-plus-adaptor -am -DskipTests=false'
    jdkVersionOption: '1.17'
    mavenAuthenticateFeed: true
    artifactsFeeds: waf-order-hub
```

For a private npm feed, use a compatible `npmAuthenticate@0` task and an `.npmrc` pointing at the feed; grant the Build Service feed permissions. Sonar uses its own service connection/token, not ARM service connection. A quality gate report is not proof of an enforced failure gate: verify that a failed gate actually blocks promotion. The original Java template defaults `skipTests: true`; do not claim tests are mandatory in that pipeline.

### 6.3 Core build/push + deploy template skeleton

This is a generic, condensed stage template inspired by both WAF templates. It assumes build/test steps create Dockerfile inputs, the named pool has required tooling, and the source/infra layout contains the chart and values file. The real template passes version and SHA tags plus chart version and publishes metadata; here one commit-based tag is sufficient for the learning example.

```yaml
parameters:
- name: serviceName
  type: string
- name: serviceConnection
  type: string
- name: poolName
  type: string
- name: acrName
  type: string
- name: aksCluster
  type: string
- name: resourceGroup
  type: string
- name: namespace
  type: string
- name: chartVersion
  type: string
  default: '1.0.0' # Supply a unique SemVer for each chart release

stages:
- stage: Build
  jobs:
  - job: BuildAndPush
    pool:
      name: ${{ parameters.poolName }}
    steps:
    - checkout: self
      path: s/app
    - checkout: templates
      path: s/infra
    # Insert language-specific build/test tasks here.
    - task: AzureCLI@2
      name: docker
      inputs:
        azureSubscription: ${{ parameters.serviceConnection }}
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          set -euo pipefail
          az acr login --name ${{ parameters.acrName }}
          TAG=$(Build.SourceVersion)
          IMAGE=${{ parameters.acrName }}.azurecr.io/${{ parameters.serviceName }}:$TAG
          docker build -t "$IMAGE" "$(Pipeline.Workspace)/s/app"
          docker push "$IMAGE"
          echo "##vso[task.setvariable variable=imageTag;isOutput=true]$TAG"
    - task: AzureCLI@2
      inputs:
        azureSubscription: ${{ parameters.serviceConnection }}
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          set -euo pipefail
          az acr login --name ${{ parameters.acrName }}
          cd "$(Pipeline.Workspace)/s/infra/rpu-nprod-waf/kubernetes/charts/${{ parameters.serviceName }}"
          helm dependency update .
          helm package . --version ${{ parameters.chartVersion }} --destination /tmp
          helm push /tmp/${{ parameters.serviceName }}-${{ parameters.chartVersion }}.tgz \
            oci://${{ parameters.acrName }}.azurecr.io/helm

- stage: Deploy
  dependsOn: Build
  condition: succeeded()
  variables:
    imageTag: $[ stageDependencies.Build.BuildAndPush.outputs['docker.imageTag'] ]
  jobs:
  - deployment: DeployToDev
    pool:
      name: ${{ parameters.poolName }}
    environment: development
    strategy:
      runOnce:
        deploy:
          steps:
          - checkout: templates
            path: s/infra
          - task: AzureCLI@2
            inputs:
              azureSubscription: ${{ parameters.serviceConnection }}
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                set -euo pipefail
                az aks get-credentials \
                  -g ${{ parameters.resourceGroup }} \
                  -n ${{ parameters.aksCluster }} --overwrite-existing
                kubelogin convert-kubeconfig -l azurecli
                az acr login --name ${{ parameters.acrName }}

                helm upgrade --install ${{ parameters.serviceName }} \
                  oci://${{ parameters.acrName }}.azurecr.io/helm/${{ parameters.serviceName }} \
                  --version ${{ parameters.chartVersion }} \
                  --namespace ${{ parameters.namespace }} \
                  --wait --atomic --timeout 10m \
                  --set-string image.tag=$(imageTag) \
                  --values "$(Pipeline.Workspace)/s/infra/rpu-nprod-waf/kubernetes/environments/dev/${{ parameters.serviceName }}-values.yaml"

                kubectl rollout status deployment/${{ parameters.serviceName }} \
                  -n ${{ parameters.namespace }} --timeout=120s
```

Assumes a compatible Helm version and Docker/Helm credential store, pre-created namespace, installed Azure CLI, kubectl and kubelogin, and matching chart/image configuration. Use an explicit per-job `KUBECONFIG` and registry config on shared agents; clean up credentials safely after use. For multi-module Java, build context/path must match the service's Dockerfile. This skeleton is intentionally not a complete application build.
---
## 7. Secrets, approvals and enterprise pipeline design

**Variable group (Key Vault):** ADO → Pipelines → Library → Variable groups → Add → Link secrets from Azure Key Vault → service connection → vault → select secret names → save → authorize pipeline. Only secret values are fetched, not keys/certificates as cryptographic objects. Existing selected secrets fetch current values at run time; new/deleted names require updating the mapping.

```yaml
variables:
- group: my-keyvault-group
steps:
- bash: |
    # Pass secret to the consuming process without printing it.
    ./configure-app.sh
  env:
    DB_PASSWORD: $(db-password)
```

**Direct task:** useful when an agent has network access to a private vault.

```yaml
- task: AzureKeyVault@2
  inputs:
    azureSubscription: my-nprod-service-connection
    KeyVaultName: my-keyvault
    SecretsFilter: db-password
    RunAsPreJob: false
- bash: ./configure-app.sh
  env:
    DB_PASSWORD: $(db-password)
```


### Safe diagnostic commands — run in appropriate authenticated context

```bash
# Azure identity/context (do not print tokens)
az account show --query '{tenant:tenantId,subscription:id,user:user.name}' -o json

# Registry image lookup (needs registry read permission)
az acr repository show-tags --name myacr --repository myapp -o table

# AKS context and authorization
kubectl config current-context
kubectl auth can-i create deployments -n dev
kubectl auth can-i create secrets -n dev
kubectl get pods -n dev
kubectl describe pod my-pod -n dev
kubectl logs my-pod -n dev --previous
kubectl get events -n dev --sort-by=.lastTimestamp
helm history myapp -n dev
helm status myapp -n dev

# App Service configuration / logs
az webapp show -g my-rg -n my-app --query state -o tsv
az webapp log tail -g my-rg -n my-app
```

For ACR runtime pull failures, inspect the kubelet identity via `az aks show -g RG -n AKS --query identityProfile.kubeletidentity` and check its role at the registry/repository scope. For Helm rollback, use `helm history` then `helm rollback RELEASE REVISION -n NAMESPACE` only after confirming revision and change safety. Do not display secret values or unrestricted logs containing confidential data.

---
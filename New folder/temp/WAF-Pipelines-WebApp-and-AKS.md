# WAF Pipelines – 2 Web App + 2 Kubernetes (AKS) Deployments

Azure DevOps org **WBA**, project **WAF**. All YAML below was pulled on 5 Dec 2026 and is copied as-is from the repo.

## Quick view

| # | Pipeline (ID) | Deploys to | Repo / YAML file (branch read) | Template used |
|---|---|---|---|---|
| 1 | **vivid-dashboard-service** (28758) | Azure Web App (Linux, Python FastAPI) | `WAF` / `vivid-dashboard-service-pipeline.yml` (master) | None |
| 2 | **waf-vivid-dashboard** (30580) | Azure Web App (Linux, Angular + FastAPI in one zip) | `waf-vivid-dashboard` / `vivid-dashboard-pipeline.yml` (master) | None |
| 3 | **waf-order-hub-ic-plus-adaptor** (27445) | AKS (Java / Maven service, Helm) | `waf-order-hub-client-adaptors` / `ic-plus-adaptor/azure-pipelines.yml` (develop) | `dev-ci-cd-template.yml` |
| 4 | **waf-hd-hdnet-ui** (31044) | AKS (Node / Angular UI, Helm) | `waf-hd-hdnet-ui` / `azure-pipelines.yml` (main) | `node-dev-ci-cd-template.yml` |

Both templates live in repo **waf-order-hub-infra**, folder `rpu-nprod-waf/pipelines/`, branch **develop**.

---

## How credentials are passed – the short version

- **No passwords, keys or secrets are written in any of these YAML files.**
- Every login uses one of two things:
  - **Azure DevOps service connection** – an Azure identity stored in Project settings. Tasks name it with `azureSubscription:`.
  - **`$(System.AccessToken)`** – a short-lived token Azure DevOps creates for each run (the build service account). Used for Git.

| What is reached | How it logs in | Used in |
|---|---|---|
| Azure (ARM) | `AzureCLI@2` / `AzureWebApp@1` with `azureSubscription: <service connection>` → task signs in to Azure AD before the script runs | All 4 |
| Azure Web App | `AzureWebApp@1` uses the same service connection to push the zip; `az webapp ...` commands run under that login | Pipelines 1, 2 |
| Git repos (checkout, tags) | `checkout:` uses the job token; templates also add `http.extraheader "AUTHORIZATION: bearer $(System.AccessToken)"` for `git fetch --tags` / `git push` | All 4 (tag push in 3, 4) |
| Azure Container Registry | `az acr login --name <acr>` → reuses the Azure CLI login; ACR checks the identity's role (AcrPush / AcrPull) | Pipelines 3, 4 |
| AKS cluster | `az aks get-credentials` + `kubelogin convert-kubeconfig -l azurecli` → kubectl/helm get Azure AD tokens from the CLI login; AKS checks Azure AD / Kubernetes RBAC | Pipelines 3, 4 |
| Maven feed `waf-order-hub` | `Maven@4` with `mavenAuthenticateFeed: true` → task uses the pipeline identity for Azure Artifacts | Pipeline 3 |
| SonarQube | `SonarQubePrepare@7` with `SonarQube: <sonar service connection>` → token stored in that connection | Pipeline 3 |
| Approvals / checks | `environment:` on the deploy job → any approvals/checks set on that Azure DevOps environment must pass first | All 4 |

**Who checks what:**
- Azure DevOps checks the pipeline is allowed to use the service connection / environment.
- Azure AD checks the identity inside the service connection (sign-in fails → step fails before the script runs).
- The target (Web App, ACR, AKS) checks that identity's Azure RBAC role.

> I could not read the service connections' own settings (no access to that page via the API). So I can't confirm if they use a secret, a certificate, or workload identity federation. Check in **Project settings → Service connections**. The AKS one is named `rpu-np-uami-service-connection` – the "uami" in the name suggests a user-assigned managed identity.

---

## 1. vivid-dashboard-service (Web App)

**What it does**
- Trigger: push to `main` (also pins checkout to `refs/heads/main`).
- Build stage (self-hosted pool `WBA-WAF-AgentPool-1`, agent `anacadoad1la001-01`): make venv with Python 3.13 → install requirements into `.python_packages` → optional pytest → zip the app folder → publish artifact `drop`.
- Deploy stage (environment `nprod-vivid`): download zip → set app settings (`az webapp config appsettings set`) → `AzureWebApp@1` deploys the zip to `rpu-nonprod-vivid-dashboard-service` → health check on `/health` (15 tries, prints logs if it fails).

**Credentials**
- Service connection is fixed in the YAML: `azureServiceConnectionName: 'vivid-service-connection'`.
- Used by 3 steps: Configure App Settings (`AzureCLI@2`), Deploy (`AzureWebApp@1`), Verify Health (`AzureCLI@2`).
- Health check `curl` calls the public `/health` URL – no credentials.

```yaml
# ============================================
# CI/CD for FastAPI on Azure Web App (Linux)
# - Always uses latest main
# - Cleans workspace every run
# - Build/package once, publish artifact
# - Deploy exact artifact deterministically
# ============================================

trigger:
  branches:
    include:
      - main

# Pin pipeline to main even for manual runs/reruns
resources:
  repositories:
    - repository: self
      ref: refs/heads/main

variables:
  # Connection and resource details
  azureServiceConnectionName: 'vivid-service-connection'
  webAppName: 'rpu-nonprod-vivid-dashboard-service'
  resourceGroup: 'rpu-nprod-vivid'

  # Paths
  repoRoot: '$(Build.SourcesDirectory)'
  appRelativePath: 'VIVID/services/vivid-dashboard-service'
  appWorkingDirectory: '$(repoRoot)/$(appRelativePath)'

  # Packaging / artifact
  artifactName: 'drop'                   # literal artifact name we'll publish
  packageName: '$(Build.BuildId).zip'    # ZIP name
  packagedZip: '$(Build.ArtifactStagingDirectory)/$(packageName)'

  # Runtime
  pythonVersion: '3.13'
  appPort: '8000'

stages:
# ============================
# Stage 1: Build & Package
# ============================
- stage: Build
  displayName: "Build & Package"
  jobs:
    - job: BuildJob
      displayName: "Build and create artifact"
      pool:
        name: 'WBA-WAF-AgentPool-1'
        demands:
          - Agent.Name -equals anacadoad1la001-01

      workspace:
        clean: all  # ensure no stale files

      steps:
        - checkout: self
          clean: true
          fetchDepth: 0

        - bash: |
            set -euxo pipefail
            echo "Repo Root: $(repoRoot)"
            git log -1 --pretty=format:'%h %an %ad %s'
          displayName: "Show latest commit"

        - bash: |
            set -euo pipefail
            test -f "$(appWorkingDirectory)/requirements.txt"
            test -f "$(appWorkingDirectory)/app/main.py"
          displayName: "Verify expected files (requirements.txt, main.py)"

        # --- Create venv and install deps (works in the SAME task) ---
        - bash: |
            set -euxo pipefail

            VENV_DIR="$(Pipeline.Workspace)/.venv"

            # Create venv using system Python 3.13 installed on the agent
            /opt/python3.13/bin/python3.13 --version
            /opt/python3.13/bin/python3.13 -m venv "$VENV_DIR"

            # Activate venv for THIS task so 'python' resolves
            source "$VENV_DIR/bin/activate"

            # Also expose venv 'bin' to subsequent tasks
            echo "##vso[task.prependpath]$VENV_DIR/bin"

            # Clean env & install tools; install requirements for optional tests
            unset PYTHONHOME PYTHONPATH || true
            python -m pip install --upgrade pip setuptools wheel
            python -m pip install -r "$(appWorkingDirectory)/requirements.txt"
            python -m pip install pytest
            mkdir -p $(appWorkingDirectory)/.python_packages/lib/site-packages
            pip install -r $(appWorkingDirectory)/requirements.txt -t $(appWorkingDirectory)/.python_packages/lib/site-packages

          displayName: "Create venv & install local build deps"

        # Optional test run (non-blocking: remove '|| true' to make it gating)
        - bash: |
            set -euxo pipefail
            cd "$(appWorkingDirectory)"
            pytest -q || true
          displayName: "Run tests (optional)"

        # Make sure we don't package local caches
        - bash: |
            set -euxo pipefail
            cd "$(appWorkingDirectory)"
            rm -rf .venv .pytest_cache __pycache__ || true
          displayName: "Clean non-deployable folders"

        # Archive ONLY the app folder contents (no extra root dir in the zip)
        - task: ArchiveFiles@2
          displayName: "Archive application files → $(packagedZip)"
          inputs:
            rootFolderOrFile: '$(appWorkingDirectory)'
            includeRootFolder: false
            archiveType: 'zip'
            archiveFile: '$(packagedZip)'
            replaceExistingArchive: true

        # Publish artifact as 'drop' (literal name)
        - task: PublishBuildArtifacts@1
          displayName: "Publish artifact: $(artifactName)"
          inputs:
            PathtoPublish: '$(packagedZip)'
            ArtifactName: '$(artifactName)'
            publishLocation: 'Container'


# ============================
# Stage 2: Deploy (Fixed Order)
# ============================
- stage: Deploy
  displayName: "Deploy to Azure Web App (Linux)"
  dependsOn: Build
  condition: succeeded()
  jobs:
    - deployment: DeployJob
      displayName: "Deploy artifact to App Service"
      environment: 'nprod-vivid'
      pool:
        name: 'WBA-WAF-AgentPool-1'
        demands:
          - Agent.Name -equals anacadoad1la001-01

      strategy:
        runOnce:
          deploy:
            steps:
              - task: DownloadPipelineArtifact@2
                displayName: "Download build artifact"
                inputs:
                  buildType: 'current'
                  artifactName: 'drop'
                  targetPath: '$(Pipeline.Workspace)/drop'

              # >>> Move this BEFORE the deployment <<<
              - task: AzureCLI@2
                displayName: "Configure App Settings (before deploy)"
                inputs:
                  azureSubscription: '$(azureServiceConnectionName)'
                  scriptType: 'bash'
                  scriptLocation: 'inlineScript'
                  inlineScript: |
                    set -euxo pipefail

                    # Disable remote build (Model B1), set ENV and PYTHONPATH for vendored packages
                    az webapp config appsettings set \
                      --name "$(webAppName)" \
                      --resource-group "$(resourceGroup)" \
                      --settings \
                        SCM_DO_BUILD_DURING_DEPLOYMENT=false \
                        ENABLE_ORYX_BUILD=false \
                        ENV=nprod-vivid \
                        PYTHONPATH=/home/site/wwwroot/.python_packages/lib/site-packages


                    # NOTE: WEBSITES_PORT is not required for built-in Python runtime

              # Now deploy the ZIP; Oryx will run because the setting is already in place
              - task: AzureWebApp@1
                displayName: "Deploy to Azure Web App (Linux)"
                inputs:
                  azureSubscription: '$(azureServiceConnectionName)'
                  appType: 'webAppLinux'
                  appName: '$(webAppName)'
                  package: '$(Pipeline.Workspace)/drop/$(Build.BuildId).zip'
                  runtimeStack: 'PYTHON|$(pythonVersion)'
                  # Use the platform port for Linux App Service
                  startUpCommand: 'gunicorn -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000'


              - task: AzureCLI@2
                displayName: "Verify Health"
                inputs:
                  azureSubscription: '$(azureServiceConnectionName)'
                  scriptType: 'bash'
                  scriptLocation: 'inlineScript'
                  inlineScript: |
                    set -euxo pipefail

                    APP_HOST="$(az webapp show --name $(webAppName) --resource-group $(resourceGroup) --query defaultHostName -o tsv)"
                    APP_URL="https://${APP_HOST}"
                    echo "Health check at: ${APP_URL}/health"

                    EXPECTED_STATUS="ok"
                    EXPECTED_ENV="nonprod-vivid"

                    for i in {1..15}; do
                      # Capture response + HTTP code
                      RESPONSE=$(curl -s -w "\n%{http_code}" "${APP_URL}/health" || echo -e "\n000")

                      BODY=$(echo "$RESPONSE" | head -n1)
                      CODE=$(echo "$RESPONSE" | tail -n1)

                      if [ "$CODE" = "200" ]; then
                        STATUS=$(echo "$BODY" | jq -r '.status // empty')
                        ENV=$(echo "$BODY" | jq -r '.env // empty')

                        echo "HTTP 200 OK"
                        echo "status=$STATUS, env=$ENV"

                        if [ "$STATUS" = "$EXPECTED_STATUS" ] && [ "$ENV" = "$EXPECTED_ENV" ]; then
                          echo "✅ Health check passed."
                          exit 0
                        else
                          echo "❌ JSON mismatch. Expected {status: $EXPECTED_STATUS, env: $EXPECTED_ENV}"
                          echo "Received: $BODY"
                        fi
                      else
                        echo "Attempt ${i}: HTTP $CODE. Retrying..."
                      fi

                      sleep 10
                    done

                    echo "❌ App did not become healthy after 15 attempts."
                    echo "--- Webapp Logs (last 100 lines) ---"
                    az webapp log tail --name $(webAppName) --resource-group $(resourceGroup) --lines 100
                    exit 1
```

---

## 2. waf-vivid-dashboard (Web App)

**What it does**
- Trigger: none (manual run). Builds from 2 repos: `self` (Angular dashboard) and `authrepo` = `WAF/waf-vivid-sso-auth-service` (FastAPI).
- Picks target by branch (compile-time `${{ if }}`):

| Branch | Service connection | Web App | Resource group |
|---|---|---|---|
| `release-prod` | `waf-vivid-prod-svc` | `prod-vivid-dashboard` | `rpu-waf-DA-vivid-prod-eastus2-rg` |
| `release-prodfix` | `waf-vivid-prodfix-svc` | `prodfix-vivid-dashboard` | `rpu-waf-DA-vivid-prodfix-eastus2-rg` |
| `dev` | `waf-vivid-nprod-svc` | `rpu-nprod-vivid-dashboard` | `rpu-nprod-vivid` |
| `feature/*` | `waf-vivid-prodfix-svc` | `prodfix-vivid-dashboard` | `rpu-waf-DA-vivid-prodfix-eastus2-rg` |

- Build: switch auth repo to the same branch (or fall back to master) → Angular build → copy `dist` into FastAPI `app/static` → install Python deps → zip the FastAPI folder → publish `drop`.
- SCM_Test stage: checks DNS + HTTPS to the Kudu (`.scm.azurewebsites.net`) site.
- Deploy: stop app → set app settings → `AzureWebApp@1` deploys zip → start app → health check.

**Credentials**
- Service connection comes from the branch table above (`azureServiceConnectionName`). So **prod and non-prod use different Azure identities**.
- Second repo: `checkout: authrepo` with `persistCredentials: true` → the job token is kept in Git config so the later `git fetch` / `git pull` on that repo work.
- Note: `feature/*` branches deploy with the **prodfix** connection to the prodfix app. Any other branch (for example `master`) matches no block, so the connection and app name would be empty and the deploy would fail.

```yaml
trigger: none

resources:
  repositories:
    - repository: self

    - repository: authrepo
      type: git
      name: WAF/waf-vivid-sso-auth-service

variables:
  ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/release-prod') }}:
    azureServiceConnectionName: 'waf-vivid-prod-svc'
    resourceGroup: 'rpu-waf-DA-vivid-prod-eastus2-rg'
    webAppName: 'prod-vivid-dashboard'
    appEnvName: 'prod-vivid'
    agentPool: 'infra-pf-adopl-core-01-centralus-prod'

  ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/release-prodfix') }}:
    azureServiceConnectionName: 'waf-vivid-prodfix-svc'
    resourceGroup: 'rpu-waf-DA-vivid-prodfix-eastus2-rg'
    webAppName: 'prodfix-vivid-dashboard'
    appEnvName: 'prodfix-vivid'
    agentPool: 'infra-pf-adopl-core-01-centralus-prod'

  ${{ if eq(variables['Build.SourceBranch'], 'refs/heads/dev') }}:
    azureServiceConnectionName: 'waf-vivid-nprod-svc'
    resourceGroup: 'rpu-nprod-vivid'
    webAppName: 'rpu-nprod-vivid-dashboard'
    appEnvName: 'nprod-vivid'
    agentPool: 'infra-pf-adopl-core-01-centralus-nprod'

  ${{ if startsWith(variables['Build.SourceBranch'], 'refs/heads/feature/') }}:
    azureServiceConnectionName: 'waf-vivid-prodfix-svc'
    resourceGroup: 'rpu-waf-DA-vivid-prodfix-eastus2-rg'
    webAppName: 'prodfix-vivid-dashboard'
    appEnvName: 'prodfix-vivid'
    agentPool: 'infra-pf-adopl-core-01-centralus-prod'


  # agentDemand: 'anacadoad1la001-01'

  repoRoot: '$(Build.SourcesDirectory)'

  dashAppWorkingDirectory: '$(Build.SourcesDirectory)/waf-vivid-dashboard'

  authAppWorkingDirectory: '$(Build.SourcesDirectory)/waf-vivid-sso-auth-service'

  distPath: '$(Build.SourcesDirectory)/waf-vivid-dashboard/dist/vivid_dashboard/browser'

  pythonVersion: '3.13'
  nodeVersion: '22.x'

  artifactName: 'drop'
  packagedZip: '$(Build.ArtifactStagingDirectory)/app-$(Build.BuildId).zip'

stages:

- stage: Build
  displayName: "Build Angular → FastAPI → Package"

  jobs:

    - job: BuildJob

      pool:
        name: '$(agentPool)'
        #demands:
          #- Agent.Name -equals $(agentDemand)

      workspace:
        clean: all

      steps:

        - checkout: self
          clean: true
          fetchDepth: 0

        - checkout: authrepo
          clean: true
          fetchDepth: 0
          persistCredentials: true

        - bash: |
            set -euxo pipefail

            echo "================================"
            echo "Build.SourceBranch=$(Build.SourceBranch)"
            echo "Build.SourceBranchName=$(Build.SourceBranchName)"
            echo "Build.SourcesDirectory=$(Build.SourcesDirectory)"
            echo "================================"

            find "$(Build.SourcesDirectory)" -maxdepth 3 -type d | sort

            echo "Requirements files:"
            find "$(Build.SourcesDirectory)" -name requirements.txt || true

            echo "Main.py files:"
            find "$(Build.SourcesDirectory)" -name main.py || true
          displayName: "Debug Workspace"

        - bash: |
            set -euxo pipefail

            BRANCH_NAME="${BUILD_SOURCEBRANCH#refs/heads/}"

            echo "Requested Branch = $BRANCH_NAME"

            cd "$(authAppWorkingDirectory)"

            git fetch --all

            echo "Remote branches:"
            git branch -r

            if git ls-remote --heads origin "$BRANCH_NAME" | grep -q "$BRANCH_NAME"; then
              echo "Branch exists. Checking out $BRANCH_NAME"

              git checkout "$BRANCH_NAME"
              git pull origin "$BRANCH_NAME"
            else
              echo "Branch $BRANCH_NAME does not exist."
              echo "Falling back to master"

              git checkout master
              git pull origin master
            fi

            git branch --show-current
          displayName: "Switch auth repo to matching branch"

        - task: NodeTool@0
          inputs:
            versionSpec: '$(nodeVersion)'
          displayName: "Install Node.js"

        - bash: |
            set -euxo pipefail

            cd "$(dashAppWorkingDirectory)"

            pwd

            npm install -g @angular/cli@21

            npm ci

            npm run build -- --configuration $(appEnvName)

            echo "Build output:"
            find "$(Build.SourcesDirectory)/waf-vivid-dashboard/dist" -type d || true

            if [ ! -d "$(distPath)" ]; then
              echo "Angular dist not found"
              exit 1
            fi

            TARGET_STATIC_DIR="$(authAppWorkingDirectory)/app/static"

            rm -rf "$TARGET_STATIC_DIR"

            mkdir -p "$TARGET_STATIC_DIR"

            rsync -a --delete \
              "$(distPath)/" \
              "$TARGET_STATIC_DIR/"

            echo "Copied Angular files"

            ls -la "$TARGET_STATIC_DIR"
          displayName: "Build Angular & Copy Static Files"
        - task: UsePythonVersion@0
          displayName: "Use Python 3.13"
          inputs:
            versionSpec: '3.13'

        - bash: |
            python --version
            which python
          displayName: "Verify Python Version"
        - bash: |
            set -euxo pipefail

            echo "FastAPI Directory:"
            echo "$(authAppWorkingDirectory)"

            ls -la "$(authAppWorkingDirectory)"

            test -f "$(authAppWorkingDirectory)/requirements.txt"
            test -f "$(authAppWorkingDirectory)/main.py"

            VENV_DIR="$(Pipeline.Workspace)/.venv"

            if [ -x /opt/python3.13/bin/python3.13 ]; then
              /opt/python3.13/bin/python3.13 -m venv "$VENV_DIR"
            else
              python3 -m venv "$VENV_DIR"
            fi

            source "$VENV_DIR/bin/activate"

            python --version

            python -m pip install --upgrade pip setuptools wheel

            python -m pip install \
              -r "$(authAppWorkingDirectory)/requirements.txt"

            python -m pip install pytest

            cd "$(authAppWorkingDirectory)"

            pytest -q || true
          displayName: "Install FastAPI deps"

        - bash: |
            set -euxo pipefail

            echo "Removing local python artifacts"

            rm -rf "$(authAppWorkingDirectory)/.python_packages"
            rm -rf "$(authAppWorkingDirectory)/antenv"

            find "$(authAppWorkingDirectory)" -type d -name "__pycache__" -exec rm -rf {} +

            echo "Checking package contents"

            find "$(authAppWorkingDirectory)" -maxdepth 2 | sort
          displayName: "Clean Python Artifacts"

        - task: ArchiveFiles@2
          displayName: "Archive Unified App"
          inputs:
            rootFolderOrFile: '$(authAppWorkingDirectory)'
            includeRootFolder: false
            archiveType: zip
            archiveFile: '$(packagedZip)'
            replaceExistingArchive: true

        - task: PublishBuildArtifacts@1
          displayName: "Publish Artifact"
          inputs:
            PathtoPublish: '$(packagedZip)'
            ArtifactName: '$(artifactName)'
            publishLocation: 'Container'
- stage: SCM_Test
  displayName: "Test Kudu Connectivity"
  dependsOn: Build

  jobs:
  - job: TestKudu

    pool:
      name: '$(agentPool)'
      #demands:
        #- Agent.Name -equals $(agentDemand)

    steps:
    - bash: |
        echo "Testing DNS resolution..."
        nslookup $(webAppName).scm.azurewebsites.net

        echo "Testing HTTPS connectivity to Kudu..."
        curl -v https://$(webAppName).scm.azurewebsites.net/
      displayName: "Test Kudu Connectivity"
- stage: Deploy
  displayName: "Deploy"

  dependsOn: Build
  condition: succeeded()

  jobs:

    - deployment: DeployJob

      environment: $(appEnvName)

      pool:
        name: '$(agentPool)'
        #demands:
          #- Agent.Name -equals $(agentDemand)

      strategy:
        runOnce:
          deploy:
            steps:

              - task: DownloadPipelineArtifact@2
                displayName: "Download Artifact"
                inputs:
                  buildType: current
                  artifactName: $(artifactName)
                  targetPath: $(Pipeline.Workspace)/drop

              - task: AzureCLI@2
                displayName: "Stop Web App"
                inputs:
                  azureSubscription: $(azureServiceConnectionName)
                  scriptType: bash
                  scriptLocation: inlineScript
                  inlineScript: |
                    set -euxo pipefail

                    az webapp stop \
                      --name "$(webAppName)" \
                      --resource-group "$(resourceGroup)"

              - task: AzureCLI@2
                displayName: "Configure App Settings"
                inputs:
                  azureSubscription: $(azureServiceConnectionName)
                  scriptType: bash
                  scriptLocation: inlineScript
                  inlineScript: |
                    set -euxo pipefail

                    az webapp config appsettings set \
                      --name "$(webAppName)" \
                      --resource-group "$(resourceGroup)" \
                      --settings \
                      SCM_DO_BUILD_DURING_DEPLOYMENT=true \
                      ENABLE_ORYX_BUILD=true \
                      ENV=$(appEnvName)
                      #PYTHONPATH=/home/site/wwwroot/.python_packages/lib/site-packages

              - task: AzureWebApp@1
                displayName: "Deploy ZIP"
                inputs:
                  azureSubscription: $(azureServiceConnectionName)
                  appType: webAppLinux
                  appName: $(webAppName)
                  package: '$(Pipeline.Workspace)/drop/app-$(Build.BuildId).zip'
                  runtimeStack: 'PYTHON|$(pythonVersion)'
                  startUpCommand: 'gunicorn -k uvicorn.workers.UvicornWorker main:app --bind 0.0.0.0:${PORT:-8000} --forwarded-allow-ips="*"'

              - task: AzureCLI@2
                displayName: "Start Web App"
                inputs:
                  azureSubscription: $(azureServiceConnectionName)
                  scriptType: bash
                  scriptLocation: inlineScript
                  inlineScript: |
                    set -euxo pipefail

                    az webapp start \
                      --name "$(webAppName)" \
                      --resource-group "$(resourceGroup)"

              - task: AzureCLI@2
                displayName: "Verify Health"
                inputs:
                  azureSubscription: $(azureServiceConnectionName)
                  scriptType: bash
                  scriptLocation: inlineScript
                  inlineScript: |
                    set -euxo pipefail

                    APP_HOST=$(az webapp show \
                      --name "$(webAppName)" \
                      --resource-group "$(resourceGroup)" \
                      --query defaultHostName \
                      -o tsv)

                    APP_URL="https://${APP_HOST}"

                    echo "Checking ${APP_URL}/health"

                    for i in {1..15}
                    do
                      HTTP_CODE=$(curl \
                        -s \
                        -o /tmp/health.json \
                        -w "%{http_code}" \
                        "${APP_URL}/health" || echo "000")

                      echo "Attempt $i : HTTP $HTTP_CODE"

                      if [ "$HTTP_CODE" = "200" ]; then
                        cat /tmp/health.json
                        exit 0
                      fi

                      sleep 10
                    done
                    exit 1
```

---

## 3. waf-order-hub-ic-plus-adaptor (AKS – Java)

**What it does**
- Trigger: push to `develop`.
- Loads variable group **`waf-mfs-dev-01-infrastructure`** and calls `dev-ci-cd-template.yml@templates` (from `waf-order-hub-infra`, branch `develop`).
- The template does all the work (see template A below): Maven build → Sonar → Docker build/push to ACR → Helm chart push to ACR → Git tag → Helm deploy to AKS.

**Values from the variable group** (used by this pipeline)

| Variable | Value |
|---|---|
| `serviceConnection` | `rpu-np-uami-service-connection` |
| `acrName` | `wafmfsdev01eu2acr` |
| `aksCluster` | `waf-mfs-dev-01-eu2-aks` |
| `resourceGroup` | `waf-mfs-dev-01-eu2-rg` |
| `namespace` | `dev` |
| `poolName` | `infra-pf-adopl-core-01-centralus-nprod` |
| `subscription` | `rpu-nprod-waf` |
| `sonarQubeServiceConnection` | `sonar-enterprise-MFC-Technology` |

**Credentials**
- Only the service connection **name** is passed: `serviceConnection: $(serviceConnection)` → template → `azureSubscription:` on the 3 `AzureCLI@2` steps.
- Git tag check/push: `$(System.AccessToken)` via `http.extraheader`.
- Maven feed: `mavenAuthenticateFeed: true` (pipeline identity). SonarQube: Sonar service connection.

```yaml
trigger:
  branches:
    include:
    - develop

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
    # Service Configuration
    serviceName: ic-plus-adaptor
    moduleId: ic-plus-adaptor
    buildPath: 'ic-plus-adaptor'
    dockerfilePath: Dockerfile
    pomPath: pom.xml
    jdkVersion: '1.17'

    # Infrastructure
    poolName: $(poolName)
    acrName: $(acrName)
    aksCluster: $(aksCluster)
    resourceGroup: $(resourceGroup)
    namespace: $(namespace)
    serviceConnection: $(serviceConnection)
    subscription: $(subscription)

    # SonarQube Configuration
    enableSonarQube: true
    sonarProjectKey: 'WBA:WAF:waf-order-hub-client-adaptors'
    sonarProjectName: 'WBA:WAF:waf-order-hub-client-adaptors'
    sonarBranchName: 'develop'
    sonarWorkingDirectory: 'ic-plus-adaptor'
    sonarQubeServiceConnection: $(sonarQubeServiceConnection)
```

---

## 4. waf-hd-hdnet-ui (AKS – Node / Angular)

**What it does**
- Trigger: push to `develop`.
- Same variable group, calls `node-dev-ci-cd-template.yml@templates`.
- Overrides two values: `acrName: wafhddev01eu2acr`, `namespace: waf-hd`. Cluster, resource group, pool and service connection still come from the variable group.
- Template (see template B): version from `package.json` → `npm ci` → unit tests → `npm run build` → Docker → Helm chart → Git tag → Helm deploy to AKS.

**Credentials**
- Same as pipeline 3, minus Maven and Sonar.

```yaml
trigger:
  branches:
    include:
    - develop

resources:
  repositories:
  - repository: templates
    type: git
    name: waf-order-hub-infra
    ref: refs/heads/develop

variables:
- group: waf-mfs-dev-01-infrastructure

stages:
- template: rpu-nprod-waf/pipelines/node-dev-ci-cd-template.yml@templates
  parameters:
    serviceName: hdnet-ui
    poolName: $(poolName)
    acrName: wafhddev01eu2acr
    aksCluster: $(aksCluster)
    resourceGroup: $(resourceGroup)
    namespace: waf-hd
    serviceConnection: $(serviceConnection)
    subscription: $(subscription)
```

---

## Template A – dev-ci-cd-template.yml (Java / Maven → AKS)

Repo `waf-order-hub-infra`, path `rpu-nprod-waf/pipelines/dev-ci-cd-template.yml`, branch `develop`. Used by pipeline 3 (and the other order-hub / HD Java services).

**Where login happens (line numbers in this file)**
- **92** – `system.accesstoken: $(System.AccessToken)` made available to the job.
- **153, 177** – `git config --local http.extraheader "AUTHORIZATION: bearer $(System.AccessToken)"` → `git fetch --tags` (version check).
- **185** – SonarQube login via `sonarQubeServiceConnection`.
- **205, 219** – Maven feed login (`mavenAuthenticateFeed: true`, feed `waf-order-hub`).
- **266, 272** – Docker step: `azureSubscription: serviceConnection` → `az acr login` → `docker push`.
- **306, 311** – Helm chart step: same login → `helm push oci://<acr>.azurecr.io/helm`.
- **343, 359, 365** – Git tag push with `$(System.AccessToken)`.
- **422** – `environment: development` (approvals / checks).
- **436–492** – Deploy to AKS: `azureSubscription` → `az aks get-credentials` → `kubelogin convert-kubeconfig -l azurecli` → `az acr login` → `helm upgrade --install` → `kubectl rollout status`.

```yaml
parameters:
# Service Configuration - Basic settings for the application
- name: serviceName # The name of the service
  type: string
- name: buildPath # Where to find your code (default is root folder)
  type: string
  default: '.'
- name: dockerfilePath # Location of your Dockerfile
  type: string
  default: 'Dockerfile'
- name: pomPath # Location of your Maven pom.xml file
  type: string
  default: 'pom.xml'
- name: moduleId # Maven module artifactId for multi-module projects. Used with Maven's -pl flag to build a specific module.
  type: string
  default: '' # Examples: 'ic-plus-adaptor', 'update-inbox', 'rules-manager'. Leave empty for single-module projects.
- name: jdkVersion # Java version to use for building
  type: string
  default: '1.17'
  values:
  - '1.11'
  - '1.17'
  - '1.21'
- name: requireUniqueVersionTag # Toggle whether to enforce unique version tags
  type: boolean
  default: true
- name: skipTests
  type: boolean
  default: true

# Infrastructure / Environment Configuration - Azure resources needed
- name: poolName # Which build agent pool to use
  type: string
- name: acrName # Azure Container Registry name (where Docker images are stored)
  type: string
- name: aksCluster # Azure Kubernetes Service cluster name
  type: string
- name: resourceGroup # Azure resource group containing the resources
  type: string
- name: namespace # Kubernetes namespace to deploy to
  type: string
- name: serviceConnection # Azure service connection for authentication
  type: string
- name: subscription # Which subscription to use
  type: string
  default: 'rpu-nprod-waf'

# SonarQube Configuration - Code quality analysis
- name: enableSonarQube # Whether to run SonarQube analysis
  type: boolean
  default: false
- name: sonarQubeServiceConnection # SonarQube service connection name
  type: string
  default: 'sonar-enterprise-MFC-Technology'
- name: sonarProjectKey # Unique identifier for this project in SonarQube
  type: string
  default: ''
- name: sonarProjectName # Display name in SonarQube
  type: string
  default: ''
- name: sonarBranchName # Branch to analyze (usually 'develop' for CI/CD)
  type: string
  default: 'develop'
- name: sonarWorkingDirectory # Directory to run SonarQube scan from
  type: string
  default: ''
- name: sonarJacocoReportPath # Path to code coverage report
  type: string
  default: 'target/coverage-reports/jacoco.xml'
- name: sonarExclusions # Files/folders to exclude from analysis
  type: string
  default: '**/test/**,**/resources/**,**/target/**'
- name: sonarQualityGateTimeout # How long to wait for quality gate (seconds)
  type: number
  default: 300

stages:
# BUILD AND PUSH
- stage: Build
  displayName: 'Build and Push'
  jobs:
  - job: BuildAndPush
    displayName: 'Build and Push Artifacts'
    pool:
      name: ${{ parameters.poolName }}
      # Use Ubuntu 22.04 unless using a specific agent pool
      ${{ if ne(parameters.poolName, 'infra-pf-adopl-core-01-eastus2-nprod') }}:
        demands:
        - ImageOverride -equals ubuntu-22.04
    variables:
      IMAGE_NAME: ${{ parameters.serviceName }}
      system.accesstoken: $(System.AccessToken)
    steps:
    # Checkout with full git history for tagging
    - checkout: self # Get the service code
      fetchDepth: 0 # Full history needed for git tagging
      displayName: 'Checkout Service Repository (Full History)'

    - checkout: templates # Get infrastructure/deployment templates
      displayName: 'Checkout Infrastructure Repository'

    # Extract pom.xml version and store as SERVICE_VERSION variable
    - bash: |
        set -e # Exit immediately if any command fails
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}

        echo "Current directory: $(pwd)"
        ls -la pom.xml 2>/dev/null || echo "No pom.xml in current directory"

        # Extract version based on whether this is a multi-module project
        if [ -n "${{ parameters.moduleId }}" ]; then
          echo "Extracting version from multi-module project (module: ${{ parameters.moduleId }})"

          # Navigate to root for multi-module
          cd $(Build.SourcesDirectory)/$(Build.Repository.Name)
          echo "Root directory: $(pwd)"

          SERVICE_VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout -pl ${{ parameters.moduleId }})
        else
          echo "Extracting version from single module project"
          SERVICE_VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout -f ${{ parameters.pomPath }})
        fi

        # Validate version format
        if [ -z "$SERVICE_VERSION" ] || [ "$SERVICE_VERSION" == "null" ]; then
          echo "##vso[task.logissue type=error]Failed to extract version from pom.xml"
          echo "Maven returned: '$SERVICE_VERSION'"
          exit 1
        fi

        echo "Extracted version: $SERVICE_VERSION"
        echo "##vso[task.setvariable variable=SERVICE_VERSION]$SERVICE_VERSION"
        echo "##vso[task.setvariable variable=SERVICE_VERSION;isOutput=true]$SERVICE_VERSION"
      displayName: 'Extract Version from pom.xml'
      name: setVersion

    # Get short commit SHA for secondary tag
    - bash: |
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)
        SHORT_SHA=$(git rev-parse --short=8 HEAD)
        echo "Short SHA: $SHORT_SHA"
        echo "##vso[task.setvariable variable=SHORT_SHA]$SHORT_SHA"
        echo "##vso[task.setvariable variable=SHORT_SHA;isOutput=true]$SHORT_SHA"
      displayName: 'Get Short Commit SHA'
      name: getSha

    # Verify version uniqueness - check if git tag already exists
    - bash: |
        set -e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)

        # Configure git to use extraheader for authentication
        git config --local http.extraheader "AUTHORIZATION: bearer $(System.AccessToken)"

        # Fetch all tags from remote
        echo "Fetching tags from remote..."
        git fetch --tags

        # Check if tag already exists
        TAG_NAME="${{ parameters.serviceName }}/v$(SERVICE_VERSION)"

        if git rev-parse "$TAG_NAME" >/dev/null 2>&1; then
          echo "##vso[task.logissue type=error]Git tag '$TAG_NAME' already exists!"
          echo "##vso[task.logissue type=error]Please bump the version in pom.xml before building."
          echo ""
          echo "Existing tags for this service:"
          git tag -l "${{ parameters.serviceName }}/v*" | tail -10
          echo "##vso[task.complete result=Failed;]Tag verification failed"
          exit 1
        fi

        echo "Version $(SERVICE_VERSION) is unique - tag does not exist"
        echo "Will create tag: $TAG_NAME"
      displayName: 'Verify Version Uniqueness'
      condition: eq('${{ parameters.requireUniqueVersionTag }}', true)
      env:
        SYSTEM_ACCESSTOKEN: $(System.AccessToken)

    # SONARQUBE PREPARE (if enabled)
    # This prepares SonarQube to receive analysis data
    - ${{ if eq(parameters.enableSonarQube, true) }}:
      - task: SonarQubePrepare@7
        displayName: 'Prepare SonarQube Analysis'
        inputs:
          SonarQube: ${{ parameters.sonarQubeServiceConnection }}
          scannerMode: 'other'
          extraProperties: |
            sonar.projectKey=${{ parameters.sonarProjectKey }}
            sonar.projectName=${{ parameters.sonarProjectName }}
            sonar.branch.name=${{ parameters.sonarBranchName }}
            sonar.exclusions=${{ parameters.sonarExclusions }}
            sonar.qualitygate.timeout=${{ parameters.sonarQualityGateTimeout }}
            sonar.verbose=false

    # BUILD JAVA CODE - Two different approaches depending on project structure
    - task: Maven@4
      displayName: 'Build Service and Dependencies (Reactor)'
      condition: ne('${{ parameters.moduleId }}', '')
      inputs:
        mavenPomFile: '$(Build.SourcesDirectory)/$(Build.Repository.Name)/pom.xml'
        goals: 'clean package'
        options: '-B -ntp -pl ${{ parameters.moduleId }} -am -DskipTests=${{ parameters.skipTests }} -Dstyle.color=never -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=off -Dsonar.coverage.jacoco.xmlReportPaths=${{ parameters.sonarJacocoReportPath }}'
        effectivePomSkip: true
        jdkVersionOption: ${{ parameters.jdkVersion }}
        mavenAuthenticateFeed: true
        artifactsFeeds: 'waf-order-hub'
        sonarQubeRunAnalysis: ${{ parameters.enableSonarQube }}
        sqMavenPluginVersionChoice: 'latest'

    - task: Maven@4
      displayName: 'Build Service (Direct)'
      condition: eq('${{ parameters.moduleId }}', '')
      inputs:
        mavenPomFile: '$(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}/${{ parameters.pomPath }}'
        goals: 'clean package'
        options: '-B -ntp -DskipTests=${{ parameters.skipTests }} -Dstyle.color=never -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=off -Dsonar.coverage.jacoco.xmlReportPaths=${{ parameters.sonarJacocoReportPath }}'
        effectivePomSkip: true
        jdkVersionOption: ${{ parameters.jdkVersion }}
        mavenAuthenticateFeed: true
        artifactsFeeds: 'waf-order-hub'
        sonarQubeRunAnalysis: ${{ parameters.enableSonarQube }}
        sqMavenPluginVersionChoice: 'latest'

    # Print dependency versions only when Maven build fails
    - bash: |
        set +e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)

        if [ -n "${{ parameters.moduleId }}" ]; then
          TARGET_POM="pom.xml"
          MODULE_ARGS="-pl ${{ parameters.moduleId }} -am"
        else
          TARGET_POM="${{ parameters.buildPath }}/${{ parameters.pomPath }}"
          MODULE_ARGS=""
        fi

        echo "======== Maven Dependency Diagnostics (Failure Only) ========"
        echo "POM: ${TARGET_POM}"
        echo "Module args: ${MODULE_ARGS}"
        echo ""
        echo "Resolved dependency list:"
        mvn -f "${TARGET_POM}" -q ${MODULE_ARGS} dependency:list -DincludeScope=compile -Dsort=true || true
        echo ""
        echo "Resolved dependency tree:"
        mvn -f "${TARGET_POM}" -q ${MODULE_ARGS} dependency:tree -Dscope=compile || true
        echo "============================================================="
      displayName: 'Dependency Diagnostics (On Failure)'
      condition: failed()

    # SONARQUBE PUBLISH (if enabled)
    # Send results to SonarQube server and wait for quality gate
    - ${{ if eq(parameters.enableSonarQube, true) }}:
      - task: SonarQubePublish@7
        displayName: 'Publish SonarQube Results'
        inputs:
          pollingTimeoutSec: '${{ parameters.sonarQualityGateTimeout }}'
        continueOnError: false
        condition: succeededOrFailed()

    # BUILD AND PUSH DOCKER IMAGE
    # This creates a container image for the Java application with version-based tags
    - task: AzureCLI@2
      displayName: 'Build and Push Docker Image'
      name: docker
      inputs:
        azureSubscription: ${{ parameters.serviceConnection }}
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          set -e  # Exit immediately if any command fails
          # Log into Azure Container Registry to push images
          az acr login --name ${{ parameters.acrName }}

          # Navigate to the build directory
          cd $(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}

          # Create version-based tags
          VERSION_TAG="$(SERVICE_VERSION)"
          VERSION_SHA_TAG="$(SERVICE_VERSION)-$(SHORT_SHA)"

          echo "Building Docker image with tags:"
          echo "  - ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_TAG}"
          echo "  - ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_SHA_TAG}"

          # Build with both tags
          docker build \
            -t ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_TAG} \
            -t ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_SHA_TAG} \
            -f ${{ parameters.dockerfilePath }} .

          # Push both tags to dev ACR
          echo "Pushing images to dev ACR..."
          docker push ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_TAG}
          docker push ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_SHA_TAG}

          # Save tags for later stages
          echo "##vso[task.setvariable variable=imageTag;isOutput=true]${VERSION_TAG}"
          echo "##vso[task.setvariable variable=imageTagWithSha;isOutput=true]${VERSION_SHA_TAG}"

    # PACKAGE AND PUSH HELM CHART
    # Helm charts define how to deploy the application to Kubernetes with version-based tags
    - task: AzureCLI@2
      displayName: 'Package and Push Helm Chart'
      name: helm
      inputs:
        azureSubscription: ${{ parameters.serviceConnection }}
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          set -e
          az acr login --name ${{ parameters.acrName }}
          # Navigate to the Helm chart directory
          cd $(Build.SourcesDirectory)/waf-order-hub-infra/${{ parameters.subscription }}/kubernetes/charts/$(IMAGE_NAME)

          # Use SERVICE_VERSION for chart version
          CHART_VERSION="$(SERVICE_VERSION)"

          echo "Creating Helm chart version: ${CHART_VERSION}"

          # Download any chart dependencies (other charts this one needs)
          helm dependency update .

          # Update chart metadata with current build version and app version
          sed -i "s/^version:.*/version: ${CHART_VERSION}/" Chart.yaml
          sed -i "s/^appVersion:.*/appVersion: \"$(SERVICE_VERSION)\"/" Chart.yaml

          # Package the chart into a deployable archive and push to registry
          helm package . --destination /tmp
          helm push /tmp/$(IMAGE_NAME)-${CHART_VERSION}.tgz oci://${{ parameters.acrName }}.azurecr.io/helm

          echo "##vso[task.setvariable variable=chartVersion;isOutput=true]${CHART_VERSION}"

    # Create Git tag after successful build and push to ACR
    - bash: |
        set -e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)

        # Configure git
        git config user.email "azure-devops@walgreens.com"
        git config user.name "Azure DevOps Pipeline"

        # Configure git authentication using extraheader
        git config --local http.extraheader "AUTHORIZATION: bearer $(System.AccessToken)"

        # Create annotated tag
        TAG_NAME="${{ parameters.serviceName }}/v$(SERVICE_VERSION)"
        TAG_MESSAGE="Release version $(SERVICE_VERSION) for ${{ parameters.serviceName }}

        Build: $(Build.BuildNumber)
        Commit: $(SHORT_SHA)
        Image: ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):$(SERVICE_VERSION)
        Chart: $(SERVICE_VERSION)"

        echo "Creating annotated git tag: $TAG_NAME"
        git tag -a "$TAG_NAME" -m "$TAG_MESSAGE"

        # Push tag to origin
        echo "Pushing tag to origin..."
        git push origin "$TAG_NAME"

        echo "Git tag created and pushed successfully"
      displayName: 'Create and Push Git Tag'
      condition: and(succeeded(), eq('${{ parameters.requireUniqueVersionTag }}', true))
      env:
        SYSTEM_ACCESSTOKEN: $(System.AccessToken)

    # Store important build details as artifacts for later stages or troubleshooting
    - bash: |
        mkdir -p $(Build.ArtifactStagingDirectory)
        # Write key build information to files
        echo "$(SERVICE_VERSION)" > $(Build.ArtifactStagingDirectory)/imageTag.txt
        echo "$(SERVICE_VERSION)" > $(Build.ArtifactStagingDirectory)/chartVersion.txt
        echo "$(IMAGE_NAME)" > $(Build.ArtifactStagingDirectory)/serviceName.txt
        echo "$(SERVICE_VERSION)-$(SHORT_SHA)" > $(Build.ArtifactStagingDirectory)/imageTagWithSha.txt
        echo "$(SHORT_SHA)" > $(Build.ArtifactStagingDirectory)/shortSha.txt

        # Print summary for easy viewing in build logs
        echo "======== Build Summary ========"
        echo "Service: $(IMAGE_NAME)"
        echo "Version: $(SERVICE_VERSION)"
        echo "Image Tag: $(SERVICE_VERSION)"
        echo "Image Tag (with SHA): $(SERVICE_VERSION)-$(SHORT_SHA)"
        echo "Chart Version: $(SERVICE_VERSION)"
        echo "Git Tag: ${{ parameters.serviceName }}/v$(SERVICE_VERSION)"
        echo "Short SHA: $(SHORT_SHA)"
        echo "==============================="
      displayName: 'Save Build Metadata'

    # Additional SonarQube summary (if enabled)
    - ${{ if eq(parameters.enableSonarQube, true) }}:
      - bash: |
          echo "======== SonarQube Analysis Summary ========"
          echo "Project Key: ${{ parameters.sonarProjectKey }}"
          echo "Project Name: ${{ parameters.sonarProjectName }}"
          echo "Branch: ${{ parameters.sonarBranchName }}"
          echo "Working Directory: ${{ coalesce(parameters.sonarWorkingDirectory, parameters.buildPath) }}"
          echo "=========================================="
        displayName: 'SonarQube Summary'

    # Make build info available as downloadable artifacts (DO NOT CHANGE ARTIFACT NAME - used by QA release pipeline)
    - publish: $(Build.ArtifactStagingDirectory)
      artifact: buildInfo
      displayName: 'Publish Build Info'

# DEPLOY TO DEVELOPMENT
- stage: Deploy
  displayName: 'Deploy to Dev'
  dependsOn: Build # Wait for build stage to complete successfully
  condition: succeeded() # Only run if build stage succeeded
  variables:
    # Get the image tag and service/chart versions from the build stage outputs
    imageTag: $[ stageDependencies.Build.BuildAndPush.outputs['docker.imageTag'] ]
    chartVersion: $[ stageDependencies.Build.BuildAndPush.outputs['helm.chartVersion'] ]
    serviceVersion: $[ stageDependencies.Build.BuildAndPush.outputs['setVersion.SERVICE_VERSION'] ]
  jobs:
  - deployment: DeployToDev
    displayName: 'Deploy to Development'
    pool:
      name: ${{ parameters.poolName }}
      demands:
      - ImageOverride -equals ubuntu-22.04 # Use Ubuntu for deployment
    environment: development # Azure DevOps environment for tracking
    strategy:
      runOnce:
        # Deploy once
        deploy:
          steps:
          # Get the infrastructure templates again for deployment configs
          - checkout: templates
            displayName: 'Checkout Infrastructure Repository'

          # DEPLOY TO KUBERNETES
          - task: AzureCLI@2
            displayName: 'Deploy to AKS'
            inputs:
              azureSubscription: ${{ parameters.serviceConnection }}
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                set -e
                # Install kubectl and kubelogin for AKS access
                az aks install-cli
                # Connect to the Kubernetes cluster
                az aks get-credentials \
                  --name ${{ parameters.aksCluster }} \
                  --resource-group ${{ parameters.resourceGroup }} \
                  --overwrite-existing
                # Set up authentication for kubectl
                kubelogin convert-kubeconfig -l azurecli
                # Log into container registry (needed to pull images)
                az acr login --name ${{ parameters.acrName }}

                # ICP services deploy to the isolated waf-icp namespace regardless of the namespace variable group value
                DEPLOY_NAMESPACE="${{ parameters.namespace }}"
                case "${{ parameters.serviceName }}" in
                  icp-*) DEPLOY_NAMESPACE="waf-icp" ;;
                esac

                echo "========================================="
                echo "Deploying ${{ parameters.serviceName }} to Dev"
                echo "Namespace: $DEPLOY_NAMESPACE"
                echo "Version: $(serviceVersion)"
                echo "Image: ${{ parameters.acrName }}.azurecr.io/${{ parameters.serviceName }}:$(imageTag)"
                echo "Chart: oci://${{ parameters.acrName }}.azurecr.io/helm/${{ parameters.serviceName }}:$(chartVersion)"
                echo "========================================="

                # Select values file based on deployment namespace
                if [ "$DEPLOY_NAMESPACE" = "core1" ] || [ "$DEPLOY_NAMESPACE" = "core2" ]; then
                  VALUES_FILE="$(Build.SourcesDirectory)/${{ parameters.subscription }}/kubernetes/environments/dev/${{ parameters.serviceName }}-${DEPLOY_NAMESPACE}-values.yaml"
                else
                  VALUES_FILE="$(Build.SourcesDirectory)/${{ parameters.subscription }}/kubernetes/environments/dev/${{ parameters.serviceName }}-values.yaml"
                fi

                echo "Using Helm values file: $VALUES_FILE"
                # Helm install/upgrade: if app exists, update it; if not, create it
                helm upgrade --install ${{ parameters.serviceName }} \
                  oci://${{ parameters.acrName }}.azurecr.io/helm/${{ parameters.serviceName }} \
                  --version $(chartVersion) \
                  --namespace "$DEPLOY_NAMESPACE" \
                  --create-namespace \
                  --timeout 10m \
                  --wait \
                  --atomic \
                  --set image.tag=$(imageTag) \
                  --set app.version=$(serviceVersion) \
                  --set build.runId=$(Build.BuildNumber) \
                  --values "$VALUES_FILE"

                # VERIFY DEPLOYMENT SUCCESS
                echo "Verifying deployment..."
                # Wait for pods to be ready (up to 2 minutes)
                kubectl rollout status deployment/${{ parameters.serviceName }} -n "$DEPLOY_NAMESPACE" --timeout=120s
                # Show the running pods for this service
                kubectl get pods -n "$DEPLOY_NAMESPACE" -l app.kubernetes.io/name=${{ parameters.serviceName }} -o wide

                echo "Deployment successful"
```

---

## Template B – node-dev-ci-cd-template.yml (Node / Angular → AKS)

Repo `waf-order-hub-infra`, path `rpu-nprod-waf/pipelines/node-dev-ci-cd-template.yml`, branch `develop`. Used by pipeline 4.

**Where login happens (line numbers in this file)**
- **57** – `system.accesstoken: $(System.AccessToken)`.
- **108, 132** – Git `http.extraheader` with `$(System.AccessToken)` → `git fetch --tags`.
- **162, 168** – Docker step: `azureSubscription` → `az acr login`.
- **202, 207** – Helm chart step: same login → `helm push`.
- **239, 255, 261** – Git tag push with `$(System.AccessToken)`.
- **307** – `environment: development`.
- **320–369** – Deploy to AKS: `az aks get-credentials` → `kubelogin` → `az acr login` → `helm upgrade --install` → `kubectl rollout status`.
- Differences from template A: no Maven, no Sonar, no ICP namespace rule; fails early if the Helm values file is missing; Helm timeout 5m (A uses 10m).

```yaml
# Node / Angular variant of dev-ci-cd-template.yml, copied from python-dev-ci-cd-template.yml.
# Node-specific: version from package.json; npm ci, unit tests and npm run build on the agent.
# The Docker, Helm, git tag, buildInfo and Deploy to Dev steps are the same as the other templates,
# so the QA release and prod promotion work unchanged.
parameters:
# Service Configuration - Basic settings for the application
- name: serviceName # The name of the service (also the image, chart and Helm release name)
  type: string
- name: buildPath # Folder holding package.json and the Dockerfile (default is the repo root)
  type: string
  default: '.'
- name: dockerfilePath # Location of your Dockerfile
  type: string
  default: 'Dockerfile'
- name: nodeVersion # Node.js version used to test and build
  type: string
  default: '24.x'
- name: runTests # Toggle whether to run unit tests during the build
  type: boolean
  default: true
- name: requireUniqueVersionTag # Toggle whether to enforce unique version tags
  type: boolean
  default: true

# Infrastructure / Environment Configuration - Azure resources needed
- name: poolName # Which build agent pool to use
  type: string
- name: acrName # Azure Container Registry name (where Docker images are stored)
  type: string
- name: aksCluster # Azure Kubernetes Service cluster name
  type: string
- name: resourceGroup # Azure resource group containing the resources
  type: string
- name: namespace # Kubernetes namespace to deploy to
  type: string
- name: serviceConnection # Azure service connection for authentication
  type: string
- name: subscription # Which subscription to use
  type: string
  default: 'rpu-nprod-waf'

stages:
# BUILD AND PUSH
- stage: Build
  displayName: 'Build and Push'
  jobs:
  - job: BuildAndPush
    displayName: 'Build and Push Artifacts'
    pool:
      name: ${{ parameters.poolName }}
      # Use Ubuntu 22.04 unless using a specific agent pool
      ${{ if ne(parameters.poolName, 'infra-pf-adopl-core-01-eastus2-nprod') }}:
        demands:
        - ImageOverride -equals ubuntu-22.04
    variables:
      IMAGE_NAME: ${{ parameters.serviceName }}
      system.accesstoken: $(System.AccessToken)
    steps:
    # Checkout with full git history for tagging
    - checkout: self # Get the service code
      fetchDepth: 0 # Full history needed for git tagging
      displayName: 'Checkout Service Repository (Full History)'

    - checkout: templates # Get infrastructure/deployment templates
      displayName: 'Checkout Infrastructure Repository'

    # SET NODE VERSION (needed before reading package.json)
    - task: UseNode@1
      displayName: 'Set Node.js Version'
      inputs:
        version: '${{ parameters.nodeVersion }}'

    # Extract version from package.json (Node has no pom.xml equivalent)
    - bash: |
        set -e # Exit immediately if any command fails
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}

        SERVICE_VERSION=$(node -p "require('./package.json').version")

        # Validate version format
        if [ -z "$SERVICE_VERSION" ] || [ "$SERVICE_VERSION" == "undefined" ]; then
          echo "##vso[task.logissue type=error]package.json has no \"version\" field"
          exit 1
        fi

        echo "Extracted version: $SERVICE_VERSION"
        echo "##vso[task.setvariable variable=SERVICE_VERSION]$SERVICE_VERSION"
        echo "##vso[task.setvariable variable=SERVICE_VERSION;isOutput=true]$SERVICE_VERSION"
      displayName: 'Extract Version from package.json'
      name: setVersion

    # Get short commit SHA for secondary tag
    - bash: |
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)
        SHORT_SHA=$(git rev-parse --short=8 HEAD)
        echo "Short SHA: $SHORT_SHA"
        echo "##vso[task.setvariable variable=SHORT_SHA]$SHORT_SHA"
        echo "##vso[task.setvariable variable=SHORT_SHA;isOutput=true]$SHORT_SHA"
      displayName: 'Get Short Commit SHA'
      name: getSha

    # Verify version uniqueness - check if git tag already exists
    - bash: |
        set -e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)

        # Configure git to use extraheader for authentication
        git config --local http.extraheader "AUTHORIZATION: bearer $(System.AccessToken)"

        # Fetch all tags from remote
        echo "Fetching tags from remote..."
        git fetch --tags

        # Check if tag already exists
        TAG_NAME="${{ parameters.serviceName }}/v$(SERVICE_VERSION)"

        if git rev-parse "$TAG_NAME" >/dev/null 2>&1; then
          echo "##vso[task.logissue type=error]Git tag '$TAG_NAME' already exists!"
          echo "##vso[task.logissue type=error]Please bump the version in package.json before building."
          echo ""
          echo "Existing tags for this service:"
          git tag -l "${{ parameters.serviceName }}/v*" | tail -10
          echo "##vso[task.complete result=Failed;]Tag verification failed"
          exit 1
        fi

        echo "Version $(SERVICE_VERSION) is unique - tag does not exist"
        echo "Will create tag: $TAG_NAME"
      displayName: 'Verify Version Uniqueness'
      condition: eq('${{ parameters.requireUniqueVersionTag }}', true)
      env:
        SYSTEM_ACCESSTOKEN: $(System.AccessToken)

    # INSTALL DEPENDENCIES (exact versions from package-lock.json)
    - bash: |
        set -e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}
        npm ci
      displayName: 'Install Dependencies (npm ci)'

    # RUN UNIT TESTS
    - bash: |
        set -e
        cd "$(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}"
        npm test -- --watch=false
      displayName: 'Run Angular Unit Tests'
      condition: and(succeeded(), ${{ eq(parameters.runTests, true) }})

    # BUILD THE APP (production configuration; output in dist/, which the Dockerfile copies)
    - bash: |
        set -e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}
        npm run build
      displayName: 'Build App (npm run build)'

    # BUILD AND PUSH DOCKER IMAGE
    # The app is already built; the Dockerfile only copies dist/ into the web server image
    - task: AzureCLI@2
      displayName: 'Build and Push Docker Image'
      name: docker
      inputs:
        azureSubscription: ${{ parameters.serviceConnection }}
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          set -e  # Exit immediately if any command fails
          # Log into Azure Container Registry to push images
          az acr login --name ${{ parameters.acrName }}

          # Navigate to the build directory
          cd $(Build.SourcesDirectory)/$(Build.Repository.Name)/${{ parameters.buildPath }}

          # Create version-based tags
          VERSION_TAG="$(SERVICE_VERSION)"
          VERSION_SHA_TAG="$(SERVICE_VERSION)-$(SHORT_SHA)"

          echo "Building Docker image with tags:"
          echo "  - ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_TAG}"
          echo "  - ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_SHA_TAG}"

          # Build with both tags
          docker build \
            -t ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_TAG} \
            -t ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_SHA_TAG} \
            -f ${{ parameters.dockerfilePath }} .

          # Push both tags to dev ACR
          echo "Pushing images to dev ACR..."
          docker push ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_TAG}
          docker push ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):${VERSION_SHA_TAG}

          # Save tags for later stages
          echo "##vso[task.setvariable variable=imageTag;isOutput=true]${VERSION_TAG}"
          echo "##vso[task.setvariable variable=imageTagWithSha;isOutput=true]${VERSION_SHA_TAG}"

    # PACKAGE AND PUSH HELM CHART
    # Helm charts define how to deploy the application to Kubernetes with version-based tags
    - task: AzureCLI@2
      displayName: 'Package and Push Helm Chart'
      name: helm
      inputs:
        azureSubscription: ${{ parameters.serviceConnection }}
        scriptType: bash
        scriptLocation: inlineScript
        inlineScript: |
          set -e
          az acr login --name ${{ parameters.acrName }}
          # Navigate to the Helm chart directory
          cd $(Build.SourcesDirectory)/waf-order-hub-infra/${{ parameters.subscription }}/kubernetes/charts/$(IMAGE_NAME)

          # Use SERVICE_VERSION for chart version
          CHART_VERSION="$(SERVICE_VERSION)"

          echo "Creating Helm chart version: ${CHART_VERSION}"

          # Download any chart dependencies (other charts this one needs)
          helm dependency update .

          # Update chart metadata with current build version and app version
          sed -i "s/^version:.*/version: ${CHART_VERSION}/" Chart.yaml
          sed -i "s/^appVersion:.*/appVersion: \"$(SERVICE_VERSION)\"/" Chart.yaml

          # Package the chart into a deployable archive and push to registry
          helm package . --destination /tmp
          helm push /tmp/$(IMAGE_NAME)-${CHART_VERSION}.tgz oci://${{ parameters.acrName }}.azurecr.io/helm

          echo "##vso[task.setvariable variable=chartVersion;isOutput=true]${CHART_VERSION}"

    # Create Git tag after successful build and push to ACR
    - bash: |
        set -e
        cd $(Build.SourcesDirectory)/$(Build.Repository.Name)

        # Configure git
        git config user.email "azure-devops@walgreens.com"
        git config user.name "Azure DevOps Pipeline"

        # Configure git authentication using extraheader
        git config --local http.extraheader "AUTHORIZATION: bearer $(System.AccessToken)"

        # Create annotated tag
        TAG_NAME="${{ parameters.serviceName }}/v$(SERVICE_VERSION)"
        TAG_MESSAGE="Release version $(SERVICE_VERSION) for ${{ parameters.serviceName }}

        Build: $(Build.BuildNumber)
        Commit: $(SHORT_SHA)
        Image: ${{ parameters.acrName }}.azurecr.io/$(IMAGE_NAME):$(SERVICE_VERSION)
        Chart: $(SERVICE_VERSION)"

        echo "Creating annotated git tag: $TAG_NAME"
        git tag -a "$TAG_NAME" -m "$TAG_MESSAGE"

        # Push tag to origin
        echo "Pushing tag to origin..."
        git push origin "$TAG_NAME"

        echo "Git tag created and pushed successfully"
      displayName: 'Create and Push Git Tag'
      condition: and(succeeded(), eq('${{ parameters.requireUniqueVersionTag }}', true))
      env:
        SYSTEM_ACCESSTOKEN: $(System.AccessToken)

    # Store important build details as artifacts for later stages or troubleshooting
    - bash: |
        mkdir -p $(Build.ArtifactStagingDirectory)
        # Write key build information to files
        echo "$(SERVICE_VERSION)" > $(Build.ArtifactStagingDirectory)/imageTag.txt
        echo "$(SERVICE_VERSION)" > $(Build.ArtifactStagingDirectory)/chartVersion.txt
        echo "$(IMAGE_NAME)" > $(Build.ArtifactStagingDirectory)/serviceName.txt
        echo "$(SERVICE_VERSION)-$(SHORT_SHA)" > $(Build.ArtifactStagingDirectory)/imageTagWithSha.txt
        echo "$(SHORT_SHA)" > $(Build.ArtifactStagingDirectory)/shortSha.txt

        # Print summary for easy viewing in build logs
        echo "======== Build Summary ========"
        echo "Service: $(IMAGE_NAME)"
        echo "Version: $(SERVICE_VERSION)"
        echo "Image Tag: $(SERVICE_VERSION)"
        echo "Image Tag (with SHA): $(SERVICE_VERSION)-$(SHORT_SHA)"
        echo "Chart Version: $(SERVICE_VERSION)"
        echo "Git Tag: ${{ parameters.serviceName }}/v$(SERVICE_VERSION)"
        echo "Short SHA: $(SHORT_SHA)"
        echo "==============================="
      displayName: 'Save Build Metadata'

    # Make build info available as downloadable artifacts (DO NOT CHANGE ARTIFACT NAME - used by QA release pipeline)
    - publish: $(Build.ArtifactStagingDirectory)
      artifact: buildInfo
      displayName: 'Publish Build Info'

# DEPLOY TO DEVELOPMENT
- stage: Deploy
  displayName: 'Deploy to Dev'
  dependsOn: Build # Wait for build stage to complete successfully
  condition: succeeded() # Only run if build stage succeeded
  variables:
    # Get the image tag and service/chart versions from the build stage outputs
    imageTag: $[ stageDependencies.Build.BuildAndPush.outputs['docker.imageTag'] ]
    chartVersion: $[ stageDependencies.Build.BuildAndPush.outputs['helm.chartVersion'] ]
    serviceVersion: $[ stageDependencies.Build.BuildAndPush.outputs['setVersion.SERVICE_VERSION'] ]
  jobs:
  - deployment: DeployToDev
    displayName: 'Deploy to Development'
    pool:
      name: ${{ parameters.poolName }}
      demands:
      - ImageOverride -equals ubuntu-22.04 # Use Ubuntu for deployment
    environment: development # Azure DevOps environment for tracking
    strategy:
      runOnce:
        deploy:
          steps:
          # Get the infrastructure templates again for deployment configs
          - checkout: templates
            displayName: 'Checkout Infrastructure Repository'

          # DEPLOY TO KUBERNETES
          - task: AzureCLI@2
            displayName: 'Deploy to AKS'
            inputs:
              azureSubscription: ${{ parameters.serviceConnection }}
              scriptType: bash
              scriptLocation: inlineScript
              inlineScript: |
                set -e
                # Install kubectl and kubelogin for AKS access
                az aks install-cli
                # Connect to the Kubernetes cluster
                az aks get-credentials \
                  --name ${{ parameters.aksCluster }} \
                  --resource-group ${{ parameters.resourceGroup }} \
                  --overwrite-existing
                # Set up authentication for kubectl
                kubelogin convert-kubeconfig -l azurecli
                # Log into container registry (needed to pull images)
                az acr login --name ${{ parameters.acrName }}

                echo "========================================="
                echo "Deploying ${{ parameters.serviceName }} to Dev"
                echo "Namespace: ${{ parameters.namespace }}"
                echo "Version: $(serviceVersion)"
                echo "Image: ${{ parameters.acrName }}.azurecr.io/${{ parameters.serviceName }}:$(imageTag)"
                echo "Chart: oci://${{ parameters.acrName }}.azurecr.io/helm/${{ parameters.serviceName }}:$(chartVersion)"
                echo "========================================="

                VALUES_FILE="$(Build.SourcesDirectory)/${{ parameters.subscription }}/kubernetes/environments/dev/${{ parameters.serviceName }}-values.yaml"
                echo "Using environment values file: $VALUES_FILE"
                if [ ! -f "$VALUES_FILE" ]; then
                  echo "##vso[task.logissue type=error]Values file not found: $VALUES_FILE"
                  find "$(Build.SourcesDirectory)" -path "*/kubernetes/environments/dev/*" -type f -print
                  exit 1
                fi

                helm upgrade --install ${{ parameters.serviceName }} \
                  oci://${{ parameters.acrName }}.azurecr.io/helm/${{ parameters.serviceName }} \
                  --version $(chartVersion) \
                  --namespace ${{ parameters.namespace }} \
                  --create-namespace \
                  --timeout 5m \
                  --wait \
                  --atomic \
                  --set image.tag=$(imageTag) \
                  --set app.version=$(serviceVersion) \
                  --set build.runId=$(Build.BuildNumber) \
                  --values "$VALUES_FILE"

                # VERIFY DEPLOYMENT SUCCESS
                echo "Verifying deployment..."
                # Wait for pods to be ready (up to 2 minutes)
                kubectl rollout status deployment/${{ parameters.serviceName }} -n ${{ parameters.namespace }} --timeout=120s
                # Show the running pods for this service
                kubectl get pods -n ${{ parameters.namespace }} -l app.kubernetes.io/name=${{ parameters.serviceName }} -o wide
```

---

## Memory shortcut

**Which pipelines:**

1. The top-level order: "Please Trigger Real Village Stages"
Letter	Key	Meaning
P	parameters	Inputs (mainly in templates)
T	trigger	Which branch starts the run
R	resources	Other repos or pipelines to use
V	variables	Values and variable groups
S	stages	The work itself





> **"Vivid rides the Web, ICP and HD ride the Helm."**

- **Web App (Vivid ×2):** `vivid-dashboard-service` (Python only) and `waf-vivid-dashboard` (Angular + Python, branch picks prod/nprod).
- **AKS (Helm ×2):** `ic-plus-adaptor` (**J**ava → **dev**-ci-cd-template) and `hdnet-ui` (**N**ode → **node**-dev-ci-cd-template). Both templates sit in **waf-order-hub-infra**.

**How they log in – "TSAK" (say: *"Take Sam's AKS Key"*):**

| Letter | Means | Where |
|---|---|---|
| **T** | **Token** – `$(System.AccessToken)` | Git checkout, tag fetch/push |
| **S** | **Service connection** – `azureSubscription:` | Every Azure step (Web App, ACR, AKS) |
| **A** | **ACR login** – `az acr login` | Docker push, Helm chart push, deploy |
| **K** | **Kubelogin** – `az aks get-credentials` + `kubelogin -l azurecli` | kubectl / helm on AKS |

**AKS deploy flow – "B-P-C-T-H" (*"Build, Push, Chart, Tag, Helm"*):**
Build code → Push image to ACR → Chart pushed to ACR → Tag in Git → Helm upgrade on AKS.

**Web App deploy flow – "Zip, Set, Ship, Check":**
Zip the app → Set app settings → Ship with `AzureWebApp@1` → Check `/health`.

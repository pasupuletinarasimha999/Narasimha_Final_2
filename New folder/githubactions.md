# GitHub Actions Quick Reference

CI/CD automation platform defined in `.github/workflows/*.yml`.

---

## 1. Core Concepts & Triggers

- **Workflow**: YAML automation triggered by events (`push`, `pull_request`, `schedule`, `workflow_dispatch`, `workflow_run`).
- **Job**: Group of steps executing on one runner (jobs run in parallel unless `needs:` is set).
- **Runner**: Execution VM/container (GitHub-hosted like `ubuntu-latest` or self-hosted).

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * *'
  workflow_dispatch:
    inputs:
      env:
        description: 'Target environment'
        required: true
        default: 'staging'
```

---

## 2. Parallel Jobs, Dependencies (`needs`), & Job Outputs

Jobs without `needs` run concurrently; `needs` enforces order and passes `outputs`.

```yaml
name: CI Pipeline
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.meta.outputs.ver }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci && npm run build
      - id: meta
        run: echo "ver=1.0.${GITHUB_RUN_NUMBER}" >> $GITHUB_OUTPUT
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
      - run: echo "Testing version ${{ needs.build.outputs.version }}"
```

---

## 3. Manual Approval Between Jobs

### Option A: Single Workflow with Environment Protection Rules (Recommended)

Configure **Required reviewers** on the `production` environment in **Repo Settings -> Environments**.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Building..."

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production   # pauses here until a reviewer approves
    steps:
      - run: echo "Deploying to prod..."
```

### Option B: Chained Workflows (`workflow_run`)

```yaml
# .github/workflows/deploy.yml
name: Approval and Deployment
on:
  workflow_run:
    workflows: ["Initial Jobs"]
    types: [completed]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo "Deploying after Initial Jobs completed"
```

---

## 4. Matrix, Cache, Secrets, OIDC & Concurrency

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  GLOBAL_VAR: prod

jobs:
  test-matrix:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'          # built-in npm cache (or use actions/cache@v4)
      - run: npm ci && npm test

  azure-oidc-deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - run: az account show
```

### Explicit `actions/cache@v4` & Custom `container`

```yaml
jobs:
  container-job:
    runs-on: ubuntu-latest
    container:
      image: node:20-alpine
      options: --cpus 2
    steps:
      - uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
      - if: github.ref == 'refs/heads/main'
        continue-on-error: true
        timeout-minutes: 10
        env:
          MY_SECRET: ${{ secrets.MY_SECRET }}
        run: echo "Running in container on main"
```

---

## 5. Reusable Workflows & Composite Actions

- **Reusable workflow** (called as a job):
  ```yaml
  jobs:
    call-shared:
      uses: owner/repo/.github/workflows/shared.yml@main
      secrets: inherit
  ```
- **Composite action** (`.github/actions/my-action/action.yml`, called as a step):
  ```yaml
  name: "My Composite Action"
  description: "Reusable step bundle"
  inputs:
    greeting:
      required: true
  runs:
    using: "composite"
    steps:
      - shell: bash
        run: echo "Hello ${{ inputs.greeting }}"
  ```

---

## 6. Self-Hosted Runners & AKS (ARC)

### Linux VM Runner

```bash
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64.tar.gz -L https://github.com/actions/runner/releases/download/v2.319.1/actions-runner-linux-x64-2.319.1.tar.gz
tar xzf ./actions-runner-linux-x64.tar.gz
./config.sh --url https://github.com/owner/repo --token YOUR_REGISTRATION_TOKEN
./run.sh
```

### Actions Runner Controller (ARC) on AKS

```bash
kubectl create namespace arc-systems
helm install arc \
  --namespace arc-systems \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller

kubectl create namespace arc-runners
helm install arc-runner-set \
  --namespace arc-runners \
  --set githubConfigUrl="https://github.com/owner/repo" \
  --set githubConfigSecret.github_token="YOUR_GITHUB_PAT" \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```

---

## 7. Debugging

Set repository secrets `ACTIONS_RUNNER_DEBUG=true` and `ACTIONS_STEP_DEBUG=true` (or enable **Enable debug logging** when re-running a failed job in the GitHub UI). `GITHUB_TOKEN` is automatically provisioned per job for GitHub API calls.

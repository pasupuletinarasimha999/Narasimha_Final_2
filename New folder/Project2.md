# Project 2 – CI/CD Pipeline (GitLab -> GitHub Actions -> ACR -> Argo CD -> AKS)

End-to-end automated pipeline triggered on pushes to `main` or version tags (`v*`):
**Source -> Unit Test -> Static Analysis -> Build & Docker Image -> Vulnerability Scan -> Integration/ZincO Test -> Push to ACR -> Argo CD Deploy to AKS**.

---

## GitHub Actions Workflow (`.github/workflows/ci-cd.yml`)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main
    tags:
      - 'v*'

permissions:
  id-token: write   # Required for Azure OIDC auth
  contents: read

env:
  ACR_NAME: mycompanyacr
  ACR_LOGIN_SERVER: mycompanyacr.azurecr.io
  IMAGE_NAME: my-app
  IMAGE_TAG: ${{ github.sha }}

jobs:
  build-test-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Unit Tests
        run: |
          npm ci
          npm test

      - name: Static Code Analysis
        uses: SonarSource/sonarqube-scan-action@v2
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}

      - name: Build Artifact
        run: npm run build

      - name: Azure Login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Login to Azure Container Registry (ACR)
        run: az acr login --name "${{ env.ACR_NAME }}"

      - name: Build Docker Image
        run: |
          IMAGE_URI="${{ env.ACR_LOGIN_SERVER }}/${{ env.IMAGE_NAME }}:${{ env.IMAGE_TAG }}"
          echo "IMAGE_URI=$IMAGE_URI" >> $GITHUB_ENV
          docker build -t "$IMAGE_URI" .

      - name: Scan Docker Image for Vulnerabilities (Trivy)
        uses: aquasecurity/trivy-action@0.24.0
        with:
          image-ref: ${{ env.IMAGE_URI }}
          format: table
          exit-code: '1'
          severity: 'CRITICAL,HIGH'

      - name: Run Integration / ZincO Tests
        run: |
          # Replace with your test runner command
          ./scripts/run-integration-tests.sh

      - name: Push Docker Image to ACR
        run: docker push "$IMAGE_URI"

      - name: Deploy via Argo CD to AKS
        run: |
          argocd login "${{ secrets.ARGOCD_SERVER }}" \
            --auth-token "${{ secrets.ARGOCD_TOKEN }}" --grpc-web
          argocd app set my-app --helm-set image.tag="${{ env.IMAGE_TAG }}"
          argocd app sync my-app --prune
          argocd app wait my-app --health --timeout 300
```

---

## Required Secrets & Setup

| Secret | Purpose |
| :--- | :--- |
| `AZURE_CLIENT_ID` / `AZURE_TENANT_ID` / `AZURE_SUBSCRIPTION_ID` | Entra ID App / User-Assigned Managed Identity federated with GitHub OIDC (`AcrPush` role on ACR) |
| `SONAR_TOKEN` / `SONAR_HOST_URL` | SonarQube static analysis authentication |
| `ARGOCD_SERVER` / `ARGOCD_TOKEN` | Argo CD API endpoint and scoped CI sync token |

> **GitLab Mirroring Note**: If source code is hosted on GitLab, configure **Repository Mirroring (Push)** in GitLab to sync commits to GitHub, which triggers this workflow automatically.

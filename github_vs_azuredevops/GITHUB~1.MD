# GitHub Actions vs Azure DevOps — Quick Reference

A side-by-side cheat sheet for teams moving between the two, or maintaining pipelines in both.

---

## Key syntax & concept differences

| Aspect | GitHub Actions | Azure DevOps |
|---|---|---|
| **Top-level concept** | Workflows → Jobs → Steps | Pipelines → Stages → Jobs → Steps |
| **Trigger keyword** | `on:` | `trigger:` |
| **Runner** | `runs-on:` | `pool: { vmImage: ... }` |
| **Reusable action** | `uses: org/repo@version` | `task: TaskName@version` |
| **Shell script** | `run:` | `script:` |
| **Variable reference** | `${{ secrets.X }}`, `${{ env.X }}`, `${{ github.X }}` | `$(X)` for variables, `$(Build.X)` for built-ins |
| **Conditional logic** | `if: github.ref == 'refs/heads/main'` | `condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')` |
| **Build SHA** | `${{ github.sha }}` | `$(Build.SourceVersion)` |
| **Workflow chaining** | `needs: [job-name]` + `outputs:` | `dependsOn: [job-name]` + output variables |
| **Reusable pipelines** | `uses: org/repo/.github/workflows/x.yml@v1` | `template: file.yml` or repo resources |
| **Secrets injection** | `${{ secrets.NAME }}` (env or with:) | Variable groups (auto-mapped) or `env:` block |
| **Authentication to Azure** | `azure/login@v2` action + OIDC | Service Connection (one-time setup in UI) |
| **Marketplace** | GitHub Marketplace (10k+ actions) | Azure DevOps Marketplace (smaller but growing) |
| **Where YAML lives** | `.github/workflows/*.yml` | `azure-pipelines.yml` at repo root (or anywhere) |
| **Self-hosted runner term** | "Runner" | "Agent" |
| **Approvals & gates** | GitHub Environments | Environments + Approvals + Gates |
| **Caching** | `actions/cache@v4` | `Cache@2` task |

---

## Secrets & authentication: where each lives

| Need | GitHub Actions | Azure DevOps |
|---|---|---|
| One-off secret | Repo secret | Pipeline variable (secret) |
| Shared across many pipelines | Org-level secret | Variable group |
| Backed by Key Vault | External Secrets / GitHub-Azure KV action | Variable group linked to Key Vault |
| Authenticate to Azure | `azure/login@v2` action + OIDC federation | Service connection (ARM type) with workload identity |
| Authenticate to ACR | `docker/login-action` or `azure/login` | Docker Registry service connection or ARM connection |
| Authenticate to Kubernetes | OIDC + `azure/aks-set-context` | Kubernetes service connection |
| Environment-specific secrets | GitHub Environments | Environments + variable groups scoped to env |
| Approvals before secret use | Environment protection rules | Service connection approval checks + environment approvals |

---

## Azure DevOps secret stores at a glance

Azure DevOps splits "secrets" across four places, each for a different purpose:

| Store | What it is | When to use |
|---|---|---|
| **Pipeline variable (secret)** | Single secret set in a pipeline's Variables UI, flagged "Keep secret". | One-off, pipeline-specific. |
| **Variable group** | Named bundle of variables in the Library, reusable across pipelines. | Secrets shared by several pipelines. Most common. |
| **Variable group linked to Key Vault** | Variable group whose values are fetched from Azure Key Vault at runtime. | Production / compliance. Best for rotation and audit. |
| **Service connection** | A configured way to authenticate to *another system* (Azure, ACR, AKS, GitHub, Snyk, ...). | Any time the pipeline calls into another system. Prefer **workload identity federation** over stored client secrets. |

---

## Rules of thumb for Azure DevOps secrets

1. Always check **"Keep this value secret"** when adding a secret variable.
2. Secret variables are **not auto-injected** into scripts — map them with `env:`.
3. Prefer **Key Vault-linked variable groups** for anything sensitive.
4. Prefer **service connections with workload identity federation** over stored service principal secrets.
5. Scope variable groups to specific pipelines via the group's Security tab.
6. Add **approval checks** to high-value service connections (e.g., prod).
7. Never `echo $(SECRET)` — masking sometimes fails on edge characters.

---

## Mental model shift

- **GitHub Actions**: "I have secrets. I inject them into steps. Authentication is one of many things secrets do."
- **Azure DevOps**: "I have service connections (for calling systems) and variable groups (for everything else). Secrets-as-strings are a small subset; most 'secrets' are actually connections."

The ADO model feels heavier at first but gives stronger separation between *credentials for systems* and *configuration values*.

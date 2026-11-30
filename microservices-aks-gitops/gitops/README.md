# gitops

The **single source of truth for what runs in every AKS cluster.** Argo CD
watches this repo. Whatever is in `main` is what the clusters converge to.

Nothing should ever be deployed by `kubectl apply` from a laptop or CI job.
All changes are PRs in this repo.

## Layout

```
gitops/
├── apps/
│   ├── service-a/
│   │   ├── base/                    # common manifests (deployment, service, kustomization)
│   │   └── overlays/
│   │       ├── dev/                 # dev-specific patches + image digest
│   │       ├── staging/             # staging-specific patches + image digest
│   │       └── prod/                # prod-specific patches + image digest
│   └── service-b/
│       └── ... (same structure)
├── argocd/
│   ├── projects/                    # AppProject CRs (RBAC scopes per env)
│   │   ├── dev.yaml
│   │   ├── staging.yaml
│   │   └── prod.yaml
│   └── applicationsets/             # auto-generate Applications per env
│       ├── dev.yaml
│       ├── staging.yaml
│       └── prod.yaml
├── platform/                        # cluster-wide platform manifests
│   ├── ingress/
│   └── monitoring/
└── .github/workflows/
    └── promote.yml                  # dev -> staging -> prod promotion
```

## How a deploy happens

### Dev (automatic from CI)

1. Developer pushes to a service repo (e.g. `service-a` on `develop`).
2. Service repo CI (via `platform-workflows`) builds, scans, pushes to ACR.
3. CI opens a PR here updating `apps/service-a/overlays/dev/kustomization.yaml`
   with the new image digest.
4. PR auto-merges (labeled `auto-merge,dev-deploy`).
5. Argo CD detects the change and syncs AKS-dev.

### Staging / Prod (deliberate promotion)

1. Engineer or release manager triggers `Actions -> Promote Service` in this repo.
2. Inputs: `service=service-a`, `from=dev`, `to=staging`.
3. Promotion workflow copies the digest from the dev overlay to the staging
   overlay and opens a PR.
4. Reviewer merges. Argo CD syncs AKS-staging.
5. After staging soak time, repeat with `from=staging`, `to=prod`. Promotion
   to prod is gated by the `prod` GitHub Environment (required reviewers).

The exact same digest moves through environments — never a rebuild.

## ApplicationSets — adding a new service

You do **not** create a new Argo CD Application per service. The ApplicationSets
in `argocd/applicationsets/` use a Git generator that scans `apps/*/overlays/<env>`
and produces one Application per matched folder.

To add `service-c`:

1. Create `apps/service-c/{base,overlays/dev,overlays/staging,overlays/prod}/`
   following the pattern in `service-a`.
2. Commit and merge.
3. ApplicationSets detect the new folder and generate
   `service-c-dev`, `service-c-staging`, `service-c-prod` Applications
   automatically.

## Initial bootstrap

One time per cluster, apply the AppProjects and ApplicationSets:

```bash
# Against AKS-dev
kubectl apply -f argocd/projects/dev.yaml
kubectl apply -f argocd/applicationsets/dev.yaml

# Against AKS-staging
kubectl apply -f argocd/projects/staging.yaml
kubectl apply -f argocd/applicationsets/staging.yaml

# Against AKS-prod
kubectl apply -f argocd/projects/prod.yaml
kubectl apply -f argocd/applicationsets/prod.yaml
```

From that point on, Argo CD is self-managing.

## What lives where: cheat sheet

| Concern                          | File                                                         |
|----------------------------------|--------------------------------------------------------------|
| Pod definition, image, probes    | `apps/<svc>/base/deployment.yaml`                            |
| Cluster IP service               | `apps/<svc>/base/service.yaml`                               |
| Per-env replicas + resources     | `apps/<svc>/overlays/<env>/replicas-patch.yaml`              |
| Per-env config (URLs, log level) | `configMapGenerator` in overlay `kustomization.yaml`         |
| Per-env image digest             | `images[].digest` in overlay `kustomization.yaml`            |
| Argo CD app generation           | `argocd/applicationsets/<env>.yaml`                          |
| Argo CD RBAC scope               | `argocd/projects/<env>.yaml`                                 |
| Promotion logic                  | `.github/workflows/promote.yml`                              |

## Secrets

Never commit secrets to this repo. Use one of:

- **External Secrets Operator** (`ExternalSecret` CRs sourcing from Azure Key Vault).
- **Sealed Secrets** (encrypted `SealedSecret` CRs that controllers decrypt in-cluster).

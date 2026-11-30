# Microservices on AKS with GitHub Actions, ACR, and Argo CD

End-to-end scaffold showing a polyrepo microservices setup deploying to AKS
through GitOps. Each top-level folder represents a **separate Git repository**.

## The four repos

| Folder              | Repo purpose                                                                 |
|---------------------|-------------------------------------------------------------------------------|
| `platform-workflows`| Shared reusable GitHub Actions workflows. Library — never runs on its own.   |
| `service-a`         | Example microservice source repo. Triggers shared pipeline on push.          |
| `service-b`         | Second example microservice source repo. Same shape as service-a.            |
| `gitops`            | Single source of truth for all Kubernetes state. Argo CD watches this repo.  |

In a real setup you would have:

- 1 platform-workflows repo
- N service repos (one per microservice)
- 1 gitops repo

## How they connect

```
            +---------------------+
            | platform-workflows  |  library of reusable workflows
            +----------+----------+
                       ^
                       | uses: ...@v1
                       |
+------------+   +-----+------+   +------------+
|  service-a |   |  service-b |   |  service-N |   (polyrepo: one per service)
+-----+------+   +------+-----+   +------+-----+
      |                 |                |
      | push -> build, scan, push image to ACR
      | open PR updating dev overlay
      v                 v                v
            +----------------------+
            |        gitops        |    Kustomize overlays per env per service
            +----------+-----------+
                       |
        Argo CD ApplicationSets watch this repo
                       |
           +-----------+-----------+
           |           |           |
           v           v           v
        AKS-dev   AKS-staging   AKS-prod
```

## Read in this order

1. `README.md` (this file) — high-level map.
2. `FLOW.md` — full end-to-end walkthrough of one deploy from commit to prod.
3. `platform-workflows/README.md` — what the shared library does.
4. `service-a/README.md` — what a service repo looks like.
5. `gitops/README.md` — how the GitOps repo is organized.

## Key design choices

- **Polyrepo for services.** Each microservice has its own repo. Independent
  release cadence, clear ownership, small CI scope.
- **One shared workflow.** Every service repo's `ci.yml` is ~10 lines that
  call `platform-workflows`. Pipeline logic exists in exactly one place.
- **One gitops repo for everything.** All services, all environments, single
  Argo CD source. Easier to reason about than per-service config repos.
- **Build once, promote everywhere.** The same image digest is moved through
  dev -> staging -> prod by editing overlay files. Never rebuilt per env.
- **Argo CD ApplicationSets.** Adding a new service is a folder, not 3 new
  Application YAMLs. Scales to hundreds of services.
- **Shared ACR, separate AKS clusters.** ACR is one registry; environment
  isolation lives at the cluster boundary.

## Environment promotion at a glance

| Step              | Trigger                              | Where it happens               |
|-------------------|--------------------------------------|--------------------------------|
| Build + scan      | Push to service repo                 | service repo CI (via shared)   |
| Push image to ACR | Same job                             | service repo CI                |
| Deploy to dev     | CI opens PR -> auto-merge            | gitops repo                    |
| Deploy to staging | Manually run `Promote Service`       | gitops repo Actions tab        |
| Deploy to prod    | Manually run `Promote Service` again | gitops repo, requires approval |

## Required platform setup (one-time)

- Azure: ACR, three AKS clusters (dev/staging/prod), three service principals
  with federated credentials trusted by GitHub OIDC, scoped to each env's RG.
- GitHub: three Environments (`dev`, `staging`, `prod`) on the gitops repo;
  prod requires reviewers and restricts deploy branches to `main`.
- Argo CD: installed in each AKS cluster (or one Argo with all clusters
  registered). Initial bootstrap of AppProjects and ApplicationSets per
  `gitops/README.md`.

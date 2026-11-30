# End-to-End Flow: One Commit From Push to Production

This walks through exactly what happens, step by step, when a developer pushes
a fix to `service-a` and that fix eventually reaches production.

## Cast of characters

- **Developer** (Alice) — works on service-a source code.
- **Release manager** (Bob) — runs promotions to staging/prod.
- **service-a repo** (`myorg/service-a`) — source code + caller CI.
- **platform-workflows repo** (`myorg/platform-workflows`) — shared workflow.
- **gitops repo** (`myorg/gitops`) — Kubernetes manifests, watched by Argo CD.
- **ACR** (`mycompanyacr.azurecr.io`) — container registry, shared across envs.
- **Argo CD** — installed in (or pointing at) each AKS cluster.
- **AKS-dev, AKS-staging, AKS-prod** — three separate clusters.

## Phase 1 — Push to service-a

1. Alice pushes a commit `abc123` to `develop` in `myorg/service-a`.
2. GitHub fires a `push` event on `myorg/service-a`.
3. GitHub finds `.github/workflows/ci.yml` in service-a. It matches.

```yaml
# service-a/.github/workflows/ci.yml
on:
  push: { branches: [main, develop] }
jobs:
  build-and-deploy:
    uses: myorg/platform-workflows/.github/workflows/build-and-promote.yml@v1
    with: { service-name: service-a }
    secrets: inherit
```

4. GitHub fetches the reusable workflow from `platform-workflows@v1` and
   begins executing its steps in the context of service-a.

## Phase 2 — Build, scan, push (the shared pipeline)

All of this runs in service-a's Actions tab — service-a's runner, service-a's
secrets, service-a's checkout:

5. `actions/checkout@v4` — clones service-a at `abc123`.
6. `setup-node@v4` + `npm ci` — installs deps.
7. `npm test` — runs tests; if any fail, pipeline stops.
8. `npm run build` — builds the app.
9. **Snyk** — scans dependencies for CVEs. Fails on `high` or above.
10. **Checkov** — scans the Dockerfile for misconfigurations.
11. `azure/login@v2` — federates OIDC to Azure (no static creds).
12. `az acr login` — logs Docker into ACR.
13. `docker buildx` — builds the image locally:
    `mycompanyacr.azurecr.io/service-a:abc123`.
14. **Trivy** — scans the built image. Fails on CRITICAL/HIGH with fixes available.
15. `docker push` — pushes to ACR. Captures the immutable digest:
    `sha256:def456...`.
16. `actions/checkout@v4` clones the **gitops** repo using a PAT
    (`GITOPS_PAT` with write access).
17. `kustomize edit set image` runs in
    `gitops/apps/service-a/overlays/dev/`, replacing the digest:

```yaml
# Before
images:
  - name: app
    newName: mycompanyacr.azurecr.io/service-a
    digest: sha256:0000000000...

# After
images:
  - name: app
    newName: mycompanyacr.azurecr.io/service-a
    digest: sha256:def456...
```

18. The workflow commits this change on a new branch in the gitops repo
    (e.g. `auto/service-a-abc123`), pushes it, and opens a PR via `gh pr create`.

## Phase 3 — gitops PR auto-merge -> Argo CD -> AKS-dev

19. The PR in `myorg/gitops` is labeled `auto-merge,dev-deploy`. An auto-merge
    bot (or branch-protection rule) merges it into `main`.
20. Argo CD's `services-dev` ApplicationSet has generated an Application
    named `service-a-dev` that points at `apps/service-a/overlays/dev`.
21. Argo CD polls the gitops repo (or receives a webhook) and detects the new
    commit on `main`.
22. Argo CD renders the Kustomize overlay, computes the diff against the live
    state in AKS-dev, and applies it.
23. The Deployment in `dev` namespace updates its container image to
    `mycompanyacr.azurecr.io/service-a@sha256:def456...`.
24. Kubernetes performs a rolling update. New pods come up, old ones drain.
25. **AKS-dev now runs `sha256:def456`.**

This entire phase typically takes a few minutes.

## Phase 4 — Promote to staging

26. Alice + QA validate the change in dev. Looks good.
27. Bob (release manager) opens `myorg/gitops` -> Actions tab -> "Promote Service".
28. He fills in: `service=service-a`, `from=dev`, `to=staging`. Clicks "Run".
29. The `promote.yml` workflow runs in the gitops repo:
    a. Reads the digest from `apps/service-a/overlays/dev/kustomization.yaml`.
    b. Runs `kustomize edit set image` against
       `apps/service-a/overlays/staging/kustomization.yaml` with the same digest.
    c. Commits on `promote/service-a-dev-to-staging-<run-id>`, pushes, opens a PR.
30. Bob (or another reviewer) reviews the PR. The diff is one line: a digest
    change in the staging overlay.
31. PR is merged.
32. The `services-staging` ApplicationSet has an Application `service-a-staging`
    pointing at `apps/service-a/overlays/staging`. Argo CD syncs.
33. AKS-staging's `service-a` Deployment updates to
    `mycompanyacr.azurecr.io/service-a@sha256:def456...` — **the same image bits as dev.**
34. Rolling update completes. **AKS-staging now runs `sha256:def456`.**

## Phase 5 — Promote to prod

35. Soak time elapses. Integration tests pass in staging. Bob is ready.
36. Bob runs "Promote Service" again: `service=service-a`, `from=staging`, `to=prod`.
37. The workflow job is declared with `environment: prod`. GitHub blocks the job:
    "Waiting for approval from required reviewers."
38. The configured reviewers (e.g., a senior engineer and a platform engineer)
    receive a notification. They review the run and click "Approve" in the
    GitHub UI.
39. The workflow proceeds: copies the digest into the prod overlay, opens a PR.
40. A reviewer merges the PR.
41. The `services-prod` ApplicationSet, configured with `automated: { prune: false, selfHeal: false }`,
    sees the change but does **not** auto-sync. An operator opens the Argo CD
    UI, reviews the diff (one digest change), and clicks "Sync".
42. Argo CD applies. AKS-prod's `service-a` Deployment updates to
    `mycompanyacr.azurecr.io/service-a@sha256:def456...`.
43. Rolling update completes. **AKS-prod now runs `sha256:def456`.**

## Invariant: the same bits run everywhere

```
sha256:def456 ran in dev   -> validated
sha256:def456 ran in staging -> validated
sha256:def456 runs in prod  -> exactly the same bits, never rebuilt
```

There is no point in this flow where the image was rebuilt. The digest is
pinned by Git and verified by content hash.

## Adding service-c later

1. Create the `service-c` repo. Copy the `service-a/.github/workflows/ci.yml`
   structure, change `service-name: service-c`.
2. In the gitops repo, create:
   - `apps/service-c/base/{deployment,service,kustomization}.yaml`
   - `apps/service-c/overlays/{dev,staging,prod}/{kustomization,replicas-patch}.yaml`
3. Commit + merge in the gitops repo.
4. ApplicationSets in `argocd/applicationsets/*.yaml` automatically generate
   `service-c-dev`, `service-c-staging`, `service-c-prod` Applications.
5. Push to service-c's `develop` branch. The same pipeline runs. The same flow
   applies.

Zero changes to `platform-workflows`. Zero changes to existing Argo CD
configuration. Adding a service is paperwork, not engineering.

## Recovering from a bad deploy

There is no rollback button. There is a forward-promote with an older digest:

1. Find the previous good digest in the gitops repo history
   (`git log apps/service-a/overlays/prod/kustomization.yaml`).
2. Edit `apps/service-a/overlays/prod/kustomization.yaml` to that digest.
3. Open a PR, get approval, merge.
4. Argo CD syncs. Prod is now back on the old digest.

The "rollback" is a Git commit with full audit trail, not a kubectl hack.

## Audit trail at the end of all this

You can answer, by reading **only Git**:

- "What digest is in prod right now?" -> `apps/<svc>/overlays/prod/kustomization.yaml`.
- "When did that digest get promoted?" -> `git log` on that file.
- "Who approved the prod deploy?" -> GitHub Actions run UI -> Environment approvals.
- "What source commit built this image?" -> tag is `<git-sha>` and the digest is
  recorded in the build run; both link back to the service repo commit.
- "What CVEs were ignored when this image was built?" -> the Trivy SARIF
  upload, stored in the service repo's Security tab.

Nothing important happens outside of Git.

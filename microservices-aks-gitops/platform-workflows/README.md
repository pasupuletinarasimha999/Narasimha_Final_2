# platform-workflows

Central library of **reusable GitHub Actions workflows** shared by every microservice repo.

This repo never runs a pipeline on its own. It is a library, imported by service
repos via the `uses:` keyword.

## Contents

```
.github/workflows/
  build-and-promote.yml    # reusable workflow (workflow_call)
```

## How it is consumed

A service repo (e.g. `service-a`) has this in its own `.github/workflows/ci.yml`:

```yaml
jobs:
  build-and-deploy:
    uses: myorg/platform-workflows/.github/workflows/build-and-promote.yml@v1
    with:
      service-name: service-a
    secrets: inherit
```

When the service repo pushes to `main`, **its own** workflow triggers, which
pulls in the shared steps from this repo at the pinned tag (`@v1`).

The run shows up in the **service repo's** Actions tab, not here.

## Versioning

Pin a tag, never `@main`, so changes here do not silently break every service.

```bash
git tag v1
git push --tags
```

When you publish a breaking change, cut `v2` and migrate services individually.

## Required setup in service repos

Each service repo must have:

1. A `Dockerfile` at the repo root (or pass `dockerfile-path:` as input).
2. A `package.json` (the workflow assumes Node.js / npm).
3. The secrets listed in the `workflow_call.secrets` block, set at org-level or
   repo-level. Use `secrets: inherit` to pass them through.
4. Access to this platform repo enabled in
   `Settings -> Actions -> General -> Access` if it is private.

## Adapting for other stacks

Replace the `setup-node` + `npm ci` block with the equivalent for your stack:

| Stack   | Replace with                                |
|---------|---------------------------------------------|
| Java    | `setup-java` + `mvn` or `gradle`            |
| Python  | `setup-python` + `pip install -r ...`       |
| Go      | `setup-go` + `go build`                     |
| .NET    | `setup-dotnet` + `dotnet build`             |
| Snyk action language: change `snyk/actions/node` to `snyk/actions/{maven,python,golang,...}`. |

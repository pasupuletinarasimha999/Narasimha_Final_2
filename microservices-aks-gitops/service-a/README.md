# service-a

Example microservice repo. **No source code is included in this scaffold** — in
a real repo this would also contain your Node.js / TypeScript / etc. source.

## Expected real-world layout

```
service-a/
├── src/                              # your application source
├── package.json
├── package-lock.json
├── Dockerfile                        # required by the shared pipeline
├── .dockerignore
└── .github/
    └── workflows/
        └── ci.yml                    # included in this scaffold
```

## How CI works for this repo

`ci.yml` does nothing but call the shared workflow in
`myorg/platform-workflows`. That shared workflow builds, scans, pushes the
image to ACR, and opens a PR against the `gitops` repo updating the
dev overlay with the new image digest.

To add a new microservice, copy this folder structure, rename, and change
`service-name:` in `ci.yml`. That is the entire onboarding step.

## Branching

| Branch    | What happens                                                        |
|-----------|---------------------------------------------------------------------|
| `develop` | full pipeline runs; image pushed; dev overlay updated; auto-deploy  |
| `main`    | same, but the dev PR can be the source of subsequent promotions     |
| feature/* | build + scan only (no push) on PR — change `on:` to opt out         |

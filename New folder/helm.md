# Helm Quick Reference

Kubernetes package manager using versioned **charts** and Go templates.

---

## 1. Essential CLI Commands

```bash
## Repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm repo list
helm repo remove myrepo
helm search repo nginx
helm search hub wordpress

# Install, Upgrade, Rollback, Uninstall
helm install my-app ./mychart -n prod --create-namespace
helm install my-app bitnami/mysql -f values.yml --set auth.rootPassword=secret
helm upgrade --install my-app ./mychart -f values.yml -n prod
helm history my-app -n prod
helm rollback my-app 1 -n prod
helm uninstall my-app -n prod --dry-run

# Inspect & Debug
helm list -A
helm get manifest my-app -n prod
helm get values my-app --all -n prod
helm template my-app ./mychart --values values.yml --set image.tag=v2.0.0
helm lint ./mychart
helm test my-app -n prod

# Create, Package, Dependencies & OCI Registries
helm create mychart
helm dependency update ./mychart
helm package ./mychart -d ./dist
helm pull oci://registry.example.com/charts/mychart --version 0.1.0
helm registry login registry.example.com
helm push mychart-0.1.0.tgz oci://registry.example.com/charts
```

### Signing & Verifying Charts (GPG)

```bash
gpg --full-generate-key
gpg --export-secret-keys > ~/.gnupg/secring.gpg
helm package --sign --key user@example.com --keyring ~/.gnupg/secring.gpg ./mychart -d ./chartsrepo
helm verify ./chartsrepo/mychart-0.1.0.tgz --keyring ~/.gnupg/secring.gpg
helm install --verify --keyring ~/.gnupg/pubring.gpg my-rel ./chartsrepo/mychart-0.1.0.tgz
```

---

## 2. Chart Directory Structure

```text
mychart/
├── Chart.yaml          # Chart metadata, version, dependencies
├── values.yaml         # Default configuration values
├── values.schema.json  # Optional JSON Schema to validate values
├── charts/             # Packaged (.tgz) or unpacked subchart dependencies
├── crds/               # Custom Resource Definitions (installed before templates)
├── templates/          # K8s YAML templates
│   ├── _helpers.tpl    # Reusable named templates
│   ├── deployment.yaml
│   ├── service.yaml
│   └── NOTES.txt       # Post-install usage notes printed to stdout
└── .helmignore
```

---

## 3. `Chart.yaml` & Umbrella Charts

```yaml
apiVersion: v2
name: parent-chart
description: Application umbrella chart
type: application          # application | library
version: 0.1.0             # Chart SemVer
appVersion: "1.25.0"       # App version
kubeVersion: ">= 1.24.0"

dependencies:
  - name: child-chart-1
    version: 1.0.0
    repository: "https://example.com/charts"
    condition: child1.enabled
    import-values:
      - child: exports.database
        parent: database
```

> Run `helm dependency update` after editing `dependencies`.

---

## 4. Templating (`_helpers.tpl`, `range`, `with`, `if`, Sprig)

### `_helpers.tpl`

```gotemplate
{{- define "mychart.fullname" -}}
{{ .Release.Name }}-{{ .Chart.Name }}
{{- end -}}

{{- define "mychart.image" -}}
{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}
{{- end -}}
```

### `templates/deployment.yaml`

Prefer `include` over `template` because `include` returns a string that can be piped into `indent` / `nindent`.

```yaml
{{- if .Values.enabled }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "mychart.fullname" . }}
spec:
  replicas: {{ .Values.replicas | default 1 }}
  selector:
    matchLabels:
      app: {{ include "mychart.fullname" . }}
  template:
    metadata:
      labels:
        app: {{ include "mychart.fullname" . }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: {{ include "mychart.image" . | quote }}
          {{- with .Values.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
{{- end }}
```

### `range` Loop Example

```yaml
{{- range .Values.services }}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ .name }}
spec:
  ports:
    {{- with .ports }}
    - port: {{ .port }}
      targetPort: {{ .targetPort }}
      protocol: {{ .protocol | default "TCP" }}
    {{- end }}
{{- end }}
```

---

## 5. Layering Multiple Values Files

Later `-f` files override earlier ones; `--set` overrides all `-f` files.

```bash
helm upgrade --install my-app ./mychart \
  -f values.yaml \
  -f values-prod.yaml \
  --set image.tag=1.2.3
```

---

## 6. Helm Hooks

Hooks run Pods/Jobs at lifecycle points via template annotations (`pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-delete`, `post-delete`, `test`).

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "mychart.fullname" . }}-db-migrate
  annotations:
    "helm.sh/hook": pre-upgrade,pre-install
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": hook-succeeded
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: my-migrator:1.0
```

---

## 7. Helm Plugins

```bash
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade my-app ./mychart -f values-prod.yaml
helm plugin list
```

Minimal custom `plugin.yaml`:

```yaml
name: myplugin
version: "0.1.0"
usage: "helm myplugin <command>"
description: "Custom Helm plugin"
command: "$HELM_PLUGIN_DIR/script.sh"
```

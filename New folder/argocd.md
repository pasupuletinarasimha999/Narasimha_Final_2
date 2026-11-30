# Argo CD Notes

Declarative GitOps continuous delivery tool for Kubernetes.

---

## 1. Multi-Source Helm Deployment

Use multiple `sources` in an `Application` when your Helm chart and `values.yaml` live in separate Git repositories. Reference the values repo using `ref` and `$refName`.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-app
  namespace: argocd
spec:
  project: test-project
  sources:
    - repoURL: 'https://github.com/org/values-repo.git'
      targetRevision: branch1
      ref: valuesRepo
    - repoURL: 'https://github.com/org/helm-chart.git'
      path: path_to_your_helm_chart
      targetRevision: git-branch-name
      helm:
        releaseName: sample-release
        valueFiles:
          - $valuesRepo/helm-values/development/sample-values.yaml
  destination:
    name: 'dev-cluster'
    namespace: 'test-ns'
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

---

## 2. Multi-Region EKS Deployment (High Availability)

Centralize Argo CD in a management cluster and register regional EKS clusters as deployment targets.

### Install Argo CD & Register Clusters

```bash
# Install Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Update kubeconfig for each EKS cluster
aws eks --region us-east-1 update-kubeconfig --name my-cluster-us-east-1
aws eks --region us-west-2 update-kubeconfig --name my-cluster-us-west-2

# Register clusters with Argo CD
argocd cluster add arn:aws:eks:us-east-1:123456789012:cluster/my-cluster-us-east-1 --name eks-east
argocd cluster add arn:aws:eks:us-west-2:123456789012:cluster/my-cluster-us-west-2 --name eks-west
```

### Regional Application Manifests (or Use `ApplicationSet`)

Instead of duplicating `Application` YAML per region, use an `ApplicationSet` to deploy across all registered clusters automatically:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: my-app-multi-region
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: eks-east
            url: https://<us-east-1-cluster-api-server>
          - cluster: eks-west
            url: https://<us-west-2-cluster-api-server>
  template:
    metadata:
      name: 'my-app-{{cluster}}'
    spec:
      project: default
      source:
        repoURL: 'https://github.com/your-repo/your-app.git'
        targetRevision: HEAD
        path: 'path/to/manifests'
      destination:
        server: '{{url}}'
        namespace: default
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

---

## 3. AppProject (RBAC & Guardrails)

Restrict which repos, clusters, and namespaces an `Application` can target.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: prod-project
  namespace: argocd
spec:
  sourceRepos:
    - 'https://github.com/your-org/*'
  destinations:
    - namespace: 'prod-*'
      server: 'https://kubernetes.default.svc'
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
```

---

## 4. Essential Argo CD CLI Commands

```bash
# Retrieve initial admin password & login
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
argocd login <argocd-server> --username admin --password <password> --insecure

# Application lifecycle
argocd app list
argocd app get my-app
argocd app diff my-app
argocd app sync my-app --prune
argocd app history my-app
argocd app rollback my-app <revision-id>
argocd app delete my-app --cascade

# Repo & cluster management
argocd repo add https://github.com/org/private-repo.git --username <user> --password <token>
argocd cluster list
```

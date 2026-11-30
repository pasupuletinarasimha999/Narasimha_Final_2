# Kubernetes Troubleshooting, Errors & Architecture Notes

Crisp guide to common Kubernetes failures, debugging commands, AKS upgrades, and core concepts.

---

## 1. Essential Debugging Commands

```bash
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous          # logs from crashed container
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl exec -it <pod> -n <ns> -- sh
kubectl debug -it <pod> -n <ns> --image=busybox --target=<container>
kubectl top nodes && kubectl top pods -n <ns>
kubectl rollout status deploy/<name> -n <ns>
kubectl rollout undo deploy/<name> -n <ns>
```

---

## 2. Common Pod & Cluster Errors

| Error / State | Common Causes | Fix / Check |
| :--- | :--- | :--- |
| **`CrashLoopBackOff`** | App crash on startup, bad command/env, failing `livenessProbe` | `kubectl logs --previous`, `kubectl describe pod`, check exit code (`137` = OOMKilled) |
| **`OOMKilled` (Exit 137)** | Container exceeded `resources.limits.memory` | Increase memory limit or fix app memory leak |
| **`ImagePullBackOff` / `ErrImagePull`** | Wrong image/tag, missing `imagePullSecrets`, registry unreachable | Verify image name/tag, check secret or `AcrPull` role (`az aks update --attach-acr`) |
| **`CreateContainerConfigError`** | Missing referenced `ConfigMap` or `Secret` | Verify `ConfigMap`/`Secret` exists in the same namespace |
| **`RunContainerError`** | Mounting missing volume or writing to read-only mount | Check `kubectl describe pod` mount paths & `volumeMounts` |
| **`Pending`** | Insufficient node CPU/RAM, `ResourceQuota` exceeded, unbound `PVC`, taints/affinity | `kubectl describe pod` Events; check `kubectl get pvc`, node capacity |
| **Node `NotReady`** | `kubelet` stopped, disk/memory pressure, network issue | `kubectl describe node <node>`, check `systemctl status kubelet` |
| **Service not routing** | Selector mismatch, pods not Ready, `NetworkPolicy` blocking | `kubectl get svc`, `kubectl get endpoints <svc>`, check readiness probes |
| **PVC `Pending`** | No matching PV, invalid `StorageClass`, cloud CSI issue | `kubectl describe pvc <pvc>`, `kubectl get sc` |
| **Pod stuck `Terminating`** | Finalizers blocking deletion or hung graceful shutdown | Inspect `metadata.finalizers`; force delete if needed: `kubectl delete pod <pod> --force --grace-period=0` |
| **DNS resolution failing** | CoreDNS pods down or `NetworkPolicy` blocking UDP/TCP 53 | `kubectl get pods -n kube-system -l k8s-app=kube-dns`, `kubectl logs` |

---

## 3. Taints & Tolerations

- **Taints** (on nodes) repel pods unless the pod has a matching **Toleration**.
- Effects:
  - `NoSchedule`: Do not schedule new non-matching pods.
  - `PreferNoSchedule`: Soft preference to avoid scheduling.
  - `NoExecute`: Do not schedule new pods AND evict existing non-matching pods.

```bash
kubectl taint nodes node1 dedicated=gpu:NoSchedule
```

---

## 4. Azure Kubernetes Service (AKS) Version Upgrade

Check available upgrades first, upgrade the **control plane** (or both together), then upgrade individual **node pools** one minor version at a time.

```bash
# 1. Check available upgrade versions
az aks get-upgrades --resource-group my-rg --name my-aks --output table

# 2. Upgrade control plane only (or omit --control-plane-only to upgrade all)
az aks upgrade --resource-group my-rg --name my-aks \
  --kubernetes-version <new-version> --control-plane-only

# 3. Upgrade individual node pools
az aks nodepool list --resource-group my-rg --cluster-name my-aks -o table
az aks nodepool upgrade --resource-group my-rg --cluster-name my-aks \
  --name userpool --kubernetes-version <new-version>
```

---

## 5. Core Kubernetes & Microservices Concepts

- **Deployment Manifest**: Declarative YAML (`apps/v1`, `kind: Deployment`) specifying `replicas`, `selector.matchLabels`, and `template` (Pod spec).
- **Services**:
  - `ClusterIP` (default): Internal cluster IP only.
  - `NodePort`: Exposes static port (`30000-32767`) on every node IP.
  - `LoadBalancer`: Provisions cloud LB (Azure Standard Load Balancer).
  - `ExternalName`: CNAME alias to an external DNS name.
- **Ingress**: Layer-7 HTTP/HTTPS routing, TLS termination, and host/path rules via an Ingress Controller (NGINX, Azure Application Gateway for Containers / AGIC, Traefik).
- **Pod Communication**: Pod-to-pod via flat cluster CNI IPs (e.g., Azure CNI Overlay), or via Service VIP + CoreDNS (`<svc>.<ns>.svc.cluster.local`).
- **Security**:
  - **Pod Security Standards (PSS)** (replaces removed PodSecurityPolicy in K8s 1.25+): `privileged`, `baseline`, `restricted` enforced per namespace.
  - **Microservices Security**: mTLS/TLS in transit, Entra ID OAuth2/JWT at Azure APIM, `NetworkPolicy` (Cilium/Azure NPM) for pod-to-pod firewalling, RBAC, centralized audit logs.
- **Traffic & Scaling**:
  - **HPA** (scales pods on CPU/memory/custom metrics) + **Cluster Autoscaler / Node Autoprovisioning (Karpenter on AKS)** (scales nodes) + `requests`/`limits` + `ResourceQuota`.
- **Stateless vs Stateful**: Stateless services hold no request state (easy horizontal scaling); Stateful services persist data (`StatefulSet` + Azure Disk/Files PVCs).
- **Choreography vs Orchestration**: Choreography is decentralized event-driven communication; Orchestration uses a central controller (like Kubernetes or Durable Functions).
- **Blue/Green Deployment**: Two identical prod environments; test idle Green, then switch Service/Ingress traffic from Blue to Green for zero-downtime release.
- **Domain Events & API Versioning**: Domain events decouple microservices asynchronously; API versioning (`/v1`, headers) preserves backward compatibility.
- **Backup Strategy**: Use **Azure Backup for AKS** or **Velero** to back up cluster manifests + persistent volumes to **Azure Blob Storage** (Microsoft manages control-plane `etcd`), and regularly test DR restores.

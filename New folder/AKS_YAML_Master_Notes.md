# Azure Kubernetes Service (AKS) – YAML master notes

Reworked from the supplied Kubernetes notes, with Azure integrations and additional production patterns. Examples use Linux AKS, namespace `prod`, an application named `web`, and port 8080 unless otherwise stated. Names, IPs, domains, identity IDs and registry names are illustrative. Run examples selectively: alternatives are not a single installation bundle. Create the namespace and baseline workload/service first, then apply only the patterns required. Azure resources and add-ons must exist before their Kubernetes objects are applied. YAML is not a substitute for provisioning an AKS cluster, Azure identities or networking through Azure CLI, Portal, Bicep or Terraform.

## 1. AKS preparation (Azure configuration, not Kubernetes YAML)

```bash
az aks get-credentials -g rg-aks-prod -n aks-prod
kubectl get nodes -L kubernetes.azure.com/agentpool,topology.kubernetes.io/zone
kubectl get storageclass
kubectl get ingressclass
kubectl api-resources
```

For a new cluster, consider private API access, Entra integration and authorization mode, CNI (Azure CNI Overlay with Cilium for Linux is one option), service/pod CIDRs, node pools, zone availability, outbound type, ACR, monitoring, OIDC issuer, workload identity and CSI drivers. Choose nonoverlapping address ranges. For ACR image pulls, the kubelet identity needs registry access (AcrPull for non-ABAC registries, Container Registry Repository Reader for ABAC-enabled registries); `az aks update -g rg-aks-prod -n aks-prod --attach-acr acrprod` is for non-ABAC registries. This is different from the identity used by application code.

## 2. Namespace – 02-namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

## 3. Deployment – 03-deployment.yaml

Selector must match pod template labels. A Deployment creates ReplicaSets and Pods. Resource requests drive scheduling and CPU HPA calculations. Readiness controls traffic, liveness restarts a failing container, startup protects slow startup. The example image is public for convenience; replace it with your approved ACR image in production.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28-alpine
          ports:
            - name: http
              containerPort: 8080
          resources:
            requests:
              cpu: 200m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
          startupProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 10
```

## 4. Node affinity – 04-node-affinity.yaml

In AKS, use the built-in `kubernetes.azure.com/agentpool` node label to target a node pool, e.g. `userpool`. Create the pool in AKS first. Required is hard; preferred is weighted soft preference. The custom `environment=prod` label is optional for this example; configure it on the pool via Azure, not on individual ephemeral VMs. This Deployment is independent of `web`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-affinity
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: node-affinity
  template:
    metadata:
      labels:
        app: node-affinity
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: kubernetes.azure.com/agentpool
                    operator: In
                    values: [userpool]
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 50
              preference:
                matchExpressions:
                  - key: environment
                    operator: In
                    values: [prod]
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28-alpine
          ports:
            - containerPort: 8080
```

Simpler alternative: `spec.template.spec.nodeSelector: {kubernetes.azure.com/agentpool: userpool}`. Both nodeSelector and required nodeAffinity must be met if both are set. IgnoredDuringExecution means changing a node label does not automatically evict an existing pod.

## 5. Pod affinity – 05-pod-affinity.yaml

Schedule Redis near a `web` pod on the same node. Apply baseline `web` first. Use the zone topology key instead to colocate at zone level.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cache
  namespace: prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cache
  template:
    metadata:
      labels:
        app: cache
    spec:
      affinity:
        podAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: web
              topologyKey: kubernetes.io/hostname
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
```

## 6. Pod anti-affinity – 06-pod-anti-affinity.yaml

Replace baseline deployment only if this placement behavior is desired. Hard anti-affinity against the same app means one replica per eligible node; three replicas require at least three eligible nodes. For soft anti-affinity, move the term under `preferredDuringSchedulingIgnoredDuringExecution` with `weight: 100` and `podAffinityTerm:`. To avoid another app, change the selector to that app. Multiple app values use `matchExpressions` with `operator: In`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-web
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: spread-web
  template:
    metadata:
      labels:
        app: spread-web
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: spread-web
              topologyKey: kubernetes.io/hostname
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28-alpine
```

## 7. Taints and tolerations – 07-tolerations.yaml

Configure taints on the AKS node pool (e.g. add a pool with `--node-taints workload=batch:NoSchedule` and name `batchpool`). `kubectl taint node NODE workload=batch:NoSchedule` is useful for a lab, not durable pool configuration. Toleration permits, nodeSelector/affinity attracts. NoSchedule prevents new incompatible pods, PreferNoSchedule is soft, NoExecute can evict incompatible existing pods; `tolerationSeconds` applies to NoExecute.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-worker
  namespace: prod
spec:
  replicas: 2
  selector:
    matchLabels:
      app: batch-worker
  template:
    metadata:
      labels:
        app: batch-worker
    spec:
      nodeSelector:
        kubernetes.azure.com/agentpool: batchpool
      tolerations:
        - key: workload
          operator: Equal
          value: batch
          effect: NoSchedule
      containers:
        - name: worker
          image: busybox:1.37
          command: ["sh", "-c", "sleep 3600"]
```

## 8. Topology spread constraints – 08-topology-spread.yaml

Distribute replicas across AZs and nodes; configure AKS node pools spanning zones first. `maxSkew` is the permitted imbalance. `DoNotSchedule` is hard; `ScheduleAnyway` is soft. `minDomains: 3` may be used with `DoNotSchedule` if three zones are a strict requirement, but may leave pods Pending. This is a separate Deployment example.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zone-web
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: zone-web
  template:
    metadata:
      labels:
        app: zone-web
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: zone-web
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: zone-web
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.28-alpine
```

## 9. Pod Disruption Budget – 09-pdb.yaml

PDB protects against voluntary disruptions using the eviction API (e.g. node drain during AKS upgrade), not node crashes or direct pod deletion. Does not govern Deployment rolling updates. Use either minAvailable or maxUnavailable, not both. With 3 healthy replicas and minAvailable 2, one may be evicted. A too-strict PDB can block an upgrade or autoscaler scale-down.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
  namespace: prod
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

## 10. HPA – 10-hpa.yaml

Updated from autoscaling/v1 to autoscaling/v2 for multiple metrics and behavior. CPU 60% is relative to the CPU request, not the limit. AKS Metrics Server provides resource metrics; external metrics require a compatible adapter/KEDA. Keep replica ownership with HPA; avoid GitOps repeatedly resetting replicas. HPA scales pods; AKS cluster autoscaler scales nodes separately (pool min/max in Azure). Verify `kubectl top pods -n prod`.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
```

## 11. ClusterIP service / service discovery – 11-clusterip.yaml

Internal clients use `web.prod.svc.cluster.local:80` (default cluster domain). Service port 80 maps to named pod port http (8080). CoreDNS resolves the Service. The selector locates pods, and EndpointSlices expose ready endpoints. No Azure Load Balancer is provisioned for ClusterIP.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: prod
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
```

## 12. NodePort – 12-nodeport.yaml

Node IP:30080 routes to the selected pods if network and security rules allow it. Do not expose the node directly for ordinary production HTTP ingress. Default NodePort range 30000–32767.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
  namespace: prod
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
      nodePort: 30080
```

## 13. Public Azure Load Balancer – 13-public-lb.yaml

The AKS cloud controller programs Azure Standard Load Balancer frontend/rules/probes and public IP. Precreate a Standard public IP named `pip-web-prod` in `rg-network-prod`, grant the AKS control-plane identity necessary permissions there (commonly Network Contributor at the appropriate scope), or remove both annotations to let AKS allocate an IP. Azure Load Balancer is L4 and does not terminate TLS. For TLS either the application or a gateway must terminate it.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-public
  namespace: prod
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-resource-group: rg-network-prod
    service.beta.kubernetes.io/azure-pip-name: pip-web-prod
    service.beta.kubernetes.io/azure-load-balancer-tcp-idle-timeout: "15"
spec:
  type: LoadBalancer
  externalTrafficPolicy: Cluster
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
```

Optional annotations (choose based on probe behavior and network architecture): `service.beta.kubernetes.io/azure-load-balancer-ipv4: "<IP>"`, `service.beta.kubernetes.io/azure-load-balancer-health-probe-request-path: "/healthz"` (only affects applicable HTTP/S probes; ensure endpoint returns success), `service.beta.kubernetes.io/azure-pip-tags: "environment=prod,app=web"` (public IP tags, not generic LB tags). Local externalTrafficPolicy can preserve the client IP but may distribute unevenly across nodes. Cluster allows forwarding to other nodes. `loadBalancerSourceRanges` restricts permitted source CIDRs where supported.

## 14. Internal Azure Load Balancer – 14-internal-lb.yaml

Private frontend IP; accessible from networks with routing and permission to reach it. Subnet must exist in the AKS VNet; address must be unused and valid in that subnet. Grant AKS identity the required network rights. Remove fixed IP/subnet annotations to let AKS allocate an IP in the default subnet.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-internal
  namespace: prod
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "true"
    service.beta.kubernetes.io/azure-load-balancer-internal-subnet: snet-aks-ilb
    service.beta.kubernetes.io/azure-load-balancer-ipv4: "10.10.3.10"
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
      protocol: TCP
```

## 15. Ingress – Application Gateway Ingress Controller (AGIC) – 15-agic-ingress.yaml

Application Gateway is L7 and can terminate HTTPS, perform path/host routing and WAF inspection. Install AGIC and configure Application Gateway first, plus appropriate network reachability (including the supported CNI topology), identity permissions and DNS. The certificate `web-prod-cert` must already be configured in Application Gateway, optionally via Key Vault. The gateway's managed identity needs permission to access the Key Vault certificate secret if using Key Vault. AGIC reads Ingress and programs gateway; gateway typically routes directly to pod IPs, not through ClusterIP on the wire. Do not combine appgw-ssl-certificate with spec.tls in this example; spec.tls takes precedence. Use AGIC for existing architecture; evaluate Application Gateway for Containers or Gateway API for new designs.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-agic
  namespace: prod
  annotations:
    kubernetes.io/ingress.class: azure/application-gateway
    appgw.ingress.kubernetes.io/appgw-ssl-certificate: web-prod-cert
    appgw.ingress.kubernetes.io/ssl-redirect: "true"
    appgw.ingress.kubernetes.io/backend-protocol: "http"
    appgw.ingress.kubernetes.io/health-probe-path: /
    appgw.ingress.kubernetes.io/request-timeout: "30"
    appgw.ingress.kubernetes.io/connection-draining: "true"
    appgw.ingress.kubernetes.io/connection-draining-timeout: "60"
spec:
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

Additional AGIC annotation: `appgw.ingress.kubernetes.io/use-private-ip: "true"` requires a configured private gateway frontend. For path routing add another path and service. For end-to-end TLS use backend protocol HTTPS plus an HTTPS-enabled backend, appropriate trust and probe configuration.

## 16. Ingress – existing AKS application routing NGINX – 16-nginx-ingress.yaml

Existing NGINX deployments only; AKS recommends migration to Gateway API or Application Gateway for Containers for new long-term architecture. Verify class with `kubectl get ingressclass`. Create TLS secret with `kubectl -n prod create secret tls web-tls --cert=tls.crt --key=tls.key` and point DNS at the ingress frontend. This is an alternative to AGIC, not a companion requirement.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-nginx
  namespace: prod
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: 20m
spec:
  ingressClassName: webapprouting.kubernetes.azure.com
  tls:
    - hosts: [web.example.com]
      secretName: web-tls
  rules:
    - host: web.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

## 17. Gateway API – 17-gateway-api.yaml

Modern alternative to Ingress. Enable the AKS application routing Gateway API implementation and verify `kubectl get gatewayclass` shows `approuting-istio`. GatewayClass = controller, Gateway = listeners/frontend, HTTPRoute = host/path/backend. This example terminates HTTPS using the same namespace's `web-tls` secret (create first). Use DNS pointing to the gateway address. Add HTTP listener + redirect HTTPRoute separately if needed. Application Gateway for Containers uses a different controller/class and its own Azure provisioning; do not swap class names blindly.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gateway
  namespace: prod
spec:
  gatewayClassName: approuting-istio
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: web.example.com
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: web-tls
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
  namespace: prod
spec:
  parentRefs:
    - name: web-gateway
      sectionName: https
  hostnames: [web.example.com]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web
          port: 80
```

## 18. NetworkPolicy – default deny – 18-network-default-deny.yaml

AKS must have a NetworkPolicy-capable dataplane, such as Azure CNI powered by Cilium. This policy isolates all pods in prod in both directions. Apply only after allowing required traffic. NetworkPolicies are additive; ingress and egress must both allow traffic if both source and destination are isolated. These are pod-level L3/L4 policies, not NSGs, Azure Firewall or Azure RBAC. Policies do not automatically block all node/host traffic. Standard Kubernetes policies do not support FQDN rules; use supported Cilium features or an appropriate egress architecture if required.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

## 19. NetworkPolicy – DNS and frontend to backend – 19-network-allow.yaml

Allow DNS queries from prod to CoreDNS and allow frontend pods (label `app: frontend` in prod) to reach `web` on pod port 8080. CoreDNS commonly has `k8s-app: kube-dns`; verify in your cluster. The DNS rule may need adaptation for NodeLocal DNSCache or a different DNS configuration. Ingress from an external gateway, Key Vault egress, telemetry and other required flows are deliberately not included; allow them separately before exposing or running the application. For AGIC, traffic may originate from the Application Gateway subnet, not a pod selector; use appropriate source CIDRs with your network implementation and validate actual source IP. Applying default deny without all necessary exceptions breaks traffic.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-allow-frontend
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-egress-web
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - protocol: TCP
          port: 8080
```

## 20. Azure Disk – custom StorageClass + PVC + Pod – 20-azure-disk.yaml

EBS replacement. CSI provisioner is `disk.csi.azure.com`. Built-in classes include `managed-csi` and `managed-csi-premium`; verify actual SKU and reclaim policy (multi-zone modern AKS may default to ZRS). This custom class explicitly uses Premium_LRS and WaitForFirstConsumer to provision in a suitable zone. Retain keeps underlying storage after PVC deletion; manually manage the retained disk. RWO means read-write by a single node, not necessarily only one pod; use a StatefulSet for one disk per replica. This example mounts a separate PVC from the web Deployment.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-disk-premium-retain
provisioner: disk.csi.azure.com
parameters:
  skuName: Premium_LRS
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-disk
  namespace: prod
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: azure-disk-premium-retain
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: disk-demo
  namespace: prod
spec:
  containers:
    - name: demo
      image: busybox:1.37
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: app-disk
```

## 21. Existing Azure Disk – static PV and PVC – 21-static-disk.yaml

Precreate a 10GiB or larger Azure managed disk (compatible zone/region), replace the resource ID, and grant the AKS identity appropriate disk permissions if outside node RG. Do not apply as-is. Use matching storage class, volume name and access mode. Retain prevents automatic disk deletion.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: existing-disk-pv
spec:
  capacity:
    storage: 10Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  csi:
    driver: disk.csi.azure.com
    volumeHandle: /subscriptions/REPLACE/resourceGroups/rg-storage/providers/Microsoft.Compute/disks/disk-prod
    fsType: ext4
  claimRef:
    namespace: prod
    name: existing-disk-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: existing-disk-pvc
  namespace: prod
spec:
  storageClassName: ""
  volumeName: existing-disk-pv
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
```

## 22. Azure Files shared volume – 22-azure-files.yaml

EFS-like shared filesystem. Built-in `azurefile-csi` uses Azure Files CSI; supports ReadWriteMany. SMB/NFS and storage authentication differ by configured class. Check storage account firewall/private endpoint, private DNS, connectivity (SMB TCP 445), CSI permissions and share access. Mount shared volume from multiple replicas where application semantics permit it.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-files
  namespace: prod
spec:
  accessModes: [ReadWriteMany]
  storageClassName: azurefile-csi
  resources:
    requests:
      storage: 20Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: files-demo
  namespace: prod
spec:
  containers:
    - name: demo
      image: busybox:1.37
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: shared
          mountPath: /share
  volumes:
    - name: shared
      persistentVolumeClaim:
        claimName: shared-files
```

## 23. StatefulSet + headless Service – 23-statefulset.yaml

Stable identity (`redis-0`, `redis-1`, `redis-2`), stable DNS and a unique Azure disk per replica through volumeClaimTemplates. This is a storage/scheduling demonstration: three Redis replicas here are independent servers, NOT a configured Redis replication cluster. Configure replication/authentication/backup or use a managed database for production. PVC lifecycle differs from pod lifecycle; verify retention and reclaim settings before deletion.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-headless
  namespace: prod
spec:
  clusterIP: None
  selector:
    app: redis-stateful
  ports:
    - name: redis
      port: 6379
      targetPort: redis
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
  namespace: prod
spec:
  serviceName: redis-headless
  replicas: 3
  selector:
    matchLabels:
      app: redis-stateful
  template:
    metadata:
      labels:
        app: redis-stateful
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          args: ["--appendonly", "yes"]
          ports:
            - name: redis
              containerPort: 6379
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        storageClassName: managed-csi
        resources:
          requests:
            storage: 10Gi
```

DNS: `redis-0.redis-headless.prod.svc.cluster.local` (assuming default cluster domain). For MySQL, use an application-specific StatefulSet/operator or Azure Database for MySQL and private DNS; do not expose a database using NodePort as in the old notes.

## 24. DaemonSet – 24-daemonset.yaml

One pod on each eligible Linux node (subject to taints, selectors and resources). Typical use: node-level telemetry, log collection, CNI. This simple placeholder does not actually collect logs. For production monitoring prefer Azure Monitor managed add-ons or an approved agent, not a duplicate daemon.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent-demo
  namespace: prod
spec:
  selector:
    matchLabels:
      app: node-agent-demo
  template:
    metadata:
      labels:
        app: node-agent-demo
    spec:
      nodeSelector:
        kubernetes.io/os: linux
      containers:
        - name: agent
          image: busybox:1.37
          command: ["sh", "-c", "sleep 3600"]
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              cpu: 100m
              memory: 64Mi
```

## 25. Job and CronJob – 25-job-cronjob.yaml

Job runs to completion; CronJob creates Jobs on a schedule. Use idempotent application logic because a schedule may be missed or duplicated. `concurrencyPolicy: Forbid` prevents overlapping Jobs from this CronJob. Schedule uses UTC explicitly here. Replace echo with real application tasks and appropriate credentials.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: maintenance-once
  namespace: prod
spec:
  backoffLimit: 2
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: task
          image: busybox:1.37
          command: ["sh", "-c", "echo maintenance complete"]
---
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-maintenance
  namespace: prod
spec:
  schedule: "0 2 * * *"
  timeZone: Etc/UTC
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: task
              image: busybox:1.37
              command: ["sh", "-c", "echo nightly task complete"]
```

## 26. ConfigMap + Secret + lifecycle / initContainers – 26-config-secret-lifecycle.yaml

Replaces removed PodPreset with explicit references in pod templates. `envFrom` injects ConfigMap/Secret values; volume mounts expose files. ConfigMap/Secret environment variables do not update in running containers automatically. Secrets are not encryption merely because data is base64; use Key Vault where appropriate. Do not commit actual passwords. This example uses a placeholder Secret and a separate pod, with a shared emptyDir to illustrate init and lifecycle. Hooks and probes serve distinct purposes; preStop is inside termination grace period.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: prod
data:
  APP_ENV: production
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secret-demo
  namespace: prod
type: Opaque
stringData:
  DB_PASSWORD: REPLACE_FOR_LAB_ONLY
---
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo
  namespace: prod
spec:
  terminationGracePeriodSeconds: 30
  initContainers:
    - name: init
      image: busybox:1.37
      command: ["sh", "-c", "echo ready > /work/ready"]
      volumeMounts:
        - name: work
          mountPath: /work
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret-demo
              key: DB_PASSWORD
      volumeMounts:
        - name: work
          mountPath: /work
      readinessProbe:
        exec:
          command: ["test", "-f", "/work/ready"]
        periodSeconds: 5
      lifecycle:
        postStart:
          exec:
            command: ["sh", "-c", "echo started >> /work/events"]
        preStop:
          exec:
            command: ["sh", "-c", "echo stopping >> /work/events; sleep 5"]
  volumes:
    - name: work
      emptyDir: {}
```

For a shared configuration across Deployments, use Helm values, Kustomize patches, a common ConfigMap or an approved mutating webhook. PodPreset is no longer an available Kubernetes API. Azure Policy admission may audit/deny configured requirements; it is not automatically a generic PodPreset replacement.

## 27. LimitRange and ResourceQuota – 27-quota.yaml

LimitRange = defaults and constraints for individual containers. ResourceQuota = aggregate namespace limits and object counts. Use an isolated namespace `quota-demo` so these demonstration limits do not unexpectedly break other examples. Namespace must exist first. Set quota with realistic capacity and surge allowance for deployments.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: quota-demo
---
apiVersion: v1
kind: LimitRange
metadata:
  name: container-limits
  namespace: quota-demo
spec:
  limits:
    - type: Container
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: namespace-quota
  namespace: quota-demo
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "30"
    configmaps: "10"
    secrets: "10"
    persistentvolumeclaims: "4"
    requests.storage: 100Gi
    services: "10"
    services.loadbalancers: "2"
```

## 28. Kubernetes RBAC – 28-rbac.yaml

Role specifies what actions; RoleBinding specifies who; namespace specifies where. ClusterRole can be referenced by RoleBinding for namespaced privileges or ClusterRoleBinding for cluster-wide privileges. AKS human authentication should use Entra ID rather than extracting cluster CA keys. If Azure RBAC for Kubernetes authorization is enabled, assign appropriate Azure Kubernetes Service RBAC Reader/Writer/Admin roles to Entra users/groups at cluster or namespace scope as appropriate. Kubernetes RBAC remains useful for service accounts; the below example uses a service account. Azure Kubernetes Service Cluster User Role allows retrieving user credentials, not automatically access to every Kubernetes resource.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: deployment-reader
  namespace: prod
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deployment-reader
  namespace: prod
rules:
  - apiGroups: [apps]
    resources: [deployments]
    verbs: [get, list, watch]
  - apiGroups: [""]
    resources: [pods, pods/log]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: deployment-reader
  namespace: prod
subjects:
  - kind: ServiceAccount
    name: deployment-reader
    namespace: prod
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: deployment-reader
```

For native Kubernetes RBAC with an Entra-integrated cluster, use a Group subject with the Entra group object ID (verify group claims), not the user's display name. Prefer least privilege, not a permanent cluster-admin binding. `kubectl auth can-i list deployments -n prod --as=system:serviceaccount:prod:deployment-reader` requires impersonation permission to run.

## 29. Microsoft Entra Workload Identity – 29-workload-identity.yaml

Azure equivalent to application IAM role federation. Azure side: enable OIDC issuer + workload identity, create UAMI, add federated identity credential trusting AKS issuer and exact subject, assign target resource role. Kubernetes side: annotate ServiceAccount with UAMI client ID, label Pod template `azure.workload.identity/use: "true"`, and reference SA. The identity ID used in annotations is client ID, not object/principal ID. Role assignment uses principal ID. The app needs an Azure SDK compatible with workload identity; this nginx example only demonstrates token injection, not a call to Azure.

```bash
RG=rg-aks-prod
AKS=aks-prod
az aks update -g "$RG" -n "$AKS" --enable-oidc-issuer --enable-workload-identity
az identity create -g "$RG" -n id-web-prod
ISSUER=$(az aks show -g "$RG" -n "$AKS" --query oidcIssuerProfile.issuerUrl -o tsv)
CLIENT_ID=$(az identity show -g "$RG" -n id-web-prod --query clientId -o tsv)
PRINCIPAL_ID=$(az identity show -g "$RG" -n id-web-prod --query principalId -o tsv)
az identity federated-credential create -g "$RG" --identity-name id-web-prod --name fic-web --issuer "$ISSUER" --subject system:serviceaccount:prod:web-sa --audiences api://AzureADTokenExchange
# Example: vault already exists and uses Azure RBAC permissions
KV_ID=$(az keyvault show -g "$RG" -n kv-web-prod --query id -o tsv)
az role assignment create --assignee-object-id "$PRINCIPAL_ID" --assignee-principal-type ServicePrincipal --role "Key Vault Secrets User" --scope "$KV_ID"
```

Replace the placeholder in YAML with `$CLIENT_ID` before applying. For Storage, assign Storage Blob Data Reader/Contributor at storage/container scope instead, as needed. Azure permissions are independent of Kubernetes RoleBinding. A private endpoint still requires DNS/network connectivity.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web-sa
  namespace: prod
  annotations:
    azure.workload.identity/client-id: REPLACE_WITH_UAMI_CLIENT_ID
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: identity-demo
  namespace: prod
spec:
  replicas: 1
  selector:
    matchLabels:
      app: identity-demo
  template:
    metadata:
      labels:
        app: identity-demo
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: web-sa
      containers:
        - name: app
          image: nginxinc/nginx-unprivileged:1.28-alpine
          env:
            - name: KEY_VAULT_URL
              value: https://kv-web-prod.vault.azure.net/
```

## 30. Azure Key Vault Secrets Store CSI – 30-keyvault-csi.yaml

Install/enable the AKS `azure-keyvault-secrets-provider` add-on. Use workload identity and service account from section 29, with appropriate RBAC and federated credential. Precreate secret `db-password` in Key Vault. Replace client and tenant ID placeholders. When using a private Key Vault, ensure AKS can resolve `privatelink.vaultcore.azure.net` via the appropriate DNS configuration and reach the private endpoint. SecretProviderClass is namespaced. CSI mounts data as files; secretObjects optionally syncs to a Kubernetes Secret only after a pod mounts the CSI volume. Avoid sync if files suffice. Enable autorotation if required; applications must reload changed files, while env vars need restart. This example uses a separate Pod. Do not print mounted secrets to logs.

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: web-keyvault
  namespace: prod
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    clientID: REPLACE_WITH_UAMI_CLIENT_ID
    keyvaultName: kv-web-prod
    tenantId: REPLACE_WITH_TENANT_ID
    objects: |
      array:
        - |
          objectName: db-password
          objectType: secret
          objectVersion: ""
---
apiVersion: v1
kind: Pod
metadata:
  name: keyvault-demo
  namespace: prod
  labels:
    azure.workload.identity/use: "true"
spec:
  serviceAccountName: web-sa
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: secrets-store
          mountPath: /mnt/secrets-store
          readOnly: true
  volumes:
    - name: secrets-store
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: web-keyvault
```

Secret file path: `/mnt/secrets-store/db-password`. Optional sync (under SecretProviderClass `spec`, alongside `parameters`):

```yaml
secretObjects:
  - secretName: web-db-secret
    type: Opaque
    data:
      - objectName: db-password
        key: password
```

## 31. Pod security – 31-security-context.yaml

Use least privilege, non-root, RuntimeDefault seccomp, drop Linux capabilities, no privilege escalation, and disable automatic default API token mounting where not required. Read-only root filesystem can be added with writable mounts for all app-required paths. This standalone pod uses busybox. Pod Security Admission namespace labels (enforce/audit/warn restricted) affect all pods in a namespace; audit existing workloads first. Azure Policy add-on can audit/deny according to assigned policy definitions and exemptions.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-demo
  namespace: prod
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: busybox:1.37
      command: ["sh", "-c", "sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: [ALL]
```

## 32. KEDA event-driven autoscaling – 32-keda.yaml

AKS KEDA add-on / compatible installation required. Alternative to standalone HPA on same target (KEDA creates an HPA). Example Azure Service Bus queue scaling using Workload Identity. Create queue `orders` in namespace `sb-prod`, role Azure Service Bus Data Receiver for scaler identity scoped appropriately, and configure federation for the KEDA operator's service account according to installed add-on version. This identity is separate from worker identity; worker still needs its own authentication and message handling code. Deployment `orders-worker` must exist and use actual consumer application. Replace client ID. This is a template, not standalone end-to-end consumer.

```yaml
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: sb-auth
  namespace: prod
spec:
  podIdentity:
    provider: azure-workload
    identityId: REPLACE_WITH_SCALER_UAMI_CLIENT_ID
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: orders-scaler
  namespace: prod
spec:
  scaleTargetRef:
    name: orders-worker
  minReplicaCount: 0
  maxReplicaCount: 10
  pollingInterval: 30
  cooldownPeriod: 300
  triggers:
    - type: azure-servicebus
      metadata:
        namespace: sb-prod
        queueName: orders
        messageCount: "5"
      authenticationRef:
        name: sb-auth
```

## 33. AKS Istio service mesh add-on – 33-istio.yaml

Enable AKS Istio service mesh and its external ingress gateway; inject sidecars using the actual installed revision (inspect `kubectl get pods -n aks-istio-system`; namespace label `istio.io/rev=asm-X-Y` must match). Restart existing workloads after labeling. Do not confuse full Istio add-on with application routing Gateway API's lightweight controller. For managed Istio ingress, selector uses `istio: aks-istio-ingressgateway-external` or `aks-istio-ingressgateway-internal`, not the upstream default. Example routes HTTP to web, and enforces mTLS for inbound mesh workload connections. Configure TLS on the external listener separately for production. PeerAuthentication is server-side requirement; DestinationRule configures client-side TLS for upstream traffic. Sidecars on clients and backends are required for STRICT mTLS; nonmesh clients need an appropriate gateway. Apply only after validating sidecar injection; strict policy can disrupt other nonmesh workloads in prod. CRD versions below require the installed add-on to serve `v1` (check api-resources).

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: web-mesh-gateway
  namespace: prod
spec:
  selector:
    istio: aks-istio-ingressgateway-external
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts: [web.example.com]

---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: web-mesh-route
  namespace: prod
spec:
  hosts: [web.example.com]
  gateways: [web-mesh-gateway]
  http:
    - match:
        - uri:
            prefix: /orders
      route:
        - destination:
            host: orders.prod.svc.cluster.local
            port:
              number: 80

    - match:
        - uri:
            prefix: /payment
      route:
        - destination:
            host: payment.prod.svc.cluster.local
            port:
              number: 80

    - match:
        - uri:
            prefix: /
      route:
        - destination:
            host: web.prod.svc.cluster.local
            port:
              number: 80

---
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: prod
spec:
  mtls:
    mode: STRICT

---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: web-mtls
  namespace: prod
spec:
  host: web.prod.svc.cluster.local
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL

---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: orders-mtls
  namespace: prod
spec:
  host: orders.prod.svc.cluster.local
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL

---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payment-mtls
  namespace: prod
spec:
  host: payment.prod.svc.cluster.local
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
```

## 34. AKS etcd, backup and Kubernetes Dashboard (no application YAML)

The old notes use kops S3 state/etcd manager and a legacy dashboard with long-lived admin tokens. Do not use those on AKS. Microsoft operates the managed control plane including etcd; customers do not directly manage etcd backups or extract its CA private keys. Azure Backup for AKS can protect supported Kubernetes resources and persistent volumes using its backup extension, Backup vault, storage account, backup policy and permissions; verify supported storage types, regions, exclusions and restore requirements. Maintain application-native database backups as required. Keep declarative objects in Git and test recovery. For cluster visibility use AKS Kubernetes resources in Azure Portal (requires API connectivity and authorization), `kubectl`, or approved tooling with least privilege. Use `az aks get-credentials` and kubelogin for Entra authentication where required, rather than permanent dashboard cluster-admin credentials.

## 35. Additional production objects – PriorityClass – 35-priority-class.yaml

Priority affects scheduling order and may cause preemption. This example explicitly avoids preempting other pods. Set `spec.template.spec.priorityClassName: app-high` in a Deployment when appropriate. Do not use reserved system priority classes for ordinary apps.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: app-high
value: 100000
preemptionPolicy: Never
globalDefault: false
description: High-priority application without preemption
```

## 36. End-to-end troubleshooting / interview memory sheet

| Object | What to remember | Azure configuration / dependency |
|---|---|---|
| Deployment | Replicas + selector + template + image + probes + resources | ACR/kubelet identity, node capacity |
| Node affinity | Label + operator + required/preferred | AKS agent pool / zone |
| Toleration | Key + value + effect | Node pool taint |
| Pod affinity | Pod label + topology | Eligible nodes / zones |
| Topology spread | Skew + topology + selector + policy | Multi-zone pools |
| PDB | Selector + minAvailable OR maxUnavailable | AKS drain / upgrade |
| HPA | Target + min/max + metric | Metrics Server; autoscaler for nodes |
| ClusterIP | Selector + port + targetPort | CoreDNS + CNI |
| LoadBalancer | Selector + ports + Azure annotations | Standard LB + PIP/subnet + identity |
| Ingress | Class + host + path + service + TLS | AGIC / installed controller |
| Gateway API | Class + listener + route + backend + TLS | Managed Gateway API controller |
| NetworkPolicy | Pod selector + direction + peers + ports | Cilium / policy engine |
| StorageClass | Provisioner + parameters + binding + reclaim | Azure CSI driver |
| PVC | Class + access mode + size | Azure Disk/Files |
| StatefulSet | Headless service + identity + volume claims | Azure Disk / Files |
| ServiceAccount | Namespace + identity annotation | UAMI + OIDC + federation |
| Role / RoleBinding | What + who + where | Kubernetes authorization / Entra |
| SecretProviderClass | Provider + vault + objects + identity | Key Vault CSI + Azure RBAC + DNS |
| DaemonSet | Selector + pod template | Eligible nodes |
| Job / CronJob | Template + restart policy + schedule | Node capacity / app identity |
| ResourceQuota | Namespace totals | Capacity planning |
| LimitRange | Per-container defaults / constraints | Admission |
| Istio | Gateway + VirtualService + PeerAuth + DestinationRule | AKS mesh add-on + revision |
| KEDA | Target + trigger + auth + min/max | KEDA + Azure event source |

```bash
# Scheduling / quotas
kubectl get pods -n prod -o wide
kubectl describe pod POD -n prod
kubectl get events -n prod --sort-by=.metadata.creationTimestamp
kubectl get nodes -L kubernetes.azure.com/agentpool,topology.kubernetes.io/zone
kubectl get pdb,hpa -n prod
kubectl top pods -n prod
# Networking / services / ingress
kubectl get svc,ingress,networkpolicy -n prod
kubectl get endpointslices -n prod -l kubernetes.io/service-name=web
kubectl get gateway,httproute -n prod   # only with Gateway API installed
kubectl describe svc web-internal -n prod
# Storage / identity
kubectl get storageclass,pv
kubectl get pvc,sa -n prod
kubectl get secretproviderclass -n prod   # only with CSI add-on
kubectl describe pod keyvault-demo -n prod
# Validate each manifest after replacing placeholders and provisioning prerequisites
kubectl apply --dry-run=server -f FILE.yaml
```

Azure troubleshooting: inspect AKS Activity Log, node resource group load balancer/PIP/backend pools, subnet NSGs/UDRs, Application Gateway backend health, Azure role assignments, workload identity federated credential (issuer/subject/audience), private endpoint DNS, and Azure Monitor. A successful IAM assignment does not guarantee network access.

## Sources / verification

The provided source notes were the basis of sections 4–7, 10, 13–15, 20–21, 26–28, 33–34. New examples expand the original. Official references for Azure-specific choices:

- [Standard Azure Load Balancer for AKS](https://learn.microsoft.com/azure/aks/configure-load-balancer-standard)
- [Internal Load Balancer](https://learn.microsoft.com/azure/aks/internal-lb)
- [AGIC annotations](https://learn.microsoft.com/azure/application-gateway/ingress-controller-annotations)
- [AKS ingress networking](https://learn.microsoft.com/azure/aks/concepts-network-ingress)
- [Gateway API migration](https://learn.microsoft.com/azure/aks/app-routing-nginx-to-gateway-api-migration)
- [AKS network policy best practices](https://learn.microsoft.com/azure/aks/network-policy-best-practices)
- [Azure Disk CSI](https://learn.microsoft.com/azure/aks/azure-disk-volume)
- [Azure Files CSI](https://learn.microsoft.com/azure/aks/azure-files-volume)
- [Workload Identity](https://learn.microsoft.com/azure/aks/workload-identity-overview)
- [Key Vault CSI identities](https://learn.microsoft.com/azure/aks/csi-secrets-store-identity-access)
- [Istio ingress on AKS](https://learn.microsoft.com/azure/aks/istio-deploy-ingress)
- [Kubernetes resource view](https://learn.microsoft.com/azure/aks/kubernetes-portal)
- [KEDA Service Bus scaler](https://keda.sh/docs/latest/scalers/azure-service-bus/)
- [Kubernetes API reference](https://kubernetes.io/docs/reference/kubernetes-api/)

These are study/lab templates, not a validated production rollout. Server-side validation and deployment depend on cluster version, enabled controllers, real Azure configuration and the chosen architecture. Do not apply every file together, especially default-deny, mesh STRICT, competing ingress controllers, HPA/KEDA on the same target, or persistent-storage examples that incur costs.

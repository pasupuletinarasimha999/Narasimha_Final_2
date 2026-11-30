# Project 1 – DevOps, Observability, Build & Testing Reference

Crisp overview of the stack, tools, and starter commands/configs listed for Project 1.

---

## 1. Infrastructure as Code & Security Scanning

- **Terraform / Bicep / Kubernetes / Helm / Ansible**: Provision Azure infrastructure, configure hosts, and package K8s workloads.
- **Terrascan**: Static code analyzer for IaC (Terraform, K8s, Helm, Dockerfile) to catch policy/security violations before deploy.

```bash
# Scan Terraform or Kubernetes manifests
terrascan scan -t azure -d ./terraform
terrascan scan -t k8s -d ./k8s-manifests
```

---

## 2. Observability Stack (Metrics, Logs, Traces, Alerts)

| Pillar | Tools | Purpose |
| :--- | :--- | :--- |
| **Metrics** | Prometheus + Micrometer + Grafana | Scrape time-series metrics, query with PromQL, visualize dashboards |
| **Logs** | ELK Stack (Elasticsearch, Logstash, Kibana) / Grafana Loki / BigQuery | Centralize, parse, and query application & cluster logs |
| **Tracing** | OpenTelemetry + Jaeger | Instrument distributed requests and trace latency across microservices |
| **Alerting** | Alertmanager + PagerDuty | Route firing alerts to on-call responders |

### Essential PromQL Expressions

```promql
# HTTP 5xx error rate (%) over 5m
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m])) * 100

# 95th percentile latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# CPU usage per pod
sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod)
```

---

## 3. Autoscaling & Failover Automation

- **Pod Scaling**: Kubernetes `HorizontalPodAutoscaler` (HPA) or **KEDA** (event-driven scaling).
- **Node Scaling**: **AKS Node Autoprovisioning (Karpenter)** or Cluster Autoscaler.
- **Failover**: Azure Front Door / Traffic Manager health checks + failover routing, Azure SQL Failover Groups, and active-active multi-region AKS via Argo CD.

```yaml
# HPA example
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

## 4. Load Testing & Chaos Engineering

- **Load Testing**: **k6** (JS scripts, CI-friendly) or **Apache JMeter** (GUI/CLI).
- **Chaos Testing**: **Chaos Toolkit** or **Gremlin** to inject pod kills, latency, and CPU stress to verify resilience.

```javascript
// k6 load test (script.js) -> run: k6 run script.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = { vus: 50, duration: '1m' };

export default function () {
  const res = http.get('https://api.example.com/health');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

```yaml
# Chaos Toolkit experiment snippet -> run: chaos run experiment.yaml
title: Pod termination resilience
steady-state-hypothesis:
  title: App responds 200
  probes:
    - name: check-health
      type: probe
      tolerance: 200
      provider: { type: http, url: "https://api.example.com/health" }
method:
  - type: action
    name: terminate-pod
    provider: { type: python, module: chaosk8s.pod.actions, func: terminate_pods, arguments: { label_selector: "app=web", ns: "prod" } }
```

---

## 5. Build Systems, Testing Frameworks & SCA

| Tool | Ecosystem | What It Does & Key Command |
| :--- | :--- | :--- |
| **Make / Makefile** | Language-agnostic (C/C++/DevOps) | Rule-based build automation (`make build`) |
| **CMake** | C / C++ | Cross-platform build generator producing Makefiles/Ninja (`cmake -B build && cmake --build build`) |
| **cmocka** | C | Lightweight unit-testing framework with mock object support |
| **Maven** | Java | Dependency management & build lifecycle (`mvn clean package`) |
| **MSBuild** | .NET / C# | Microsoft build engine for `.sln` / `.csproj` (`msbuild MyApp.sln /p:Configuration=Release`) |
| **npm** | Node.js / JS | Package manager & script runner (`npm ci && npm run build`) |
| **SCA** | Security (All) | Software Composition Analysis to detect vulnerable open-source deps (e.g., **Trivy**, **Snyk**, **OWASP Dependency-Check**) |

```bash
# SCA scan example with Trivy
trivy fs --scanners vuln .
```

---

## 6. Multi-Region AKS Deployment with Argo CD

1. Provision AKS clusters in two regions (e.g., `eastus`, `westus2`) via Terraform or Bicep.
2. Install Argo CD on the management cluster and register both AKS clusters (`argocd cluster add`).
3. Use an **Argo CD `ApplicationSet`** (cluster or list generator) to deploy identical Helm/Kustomize workloads with `automated.prune` and `selfHeal`.
4. Place **Azure Front Door** or **Azure Traffic Manager** (failover/latency routing with health probes) in front of both regional Application Gateway / Ingress endpoints.

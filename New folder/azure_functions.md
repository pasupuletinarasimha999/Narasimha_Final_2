# Azure Functions Automation Reference

Serverless Python (`azure-functions` v2 + `azure-identity`) automation patterns for AKS scaling, configuration drift detection, Key Vault secret rotation, and CLI deployment.

---

## 1. Auto-Scaling an AKS User Node Pool via Azure Monitor

Timer-triggered Azure Function checking AKS CPU utilization and scaling a user node pool via Managed Identity.

- **Required RBAC Role**: `Azure Kubernetes Service Contributor Role` on the AKS cluster + `Monitoring Reader`.

```python
import datetime
import os
import azure.functions as func
from azure.identity import DefaultAzureCredential
from azure.mgmt.containerservice import ContainerServiceClient
from azure.mgmt.monitor import MonitorManagementClient

app = func.FunctionApp()
credential = DefaultAzureCredential()

SUB_ID = os.environ["AZURE_SUBSCRIPTION_ID"]
RG_NAME = os.environ["AKS_RESOURCE_GROUP"]
CLUSTER_NAME = os.environ["AKS_CLUSTER_NAME"]
NODEPOOL_NAME = os.environ.get("AKS_NODEPOOL", "userpool")
CPU_THRESHOLD = float(os.environ.get("CPU_THRESHOLD", "70"))
MIN_NODES = int(os.environ.get("MIN_NODES", "1"))
MAX_NODES = int(os.environ.get("MAX_NODES", "10"))


def get_avg_cpu(resource_uri: str) -> float:
    monitor = MonitorManagementClient(credential, SUB_ID)
    end = datetime.datetime.now(datetime.timezone.utc)
    start = end - datetime.timedelta(minutes=5)
    metrics = monitor.metrics.list(
        resource_uri,
        timespan=f"{start.isoformat()}/{end.isoformat()}",
        interval="PT5M",
        metricnames="node_cpu_usage_percentage",
        aggregation="Average",
    )
    for item in metrics.value:
        for ts in item.timeseries:
            for data in ts.data:
                if data.average is not None:
                    return data.average
    return 0.0


@app.timer_trigger(schedule="0 */5 * * * *", arg_name="timer")
def autoscale_aks_nodes(timer: func.TimerRequest):
    aks = ContainerServiceClient(credential, SUB_ID)
    cluster_uri = f"/subscriptions/{SUB_ID}/resourceGroups/{RG_NAME}/providers/Microsoft.ContainerService/managedClusters/{CLUSTER_NAME}"
    cpu = get_avg_cpu(cluster_uri)

    pool = aks.agent_pools.get(RG_NAME, CLUSTER_NAME, NODEPOOL_NAME)
    current = pool.count

    if cpu > CPU_THRESHOLD and current < MAX_NODES:
        pool.count = current + 1
        aks.agent_pools.begin_create_or_update(RG_NAME, CLUSTER_NAME, NODEPOOL_NAME, pool)
    elif cpu < CPU_THRESHOLD and current > MIN_NODES:
        pool.count = current - 1
        aks.agent_pools.begin_create_or_update(RG_NAME, CLUSTER_NAME, NODEPOOL_NAME, pool)
```

---

## 2. AKS Configuration Drift Detection & Webhook/Event Grid Alerting

Compares live AKS cluster configuration against a baseline JSON stored in **Azure Blob Storage** and posts diffs to an alerting webhook (Teams/Slack/Logic App).

- **Required RBAC Roles**: `Storage Blob Data Reader` + `Reader` on the AKS cluster.

```python
import difflib
import json
import os
import requests
import azure.functions as func
from azure.identity import DefaultAzureCredential
from azure.mgmt.containerservice import ContainerServiceClient
from azure.storage.blob import BlobServiceClient

app = func.FunctionApp()
credential = DefaultAzureCredential()


@app.timer_trigger(schedule="0 0 * * * *", arg_name="timer")
def detect_aks_drift(timer: func.TimerRequest):
    blob_svc = BlobServiceClient(account_url=os.environ["STORAGE_BLOB_URL"], credential=credential)
    blob = blob_svc.get_blob_client(container="baselines", blob="aks-baseline.json")
    baseline = json.loads(blob.download_blob().readall().decode("utf-8"))

    aks = ContainerServiceClient(credential, os.environ["AZURE_SUBSCRIPTION_ID"])
    current = aks.managed_clusters.get(os.environ["AKS_RESOURCE_GROUP"], os.environ["AKS_CLUSTER_NAME"]).as_dict()

    b_str = json.dumps(baseline, sort_keys=True, indent=2, default=str)
    c_str = json.dumps(current, sort_keys=True, indent=2, default=str)
    diff = list(difflib.unified_diff(b_str.splitlines(), c_str.splitlines(), lineterm=""))

    if diff:
        requests.post(
            os.environ["ALERT_WEBHOOK_URL"],
            json={"text": "AKS configuration drift detected:\n" + "\n".join(diff[:40])},
            timeout=10,
        )
```

---

## 3. Rotating Secrets in Azure Key Vault & Kubernetes

Creates a new secret version in **Azure Key Vault** and syncs it to a Kubernetes `Secret` (or let the **Azure Key Vault CSI Driver** handle auto-rotation in AKS natively).

- **Required RBAC Role**: `Key Vault Secrets Officer` on the Key Vault.

```python
import base64
import os
import secrets
import azure.functions as func
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient
from kubernetes import client, config

app = func.FunctionApp()
credential = DefaultAzureCredential()


@app.timer_trigger(schedule="0 0 0 * * 0", arg_name="timer")  # Weekly
def rotate_kv_secret(timer: func.TimerRequest):
    kv_client = SecretClient(vault_url=os.environ["KEY_VAULT_URL"], credential=credential)
    new_password = secrets.token_urlsafe(24)
    kv_client.set_secret("db-password", new_password)

    config.load_kube_config()  # or load AKS cluster credentials via azure-mgmt-containerservice
    v1 = client.CoreV1Api()
    k8s_secret = v1.read_namespaced_secret("app-db-secret", "prod")
    k8s_secret.data["password"] = base64.b64encode(new_password.encode()).decode()
    v1.replace_namespaced_secret("app-db-secret", "prod", k8s_secret)
```

---

## 4. Azure Functions CLI (`func` & `az`)

```bash
# Local project setup & run
func init my-func-app --python -m V2
cd my-func-app
func new --name http_health --template "HTTP trigger"
func start

# Deploy to Azure Function App & stream logs
func azure functionapp publish my-func-app
az functionapp log tail --name my-func-app --resource-group my-rg

# Enable System-Assigned Managed Identity
az functionapp identity assign --name my-func-app --resource-group my-rg
```

### Best Practices

- Use **Managed Identity** + `DefaultAzureCredential()` instead of connection strings or client secrets.
- Initialize SDK clients at module scope so warm Function instances reuse connections.
- Store configuration in **App Settings** / Key Vault references (`@Microsoft.KeyVault(SecretUri=...)`).
- Enable **Application Insights** for distributed tracing, failures, and execution metrics.

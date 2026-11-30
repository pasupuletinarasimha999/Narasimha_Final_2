# AWS Lambda Automation Reference

Serverless Python (`boto3`) Lambda patterns for EKS scaling, configuration drift detection, secret rotation, and CLI deployment.

---

## 1. Auto-Scaling EKS Node Group (ASG) via CloudWatch

Scales an EKS Auto Scaling Group up or down based on 5-minute average CPU utilization.

```python
import datetime
import json
import os
import boto3

autoscaling = boto3.client("autoscaling")
cloudwatch = boto3.client("cloudwatch")

EKS_CLUSTER_NAME = os.environ.get("EKS_CLUSTER_NAME", "your-eks-cluster-name")
ASG_NAME = os.environ.get("ASG_NAME", "your-auto-scaling-group-name")
CPU_THRESHOLD = int(os.environ.get("CPU_THRESHOLD", "70"))
MIN_NODES = int(os.environ.get("MIN_NODES", "1"))
MAX_NODES = int(os.environ.get("MAX_NODES", "10"))


def get_cpu_utilization():
    end_time = datetime.datetime.now(datetime.timezone.utc)
    start_time = end_time - datetime.timedelta(minutes=5)
    resp = cloudwatch.get_metric_statistics(
        Namespace="AWS/EKS",
        MetricName="CPUUtilization",
        Dimensions=[{"Name": "ClusterName", "Value": EKS_CLUSTER_NAME}],
        StartTime=start_time,
        EndTime=end_time,
        Period=300,
        Statistics=["Average"],
    )
    return resp["Datapoints"][0]["Average"] if resp["Datapoints"] else 0


def lambda_handler(event, context):
    cpu = get_cpu_utilization()
    asg = autoscaling.describe_auto_scaling_groups(AutoScalingGroupNames=[ASG_NAME])
    current = asg["AutoScalingGroups"][0]["DesiredCapacity"]

    if cpu > CPU_THRESHOLD and current < MAX_NODES:
        autoscaling.update_auto_scaling_group(AutoScalingGroupName=ASG_NAME, DesiredCapacity=current + 1)
    elif cpu < CPU_THRESHOLD and current > MIN_NODES:
        autoscaling.update_auto_scaling_group(AutoScalingGroupName=ASG_NAME, DesiredCapacity=current - 1)

    return {"statusCode": 200, "body": json.dumps({"cpu": cpu, "previous_capacity": current})}
```

---

## 2. EKS Configuration Drift Detection & SNS Alerting

Compares live `eks.describe_cluster` state against a baseline JSON stored in S3 and publishes diffs to SNS.

- **IAM Permissions**: `eks:DescribeCluster`, `s3:GetObject`, `sns:Publish`.
- **Trigger**: EventBridge scheduled rule (e.g., `rate(1 hour)`).

```python
import difflib
import json
import boto3

s3 = boto3.client("s3")
eks = boto3.client("eks")
sns = boto3.client("sns")

BUCKET_NAME = "your-bucket"
BASELINE_KEY = "eks-baseline.json"
SNS_TOPIC_ARN = "arn:aws:sns:us-east-1:123456789012:eks-drift-alerts"


def lambda_handler(event, context):
    cluster_name = event["cluster_name"]

    baseline_obj = s3.get_object(Bucket=BUCKET_NAME, Key=BASELINE_KEY)
    baseline = json.loads(baseline_obj["Body"].read().decode("utf-8"))
    current = eks.describe_cluster(name=cluster_name)["cluster"]

    baseline_str = json.dumps(baseline, sort_keys=True, indent=4, default=str)
    current_str = json.dumps(current, sort_keys=True, indent=4, default=str)
    diff = list(difflib.unified_diff(baseline_str.splitlines(), current_str.splitlines(), lineterm=""))

    if diff:
        sns.publish(
            TopicArn=SNS_TOPIC_ARN,
            Subject=f"EKS Configuration Drift Alert: {cluster_name}",
            Message="Configuration drift detected:\n\n" + "\n".join(diff),
        )

    return {"statusCode": 200, "body": json.dumps({"drift_detected": bool(diff)})}
```

---

## 3. Rotating Secrets in AWS Secrets Manager & Kubernetes

Updates a secret in AWS Secrets Manager and syncs it to a Kubernetes `Secret` on a schedule.

### Required IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:PutSecretValue",
        "eks:DescribeCluster"
      ],
      "Resource": "*"
    }
  ]
}
```

### Lambda Handler

```python
import base64
import json
import secrets
import boto3
from kubernetes import client, config

sm = boto3.client("secretsmanager")


def lambda_handler(event, context):
    secret_name = "your-secret-name"
    namespace = "your-namespace"
    k8s_secret_name = "your-k8s-secret-name"

    current = json.loads(sm.get_secret_value(SecretId=secret_name)["SecretString"])
    new_secret = {
        "username": current["username"],
        "password": secrets.token_urlsafe(24),
    }

    sm.put_secret_value(SecretId=secret_name, SecretString=json.dumps(new_secret))

    config.load_kube_config()  # or generate EKS bearer token dynamically in production
    v1 = client.CoreV1Api()
    k8s_secret = v1.read_namespaced_secret(k8s_secret_name, namespace)
    k8s_secret.data["password"] = base64.b64encode(new_secret["password"].encode()).decode()
    v1.replace_namespaced_secret(k8s_secret_name, namespace, k8s_secret)

    return {"statusCode": 200, "body": json.dumps("Secret rotated successfully")}
```

---

## 4. Packaging Layers, CLI Commands & EventBridge Schedules

### Create a Lambda Layer (e.g., `kubernetes` package)

```bash
mkdir -p layer/python
pip install kubernetes -t layer/python
cd layer && zip -r ../k8s-layer.zip python

aws lambda publish-layer-version \
  --layer-name k8s-client-layer \
  --zip-file fileb://k8s-layer.zip \
  --compatible-runtimes python3.12
```

### Deploy, Invoke & Schedule with AWS CLI

```bash
# Package and update function code
zip function.zip lambda_function.py
aws lambda update-function-code --function-name my-fn --zip-file fileb://function.zip

# Test invoke & view response
aws lambda invoke --function-name my-fn --payload '{"cluster_name":"prod-eks"}' out.json && cat out.json

# Tail CloudWatch logs
aws logs tail /aws/lambda/my-fn --follow

# Schedule via EventBridge (hourly)
aws events put-rule --name hourly-eks-drift --schedule-expression "rate(1 hour)"
```

### Best Practices

- Store config in **Environment Variables** (not hardcoded constants) and secrets in **Secrets Manager / SSM**.
- Set appropriate **Timeout** (max 15 min), **Memory** (128 MB–10 GB; CPU scales with memory), and a **Dead-Letter Queue (SQS/SNS)** for failed async invocations.
- Initialize `boto3` clients **outside** `lambda_handler` so warm invocations reuse TCP connections.

# AWS Advanced Services, IAM/STS, SCPs & Pipelines Reference

Crisp guide to Lambda, Direct Connect, VPC Endpoints, CloudFormation, CDK, Storage/S3, Bitbucket, CodeBuild/CodeDeploy, SQS+Lambda, STS, and AWS Organizations SCPs.

---

## 1. AWS Lambda Limits & Configuration

- **Limits**: Memory `128 MB`–`10 GB`, max timeout `15 min`, default concurrency `1,000` simultaneous executions per region.
- **Integrations**: API Gateway, S3, SQS, SNS, DynamoDB, CloudFront (Lambda@Edge), Kinesis, CloudWatch, CloudTrail, SES.
- **VPC & Layers**: Attach a VPC + private subnets + Security Group to reach private RDS/EKS; package shared dependencies into **Lambda Layers**.
- **Handler**: `<file_name>.<function_name>` (e.g., `index.lambda_handler`).

---

## 2. Networking: Direct Connect, Transit Gateway & VPC Endpoints

### AWS Direct Connect & Direct Connect Gateway

Dedicated private network link from on-premises to AWS:
1. Request **Direct Connect Connection** (location + port speed) -> download **LOA-CFA** for your carrier.
2. Configure on-prem router for **BGP**.
3. Create **Private/Public Virtual Interface (VIF)** with VLAN ID & BGP ASN.
4. For multi-region VPC access, create a **Direct Connect Gateway** and associate it with your VIFs and Virtual Private Gateways (VGW) / Transit Gateways.

### Transit Gateway (TGW)

Hub connecting multiple VPCs, VPNs, and Direct Connect Gateways via **Attachments** and **Transit Gateway Route Tables**.

### VPC Endpoints (PrivateLink)

Route traffic to AWS services privately over the AWS backbone instead of the public internet:
- **Gateway Endpoints**: Free; supports **S3** and **DynamoDB** (route table prefix list).
- **Interface Endpoints (PrivateLink)**: ENI with private IP; supports most AWS services & custom **Endpoint Services** (NLB/GWLB).
- **Gateway Load Balancer Endpoints**: For inline security appliances.

```bash
# Access S3 via PrivateLink Interface Endpoint DNS
aws s3 ls --endpoint-url https://bucket.vpce-123456.s3.ap-south-1.vpce.amazonaws.com --region ap-south-1
```

---

## 3. CloudFormation & AWS CDK

### CloudFormation Template & CLI

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Create S3 buckets

Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-unique-bucket-name-01
```

```bash
aws cloudformation deploy --template-file template.yaml --stack-name my-s3-stack
```

### AWS CDK Lifecycle & CLI

**Lifecycle**: `Construct -> Prepare -> Validate -> Synthesize -> Deploy`

```bash
cdk init app --language python
cdk synth
cdk diff
cdk deploy
cdk destroy
```

---

## 4. Storage Types & S3 Storage Classes

- **DAS** (Direct Attached, e.g., local NVMe/USB), **NAS** (File over LAN: **EFS** for Linux NFS, **FSx** for Windows SMB), **SAN** (Block over network: **EBS**), **Object** (**S3**).

| S3 Storage Class | Availability Zones | Min Duration | Best For |
| :--- | :---: | :---: | :--- |
| **Standard** | ≥ 3 | None | Frequently accessed hot data |
| **Intelligent-Tiering** | ≥ 3 | 30 days (monitoring) | Unknown or changing access patterns |
| **Standard-IA** | ≥ 3 | 30 days | Infrequent access, fast retrieval |
| **One Zone-IA** | 1 | 30 days | Re-creatable infrequent data |
| **Glacier Flexible / Instant** | ≥ 3 | 90 days | Archival with minutes-to-hours restore |
| **Glacier Deep Archive** | ≥ 3 | 180 days | Long-term compliance archives (12h restore) |

> **Resource-based policies** in AWS exist on: S3 buckets, SQS queues, SNS topics, VPC Endpoints, KMS keys, and IAM trust policies.

---

## 5. CI/CD: Bitbucket Pipelines, CodeBuild (`buildspec.yml`) & CodeDeploy (`appspec.yml`)

### Bitbucket `bitbucket-pipelines.yml`

```yaml
image: node:20

definitions:
  steps:
    - step: &build-test
        name: Build and Test
        caches: [node]
        script:
          - npm ci && npm test
    - step: &lint
        name: Lint
        script:
          - npm run lint

pipelines:
  default:
    - parallel:
        - step: *build-test
        - step: *lint
  branches:
    master:
      - step: *build-test
  tags:
    'release-*':
      - step: *build-test
  custom:
    deploy-mailer:
      - step:
          name: Build and push Mailer
          services: [docker]
          script:
            - bash ./ci-scripts/docker-release.sh mailer
```

### CodeBuild `buildspec.yml`

```yaml
version: 0.2

env:
  variables:
    PHASE: "build"

phases:
  install:
    runtime-versions:
      nodejs: 20
  pre_build:
    commands:
      - npm ci
  build:
    commands:
      - npm test
  post_build:
    commands:
      - echo "Build complete"

artifacts:
  type: zip
  files:
    - dist/**/*
    - appspec.yml
  discard-paths: no
```

### CodeDeploy `appspec.yml` (EC2/On-Premises Lifecycle)

Hook order: `ApplicationStop -> DownloadBundle -> BeforeInstall -> Install -> AfterInstall -> ApplicationStart -> ValidateService` (plus `BeforeBlockTraffic -> BlockTraffic -> AfterBlockTraffic -> BeforeAllowTraffic -> AllowTraffic -> AfterAllowTraffic` for Blue/Green LB shifts).

```yaml
version: 0.0
os: linux
files:
  - source: /index.html
    destination: /var/www/html
hooks:
  ApplicationStop:
    - location: scripts/stop_server.sh
      timeout: 300
      runas: root
  BeforeInstall:
    - location: scripts/install_dependencies.sh
      timeout: 300
      runas: root
  AfterInstall:
    - location: scripts/after_install.sh
      timeout: 300
      runas: root
  ApplicationStart:
    - location: scripts/start_server.sh
      timeout: 300
      runas: root
  ValidateService:
    - location: scripts/validate_server.sh
      timeout: 300
```

---

## 6. Integrating Amazon SQS with AWS Lambda

1. Create an **SQS Queue** (Standard or FIFO).
2. Create a **Lambda Function** with an execution role allowing `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:GetQueueAttributes`.
3. Add the **SQS Trigger** on the Lambda function and set **Batch size** (e.g., `10`).

```python
import json


def lambda_handler(event, context):
    for record in event["Records"]:
        print(f"Received message: {record['body']}")
    return {"statusCode": 200, "body": json.dumps("Messages processed")}
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:us-east-1:123456789012:YourQueueName"
    }
  ]
}
```

---

## 7. IAM Roles, Trust Policies & AWS STS Federation

### Trust Policies

- **`sts:AssumeRole`** (Cross-account / Role switching):
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": { "AWS": "arn:aws:iam::123456789012:role/TrustedRole" },
        "Action": "sts:AssumeRole"
      }
    ]
  }
  ```
- **`sts:AssumeRoleWithSAML`** (Enterprise AD / Okta / IdP):
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": { "Federated": "arn:aws:iam::123456789012:saml-provider/MySAMLProvider" },
        "Action": "sts:AssumeRoleWithSAML",
        "Condition": { "StringEquals": { "SAML:aud": "https://signin.aws.amazon.com/saml" } }
      }
    ]
  }
  ```
- **`sts:AssumeRoleWithWebIdentity`** (OIDC / Cognito / GitHub Actions / EKS IRSA):
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": { "Federated": "cognito-identity.amazonaws.com" },
        "Action": "sts:AssumeRoleWithWebIdentity",
        "Condition": {
          "StringEquals": {
            "cognito-identity.amazonaws.com:aud": "us-east-1:EXAMPLE-POOL-ID"
          }
        }
      }
    ]
  }
  ```

### Boto3 STS & CLI Examples

```python
import boto3

sts = boto3.client("sts")

# 1. Cross-account / IAM role assumption
creds = sts.assume_role(
    RoleArn="arn:aws:iam::123456789012:role/MyAssumeRole",
    RoleSessionName="MySession",
)["Credentials"]

# 2. SAML federation
# creds = sts.assume_role_with_saml(RoleArn=..., PrincipalArn=..., SAMLAssertion=...)["Credentials"]

# 3. Web Identity / OIDC
# creds = sts.assume_role_with_web_identity(RoleArn=..., RoleSessionName=..., WebIdentityToken=...)["Credentials"]

# 4. Temporary scoped federation token (for non-IAM federated users)
# creds = sts.get_federation_token(Name="FederatedUser", Policy=..., DurationSeconds=3600)["Credentials"]

session = boto3.Session(
    aws_access_key_id=creds["AccessKeyId"],
    aws_secret_access_key=creds["SecretAccessKey"],
    aws_session_token=creds["SessionToken"],
)
print(session.client("s3").list_buckets())
```

```bash
aws sts get-caller-identity
aws sts assume-role --role-arn arn:aws:iam::123456789012:role/MyRole --role-session-name cli-test
```

---

## 8. AWS Organizations & Service Control Policies (SCPs)

SCPs set maximum permission **guardrails** across Organizational Units (OUs) and member accounts. **SCPs never grant permissions on their own**—they restrict what IAM policies can allow (explicit `Deny` always wins).

### Production OU Guardrail (Deny bucket deletion & require MFA for destructive actions)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["ec2:*", "s3:*"], "Resource": "*" },
    { "Effect": "Deny", "Action": "s3:DeleteBucket", "Resource": "*" },
    {
      "Effect": "Deny",
      "Action": ["ec2:TerminateInstances", "s3:DeleteObject"],
      "Resource": "*",
      "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
    }
  ]
}
```

### Development OU Guardrail (Restrict regions & IAM role edits)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "*", "Resource": "*" },
    { "Effect": "Deny", "Action": ["iam:CreateRole", "iam:DeleteRole"], "Resource": "*" },
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["us-east-1", "us-west-2"] }
      }
    }
  ]
}
```

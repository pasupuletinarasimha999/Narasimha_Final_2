# AWS Core Services, Architecture & Operations Notes

Crisp reference covering AWS networking, compute, storage, CI/CD, DR failover, DMS migration, and API Gateway.

---

## 1. Regional Networking & Security Basics

- **Regional Resources**: VPC, Security Groups, NACLs, EBS Snapshots, Subnets (AZ-scoped).
- **Security Group vs NACL**:

| Feature | Security Group (SG) | Network ACL (NACL) |
| :--- | :--- | :--- |
| **Scope** | Instance / ENI level | Subnet level |
| **State** | Stateful (return traffic auto-allowed) | Stateless (explicit inbound + outbound rules) |
| **Rules** | Allow rules only | Allow and Deny rules (evaluated by rule number) |

- **Transit Gateway (TGW)**: Central hub connecting multiple VPCs, VPNs, Direct Connect, and peered accounts using **Attachments** and **Route Table Associations** (configured with an ASN).
- **Resource Access Manager (RAM)**: Share VPC subnets and TGW across AWS accounts within AWS Organizations (**RAM -> Settings -> Enable sharing with AWS Organizations -> Shared by me -> Create resource share**).
- **AWS Network Firewall**: Deployed into dedicated firewall subnets (one per AZ) using **Firewall Policies** and stateful/stateless 5-tuple rule groups (e.g., deny HTTP, allow HTTPS) with deletion protection.

---

## 2. Compute, Load Balancing, Storage & Databases

| Service | Key Configuration Points |
| :--- | :--- |
| **ECS** | Cluster (EC2 or Fargate), **Task Definition** (network mode: `awsvpc`/`bridge`/`host`, CPU/memory, container ports, health checks, IAM Task Role), Service/Task placement |
| **ELB (ALB/NLB)** | Internet-facing or internal, VPC + subnets (≥2 AZs), Security Group, Listener rules -> **Target Groups** (Instances, IP, Lambda) with health checks |
| **Auto Scaling (ASG)** | **Launch Template** (AMI, instance type, SG, key pair) + ASG (subnets, target group, min/desired/max, target tracking policies, SNS alerts) |
| **EBS** | Block storage (GP3/IO2/Magnetic); size can only increase; snapshots are regional and can be copied cross-region, encrypted, or shared |
| **RDS** | DB engine, instance class, provisioned/GP3 storage, **Multi-AZ** for HA, automated backups (up to 35 days), maintenance window, KMS encryption |
| **Elastic Beanstalk** | Managed app platform (Docker, Java, Node, Python, Go, .NET); deployment policies: All-at-once, Rolling, Rolling with additional batch, Immutable |
| **S3** | Versioning, Lifecycle rules, Static website hosting, Bucket policies & ACLs, CORS, Cross-Region Replication (requires versioning on source & dest) |

---

## 3. Security, Monitoring, Messaging & Config

- **KMS**: Customer Managed Keys (CMK) — symmetric or asymmetric, single-region or multi-region, key admins + IAM/cross-account key policy.
- **GuardDuty**: Threat detection analyzing CloudTrail, VPC Flow Logs, DNS logs, S3, and EKS audit logs; triggers EventBridge -> Lambda for automated remediation.
- **Systems Manager Parameter Store**:
  - **Standard**: Up to 10,000 parameters, 4 KB max each (free).
  - **Advanced**: >10,000 parameters, 8 KB max each (supports parameter policies/TTL).
- **CloudWatch**: Metric Alarms (EC2, ELB, EBS, ASG, Billing) + cross-account/intra-account log sharing via cross-account IAM roles.
- **SNS & SQS**:
  - **SNS Standard**: Pub/sub to SQS, Lambda, HTTP, Email, SMS.
  - **SNS FIFO**: Topic name ends with `.fifo`; delivers only to **SQS FIFO** queues (strict ordering, 300 publishes/sec default).
  - **SQS**: Message retention 1–14 days, visibility timeout up to 12 hours, multi-AZ encrypted storage.

---

## 4. AWS CI/CD Trio (CodeBuild, CodeDeploy, CodePipeline)

- **CodeBuild**: Compiles/tests via `buildspec.yml` using managed or custom Docker images, Service Role, VPC config, S3 artifacts, and CloudWatch logs.
- **CodeDeploy**: Application (EC2/ECS/Lambda) + Deployment Group (IAM Role, **In-place** or **Blue/Green**, `AllAtOnce`/`HalfAtATime`/`OneAtATime`, ALB/ELB, SNS triggers, CloudWatch rollback alarms) using `appspec.yml`.
- **CodePipeline**: Orchestrates Source (GitHub, CodeCommit, S3, ECR) -> Build (CodeBuild/Jenkins) -> Deploy (CodeDeploy, ECS, CloudFormation, S3, Beanstalk) with an S3 Artifact Store and KMS key.

---

## 5. Disaster Recovery (DR) Failover Architecture

1. **Primary Site**: Multi-AZ VPC, EC2/EKS compute, RDS Multi-AZ, strict SGs & IAM roles.
2. **DR Site (Secondary Region)**: Secondary VPC across AZs, **RDS Read Replica / Aurora Global Database**, **S3 Cross-Region Replication** / AWS DataSync, linked via VPC Peering or Transit Gateway.
3. **Automated Failover**:
   - **Intra-region DB**: RDS Multi-AZ promotes standby automatically.
   - **Compute**: ALB/NLB health checks route away from unhealthy targets.
   - **Cross-region DNS**: **Route 53 Health Checks + Failover Routing Policy** shift traffic from Primary to DR automatically.

---

## 6. Database Migration Using AWS DMS

1. **IAM Roles**: Create `dms-vpc-role` and `dms-cloudwatch-logs-role`.
2. **Replication Instance**: **DMS -> Replication instances -> Create** (choose instance class, VPC, Multi-AZ).
3. **Endpoints**: Create & test **Source Endpoint** (on-prem/EC2 DB) and **Target Endpoint** (RDS/Aurora).
4. **Migration Task**: **Database migration tasks -> Create task** -> pick migration type (**Full load**, **CDC** ongoing replication, or **Full load + CDC**) and table mappings -> **Start**.
5. **Monitor**: Track table stats in DMS console and CloudWatch Logs.

---

## 7. API Gateway & Service Mesh Request Flow

- **API Gateway** handles external ingress (TLS, auth, throttling, routing to Lambda/EKS/HTTP).
- **Service Mesh (e.g., Istio)** handles east-west pod-to-pod traffic inside EKS (mTLS, retries, circuit breaking, telemetry).

### Request Lifecycle

`DNS Resolution -> TCP/TLS Handshake -> API Gateway (REST/HTTP) -> Backend/Microservice -> Response`

### OpenAPI / Swagger Route Integration Example

```json
{
  "swagger": "2.0",
  "info": { "title": "Example API", "version": "1.0" },
  "paths": {
    "/example": {
      "get": {
        "x-amazon-apigateway-integration": {
          "uri": "http://example-service.example.com",
          "httpMethod": "GET",
          "type": "http_proxy"
        }
      }
    }
  }
}
```

---

## 8. Essential AWS CLI Quick Commands

```bash
aws sts get-caller-identity
aws ec2 describe-vpcs --query "Vpcs[].{Id:VpcId,Cidr:CidrBlock}" --output table
aws s3 ls s3://my-bucket --recursive
aws rds describe-db-instances --query "DBInstances[].{ID:DBInstanceIdentifier,Status:DBInstanceStatus}"
aws dms describe-replication-tasks --query "ReplicationTasks[].{Id:ReplicationTaskIdentifier,Status:Status}"
```

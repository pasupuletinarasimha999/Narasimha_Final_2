# Tool Versions Snapshot & Version Check Commands

Recorded baseline tool versions from project notes (verify current releases before upgrading production clusters).

| Tool | Recorded Version | Check Installed Version |
| :--- | :--- | :--- |
| **Amazon EKS** | `1.29` | `aws eks describe-cluster --name <cluster> --query "cluster.version"` |
| **Terraform** | `1.9.2` | `terraform version` |
| **Helm** | `3.15.1` | `helm version --short` |
| **Jenkins (LTS)** | `2.414.1` | `java -jar jenkins-cli.jar -s <url> version` |
| **Maven** | `3.9.8` | `mvn -v` |
| **Ansible** | `2.15.3` | `ansible --version` |

---

## Checking Latest Supported / Available Versions

```bash
# List supported EKS Kubernetes versions
aws eks describe-cluster-versions --query "clusterVersions[].clusterVersion"

# Pin Terraform version in configuration
# terraform { required_version = "~> 1.9.0" }

# Pin Ansible / Python packages
pip install "ansible-core==2.15.3"
```

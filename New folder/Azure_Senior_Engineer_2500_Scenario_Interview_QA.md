# Azure Senior / Lead Engineer — Scenario-Based Interview Handbook

**Experience level:** 10+ years | **25 topics | 500 scenario cases | 2,500 questions with answers**

Prepared for senior Azure infrastructure, networking, platform, security and DevOps interviews. Each section has 20 realistic scenarios, with five distinct interview follow-up questions per scenario (100 Q&A per topic). Scenarios are hypothetical; the answers are concise model answers, not reports of actual production incidents.

## How to use this handbook

In a senior interview, first state the likely failure domain or architectural trade-off; then describe evidence you would collect from the actual runtime, the smallest safe corrective action, longer-term prevention, and positive/negative validation. Do not treat a likely cause as confirmed until the evidence supports it. For production changes, use approved change windows, rollback criteria, and monitoring.

For deeper study, use the Microsoft Learn references in each chapter. SKU, region, cloud, quota, API version and product-specific support can vary. Selected core behaviors were checked against Microsoft documentation, but the scenarios were not individually lab-tested. Use the docs and a sandbox to verify exact commands and current limits before production use.

## Table of contents

| # | Topic | Scenarios | Questions |
|---:|---|---:|---:|
| 01 | [Service principal](#01-service-principal) | 20 | 100 |
| 02 | [Managed identity](#02-managed-identity) | 20 | 100 |
| 03 | [Custom role](#03-custom-role) | 20 | 100 |
| 04 | [Federated identity](#04-federated-identity) | 20 | 100 |
| 05 | [Key Vault](#05-key-vault) | 20 | 100 |
| 06 | [Storage](#06-storage) | 20 | 100 |
| 07 | [Private endpoint](#07-private-endpoint) | 20 | 100 |
| 08 | [Service endpoint](#08-service-endpoint) | 20 | 100 |
| 09 | [Private DNS](#09-private-dns) | 20 | 100 |
| 10 | [App Service](#10-app-service) | 20 | 100 |
| 11 | [ADF](#11-adf) | 20 | 100 |
| 12 | [ABAC](#12-abac) | 20 | 100 |
| 13 | [Azure Policy](#13-azure-policy) | 20 | 100 |
| 14 | [Standard Load Balancer](#14-standard-load-balancer) | 20 | 100 |
| 15 | [Application Gateway](#15-application-gateway) | 20 | 100 |
| 16 | [WAF](#16-waf) | 20 | 100 |
| 17 | [App Service subnet security](#17-app-service-subnet-security) | 20 | 100 |
| 18 | [Front Door](#18-front-door) | 20 | 100 |
| 19 | [Azure DNS Private Resolver](#19-azure-dns-private-resolver) | 20 | 100 |
| 20 | [ExpressRoute](#20-expressroute) | 20 | 100 |
| 21 | [Site-to-Site VPN](#21-site-to-site-vpn) | 20 | 100 |
| 22 | [Azure Firewall](#22-azure-firewall) | 20 | 100 |
| 23 | [Service Bus](#23-service-bus) | 20 | 100 |
| 24 | [Event Grid](#24-event-grid) | 20 | 100 |
| 25 | [Event Hubs](#25-event-hubs) | 20 | 100 |
| | **Total** | **500** | **2,500** |

## 01 Service principal

**Configuration recall:** Application registration · tenant service principal · credential/federation · RBAC scope.

**Microsoft Learn:** [Secure Entra service accounts](https://learn.microsoft.com/en-us/entra/architecture/secure-service-accounts) · [Role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)

20 production-style scenarios · 100 questions and answers.

### 01.01 — Expired secret causes Terraform authentication failure

**Q01.001. What is the most likely failure domain or design limitation?**

**Answer:** Entra rejects client credentials before ARM authorization.

**Q01.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Service principal sign-in logs; credential expiry; AADSTS7000222.

**Q01.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Rotate with overlapping credentials; update protected pipeline reference.

**Q01.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Prefer workload federation; monitor credential expiry.

**Q01.005. What would your production validation criteria be?**

**Answer:** Run token acquisition then terraform plan with new credential; revoke old.

### 01.02 — New secret produces invalid_client

**Q01.006. What would you investigate first, and why?**

**Answer:** Secret identifier was copied instead of secret value or wrong app used.

**Q01.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Check client ID, tenant ID and credential metadata; never print secret.

**Q01.008. What is your proposed recovery action or implementation approach?**

**Answer:** Use the secret value from secure store; replace compromised values.

**Q01.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Automate secret delivery through protected variables.

**Q01.010. What would you test before closing the incident or approving the design?**

**Answer:** Acquire ARM token without exposing it and check tenant.

### 01.03 — Pipeline token works but ARM returns 403

**Q01.011. What is your leading diagnosis or architectural concern?**

**Answer:** Authentication succeeded; principal lacks required action at target scope.

**Q01.012. Which specific evidence would you collect before changing production?**

**Answer:** Activity Log authorization details; token oid/tid; role assignments including inherited.

**Q01.013. What corrective action or design choice would you recommend?**

**Answer:** Grant narrowly scoped role for failing action.

**Q01.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate provisioning, deployment and access-administration identities.

**Q01.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Retry denied operation and confirm unrelated resource remains denied.

### 01.04 — Terraform can deploy but cannot assign RBAC

**Q01.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Contributor does not normally grant roleAssignments/write.

**Q01.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect failed Microsoft.Authorization/roleAssignments/write and current roles.

**Q01.018. How would you restore the intended behavior safely?**

**Answer:** Use separate delegated role-assignment identity with restricted scope/conditions.

**Q01.019. What would you change in the long-term platform design?**

**Answer:** Keep access administration out of routine deployment.

**Q01.020. How would you demonstrate that the change actually worked?**

**Answer:** Create intended assignment and attempt prohibited privileged assignment.

### 01.05 — Cross-tenant deployment fails

**Q01.021. What is the most likely failure domain or design limitation?**

**Answer:** App registration and target tenant service principal are distinct objects.

**Q01.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect target tenant enterprise application and token tid.

**Q01.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Provision consented service principal in target tenant and assign target roles.

**Q01.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Use explicit tenant per environment; limit multitenant consent.

**Q01.025. What would your production validation criteria be?**

**Answer:** Acquire target-tenant token and deploy at approved scope.

### 01.06 — App is deleted but role assignment remains

**Q01.026. What would you investigate first, and why?**

**Answer:** Assignment refers to deleted object ID.

**Q01.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect orphaned principal IDs and Entra audit logs.

**Q01.028. What is your proposed recovery action or implementation approach?**

**Answer:** Recreate principal only if approved; assign new object ID and remove orphan.

**Q01.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Inventory identities and assignments; IaC lifecycle cleanup.

**Q01.030. What would you test before closing the incident or approving the design?**

**Answer:** Verify new oid and removal of stale assignment.

### 01.07 — Client ID used as principal ID in IaC

**Q01.031. What is your leading diagnosis or architectural concern?**

**Answer:** Application ID differs from service principal object ID.

**Q01.032. Which specific evidence would you collect before changing production?**

**Answer:** Compare appId versus id in Entra enterprise apps.

**Q01.033. What corrective action or design choice would you recommend?**

**Answer:** Resolve target tenant SP object ID for role assignment.

**Q01.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use outputs from identity provisioning rather than manually copied IDs.

**Q01.035. What acceptance test would prove the fix or design is effective?**

**Answer:** Read role assignment principalId and verify target app authenticates.

### 01.08 — Fresh role assignment still denied

**Q01.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Authorization propagation or token cache delays.

**Q01.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect role assignment scope/time and acquire fresh token.

**Q01.038. How would you restore the intended behavior safely?**

**Answer:** Allow bounded retries; correct role if action missing.

**Q01.039. What would you change in the long-term platform design?**

**Answer:** Deploy permissions ahead of application rollout.

**Q01.040. How would you demonstrate that the change actually worked?**

**Answer:** Repeat same action with fresh token and record eventual access.

### 01.09 — Shared production SP across all pipelines

**Q01.041. What is the most likely failure domain or design limitation?**

**Answer:** Compromise has excessive blast radius and audit attribution is weak.

**Q01.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Map role assignments, credential consumers and sign-in origins.

**Q01.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Split identities by workload/environment; migrate gradually.

**Q01.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Federation scoped to repository or service connection; least privilege.

**Q01.045. What would your production validation criteria be?**

**Answer:** Confirm dev identity cannot read or deploy prod.

### 01.10 — Certificate authentication stops after rotation

**Q01.046. What would you investigate first, and why?**

**Answer:** Certificate thumbprint/private key mismatch or expiry.

**Q01.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect app keyCredentials and signer certificate chain/validity.

**Q01.048. What is your proposed recovery action or implementation approach?**

**Answer:** Register replacement public certificate; update secure private-key consumer.

**Q01.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use overlap and certificate expiry monitoring.

**Q01.050. What would you test before closing the incident or approving the design?**

**Answer:** Acquire token using new private key then remove old credential.

### 01.11 — ARM token sent to Key Vault

**Q01.051. What is your leading diagnosis or architectural concern?**

**Answer:** Token audience is wrong; data-plane API rejects it.

**Q01.052. Which specific evidence would you collect before changing production?**

**Answer:** Decode aud, tid, exp locally; inspect HTTP response.

**Q01.053. What corrective action or design choice would you recommend?**

**Answer:** Request token for vault.azure.net resource/scope.

**Q01.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use service-specific SDK credential and separate clients.

**Q01.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Call Key Vault with its token and ensure ARM token fails there.

### 01.12 — SP can list storage accounts but cannot read blobs

**Q01.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** ARM Reader/Contributor is not Blob data authorization.

**Q01.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare Actions with DataActions; storage diagnostic logs.

**Q01.058. How would you restore the intended behavior safely?**

**Answer:** Assign Storage Blob Data Reader at required container/account.

**Q01.059. What would you change in the long-term platform design?**

**Answer:** Separate control-plane and data-plane authorization.

**Q01.060. How would you demonstrate that the change actually worked?**

**Answer:** Read allowed blob and verify write or other container denied.

### 01.13 — Conditional Access blocks noninteractive workload

**Q01.061. What is the most likely failure domain or design limitation?**

**Answer:** Workload policy may block risky SP or disallowed location.

**Q01.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** SP sign-in logs Conditional Access result and source IP.

**Q01.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Fix approved execution location or policy scope with security team.

**Q01.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Model workload CA separately from human MFA.

**Q01.065. What would your production validation criteria be?**

**Answer:** Run from allowed environment and verify blocked environment stays blocked.

### 01.14 — App registration permission confused with Azure RBAC

**Q01.066. What would you investigate first, and why?**

**Answer:** Graph API application permissions and ARM RBAC are different.

**Q01.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect app roles/admin consent versus subscription role assignments.

**Q01.068. What is your proposed recovery action or implementation approach?**

**Answer:** Grant minimal permission on the actual target API.

**Q01.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Document separate authorization models.

**Q01.070. What would you test before closing the incident or approving the design?**

**Answer:** Call target API and confirm ungranted API operation fails.

### 01.15 — CI agent logs leak a client secret

**Q01.071. What is your leading diagnosis or architectural concern?**

**Answer:** Credential disclosure may allow any holder to impersonate SP.

**Q01.072. Which specific evidence would you collect before changing production?**

**Answer:** Review sign-in IPs, audit changes and credential usage.

**Q01.073. What corrective action or design choice would you recommend?**

**Answer:** Revoke leaked credential; rotate downstream and investigate actions.

**Q01.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use federated credentials; mask secrets and scan artifacts.

**Q01.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Confirm old credential fails; audit suspicious role/resource modifications.

### 01.16 — Subscription transfer breaks deployment SP

**Q01.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Target directory changed and existing authorization may no longer apply.

**Q01.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Check subscription tenant ID and current enterprise application.

**Q01.078. How would you restore the intended behavior safely?**

**Answer:** Re-establish service principal and role assignments in new tenant.

**Q01.079. What would you change in the long-term platform design?**

**Answer:** Plan directory migration with identity dependency inventory.

**Q01.080. How would you demonstrate that the change actually worked?**

**Answer:** Run read/deploy smoke tests under new tenant only.

### 01.17 — Pipeline has two Azure service connections and wrong one selected

**Q01.081. What is the most likely failure domain or design limitation?**

**Answer:** Wrong identity/subscription context causes unexpected target or denial.

**Q01.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check task service connection, az account show and token claims.

**Q01.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Pin explicit connection and subscription; enforce environment approvals.

**Q01.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Separate connection authorizations and protected templates.

**Q01.085. What would your production validation criteria be?**

**Answer:** Plan shows intended subscription; negative test against other environment.

### 01.18 — Token succeeds after secret deletion for a short period

**Q01.086. What would you investigate first, and why?**

**Answer:** Existing access token may remain valid until expiry or other enforcement.

**Q01.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare token expiry, issuance time and sign-in audit records.

**Q01.088. What is your proposed recovery action or implementation approach?**

**Answer:** Disable principal or remove grants as incident demands; revoke credentials.

**Q01.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Short-lived federation and emergency containment runbook.

**Q01.090. What would you test before closing the incident or approving the design?**

**Answer:** Test new token issuance and subsequent resource access after enforcement.

### 01.19 — Application owner leaves organization

**Q01.091. What is your leading diagnosis or architectural concern?**

**Answer:** App may become operationally orphaned even though SP works.

**Q01.092. Which specific evidence would you collect before changing production?**

**Answer:** Review app/SP owners, credential expiry and dependent services.

**Q01.093. What corrective action or design choice would you recommend?**

**Answer:** Assign approved accountable owners and emergency rotation path.

**Q01.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Govern ownership with periodic inventory and access reviews.

**Q01.095. What acceptance test would prove the fix or design is effective?**

**Answer:** Test owner-controlled credential lifecycle in nonprod.

### 01.20 — Multi-stage deployment needs different privileges

**Q01.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Single identity accumulates unrelated permissions.

**Q01.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Map plan, apply and RBAC operations to action sets.

**Q01.098. How would you restore the intended behavior safely?**

**Answer:** Use separate service connections with approval for privileged stage.

**Q01.099. What would you change in the long-term platform design?**

**Answer:** Segregate duties; avoid Owner as deployment default.

**Q01.100. How would you demonstrate that the change actually worked?**

**Answer:** Verify each stage can perform its task but cannot perform others.

---

## 02 Managed identity

**Configuration recall:** System-assigned or user-assigned identity · attachment · token audience · resource authorization.

**Microsoft Learn:** [Managed identity FAQ](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identities-faq) · [Secure Entra service accounts](https://learn.microsoft.com/en-us/entra/architecture/secure-service-accounts)

20 production-style scenarios · 100 questions and answers.

### 02.01 — App Service identity gets Key Vault 403

**Q02.001. What would you investigate first, and why?**

**Answer:** Identity exists but lacks secret data-plane access or network access.

**Q02.002. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect vault audit caller oid, response inner code and DNS.

**Q02.003. What is your proposed recovery action or implementation approach?**

**Answer:** Grant Key Vault Secrets User under RBAC model; correct private routing.

**Q02.004. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Provision identity and vault permissions before app release.

**Q02.005. What would you test before closing the incident or approving the design?**

**Answer:** Resolve vault privately and read intended secret with MI.

### 02.02 — VM recreated and storage access fails

**Q02.006. What is your leading diagnosis or architectural concern?**

**Answer:** System-assigned identity object ID changed.

**Q02.007. Which specific evidence would you collect before changing production?**

**Answer:** Compare old/new principalId and role assignments.

**Q02.008. What corrective action or design choice would you recommend?**

**Answer:** Grant required data role to new identity; remove stale assignment.

**Q02.009. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use user-assigned identity where stable lifecycle is needed.

**Q02.010. What acceptance test would prove the fix or design is effective?**

**Answer:** Read expected container using VM token and inspect oid.

### 02.03 — App has multiple user-assigned identities

**Q02.011. How would you explain this behavior to the incident bridge or design review?**

**Answer:** SDK may select wrong identity or require explicit selection.

**Q02.012. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect attached client IDs and credential configuration.

**Q02.013. How would you restore the intended behavior safely?**

**Answer:** Specify intended managed identity client ID in SDK.

**Q02.014. What would you change in the long-term platform design?**

**Answer:** Dedicated identity per application boundary; explicit identity selection.

**Q02.015. How would you demonstrate that the change actually worked?**

**Answer:** Decode token oid and test allowed target resource.

### 02.04 — Managed identity works in Azure but not local laptop

**Q02.016. What is the most likely failure domain or design limitation?**

**Answer:** Local environment lacks Azure MI endpoint.

**Q02.017. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect SDK credential chain and developer login context.

**Q02.018. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use developer identity for local testing; MI in deployed app.

**Q02.019. What guardrail would you introduce to avoid the same issue?**

**Answer:** Keep local credentials and production roles separate.

**Q02.020. What would your production validation criteria be?**

**Answer:** Local smoke test under developer; deployed test under MI.

### 02.05 — VM cannot obtain token from IMDS

**Q02.021. What would you investigate first, and why?**

**Answer:** Proxy or guest networking interferes with link-local metadata path.

**Q02.022. What evidence should distinguish this issue from other possible causes?**

**Answer:** Test 169.254.169.254 with Metadata:true and no proxy from VM.

**Q02.023. What is your proposed recovery action or implementation approach?**

**Answer:** Bypass proxy for IMDS and enable identity.

**Q02.024. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Do not route link-local metadata through corporate proxy.

**Q02.025. What would you test before closing the incident or approving the design?**

**Answer:** Acquire token without logging token value; test target API.

### 02.06 — User-assigned MI deletion breaks multiple apps

**Q02.026. What is your leading diagnosis or architectural concern?**

**Answer:** Shared identity lifecycle couples workloads.

**Q02.027. Which specific evidence would you collect before changing production?**

**Answer:** Inventory attachments and dependent role assignments.

**Q02.028. What corrective action or design choice would you recommend?**

**Answer:** Restore service via new approved identity and reassignment.

**Q02.029. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate identities by trust boundary; use deletion protection controls.

**Q02.030. What acceptance test would prove the fix or design is effective?**

**Answer:** Validate every dependent workload and negative access.

### 02.07 — MI has Contributor yet database login fails

**Q02.031. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Database engine uses separate Entra user/database grants.

**Q02.032. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect SQL login error, token audience and database principals.

**Q02.033. How would you restore the intended behavior safely?**

**Answer:** Create contained external user and grant minimum DB permissions.

**Q02.034. What would you change in the long-term platform design?**

**Answer:** Manage DB authorization independently of ARM roles.

**Q02.035. How would you demonstrate that the change actually worked?**

**Answer:** Connect to intended database and verify query restrictions.

### 02.08 — Function cannot consume Service Bus messages

**Q02.036. What is the most likely failure domain or design limitation?**

**Answer:** Missing receiver role, wrong identity or network path.

**Q02.037. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check trigger logs and namespace authorization with token oid.

**Q02.038. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Assign Azure Service Bus Data Receiver and configure identity binding.

**Q02.039. What guardrail would you introduce to avoid the same issue?**

**Answer:** Use separate sender and receiver identities.

**Q02.040. What would your production validation criteria be?**

**Answer:** Process test message; unauthorized send remains blocked.

### 02.09 — AKS pod tries to use node identity

**Q02.041. What would you investigate first, and why?**

**Answer:** Pod identity should be isolated from node permissions.

**Q02.042. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect service account annotation, projected token and credential chain.

**Q02.043. What is your proposed recovery action or implementation approach?**

**Answer:** Configure AKS workload identity federation for pod.

**Q02.044. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Prevent broad node role access; use per-workload identity.

**Q02.045. What would you test before closing the incident or approving the design?**

**Answer:** Verify pod obtains intended principal token and cannot access other resources.

### 02.10 — ADF MI cannot read ADLS path

**Q02.046. What is your leading diagnosis or architectural concern?**

**Answer:** Storage data role or hierarchical ACL traversal missing.

**Q02.047. Which specific evidence would you collect before changing production?**

**Answer:** Inspect ADF activity error, identity and filesystem ACLs.

**Q02.048. What corrective action or design choice would you recommend?**

**Answer:** Grant appropriate data access or ACLs including execute on parents.

**Q02.049. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design path-level access intentionally; test under actual IR.

**Q02.050. What acceptance test would prove the fix or design is effective?**

**Answer:** Copy allowed file and reject adjacent restricted path.

### 02.11 — Role added through group but MI still denied

**Q02.051. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Managed identity authorization/group cache may lag.

**Q02.052. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare direct and group grants, timestamps, token and access logs.

**Q02.053. How would you restore the intended behavior safely?**

**Answer:** Use narrowly scoped direct role assignment if urgent; bounded retry.

**Q02.054. What would you change in the long-term platform design?**

**Answer:** Pre-stage access changes and account for caching.

**Q02.055. How would you demonstrate that the change actually worked?**

**Answer:** Verify with fresh execution and avoid over-granting.

### 02.12 — MI token audience wrong for Azure SQL

**Q02.056. What is the most likely failure domain or design limitation?**

**Answer:** Token intended for a different service.

**Q02.057. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect aud and SQL authentication configuration.

**Q02.058. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Request database.windows.net token via supported driver.

**Q02.059. What guardrail would you introduce to avoid the same issue?**

**Answer:** Use native Entra-authenticated SQL client configuration.

**Q02.060. What would your production validation criteria be?**

**Answer:** Connect and run minimal query using intended identity.

### 02.13 — App Service slot swap changes secret access

**Q02.061. What would you investigate first, and why?**

**Answer:** Slot identities are not swapped with application content.

**Q02.062. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect slot-specific principal IDs and Key Vault reference status.

**Q02.063. What is your proposed recovery action or implementation approach?**

**Answer:** Grant required access to target slot identity; mark environment settings sticky.

**Q02.064. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Preconfigure identity and networking per slot.

**Q02.065. What would you test before closing the incident or approving the design?**

**Answer:** Test staging and production after swap and swap-back.

### 02.14 — VM extension uses MI for artifact download but fails

**Q02.066. What is your leading diagnosis or architectural concern?**

**Answer:** Extension may use wrong identity or unsupported auth configuration.

**Q02.067. Which specific evidence would you collect before changing production?**

**Answer:** Read extension status/logs and storage data audit.

**Q02.068. What corrective action or design choice would you recommend?**

**Answer:** Specify supported MI settings; grant blob read role.

**Q02.069. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Keep extension credentials secretless and scoped.

**Q02.070. What acceptance test would prove the fix or design is effective?**

**Answer:** Re-run extension and confirm restricted container remains denied.

### 02.15 — Automation runbook gets unauthorized in other subscription

**Q02.071. How would you explain this behavior to the incident bridge or design review?**

**Answer:** MI token is valid but lacks authorization in target subscription.

**Q02.072. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect Connect-AzAccount -Identity and selected Az context.

**Q02.073. How would you restore the intended behavior safely?**

**Answer:** Assign required cross-subscription role in same tenant; set explicit context.

**Q02.074. What would you change in the long-term platform design?**

**Answer:** Separate subscriptions and workload roles.

**Q02.075. How would you demonstrate that the change actually worked?**

**Answer:** Run read-only inventory against intended subscription.

### 02.16 — MI recreated by IaC causes outage

**Q02.076. What is the most likely failure domain or design limitation?**

**Answer:** Destroy/recreate changes identity principal or attachment.

**Q02.077. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect terraform plan and principal IDs.

**Q02.078. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Prevent unnecessary replacement; stage identity migration.

**Q02.079. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protect stable user-assigned identities and review destructive changes.

**Q02.080. What would your production validation criteria be?**

**Answer:** Test both old and new until cutover; retire old.

### 02.17 — Identity endpoint responds but resource returns 401

**Q02.081. What would you investigate first, and why?**

**Answer:** Expired or wrong-audience token used by app.

**Q02.082. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect sanitized token claims and SDK logs.

**Q02.083. What is your proposed recovery action or implementation approach?**

**Answer:** Use SDK token refresh and correct scope.

**Q02.084. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Avoid manually caching raw tokens beyond expiry.

**Q02.085. What would you test before closing the incident or approving the design?**

**Answer:** Run across token renewal cycle successfully.

### 02.18 — Application and deployment agent share identity

**Q02.086. What is your leading diagnosis or architectural concern?**

**Answer:** Runtime can inherit infrastructure privileges.

**Q02.087. Which specific evidence would you collect before changing production?**

**Answer:** Inventory identity attachments and role grants.

**Q02.088. What corrective action or design choice would you recommend?**

**Answer:** Create separate runtime and deployment identities.

**Q02.089. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate trust boundaries and access scopes.

**Q02.090. What acceptance test would prove the fix or design is effective?**

**Answer:** Runtime accesses data only; deployment cannot read application secrets unless needed.

### 02.19 — MI assigned across tenants expected to work directly

**Q02.091. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Azure managed identity is tied to its Entra tenant.

**Q02.092. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect resource tenant and target API trust model.

**Q02.093. How would you restore the intended behavior safely?**

**Answer:** Use supported cross-tenant federation/application identity design where necessary.

**Q02.094. What would you change in the long-term platform design?**

**Answer:** Treat tenant boundaries as explicit security architecture.

**Q02.095. How would you demonstrate that the change actually worked?**

**Answer:** Verify target token tenant and authorization without secret sharing.

### 02.20 — MI compromised through SSRF on workload

**Q02.096. What is the most likely failure domain or design limitation?**

**Answer:** Attacker may obtain tokens available to workload.

**Q02.097. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Review resource logs, workload exposure and identity scope.

**Q02.098. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Contain vulnerable workload; remove risky grants; fix SSRF.

**Q02.099. What guardrail would you introduce to avoid the same issue?**

**Answer:** Least privilege, metadata access protections and egress controls.

**Q02.100. What would your production validation criteria be?**

**Answer:** Verify exploit path closed and audit resource accesses.

---

## 03 Custom role

**Configuration recall:** Role definition · Actions / NotActions · DataActions / NotDataActions · assignable scopes · assignments.

**Microsoft Learn:** [Custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles) · [Role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)

20 production-style scenarios · 100 questions and answers.

### 03.01 — Custom role allows VM read but start denied

**Q03.001. What is your leading diagnosis or architectural concern?**

**Answer:** start/action not included in Actions.

**Q03.002. Which specific evidence would you collect before changing production?**

**Answer:** Inspect failed action in Activity Log and role definition.

**Q03.003. What corrective action or design choice would you recommend?**

**Answer:** Add only Microsoft.Compute/virtualMachines/start/action if approved.

**Q03.004. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Build role from explicit operational use cases.

**Q03.005. What acceptance test would prove the fix or design is effective?**

**Answer:** Start allowed VM; stop/delete denied.

### 03.02 — Role includes wildcard and excludes deletion

**Q03.006. How would you explain this behavior to the incident bridge or design review?**

**Answer:** NotActions is subtraction, not a global deny.

**Q03.007. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect all effective role grants including inherited Contributor.

**Q03.008. How would you restore the intended behavior safely?**

**Answer:** Remove overlapping grant or enforce supported governance deny controls.

**Q03.009. What would you change in the long-term platform design?**

**Answer:** Avoid broad wildcard role when narrow actions suffice.

**Q03.010. How would you demonstrate that the change actually worked?**

**Answer:** Test delete under actual principal; audit inherited grants.

### 03.03 — Custom role cannot read blobs

**Q03.011. What is the most likely failure domain or design limitation?**

**Answer:** DataActions omitted or assigned at unsuitable scope.

**Q03.012. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect role definition and blob authorization log.

**Q03.013. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Include exact needed Blob DataActions at valid scope.

**Q03.014. What guardrail would you introduce to avoid the same issue?**

**Answer:** Separate management and data custom roles.

**Q03.015. What would your production validation criteria be?**

**Answer:** Read blob; write/delete fail.

### 03.04 — Role visible in one subscription not another

**Q03.016. What would you investigate first, and why?**

**Answer:** AssignableScopes excludes target scope.

**Q03.017. What evidence should distinguish this issue from other possible causes?**

**Answer:** Read role definition assignableScopes and target resource ID.

**Q03.018. What is your proposed recovery action or implementation approach?**

**Answer:** Extend approved assignable scopes or create appropriate definition.

**Q03.019. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Design role catalog across management hierarchy.

**Q03.020. What would you test before closing the incident or approving the design?**

**Answer:** Assign at intended subscription; unapproved scope rejected.

### 03.05 — Custom role creation fails although user is Contributor

**Q03.021. What is your leading diagnosis or architectural concern?**

**Answer:** Role definition write authorization missing.

**Q03.022. Which specific evidence would you collect before changing production?**

**Answer:** Inspect roleDefinitions/write and assignable scope permissions.

**Q03.023. What corrective action or design choice would you recommend?**

**Answer:** Have delegated role administrator create it.

**Q03.024. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate role design approval from workload provisioning.

**Q03.025. What acceptance test would prove the fix or design is effective?**

**Answer:** Create role using authorized identity and audit change.

### 03.06 — Custom role with DataActions assigned at management group fails

**Q03.026. How would you explain this behavior to the incident bridge or design review?**

**Answer:** DataActions roles cannot be assigned at management group scope.

**Q03.027. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect definition and attempted assignment scope.

**Q03.028. How would you restore the intended behavior safely?**

**Answer:** Assign data role at subscriptions or resource scopes.

**Q03.029. What would you change in the long-term platform design?**

**Answer:** Use management-group governance with granular data assignments.

**Q03.030. How would you demonstrate that the change actually worked?**

**Answer:** Successful data authorization in target scope only.

### 03.07 — Operator can modify app but not view diagnostic logs

**Q03.031. What is the most likely failure domain or design limitation?**

**Answer:** Log workspace query rights are separate from resource configuration.

**Q03.032. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check workspace access mode and required query actions.

**Q03.033. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Grant appropriate Log Analytics access or resource-context permissions.

**Q03.034. What guardrail would you introduce to avoid the same issue?**

**Answer:** Model observability as independent least-privilege requirement.

**Q03.035. What would your production validation criteria be?**

**Answer:** Query authorized resource logs; other workspace data denied.

### 03.08 — Read-only role accidentally exposes storage keys

**Q03.036. What would you investigate first, and why?**

**Answer:** listKeys/action is credential retrieval, not ordinary read.

**Q03.037. What evidence should distinguish this issue from other possible causes?**

**Answer:** Search Actions for listKeys, listCredentials and wildcard patterns.

**Q03.038. What is your proposed recovery action or implementation approach?**

**Answer:** Remove sensitive actions; rotate exposed keys if needed.

**Q03.039. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Review credential-bearing actions separately.

**Q03.040. What would you test before closing the incident or approving the design?**

**Answer:** listKeys fails; intended read succeeds.

### 03.09 — Role definition update breaks existing teams

**Q03.041. What is your leading diagnosis or architectural concern?**

**Answer:** Role changes affect every assignment using role ID.

**Q03.042. Which specific evidence would you collect before changing production?**

**Answer:** Inventory assignments and changed permissions.

**Q03.043. What corrective action or design choice would you recommend?**

**Answer:** Restore compatible definition or roll out versioned replacement role.

**Q03.044. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Change control and staged testing for shared roles.

**Q03.045. What acceptance test would prove the fix or design is effective?**

**Answer:** Run representative tasks for all impacted personas.

### 03.10 — Role deletion blocked

**Q03.046. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Role assignments still reference definition.

**Q03.047. What would you inspect to confirm or disprove your explanation?**

**Answer:** List assignments across assignable scopes.

**Q03.048. How would you restore the intended behavior safely?**

**Answer:** Migrate/remove assignments after owner approval then delete.

**Q03.049. What would you change in the long-term platform design?**

**Answer:** Track role consumers in catalog.

**Q03.050. How would you demonstrate that the change actually worked?**

**Answer:** Confirm replacement permissions and no orphan assignments.

### 03.11 — Custom role grants deploy but ARM template fails

**Q03.051. What is the most likely failure domain or design limitation?**

**Answer:** Nested resource operations or deployment actions omitted.

**Q03.052. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect deployment operation error for exact provider/action.

**Q03.053. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Add minimal required deployment and resource actions.

**Q03.054. What guardrail would you introduce to avoid the same issue?**

**Answer:** Test representative IaC plans in isolated sandbox.

**Q03.055. What would your production validation criteria be?**

**Answer:** Deploy intended resource graph; deny unrelated operations.

### 03.12 — Custom role permits roleAssignments/write

**Q03.056. What would you investigate first, and why?**

**Answer:** Privilege escalation via assigning powerful roles.

**Q03.057. What evidence should distinguish this issue from other possible causes?**

**Answer:** Check role-assignment write scope and conditions.

**Q03.058. What is your proposed recovery action or implementation approach?**

**Answer:** Remove or condition delegation to approved role/principal types.

**Q03.059. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate privileged access administration.

**Q03.060. What would you test before closing the incident or approving the design?**

**Answer:** Attempt intended and prohibited Owner assignment.

### 03.13 — Custom role should allow restart only on production VMs

**Q03.061. What is your leading diagnosis or architectural concern?**

**Answer:** Role actions define operations; assignment scope defines resources.

**Q03.062. Which specific evidence would you collect before changing production?**

**Answer:** Inspect VM resource IDs and inherited role assignments.

**Q03.063. What corrective action or design choice would you recommend?**

**Answer:** Assign restart action role per resource/RG boundary.

**Q03.064. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Align resource groups to operations trust domains.

**Q03.065. What acceptance test would prove the fix or design is effective?**

**Answer:** Restart approved VM; other VM fails.

### 03.14 — Role expected to deny public IP creation

**Q03.066. How would you explain this behavior to the incident bridge or design review?**

**Answer:** RBAC allow model does not enforce global resource configuration.

**Q03.067. What would you inspect to confirm or disprove your explanation?**

**Answer:** Check overlapping grants and policy compliance.

**Q03.068. How would you restore the intended behavior safely?**

**Answer:** Use Azure Policy deny for prohibited public IP deployment; RBAC for roles.

**Q03.069. What would you change in the long-term platform design?**

**Answer:** Layer RBAC with configuration governance.

**Q03.070. How would you demonstrate that the change actually worked?**

**Answer:** Deploy approved private resource; prohibited public IP rejected.

### 03.15 — Custom role copied across tenants via name

**Q03.071. What is the most likely failure domain or design limitation?**

**Answer:** Role IDs and scope resource IDs differ.

**Q03.072. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare definition IDs and assignable scopes.

**Q03.073. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Create versioned definition with tenant-specific scope mapping.

**Q03.074. What guardrail would you introduce to avoid the same issue?**

**Answer:** Store canonical role JSON in source control.

**Q03.075. What would your production validation criteria be?**

**Answer:** Resolve definition by intended ID and validate grants.

### 03.16 — New provider API version introduces permissions

**Q03.076. What would you investigate first, and why?**

**Answer:** Operations may change or additional actions become necessary.

**Q03.077. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review provider operations and failed authorization details.

**Q03.078. What is your proposed recovery action or implementation approach?**

**Answer:** Update explicitly required actions through approval.

**Q03.079. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Regression test role with platform upgrades.

**Q03.080. What would you test before closing the incident or approving the design?**

**Answer:** Execute old and new supported workflow.

### 03.17 — Custom role allows Reader plus deployment action but no resources

**Q03.081. What is your leading diagnosis or architectural concern?**

**Answer:** Deployment orchestration doesn't confer target resource write rights.

**Q03.082. Which specific evidence would you collect before changing production?**

**Answer:** Inspect nested failure at target resource.

**Q03.083. What corrective action or design choice would you recommend?**

**Answer:** Grant exact target actions needed by template.

**Q03.084. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Map ARM deployment graph to privileges.

**Q03.085. What acceptance test would prove the fix or design is effective?**

**Answer:** Template succeeds; unrelated resource creation fails.

### 03.18 — Custom role allows key rotation but not reading key material

**Q03.086. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Crypto operations and key management are data actions with distinct semantics.

**Q03.087. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect Key Vault RBAC permissions and required operation.

**Q03.088. How would you restore the intended behavior safely?**

**Answer:** Use built-in key role or narrowly defined supported DataActions.

**Q03.089. What would you change in the long-term platform design?**

**Answer:** Prefer audited built-ins where sufficient.

**Q03.090. How would you demonstrate that the change actually worked?**

**Answer:** Rotate test key; unauthorized secret access denied.

### 03.19 — Terraform drift detects manual role changes

**Q03.091. What is the most likely failure domain or design limitation?**

**Answer:** Desired definition differs from actual role.

**Q03.092. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare role JSON and Activity Log actor.

**Q03.093. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Review drift; reconcile approved version rather than overwrite blindly.

**Q03.094. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protect role code and enforce approval on changes.

**Q03.095. What would your production validation criteria be?**

**Answer:** Plan clean; positive and negative auth tests pass.

### 03.20 — Auditor requires custom role justification

**Q03.096. What would you investigate first, and why?**

**Answer:** Role name alone doesn't prove least privilege.

**Q03.097. What evidence should distinguish this issue from other possible causes?**

**Answer:** Collect definition, assignments, use-case mapping and recent activities.

**Q03.098. What is your proposed recovery action or implementation approach?**

**Answer:** Remove unused grants after impact analysis.

**Q03.099. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Periodic access review and role versioning.

**Q03.100. What would you test before closing the incident or approving the design?**

**Answer:** Produce reproducible evidence of allowed/denied operations.

---

## 04 Federated identity

**Configuration recall:** Issuer · subject · audience · target identity · token exchange · RBAC.

**Microsoft Learn:** [Federated identity credentials](https://learn.microsoft.com/graph/api/resources/federatedidentitycredentials-overview?view=graph-rest-1.0) · [Workload identity Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/workload-identity)

20 production-style scenarios · 100 questions and answers.

### 04.01 — Azure DevOps OIDC exchange fails after service connection rename

**Q04.001. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Subject no longer matches credential configured in Entra.

**Q04.002. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare actual assertion iss/sub/aud with federated credential.

**Q04.003. How would you restore the intended behavior safely?**

**Answer:** Update trusted subject to exact service connection identity; remove stale trust.

**Q04.004. What would you change in the long-term platform design?**

**Answer:** Manage federation and connection lifecycle together.

**Q04.005. How would you demonstrate that the change actually worked?**

**Answer:** Token exchange succeeds only from approved connection.

### 04.02 — GitHub Actions works on main but not pull request

**Q04.006. What is the most likely failure domain or design limitation?**

**Answer:** OIDC subject changes with event/ref/environment.

**Q04.007. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect sanitized claims and workflow permissions.

**Q04.008. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use environment-based federation or exact intended ref; avoid trusting unreviewed PRs.

**Q04.009. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protect environments and restrict deployment workflows.

**Q04.010. What would your production validation criteria be?**

**Answer:** Approved main deploys; PR cannot obtain prod access.

### 04.03 — AKS workload identity pod receives AADSTS70021

**Q04.011. What would you investigate first, and why?**

**Answer:** Issuer, subject or audience mismatch.

**Q04.012. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare cluster OIDC issuer, service account namespace/name and credential.

**Q04.013. What is your proposed recovery action or implementation approach?**

**Answer:** Correct federated credential and restart pod if token injection changed.

**Q04.014. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** IaC generates subject from service account definition.

**Q04.015. What would you test before closing the incident or approving the design?**

**Answer:** Token exchange and target API call succeed under intended pod.

### 04.04 — Federated principal logs in but Terraform cannot create VNet

**Q04.016. What is your leading diagnosis or architectural concern?**

**Answer:** Federation only authenticates; ARM RBAC missing.

**Q04.017. Which specific evidence would you collect before changing production?**

**Answer:** Inspect token oid and failed ARM action.

**Q04.018. What corrective action or design choice would you recommend?**

**Answer:** Assign network deployment role at intended scope.

**Q04.019. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate trust setup from target resource authorization.

**Q04.020. What acceptance test would prove the fix or design is effective?**

**Answer:** Terraform plan/apply limited to approved scope.

### 04.05 — OIDC token requested but unavailable in GitHub

**Q04.021. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Workflow lacks id-token: write or provider configuration.

**Q04.022. What would you inspect to confirm or disprove your explanation?**

**Answer:** Check workflow permissions and runner context.

**Q04.023. How would you restore the intended behavior safely?**

**Answer:** Grant id-token: write only to deployment job.

**Q04.024. What would you change in the long-term platform design?**

**Answer:** Limit workflow permissions and protect environments.

**Q04.025. How would you demonstrate that the change actually worked?**

**Answer:** OIDC request succeeds without static secret.

### 04.06 — Wrong OIDC audience configured

**Q04.026. What is the most likely failure domain or design limitation?**

**Answer:** External assertion audience differs from Entra federation expectation.

**Q04.027. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect aud in assertion and configured credential.

**Q04.028. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use expected audience for provider/cloud; commonly api://AzureADTokenExchange.

**Q04.029. What guardrail would you introduce to avoid the same issue?**

**Answer:** Standardize issuer/subject/audience contract in templates.

**Q04.030. What would your production validation criteria be?**

**Answer:** Exchange correct token; wrong audience rejected.

### 04.07 — AKS cluster recreated with same name

**Q04.031. What would you investigate first, and why?**

**Answer:** New cluster OIDC issuer differs.

**Q04.032. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare issuer URL from old/new clusters.

**Q04.033. What is your proposed recovery action or implementation approach?**

**Answer:** Register replacement issuer and remove retired issuer after cutover.

**Q04.034. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Treat cluster issuer as lifecycle output.

**Q04.035. What would you test before closing the incident or approving the design?**

**Answer:** New cluster workload authenticates; old trust removed.

### 04.08 — Federation across two environments uses one principal

**Q04.036. What is your leading diagnosis or architectural concern?**

**Answer:** Multiple trusted subjects share same downstream RBAC.

**Q04.037. Which specific evidence would you collect before changing production?**

**Answer:** Inventory federated credentials and target grants.

**Q04.038. What corrective action or design choice would you recommend?**

**Answer:** Split prod/nonprod principals and scopes.

**Q04.039. How would you prevent recurrence or reduce the blast radius?**

**Answer:** One identity per privilege boundary.

**Q04.040. What acceptance test would prove the fix or design is effective?**

**Answer:** Dev subject cannot deploy prod even if token exchange succeeds.

### 04.09 — New credential configured but exchange still fails

**Q04.041. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Propagation delay or incorrect exact string/case.

**Q04.042. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare claims and credential creation time.

**Q04.043. How would you restore the intended behavior safely?**

**Answer:** Fix mismatch; retry with backoff rather than widening trust.

**Q04.044. What would you change in the long-term platform design?**

**Answer:** Precreate federation before rollout.

**Q04.045. How would you demonstrate that the change actually worked?**

**Answer:** Fresh assertion exchanges successfully.

### 04.10 — Pipeline falls back to client secret silently

**Q04.046. What is the most likely failure domain or design limitation?**

**Answer:** Credential chain still permits long-lived secret.

**Q04.047. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect authentication mode and environment variables without values.

**Q04.048. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Remove secret configuration after federation verified.

**Q04.049. What guardrail would you introduce to avoid the same issue?**

**Answer:** Enforce secretless templates and audit credentials.

**Q04.050. What would your production validation criteria be?**

**Answer:** Federated run succeeds after old secret revoked.

### 04.11 — OIDC assertion expires before exchange

**Q04.051. What would you investigate first, and why?**

**Answer:** Long queue or cached assertion exceeds valid lifetime.

**Q04.052. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare assertion exp/nbf and runner time.

**Q04.053. What is your proposed recovery action or implementation approach?**

**Answer:** Request fresh assertion at deployment execution.

**Q04.054. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Avoid persisting external assertions between jobs.

**Q04.055. What would you test before closing the incident or approving the design?**

**Answer:** Delayed job acquires fresh token successfully.

### 04.12 — Subject allows unauthorized repository context

**Q04.056. What is your leading diagnosis or architectural concern?**

**Answer:** Trust binding does not represent intended deployment boundary.

**Q04.057. Which specific evidence would you collect before changing production?**

**Answer:** Review exact issuer/subject and repository environment controls.

**Q04.058. What corrective action or design choice would you recommend?**

**Answer:** Narrow accepted subject and protect workflow edits.

**Q04.059. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use reviewed environments and branch protection.

**Q04.060. What acceptance test would prove the fix or design is effective?**

**Answer:** Unauthorized branch/repository exchange fails.

### 04.13 — Service connection is usable by any Azure DevOps pipeline

**Q04.061. How would you explain this behavior to the incident bridge or design review?**

**Answer:** ADO authorization broadens who can request its identity.

**Q04.062. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect service connection pipeline permissions and checks.

**Q04.063. How would you restore the intended behavior safely?**

**Answer:** Restrict authorized pipelines and configure approvals/checks.

**Q04.064. What would you change in the long-term platform design?**

**Answer:** Separate service connections per environment.

**Q04.065. How would you demonstrate that the change actually worked?**

**Answer:** Unapproved pipeline cannot use production connection.

### 04.14 — External IdP signing key rotates

**Q04.066. What is the most likely failure domain or design limitation?**

**Answer:** Entra must validate issuer metadata and signing keys.

**Q04.067. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check issuer discovery/JWKS reachability and token kid.

**Q04.068. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore valid IdP metadata/key publishing; avoid disabling validation.

**Q04.069. What guardrail would you introduce to avoid the same issue?**

**Answer:** Monitor issuer availability and key rollover.

**Q04.070. What would your production validation criteria be?**

**Answer:** Exchange tokens signed by current key.

### 04.15 — User-assigned identity used for federation instead of app registration

**Q04.071. What would you investigate first, and why?**

**Answer:** Target principal type differs but exact trust and RBAC still required.

**Q04.072. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect UAMI federated credentials and client/principal IDs.

**Q04.073. What is your proposed recovery action or implementation approach?**

**Answer:** Configure trust on UAMI and assign correct target role.

**Q04.074. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Choose identity lifecycle suited to platform.

**Q04.075. What would you test before closing the incident or approving the design?**

**Answer:** Exchange token and verify oid is UAMI principal.

### 04.16 — Pipeline token exchanged in wrong tenant

**Q04.076. What is your leading diagnosis or architectural concern?**

**Answer:** Authority does not match configured trust principal tenant.

**Q04.077. Which specific evidence would you collect before changing production?**

**Answer:** Check token endpoint, tenantId and app client ID.

**Q04.078. What corrective action or design choice would you recommend?**

**Answer:** Set explicit tenant and client configuration.

**Q04.079. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate tenant-specific service connections.

**Q04.080. What acceptance test would prove the fix or design is effective?**

**Answer:** ARM token tid matches approved subscription tenant.

### 04.17 — Workload identity service account annotation wrong

**Q04.081. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Webhook/SDK receives wrong client ID or tenant.

**Q04.082. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect pod labels, service account annotations and projected token mount.

**Q04.083. How would you restore the intended behavior safely?**

**Answer:** Correct identity annotation/label; recreate pod.

**Q04.084. What would you change in the long-term platform design?**

**Answer:** Admission validation for workload identity configuration.

**Q04.085. How would you demonstrate that the change actually worked?**

**Answer:** Token oid and data-plane permissions match intended identity.

### 04.18 — OIDC federation doesn't eliminate application compromise

**Q04.086. What is the most likely failure domain or design limitation?**

**Answer:** Compromised trusted job can request short-lived tokens.

**Q04.087. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Audit workflow edits, job actors and SP sign-ins.

**Q04.088. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Disable compromised trust; restrict roles; investigate issued token activity.

**Q04.089. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protected branches, isolated agents, minimal scoped roles.

**Q04.090. What would your production validation criteria be?**

**Answer:** Malicious/unapproved workflow blocked; approved workflow succeeds.

### 04.19 — OIDC fails only in sovereign cloud

**Q04.091. What would you investigate first, and why?**

**Answer:** Authority, audience or resource endpoints differ by cloud.

**Q04.092. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect cloud configuration and actual issuer/audience.

**Q04.093. What is your proposed recovery action or implementation approach?**

**Answer:** Use cloud-supported federation values and endpoint configuration.

**Q04.094. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Parameterize cloud-specific identity endpoints.

**Q04.095. What would you test before closing the incident or approving the design?**

**Answer:** Exchange and call correct cloud resource endpoint.

### 04.20 — Credential limit reached on shared application

**Q04.096. What is your leading diagnosis or architectural concern?**

**Answer:** Too many trust relationships concentrate access and hit quotas.

**Q04.097. Which specific evidence would you collect before changing production?**

**Answer:** Inventory federated credentials and consumers; check current limits.

**Q04.098. What corrective action or design choice would you recommend?**

**Answer:** Split identities by application/environment; remove unused trust.

**Q04.099. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design role/identity catalog rather than single shared app.

**Q04.100. What acceptance test would prove the fix or design is effective?**

**Answer:** All active workflows exchange tokens; old subjects rejected.

---

## 05 Key Vault

**Configuration recall:** Tenant · SKU · authorization model · private network · soft delete / purge protection · rotation.

**Microsoft Learn:** [Key Vault security](https://learn.microsoft.com/en-us/azure/key-vault/general/secure-your-key-vault) · [RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) · [Recovery](https://learn.microsoft.com/en-us/azure/key-vault/general/key-vault-recovery)

20 production-style scenarios · 100 questions and answers.

### 05.01 — App returns ForbiddenByFirewall after public access disabled

**Q05.001. What is the most likely failure domain or design limitation?**

**Answer:** Vault FQDN resolves public or caller lacks private route.

**Q05.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Resolve vault.azure.net from app; inspect vault network audit and PE approval.

**Q05.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Fix private zone link, integration routing and PE approval.

**Q05.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Validate private connectivity before disabling public endpoint.

**Q05.005. What would your production validation criteria be?**

**Answer:** Secret GET succeeds privately; internet GET denied.

### 05.02 — Vault Contributor cannot read secrets

**Q05.006. What would you investigate first, and why?**

**Answer:** Management plane role lacks secret data rights.

**Q05.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Check vault permission model and caller oid.

**Q05.008. What is your proposed recovery action or implementation approach?**

**Answer:** Assign Key Vault Secrets User for RBAC model or appropriate legacy policy.

**Q05.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate vault administration from secret consumption.

**Q05.010. What would you test before closing the incident or approving the design?**

**Answer:** Read allowed secret; setting/deleting denied.

### 05.03 — Migration from access policies to RBAC causes outage

**Q05.011. What is your leading diagnosis or architectural concern?**

**Answer:** Existing access policies cease authorizing data operations after switch.

**Q05.012. Which specific evidence would you collect before changing production?**

**Answer:** Inventory legacy policies, workload IDs and role assignments.

**Q05.013. What corrective action or design choice would you recommend?**

**Answer:** Stage equivalent minimal RBAC assignments; switch during controlled window.

**Q05.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use migration checklist with each workload owner.

**Q05.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Test each workload secret/key operation and rollback readiness.

### 05.04 — Key Vault reference remains stale after rotation

**Q05.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** App may cache versionless reference; versioned URI pins value.

**Q05.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect reference URI, version and refresh status.

**Q05.018. How would you restore the intended behavior safely?**

**Answer:** Use versionless URI where rotation intended; trigger supported refresh.

**Q05.019. What would you change in the long-term platform design?**

**Answer:** Design overlapping credential validity and coordinated rotation.

**Q05.020. How would you demonstrate that the change actually worked?**

**Answer:** Application authenticates using new credential; old revoked safely.

### 05.05 — Vault secret read succeeds from VM but not build agent

**Q05.021. What is the most likely failure domain or design limitation?**

**Answer:** Hosted agent lacks network reachability to private endpoint.

**Q05.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare DNS/routing from actual build agent and VM.

**Q05.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use approved VNet-connected self-hosted or managed agent.

**Q05.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Place deployment execution within private access boundary.

**Q05.025. What would your production validation criteria be?**

**Answer:** Run pipeline secret task privately; public client remains denied.

### 05.06 — Vault deleted accidentally

**Q05.026. What would you investigate first, and why?**

**Answer:** Soft-delete retains recoverable vault, not every associated configuration.

**Q05.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** List deleted vaults and inspect Activity Log.

**Q05.028. What is your proposed recovery action or implementation approach?**

**Answer:** Recover vault; recreate necessary role assignments/event subscriptions and verify networking.

**Q05.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Enable purge protection and protect destructive IaC.

**Q05.030. What would you test before closing the incident or approving the design?**

**Answer:** All consumers read original secrets and keys after recovery.

### 05.07 — Vault name unavailable after deletion

**Q05.031. What is your leading diagnosis or architectural concern?**

**Answer:** Soft-deleted vault reserves globally unique name.

**Q05.032. Which specific evidence would you collect before changing production?**

**Answer:** Check deleted vault list, retention and purge protection.

**Q05.033. What corrective action or design choice would you recommend?**

**Answer:** Recover vault or choose new name; do not attempt to bypass retention.

**Q05.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Plan naming and decommission lifecycle.

**Q05.035. What acceptance test would prove the fix or design is effective?**

**Answer:** New or recovered vault accessible under intended URI.

### 05.08 — CMK-protected storage fails after key disabled

**Q05.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Dependent service cannot unwrap encryption key.

**Q05.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect Key Vault audit crypto errors and storage encryption status.

**Q05.038. How would you restore the intended behavior safely?**

**Answer:** Re-enable intended key version if authorized; restore identity crypto access.

**Q05.039. What would you change in the long-term platform design?**

**Answer:** Map CMK dependencies; staged key rotation and alerts.

**Q05.040. How would you demonstrate that the change actually worked?**

**Answer:** Read/write encrypted objects and verify key access logs.

### 05.09 — Key rotation breaks old encrypted data

**Q05.041. What is the most likely failure domain or design limitation?**

**Answer:** Old key version required to unwrap existing material.

**Q05.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect encryption metadata and historical key versions.

**Q05.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore required version; follow consuming service rotation process.

**Q05.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Retain required versions until re-encryption proven.

**Q05.045. What would your production validation criteria be?**

**Answer:** Decrypt representative historical and new data.

### 05.10 — Key Vault throttling during mass startup

**Q05.046. What would you investigate first, and why?**

**Answer:** High concurrent secret/crypto requests exceed service limits.

**Q05.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect 429 metrics and per-operation request counts.

**Q05.048. What is your proposed recovery action or implementation approach?**

**Answer:** Cache secrets safely; exponential backoff with jitter; stagger startup.

**Q05.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Partition vaults by workload/region where appropriate.

**Q05.050. What would you test before closing the incident or approving the design?**

**Answer:** Load test with bounded 429 rate and stable latency.

### 05.11 — App Gateway certificate retrieval fails

**Q05.051. What is your leading diagnosis or architectural concern?**

**Answer:** Identity lacks secret get or vault network path unavailable.

**Q05.052. Which specific evidence would you collect before changing production?**

**Answer:** Inspect gateway resource health, certificate secret URI and UAMI role.

**Q05.053. What corrective action or design choice would you recommend?**

**Answer:** Restore secret access and supported vault connectivity.

**Q05.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use user-assigned identity and versionless certificate secret URI.

**Q05.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Listener serves intended certificate and backend remains healthy.

### 05.12 — Certificate imported but client TLS chain invalid

**Q05.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** PFX missing intermediate chain or wrong certificate used.

**Q05.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect served chain, subject/SAN, expiry and certificate version.

**Q05.058. How would you restore the intended behavior safely?**

**Answer:** Import correct certificate chain and update listener binding.

**Q05.059. What would you change in the long-term platform design?**

**Answer:** Validate certificate bundles before rotation.

**Q05.060. How would you demonstrate that the change actually worked?**

**Answer:** TLS handshake succeeds for all expected hostnames.

### 05.13 — Vault backup cannot be restored to arbitrary region/tenant

**Q05.061. What is the most likely failure domain or design limitation?**

**Answer:** Object backups have restore restrictions.

**Q05.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check source/target subscription and Azure geography constraints.

**Q05.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported restoration destination and planned migration method.

**Q05.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Test recovery architecture instead of assuming portable backup.

**Q05.065. What would your production validation criteria be?**

**Answer:** Restore test object and exercise dependent workload.

### 05.14 — Vault private endpoint approved but DNS record missing

**Q05.066. What would you investigate first, and why?**

**Answer:** Zone group absent or wrong private zone.

**Q05.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect PE NIC IP, zone group and privatelink.vaultcore.azure.net A record.

**Q05.068. What is your proposed recovery action or implementation approach?**

**Answer:** Associate appropriate zone group and link resolution VNet.

**Q05.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Centralize vault DNS ownership.

**Q05.070. What would you test before closing the incident or approving the design?**

**Answer:** Public vault hostname resolves private IP from consumer.

### 05.15 — Application logs secret contents

**Q05.071. What is your leading diagnosis or architectural concern?**

**Answer:** Sensitive data leaked outside vault controls.

**Q05.072. Which specific evidence would you collect before changing production?**

**Answer:** Inspect logs and exports with restricted incident access.

**Q05.073. What corrective action or design choice would you recommend?**

**Answer:** Rotate affected secret; restrict log access and sanitize logging.

**Q05.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use structured redaction and secretless identity wherever possible.

**Q05.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Old secret invalid; no secret value appears in new logs.

### 05.16 — One vault shared by multiple tenants of app

**Q05.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Vault-level roles may expose other tenant secrets.

**Q05.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Review assignment scopes and application trust boundaries.

**Q05.078. How would you restore the intended behavior safely?**

**Answer:** Use separate vaults or carefully justified object-scoped grants.

**Q05.079. What would you change in the long-term platform design?**

**Answer:** Prefer vault per app/environment/region when isolation required.

**Q05.080. How would you demonstrate that the change actually worked?**

**Answer:** Cross-tenant secret access fails in negative test.

### 05.17 — Secret expired but app continues working

**Q05.081. What is the most likely failure domain or design limitation?**

**Answer:** Consumer may cache old value or target credential still valid.

**Q05.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare vault expiry metadata, app cache and target auth behavior.

**Q05.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Rotate actual target credential and invalidate old version as required.

**Q05.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Monitor both vault metadata and downstream credential validity.

**Q05.085. What would your production validation criteria be?**

**Answer:** Old target credential rejected; new version works.

### 05.18 — Secret set succeeds but get denied

**Q05.086. What would you investigate first, and why?**

**Answer:** Write and read permissions are distinct; wrong principal or policy.

**Q05.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review audit caller, operation and assigned role.

**Q05.088. What is your proposed recovery action or implementation approach?**

**Answer:** Grant only required read permission to consuming identity.

**Q05.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate secret publisher and reader duties.

**Q05.090. What would you test before closing the incident or approving the design?**

**Answer:** Publisher writes test secret; consumer reads; consumer cannot modify.

### 05.19 — Vault access after region outage

**Q05.091. What is your leading diagnosis or architectural concern?**

**Answer:** Availability and failover behavior depend on service design; network/DNS dependencies remain.

**Q05.092. Which specific evidence would you collect before changing production?**

**Answer:** Review service health, vault access telemetry and dependency status.

**Q05.093. What corrective action or design choice would you recommend?**

**Answer:** Activate tested application DR and use appropriate vault strategy.

**Q05.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document key/secret recovery and regional dependencies.

**Q05.095. What acceptance test would prove the fix or design is effective?**

**Answer:** DR workload accesses intended cryptographic material within RTO.

### 05.20 — Purge request denied despite subscription Owner

**Q05.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Purge protection cannot be bypassed during retention.

**Q05.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect deleted object, retention and purge protection.

**Q05.098. How would you restore the intended behavior safely?**

**Answer:** Recover object or wait retention; escalate only legitimate recovery needs.

**Q05.099. What would you change in the long-term platform design?**

**Answer:** Use purge protection plus controlled deletion workflow.

**Q05.100. How would you demonstrate that the change actually worked?**

**Answer:** Confirm recoverability and no unauthorized purge.

---

## 06 Storage

**Configuration recall:** Account kind · performance · redundancy · access tier · network · authorization · encryption · recovery.

**Microsoft Learn:** [Secure Storage](https://learn.microsoft.com/en-us/azure/storage/common/secure-storage) · [Storage network security FAQ](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/networking/storage-network-security-faq)

20 production-style scenarios · 100 questions and answers.

### 06.01 — Blob upload returns AuthorizationPermissionMismatch

**Q06.001. What would you investigate first, and why?**

**Answer:** Identity lacks required data action or SAS permission.

**Q06.002. What evidence should distinguish this issue from other possible causes?**

**Answer:** Storage diagnostic log auth type/error; inspect token roles or SAS permissions.

**Q06.003. What is your proposed recovery action or implementation approach?**

**Answer:** Grant scoped Blob Data Contributor or appropriate SAS write permission.

**Q06.004. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use MI and minimal data roles.

**Q06.005. What would you test before closing the incident or approving the design?**

**Answer:** Upload allowed blob; unrelated container denied.

### 06.02 — Storage firewall allows subnet but app gets 403

**Q06.006. What is your leading diagnosis or architectural concern?**

**Answer:** Source path not using expected service endpoint or private DNS.

**Q06.007. Which specific evidence would you collect before changing production?**

**Answer:** Check effective endpoint, app integration and storage network logs.

**Q06.008. What corrective action or design choice would you recommend?**

**Answer:** Enable correct endpoint on source subnet or use PE with DNS.

**Q06.009. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Align chosen network model with target firewall.

**Q06.010. What acceptance test would prove the fix or design is effective?**

**Answer:** Allowed source works; other subnet denied.

### 06.03 — ADLS list works but file read fails

**Q06.011. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Path ACL or RBAC authorization differs for object access.

**Q06.012. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect filesystem ACLs including execute on ancestors and data roles.

**Q06.013. How would you restore the intended behavior safely?**

**Answer:** Grant required path rights without broad account role.

**Q06.014. What would you change in the long-term platform design?**

**Answer:** Document ACL inheritance/default ACLs and RBAC precedence.

**Q06.015. How would you demonstrate that the change actually worked?**

**Answer:** Read approved file; sibling path denied.

### 06.04 — App uses Blob PE but dfs operations fail

**Q06.016. What is the most likely failure domain or design limitation?**

**Answer:** ADLS Gen2 workloads can require both blob and dfs endpoints.

**Q06.017. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Resolve both account.blob and account.dfs hostnames.

**Q06.018. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Create/approve required endpoint subresources and zones.

**Q06.019. What guardrail would you introduce to avoid the same issue?**

**Answer:** Deploy endpoint pairs for HNS workloads when needed.

**Q06.020. What would your production validation criteria be?**

**Answer:** Run list, directory operation and file read via private path.

### 06.05 — SAS URL expired during long copy

**Q06.021. What would you investigate first, and why?**

**Answer:** Token validity shorter than job or clock skew.

**Q06.022. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect sanitized SAS expiry/start and storage error code.

**Q06.023. What is your proposed recovery action or implementation approach?**

**Answer:** Issue minimally scoped new SAS or switch to Entra auth.

**Q06.024. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use job duration-aware expiry and avoid unnecessary start time.

**Q06.025. What would you test before closing the incident or approving the design?**

**Answer:** Copy resumes/completes without extending beyond needed permissions.

### 06.06 — SAS still works after RBAC removed

**Q06.026. What is your leading diagnosis or architectural concern?**

**Answer:** SAS authorization differs by SAS type and revocation mechanism.

**Q06.027. Which specific evidence would you collect before changing production?**

**Answer:** Determine account/service/user delegation SAS and signing key/policy.

**Q06.028. What corrective action or design choice would you recommend?**

**Answer:** Revoke via supported mechanism; rotate relevant key if needed.

**Q06.029. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Prefer short-lived user delegation SAS and minimize key use.

**Q06.030. What acceptance test would prove the fix or design is effective?**

**Answer:** Old SAS denied and new authorized access succeeds.

### 06.07 — Disabling Shared Key breaks legacy application

**Q06.031. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Client authenticates using account key or account/service SAS.

**Q06.032. What would you inspect to confirm or disprove your explanation?**

**Answer:** Storage logs auth type and dependency inventory.

**Q06.033. How would you restore the intended behavior safely?**

**Answer:** Migrate to Entra or user delegation SAS where supported.

**Q06.034. What would you change in the long-term platform design?**

**Answer:** Audit Shared Key usage before enforcing disablement.

**Q06.035. How would you demonstrate that the change actually worked?**

**Answer:** All supported workflows work with Shared Key disabled.

### 06.08 — RA-GRS selected but writes to secondary fail

**Q06.036. What is the most likely failure domain or design limitation?**

**Answer:** Secondary endpoint is read-only before failover.

**Q06.037. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check endpoint suffix and account redundancy/failover status.

**Q06.038. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Direct writes to primary; use secondary for suitable reads.

**Q06.039. What guardrail would you introduce to avoid the same issue?**

**Answer:** Design explicit RPO and stale-read handling.

**Q06.040. What would your production validation criteria be?**

**Answer:** Primary write succeeds; secondary read behavior verified.

### 06.09 — Region failure and forced account failover

**Q06.041. What would you investigate first, and why?**

**Answer:** Asynchronous replication may lose unreplicated writes.

**Q06.042. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect last sync time, service health and application consistency requirements.

**Q06.043. What is your proposed recovery action or implementation approach?**

**Answer:** Authorize failover only after assessing loss; reconcile after recovery.

**Q06.044. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Test DR and maintain independent backups for critical data.

**Q06.045. What would you test before closing the incident or approving the design?**

**Answer:** Confirm new primary writes and data reconciliation against RPO.

### 06.10 — ZRS versus GRS for transactional workload

**Q06.046. What is your leading diagnosis or architectural concern?**

**Answer:** Zone resilience and regional DR address different failure domains.

**Q06.047. Which specific evidence would you collect before changing production?**

**Answer:** Compare regional SKU support, RPO/RTO and application read/write patterns.

**Q06.048. What corrective action or design choice would you recommend?**

**Answer:** Choose redundancy and DR strategy aligned to business need.

**Q06.049. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document zone and region failure scenarios separately.

**Q06.050. What acceptance test would prove the fix or design is effective?**

**Answer:** Exercise supported failover tests and recovery objectives.

### 06.11 — Lifecycle rule moves frequently read blobs to archive

**Q06.051. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Rule based on age/filters not true access pattern unless configured accordingly.

**Q06.052. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect policy filters, last access tracking and blob tier.

**Q06.053. How would you restore the intended behavior safely?**

**Answer:** Adjust rule and rehydrate required blobs with cost/latency planning.

**Q06.054. What would you change in the long-term platform design?**

**Answer:** Model access patterns and minimum retention charges.

**Q06.055. How would you demonstrate that the change actually worked?**

**Answer:** Test policy on sample prefix and retrieval SLA.

### 06.12 — Soft-deleted blob cannot be recovered as expected

**Q06.056. What is the most likely failure domain or design limitation?**

**Answer:** Protection settings/versioning/HNS behavior differ and retention may expire.

**Q06.057. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect delete time, version IDs, soft-delete configuration.

**Q06.058. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore supported version or recover from backup.

**Q06.059. What guardrail would you introduce to avoid the same issue?**

**Answer:** Enable suitable protection and periodic restore drills.

**Q06.060. What would your production validation criteria be?**

**Answer:** Recover representative deleted data within retention.

### 06.13 — Storage immutable policy blocks delete

**Q06.061. What would you investigate first, and why?**

**Answer:** WORM retention or legal hold prohibits mutation.

**Q06.062. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect container immutability and legal hold settings.

**Q06.063. What is your proposed recovery action or implementation approach?**

**Answer:** Use authorized retention process; do not bypass locked policy.

**Q06.064. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate immutable compliance data from mutable workloads.

**Q06.065. What would you test before closing the incident or approving the design?**

**Answer:** Verify prohibited delete fails and retention evidence exists.

### 06.14 — High latency under massive parallel requests

**Q06.066. What is your leading diagnosis or architectural concern?**

**Answer:** Account/partition limits or hot keys cause throttling.

**Q06.067. Which specific evidence would you collect before changing production?**

**Answer:** Inspect Transactions, SuccessE2ELatency, SuccessServerLatency and 503/500.

**Q06.068. What corrective action or design choice would you recommend?**

**Answer:** Use exponential backoff, partition workload and scale appropriately.

**Q06.069. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Load test realistic object naming and concurrency.

**Q06.070. What acceptance test would prove the fix or design is effective?**

**Answer:** Sustain throughput with bounded errors and latency.

### 06.15 — SMB Azure Files mount fails from on-prem

**Q06.071. How would you explain this behavior to the incident bridge or design review?**

**Answer:** TCP 445 blocked or identity/permissions incorrect.

**Q06.072. What would you inspect to confirm or disprove your explanation?**

**Answer:** Test port 445, DNS, SMB auth and share/NTFS permissions.

**Q06.073. How would you restore the intended behavior safely?**

**Answer:** Use private connectivity and supported identity-based SMB authorization.

**Q06.074. What would you change in the long-term platform design?**

**Answer:** Separate share-level RBAC and filesystem ACL governance.

**Q06.075. How would you demonstrate that the change actually worked?**

**Answer:** Mount and perform authorized file operation.

### 06.16 — Storage private endpoint still permits public access

**Q06.076. What is the most likely failure domain or design limitation?**

**Answer:** Private endpoint does not automatically disable public network access.

**Q06.077. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect publicNetworkAccess and network rule default action.

**Q06.078. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Disable public access after private paths proven.

**Q06.079. What guardrail would you introduce to avoid the same issue?**

**Answer:** Policy enforces private storage baseline.

**Q06.080. What would your production validation criteria be?**

**Answer:** Private client succeeds; external client denied.

### 06.17 — Cross-account copy fails with private endpoints

**Q06.081. What would you investigate first, and why?**

**Answer:** Copy operation may require source authorization and accessible endpoint for chosen copy method.

**Q06.082. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect source/destination SAS or Entra grants, copy status and network restrictions.

**Q06.083. What is your proposed recovery action or implementation approach?**

**Answer:** Use supported copy method or VNet-connected data movement agent.

**Q06.084. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Validate both endpoints and identities before migration.

**Q06.085. What would you test before closing the incident or approving the design?**

**Answer:** Copy and compare length/hash where supported.

### 06.18 — CMK storage encryption deployment fails

**Q06.086. What is your leading diagnosis or architectural concern?**

**Answer:** Storage MI lacks key wrap/unwrap access or vault settings incompatible.

**Q06.087. Which specific evidence would you collect before changing production?**

**Answer:** Inspect encryption config, identity and vault audit logs.

**Q06.088. What corrective action or design choice would you recommend?**

**Answer:** Grant required crypto role; fix key URI and supported vault settings.

**Q06.089. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Create key/identity before storage encryption association.

**Q06.090. What acceptance test would prove the fix or design is effective?**

**Answer:** New writes and historical reads succeed with intended key.

### 06.19 — Storage account key rotated unexpectedly

**Q06.091. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Clients still use old connection strings.

**Q06.092. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect key usage logs and dependency configurations.

**Q06.093. How would you restore the intended behavior safely?**

**Answer:** Switch clients to valid alternate key or MI; rotate in sequence.

**Q06.094. What would you change in the long-term platform design?**

**Answer:** Prefer Entra; two-key rotation runbook for exceptions.

**Q06.095. How would you demonstrate that the change actually worked?**

**Answer:** Old key invalid; all approved clients healthy.

### 06.20 — Blob replication not meeting DR requirement

**Q06.096. What is the most likely failure domain or design limitation?**

**Answer:** Object replication is asynchronous and has feature/configuration constraints.

**Q06.097. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect replication policy, versions, lag and destination objects.

**Q06.098. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct policy or use appropriate redundancy/backup strategy.

**Q06.099. What guardrail would you introduce to avoid the same issue?**

**Answer:** Measure real replication lag and recovery procedures.

**Q06.100. What would your production validation criteria be?**

**Answer:** Restore sample objects and reconcile expected RPO.

---

## 07 Private endpoint

**Configuration recall:** Target resource · subresource · subnet · IP · approval · DNS · network policies.

**Microsoft Learn:** [PE connectivity troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/private-link/troubleshoot-private-endpoint-connectivity-failure) · [PE DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)

20 production-style scenarios · 100 questions and answers.

### 07.01 — Approved PE but public DNS answer

**Q07.001. What is your leading diagnosis or architectural concern?**

**Answer:** Client resolver cannot see linked private DNS zone.

**Q07.002. Which specific evidence would you collect before changing production?**

**Answer:** Resolve normal service FQDN and CNAME chain from affected host.

**Q07.003. What corrective action or design choice would you recommend?**

**Answer:** Link correct zone or configure conditional forwarding.

**Q07.004. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Centralize DNS and deploy zone groups with PE.

**Q07.005. What acceptance test would prove the fix or design is effective?**

**Answer:** FQDN returns endpoint NIC IP; service call succeeds.

### 07.02 — PE resolves private IP but TCP times out

**Q07.006. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Routing, NSG policy or firewall blocks private path.

**Q07.007. What would you inspect to confirm or disprove your explanation?**

**Answer:** Check effective routes, network policy settings and TCP test.

**Q07.008. How would you restore the intended behavior safely?**

**Answer:** Correct route/NSG/firewall; preserve supported PE policy configuration.

**Q07.009. What would you change in the long-term platform design?**

**Answer:** Validate from each consumer subnet before public disable.

**Q07.010. How would you demonstrate that the change actually worked?**

**Answer:** TCP and authenticated application operation succeed.

### 07.03 — PE created for wrong subresource

**Q07.011. What is the most likely failure domain or design limitation?**

**Answer:** Service supports separate endpoints per API type.

**Q07.012. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect groupId and client target hostname.

**Q07.013. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Create required subresource PE and DNS zone.

**Q07.014. What guardrail would you introduce to avoid the same issue?**

**Answer:** Maintain per-service subresource inventory.

**Q07.015. What would your production validation criteria be?**

**Answer:** Required API resolves private and completes operation.

### 07.04 — Cross-subscription PE stuck Pending

**Q07.016. What would you investigate first, and why?**

**Answer:** Resource owner approval missing or provider permissions insufficient.

**Q07.017. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect privateEndpointConnections state on target resource.

**Q07.018. What is your proposed recovery action or implementation approach?**

**Answer:** Request target owner approval through governed process.

**Q07.019. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate creator and approver responsibilities in IaC workflow.

**Q07.020. What would you test before closing the incident or approving the design?**

**Answer:** Approved connection and successful private access.

### 07.05 — On-prem client cannot reach PE

**Q07.021. What is your leading diagnosis or architectural concern?**

**Answer:** ER/VPN route or hybrid DNS path missing.

**Q07.022. Which specific evidence would you collect before changing production?**

**Answer:** Check advertised prefixes, routing and on-prem DNS forwarding.

**Q07.023. What corrective action or design choice would you recommend?**

**Answer:** Advertise/reach PE subnet and forward service public zone to resolver.

**Q07.024. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Hybrid routing and DNS designed together.

**Q07.025. What acceptance test would prove the fix or design is effective?**

**Answer:** On-prem FQDN and application traffic succeed.

### 07.06 — PE on hub accessible from one spoke only

**Q07.026. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Peering is nontransitive or route/zone link differs.

**Q07.027. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect spoke peerings, UDR and DNS links.

**Q07.028. How would you restore the intended behavior safely?**

**Answer:** Provide supported hub-spoke routing and resolution per spoke.

**Q07.029. What would you change in the long-term platform design?**

**Answer:** Use connectivity matrix across trust domains.

**Q07.030. How would you demonstrate that the change actually worked?**

**Answer:** Both intended spokes connect; isolated spoke denied.

### 07.07 — Firewall inspection bypassed for PE

**Q07.031. What is the most likely failure domain or design limitation?**

**Answer:** Specific endpoint route can beat default UDR.

**Q07.032. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect effective routes and endpoint network policy.

**Q07.033. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Enable supported PE route policies and appropriate specific UDRs; ensure symmetry.

**Q07.034. What guardrail would you introduce to avoid the same issue?**

**Answer:** Design inspection explicitly, not just 0/0 route.

**Q07.035. What would your production validation criteria be?**

**Answer:** Traffic logs show intended firewall path in both directions.

### 07.08 — Deleting PE removes DNS entry used by another

**Q07.036. What would you investigate first, and why?**

**Answer:** Multiple endpoints/zone groups manage same record name.

**Q07.037. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect zone groups, record ownership and live NIC IPs.

**Q07.038. What is your proposed recovery action or implementation approach?**

**Answer:** Restore intended record using correct ownership model.

**Q07.039. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Avoid conflicting automated DNS ownership for same name.

**Q07.040. What would you test before closing the incident or approving the design?**

**Answer:** Resolve service from all affected networks after cleanup.

### 07.09 — PE created in isolated region but target elsewhere

**Q07.041. What is your leading diagnosis or architectural concern?**

**Answer:** PE location follows VNet; service target support may vary.

**Q07.042. Which specific evidence would you collect before changing production?**

**Answer:** Check target type, location and connectivity support.

**Q07.043. What corrective action or design choice would you recommend?**

**Answer:** Deploy PE in supported consumer VNet with correct target.

**Q07.044. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Separate resource location from network endpoint location in design.

**Q07.045. What acceptance test would prove the fix or design is effective?**

**Answer:** Private DNS and data operation succeed.

### 07.10 — Static PE IP request fails

**Q07.046. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Chosen IP reserved/in use or group member configuration invalid.

**Q07.047. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect subnet free addresses and private link resource group/member IDs.

**Q07.048. How would you restore the intended behavior safely?**

**Answer:** Allocate valid supported static IP or use dynamic allocation.

**Q07.049. What would you change in the long-term platform design?**

**Answer:** IPAM and endpoint capacity planning.

**Q07.050. How would you demonstrate that the change actually worked?**

**Answer:** NIC address matches approved IP and DNS.

### 07.11 — PE consumes all subnet IPs

**Q07.051. What is the most likely failure domain or design limitation?**

**Answer:** Subnet capacity exhausted by endpoints and Azure reservations.

**Q07.052. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect subnet usage and failed provisioning details.

**Q07.053. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Expand via supported subnet design or create dedicated subnet.

**Q07.054. What guardrail would you introduce to avoid the same issue?**

**Answer:** Forecast endpoint count and avoid tiny shared subnets.

**Q07.055. What would your production validation criteria be?**

**Answer:** New PE provisions without affecting existing connections.

### 07.12 — PE doesn't replace authorization

**Q07.056. What would you investigate first, and why?**

**Answer:** Network path available but data request lacks rights.

**Q07.057. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect service 401/403 and caller identity.

**Q07.058. What is your proposed recovery action or implementation approach?**

**Answer:** Grant minimal data-plane role or supported authentication.

**Q07.059. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Treat private connectivity and identity as independent controls.

**Q07.060. What would you test before closing the incident or approving the design?**

**Answer:** Authorized caller succeeds; unauthorized caller on same subnet fails.

### 07.13 — PE to App Service cannot support outgoing SQL by itself

**Q07.061. What is your leading diagnosis or architectural concern?**

**Answer:** App Service PE is inbound only.

**Q07.062. Which specific evidence would you collect before changing production?**

**Answer:** Inspect app VNet integration and outbound DNS.

**Q07.063. What corrective action or design choice would you recommend?**

**Answer:** Configure outbound VNet integration to reach SQL PE.

**Q07.064. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design separate inbound and outbound subnets.

**Q07.065. What acceptance test would prove the fix or design is effective?**

**Answer:** Private inbound app and private SQL connection both work.

### 07.14 — PE public access still enabled

**Q07.066. How would you explain this behavior to the incident bridge or design review?**

**Answer:** PE is additive, not public access kill switch.

**Q07.067. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect target public access setting and firewall.

**Q07.068. How would you restore the intended behavior safely?**

**Answer:** Disable/restrict public after private validation.

**Q07.069. What would you change in the long-term platform design?**

**Answer:** Policy baseline and negative external tests.

**Q07.070. How would you demonstrate that the change actually worked?**

**Answer:** Internet access denied; approved network works.

### 07.15 — PE connection rejected after resource recreation

**Q07.071. What is the most likely failure domain or design limitation?**

**Answer:** Old resource ID or private connection association stale.

**Q07.072. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect target ID, connection status and deployment history.

**Q07.073. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Recreate or reconnect endpoint to intended resource with approval.

**Q07.074. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protect service lifecycle and update dependent endpoints.

**Q07.075. What would your production validation criteria be?**

**Answer:** New PE connection Approved; old DNS removed.

### 07.16 — Private DNS resolves multiple endpoint IPs intermittently

**Q07.076. What would you investigate first, and why?**

**Answer:** Different clients may reach only one returned private IP.

**Q07.077. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect A record set, endpoint routes and resolver scope.

**Q07.078. What is your proposed recovery action or implementation approach?**

**Answer:** Use DNS architecture matching reachable endpoints; remove conflicting records.

**Q07.079. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Avoid publishing unreachable IPs into shared zones.

**Q07.080. What would you test before closing the incident or approving the design?**

**Answer:** Repeat DNS/connectivity from each region and spoke.

### 07.17 — Client connects directly to PE IP and TLS fails

**Q07.081. What is your leading diagnosis or architectural concern?**

**Answer:** Hostname validation and service routing require normal FQDN.

**Q07.082. Which specific evidence would you collect before changing production?**

**Answer:** Inspect SNI/Host and certificate error.

**Q07.083. What corrective action or design choice would you recommend?**

**Answer:** Use normal service hostname resolved privately.

**Q07.084. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Standardize DNS instead of hard-coded endpoint IPs.

**Q07.085. What acceptance test would prove the fix or design is effective?**

**Answer:** TLS hostname verification succeeds without override.

### 07.18 — Endpoint approval succeeds but target service disabled

**Q07.086. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Connection state doesn't imply service application health.

**Q07.087. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect service health, endpoint status and authenticated call.

**Q07.088. How would you restore the intended behavior safely?**

**Answer:** Restore target service or correct service configuration.

**Q07.089. What would you change in the long-term platform design?**

**Answer:** Monitor both PE and service data plane.

**Q07.090. How would you demonstrate that the change actually worked?**

**Answer:** Synthetic operation succeeds, not just TCP.

### 07.19 — Third-party Private Link Service consumer connection fails

**Q07.091. What is the most likely failure domain or design limitation?**

**Answer:** Provider-side load balancer/proxy or approval config invalid.

**Q07.092. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect provider connection, visibility, NAT IPs and backend health.

**Q07.093. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Coordinate provider approval and backend configuration.

**Q07.094. What guardrail would you introduce to avoid the same issue?**

**Answer:** Define provider/consumer ownership and escalation.

**Q07.095. What would your production validation criteria be?**

**Answer:** End-to-end application call from consumer succeeds.

### 07.20 — Private endpoint migration causes stale DNS cache

**Q07.096. What would you investigate first, and why?**

**Answer:** Clients retain prior public/old private answer.

**Q07.097. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare authoritative answer, TTL and runtime cache.

**Q07.098. What is your proposed recovery action or implementation approach?**

**Answer:** Refresh resolver/app caches in controlled rollout; retain old path as needed.

**Q07.099. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Plan TTL and phased migration.

**Q07.100. What would you test before closing the incident or approving the design?**

**Answer:** Resolve and connect from all client runtime instances.

---

## 08 Service endpoint

**Configuration recall:** Source subnet · supported service endpoint · destination firewall · optional endpoint policy.

**Microsoft Learn:** [Storage network security FAQ](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-storage/blobs/networking/storage-network-security-faq)

20 production-style scenarios · 100 questions and answers.

### 08.01 — Service endpoint enabled but storage still denied

**Q08.001. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Endpoint does not automatically add target network rule.

**Q08.002. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect subnet endpoint and storage virtual network rules.

**Q08.003. How would you restore the intended behavior safely?**

**Answer:** Add exact allowed subnet to storage firewall.

**Q08.004. What would you change in the long-term platform design?**

**Answer:** Deploy source endpoint and target rule together.

**Q08.005. How would you demonstrate that the change actually worked?**

**Answer:** Allowed subnet reads; nonallowed subnet denied.

### 08.02 — Private-only requirement proposed with service endpoint

**Q08.006. What is the most likely failure domain or design limitation?**

**Answer:** Service endpoint still uses public service IP.

**Q08.007. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Review requirement for private IP/public access disabled.

**Q08.008. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Choose PE if private IP and disabled public endpoint required.

**Q08.009. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document endpoint type and threat model.

**Q08.010. What would your production validation criteria be?**

**Answer:** DNS and network tests demonstrate required access model.

### 08.03 — On-prem host tries service endpoint over VPN

**Q08.011. What would you investigate first, and why?**

**Answer:** Service endpoint identity is tied to Azure subnet source.

**Q08.012. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect source path and target firewall logs.

**Q08.013. What is your proposed recovery action or implementation approach?**

**Answer:** Use PE with hybrid DNS/routing or supported public access policy.

**Q08.014. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Do not treat VPN as extension of service endpoint identity.

**Q08.015. What would you test before closing the incident or approving the design?**

**Answer:** On-prem accesses target through approved path.

### 08.04 — Storage traffic bypasses forced-tunnel firewall

**Q08.016. What is your leading diagnosis or architectural concern?**

**Answer:** Service endpoint routes may direct traffic to service instead of NVA.

**Q08.017. Which specific evidence would you collect before changing production?**

**Answer:** Inspect effective routes and service endpoint next hop.

**Q08.018. What corrective action or design choice would you recommend?**

**Answer:** Use PE with deliberate routing or firewall-based endpoint design.

**Q08.019. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Choose inspection architecture before enabling endpoint.

**Q08.020. What acceptance test would prove the fix or design is effective?**

**Answer:** Verify actual next hop and firewall evidence.

### 08.05 — Service endpoint configured for wrong service

**Q08.021. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Service endpoint service type doesn't match resource.

**Q08.022. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect subnet serviceEndpoints and target service.

**Q08.023. How would you restore the intended behavior safely?**

**Answer:** Enable correct supported service endpoint.

**Q08.024. What would you change in the long-term platform design?**

**Answer:** Generate subnet config from approved service inventory.

**Q08.025. How would you demonstrate that the change actually worked?**

**Answer:** Expected endpoint route and data-plane access exist.

### 08.06 — Storage cross-region endpoint behavior differs

**Q08.026. What is the most likely failure domain or design limitation?**

**Answer:** Microsoft.Storage and Microsoft.Storage.Global differ in coverage.

**Q08.027. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect endpoint type, account regions and current service support.

**Q08.028. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use appropriate supported endpoint type and firewall rules.

**Q08.029. What guardrail would you introduce to avoid the same issue?**

**Answer:** Plan cross-region storage access explicitly.

**Q08.030. What would your production validation criteria be?**

**Answer:** Access intended regional and DR account from subnet.

### 08.07 — Endpoint change interrupts existing sessions

**Q08.031. What would you investigate first, and why?**

**Answer:** Source identity/path changes when enabling endpoint.

**Q08.032. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect active connection errors and effective route transition.

**Q08.033. What is your proposed recovery action or implementation approach?**

**Answer:** Schedule endpoint rollout; reconnect clients as required.

**Q08.034. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Canary subnet and change window.

**Q08.035. What would you test before closing the incident or approving the design?**

**Answer:** Long-running and new connection tests pass.

### 08.08 — Subnet allowed but identity unauthorized

**Q08.036. What is your leading diagnosis or architectural concern?**

**Answer:** Firewall admission does not provide data-plane authorization.

**Q08.037. Which specific evidence would you collect before changing production?**

**Answer:** Inspect service auth error and identity/SAS.

**Q08.038. What corrective action or design choice would you recommend?**

**Answer:** Grant minimum data role or supported SAS.

**Q08.039. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Independent network and IAM checks.

**Q08.040. What acceptance test would prove the fix or design is effective?**

**Answer:** Allowed identity succeeds; unauthorized one denied.

### 08.09 — Multiple storage accounts all accessible from subnet

**Q08.041. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Subnet service endpoint alone doesn't limit destinations.

**Q08.042. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect endpoint policy support and account firewall configurations.

**Q08.043. How would you restore the intended behavior safely?**

**Answer:** Use storage service endpoint policy where applicable and least-privilege auth.

**Q08.044. What would you change in the long-term platform design?**

**Answer:** Prevent data exfil with destination allowlist design.

**Q08.045. How would you demonstrate that the change actually worked?**

**Answer:** Approved account accessible; unapproved account blocked by policy.

### 08.10 — Subnet moved/recreated breaks account firewall access

**Q08.046. What is the most likely failure domain or design limitation?**

**Answer:** Virtual network rule references subnet resource ID.

**Q08.047. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare old/new subnet IDs and firewall rules.

**Q08.048. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Update target rule and endpoint configuration.

**Q08.049. What guardrail would you introduce to avoid the same issue?**

**Answer:** IaC dependency and migration plan.

**Q08.050. What would your production validation criteria be?**

**Answer:** New subnet allowed; stale reference removed.

### 08.11 — App Service inbound restriction needs service endpoint

**Q08.051. What would you investigate first, and why?**

**Answer:** App access restriction and source subnet endpoint must align.

**Q08.052. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect Microsoft.Web endpoint on source and app access restrictions.

**Q08.053. What is your proposed recovery action or implementation approach?**

**Answer:** Enable supported endpoint and add VNet rule.

**Q08.054. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use PE for genuinely private inbound access where appropriate.

**Q08.055. What would you test before closing the incident or approving the design?**

**Answer:** Allowed subnet HTTP success; others denied.

### 08.12 — Storage network rule added before endpoint exists

**Q08.056. What is your leading diagnosis or architectural concern?**

**Answer:** Rule creation or state may be invalid until source configured.

**Q08.057. Which specific evidence would you collect before changing production?**

**Answer:** Inspect virtual network rule state and subnet service endpoint.

**Q08.058. What corrective action or design choice would you recommend?**

**Answer:** Configure endpoint first or use supported deferred validation flow.

**Q08.059. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Order IaC dependencies explicitly.

**Q08.060. What acceptance test would prove the fix or design is effective?**

**Answer:** Target rule healthy and access succeeds.

### 08.13 — Service endpoint changes DNS expected private result

**Q08.061. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Endpoint does not change service public DNS answer to private IP.

**Q08.062. What would you inspect to confirm or disprove your explanation?**

**Answer:** Resolve service FQDN and inspect effective routes.

**Q08.063. How would you restore the intended behavior safely?**

**Answer:** Keep normal FQDN; use PE if private DNS/IP required.

**Q08.064. What would you change in the long-term platform design?**

**Answer:** Teach distinction between service route and DNS.

**Q08.065. How would you demonstrate that the change actually worked?**

**Answer:** Public answer with approved service endpoint access succeeds.

### 08.14 — Spoke subnet cannot inherit hub service endpoint

**Q08.066. What is the most likely failure domain or design limitation?**

**Answer:** Endpoint is configured per source subnet, not inherited through peering.

**Q08.067. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect actual initiating subnet endpoint.

**Q08.068. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Enable endpoint on actual subnet or redesign through firewall subnet.

**Q08.069. What guardrail would you introduce to avoid the same issue?**

**Answer:** Track source subnet identities explicitly.

**Q08.070. What would your production validation criteria be?**

**Answer:** Access works only from configured approved source.

### 08.15 — Storage endpoint policy denies DR account

**Q08.071. What would you investigate first, and why?**

**Answer:** Policy allowed resource list missing secondary account.

**Q08.072. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect service endpoint policy definitions and destination.

**Q08.073. What is your proposed recovery action or implementation approach?**

**Answer:** Add approved DR account through change control.

**Q08.074. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Include failover targets in exfiltration allowlists.

**Q08.075. What would you test before closing the incident or approving the design?**

**Answer:** DR access succeeds; unrelated account denied.

### 08.16 — Service endpoint configured but public access disabled

**Q08.076. What is your leading diagnosis or architectural concern?**

**Answer:** Selected-network public endpoint access is unavailable when public network disabled.

**Q08.077. Which specific evidence would you collect before changing production?**

**Answer:** Check target publicNetworkAccess and endpoint model.

**Q08.078. What corrective action or design choice would you recommend?**

**Answer:** Use PE; or selected networks only if policy permits.

**Q08.079. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Never mix incompatible network requirements.

**Q08.080. What acceptance test would prove the fix or design is effective?**

**Answer:** Approved model passes private/public negative tests.

### 08.17 — Third-party VM in same subnet can reach target network

**Q08.081. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Service endpoint identifies subnet, not individual workload.

**Q08.082. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect subnet membership and service data access logs.

**Q08.083. How would you restore the intended behavior safely?**

**Answer:** Separate sensitive workloads into dedicated subnet; tighten IAM.

**Q08.084. What would you change in the long-term platform design?**

**Answer:** Align subnet boundaries with trust domains.

**Q08.085. How would you demonstrate that the change actually worked?**

**Answer:** Untrusted VM denied by network or data authorization.

### 08.18 — Endpoint removal planned with active workload

**Q08.086. What is the most likely failure domain or design limitation?**

**Answer:** Target firewall may deny source once endpoint removed.

**Q08.087. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inventory dependent target rules and sessions.

**Q08.088. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Migrate to PE or other approved access first.

**Q08.089. What guardrail would you introduce to avoid the same issue?**

**Answer:** Dual-path controlled transition and rollback plan.

**Q08.090. What would your production validation criteria be?**

**Answer:** Workload continues after endpoint removal; old rule cleaned.

### 08.19 — Service endpoint is not available for target provider

**Q08.091. What would you investigate first, and why?**

**Answer:** Not every Azure service supports service endpoints.

**Q08.092. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review provider networking capabilities.

**Q08.093. What is your proposed recovery action or implementation approach?**

**Answer:** Use supported Private Link or alternate restricted connectivity.

**Q08.094. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Select services using supported network controls.

**Q08.095. What would you test before closing the incident or approving the design?**

**Answer:** Test target access against approved network architecture.

### 08.20 — Endpoint policy and storage firewall both configured

**Q08.096. What is your leading diagnosis or architectural concern?**

**Answer:** Outbound destination policy and inbound account admission are different.

**Q08.097. Which specific evidence would you collect before changing production?**

**Answer:** Inspect source subnet policy and target network rule.

**Q08.098. What corrective action or design choice would you recommend?**

**Answer:** Correct whichever gate denies access without broadening other.

**Q08.099. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Defense-in-depth for egress and target admission.

**Q08.100. What acceptance test would prove the fix or design is effective?**

**Answer:** Approved source/account works; cross-combinations denied.

---

## 09 Private DNS

**Configuration recall:** Private zone · records · VNet links · forwarders · zone groups.

**Microsoft Learn:** [Private endpoint DNS zones](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns) · [DNS troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/dns/dns-troubleshoot)

20 production-style scenarios · 100 questions and answers.

### 09.01 — Storage public FQDN resolves public in spoke

**Q09.001. What is the most likely failure domain or design limitation?**

**Answer:** Private zone linked only to hub and spoke uses Azure DNS directly.

**Q09.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect VNet links and client configured resolver.

**Q09.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Link spoke or route DNS through hub resolver architecture.

**Q09.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Choose direct links or central resolver explicitly.

**Q09.005. What would your production validation criteria be?**

**Answer:** Resolve normal hostname to expected PE IP from spoke.

### 09.02 — Private zone link exists but VM uses custom DNS

**Q09.006. What would you investigate first, and why?**

**Answer:** Custom server does not forward to Azure resolver.

**Q09.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect resolv.conf/ipconfig and conditional forwarders.

**Q09.008. What is your proposed recovery action or implementation approach?**

**Answer:** Forward service namespace to suitable Azure DNS/Private Resolver path.

**Q09.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Standardize DNS forwarding across VNets.

**Q09.010. What would you test before closing the incident or approving the design?**

**Answer:** Query custom resolver returns private IP.

### 09.03 — Zone created for public service domain

**Q09.011. What is your leading diagnosis or architectural concern?**

**Answer:** Shadow zone may override public records and cause NXDOMAIN.

**Q09.012. Which specific evidence would you collect before changing production?**

**Answer:** Inspect authoritative zone names and CNAME chain.

**Q09.013. What corrective action or design choice would you recommend?**

**Answer:** Use documented privatelink zone names; remove unintended shadow zone.

**Q09.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Approved DNS zone catalog per service.

**Q09.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Private resource and unrelated public service both resolve correctly.

### 09.04 — Private zone missing A record

**Q09.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** PE zone group absent or provisioning failed.

**Q09.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect zone group and record set against NIC IP.

**Q09.018. How would you restore the intended behavior safely?**

**Answer:** Associate zone group or create governed record.

**Q09.019. What would you change in the long-term platform design?**

**Answer:** Automate PE DNS with appropriate ownership.

**Q09.020. How would you demonstrate that the change actually worked?**

**Answer:** Resolve expected private IP and connect.

### 09.05 — On-prem DNS points directly to 168.63.129.16

**Q09.021. What is the most likely failure domain or design limitation?**

**Answer:** Azure platform DNS IP is not an on-prem reachable DNS service.

**Q09.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect forwarding target and hybrid network.

**Q09.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Forward to Private Resolver inbound IP or Azure DNS forwarder.

**Q09.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Deploy redundant hybrid resolution path.

**Q09.025. What would your production validation criteria be?**

**Answer:** On-prem DNS query succeeds over VPN/ER.

### 09.06 — Two storage accounts same private zone

**Q09.026. What would you investigate first, and why?**

**Answer:** One zone can contain distinct names; missing entry affects specific account.

**Q09.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** List account A records and PE zone groups.

**Q09.028. What is your proposed recovery action or implementation approach?**

**Answer:** Add appropriate distinct record/zone group.

**Q09.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Shared private zone per service namespace, governed record ownership.

**Q09.030. What would you test before closing the incident or approving the design?**

**Answer:** Both accounts resolve to their own private IPs.

### 09.07 — Public PaaS without PE returns NXDOMAIN

**Q09.031. What is your leading diagnosis or architectural concern?**

**Answer:** Linked authoritative private zone lacks record for relevant name.

**Q09.032. Which specific evidence would you collect before changing production?**

**Answer:** Inspect CNAME path and resolver fallback configuration.

**Q09.033. What corrective action or design choice would you recommend?**

**Answer:** Use supported fallback-to-internet where appropriate or explicit resolution architecture.

**Q09.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design mixed private/public name resolution consciously.

**Q09.035. What acceptance test would prove the fix or design is effective?**

**Answer:** Private targets resolve privately and approved public names resolve normally.

### 09.08 — VM auto-registration expected for PE

**Q09.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** VNet autoregistration targets supported VM host records, not PE DNS automation.

**Q09.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect VNet link registration and PE zone group.

**Q09.038. How would you restore the intended behavior safely?**

**Answer:** Use PE zone group for PaaS records.

**Q09.039. What would you change in the long-term platform design?**

**Answer:** Separate VM internal namespace from service private zones.

**Q09.040. How would you demonstrate that the change actually worked?**

**Answer:** VM name and PE service name resolve as designed.

### 09.09 — DNS record still points to old PE after redeploy

**Q09.041. What is the most likely failure domain or design limitation?**

**Answer:** Manual stale A record or cache.

**Q09.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare A record, PE NIC IP and TTL.

**Q09.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Update via governed zone group and refresh caches.

**Q09.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Avoid hard-coded IP records where automation supported.

**Q09.045. What would your production validation criteria be?**

**Answer:** Repeated runtime DNS queries use current endpoint IP.

### 09.10 — Private DNS cross-subscription link denied

**Q09.046. What would you investigate first, and why?**

**Answer:** Insufficient permissions to zone or VNet link operations.

**Q09.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect Activity Log and resource IDs.

**Q09.048. What is your proposed recovery action or implementation approach?**

**Answer:** Delegate exact DNS/link permissions across subscriptions.

**Q09.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Central DNS team owns zones with controlled link automation.

**Q09.050. What would you test before closing the incident or approving the design?**

**Answer:** Link succeeds without broad Contributor grants.

### 09.11 — Spoke DNS resolution works but target unreachable

**Q09.051. What is your leading diagnosis or architectural concern?**

**Answer:** DNS is correct; route/NSG/service path independent.

**Q09.052. Which specific evidence would you collect before changing production?**

**Answer:** Confirm A record then TCP and effective routes.

**Q09.053. What corrective action or design choice would you recommend?**

**Answer:** Correct network reachability or service authorization.

**Q09.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Validate DNS, transport, TLS and auth separately.

**Q09.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Full API operation succeeds.

### 09.12 — Same private namespace duplicated in two subscriptions

**Q09.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Different authoritative data sets cause inconsistent answers.

**Q09.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inventory duplicate zones and VNet links.

**Q09.058. How would you restore the intended behavior safely?**

**Answer:** Consolidate or deliberately isolate zones by resolution boundary.

**Q09.059. What would you change in the long-term platform design?**

**Answer:** Centralize shared namespace ownership.

**Q09.060. How would you demonstrate that the change actually worked?**

**Answer:** Clients in each intended network resolve correct endpoint.

### 09.13 — DNS queries intermittently fail after adding forwarding

**Q09.061. What is the most likely failure domain or design limitation?**

**Answer:** Forwarding loop or overloaded DNS servers.

**Q09.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Trace query path and server logs; compare timeout patterns.

**Q09.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Remove loop and provide healthy recursive endpoints.

**Q09.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document delegation and forwarding direction.

**Q09.065. What would your production validation criteria be?**

**Answer:** Repeated queries across resolvers meet latency target.

### 09.14 — TTL set extremely high during endpoint migration

**Q09.066. What would you investigate first, and why?**

**Answer:** Clients keep stale IP until cache expiry.

**Q09.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect record TTL and runtime DNS cache.

**Q09.068. What is your proposed recovery action or implementation approach?**

**Answer:** Lower TTL ahead of cutover; retain old route until expiration.

**Q09.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Plan DNS changes with rollback window.

**Q09.070. What would you test before closing the incident or approving the design?**

**Answer:** Clients converge on new endpoint; no old IP requests after window.

### 09.15 — Private DNS zone linked to VNet but link pending

**Q09.071. What is your leading diagnosis or architectural concern?**

**Answer:** VNet link not fully provisioned or conflict exists.

**Q09.072. Which specific evidence would you collect before changing production?**

**Answer:** Inspect link provisioning state and overlapping zone links.

**Q09.073. What corrective action or design choice would you recommend?**

**Answer:** Resolve link conflict and retry.

**Q09.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** IaC waits for successful link before service rollout.

**Q09.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Query from linked VNet succeeds.

### 09.16 — Private DNS record deleted by another deployment

**Q09.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Automation ownership conflict.

**Q09.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Review Activity Log and Terraform state/zone group ownership.

**Q09.078. How would you restore the intended behavior safely?**

**Answer:** Restore record and remove competing ownership.

**Q09.079. What would you change in the long-term platform design?**

**Answer:** Single source of truth per DNS record lifecycle.

**Q09.080. How would you demonstrate that the change actually worked?**

**Answer:** Subsequent plans do not delete unrelated records.

### 09.17 — Reverse lookup doesn't return PE hostname

**Q09.081. What is the most likely failure domain or design limitation?**

**Answer:** PTR zones and forward A records are independent.

**Q09.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect reverse zone presence and client expectations.

**Q09.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Create approved PTR if needed; keep service FQDN for TLS.

**Q09.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Do not rely on reverse lookup for service identity.

**Q09.085. What would your production validation criteria be?**

**Answer:** Forward lookup and TLS validation succeed.

### 09.18 — Private DNS query via corporate resolver gives different result than Azure

**Q09.086. What would you investigate first, and why?**

**Answer:** Split horizon or conditional forwarding inconsistency.

**Q09.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare dig/nslookup against each resolver and CNAME chain.

**Q09.088. What is your proposed recovery action or implementation approach?**

**Answer:** Align forwarding rules with intended private zones.

**Q09.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Define resolver hierarchy and query ownership.

**Q09.090. What would you test before closing the incident or approving the design?**

**Answer:** Consistent private answers from approved networks.

### 09.19 — DNS zone record points to DR region but app fails

**Q09.091. What is your leading diagnosis or architectural concern?**

**Answer:** DNS changed before endpoint/network/backend ready.

**Q09.092. Which specific evidence would you collect before changing production?**

**Answer:** Inspect regional PE approval, routing and service health.

**Q09.093. What corrective action or design choice would you recommend?**

**Answer:** Bring DR dependencies online before DNS cutover.

**Q09.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Orchestrated failover with health gates.

**Q09.095. What acceptance test would prove the fix or design is effective?**

**Answer:** Application reaches DR data service within RTO.

### 09.20 — Private DNS zone deletion disrupts dozens of PEs

**Q09.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Shared DNS is critical control-plane dependency.

**Q09.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inventory links, records and affected services.

**Q09.098. How would you restore the intended behavior safely?**

**Answer:** Restore zone, records and zone groups from IaC.

**Q09.099. What would you change in the long-term platform design?**

**Answer:** Deletion protection and separate privileged roles.

**Q09.100. How would you demonstrate that the change actually worked?**

**Answer:** All representative service names resolve and connect.

---

## 10 App Service

**Configuration recall:** App · plan · runtime · settings · slots · identity · ingress / egress.

**Microsoft Learn:** [App Service network features](https://learn.microsoft.com/en-us/azure/app-service/networking-features) · [VNet integration](https://learn.microsoft.com/en-us/azure/app-service-web/web-sites-integrate-with-vnet) · [Private endpoints](https://learn.microsoft.com/en-us/azure/app-service/networking/private-endpoint)

20 production-style scenarios · 100 questions and answers.

### 10.01 — App returns 503 immediately after deployment

**Q10.001. What would you investigate first, and why?**

**Answer:** Worker startup failure, resource exhaustion or unavailable app.

**Q10.002. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review deployment logs, App Service diagnostics, HTTP 5xx and container logs.

**Q10.003. What is your proposed recovery action or implementation approach?**

**Answer:** Roll back release; correct startup/runtime config.

**Q10.004. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use staging slot and health-gated deployment.

**Q10.005. What would you test before closing the incident or approving the design?**

**Answer:** Successful startup and synthetic requests under load.

### 10.02 — App can access public SQL but fails private SQL

**Q10.006. What is your leading diagnosis or architectural concern?**

**Answer:** Outbound VNet integration or private DNS missing.

**Q10.007. Which specific evidence would you collect before changing production?**

**Answer:** Run DNS/TCP checks from app console and inspect integration.

**Q10.008. What corrective action or design choice would you recommend?**

**Answer:** Integrate supported delegated subnet; configure DNS and route.

**Q10.009. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Provision outbound network before application release.

**Q10.010. What acceptance test would prove the fix or design is effective?**

**Answer:** App executes SQL query using private address.

### 10.03 — App has PE but still reachable from internet

**Q10.011. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Private endpoint is inbound path; public access setting independent.

**Q10.012. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect publicNetworkAccess and access restrictions.

**Q10.013. How would you restore the intended behavior safely?**

**Answer:** Disable public access where required.

**Q10.014. What would you change in the long-term platform design?**

**Answer:** Policy and private ingress validation.

**Q10.015. How would you demonstrate that the change actually worked?**

**Answer:** External request denied; private request succeeds.

### 10.04 — SCM deployment fails after disabling public access

**Q10.016. What is the most likely failure domain or design limitation?**

**Answer:** Build agent cannot resolve/reach SCM endpoint.

**Q10.017. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Resolve app.scm.azurewebsites.net from agent; check private zone SCM record.

**Q10.018. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use VNet-connected agent and correct SCM DNS.

**Q10.019. What guardrail would you introduce to avoid the same issue?**

**Answer:** Include deployment path in private app design.

**Q10.020. What would your production validation criteria be?**

**Answer:** Deploy artifact via private SCM endpoint.

### 10.05 — Slot swap breaks production connection strings

**Q10.021. What would you investigate first, and why?**

**Answer:** Nonsticky environment settings may swap with code.

**Q10.022. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect slot setting flags and swap activity.

**Q10.023. What is your proposed recovery action or implementation approach?**

**Answer:** Mark environment-specific settings sticky; correct production config.

**Q10.024. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Maintain slot parity and configuration contract.

**Q10.025. What would you test before closing the incident or approving the design?**

**Answer:** Swap test verifies production DB and staging DB isolation.

### 10.06 — Scale-out fails despite high CPU

**Q10.026. What is your leading diagnosis or architectural concern?**

**Answer:** Plan limits, quotas, autoscale thresholds or IP capacity.

**Q10.027. Which specific evidence would you collect before changing production?**

**Answer:** Inspect plan metrics, autoscale logs and subnet free IPs.

**Q10.028. What corrective action or design choice would you recommend?**

**Answer:** Adjust scale settings/plan/subnet capacity; address quota.

**Q10.029. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Capacity test including transient scale IP demand.

**Q10.030. What acceptance test would prove the fix or design is effective?**

**Answer:** Instance count rises and latency meets objective.

### 10.07 — Intermittent outbound connection timeout

**Q10.031. How would you explain this behavior to the incident bridge or design review?**

**Answer:** SNAT port exhaustion or downstream overload.

**Q10.032. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect App Service SNAT diagnostics and connection patterns.

**Q10.033. How would you restore the intended behavior safely?**

**Answer:** Reuse connections; introduce NAT Gateway with appropriate routing if needed.

**Q10.034. What would you change in the long-term platform design?**

**Answer:** Connection pooling and load test outbound dependencies.

**Q10.035. How would you demonstrate that the change actually worked?**

**Answer:** Concurrent outbound calls succeed without exhaustion.

### 10.08 — App uses unexpected public egress IP

**Q10.036. What is the most likely failure domain or design limitation?**

**Answer:** Default app egress or integration routing not forced to intended NAT.

**Q10.037. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect outbound routing settings, NAT association and external observed IP.

**Q10.038. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Enable appropriate all-traffic routing and NAT on integration subnet.

**Q10.039. What guardrail would you introduce to avoid the same issue?**

**Answer:** Define stable egress architecture and allowlists.

**Q10.040. What would your production validation criteria be?**

**Answer:** External endpoint observes approved egress IP.

### 10.09 — Custom domain TLS fails after DNS change

**Q10.041. What would you investigate first, and why?**

**Answer:** Certificate binding, hostname verification or DNS points wrong endpoint.

**Q10.042. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect CNAME/A/TXT, binding and served cert.

**Q10.043. What is your proposed recovery action or implementation approach?**

**Answer:** Correct DNS verification and certificate binding.

**Q10.044. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Automate renewal and domain ownership checks.

**Q10.045. What would you test before closing the incident or approving the design?**

**Answer:** HTTPS validates hostname and complete chain.

### 10.10 — Container image pull fails from private ACR

**Q10.046. What is your leading diagnosis or architectural concern?**

**Answer:** Registry identity, DNS or image pull routing missing.

**Q10.047. Which specific evidence would you collect before changing production?**

**Answer:** Inspect container logs, ACR PE resolution and app image pull settings.

**Q10.048. What corrective action or design choice would you recommend?**

**Answer:** Grant supported registry pull access; enable required private image-pull path.

**Q10.049. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Deploy registry and network dependencies first.

**Q10.050. What acceptance test would prove the fix or design is effective?**

**Answer:** Cold start pulls intended immutable image digest.

### 10.11 — Health Check removes all workers

**Q10.051. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Health path requires authentication or dependency fails globally.

**Q10.052. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect health check path/status and dependency logs.

**Q10.053. How would you restore the intended behavior safely?**

**Answer:** Use reliable unauthenticated internal health endpoint; fix dependency.

**Q10.054. What would you change in the long-term platform design?**

**Answer:** Separate readiness from optional dependency failures.

**Q10.055. How would you demonstrate that the change actually worked?**

**Answer:** Workers remain healthy under representative load.

### 10.12 — App restart during file write loses data

**Q10.056. What is the most likely failure domain or design limitation?**

**Answer:** Local worker filesystem may be ephemeral/nonshared.

**Q10.057. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect storage path and deployment/runtime model.

**Q10.058. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Persist durable data to supported external storage.

**Q10.059. What guardrail would you introduce to avoid the same issue?**

**Answer:** Stateless app design; no local durable state.

**Q10.060. What would your production validation criteria be?**

**Answer:** Restart/scale out without data loss.

### 10.13 — Slow API only during traffic spikes

**Q10.061. What would you investigate first, and why?**

**Answer:** CPU/thread/connection saturation or downstream latency.

**Q10.062. What evidence should distinguish this issue from other possible causes?**

**Answer:** Correlate App Insights dependency times, plan CPU and requests.

**Q10.063. What is your proposed recovery action or implementation approach?**

**Answer:** Fix bottleneck; scale appropriately and apply bounded retries.

**Q10.064. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** SLO-driven capacity testing and dependency budgets.

**Q10.065. What would you test before closing the incident or approving the design?**

**Answer:** P95 latency and error rate recover under peak traffic.

### 10.14 — App Service plan hosts unrelated production apps

**Q10.066. What is your leading diagnosis or architectural concern?**

**Answer:** Shared worker resources cause noisy-neighbor effect.

**Q10.067. Which specific evidence would you collect before changing production?**

**Answer:** Compare per-app and plan metrics at incident time.

**Q10.068. What corrective action or design choice would you recommend?**

**Answer:** Isolate critical app into appropriate separate plan.

**Q10.069. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Define capacity and fault isolation per workload.

**Q10.070. What acceptance test would prove the fix or design is effective?**

**Answer:** Stress one app without degrading critical peer.

### 10.15 — Key Vault reference reports access denied

**Q10.071. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Wrong slot identity, vault role or private network.

**Q10.072. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect reference status, principal IDs and vault diagnostics.

**Q10.073. How would you restore the intended behavior safely?**

**Answer:** Grant intended secret role and private route; refresh reference.

**Q10.074. What would you change in the long-term platform design?**

**Answer:** Pre-stage permissions on all deployment slots.

**Q10.075. How would you demonstrate that the change actually worked?**

**Answer:** Each slot resolves its own approved secret.

### 10.16 — App receives spoofed identity header

**Q10.076. What is the most likely failure domain or design limitation?**

**Answer:** Backend trusts unvalidated client headers.

**Q10.077. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect authentication config and upstream restrictions.

**Q10.078. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Enforce App Service authentication/token validation; restrict origin.

**Q10.079. What guardrail would you introduce to avoid the same issue?**

**Answer:** Do not trust headers without verified proxy boundary.

**Q10.080. What would your production validation criteria be?**

**Answer:** Unauthenticated/spoofed request rejected.

### 10.17 — Linux app doesn't start on expected port

**Q10.081. What would you investigate first, and why?**

**Answer:** Container listens on wrong port/address or startup command wrong.

**Q10.082. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect startup logs and container port configuration.

**Q10.083. What is your proposed recovery action or implementation approach?**

**Answer:** Bind to expected interface/port and configure supported container settings.

**Q10.084. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Container contract and readiness test in CI.

**Q10.085. What would you test before closing the incident or approving the design?**

**Answer:** Platform health checks and external request pass.

### 10.18 — Deployment succeeds but old code served

**Q10.086. What is your leading diagnosis or architectural concern?**

**Answer:** Wrong slot, stale cache or mismatched artifact.

**Q10.087. Which specific evidence would you collect before changing production?**

**Answer:** Inspect deployment ID, slot URL and application version endpoint.

**Q10.088. What corrective action or design choice would you recommend?**

**Answer:** Deploy intended artifact; clear cache if relevant.

**Q10.089. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Immutable artifacts and release version telemetry.

**Q10.090. What acceptance test would prove the fix or design is effective?**

**Answer:** All instances report expected build commit.

### 10.19 — Regional outage affects app and dependencies

**Q10.091. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Single-region deployment has no independent recovery path.

**Q10.092. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect service health, data replication and failover readiness.

**Q10.093. How would you restore the intended behavior safely?**

**Answer:** Activate secondary region through Front Door/appropriate routing.

**Q10.094. What would you change in the long-term platform design?**

**Answer:** Independent regional stacks and tested DR.

**Q10.095. How would you demonstrate that the change actually worked?**

**Answer:** End-to-end failover including data writes meets RTO/RPO.

### 10.20 — Private web app monitoring fails from public probe

**Q10.096. What is the most likely failure domain or design limitation?**

**Answer:** Probe location cannot reach private ingress.

**Q10.097. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect availability test network and DNS path.

**Q10.098. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use private-network synthetic monitoring agent.

**Q10.099. What guardrail would you introduce to avoid the same issue?**

**Answer:** Monitor from actual client network boundaries.

**Q10.100. What would your production validation criteria be?**

**Answer:** Private synthetic alerts detect application failure.

---

## 11 ADF

**Configuration recall:** Integration runtime · linked service · dataset · pipeline · activity · trigger.

**Microsoft Learn:** [IR concepts](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime) · [Managed VNet and PE](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint) · [Pipeline troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/pipeline-trigger-troubleshoot-guide)

20 production-style scenarios · 100 questions and answers.

### 11.01 — Copy from on-prem SQL to private storage times out

**Q11.001. What is your leading diagnosis or architectural concern?**

**Answer:** IR cannot reach source/sink or private DNS path.

**Q11.002. Which specific evidence would you collect before changing production?**

**Answer:** Check selected IR, SHIR node DNS/TCP and activity error.

**Q11.003. What corrective action or design choice would you recommend?**

**Answer:** Use SHIR with approved access to both endpoints.

**Q11.004. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document data movement path per linked service.

**Q11.005. What acceptance test would prove the fix or design is effective?**

**Answer:** Copy representative dataset and verify row count.

### 11.02 — Managed private endpoint remains Pending

**Q11.006. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Target resource owner approval absent.

**Q11.007. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect managed endpoint status in ADF and target.

**Q11.008. How would you restore the intended behavior safely?**

**Answer:** Approve intended managed endpoint on resource.

**Q11.009. What would you change in the long-term platform design?**

**Answer:** Govern approval across platform/data teams.

**Q11.010. How would you demonstrate that the change actually worked?**

**Answer:** Linked service connection succeeds after approval.

### 11.03 — ADF PE created but copy still uses public network

**Q11.011. What is the most likely failure domain or design limitation?**

**Answer:** ADF inbound PE differs from managed outbound PE/IR.

**Q11.012. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect linked service connectVia and managed VNet IR.

**Q11.013. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Select managed VNet IR with approved managed PE.

**Q11.014. What guardrail would you introduce to avoid the same issue?**

**Answer:** Model authoring/control and data paths independently.

**Q11.015. What would your production validation criteria be?**

**Answer:** Source/sink logs show intended private data path.

### 11.04 — SHIR offline after proxy update

**Q11.016. What would you investigate first, and why?**

**Answer:** Runtime outbound control channel blocked.

**Q11.017. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review SHIR diagnostic tool, Windows logs and proxy allowlist.

**Q11.018. What is your proposed recovery action or implementation approach?**

**Answer:** Restore approved endpoints/proxy configuration.

**Q11.019. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** HA SHIR nodes and network change regression checks.

**Q11.020. What would you test before closing the incident or approving the design?**

**Answer:** All nodes online and copy run completes.

### 11.05 — SHIR queue grows although CPU low

**Q11.021. What is your leading diagnosis or architectural concern?**

**Answer:** Concurrent job slots, network or source bottleneck.

**Q11.022. Which specific evidence would you collect before changing production?**

**Answer:** Inspect queued duration, node concurrency and source metrics.

**Q11.023. What corrective action or design choice would you recommend?**

**Answer:** Tune concurrency and add nodes only after identifying bottleneck.

**Q11.024. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Capacity model based on throughput and source limits.

**Q11.025. What acceptance test would prove the fix or design is effective?**

**Answer:** Queue time and copy duration within SLA.

### 11.06 — Copy duplicates rows after retry

**Q11.026. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Activity retry replays non-idempotent sink writes.

**Q11.027. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect run IDs, watermark and sink duplicate keys.

**Q11.028. How would you restore the intended behavior safely?**

**Answer:** Use staging plus transactional merge/upsert; correct watermark.

**Q11.029. What would you change in the long-term platform design?**

**Answer:** Idempotent sink operations and run ledger.

**Q11.030. How would you demonstrate that the change actually worked?**

**Answer:** Replay same run without duplicate records.

### 11.07 — Incremental copy misses late arriving records

**Q11.031. What is the most likely failure domain or design limitation?**

**Answer:** Watermark strategy assumes strictly increasing timestamps.

**Q11.032. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect source timestamps, watermark state and lateness.

**Q11.033. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use overlap window/change tracking and deduplication.

**Q11.034. What guardrail would you introduce to avoid the same issue?**

**Answer:** Define late arrival semantics and reconciliation.

**Q11.035. What would your production validation criteria be?**

**Answer:** Backfill late records without duplicate rows.

### 11.08 — Pipeline succeeds but target count differs

**Q11.036. What would you investigate first, and why?**

**Answer:** Skipped incompatible rows, filters or source change during copy.

**Q11.037. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect copy metrics, fault tolerance logs and source snapshot.

**Q11.038. What is your proposed recovery action or implementation approach?**

**Answer:** Reconcile rejected data; correct mapping and consistency approach.

**Q11.039. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Record row counts and quality gates.

**Q11.040. What would you test before closing the incident or approving the design?**

**Answer:** Source/target reconciliation passes agreed rules.

### 11.09 — Data flow starts slowly

**Q11.041. What is your leading diagnosis or architectural concern?**

**Answer:** Spark cluster startup and IR provisioning overhead.

**Q11.042. Which specific evidence would you collect before changing production?**

**Answer:** Inspect activity queue/startup vs execution duration.

**Q11.043. What corrective action or design choice would you recommend?**

**Answer:** Use appropriate TTL/reuse or copy/SQL transformations.

**Q11.044. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Choose compute based on volume and latency requirement.

**Q11.045. What acceptance test would prove the fix or design is effective?**

**Answer:** Reduced end-to-end duration without excess cost.

### 11.10 — Event trigger fires twice for same file

**Q11.046. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Event delivery is at least once; repeated operations possible.

**Q11.047. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect trigger runs, event IDs and object identity.

**Q11.048. How would you restore the intended behavior safely?**

**Answer:** Deduplicate by stable file/event version and idempotent processing.

**Q11.049. What would you change in the long-term platform design?**

**Answer:** Use durable ingestion ledger.

**Q11.050. How would you demonstrate that the change actually worked?**

**Answer:** Duplicate event causes one committed load.

### 11.11 — Tumbling window run fails and blocks downstream

**Q11.051. What is the most likely failure domain or design limitation?**

**Answer:** Window dependency or retry policy prevents progression.

**Q11.052. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect trigger dependency graph and failed window state.

**Q11.053. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Fix failed window and rerun with correct dependency order.

**Q11.054. What guardrail would you introduce to avoid the same issue?**

**Answer:** Design window recovery and backfill process.

**Q11.055. What would your production validation criteria be?**

**Answer:** All windows complete in correct dependency order.

### 11.12 — Schedule trigger runs at wrong local time

**Q11.056. What would you investigate first, and why?**

**Answer:** Timezone/DST or UTC conversion mismatch.

**Q11.057. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect trigger recurrence timezone and run timestamps.

**Q11.058. What is your proposed recovery action or implementation approach?**

**Answer:** Set intended timezone and schedule semantics.

**Q11.059. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Document UTC vs business-local SLA.

**Q11.060. What would you test before closing the incident or approving the design?**

**Answer:** Next scheduled runs match expected local times.

### 11.13 — ADF MI fails to fetch Key Vault secret

**Q11.061. What is your leading diagnosis or architectural concern?**

**Answer:** Incorrect factory identity, vault data permission or network.

**Q11.062. Which specific evidence would you collect before changing production?**

**Answer:** Inspect linked service auth and vault audit logs.

**Q11.063. What corrective action or design choice would you recommend?**

**Answer:** Grant secret read and configure supported network path.

**Q11.064. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Secretless linked services where possible; isolated vault roles.

**Q11.065. What acceptance test would prove the fix or design is effective?**

**Answer:** Test linked service using actual runtime.

### 11.14 — Git branch changes not seen in triggered pipeline

**Q11.066. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Debug uses draft; triggers run published live definitions.

**Q11.067. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare collaboration branch, publish artifacts and live factory.

**Q11.068. How would you restore the intended behavior safely?**

**Answer:** Publish approved changes via release pipeline.

**Q11.069. What would you change in the long-term platform design?**

**Answer:** Git-based promotion and trigger management.

**Q11.070. How would you demonstrate that the change actually worked?**

**Answer:** Live run uses expected published version.

### 11.15 — Deployment overwrites environment-specific connections

**Q11.071. What is the most likely failure domain or design limitation?**

**Answer:** ARM parameterization incomplete.

**Q11.072. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare release parameters, linked services and IR names.

**Q11.073. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Parameterize endpoints and references; restore target config.

**Q11.074. What guardrail would you introduce to avoid the same issue?**

**Answer:** Separate dev/test/prod configuration and managed identities.

**Q11.075. What would your production validation criteria be?**

**Answer:** Live linked services point to correct environment.

### 11.16 — Pipeline runs with unexpected concurrency

**Q11.076. What would you investigate first, and why?**

**Answer:** ForEach parallelism, trigger overlap or pipeline concurrency not bounded.

**Q11.077. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect concurrent runs and activity parallel count.

**Q11.078. What is your proposed recovery action or implementation approach?**

**Answer:** Set controlled concurrency and batch size; protect sink.

**Q11.079. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Capacity-aware scheduling and locking.

**Q11.080. What would you test before closing the incident or approving the design?**

**Answer:** Peak run count within source/sink limits.

### 11.17 — REST API ingestion throttled

**Q11.081. What is your leading diagnosis or architectural concern?**

**Answer:** 429 due to pagination/concurrency exceeding provider limit.

**Q11.082. Which specific evidence would you collect before changing production?**

**Answer:** Inspect HTTP status, Retry-After and page progress.

**Q11.083. What corrective action or design choice would you recommend?**

**Answer:** Use bounded retry, rate limit and resumable pagination.

**Q11.084. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Model API quota and incremental extraction.

**Q11.085. What acceptance test would prove the fix or design is effective?**

**Answer:** All pages ingested once within quota.

### 11.18 — Mapping data flow fails after schema change

**Q11.086. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Schema drift/type incompatibility.

**Q11.087. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect source schema and transformation mapping.

**Q11.088. How would you restore the intended behavior safely?**

**Answer:** Update explicit mappings or controlled schema drift handling.

**Q11.089. What would you change in the long-term platform design?**

**Answer:** Contract tests and quarantine unknown data.

**Q11.090. How would you demonstrate that the change actually worked?**

**Answer:** Schema change test preserves required fields.

### 11.19 — ADF pipeline calls stored procedure but deadlocks

**Q11.091. What is the most likely failure domain or design limitation?**

**Answer:** Overlapping runs or transaction contention.

**Q11.092. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect SQL deadlock graph and ADF run concurrency.

**Q11.093. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Serialize conflicting operations or redesign transactions.

**Q11.094. What guardrail would you introduce to avoid the same issue?**

**Answer:** Idempotent procedure and concurrency controls.

**Q11.095. What would your production validation criteria be?**

**Answer:** Repeated concurrent workload meets correctness SLA.

### 11.20 — Region recovery requires factory restoration

**Q11.096. What would you investigate first, and why?**

**Answer:** Factory metadata, triggers, IR and dependencies not all recovered by code.

**Q11.097. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inventory live artifacts, SHIR registration and credentials.

**Q11.098. What is your proposed recovery action or implementation approach?**

**Answer:** Deploy DR factory/config and re-establish IR/network; activate triggers safely.

**Q11.099. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Version-controlled factory and documented failover order.

**Q11.100. What would you test before closing the incident or approving the design?**

**Answer:** DR copy reconciles data and avoids double scheduling.

---

## 12 ABAC

**Configuration recall:** Role assignment · scope · condition · action · attribute · operator · value.

**Microsoft Learn:** [ABAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview) · [Condition syntax](https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-format) · [Troubleshooting](https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-troubleshoot)

20 production-style scenarios · 100 questions and answers.

### 12.01 — Blob tagged confidential still readable by unauthorized user

**Q12.001. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Another unconditional role assignment grants same data action.

**Q12.002. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect inherited/direct/group assignments and conditions.

**Q12.003. How would you restore the intended behavior safely?**

**Answer:** Remove overlapping broad grant; apply intended condition.

**Q12.004. What would you change in the long-term platform design?**

**Answer:** Audit effective permissions, not single conditioned assignment.

**Q12.005. How would you demonstrate that the change actually worked?**

**Answer:** Confidential blob denied for unauthorized principal.

### 12.02 — Condition allows read but list exposes names

**Q12.006. What is the most likely failure domain or design limitation?**

**Answer:** List action/suboperation may not be covered by intended condition.

**Q12.007. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Review supported action and attribute availability.

**Q12.008. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Condition supported list operation or redesign container boundary.

**Q12.009. What guardrail would you introduce to avoid the same issue?**

**Answer:** Model enumeration and content access separately.

**Q12.010. What would your production validation criteria be?**

**Answer:** List and read tests reflect confidentiality requirement.

### 12.03 — Condition evaluates tag incorrectly

**Q12.011. What would you investigate first, and why?**

**Answer:** Blob index tag key/value or operator mismatch.

**Q12.012. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect actual blob tags and condition expression.

**Q12.013. What is your proposed recovery action or implementation approach?**

**Answer:** Correct attribute/operator/case according to supported syntax.

**Q12.014. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Standardize tag taxonomy and automated tagging.

**Q12.015. What would you test before closing the incident or approving the design?**

**Answer:** Matching tag allowed; nonmatching tag denied.

### 12.04 — New blob upload fails under tag condition

**Q12.016. What is your leading diagnosis or architectural concern?**

**Answer:** Creation request lacks required tag attribute or operation support.

**Q12.017. Which specific evidence would you collect before changing production?**

**Answer:** Check action-specific attribute availability and request headers.

**Q12.018. What corrective action or design choice would you recommend?**

**Answer:** Require supported request tags or separate controlled ingestion.

**Q12.019. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design create/read/update as separate authorization cases.

**Q12.020. What acceptance test would prove the fix or design is effective?**

**Answer:** Upload with valid tags works; invalid tags denied.

### 12.05 — Principal attribute changed but access not immediate

**Q12.021. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Attribute or authorization propagation/caching delay.

**Q12.022. What would you inspect to confirm or disprove your explanation?**

**Answer:** Review attribute assignment time and actual principal.

**Q12.023. How would you restore the intended behavior safely?**

**Answer:** Allow bounded propagation; verify direct assignments.

**Q12.024. What would you change in the long-term platform design?**

**Answer:** Pre-stage attribute changes and use emergency access removal process.

**Q12.025. How would you demonstrate that the change actually worked?**

**Answer:** Fresh request reflects intended attribute change.

### 12.06 — ABAC condition expected to restrict VM deletion

**Q12.026. What is the most likely failure domain or design limitation?**

**Answer:** General resource operation not supported by storage data conditions.

**Q12.027. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check eligible actions/attributes for chosen role.

**Q12.028. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use appropriate RBAC scope, delegation conditions or Azure Policy.

**Q12.029. What guardrail would you introduce to avoid the same issue?**

**Answer:** Select condition types based on supported action matrix.

**Q12.030. What would your production validation criteria be?**

**Answer:** Unauthorized VM deletion rejected by intended control.

### 12.07 — Role condition applies only to one action

**Q12.031. What would you investigate first, and why?**

**Answer:** ActionMatches guard leaves other actions unaffected.

**Q12.032. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review condition expression against every role DataAction.

**Q12.033. What is your proposed recovery action or implementation approach?**

**Answer:** Add supported clauses or remove unnecessary role permissions.

**Q12.034. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Review full truth table including negated action logic.

**Q12.035. What would you test before closing the incident or approving the design?**

**Answer:** Test read/write/list/delete separately.

### 12.08 — Container access allowed but blob path restricted

**Q12.036. What is your leading diagnosis or architectural concern?**

**Answer:** Attribute or path operator doesn't match exact requested resource.

**Q12.037. Which specific evidence would you collect before changing production?**

**Answer:** Inspect encoded path and condition syntax.

**Q12.038. What corrective action or design choice would you recommend?**

**Answer:** Use supported path attribute and boundary-aware comparison.

**Q12.039. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Use container isolation for strong boundaries where needed.

**Q12.040. What acceptance test would prove the fix or design is effective?**

**Answer:** Allowed prefix works; similarly named prefix denied.

### 12.09 — Team wants to use resource tags to govern all APIs

**Q12.041. How would you explain this behavior to the incident bridge or design review?**

**Answer:** ABAC attribute availability varies by service/action.

**Q12.042. What would you inspect to confirm or disprove your explanation?**

**Answer:** Check supported attributes for actual API operation.

**Q12.043. How would you restore the intended behavior safely?**

**Answer:** Use supported ABAC or separate scope/policy controls.

**Q12.044. What would you change in the long-term platform design?**

**Answer:** Avoid assuming ARM resource tags are universally authorization attributes.

**Q12.045. How would you demonstrate that the change actually worked?**

**Answer:** Test operation against tagged and untagged resources.

### 12.10 — User can change tags to gain access

**Q12.046. What is the most likely failure domain or design limitation?**

**Answer:** Permission to modify security attributes undermines condition.

**Q12.047. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect tag write and attribute administrator privileges.

**Q12.048. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restrict tag mutation to trusted classification workflow.

**Q12.049. What guardrail would you introduce to avoid the same issue?**

**Answer:** Separation of duties for classification and consumption.

**Q12.050. What would your production validation criteria be?**

**Answer:** User cannot retag protected blob to gain access.

### 12.11 — Conditioned access bypassed through Shared Key

**Q12.051. What would you investigate first, and why?**

**Answer:** Shared Key/SAS authorization may not enforce same Entra role condition.

**Q12.052. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect storage logs authentication type.

**Q12.053. What is your proposed recovery action or implementation approach?**

**Answer:** Disable Shared Key where supported and govern SAS issuance.

**Q12.054. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Prefer Entra authorization with conditions.

**Q12.055. What would you test before closing the incident or approving the design?**

**Answer:** Account key path denied; Entra conditional access enforced.

### 12.12 — Condition works in one subscription not another

**Q12.056. What is your leading diagnosis or architectural concern?**

**Answer:** Different assignments, data provider configuration or conditions.

**Q12.057. Which specific evidence would you collect before changing production?**

**Answer:** Compare role IDs, scopes, expressions and auth type.

**Q12.058. What corrective action or design choice would you recommend?**

**Answer:** Align intended assignment and storage configuration.

**Q12.059. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Deploy conditions as versioned IaC.

**Q12.060. What acceptance test would prove the fix or design is effective?**

**Answer:** Same test matrix passes in both environments.

### 12.13 — ABAC condition blocks automation service principal

**Q12.061. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Principal custom security attribute missing.

**Q12.062. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect actual SP attributes and supported principal attribute source.

**Q12.063. How would you restore the intended behavior safely?**

**Answer:** Assign approved custom security attribute or use suitable condition.

**Q12.064. What would you change in the long-term platform design?**

**Answer:** Manage workload attributes with delegated attribute admins.

**Q12.065. How would you demonstrate that the change actually worked?**

**Answer:** Automation reads approved objects only.

### 12.14 — Delegated administrator can assign Owner unexpectedly

**Q12.066. What is the most likely failure domain or design limitation?**

**Answer:** Role delegation condition incomplete across write/delete operations.

**Q12.067. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect role assignment condition and allowed role definition IDs.

**Q12.068. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restrict eligible role IDs/principal types/scopes and relevant actions.

**Q12.069. What guardrail would you introduce to avoid the same issue?**

**Answer:** Use built-in delegation templates and negative tests.

**Q12.070. What would your production validation criteria be?**

**Answer:** Approved role assignment works; Owner assignment denied.

### 12.15 — ABAC expression uses AND instead of OR for exclusion

**Q12.071. What would you investigate first, and why?**

**Answer:** Boolean logic incorrectly rejects or grants combinations.

**Q12.072. What evidence should distinguish this issue from other possible causes?**

**Answer:** Build truth table for action and attribute predicates.

**Q12.073. What is your proposed recovery action or implementation approach?**

**Answer:** Correct parentheses and logic; peer review.

**Q12.074. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Condition unit-style positive/negative scenarios.

**Q12.075. What would you test before closing the incident or approving the design?**

**Answer:** All combinations match approved access matrix.

### 12.16 — Conditioned assignment created at account scope

**Q12.076. What is your leading diagnosis or architectural concern?**

**Answer:** Same access may apply to multiple containers if condition broad.

**Q12.077. Which specific evidence would you collect before changing production?**

**Answer:** Inspect scope and condition container attributes.

**Q12.078. What corrective action or design choice would you recommend?**

**Answer:** Narrow scope to container where possible.

**Q12.079. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Prefer scope first, condition second.

**Q12.080. What acceptance test would prove the fix or design is effective?**

**Answer:** Target container allowed; other container denied.

### 12.17 — Role assignment condition cannot be saved

**Q12.081. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Unsupported attribute/operator or malformed condition version.

**Q12.082. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect editor validation and role action support.

**Q12.083. How would you restore the intended behavior safely?**

**Answer:** Use supported syntax and conditionVersion.

**Q12.084. What would you change in the long-term platform design?**

**Answer:** Keep provider-specific validated templates.

**Q12.085. How would you demonstrate that the change actually worked?**

**Answer:** Assignment saved and test operations authorized correctly.

### 12.18 — ABAC access audit requires proof

**Q12.086. What is the most likely failure domain or design limitation?**

**Answer:** Condition text alone does not prove effective enforcement.

**Q12.087. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Collect role assignments, attributes and actual request audit.

**Q12.088. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Run test identities against representative data.

**Q12.089. What guardrail would you introduce to avoid the same issue?**

**Answer:** Automated access regression and periodic evidence collection.

**Q12.090. What would your production validation criteria be?**

**Answer:** Produce allowed and denied results with traceable identities.

### 12.19 — Condition allows read of historical blob version

**Q12.091. What would you investigate first, and why?**

**Answer:** Version/snapshot operation semantics may differ from current blob tags.

**Q12.092. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review supported version actions and attribute behavior.

**Q12.093. What is your proposed recovery action or implementation approach?**

**Answer:** Restrict unsupported paths or separate sensitive data.

**Q12.094. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Include versions and snapshots in access design.

**Q12.095. What would you test before closing the incident or approving the design?**

**Answer:** Current and historical object tests meet policy.

### 12.20 — ABAC migration from per-container RBAC causes outage

**Q12.096. What is your leading diagnosis or architectural concern?**

**Answer:** Missing attributes or wrong action matching during rollout.

**Q12.097. Which specific evidence would you collect before changing production?**

**Answer:** Inventory old grants, tags and identities.

**Q12.098. What corrective action or design choice would you recommend?**

**Answer:** Stage conditioned access; validate before removing old grants.

**Q12.099. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Phased migration with temporary scoped rollback.

**Q12.100. What acceptance test would prove the fix or design is effective?**

**Answer:** After removal of old grant allowed paths work and denied paths fail.

---

## 13 Azure Policy

**Configuration recall:** Definition · effect · initiative · assignment · scope · compliance · identity · remediation.

**Microsoft Learn:** [Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effects) · [Remediation](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/remediate-resources)

20 production-style scenarios · 100 questions and answers.

### 13.01 — Deny policy blocks Terraform deployment

**Q13.001. What is the most likely failure domain or design limitation?**

**Answer:** Resource request violates assigned policy at effective scope.

**Q13.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect RequestDisallowedByPolicy details and assignment IDs.

**Q13.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Change resource config or request approved time-bound exemption.

**Q13.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Validate IaC against policy in dev before apply.

**Q13.005. What would your production validation criteria be?**

**Answer:** Compliant plan deploys; violating configuration denied.

### 13.02 — Existing resource remains noncompliant after Deny assignment

**Q13.006. What would you investigate first, and why?**

**Answer:** Deny prevents applicable future writes; doesn't repair existing resources.

**Q13.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect compliance reason and assignment effect.

**Q13.008. What is your proposed recovery action or implementation approach?**

**Answer:** Remediate existing config through approved change.

**Q13.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use audit baseline then enforcement/remediation strategy.

**Q13.010. What would you test before closing the incident or approving the design?**

**Answer:** Existing resources report compliant after evaluation.

### 13.03 — DeployIfNotExists policy does not install diagnostic settings

**Q13.011. What is your leading diagnosis or architectural concern?**

**Answer:** Missing assignment identity role or remediation task for existing resources.

**Q13.012. Which specific evidence would you collect before changing production?**

**Answer:** Inspect policy assignment MI, roleDefinitionIds and remediation status.

**Q13.013. What corrective action or design choice would you recommend?**

**Answer:** Grant minimum roles and create remediation task.

**Q13.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Provision assignment identity/grants with policy.

**Q13.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Diagnostic settings exist and logs arrive.

### 13.04 — Modify policy fails for particular API version

**Q13.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Alias not modifiable or conflict effect applies.

**Q13.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Check alias metadata and policy evaluation details.

**Q13.018. How would you restore the intended behavior safely?**

**Answer:** Use supported modifiable alias/API behavior or appropriate effect.

**Q13.019. What would you change in the long-term platform design?**

**Answer:** Test policy on provider API versions used by IaC.

**Q13.020. How would you demonstrate that the change actually worked?**

**Answer:** Resource request and resulting property match intended state.

### 13.05 — Policy compliance dashboard still shows old status

**Q13.021. What is the most likely failure domain or design limitation?**

**Answer:** Evaluation is asynchronous.

**Q13.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Check evaluation timestamp and latest resource state.

**Q13.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Trigger supported compliance scan and allow processing.

**Q13.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Distinguish enforcement from reporting latency.

**Q13.025. What would your production validation criteria be?**

**Answer:** Updated compliance state and actual resource config agree.

### 13.06 — Initiative assigned to management group blocks unrelated workload

**Q13.026. What would you investigate first, and why?**

**Answer:** Scope inheritance and overly broad parameter values.

**Q13.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect effective assignments, initiative references and notScopes.

**Q13.028. What is your proposed recovery action or implementation approach?**

**Answer:** Refine scope/parameters or governed exemption.

**Q13.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Pilot initiative at lower scope.

**Q13.030. What would you test before closing the incident or approving the design?**

**Answer:** Target workloads enforced; legitimate exception documented.

### 13.07 — Policy requires tags but child resource doesn't support tags

**Q13.031. What is your leading diagnosis or architectural concern?**

**Answer:** Definition applies to wrong resource types/mode.

**Q13.032. Which specific evidence would you collect before changing production?**

**Answer:** Inspect evaluated resource type and policy mode.

**Q13.033. What corrective action or design choice would you recommend?**

**Answer:** Use appropriate Indexed/All mode and targeted type conditions.

**Q13.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Test against resource catalog and child types.

**Q13.035. What acceptance test would prove the fix or design is effective?**

**Answer:** Supported resource requires tag; unrelated child unaffected.

### 13.08 — Policy exemptions confused with notScopes

**Q13.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Exemption is tracked exception; notScopes excludes scope from evaluation.

**Q13.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect assignment and exemption category/expiry.

**Q13.038. How would you restore the intended behavior safely?**

**Answer:** Use appropriate scoped exemption for governed exception.

**Q13.039. What would you change in the long-term platform design?**

**Answer:** Central review of exception owners and expiry.

**Q13.040. How would you demonstrate that the change actually worked?**

**Answer:** Compliance report distinguishes exempt from noncompliant.

### 13.09 — Policy can't stop data-plane blob read

**Q13.041. What is the most likely failure domain or design limitation?**

**Answer:** Most ARM policy effects govern resource configuration; service-specific modes differ.

**Q13.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect targeted operation and supported policy mode.

**Q13.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use data-plane IAM/network controls or supported data policy.

**Q13.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Map governance control to correct plane.

**Q13.045. What would your production validation criteria be?**

**Answer:** Unauthorized data read denied by appropriate mechanism.

### 13.10 — Policy auto-remediation changes resource unexpectedly

**Q13.046. What would you investigate first, and why?**

**Answer:** Modify/DINE may change state independently of IaC.

**Q13.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect remediation logs, Activity Log and Terraform drift.

**Q13.048. What is your proposed recovery action or implementation approach?**

**Answer:** Reconcile desired state and policy requirements.

**Q13.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Align platform policy and IaC modules.

**Q13.050. What would you test before closing the incident or approving the design?**

**Answer:** Subsequent plan clean and policy compliant.

### 13.11 — Policy denies private endpoint deployment due to public access

**Q13.051. What is your leading diagnosis or architectural concern?**

**Answer:** Parent service configuration doesn't meet baseline.

**Q13.052. Which specific evidence would you collect before changing production?**

**Answer:** Inspect evaluated resource and policy alias.

**Q13.053. What corrective action or design choice would you recommend?**

**Answer:** Set compliant service property and order deployment appropriately.

**Q13.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Standard private-by-default modules.

**Q13.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Service and PE deployment succeeds without exemption.

### 13.12 — Policy audit doesn't check nested array correctly

**Q13.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Array alias and count semantics incorrectly written.

**Q13.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect evaluated expression details and sample resource JSON.

**Q13.058. How would you restore the intended behavior safely?**

**Answer:** Use proper count/where conditions and alias syntax.

**Q13.059. What would you change in the long-term platform design?**

**Answer:** Unit test policy against representative arrays.

**Q13.060. How would you demonstrate that the change actually worked?**

**Answer:** Mixed valid/invalid element tests return intended compliance.

### 13.13 — Policy assignment identity cannot access central workspace

**Q13.061. What is the most likely failure domain or design limitation?**

**Answer:** Cross-scope permissions missing for remediation.

**Q13.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect deployment failure on workspace/destination resource.

**Q13.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Grant required scoped permissions to assignment identity.

**Q13.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Model central service dependencies in policy deployment.

**Q13.065. What would your production validation criteria be?**

**Answer:** Remediation deploys intended destination only.

### 13.14 — Multiple policies conflict on allowed regions

**Q13.066. What would you investigate first, and why?**

**Answer:** Combined inherited assignments enforce intersection of constraints.

**Q13.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect assignment hierarchy and evaluated parameters.

**Q13.068. What is your proposed recovery action or implementation approach?**

**Answer:** Resolve conflicting governance through owners.

**Q13.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Central policy catalog with parameter standards.

**Q13.070. What would you test before closing the incident or approving the design?**

**Answer:** Approved region deployment passes all assignments.

### 13.15 — EnforcementMode DoNotEnforce expected to block requests

**Q13.071. What is your leading diagnosis or architectural concern?**

**Answer:** Assignment evaluates compliance without enforcing effect.

**Q13.072. Which specific evidence would you collect before changing production?**

**Answer:** Inspect enforcementMode and policy effect.

**Q13.073. What corrective action or design choice would you recommend?**

**Answer:** Switch to Default only after pilot approval.

**Q13.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Staged rollout with impact analysis.

**Q13.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Test violating request denied after enforcement enabled.

### 13.16 — Policy definition changed and compliance unexpectedly drops

**Q13.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Existing assignments reference updated definition behavior.

**Q13.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare definition versions and evaluated resources.

**Q13.078. How would you restore the intended behavior safely?**

**Answer:** Restore prior version or stage revised definition.

**Q13.079. What would you change in the long-term platform design?**

**Answer:** Version definitions and test before broad assignment.

**Q13.080. How would you demonstrate that the change actually worked?**

**Answer:** Compliance impact aligns with approved change.

### 13.17 — Policy cannot find diagnostic setting despite one exists

**Q13.081. What is the most likely failure domain or design limitation?**

**Answer:** Existence condition checks wrong category/destination/name.

**Q13.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect related resource lookup and existenceCondition.

**Q13.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct existence scope/type/filter and condition.

**Q13.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Validate against varied supported diagnostic configurations.

**Q13.085. What would your production validation criteria be?**

**Answer:** Existing correct setting compliant; incorrect one remediated.

### 13.18 — Policy denies network configuration during emergency

**Q13.086. What would you investigate first, and why?**

**Answer:** Emergency change violates baseline.

**Q13.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Capture deny evidence and assess compliant alternative.

**Q13.088. What is your proposed recovery action or implementation approach?**

**Answer:** Use approved narrow expiring exemption only if necessary.

**Q13.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Emergency exception process with audit and cleanup.

**Q13.090. What would you test before closing the incident or approving the design?**

**Answer:** Service restored and exemption removed after remediation.

### 13.19 — Policy assignment deleted but deployed settings remain

**Q13.091. What is your leading diagnosis or architectural concern?**

**Answer:** Removing assignment doesn't undo previously deployed resources.

**Q13.092. Which specific evidence would you collect before changing production?**

**Answer:** Inspect resources created by remediation and ownership.

**Q13.093. What corrective action or design choice would you recommend?**

**Answer:** Remove obsolete settings through separate approved change.

**Q13.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document side effects and decommission plan.

**Q13.095. What acceptance test would prove the fix or design is effective?**

**Answer:** No unwanted settings and required logging preserved.

### 13.20 — Policy requires encryption but auditors need actual evidence

**Q13.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Compliance status alone doesn't prove data-plane usage.

**Q13.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Collect policy results, encryption properties and service audit.

**Q13.098. How would you restore the intended behavior safely?**

**Answer:** Validate CMK access/rotation and remediation evidence.

**Q13.099. What would you change in the long-term platform design?**

**Answer:** Combine policy reporting with runtime monitoring.

**Q13.100. How would you demonstrate that the change actually worked?**

**Answer:** Representative encrypted read/write and audit evidence verified.

---

## 14 Standard Load Balancer

**Configuration recall:** Frontend · backend pool · health probe · load-balancing rule · optional outbound rule.

**Microsoft Learn:** [Probe troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/load-balancer/load-balancer-troubleshoot-health-probe-status) · [Uneven distribution](https://learn.microsoft.com/en-us/troubleshoot/azure/load-balancer/troubleshoot-azure-load-balancer-uneven-traffic-distribution) · [Platform limitations](https://learn.microsoft.com/en-us/troubleshoot/azure/load-balancer/troubleshoot-azure-load-balancer-platform-limitations)

20 production-style scenarios · 100 questions and answers.

### 14.01 — All backend VMs healthy in portal but clients timeout

**Q14.001. What would you investigate first, and why?**

**Answer:** Frontend rule, NSG or guest service path differs from probe.

**Q14.002. What evidence should distinguish this issue from other possible causes?**

**Answer:** Check frontend/rule mapping, backend membership, flow logs and TCP test.

**Q14.003. What is your proposed recovery action or implementation approach?**

**Answer:** Correct listener port and rules; allow intended source traffic.

**Q14.004. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Test client path independently of health probe.

**Q14.005. What would you test before closing the incident or approving the design?**

**Answer:** Client establishes connection to each healthy backend.

### 14.02 — Backend probe unhealthy although app running

**Q14.006. What is your leading diagnosis or architectural concern?**

**Answer:** Probe port/path blocked or responds non-success.

**Q14.007. Which specific evidence would you collect before changing production?**

**Answer:** Inspect Health Probe Status, guest firewall and AzureLoadBalancer service tag.

**Q14.008. What corrective action or design choice would you recommend?**

**Answer:** Allow probe traffic; configure supported health endpoint.

**Q14.009. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Dedicated readiness path with correct protocol/port.

**Q14.010. What acceptance test would prove the fix or design is effective?**

**Answer:** Probe healthy and application requests pass.

### 14.03 — TCP 443 load balanced but certificate mismatch

**Q14.011. How would you explain this behavior to the incident bridge or design review?**

**Answer:** L4 LB does not terminate TLS or route by hostname.

**Q14.012. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect backend certificates and client TLS handshake.

**Q14.013. How would you restore the intended behavior safely?**

**Answer:** Install correct cert on all backends or choose L7 gateway.

**Q14.014. What would you change in the long-term platform design?**

**Answer:** Use App Gateway/Front Door for HTTP routing requirements.

**Q14.015. How would you demonstrate that the change actually worked?**

**Answer:** TLS validation succeeds across all backend instances.

### 14.04 — One backend receives most connections

**Q14.016. What is the most likely failure domain or design limitation?**

**Answer:** Hash-based distribution and long-lived flows cause imbalance.

**Q14.017. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect per-backend flow count, persistence and upstream NAT.

**Q14.018. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Adjust session persistence if appropriate; scale clients/connections.

**Q14.019. What guardrail would you introduce to avoid the same issue?**

**Answer:** Design stateless workloads and realistic connection distribution.

**Q14.020. What would your production validation criteria be?**

**Answer:** Many independent flows distribute within expected variance.

### 14.05 — Backend VM cannot reach internet after adding LB

**Q14.021. What would you investigate first, and why?**

**Answer:** Outbound connectivity not explicitly configured.

**Q14.022. What evidence should distinguish this issue from other possible causes?**

**Answer:** Check outbound rules, default outbound access policy and effective route.

**Q14.023. What is your proposed recovery action or implementation approach?**

**Answer:** Configure NAT Gateway or appropriate LB outbound rule.

**Q14.024. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Explicit egress design for private subnets.

**Q14.025. What would you test before closing the incident or approving the design?**

**Answer:** Outbound test uses approved public IP.

### 14.06 — Intermittent outbound connection failures

**Q14.026. What is your leading diagnosis or architectural concern?**

**Answer:** SNAT allocation exhausted under concurrent connections.

**Q14.027. Which specific evidence would you collect before changing production?**

**Answer:** Inspect Used/Allocated SNAT Ports and connection metrics.

**Q14.028. What corrective action or design choice would you recommend?**

**Answer:** Use connection reuse and NAT Gateway or increase appropriate outbound capacity.

**Q14.029. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Estimate concurrent outbound flows per destination.

**Q14.030. What acceptance test would prove the fix or design is effective?**

**Answer:** Load test without SNAT exhaustion.

### 14.07 — Outbound IP different from public frontend

**Q14.031. How would you explain this behavior to the incident bridge or design review?**

**Answer:** NAT Gateway or alternate UDR egress takes precedence.

**Q14.032. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect subnet NAT association, outbound rules and route.

**Q14.033. How would you restore the intended behavior safely?**

**Answer:** Align egress design and allowlist intended public IP.

**Q14.034. What would you change in the long-term platform design?**

**Answer:** Separate ingress and egress address contracts.

**Q14.035. How would you demonstrate that the change actually worked?**

**Answer:** External endpoint observes expected IP.

### 14.08 — Internal LB clients in same backend pool fail to access frontend

**Q14.036. What is the most likely failure domain or design limitation?**

**Answer:** Hairpin/self-connect behavior and backend response path may conflict.

**Q14.037. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect source/backend membership, flow and floating IP setting.

**Q14.038. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported topology or separate frontend clients from backend pool.

**Q14.039. What guardrail would you introduce to avoid the same issue?**

**Answer:** Avoid assuming self-hairpin works for every rule.

**Q14.040. What would your production validation criteria be?**

**Answer:** Backend-originated and external client tests pass as designed.

### 14.09 — Floating IP enabled but application fails

**Q14.041. What would you investigate first, and why?**

**Answer:** Direct server return-style config requires backend frontend IP/listener setup.

**Q14.042. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect rule floating IP, guest loopback/IP config and listening sockets.

**Q14.043. What is your proposed recovery action or implementation approach?**

**Answer:** Configure guest OS per supported floating IP design.

**Q14.044. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Reserve floating IP for required HA/application scenarios.

**Q14.045. What would you test before closing the incident or approving the design?**

**Answer:** Traffic to frontend VIP reaches each configured backend.

### 14.10 — HA ports rule forwards unexpected protocols

**Q14.046. What is your leading diagnosis or architectural concern?**

**Answer:** HA ports intended for supported internal LB/NVA scenarios.

**Q14.047. Which specific evidence would you collect before changing production?**

**Answer:** Inspect protocol All/port 0 and NSG coverage.

**Q14.048. What corrective action or design choice would you recommend?**

**Answer:** Restrict allowed flows via appropriate NSG/firewall.

**Q14.049. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Dedicated HA NVA frontend and security controls.

**Q14.050. What acceptance test would prove the fix or design is effective?**

**Answer:** Approved protocols work; unauthorized traffic denied.

### 14.11 — Probe removed unhealthy backend but existing TCP persists

**Q14.051. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Probe affects new flows; existing flow behavior differs.

**Q14.052. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare established vs new connections and health transition.

**Q14.053. How would you restore the intended behavior safely?**

**Answer:** Drain application connections before maintenance.

**Q14.054. What would you change in the long-term platform design?**

**Answer:** Implement connection draining at app/service layer.

**Q14.055. How would you demonstrate that the change actually worked?**

**Answer:** New connections avoid unhealthy instance; old handled gracefully.

### 14.12 — Client connection resets after idle period

**Q14.056. What is the most likely failure domain or design limitation?**

**Answer:** LB idle timeout or application keepalive mismatch.

**Q14.057. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect rule idle timeout and TCP reset configuration.

**Q14.058. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Tune supported timeout and application keepalive.

**Q14.059. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document long-lived flow requirements.

**Q14.060. What would your production validation criteria be?**

**Answer:** Idle connection survives intended interval or resets predictably.

### 14.13 — Public LB backend has public IP bypass path

**Q14.061. What would you investigate first, and why?**

**Answer:** VM instance-level public access bypasses frontend controls.

**Q14.062. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect NIC IPs and NSG rules.

**Q14.063. What is your proposed recovery action or implementation approach?**

**Answer:** Remove unnecessary public IP and restrict inbound.

**Q14.064. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Private backend subnet with governed ingress.

**Q14.065. What would you test before closing the incident or approving the design?**

**Answer:** Backend direct access denied; frontend available.

### 14.14 — Availability zone outage affects deployment

**Q14.066. What is your leading diagnosis or architectural concern?**

**Answer:** Frontend/backend zone strategy not aligned.

**Q14.067. Which specific evidence would you collect before changing production?**

**Answer:** Inspect public IP zone setting and backend zone spread.

**Q14.068. What corrective action or design choice would you recommend?**

**Answer:** Use zone-resilient frontend where supported and distribute instances.

**Q14.069. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Zone failure capacity test and independent health checks.

**Q14.070. What acceptance test would prove the fix or design is effective?**

**Answer:** Surviving zone serves expected peak load.

### 14.15 — LB backend pool update breaks application

**Q14.071. How would you explain this behavior to the incident bridge or design review?**

**Answer:** NIC/IP membership no longer matches intended instances.

**Q14.072. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect backend pool config and instance IPs.

**Q14.073. How would you restore the intended behavior safely?**

**Answer:** Correct pool association; restore old pool if necessary.

**Q14.074. What would you change in the long-term platform design?**

**Answer:** IaC-owned membership and deployment gating.

**Q14.075. How would you demonstrate that the change actually worked?**

**Answer:** All intended instances appear healthy and receive flows.

### 14.16 — Private LB across peered VNet unreachable

**Q14.076. What is the most likely failure domain or design limitation?**

**Answer:** Peering/routing/NSG not configured for client.

**Q14.077. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect effective routes and client/backend security rules.

**Q14.078. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore supported private connectivity and allowed client CIDRs.

**Q14.079. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document allowed network boundaries.

**Q14.080. What would your production validation criteria be?**

**Answer:** Peered client connects; unauthorized VNet denied.

### 14.17 — Need source IP preserved for backend logging

**Q14.081. What would you investigate first, and why?**

**Answer:** L4 inbound forwarding typically preserves client source unless upstream NAT.

**Q14.082. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect packet capture and upstream proxies/NAT.

**Q14.083. What is your proposed recovery action or implementation approach?**

**Answer:** Use source-preserving path or application proxy headers where appropriate.

**Q14.084. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Record source identity requirements in architecture.

**Q14.085. What would you test before closing the incident or approving the design?**

**Answer:** Backend logs show expected client source semantics.

### 14.18 — Port collision creating new rule

**Q14.086. What is your leading diagnosis or architectural concern?**

**Answer:** Frontend/protocol/port mapping conflicts with existing rule.

**Q14.087. Which specific evidence would you collect before changing production?**

**Answer:** Inspect existing frontend rule and NAT rule associations.

**Q14.088. What corrective action or design choice would you recommend?**

**Answer:** Use distinct frontend IP/port or consolidate backend rules.

**Q14.089. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Central listener allocation inventory.

**Q14.090. What acceptance test would prove the fix or design is effective?**

**Answer:** Both intended services connect on distinct mappings.

### 14.19 — Load balancer dashboard green during application outage

**Q14.091. How would you explain this behavior to the incident bridge or design review?**

**Answer:** TCP probe checks socket, not business functionality.

**Q14.092. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare probe with synthetic transaction and dependency telemetry.

**Q14.093. How would you restore the intended behavior safely?**

**Answer:** Use appropriate HTTP probe plus application-level monitoring.

**Q14.094. What would you change in the long-term platform design?**

**Answer:** Define readiness vs business SLO.

**Q14.095. How would you demonstrate that the change actually worked?**

**Answer:** Synthetic failure raises alert even when LB metric healthy.

### 14.20 — Migration from Basic to Standard changes connectivity

**Q14.096. What is the most likely failure domain or design limitation?**

**Answer:** Standard security model and explicit outbound requirements differ.

**Q14.097. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inventory SKU dependencies, NSGs and outbound design.

**Q14.098. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported migration procedure and configure explicit security/egress.

**Q14.099. What guardrail would you introduce to avoid the same issue?**

**Answer:** Rehearse migration and DNS/IP impact.

**Q14.100. What would your production validation criteria be?**

**Answer:** Inbound/outbound paths and rollback criteria verified.

---

## 15 Application Gateway

**Configuration recall:** Dedicated subnet · frontend · listener · routing rule · backend settings · pool · probe.

**Microsoft Learn:** [Backend health troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/application-gateway/application-gateway-backend-health-troubleshooting) · [DNS troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/application-gateway/troubleshoot-dns-resolution-issues)

20 production-style scenarios · 100 questions and answers.

### 15.01 — Gateway returns 502 but backend VM running

**Q15.001. What is your leading diagnosis or architectural concern?**

**Answer:** Backend probe unhealthy, TLS/DNS or connection issue.

**Q15.002. Which specific evidence would you collect before changing production?**

**Answer:** Inspect Backend Health details, access logs and custom probe.

**Q15.003. What corrective action or design choice would you recommend?**

**Answer:** Correct backend host/SNI, port, certificate or route.

**Q15.004. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Preflight backend health before listener cutover.

**Q15.005. What acceptance test would prove the fix or design is effective?**

**Answer:** Backend healthy and client request succeeds.

### 15.02 — HTTPS backend fails after cert rotation

**Q15.006. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Backend certificate chain/hostname trust mismatch.

**Q15.007. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect backend health TLS error and served chain.

**Q15.008. How would you restore the intended behavior safely?**

**Answer:** Install correct certificate or trusted root for supported private CA.

**Q15.009. What would you change in the long-term platform design?**

**Answer:** Coordinate backend certificate and gateway trust rotation.

**Q15.010. How would you demonstrate that the change actually worked?**

**Answer:** TLS validation succeeds without disabling security checks.

### 15.03 — App Service backend redirects to azurewebsites.net

**Q15.011. What is the most likely failure domain or design limitation?**

**Answer:** Backend host override and app redirect logic conflict.

**Q15.012. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect Host header, Location response and backend settings.

**Q15.013. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Preserve custom domain where configured or rewrite supported headers.

**Q15.014. What guardrail would you introduce to avoid the same issue?**

**Answer:** Design end-to-end hostname contract.

**Q15.015. What would your production validation criteria be?**

**Answer:** Browser stays on expected public hostname.

### 15.04 — Default probe gets 401

**Q15.016. What would you investigate first, and why?**

**Answer:** Probe endpoint requires auth.

**Q15.017. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect probe status and backend auth requirements.

**Q15.018. What is your proposed recovery action or implementation approach?**

**Answer:** Expose dedicated safe health path with suitable host/status matching.

**Q15.019. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Keep probes independent of user authentication.

**Q15.020. What would you test before closing the incident or approving the design?**

**Answer:** Healthy backend without exposing sensitive application data.

### 15.05 — Path-based route /api goes to wrong pool

**Q15.021. What is your leading diagnosis or architectural concern?**

**Answer:** Path rule priority/order or wildcard matches unexpectedly.

**Q15.022. Which specific evidence would you collect before changing production?**

**Answer:** Inspect URL path map and access log matched rule.

**Q15.023. What corrective action or design choice would you recommend?**

**Answer:** Correct path patterns and rule ordering.

**Q15.024. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Regression test route matrix.

**Q15.025. What acceptance test would prove the fix or design is effective?**

**Answer:** API and static paths reach intended pools.

### 15.06 — Gateway frontend accessible but no matching listener

**Q15.026. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Hostname/SNI or frontend port does not match.

**Q15.027. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect listener hostname, priority and TLS handshake.

**Q15.028. How would you restore the intended behavior safely?**

**Answer:** Correct listener and custom DNS binding.

**Q15.029. What would you change in the long-term platform design?**

**Answer:** Maintain listener/domain inventory.

**Q15.030. How would you demonstrate that the change actually worked?**

**Answer:** Correct domain works; unknown domain handled intentionally.

### 15.07 — Multiple sites use wildcard listener unexpectedly

**Q15.031. What is the most likely failure domain or design limitation?**

**Answer:** Rule priority and wildcard listener selection conflict.

**Q15.032. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect priorities and listener host patterns.

**Q15.033. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Set specific listener/rule priorities ahead of catch-all.

**Q15.034. What guardrail would you introduce to avoid the same issue?**

**Answer:** Test overlapping hostname routing.

**Q15.035. What would your production validation criteria be?**

**Answer:** Each hostname reaches correct app.

### 15.08 — Gateway cannot resolve private backend

**Q15.036. What would you investigate first, and why?**

**Answer:** VNet custom DNS lacks private zone forwarding.

**Q15.037. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect backend health DNS error and resolver path.

**Q15.038. What is your proposed recovery action or implementation approach?**

**Answer:** Fix conditional forwarding/private DNS links; apply supported refresh.

**Q15.039. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Central DNS dependency monitored.

**Q15.040. What would you test before closing the incident or approving the design?**

**Answer:** Gateway resolves and connects to private backend.

### 15.09 — Gateway subnet too small during autoscale

**Q15.041. What is your leading diagnosis or architectural concern?**

**Answer:** Insufficient IPs for additional instances and maintenance.

**Q15.042. Which specific evidence would you collect before changing production?**

**Answer:** Inspect subnet usage and autoscale max/config.

**Q15.043. What corrective action or design choice would you recommend?**

**Answer:** Migrate/resize through supported subnet approach.

**Q15.044. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Reserve dedicated capacity for peak and upgrades.

**Q15.045. What acceptance test would prove the fix or design is effective?**

**Answer:** Scale to required instances without IP exhaustion.

### 15.10 — Gateway subnet UDR breaks management/health

**Q15.046. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Unsupported route topology or asymmetric path.

**Q15.047. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect effective routes and SKU-specific networking requirements.

**Q15.048. How would you restore the intended behavior safely?**

**Answer:** Remove unsupported forced tunnel or use supported network isolation design.

**Q15.049. What would you change in the long-term platform design?**

**Answer:** Review gateway-specific route constraints before change.

**Q15.050. How would you demonstrate that the change actually worked?**

**Answer:** Provisioning, probes and traffic remain healthy.

### 15.11 — WAF enabled and legitimate requests return 403

**Q15.051. What is the most likely failure domain or design limitation?**

**Answer:** Managed/custom rule blocks legitimate payload.

**Q15.052. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect firewall log rule ID, match details and transaction ID.

**Q15.053. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Apply narrow rule exclusion or application fix.

**Q15.054. What guardrail would you introduce to avoid the same issue?**

**Answer:** Stage WAF updates in detection/canary before prevention.

**Q15.055. What would your production validation criteria be?**

**Answer:** Legitimate request allowed; attack test still blocked.

### 15.12 — Gateway certificate from Key Vault inaccessible

**Q15.056. What would you investigate first, and why?**

**Answer:** UAMI role, vault network or secret URI invalid.

**Q15.057. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect listener state, vault audit and MI config.

**Q15.058. What is your proposed recovery action or implementation approach?**

**Answer:** Restore secret get and supported vault connectivity.

**Q15.059. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Monitor cert lifecycle and MI access.

**Q15.060. What would you test before closing the incident or approving the design?**

**Answer:** Listener serves renewed certificate.

### 15.13 — Backend receives wrong client IP

**Q15.061. What is your leading diagnosis or architectural concern?**

**Answer:** Gateway is L7 proxy; source IP is gateway, client info in forwarded headers.

**Q15.062. Which specific evidence would you collect before changing production?**

**Answer:** Inspect X-Forwarded-For and application trust configuration.

**Q15.063. What corrective action or design choice would you recommend?**

**Answer:** Configure trusted proxy processing and sanitize incoming headers.

**Q15.064. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Restrict backend access to trusted gateway.

**Q15.065. What acceptance test would prove the fix or design is effective?**

**Answer:** Application logs correct client IP without spoof bypass.

### 15.14 — Backend timeout only on large reports

**Q15.066. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Backend response exceeds configured request timeout or resource limits.

**Q15.067. What would you inspect to confirm or disprove your explanation?**

**Answer:** Correlate gateway timeTaken/status with backend telemetry.

**Q15.068. How would you restore the intended behavior safely?**

**Answer:** Optimize endpoint or tune bounded request timeout.

**Q15.069. What would you change in the long-term platform design?**

**Answer:** Asynchronous jobs for long-running workloads.

**Q15.070. How would you demonstrate that the change actually worked?**

**Answer:** Large operation completes within agreed SLA.

### 15.15 — Cookie affinity causes uneven backend load

**Q15.071. What is the most likely failure domain or design limitation?**

**Answer:** Sticky sessions bind clients to instances.

**Q15.072. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect affinity setting and request distribution.

**Q15.073. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Disable affinity if stateless or use external session state.

**Q15.074. What guardrail would you introduce to avoid the same issue?**

**Answer:** Stateless horizontal scaling.

**Q15.075. What would your production validation criteria be?**

**Answer:** Load test distributes requests without session loss.

### 15.16 — Gateway HTTP-to-HTTPS redirects create loop

**Q15.076. What would you investigate first, and why?**

**Answer:** Upstream proxy/backend scheme detection incorrect.

**Q15.077. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect redirect rules, X-Forwarded-Proto and backend redirects.

**Q15.078. What is your proposed recovery action or implementation approach?**

**Answer:** Correct trusted scheme handling and redirect location.

**Q15.079. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** One authoritative redirect policy across layers.

**Q15.080. What would you test before closing the incident or approving the design?**

**Answer:** HTTP redirects once and HTTPS returns application.

### 15.17 — Blue-green backend migration drops requests

**Q15.081. What is your leading diagnosis or architectural concern?**

**Answer:** New pool not healthy before rule switch.

**Q15.082. Which specific evidence would you collect before changing production?**

**Answer:** Inspect health and deployment timestamps.

**Q15.083. What corrective action or design choice would you recommend?**

**Answer:** Prewarm pool and switch rule after health gate.

**Q15.084. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Connection draining and reversible routing changes.

**Q15.085. What acceptance test would prove the fix or design is effective?**

**Answer:** Synthetic traffic remains successful during cutover.

### 15.18 — Gateway region outage despite zone redundancy

**Q15.086. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Zone resilience does not cover region failure.

**Q15.087. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect DR region gateway and application/data availability.

**Q15.088. How would you restore the intended behavior safely?**

**Answer:** Use global routing to secondary regional gateway.

**Q15.089. What would you change in the long-term platform design?**

**Answer:** Independent regional stack and tested failover.

**Q15.090. How would you demonstrate that the change actually worked?**

**Answer:** Client traffic and data operation recover within RTO.

### 15.19 — Need private-only L7 ingress

**Q15.091. What is the most likely failure domain or design limitation?**

**Answer:** Public frontend isn't required for every supported design.

**Q15.092. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect SKU/network isolation support and DNS requirements.

**Q15.093. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Configure supported private frontend and internal DNS.

**Q15.094. What guardrail would you introduce to avoid the same issue?**

**Answer:** Separate private ingress from public exposure.

**Q15.095. What would your production validation criteria be?**

**Answer:** Private client succeeds; public path unavailable.

### 15.20 — App Gateway and LB chained unnecessarily

**Q15.096. What would you investigate first, and why?**

**Answer:** Both layers may duplicate balancing without requirement.

**Q15.097. What evidence should distinguish this issue from other possible causes?**

**Answer:** Map TLS, L7 routing, backend scaling and health needs.

**Q15.098. What is your proposed recovery action or implementation approach?**

**Answer:** Remove redundant LB or retain for justified topology.

**Q15.099. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Architecture decision based on failure domains and protocol.

**Q15.100. What would you test before closing the incident or approving the design?**

**Answer:** Equivalent routing and resilience with reduced complexity.

---

## 16 WAF

**Configuration recall:** Policy · mode · managed rules · custom rules · exclusions · association · diagnostics.

**Microsoft Learn:** [Secure Front Door](https://learn.microsoft.com/en-us/azure/frontdoor/secure-front-door) · [Application Gateway WAF overview](https://learn.microsoft.com/en-us/azure/web-application-firewall/ag/ag-overview)

20 production-style scenarios · 100 questions and answers.

### 16.01 — Legitimate JSON request blocked by SQL injection rule

**Q16.001. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Managed rule false positive on specific field.

**Q16.002. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect WAF transaction/rule ID and matched variable with sensitive data redacted.

**Q16.003. How would you restore the intended behavior safely?**

**Answer:** Use narrow field/rule exclusion or application encoding fix.

**Q16.004. What would you change in the long-term platform design?**

**Answer:** Tune on representative traffic before prevention rollout.

**Q16.005. How would you demonstrate that the change actually worked?**

**Answer:** Legitimate request allowed; malicious pattern elsewhere blocked.

### 16.02 — WAF detection mode expected to stop requests

**Q16.006. What is the most likely failure domain or design limitation?**

**Answer:** Detection records matches without enforcement.

**Q16.007. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect policy mode and logs.

**Q16.008. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Move to prevention after tuning and approval.

**Q16.009. What guardrail would you introduce to avoid the same issue?**

**Answer:** Stage enforcement and monitor false positives.

**Q16.010. What would your production validation criteria be?**

**Answer:** Attack simulation blocked in prevention mode.

### 16.03 — Custom Allow rule bypasses managed checks

**Q16.011. What would you investigate first, and why?**

**Answer:** Terminal allow can skip later managed processing.

**Q16.012. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect custom rule priority/action and evaluation flow.

**Q16.013. What is your proposed recovery action or implementation approach?**

**Answer:** Replace broad allow with precise exclusion or scoped rule.

**Q16.014. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Review custom rule ordering and bypass implications.

**Q16.015. What would you test before closing the incident or approving the design?**

**Answer:** Allowed valid traffic works; malicious traffic still blocked.

### 16.04 — IP block rule ineffective behind reverse proxy

**Q16.016. What is your leading diagnosis or architectural concern?**

**Answer:** Observed source IP differs from intended client IP.

**Q16.017. Which specific evidence would you collect before changing production?**

**Answer:** Inspect platform-specific client IP match variable and headers.

**Q16.018. What corrective action or design choice would you recommend?**

**Answer:** Use supported trusted client IP variable and restrict origin.

**Q16.019. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Do not trust arbitrary forwarded headers.

**Q16.020. What acceptance test would prove the fix or design is effective?**

**Answer:** Controlled request from blocked IP denied.

### 16.05 — WAF rate limit doesn't evenly protect API

**Q16.021. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Rate limit key/window and distributed behavior differ from application quotas.

**Q16.022. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect matched rule, grouping and observed request rates.

**Q16.023. How would you restore the intended behavior safely?**

**Answer:** Tune supported rate rule and add backend/API throttling.

**Q16.024. What would you change in the long-term platform design?**

**Answer:** Layer edge abuse protection with per-identity quotas.

**Q16.025. How would you demonstrate that the change actually worked?**

**Answer:** Burst traffic limited while normal clients work.

### 16.06 — Front Door WAF configured but origin direct access possible

**Q16.026. What is the most likely failure domain or design limitation?**

**Answer:** WAF protects only traffic traversing Front Door.

**Q16.027. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect origin public access and accepted sources.

**Q16.028. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported Private Link or origin restrictions plus FDID validation.

**Q16.029. What guardrail would you introduce to avoid the same issue?**

**Answer:** Eliminate direct origin bypass.

**Q16.030. What would your production validation criteria be?**

**Answer:** Direct origin denied; Front Door path allowed.

### 16.07 — App Gateway WAF rule update breaks upload

**Q16.031. What would you investigate first, and why?**

**Answer:** Request body inspection/size settings or managed rule changed.

**Q16.032. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect firewall log and policy request body limits.

**Q16.033. What is your proposed recovery action or implementation approach?**

**Answer:** Tune supported limits and targeted exclusion after security review.

**Q16.034. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Test large multipart/JSON uploads in staging.

**Q16.035. What would you test before closing the incident or approving the design?**

**Answer:** Expected upload works; prohibited payload still rejected.

### 16.08 — WAF policy associated with wrong listener/domain

**Q16.036. What is your leading diagnosis or architectural concern?**

**Answer:** Policy association scope doesn't cover target traffic.

**Q16.037. Which specific evidence would you collect before changing production?**

**Answer:** Inspect gateway listener/path policy or Front Door security policy.

**Q16.038. What corrective action or design choice would you recommend?**

**Answer:** Associate correct policy at intended scope.

**Q16.039. How would you prevent recurrence or reduce the blast radius?**

**Answer:** IaC validates policy-to-domain/path mapping.

**Q16.040. What acceptance test would prove the fix or design is effective?**

**Answer:** Test target hostname and confirm WAF log entry.

### 16.09 — WAF logs missing for blocked traffic

**Q16.041. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Diagnostics disabled or queried wrong workspace/category.

**Q16.042. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect diagnostic settings and log delivery.

**Q16.043. How would you restore the intended behavior safely?**

**Answer:** Enable supported firewall/access logs and query correct table.

**Q16.044. What would you change in the long-term platform design?**

**Answer:** Central log retention and alerting baseline.

**Q16.045. How would you demonstrate that the change actually worked?**

**Answer:** Controlled blocked request appears with transaction ID.

### 16.10 — WAF reports block but application returns 403 too

**Q16.046. What is the most likely failure domain or design limitation?**

**Answer:** Multiple layers generate same HTTP status.

**Q16.047. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Correlate edge/gateway access and WAF logs with backend trace.

**Q16.048. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Fix actual blocking layer, not blindly change WAF.

**Q16.049. What guardrail would you introduce to avoid the same issue?**

**Answer:** Propagate correlation IDs across layers.

**Q16.050. What would your production validation criteria be?**

**Answer:** Trace proves source of response and intended fix.

### 16.11 — Bot management enabled but legitimate crawler blocked

**Q16.051. What would you investigate first, and why?**

**Answer:** Bot category/rule classification or custom rule mismatch.

**Q16.052. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect bot rule IDs and request identity evidence.

**Q16.053. What is your proposed recovery action or implementation approach?**

**Answer:** Use narrow approved exception or appropriate bot rule action.

**Q16.054. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Review bot traffic and rate controls periodically.

**Q16.055. What would you test before closing the incident or approving the design?**

**Answer:** Approved crawler allowed; unwanted automation blocked.

### 16.12 — Geo-blocking denies corporate VPN users

**Q16.056. What is your leading diagnosis or architectural concern?**

**Answer:** Edge sees VPN egress geography, not user's physical location.

**Q16.057. Which specific evidence would you collect before changing production?**

**Answer:** Inspect matched geo rule and observed client IP.

**Q16.058. What corrective action or design choice would you recommend?**

**Answer:** Adjust business-approved geo policy or authenticated access path.

**Q16.059. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document geo controls' limitations.

**Q16.060. What acceptance test would prove the fix or design is effective?**

**Answer:** Approved VPN user succeeds; disallowed geography blocked.

### 16.13 — WAF exception applied globally to fix one API

**Q16.061. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Overbroad exclusion weakens other endpoints.

**Q16.062. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect exclusion scope and affected rules.

**Q16.063. How would you restore the intended behavior safely?**

**Answer:** Restrict to specific field/rule or dedicated path policy where supported.

**Q16.064. What would you change in the long-term platform design?**

**Answer:** Require security review for exclusions.

**Q16.065. How would you demonstrate that the change actually worked?**

**Answer:** Other endpoints still detect attack test.

### 16.14 — Encoded attack string bypass suspected

**Q16.066. What is the most likely failure domain or design limitation?**

**Answer:** Normalization/transformation or rule coverage mismatch.

**Q16.067. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare raw request and WAF rule logs in authorized test.

**Q16.068. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Update rule set, transformations or application validation.

**Q16.069. What guardrail would you introduce to avoid the same issue?**

**Answer:** Defense in depth with secure coding and testing.

**Q16.070. What would your production validation criteria be?**

**Answer:** Authorized regression test blocked or safely handled.

### 16.15 — Managed rules upgrade changes anomaly score

**Q16.071. What would you investigate first, and why?**

**Answer:** Rule set version/classification behavior changed.

**Q16.072. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare old/new WAF log rule IDs and aggregate score.

**Q16.073. What is your proposed recovery action or implementation approach?**

**Answer:** Tune targeted exclusions and stage version rollout.

**Q16.074. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Version-pinned policies with canary tests.

**Q16.075. What would you test before closing the incident or approving the design?**

**Answer:** False-positive and malicious test suites pass.

### 16.16 — WAF cannot inspect encrypted app payload semantics

**Q16.076. What is your leading diagnosis or architectural concern?**

**Answer:** TLS termination permits HTTP inspection but app-level encryption hides content.

**Q16.077. Which specific evidence would you collect before changing production?**

**Answer:** Inspect protocol and encrypted field handling.

**Q16.078. What corrective action or design choice would you recommend?**

**Answer:** Validate decrypted data safely in application; retain edge controls.

**Q16.079. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document WAF inspection boundaries.

**Q16.080. What acceptance test would prove the fix or design is effective?**

**Answer:** Application rejects invalid decrypted input.

### 16.17 — WAF used to protect raw TCP protocol

**Q16.081. How would you explain this behavior to the incident bridge or design review?**

**Answer:** HTTP WAF is not general L4 firewall.

**Q16.082. What would you inspect to confirm or disprove your explanation?**

**Answer:** Review protocol and traffic architecture.

**Q16.083. How would you restore the intended behavior safely?**

**Answer:** Use appropriate network firewall/NSG/LB controls.

**Q16.084. What would you change in the long-term platform design?**

**Answer:** Match security layer to protocol.

**Q16.085. How would you demonstrate that the change actually worked?**

**Answer:** Raw TCP allowed/denied through intended control.

### 16.18 — WAF logs contain sensitive request values

**Q16.086. What is the most likely failure domain or design limitation?**

**Answer:** Diagnostic matches may include sensitive data.

**Q16.087. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect redaction support and log access/retention.

**Q16.088. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Configure supported scrubbing and restrict log readers.

**Q16.089. What guardrail would you introduce to avoid the same issue?**

**Answer:** Data minimization in security telemetry.

**Q16.090. What would your production validation criteria be?**

**Answer:** Test sensitive field does not appear in accessible logs.

### 16.19 — DDoS event saturates application despite WAF

**Q16.091. What would you investigate first, and why?**

**Answer:** WAF addresses L7 threats; broader volumetric/architecture controls needed.

**Q16.092. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect traffic volume, latency, WAF and network telemetry.

**Q16.093. What is your proposed recovery action or implementation approach?**

**Answer:** Apply appropriate DDoS protection, edge caching/rate limits and scaling.

**Q16.094. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Layer L3/L4 and L7 defenses with runbooks.

**Q16.095. What would you test before closing the incident or approving the design?**

**Answer:** Authorized load exercise meets resiliency targets.

### 16.20 — Emergency WAF disable requested for outage

**Q16.096. What is your leading diagnosis or architectural concern?**

**Answer:** Disabling entire policy creates avoidable exposure.

**Q16.097. Which specific evidence would you collect before changing production?**

**Answer:** Identify exact blocking rule and impacted traffic.

**Q16.098. What corrective action or design choice would you recommend?**

**Answer:** Use narrow expiring exception or rollback known policy version.

**Q16.099. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Emergency exception approval and postincident review.

**Q16.100. What acceptance test would prove the fix or design is effective?**

**Answer:** Service restored while unaffected attack protections remain.

---

## 17 App Service subnet security

**Configuration recall:** Outbound integration · delegated subnet · route settings · NSG / UDR · inbound PE · DNS.

**Microsoft Learn:** [VNet integration](https://learn.microsoft.com/en-us/azure/app-service-web/web-sites-integrate-with-vnet) · [Private endpoint](https://learn.microsoft.com/en-us/azure/app-service/networking/private-endpoint)

20 production-style scenarios · 100 questions and answers.

### 17.01 — App PE and VNet integration requested in same subnet

**Q17.001. What is the most likely failure domain or design limitation?**

**Answer:** Integration subnet delegation and PE subnet requirements differ.

**Q17.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect subnet delegation and endpoint configuration.

**Q17.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use separate integration and PE subnets.

**Q17.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Explicit inbound/outbound subnet design.

**Q17.005. What would your production validation criteria be?**

**Answer:** Both integrations provision and work independently.

### 17.02 — App integration enabled but inbound still public

**Q17.006. What would you investigate first, and why?**

**Answer:** Integration controls outbound connectivity.

**Q17.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect public access and inbound endpoint settings.

**Q17.008. What is your proposed recovery action or implementation approach?**

**Answer:** Configure inbound PE and disable/restrict public access.

**Q17.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate ingress and egress security gates.

**Q17.010. What would you test before closing the incident or approving the design?**

**Answer:** Internet denied; private caller succeeds.

### 17.03 — Inbound NSG on integration subnet doesn't block app HTTP

**Q17.011. What is your leading diagnosis or architectural concern?**

**Answer:** Integration subnet not app inbound interface.

**Q17.012. Which specific evidence would you collect before changing production?**

**Answer:** Inspect actual ingress path and access restrictions.

**Q17.013. What corrective action or design choice would you recommend?**

**Answer:** Use PE subnet policies/NSGs where supported or app access controls.

**Q17.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Apply NSG at relevant network boundary.

**Q17.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Disallowed inbound path blocked.

### 17.04 — Outbound NSG denies Key Vault despite PE

**Q17.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** NSG rule or destination route blocks private egress.

**Q17.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect integration subnet outbound rules and DNS answer.

**Q17.018. How would you restore the intended behavior safely?**

**Answer:** Allow intended private endpoint destination/port.

**Q17.019. What would you change in the long-term platform design?**

**Answer:** Least-privilege egress matrix.

**Q17.020. How would you demonstrate that the change actually worked?**

**Answer:** Secret read succeeds; unrelated destination denied.

### 17.05 — App public traffic bypasses integration subnet NSG

**Q17.021. What is the most likely failure domain or design limitation?**

**Answer:** Not all outbound traffic is routed through VNet by default.

**Q17.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect outbound routing configuration and external traffic.

**Q17.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Enable appropriate all-traffic VNet routing; configure egress rules.

**Q17.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Explicit route-all design where required.

**Q17.025. What would your production validation criteria be?**

**Answer:** Public test destination follows approved egress path.

### 17.06 — Route all enabled but internet calls fail

**Q17.026. What would you investigate first, and why?**

**Answer:** UDR/firewall/NAT lacks required outbound path.

**Q17.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect integration subnet routes, firewall denies and DNS.

**Q17.028. What is your proposed recovery action or implementation approach?**

**Answer:** Allow necessary destinations through approved egress.

**Q17.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Dependency allowlist and application smoke tests.

**Q17.030. What would you test before closing the incident or approving the design?**

**Answer:** Required external API works; unauthorized destination denied.

### 17.07 — PE subnet NSG changes have no effect

**Q17.031. What is your leading diagnosis or architectural concern?**

**Answer:** PE network policies may be disabled.

**Q17.032. Which specific evidence would you collect before changing production?**

**Answer:** Inspect privateEndpointNetworkPolicies setting.

**Q17.033. What corrective action or design choice would you recommend?**

**Answer:** Enable supported NSG policies and configure exact rules.

**Q17.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document policy setting per endpoint subnet.

**Q17.035. What acceptance test would prove the fix or design is effective?**

**Answer:** Allowed source reaches PE; prohibited source denied.

### 17.08 — App access restrictions expected on private endpoint traffic

**Q17.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** App Service access restrictions don't evaluate PE traffic the same way as public ingress.

**Q17.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect actual path and PE network controls.

**Q17.038. How would you restore the intended behavior safely?**

**Answer:** Use PE subnet NSG policies and app authentication as appropriate.

**Q17.039. What would you change in the long-term platform design?**

**Answer:** Design private path protection explicitly.

**Q17.040. How would you demonstrate that the change actually worked?**

**Answer:** Unauthorized private source/auth request denied.

### 17.09 — Scale operation fails after subnet fills

**Q17.041. What is the most likely failure domain or design limitation?**

**Answer:** Integration consumes IPs per instance and temporary scaling overhead.

**Q17.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect plan instance count and subnet utilization.

**Q17.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Move to appropriately sized delegated subnet through supported process.

**Q17.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Reserve capacity for max scale and platform operations.

**Q17.045. What would your production validation criteria be?**

**Answer:** Scale-out and scale-in succeed.

### 17.10 — App accesses storage via service endpoint but subnet rule missing

**Q17.046. What would you investigate first, and why?**

**Answer:** Service endpoint/source subnet and storage firewall not aligned.

**Q17.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect integration subnet endpoint and target network rules.

**Q17.048. What is your proposed recovery action or implementation approach?**

**Answer:** Configure correct source subnet endpoint and target allow rule.

**Q17.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Use PE where private-only is needed.

**Q17.050. What would you test before closing the incident or approving the design?**

**Answer:** App data call succeeds; unapproved subnet denied.

### 17.11 — App needs fixed egress address for vendor

**Q17.051. What is your leading diagnosis or architectural concern?**

**Answer:** VNet integration alone doesn't guarantee stable internet IP.

**Q17.052. Which specific evidence would you collect before changing production?**

**Answer:** Inspect NAT/Firewall route and observed source IP.

**Q17.053. What corrective action or design choice would you recommend?**

**Answer:** Use NAT Gateway or approved Firewall egress with required routing.

**Q17.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document egress IP contract and ownership.

**Q17.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Vendor sees only approved source IPs.

### 17.12 — Private SCM deployment blocked by DNS

**Q17.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** SCM record absent or agent not on private path.

**Q17.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Resolve scm hostname from deployment agent.

**Q17.058. How would you restore the intended behavior safely?**

**Answer:** Create correct private DNS SCM record and agent connectivity.

**Q17.059. What would you change in the long-term platform design?**

**Answer:** Include SCM in security and release design.

**Q17.060. How would you demonstrate that the change actually worked?**

**Answer:** Artifact deploys without public access.

### 17.13 — App to on-prem API fails over ExpressRoute

**Q17.061. What is the most likely failure domain or design limitation?**

**Answer:** Gateway routes, integration routing or return path missing.

**Q17.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect VNet gateway propagation, UDR and app TCP test.

**Q17.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore symmetric hybrid route and firewall permissions.

**Q17.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document hybrid dependencies with return routes.

**Q17.065. What would your production validation criteria be?**

**Answer:** App accesses on-prem API; on-prem unauthorized source denied.

### 17.14 — App integration subnet routes to firewall but DNS leaks

**Q17.066. What would you investigate first, and why?**

**Answer:** App uses resolver not aligned to firewall DNS architecture.

**Q17.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect app DNS configuration and firewall DNS proxy logs.

**Q17.068. What is your proposed recovery action or implementation approach?**

**Answer:** Configure approved private resolver path.

**Q17.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Secure DNS as part of egress control.

**Q17.070. What would you test before closing the incident or approving the design?**

**Answer:** Private names resolve and DNS queries use approved resolver.

### 17.15 — Two apps on same integration subnet need different egress

**Q17.071. What is your leading diagnosis or architectural concern?**

**Answer:** Subnet NSG/UDR applies broadly to apps sharing subnet.

**Q17.072. Which specific evidence would you collect before changing production?**

**Answer:** Inspect subnet sharing and trust boundaries.

**Q17.073. What corrective action or design choice would you recommend?**

**Answer:** Separate integration subnets/plans where required and supported.

**Q17.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Segment workloads by egress policy.

**Q17.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Each app reaches only its approved destinations.

### 17.16 — App slot has no VNet integration after swap

**Q17.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Networking configuration is slot-specific.

**Q17.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect VNet integration on both slots.

**Q17.078. How would you restore the intended behavior safely?**

**Answer:** Configure and validate each slot separately.

**Q17.079. What would you change in the long-term platform design?**

**Answer:** Slot networking parity and independent identities.

**Q17.080. How would you demonstrate that the change actually worked?**

**Answer:** Pre/post-swap outbound private access works.

### 17.17 — PE uses hub subnet but app backend in spoke

**Q17.081. What is the most likely failure domain or design limitation?**

**Answer:** PE location and service location are independent; clients need hub reachability.

**Q17.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect PE DNS and peering/route from intended consumers.

**Q17.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Configure approved connectivity and DNS links.

**Q17.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Central PE strategy with defined trust boundaries.

**Q17.085. What would your production validation criteria be?**

**Answer:** Authorized spokes reach private app; isolated ones fail.

### 17.18 — Forced tunnel causes storage access failure

**Q17.086. What would you investigate first, and why?**

**Answer:** Storage path and service endpoint/PE/UDR behavior conflict.

**Q17.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect storage hostname, effective route design and firewall logs.

**Q17.088. What is your proposed recovery action or implementation approach?**

**Answer:** Use supported private endpoint/service routing and correct egress policy.

**Q17.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Test critical platform dependencies before route changes.

**Q17.090. What would you test before closing the incident or approving the design?**

**Answer:** App reads/writes storage during route-all operation.

### 17.19 — Private app still vulnerable to unauthorized internal user

**Q17.091. What is your leading diagnosis or architectural concern?**

**Answer:** Network admission is not authentication.

**Q17.092. Which specific evidence would you collect before changing production?**

**Answer:** Inspect App Service auth settings and token validation.

**Q17.093. What corrective action or design choice would you recommend?**

**Answer:** Enforce Entra/app authentication and least privilege.

**Q17.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Zero-trust architecture for private apps.

**Q17.095. What acceptance test would prove the fix or design is effective?**

**Answer:** Authorized user works; anonymous private user denied.

### 17.20 — Security team asks for proof of subnet controls

**Q17.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Configuration screenshots don't prove effective data path.

**Q17.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Collect subnet delegation, PE policies, NSG/route settings and runtime tests.

**Q17.098. How would you restore the intended behavior safely?**

**Answer:** Run approved positive/negative tests from each source network.

**Q17.099. What would you change in the long-term platform design?**

**Answer:** Maintain connectivity matrix as code/evidence.

**Q17.100. How would you demonstrate that the change actually worked?**

**Answer:** Ingress, egress, SCM and identity tests all match policy.

---

## 18 Front Door

**Configuration recall:** Profile · endpoint · custom domain · route · origin group · origin · rules · WAF.

**Microsoft Learn:** [Front Door best practices](https://learn.microsoft.com/en-us/azure/frontdoor/best-practices) · [Private Link origins](https://learn.microsoft.com/en-us/azure/frontdoor/private-link) · [Health probes](https://learn.microsoft.com/en-us/azure/frontdoor/health-probes)

20 production-style scenarios · 100 questions and answers.

### 18.01 — Front Door returns 503 while origin direct works

**Q18.001. What would you investigate first, and why?**

**Answer:** Origin probe, host header or origin connectivity invalid.

**Q18.002. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect origin health percentage, access logs and probe details.

**Q18.003. What is your proposed recovery action or implementation approach?**

**Answer:** Correct origin host header, probe path or network admission.

**Q18.004. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Test origin through actual Front Door path before cutover.

**Q18.005. What would you test before closing the incident or approving the design?**

**Answer:** Front Door returns successful request and healthy origin metric.

### 18.02 — Origin TLS validation fails

**Q18.006. What is your leading diagnosis or architectural concern?**

**Answer:** Origin certificate name/chain doesn't match configured origin hostname.

**Q18.007. Which specific evidence would you collect before changing production?**

**Answer:** Inspect origin certificate and configured hostname.

**Q18.008. What corrective action or design choice would you recommend?**

**Answer:** Use matching valid certificate and origin hostname.

**Q18.009. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Automate certificate lifecycle and hostname validation.

**Q18.010. What acceptance test would prove the fix or design is effective?**

**Answer:** Secure origin handshake succeeds without disabling checks.

### 18.03 — Private Link origin remains pending

**Q18.011. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Origin owner must approve managed private endpoint.

**Q18.012. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect Front Door origin private link status and target connection.

**Q18.013. How would you restore the intended behavior safely?**

**Answer:** Approve correct connection for supported Premium origin.

**Q18.014. What would you change in the long-term platform design?**

**Answer:** Plan origin approval in release workflow.

**Q18.015. How would you demonstrate that the change actually worked?**

**Answer:** Private origin healthy and public access disabled.

### 18.04 — Direct App Service origin bypasses WAF

**Q18.016. What is the most likely failure domain or design limitation?**

**Answer:** Origin public access allows requests outside Front Door.

**Q18.017. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect origin access restrictions and FDID validation.

**Q18.018. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported Private Link or AzureFrontDoor.Backend plus expected X-Azure-FDID.

**Q18.019. What guardrail would you introduce to avoid the same issue?**

**Answer:** Origin accepts only trusted Front Door path.

**Q18.020. What would your production validation criteria be?**

**Answer:** Direct request denied; Front Door allowed.

### 18.05 — Custom domain shows pending validation

**Q18.021. What would you investigate first, and why?**

**Answer:** DNS validation TXT missing or incorrect.

**Q18.022. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect domain validation state and authoritative TXT.

**Q18.023. What is your proposed recovery action or implementation approach?**

**Answer:** Publish expected TXT and correct CNAME/alias routing.

**Q18.024. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Automate domain ownership/renewal monitoring.

**Q18.025. What would you test before closing the incident or approving the design?**

**Answer:** Domain validated and HTTPS works.

### 18.06 — Managed certificate renewal fails

**Q18.026. What is your leading diagnosis or architectural concern?**

**Answer:** Domain DNS ownership/routing requirements no longer satisfied.

**Q18.027. Which specific evidence would you collect before changing production?**

**Answer:** Inspect certificate status and authoritative DNS.

**Q18.028. What corrective action or design choice would you recommend?**

**Answer:** Restore required domain validation configuration.

**Q18.029. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Alert on certificate expiration and validation changes.

**Q18.030. What acceptance test would prove the fix or design is effective?**

**Answer:** New certificate active before expiry.

### 18.07 — Global failover not occurring

**Q18.031. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Both origins same priority/health or unhealthy probe design.

**Q18.032. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect origin priority, enabled state and probe status.

**Q18.033. How would you restore the intended behavior safely?**

**Answer:** Set desired priority/weights and meaningful health probe.

**Q18.034. What would you change in the long-term platform design?**

**Answer:** Test regional outage including data dependency.

**Q18.035. How would you demonstrate that the change actually worked?**

**Answer:** Requests route to healthy secondary within target.

### 18.08 — Traffic does not match configured weights

**Q18.036. What is the most likely failure domain or design limitation?**

**Answer:** Latency selection and health/priority filter precede weights.

**Q18.037. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect origin selection parameters, health and geographic latency.

**Q18.038. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Set same priority and appropriate latency sensitivity for desired split.

**Q18.039. What guardrail would you introduce to avoid the same issue?**

**Answer:** Treat weights as eligible-origin distribution, not guaranteed global percentage.

**Q18.040. What would your production validation criteria be?**

**Answer:** Sample representative traffic and compare eligible-origin distribution.

### 18.09 — Cache serves stale product prices

**Q18.041. What would you investigate first, and why?**

**Answer:** Cache rules/TTL and origin Cache-Control don't fit dynamic content.

**Q18.042. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect cache status, Age and rule set.

**Q18.043. What is your proposed recovery action or implementation approach?**

**Answer:** Disable caching for dynamic personalized routes or correct TTL/purge.

**Q18.044. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Cache only safely shareable content.

**Q18.045. What would you test before closing the incident or approving the design?**

**Answer:** Updated prices appear within intended freshness.

### 18.10 — Private user data served from cache

**Q18.046. What is your leading diagnosis or architectural concern?**

**Answer:** Cache key ignores authorization or relevant request variation.

**Q18.047. Which specific evidence would you collect before changing production?**

**Answer:** Inspect route cache behavior and response headers.

**Q18.048. What corrective action or design choice would you recommend?**

**Answer:** Disable caching for authenticated/personalized responses; purge affected cache.

**Q18.049. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Security review of cache key and content classification.

**Q18.050. What acceptance test would prove the fix or design is effective?**

**Answer:** Two user sessions never share private response.

### 18.11 — Query-string variations return wrong content

**Q18.051. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Configured cache key ignores relevant parameters.

**Q18.052. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect caching query-string behavior and request URLs.

**Q18.053. How would you restore the intended behavior safely?**

**Answer:** Include required query parameters or disable cache.

**Q18.054. What would you change in the long-term platform design?**

**Answer:** Document cache-key semantics for each route.

**Q18.055. How would you demonstrate that the change actually worked?**

**Answer:** Different valid query values yield correct content.

### 18.12 — Rule set redirects create loop

**Q18.056. What is the most likely failure domain or design limitation?**

**Answer:** Multiple proxy/origin layers enforce conflicting redirects.

**Q18.057. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect Location sequence, scheme and rule order.

**Q18.058. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Consolidate redirect logic and trusted forwarded scheme.

**Q18.059. What guardrail would you introduce to avoid the same issue?**

**Answer:** Test HTTP/HTTPS and canonical domains together.

**Q18.060. What would your production validation criteria be?**

**Answer:** Single redirect leads to successful HTTPS.

### 18.13 — Origin sees edge IP instead of client

**Q18.061. What would you investigate first, and why?**

**Answer:** Front Door is reverse proxy; client IP represented in headers.

**Q18.062. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect trusted header chain and origin restrictions.

**Q18.063. What is your proposed recovery action or implementation approach?**

**Answer:** Use trusted proxy-aware client IP handling.

**Q18.064. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Prevent header spoofing via origin isolation.

**Q18.065. What would you test before closing the incident or approving the design?**

**Answer:** Known client recorded correctly and spoof attempts fail.

### 18.14 — Latency higher than direct origin for some users

**Q18.066. What is your leading diagnosis or architectural concern?**

**Answer:** Edge-to-origin path, cache miss or TLS overhead adds latency.

**Q18.067. Which specific evidence would you collect before changing production?**

**Answer:** Compare regional synthetic timing, cache status and origin duration.

**Q18.068. What corrective action or design choice would you recommend?**

**Answer:** Tune cache/origin location or retain direct path only if justified and secure.

**Q18.069. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Measure global P95 and business SLA rather than assume improvement.

**Q18.070. What acceptance test would prove the fix or design is effective?**

**Answer:** Representative regions meet latency objective.

### 18.15 — Probe volume overloads origin

**Q18.071. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Distributed edge probes create more requests than expected.

**Q18.072. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect health path request volume and origin resource metrics.

**Q18.073. How would you restore the intended behavior safely?**

**Answer:** Use lightweight HEAD/GET supported probe and appropriate interval.

**Q18.074. What would you change in the long-term platform design?**

**Answer:** Capacity plan probe traffic separately.

**Q18.075. How would you demonstrate that the change actually worked?**

**Answer:** Probe healthy with minimal CPU overhead.

### 18.16 — Front Door route wildcard steals API request

**Q18.076. What is the most likely failure domain or design limitation?**

**Answer:** Route matching protocol/domain/path or rules set conflict.

**Q18.077. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect matched route and effective configuration.

**Q18.078. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct path/domain patterns and rule processing.

**Q18.079. What guardrail would you introduce to avoid the same issue?**

**Answer:** Route matrix regression tests.

**Q18.080. What would your production validation criteria be?**

**Answer:** API, static and default paths map correctly.

### 18.17 — Large origin response times out

**Q18.081. What would you investigate first, and why?**

**Answer:** Origin response timeout or slow backend application.

**Q18.082. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect access logs and backend request timing.

**Q18.083. What is your proposed recovery action or implementation approach?**

**Answer:** Optimize backend or tune supported origin timeout; async processing.

**Q18.084. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Set service time budgets and monitor tail latency.

**Q18.085. What would you test before closing the incident or approving the design?**

**Answer:** Representative long request completes within SLA.

### 18.18 — Front Door failover succeeds but users see stale database

**Q18.086. What is your leading diagnosis or architectural concern?**

**Answer:** Traffic failover doesn't guarantee data replication consistency.

**Q18.087. Which specific evidence would you collect before changing production?**

**Answer:** Inspect secondary DB state and write routing.

**Q18.088. What corrective action or design choice would you recommend?**

**Answer:** Coordinate data promotion before accepting writes.

**Q18.089. How would you prevent recurrence or reduce the blast radius?**

**Answer:** DR orchestration includes data RPO and split-brain protection.

**Q18.090. What acceptance test would prove the fix or design is effective?**

**Answer:** Secondary region transaction and reconciliation succeed.

### 18.19 — WAF policy blocks one custom domain only

**Q18.091. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Security policy associations or rule differences.

**Q18.092. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect domain/path associations and WAF logs.

**Q18.093. How would you restore the intended behavior safely?**

**Answer:** Align intended policy or narrow exception.

**Q18.094. What would you change in the long-term platform design?**

**Answer:** Central policy versioning and domain coverage tests.

**Q18.095. How would you demonstrate that the change actually worked?**

**Answer:** Expected behavior across all domains.

### 18.20 — Global endpoint deployment changes DNS before ready

**Q18.096. What is the most likely failure domain or design limitation?**

**Answer:** Validation, certificate or route provisioning incomplete.

**Q18.097. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect deployment status and synthetic tests on Front Door hostname.

**Q18.098. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Wait for actual readiness before DNS switch; rollback DNS if needed.

**Q18.099. What guardrail would you introduce to avoid the same issue?**

**Answer:** Lower TTL ahead; use health-gated cutover.

**Q18.100. What would your production validation criteria be?**

**Answer:** Custom domain works from representative regions.

---

## 19 Azure DNS Private Resolver

**Configuration recall:** Inbound endpoint/IP · outbound endpoint/subnet · forwarding ruleset · VNet links.

**Microsoft Learn:** [Hybrid DNS troubleshooting](https://learn.microsoft.com/en-us/troubleshoot/azure/dns/troubleshoot-azure-dns-private-resolver-hybrid-resolution-failure) · [DNS design guide](https://learn.microsoft.com/en-us/azure/networking/design-guide/dns-security)

20 production-style scenarios · 100 questions and answers.

### 19.01 — On-prem cannot resolve storage PE but Azure can

**Q19.001. What is your leading diagnosis or architectural concern?**

**Answer:** Conditional forwarder missing or points to wrong inbound IP.

**Q19.002. Which specific evidence would you collect before changing production?**

**Answer:** Query inbound IP over VPN/ER and inspect on-prem DNS rule.

**Q19.003. What corrective action or design choice would you recommend?**

**Answer:** Forward service public namespace to reachable inbound endpoint.

**Q19.004. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Redundant inbound resolution and documented forwarding zones.

**Q19.005. What acceptance test would prove the fix or design is effective?**

**Answer:** On-prem FQDN returns correct private IP.

### 19.02 — Azure VM cannot resolve corporate AD name

**Q19.006. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Outbound ruleset not linked to client VNet or forwarding rule missing.

**Q19.007. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect VNet DNS configuration, ruleset links and target DNS IP.

**Q19.008. How would you restore the intended behavior safely?**

**Answer:** Link correct VNet and add conditional forwarding suffix.

**Q19.009. What would you change in the long-term platform design?**

**Answer:** Standard ruleset per hybrid trust domain.

**Q19.010. How would you demonstrate that the change actually worked?**

**Answer:** VM resolves corporate record through approved resolver path.

### 19.03 — Inbound endpoint responds but private zone name NXDOMAIN

**Q19.011. What is the most likely failure domain or design limitation?**

**Answer:** Resolver VNet not linked to private zone or missing record.

**Q19.012. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect private zone links and A record.

**Q19.013. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Link resolver VNet and correct record.

**Q19.014. What guardrail would you introduce to avoid the same issue?**

**Answer:** Centralize private zones used by hybrid resolver.

**Q19.015. What would your production validation criteria be?**

**Answer:** Inbound query returns intended PE IP.

### 19.04 — Forwarder uses 168.63.129.16 from on-prem

**Q19.016. What would you investigate first, and why?**

**Answer:** Azure platform resolver address not reachable as general hybrid DNS server.

**Q19.017. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect forwarder IP and TCP/UDP reachability.

**Q19.018. What is your proposed recovery action or implementation approach?**

**Answer:** Use Private Resolver inbound endpoint IP.

**Q19.019. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Publish supported inbound IPs to corporate DNS teams.

**Q19.020. What would you test before closing the incident or approving the design?**

**Answer:** Queries succeed from both on-prem DNS servers.

### 19.05 — Outbound forwarding loop causes timeouts

**Q19.021. What is your leading diagnosis or architectural concern?**

**Answer:** Rule points to server that forwards same namespace back.

**Q19.022. Which specific evidence would you collect before changing production?**

**Answer:** Trace forwarding rules and DNS query path.

**Q19.023. What corrective action or design choice would you recommend?**

**Answer:** Remove loop and designate authoritative server.

**Q19.024. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document namespace ownership and direction.

**Q19.025. What acceptance test would prove the fix or design is effective?**

**Answer:** Repeated queries complete without recursion timeouts.

### 19.06 — Outbound ruleset attached to hub only

**Q19.026. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Spoke using Azure DNS doesn't automatically inherit linked ruleset.

**Q19.027. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect client VNet ruleset links.

**Q19.028. How would you restore the intended behavior safely?**

**Answer:** Link intended spoke VNets or configure deliberate central DNS design.

**Q19.029. What would you change in the long-term platform design?**

**Answer:** Automate links in landing zone onboarding.

**Q19.030. How would you demonstrate that the change actually worked?**

**Answer:** New spoke resolves on-prem namespace.

### 19.07 — Spoke uses custom DNS and expects ruleset auto-use

**Q19.031. What is the most likely failure domain or design limitation?**

**Answer:** Custom resolver can bypass Azure DNS ruleset path.

**Q19.032. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect client DNS server and forwarding chain.

**Q19.033. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Configure custom DNS to use supported resolver path.

**Q19.034. What guardrail would you introduce to avoid the same issue?**

**Answer:** Choose one resolution architecture for each VNet.

**Q19.035. What would your production validation criteria be?**

**Answer:** Client query follows intended forwarding route.

### 19.08 — Inbound endpoint subnet deployment denied

**Q19.036. What would you investigate first, and why?**

**Answer:** Subnet must meet dedicated/delegation requirements.

**Q19.037. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect subnet delegation, size and existing resources.

**Q19.038. What is your proposed recovery action or implementation approach?**

**Answer:** Create compliant dedicated resolver subnet.

**Q19.039. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Reserve resolver address space in IPAM.

**Q19.040. What would you test before closing the incident or approving the design?**

**Answer:** Inbound endpoint provisions and responds.

### 19.09 — Outbound endpoint subnet reused for VMs

**Q19.041. What is your leading diagnosis or architectural concern?**

**Answer:** Resolver endpoints require dedicated delegated subnet.

**Q19.042. Which specific evidence would you collect before changing production?**

**Answer:** Inspect subnet resources and delegation.

**Q19.043. What corrective action or design choice would you recommend?**

**Answer:** Use separate outbound endpoint subnet.

**Q19.044. How would you prevent recurrence or reduce the blast radius?**

**Answer:** IaC enforces dedicated subnet definitions.

**Q19.045. What acceptance test would prove the fix or design is effective?**

**Answer:** Endpoint and VMs provision in correct separate subnets.

### 19.10 — Conditional forwarding matches wrong suffix

**Q19.046. How would you explain this behavior to the incident bridge or design review?**

**Answer:** More-specific rule/namespace overlap sends query to unintended server.

**Q19.047. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect rule suffixes and query target.

**Q19.048. How would you restore the intended behavior safely?**

**Answer:** Correct suffix hierarchy and remove ambiguous rules.

**Q19.049. What would you change in the long-term platform design?**

**Answer:** Maintain authoritative namespace catalog.

**Q19.050. How would you demonstrate that the change actually worked?**

**Answer:** Specific and parent domain queries resolve at intended targets.

### 19.11 — TCP DNS fails while small UDP queries succeed

**Q19.051. What is the most likely failure domain or design limitation?**

**Answer:** Port 53 TCP blocked or MTU fragmentation issue.

**Q19.052. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Test TCP and UDP DNS including large responses.

**Q19.053. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Allow both transports; correct MTU/fragmentation path.

**Q19.054. What guardrail would you introduce to avoid the same issue?**

**Answer:** Hybrid DNS test suite includes large records.

**Q19.055. What would your production validation criteria be?**

**Answer:** Large DNS responses resolve reliably.

### 19.12 — Primary corporate DNS outage breaks Azure resolution

**Q19.056. What would you investigate first, and why?**

**Answer:** Only one forwarding target configured/reachable.

**Q19.057. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect rule targets and DNS server health.

**Q19.058. What is your proposed recovery action or implementation approach?**

**Answer:** Add independent reachable target DNS servers.

**Q19.059. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Resilient forwarding across failure domains.

**Q19.060. What would you test before closing the incident or approving the design?**

**Answer:** Resolve during controlled single-server outage.

### 19.13 — Private Resolver added but application still public IP

**Q19.061. What is your leading diagnosis or architectural concern?**

**Answer:** App runtime caches DNS or uses different custom resolver.

**Q19.062. Which specific evidence would you collect before changing production?**

**Answer:** Inspect actual runtime resolver and TTL.

**Q19.063. What corrective action or design choice would you recommend?**

**Answer:** Fix app resolver path and refresh cache safely.

**Q19.064. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Runtime-level DNS validation in deployments.

**Q19.065. What acceptance test would prove the fix or design is effective?**

**Answer:** App resolves private IP and connects.

### 19.14 — Firewall DNS proxy returns conflicting answers

**Q19.066. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Proxy upstream differs from client resolver path.

**Q19.067. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare proxy/upstream responses and private zone visibility.

**Q19.068. How would you restore the intended behavior safely?**

**Answer:** Align firewall DNS proxy to correct private resolver architecture.

**Q19.069. What would you change in the long-term platform design?**

**Answer:** Single consistent DNS hierarchy for network rules and workloads.

**Q19.070. How would you demonstrate that the change actually worked?**

**Answer:** Firewall and client resolve same allowed target.

### 19.15 — Resolver hub VNet disconnected from on-prem route

**Q19.071. What is the most likely failure domain or design limitation?**

**Answer:** Forwarded packets cannot reach corporate DNS targets.

**Q19.072. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect effective routing, ER/VPN and firewall rules.

**Q19.073. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore outbound endpoint subnet reachability to DNS servers.

**Q19.074. What guardrail would you introduce to avoid the same issue?**

**Answer:** Treat DNS as critical hybrid connectivity dependency.

**Q19.075. What would your production validation criteria be?**

**Answer:** Forwarded query succeeds via each intended link.

### 19.16 — Inbound endpoint IP changes after recreation

**Q19.076. What would you investigate first, and why?**

**Answer:** On-prem forwarders still target retired dynamic IP.

**Q19.077. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare resolver endpoint current IP and forwarder settings.

**Q19.078. What is your proposed recovery action or implementation approach?**

**Answer:** Update forwarders; use supported stable allocation where needed.

**Q19.079. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Track endpoint IP lifecycle in change process.

**Q19.080. What would you test before closing the incident or approving the design?**

**Answer:** Both on-prem DNS servers query current endpoint.

### 19.17 — Private/public mixed PaaS namespace returns NXDOMAIN

**Q19.081. What is your leading diagnosis or architectural concern?**

**Answer:** Private zone authoritative answer missing record; fallback not designed.

**Q19.082. Which specific evidence would you collect before changing production?**

**Answer:** Inspect CNAME chain, zone record and link fallback setting.

**Q19.083. What corrective action or design choice would you recommend?**

**Answer:** Use supported fallback resolution or separate designed namespace handling.

**Q19.084. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Test mixed-mode public/private services.

**Q19.085. What acceptance test would prove the fix or design is effective?**

**Answer:** Private and permitted public FQDNs resolve correctly.

### 19.18 — Resolver works in primary region only

**Q19.086. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Regional endpoint/routing dependency not redundant.

**Q19.087. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect secondary resolver, VNet links and forwarder targets.

**Q19.088. How would you restore the intended behavior safely?**

**Answer:** Deploy supported secondary regional resolver and link strategy.

**Q19.089. What would you change in the long-term platform design?**

**Answer:** Define regional DNS failover and recovery.

**Q19.090. How would you demonstrate that the change actually worked?**

**Answer:** DNS resolution survives primary regional path outage.

### 19.19 — New resolver rule deployment affects all spokes

**Q19.091. What is the most likely failure domain or design limitation?**

**Answer:** Shared ruleset blast radius broad.

**Q19.092. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inventory linked VNets and current domain dependencies.

**Q19.093. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Pilot separate ruleset or controlled rule update.

**Q19.094. What guardrail would you introduce to avoid the same issue?**

**Answer:** Version rules and test critical suffixes before broad rollout.

**Q19.095. What would your production validation criteria be?**

**Answer:** Existing and new suffixes resolve correctly across spokes.

### 19.20 — Security team asks whether resolver is DNS firewall

**Q19.096. What would you investigate first, and why?**

**Answer:** Private Resolver forwards/resolves; it is not a general DNS filtering policy engine.

**Q19.097. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect filtering requirement and current resolver/firewall design.

**Q19.098. What is your proposed recovery action or implementation approach?**

**Answer:** Use appropriate DNS security/filtering controls alongside resolver.

**Q19.099. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate authoritative resolution from threat filtering.

**Q19.100. What would you test before closing the incident or approving the design?**

**Answer:** Approved names resolve and prohibited names blocked by intended control.

---

## 20 ExpressRoute

**Configuration recall:** Circuit · provider · private peering/BGP · GatewaySubnet · gateway · connection.

**Microsoft Learn:** [ER and VPN coexistence](https://learn.microsoft.com/en-us/azure/expressroute/how-to-configure-coexisting-gateway-portal) · [Route Server support](https://learn.microsoft.com/en-us/azure/route-server/expressroute-vpn-support)

20 production-style scenarios · 100 questions and answers.

### 20.01 — Circuit Provisioned but private peering BGP down

**Q20.001. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Provider circuit/VLAN, peering IP or ASN mismatch.

**Q20.002. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect provider provisioning, peering state and both BGP sessions.

**Q20.003. How would you restore the intended behavior safely?**

**Answer:** Coordinate carrier and customer edge configuration correction.

**Q20.004. What would you change in the long-term platform design?**

**Answer:** Document circuit service key, VLAN and redundant peering details.

**Q20.005. How would you demonstrate that the change actually worked?**

**Answer:** Both BGP sessions established and expected prefixes exchanged.

### 20.02 — BGP up but Azure VM unreachable from on-prem

**Q20.006. What is the most likely failure domain or design limitation?**

**Answer:** Missing prefix advertisement, gateway connection or security rule.

**Q20.007. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect learned/advertised routes, ER connection and VM effective routes.

**Q20.008. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct advertisements/gateway association and target rules.

**Q20.009. What guardrail would you introduce to avoid the same issue?**

**Answer:** Validate control and data plane independently.

**Q20.010. What would your production validation criteria be?**

**Answer:** Bidirectional private IP application connection succeeds.

### 20.03 — ER and VPN coexist but traffic chooses VPN

**Q20.011. What would you investigate first, and why?**

**Answer:** More-specific route can win over preferred path.

**Q20.012. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare effective prefixes, BGP advertisements and route sources.

**Q20.013. What is your proposed recovery action or implementation approach?**

**Answer:** Align prefix lengths and routing policy to desired primary path.

**Q20.014. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Document failover routing and avoid accidental more-specific prefixes.

**Q20.015. What would you test before closing the incident or approving the design?**

**Answer:** Traffic uses ER normally and VPN on controlled ER failure.

### 20.04 — Single ER circuit failure causes complete outage

**Q20.016. What is your leading diagnosis or architectural concern?**

**Answer:** Dual links within one circuit may share provider/location risk.

**Q20.017. Which specific evidence would you collect before changing production?**

**Answer:** Inspect physical/provider/peering-location diversity.

**Q20.018. What corrective action or design choice would you recommend?**

**Answer:** Deploy independent diverse circuit or VPN backup as appropriate.

**Q20.019. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design for distinct failure domains.

**Q20.020. What acceptance test would prove the fix or design is effective?**

**Answer:** Controlled circuit failure preserves critical connectivity.

### 20.05 — ER gateway throughput bottleneck

**Q20.021. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Gateway SKU/data path or packet-rate limit constrains circuit.

**Q20.022. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare circuit bandwidth, gateway metrics and throughput tests.

**Q20.023. How would you restore the intended behavior safely?**

**Answer:** Choose appropriate gateway SKU/FastPath where supported.

**Q20.024. What would you change in the long-term platform design?**

**Answer:** Size circuit and gateway end to end.

**Q20.025. How would you demonstrate that the change actually worked?**

**Answer:** Peak load meets throughput and latency objectives.

### 20.06 — FastPath enabled but traffic still through gateway

**Q20.026. What is the most likely failure domain or design limitation?**

**Answer:** Some traffic/topologies unsupported by FastPath.

**Q20.027. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect gateway SKU, connection FastPath state and destination type.

**Q20.028. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported topology or size gateway for fallback traffic.

**Q20.029. What guardrail would you introduce to avoid the same issue?**

**Answer:** Validate actual data path per destination.

**Q20.030. What would your production validation criteria be?**

**Answer:** Measure supported path performance and fallback capacity.

### 20.07 — ER route table unexpectedly large

**Q20.031. What would you investigate first, and why?**

**Answer:** On-prem advertises excessive prefixes or route leak.

**Q20.032. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect BGP received routes and current prefix limits.

**Q20.033. What is your proposed recovery action or implementation approach?**

**Answer:** Summarize/filter routes at approved CE/provider boundary.

**Q20.034. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Prefix governance and route-limit alerts.

**Q20.035. What would you test before closing the incident or approving the design?**

**Answer:** Required routes present; excess prefixes removed.

### 20.08 — Route advertisement causes blackhole

**Q20.036. What is your leading diagnosis or architectural concern?**

**Answer:** Advertised prefix overlaps VNet or wrong next hop.

**Q20.037. Which specific evidence would you collect before changing production?**

**Answer:** Compare address plan and received/advertised BGP routes.

**Q20.038. What corrective action or design choice would you recommend?**

**Answer:** Withdraw erroneous prefix and correct IPAM/routing.

**Q20.039. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Route validation and change control.

**Q20.040. What acceptance test would prove the fix or design is effective?**

**Answer:** Affected prefixes route correctly without overlap.

### 20.09 — VNet peering spoke cannot access ER

**Q20.041. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Gateway transit/use remote gateway settings or routing missing.

**Q20.042. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect both peering directions and effective routes.

**Q20.043. How would you restore the intended behavior safely?**

**Answer:** Enable supported gateway transit configuration.

**Q20.044. What would you change in the long-term platform design?**

**Answer:** Landing zone peering template with route checks.

**Q20.045. How would you demonstrate that the change actually worked?**

**Answer:** Spoke can reach approved on-prem prefix.

### 20.10 — On-prem cannot resolve private PaaS over ER

**Q20.046. What is the most likely failure domain or design limitation?**

**Answer:** ER transports IP traffic but doesn't provide private DNS automatically.

**Q20.047. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect conditional forwarders and resolver reachability.

**Q20.048. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use Private Resolver inbound endpoint and appropriate private zones.

**Q20.049. What guardrail would you introduce to avoid the same issue?**

**Answer:** Hybrid DNS and ER treated as separate dependencies.

**Q20.050. What would your production validation criteria be?**

**Answer:** Private FQDN resolves and data-plane API succeeds.

### 20.11 — Microsoft peering used for private VNet access

**Q20.051. What would you investigate first, and why?**

**Answer:** Microsoft peering serves supported public Microsoft services; private peering serves VNets.

**Q20.052. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect peering type and target destination.

**Q20.053. What is your proposed recovery action or implementation approach?**

**Answer:** Configure private peering and gateway connection for VNet access.

**Q20.054. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Map service access to correct peering type.

**Q20.055. What would you test before closing the incident or approving the design?**

**Answer:** On-prem reaches private VNet subnet.

### 20.12 — Microsoft peering receives no expected public service routes

**Q20.056. What is your leading diagnosis or architectural concern?**

**Answer:** Route filter/community subscription absent or incorrect.

**Q20.057. Which specific evidence would you collect before changing production?**

**Answer:** Inspect route filter association and BGP communities.

**Q20.058. What corrective action or design choice would you recommend?**

**Answer:** Configure approved route filter for required supported services.

**Q20.059. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Restrict route imports to business need.

**Q20.060. What acceptance test would prove the fix or design is effective?**

**Answer:** Required public prefixes present; unrelated routes absent.

### 20.13 — ER described as encrypted link by default

**Q20.061. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Private connectivity does not inherently equal end-to-end encryption.

**Q20.062. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect regulatory requirement and circuit/security capabilities.

**Q20.063. How would you restore the intended behavior safely?**

**Answer:** Use supported MACsec where applicable or IPsec/application TLS as needed.

**Q20.064. What would you change in the long-term platform design?**

**Answer:** Explicit encryption threat model.

**Q20.065. How would you demonstrate that the change actually worked?**

**Answer:** Verify intended traffic encryption and failover behavior.

### 20.14 — Cross-region VNet cannot connect to circuit

**Q20.066. What is the most likely failure domain or design limitation?**

**Answer:** Circuit SKU/geopolitical connectivity constraints or gateway issue.

**Q20.067. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect circuit SKU, peering location and target VNet region.

**Q20.068. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported Standard/Premium/Local design and gateway association.

**Q20.069. What guardrail would you introduce to avoid the same issue?**

**Answer:** Plan circuit reach based on supported geography.

**Q20.070. What would your production validation criteria be?**

**Answer:** Target VNet connection established and routes learned.

### 20.15 — Circuit bandwidth upgrade doesn't improve application

**Q20.071. What would you investigate first, and why?**

**Answer:** Application, CE, gateway or single-flow bottleneck dominates.

**Q20.072. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare interface utilization, packet loss and app latency.

**Q20.073. What is your proposed recovery action or implementation approach?**

**Answer:** Fix measured bottleneck rather than only increase circuit bandwidth.

**Q20.074. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** End-to-end capacity baseline.

**Q20.075. What would you test before closing the incident or approving the design?**

**Answer:** Application throughput improves under comparable workload.

### 20.16 — Asymmetric routing after adding second ER circuit

**Q20.076. What is your leading diagnosis or architectural concern?**

**Answer:** Different forward/return BGP preference and stateful firewalls.

**Q20.077. Which specific evidence would you collect before changing production?**

**Answer:** Trace each direction and inspect BGP attributes.

**Q20.078. What corrective action or design choice would you recommend?**

**Answer:** Align route preference and inspection topology.

**Q20.079. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Plan active-active or primary-secondary routing deliberately.

**Q20.080. What acceptance test would prove the fix or design is effective?**

**Answer:** Stateful flows survive normal and failover paths.

### 20.17 — BGP failover takes too long

**Q20.081. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Detection timers/path convergence/application reconnect dominate.

**Q20.082. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect peer down timestamps and route convergence.

**Q20.083. How would you restore the intended behavior safely?**

**Answer:** Use supported BFD and appropriate routing/application settings.

**Q20.084. What would you change in the long-term platform design?**

**Answer:** Measure end-to-end recovery, not just BGP status.

**Q20.085. How would you demonstrate that the change actually worked?**

**Answer:** Controlled link failure meets RTO.

### 20.18 — ER gateway deployment blocked by GatewaySubnet

**Q20.086. What is the most likely failure domain or design limitation?**

**Answer:** Subnet size/config or unsupported NSG/UDR interferes.

**Q20.087. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect subnet name, CIDR and gateway requirements.

**Q20.088. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct supported GatewaySubnet configuration.

**Q20.089. What guardrail would you introduce to avoid the same issue?**

**Answer:** Reserve gateway capacity before hub build.

**Q20.090. What would your production validation criteria be?**

**Answer:** Gateway deploys and connection establishes.

### 20.19 — Provider claims issue is Azure but no evidence

**Q20.091. What would you investigate first, and why?**

**Answer:** Fault boundary requires independent telemetry.

**Q20.092. What evidence should distinguish this issue from other possible causes?**

**Answer:** Collect circuit/peering metrics, CE interface errors and BGP timestamps.

**Q20.093. What is your proposed recovery action or implementation approach?**

**Answer:** Open coordinated case with provider and Azure using evidence.

**Q20.094. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Shared incident runbook and escalation contacts.

**Q20.095. What would you test before closing the incident or approving the design?**

**Answer:** Identify failing segment and verify restored packet flow.

### 20.20 — ER DR test routes work but app transaction fails

**Q20.096. What is your leading diagnosis or architectural concern?**

**Answer:** DNS, firewall, identity or data dependencies not covered.

**Q20.097. Which specific evidence would you collect before changing production?**

**Answer:** Inspect full application dependency chain during failover.

**Q20.098. What corrective action or design choice would you recommend?**

**Answer:** Restore secondary dependencies and rerun transaction.

**Q20.099. How would you prevent recurrence or reduce the blast radius?**

**Answer:** DR exercise includes real business flow and rollback.

**Q20.100. What acceptance test would prove the fix or design is effective?**

**Answer:** Critical transaction completes within RTO/RPO.

---

## 21 Site-to-Site VPN

**Configuration recall:** GatewaySubnet · VPN gateway · local network gateway · connection · PSK · optional BGP.

**Microsoft Learn:** [VPN Gateway FAQ](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-vpn-faq) · [ER and VPN coexistence](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-coexist-resource-manager)

20 production-style scenarios · 100 questions and answers.

### 21.01 — Tunnel disconnected after firewall change

**Q21.001. What is the most likely failure domain or design limitation?**

**Answer:** IKE/IPsec traffic blocked or peer configuration mismatch.

**Q21.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect VPN Gateway diagnostics and on-prem IKE logs.

**Q21.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore required UDP 500/4500 and supported IPsec path/settings.

**Q21.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Change validation of VPN peer and firewall dependencies.

**Q21.005. What would your production validation criteria be?**

**Answer:** Tunnel established and bidirectional traffic works.

### 21.02 — IKE negotiation fails after PSK rotation

**Q21.006. What would you investigate first, and why?**

**Answer:** Shared keys differ between peers.

**Q21.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Check sanitized IKE authentication failure logs and change timeline.

**Q21.008. What is your proposed recovery action or implementation approach?**

**Answer:** Coordinate matching new PSK on both ends.

**Q21.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Secure PSK rotation runbook and maintenance window.

**Q21.010. What would you test before closing the incident or approving the design?**

**Answer:** New tunnel establishes; old credential no longer used.

### 21.03 — IKE phase negotiation fails despite matching PSK

**Q21.011. What is your leading diagnosis or architectural concern?**

**Answer:** Encryption/integrity/DH/PFS or lifetime proposals incompatible.

**Q21.012. Which specific evidence would you collect before changing production?**

**Answer:** Compare configured IPsec/IKE policy and peer logs.

**Q21.013. What corrective action or design choice would you recommend?**

**Answer:** Align supported proposals on both endpoints.

**Q21.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document approved crypto baseline and peer compatibility.

**Q21.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Successful rekey and traffic under approved policy.

### 21.04 — Tunnel connected but no application traffic

**Q21.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Traffic selectors, address prefixes, routing or NSG mismatch.

**Q21.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect LNG prefixes, BGP/effective routes and packet captures.

**Q21.018. How would you restore the intended behavior safely?**

**Answer:** Correct selectors/routes and security rules.

**Q21.019. What would you change in the long-term platform design?**

**Answer:** Test data plane for every advertised subnet.

**Q21.020. How would you demonstrate that the change actually worked?**

**Answer:** Bidirectional app connection succeeds.

### 21.05 — S2S without BGP cannot reach new on-prem subnet

**Q21.021. What is the most likely failure domain or design limitation?**

**Answer:** Static LNG prefixes don't include new network.

**Q21.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect LNG address spaces and on-prem return routes.

**Q21.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Add approved prefix to LNG and peer routing.

**Q21.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Coordinate IPAM changes with VPN routing updates.

**Q21.025. What would your production validation criteria be?**

**Answer:** New prefix reachable; unrelated subnet remains denied.

### 21.06 — BGP peer down while IPsec up

**Q21.026. What would you investigate first, and why?**

**Answer:** BGP peer IP/ASN or APIPA configuration mismatch.

**Q21.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect BGP peer state, tunnel and configured addresses.

**Q21.028. What is your proposed recovery action or implementation approach?**

**Answer:** Correct ASN/peer IP and supported BGP settings.

**Q21.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate tunnel and BGP monitoring.

**Q21.030. What would you test before closing the incident or approving the design?**

**Answer:** Peer established and expected routes exchanged.

### 21.07 — VPN uses wrong route after ExpressRoute deployment

**Q21.031. What is your leading diagnosis or architectural concern?**

**Answer:** Prefix length/route preference differs.

**Q21.032. Which specific evidence would you collect before changing production?**

**Answer:** Inspect effective routes and BGP advertised prefixes.

**Q21.033. What corrective action or design choice would you recommend?**

**Answer:** Align advertisements and intended backup path.

**Q21.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Test ER/VPN coexistence and failback.

**Q21.035. What acceptance test would prove the fix or design is effective?**

**Answer:** Traffic returns to primary when available.

### 21.08 — VPN traffic intermittent for large packets

**Q21.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** MTU/MSS fragmentation on IPsec path.

**Q21.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare small vs large packet tests and retransmissions.

**Q21.038. How would you restore the intended behavior safely?**

**Answer:** Tune supported MSS/MTU and allow necessary ICMP behavior.

**Q21.039. What would you change in the long-term platform design?**

**Answer:** Test application payload sizes over encrypted path.

**Q21.040. How would you demonstrate that the change actually worked?**

**Answer:** Large transfers complete without retransmission spikes.

### 21.09 — Active-active VPN only one tunnel works

**Q21.041. What is the most likely failure domain or design limitation?**

**Answer:** Second gateway instance/peer connection not configured correctly.

**Q21.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect both tunnel statuses, public IPs and peer configuration.

**Q21.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Configure redundant supported tunnels and BGP paths.

**Q21.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Validate both active paths independently.

**Q21.045. What would your production validation criteria be?**

**Answer:** Each tunnel handles traffic during peer outage.

### 21.10 — VPN throughput below SKU expectation

**Q21.046. What would you investigate first, and why?**

**Answer:** Crypto overhead, packet size, peer capacity or single-flow limits.

**Q21.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect throughput, CPU/peer stats and loss.

**Q21.048. What is your proposed recovery action or implementation approach?**

**Answer:** Address measured bottleneck and resize SKU if appropriate.

**Q21.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Load test realistic packet mix and concurrent flows.

**Q21.050. What would you test before closing the incident or approving the design?**

**Answer:** Sustained throughput meets application objective.

### 21.11 — On-prem overlaps Azure VNet address space

**Q21.051. What is your leading diagnosis or architectural concern?**

**Answer:** Routes cannot unambiguously distinguish same prefix.

**Q21.052. Which specific evidence would you collect before changing production?**

**Answer:** Inspect both address plans and route tables.

**Q21.053. What corrective action or design choice would you recommend?**

**Answer:** Renumber or configure supported VPN NAT design.

**Q21.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** IPAM overlap checks before connectivity onboarding.

**Q21.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Translated/unique networks reach intended endpoints.

### 21.12 — VPN NAT configured but BGP routes wrong

**Q21.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Translated prefix advertisement not aligned with NAT/BGP settings.

**Q21.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect NAT rules, BGP route translation settings and peer routes.

**Q21.058. How would you restore the intended behavior safely?**

**Answer:** Align supported NAT and advertised prefixes.

**Q21.059. What would you change in the long-term platform design?**

**Answer:** Document real vs translated address plan.

**Q21.060. How would you demonstrate that the change actually worked?**

**Answer:** Bidirectional translated traffic succeeds.

### 21.13 — GatewaySubnet NSG blocks VPN provisioning or traffic

**Q21.061. What is the most likely failure domain or design limitation?**

**Answer:** Gateway subnet has unsupported controls.

**Q21.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect gateway subnet NSG/UDR and gateway diagnostics.

**Q21.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Remove unsupported configuration and use supported security boundaries.

**Q21.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protect workload subnets rather than breaking gateway dependencies.

**Q21.065. What would your production validation criteria be?**

**Answer:** Gateway healthy and workload traffic controlled.

### 21.14 — VPN tunnel repeatedly rekeys and drops flows

**Q21.066. What would you investigate first, and why?**

**Answer:** Peer lifetime mismatch, DPD or connectivity instability.

**Q21.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect time-correlated IKE/IPsec logs and WAN loss.

**Q21.068. What is your proposed recovery action or implementation approach?**

**Answer:** Align supported settings and fix unstable link.

**Q21.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Monitor rekey success and tunnel transitions.

**Q21.070. What would you test before closing the incident or approving the design?**

**Answer:** Traffic survives multiple rekey cycles.

### 21.15 — Forced tunneling on-prem breaks Azure internet egress

**Q21.071. What is your leading diagnosis or architectural concern?**

**Answer:** Default route advertised to VNet without functioning return/egress.

**Q21.072. Which specific evidence would you collect before changing production?**

**Answer:** Inspect learned 0/0, effective routes and on-prem firewall.

**Q21.073. What corrective action or design choice would you recommend?**

**Answer:** Correct default route and provide approved egress path.

**Q21.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Explicit forced-tunnel design and dependency allowlist.

**Q21.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Internet traffic uses intended exit; private traffic unaffected.

### 21.16 — On-prem DNS access over VPN fails but IP ping works

**Q21.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** DNS forwarding or TCP/UDP 53 path missing.

**Q21.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Query resolver inbound IP and inspect DNS rules.

**Q21.078. How would you restore the intended behavior safely?**

**Answer:** Correct hybrid DNS forwarding and security path.

**Q21.079. What would you change in the long-term platform design?**

**Answer:** DNS included in VPN acceptance checklist.

**Q21.080. How would you demonstrate that the change actually worked?**

**Answer:** Private PaaS FQDN resolves and connection works.

### 21.17 — VPN peer uses FQDN but public IP changes

**Q21.081. What is the most likely failure domain or design limitation?**

**Answer:** Peer resolution/update behavior and gateway configuration need validation.

**Q21.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect LNG endpoint type, DNS TTL and current peer IP.

**Q21.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported FQDN configuration or update peer IP through change process.

**Q21.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Prefer stable peer addressing and monitor changes.

**Q21.085. What would your production validation criteria be?**

**Answer:** Tunnel reconnects to intended peer after change.

### 21.18 — Need multiple branches with isolated connectivity

**Q21.086. What would you investigate first, and why?**

**Answer:** Shared gateway routes can expose unintended paths.

**Q21.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect branch prefixes, routing and segmentation requirements.

**Q21.088. What is your proposed recovery action or implementation approach?**

**Answer:** Use supported segmentation/firewall/Virtual WAN architecture.

**Q21.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Define branch-to-branch and branch-to-spoke policy.

**Q21.090. What would you test before closing the incident or approving the design?**

**Answer:** Allowed branch flows work; prohibited cross-branch denied.

### 21.19 — VPN failover tested only by tunnel status

**Q21.091. What is your leading diagnosis or architectural concern?**

**Answer:** Status does not prove application recovery.

**Q21.092. Which specific evidence would you collect before changing production?**

**Answer:** Measure route convergence, DNS and business transaction.

**Q21.093. What corrective action or design choice would you recommend?**

**Answer:** Fix failed dependency and retry controlled failover.

**Q21.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document end-to-end RTO with rollback conditions.

**Q21.095. What acceptance test would prove the fix or design is effective?**

**Answer:** Actual transaction meets recovery target.

### 21.20 — Azure VPN and on-prem team disagree on root cause

**Q21.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** No shared timestamp/flow evidence.

**Q21.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Collect gateway tunnel/IKE logs, BGP state and peer captures.

**Q21.098. How would you restore the intended behavior safely?**

**Answer:** Correlate UTC timestamps and isolate failing direction.

**Q21.099. What would you change in the long-term platform design?**

**Answer:** Shared monitoring and change escalation protocol.

**Q21.100. How would you demonstrate that the change actually worked?**

**Answer:** Both teams verify restored bidirectional data flow.

---

## 22 Azure Firewall

**Configuration recall:** Firewall subnet · public/private IP · policy · rule collection groups · DNS · UDR.

**Microsoft Learn:** [Firewall design guide](https://learn.microsoft.com/en-us/azure/networking/design-guide/azure-firewall) · [Rule processing](https://learn.microsoft.com/en-us/azure/firewall/rule-processing) · [DNS settings](https://learn.microsoft.com/en-us/azure/firewall-manager/dns-settings) · [Known limitations](https://learn.microsoft.com/en-us/azure/firewall/firewall-known-issues)

20 production-style scenarios · 100 questions and answers.

### 22.01 — Application rule allows FQDN but connection denied by network rule

**Q22.001. What would you investigate first, and why?**

**Answer:** Network rules evaluated before application rules; matching deny can terminate.

**Q22.002. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect rule collection group priorities and structured network/application logs.

**Q22.003. What is your proposed recovery action or implementation approach?**

**Answer:** Remove conflicting broad network rule or narrow approved rule.

**Q22.004. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Design rule order by processing type, not priority alone.

**Q22.005. What would you test before closing the incident or approving the design?**

**Answer:** Allowed FQDN succeeds and unrelated traffic remains denied.

### 22.02 — Spoke has 0/0 UDR but traffic bypasses firewall

**Q22.006. What is your leading diagnosis or architectural concern?**

**Answer:** More-specific system/BGP/service endpoint/PE route wins.

**Q22.007. Which specific evidence would you collect before changing production?**

**Answer:** Inspect effective routes for exact destination.

**Q22.008. What corrective action or design choice would you recommend?**

**Answer:** Use supported specific UDR and network policies where needed.

**Q22.009. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Map all required inspection paths, including east-west.

**Q22.010. What acceptance test would prove the fix or design is effective?**

**Answer:** Firewall logs prove expected path for representative destinations.

### 22.03 — Firewall FQDN network rule intermittently denies

**Q22.011. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Client and firewall resolve different IPs; DNS proxy not aligned.

**Q22.012. What would you inspect to confirm or disprove your explanation?**

**Answer:** Compare DNS answers and network rule logs.

**Q22.013. How would you restore the intended behavior safely?**

**Answer:** Enable DNS proxy as required and configure clients to use it.

**Q22.014. What would you change in the long-term platform design?**

**Answer:** Consistent resolver hierarchy and DNS monitoring.

**Q22.015. How would you demonstrate that the change actually worked?**

**Answer:** Repeated FQDN flows match allowed addresses.

### 22.04 — DNAT to private VM times out

**Q22.016. What is the most likely failure domain or design limitation?**

**Answer:** Return path bypasses stateful firewall or backend port blocked.

**Q22.017. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect DNAT logs, backend NSG/guest firewall and return route.

**Q22.018. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct target mapping and symmetric routing.

**Q22.019. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document ingress return path and test through firewall.

**Q22.020. What would your production validation criteria be?**

**Answer:** External client connects; direct backend access denied.

### 22.05 — Internet egress fails under high connection count

**Q22.021. What would you investigate first, and why?**

**Answer:** SNAT port exhaustion.

**Q22.022. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect SNAT port utilization and outbound connection metrics.

**Q22.023. What is your proposed recovery action or implementation approach?**

**Answer:** Use connection pooling and supported NAT Gateway integration/add public IP capacity.

**Q22.024. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Capacity plan based on flows and destinations.

**Q22.025. What would you test before closing the incident or approving the design?**

**Answer:** Peak traffic succeeds with bounded SNAT utilization.

### 22.06 — East-west traffic unexpectedly SNATed

**Q22.026. What is your leading diagnosis or architectural concern?**

**Answer:** Application vs network rule and private range configuration affect source NAT.

**Q22.027. Which specific evidence would you collect before changing production?**

**Answer:** Inspect rule type, configured private ranges and backend observed source.

**Q22.028. What corrective action or design choice would you recommend?**

**Answer:** Adjust supported network rules/private range behavior to intended design.

**Q22.029. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Document source preservation requirements and return routing.

**Q22.030. What acceptance test would prove the fix or design is effective?**

**Answer:** Backend receives expected source identity.

### 22.07 — Firewall policy parent change affects all regions

**Q22.031. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Child policies inherit parent rules and settings.

**Q22.032. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect inherited rule collection groups and policy change history.

**Q22.033. How would you restore the intended behavior safely?**

**Answer:** Roll back incompatible parent update or stage approved child changes.

**Q22.034. What would you change in the long-term platform design?**

**Answer:** Canary policy and centralized change approval.

**Q22.035. How would you demonstrate that the change actually worked?**

**Answer:** All regional connectivity matrices pass.

### 22.08 — Firewall Premium TLS inspection breaks pinned certificates

**Q22.036. What is the most likely failure domain or design limitation?**

**Answer:** Client rejects firewall-issued substitute certificate.

**Q22.037. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect TLS inspection logs and application certificate validation.

**Q22.038. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use approved narrow no-inspection exception or update trusted CA where appropriate.

**Q22.039. What guardrail would you introduce to avoid the same issue?**

**Answer:** Classify pinned/mTLS workloads before inspection rollout.

**Q22.040. What would your production validation criteria be?**

**Answer:** Required TLS sessions work; unrelated traffic remains inspected.

### 22.09 — TLS inspection CA certificate unavailable

**Q22.041. What would you investigate first, and why?**

**Answer:** Key Vault cert access/identity configuration failed.

**Q22.042. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect firewall policy TLS settings, vault audit and certificate state.

**Q22.043. What is your proposed recovery action or implementation approach?**

**Answer:** Restore supported MI access and valid CA material.

**Q22.044. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Monitor CA lifecycle and test rotation.

**Q22.045. What would you test before closing the incident or approving the design?**

**Answer:** Inspected connection presents expected trusted chain.

### 22.10 — IDPS alert only despite malicious test

**Q22.046. What is your leading diagnosis or architectural concern?**

**Answer:** IDPS mode Alert instead of Alert and Deny or rule bypass.

**Q22.047. Which specific evidence would you collect before changing production?**

**Answer:** Inspect IDPS mode, signature and bypass settings.

**Q22.048. What corrective action or design choice would you recommend?**

**Answer:** Enable approved prevention for intended policy after tuning.

**Q22.049. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Stage signatures with false-positive review.

**Q22.050. What acceptance test would prove the fix or design is effective?**

**Answer:** Authorized test pattern blocked and logged.

### 22.11 — Firewall forced tunneling conflicts with inbound DNAT

**Q22.051. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Return path asymmetry or unsupported forced-tunnel scenario.

**Q22.052. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect routing, management subnet and current SKU support.

**Q22.053. How would you restore the intended behavior safely?**

**Answer:** Use supported topology and separate ingress where needed.

**Q22.054. What would you change in the long-term platform design?**

**Answer:** Validate product constraints for forced tunnel and DNAT.

**Q22.055. How would you demonstrate that the change actually worked?**

**Answer:** Both approved outbound and inbound flows work.

### 22.12 — Firewall subnet receives unexpected BGP default route

**Q22.056. What is the most likely failure domain or design limitation?**

**Answer:** Route propagation redirects traffic contrary to intended egress.

**Q22.057. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect learned routes and subnet route configuration.

**Q22.058. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct routing/propagation using supported design.

**Q22.059. What guardrail would you introduce to avoid the same issue?**

**Answer:** Explicit hub route strategy and route leak prevention.

**Q22.060. What would your production validation criteria be?**

**Answer:** Firewall egress uses approved next hop.

### 22.13 — Firewall DNS proxy cannot resolve private endpoint

**Q22.061. What would you investigate first, and why?**

**Answer:** Upstream DNS cannot see private zone.

**Q22.062. What evidence should distinguish this issue from other possible causes?**

**Answer:** Query firewall proxy and resolver inbound endpoint.

**Q22.063. What is your proposed recovery action or implementation approach?**

**Answer:** Configure correct upstream resolver/zone links.

**Q22.064. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Central DNS integration as part of firewall deployment.

**Q22.065. What would you test before closing the incident or approving the design?**

**Answer:** Proxy returns PE IP and approved app connects.

### 22.14 — Network rule allows wildcard destination and bypasses L7 restriction

**Q22.066. What is your leading diagnosis or architectural concern?**

**Answer:** L3/L4 allow matches before application filtering.

**Q22.067. Which specific evidence would you collect before changing production?**

**Answer:** Inspect matched network rule and application rule logs.

**Q22.068. What corrective action or design choice would you recommend?**

**Answer:** Narrow network allow to protocols that require it; use app rule for HTTP/S.

**Q22.069. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Review overlapping rules with least privilege.

**Q22.070. What acceptance test would prove the fix or design is effective?**

**Answer:** Approved FQDN works; disallowed FQDN blocked.

### 22.15 — Firewall threat intelligence blocks known business endpoint

**Q22.071. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Threat intel mode may deny matched destination despite rules.

**Q22.072. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect threat intel logs and destination reputation with security team.

**Q22.073. How would you restore the intended behavior safely?**

**Answer:** Resolve malicious dependency or approved narrow allowlist if justified.

**Q22.074. What would you change in the long-term platform design?**

**Answer:** Escalation process for TI false positives.

**Q22.075. How would you demonstrate that the change actually worked?**

**Answer:** Required benign destination works; threat detection still active.

### 22.16 — Firewall reports healthy but no traffic logs

**Q22.076. What is the most likely failure domain or design limitation?**

**Answer:** Traffic bypasses firewall or diagnostics missing.

**Q22.077. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect effective routes, log categories and workspace ingestion.

**Q22.078. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct path or diagnostics settings.

**Q22.079. What guardrail would you introduce to avoid the same issue?**

**Answer:** Synthetic flows prove both traversal and observability.

**Q22.080. What would your production validation criteria be?**

**Answer:** Expected allow/deny log entries arrive.

### 22.17 — Spoke-to-spoke connectivity asymmetric

**Q22.081. What would you investigate first, and why?**

**Answer:** One spoke has UDR via firewall; other uses direct peering path.

**Q22.082. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect routes both directions and peering topology.

**Q22.083. What is your proposed recovery action or implementation approach?**

**Answer:** Apply symmetric inspection routing or redesign peering.

**Q22.084. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Consistent hub-spoke routing and segmentation.

**Q22.085. What would you test before closing the incident or approving the design?**

**Answer:** Stateful sessions work bidirectionally via firewall.

### 22.18 — Firewall regional failure affects global network

**Q22.086. What is your leading diagnosis or architectural concern?**

**Answer:** Single regional hub is shared failure domain.

**Q22.087. Which specific evidence would you collect before changing production?**

**Answer:** Inspect secondary hub routing, VPN/ER and firewall policy parity.

**Q22.088. What corrective action or design choice would you recommend?**

**Answer:** Fail over to independent approved regional hub.

**Q22.089. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Resilient hub design and DR route orchestration.

**Q22.090. What acceptance test would prove the fix or design is effective?**

**Answer:** Critical traffic resumes through secondary firewall within RTO.

### 22.19 — Firewall deployment fails on subnet

**Q22.091. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Reserved subnet naming/size or SKU requirements not met.

**Q22.092. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect AzureFirewallSubnet and required management subnet configuration.

**Q22.093. How would you restore the intended behavior safely?**

**Answer:** Provision compliant dedicated subnets and IP configuration.

**Q22.094. What would you change in the long-term platform design?**

**Answer:** Landing zone IPAM reserves firewall capacity.

**Q22.095. How would you demonstrate that the change actually worked?**

**Answer:** Firewall provisions and test policy applies.

### 22.20 — Firewall costs increase unexpectedly

**Q22.096. What is the most likely failure domain or design limitation?**

**Answer:** Data processing, deployment hours or cross-region traffic growth.

**Q22.097. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect cost breakdown, throughput and routing path.

**Q22.098. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Optimize justified architecture and SKU; remove unnecessary hairpins.

**Q22.099. What guardrail would you introduce to avoid the same issue?**

**Answer:** Track cost per workload alongside inspection requirements.

**Q22.100. What would your production validation criteria be?**

**Answer:** Reduced cost without bypassing required security.

---

## 23 Service Bus

**Configuration recall:** Namespace · queue/topic · subscription · filter · sender/receiver · settlement · DLQ.

**Microsoft Learn:** [Message loss and duplicates](https://learn.microsoft.com/azure/service-bus-messaging/service-bus-message-loss-and-duplicates) · [Duplicate detection](https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection) · [Geo-replication](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-geo-replication)

20 production-style scenarios · 100 questions and answers.

### 23.01 — Sender reports timeout but message appears in queue

**Q23.001. What is your leading diagnosis or architectural concern?**

**Answer:** Send may succeed before acknowledgment lost.

**Q23.002. Which specific evidence would you collect before changing production?**

**Answer:** Inspect message ID, SDK retry and broker metrics.

**Q23.003. What corrective action or design choice would you recommend?**

**Answer:** Retry with stable MessageId and duplicate detection where supported.

**Q23.004. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Idempotent publisher and consumer; configure duplicate window.

**Q23.005. What acceptance test would prove the fix or design is effective?**

**Answer:** Same send retried without unintended duplicate side effect.

### 23.02 — Consumer updates DB then crashes before Complete

**Q23.006. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Peek-lock message becomes available again.

**Q23.007. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect delivery count, lock expiry and DB transaction history.

**Q23.008. How would you restore the intended behavior safely?**

**Answer:** Deduplicate using durable message ID/business key before completing.

**Q23.009. What would you change in the long-term platform design?**

**Answer:** Transactional inbox/idempotent processing.

**Q23.010. How would you demonstrate that the change actually worked?**

**Answer:** Replay message does not repeat committed side effect.

### 23.03 — Message repeatedly dead-lettered

**Q23.011. What is the most likely failure domain or design limitation?**

**Answer:** Poison payload, lock failures or max delivery count exceeded.

**Q23.012. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect DLQ reason, description, delivery count and consumer logs.

**Q23.013. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Correct handler/data and replay through controlled process.

**Q23.014. What guardrail would you introduce to avoid the same issue?**

**Answer:** DLQ alerts, quarantine and replay approval.

**Q23.015. What would your production validation criteria be?**

**Answer:** Corrected message processed once; poison remains isolated.

### 23.04 — Long processing exceeds message lock

**Q23.016. What would you investigate first, and why?**

**Answer:** Lock expires before settlement.

**Q23.017. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect lockedUntil, lock lost exceptions and processing latency.

**Q23.018. What is your proposed recovery action or implementation approach?**

**Answer:** Use supported auto-lock renewal or split work into durable stages.

**Q23.019. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Bound processing time and prefetch relative to lock duration.

**Q23.020. What would you test before closing the incident or approving the design?**

**Answer:** Long job settles successfully without repeated delivery.

### 23.05 — Queue depth grows despite more consumers

**Q23.021. What is your leading diagnosis or architectural concern?**

**Answer:** Downstream capacity, session hot spot or throttling limits throughput.

**Q23.022. Which specific evidence would you collect before changing production?**

**Answer:** Inspect active messages, consumer duration, throttled requests and session distribution.

**Q23.023. What corrective action or design choice would you recommend?**

**Answer:** Fix downstream bottleneck and tune concurrency/scale.

**Q23.024. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Backpressure and capacity testing across full processing chain.

**Q23.025. What acceptance test would prove the fix or design is effective?**

**Answer:** Backlog age and depth recover within SLA.

### 23.06 — Strict order required for each customer

**Q23.026. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Parallel consumers break global ordering.

**Q23.027. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect business ordering key and session-enabled entity config.

**Q23.028. How would you restore the intended behavior safely?**

**Answer:** Use sessions with customer SessionId and one active handler per session.

**Q23.029. What would you change in the long-term platform design?**

**Answer:** Partition ordering by business key and design retry semantics.

**Q23.030. How would you demonstrate that the change actually worked?**

**Answer:** Per-customer order holds across parallel customers.

### 23.07 — Topic subscription receives unexpected messages

**Q23.031. What is the most likely failure domain or design limitation?**

**Answer:** Default true filter still present or SQL filter incorrect.

**Q23.032. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect subscription rules and application properties.

**Q23.033. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Remove default rule when appropriate; add correct filter.

**Q23.034. What guardrail would you introduce to avoid the same issue?**

**Answer:** Deploy subscription rules as code and test routing matrix.

**Q23.035. What would your production validation criteria be?**

**Answer:** Billing message reaches billing subscription only as intended.

### 23.08 — Topic subscription receives no messages

**Q23.036. What would you investigate first, and why?**

**Answer:** Filter uses wrong property name/type or case.

**Q23.037. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare message application properties with filter expression.

**Q23.038. What is your proposed recovery action or implementation approach?**

**Answer:** Correct publisher contract or subscription filter.

**Q23.039. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Version event schema and filter compatibility tests.

**Q23.040. What would you test before closing the incident or approving the design?**

**Answer:** Representative matching/nonmatching messages routed correctly.

### 23.09 — Queue receiver can send messages unexpectedly

**Q23.041. What is your leading diagnosis or architectural concern?**

**Answer:** Identity has Data Owner or sender role through inheritance.

**Q23.042. Which specific evidence would you collect before changing production?**

**Answer:** Inspect effective RBAC and authentication method.

**Q23.043. What corrective action or design choice would you recommend?**

**Answer:** Grant Data Receiver only; remove overlapping grants/local auth where supported.

**Q23.044. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Dedicated sender and receiver identities.

**Q23.045. What acceptance test would prove the fix or design is effective?**

**Answer:** Receive succeeds; send denied.

### 23.10 — Service Bus private endpoint works from VM not Function

**Q23.046. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Function outbound VNet integration/DNS or trigger support missing.

**Q23.047. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect function plan, network configuration and trigger logs.

**Q23.048. How would you restore the intended behavior safely?**

**Answer:** Configure supported private connectivity and correct namespace DNS.

**Q23.049. What would you change in the long-term platform design?**

**Answer:** Validate hosting plan and scaling dependencies before private disable.

**Q23.050. How would you demonstrate that the change actually worked?**

**Answer:** Function consumes message through approved private path.

### 23.11 — AMQP port blocked by corporate firewall

**Q23.051. What is the most likely failure domain or design limitation?**

**Answer:** TCP 5671 blocked while HTTPS 443 available.

**Q23.052. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Test namespace ports and SDK transport configuration.

**Q23.053. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use AMQP over WebSockets on 443 where supported.

**Q23.054. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document approved transport per network environment.

**Q23.055. What would your production validation criteria be?**

**Answer:** Sender/receiver run through allowed transport.

### 23.12 — Scheduled message cancellation fails

**Q23.056. What would you investigate first, and why?**

**Answer:** Incorrect sequence number or message already enqueued.

**Q23.057. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect schedule response sequence number and current state.

**Q23.058. What is your proposed recovery action or implementation approach?**

**Answer:** Cancel pending scheduled message using stored sequence number; handle race idempotently.

**Q23.059. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Persist schedule IDs and design cancellation semantics.

**Q23.060. What would you test before closing the incident or approving the design?**

**Answer:** Canceled pending message not delivered; race handled correctly.

### 23.13 — Messages expire before consumption

**Q23.061. What is your leading diagnosis or architectural concern?**

**Answer:** TTL shorter than backlog/processing delay.

**Q23.062. Which specific evidence would you collect before changing production?**

**Answer:** Inspect enqueue time, TTL, queue age and DLQ configuration.

**Q23.063. What corrective action or design choice would you recommend?**

**Answer:** Adjust TTL based on business validity; scale consumers or reduce backlog.

**Q23.064. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Monitor oldest-message age against SLA.

**Q23.065. What acceptance test would prove the fix or design is effective?**

**Answer:** Valid messages process before expiry; stale handled as designed.

### 23.14 — Prefetch causes MessageLockLost

**Q23.066. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Prefetched messages wait locally while lock clock advances.

**Q23.067. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect prefetch count, handler concurrency and lock duration.

**Q23.068. How would you restore the intended behavior safely?**

**Answer:** Reduce prefetch or increase appropriate processing capacity.

**Q23.069. What would you change in the long-term platform design?**

**Answer:** Tune prefetch using service-time distribution.

**Q23.070. How would you demonstrate that the change actually worked?**

**Answer:** Peak load has stable lock-loss rate.

### 23.15 — Namespace failover loses pending messages

**Q23.071. What is the most likely failure domain or design limitation?**

**Answer:** Metadata-only Geo-DR alias does not replicate message data.

**Q23.072. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect configured Geo-DR versus supported geo-replication capability.

**Q23.073. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Choose supported data replication or application-level recovery strategy.

**Q23.074. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document actual RPO for queued messages and DR feature.

**Q23.075. What would your production validation criteria be?**

**Answer:** Controlled recovery reconciles sent/processed messages.

### 23.16 — Dead-letter replay causes duplicate payments

**Q23.076. What would you investigate first, and why?**

**Answer:** DLQ replay bypasses original deduplication safeguards or window.

**Q23.077. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect original MessageId and business transaction ledger.

**Q23.078. What is your proposed recovery action or implementation approach?**

**Answer:** Replay with durable business idempotency and explicit authorization.

**Q23.079. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Never rely solely on broker duplicate window for payments.

**Q23.080. What would you test before closing the incident or approving the design?**

**Answer:** Replay does not create second financial transaction.

### 23.17 — Message size exceeds broker/entity limit

**Q23.081. What is your leading diagnosis or architectural concern?**

**Answer:** Payload too large for selected tier/protocol/entity.

**Q23.082. Which specific evidence would you collect before changing production?**

**Answer:** Inspect serialized size including properties and current limits.

**Q23.083. What corrective action or design choice would you recommend?**

**Answer:** Store payload securely externally and send reference with integrity metadata.

**Q23.084. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Claim-check pattern and payload contract.

**Q23.085. What acceptance test would prove the fix or design is effective?**

**Answer:** Large logical payload processed without oversized message.

### 23.18 — Consumer uses ReceiveAndDelete for critical orders

**Q23.086. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Messages removed before processing; crash can lose work.

**Q23.087. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect receive mode and failure logs.

**Q23.088. How would you restore the intended behavior safely?**

**Answer:** Use PeekLock and complete after durable successful processing.

**Q23.089. What would you change in the long-term platform design?**

**Answer:** Select delivery semantics by data-loss tolerance.

**Q23.090. How would you demonstrate that the change actually worked?**

**Answer:** Crash test demonstrates recoverable uncompleted message.

### 23.19 — Auto-forward chain fails

**Q23.091. What is the most likely failure domain or design limitation?**

**Answer:** Destination disabled/full or forwarding topology exceeds constraints.

**Q23.092. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect transfer DLQ, destination and forwarding configuration.

**Q23.093. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Restore destination and correct supported forwarding chain.

**Q23.094. What guardrail would you introduce to avoid the same issue?**

**Answer:** Monitor forwarding dependencies and transfer DLQ.

**Q23.095. What would your production validation criteria be?**

**Answer:** Message arrives at intended destination without looping.

### 23.20 — Broker transaction expected to include external SQL commit

**Q23.096. What would you investigate first, and why?**

**Answer:** Service Bus transaction does not automatically atomically include external DB.

**Q23.097. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect transaction scope and failure windows.

**Q23.098. What is your proposed recovery action or implementation approach?**

**Answer:** Use transactional outbox/inbox and idempotent handlers.

**Q23.099. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Explicit distributed consistency design.

**Q23.100. What would you test before closing the incident or approving the design?**

**Answer:** Crash between DB and broker settlement recovers correctly.

---

## 24 Event Grid

**Configuration recall:** Event source · topic · subscription · filter · handler · retry / dead letter.

**Microsoft Learn:** [Delivery and retry](https://learn.microsoft.com/en-us/azure/event-grid/delivery-and-retry) · [Service Bus handler](https://learn.microsoft.com/azure/event-grid/handler-service-bus)

20 production-style scenarios · 100 questions and answers.

### 24.01 — Storage event handler receives same event twice

**Q24.001. How would you explain this behavior to the incident bridge or design review?**

**Answer:** At-least-once delivery and retries can duplicate events.

**Q24.002. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect event ID, delivery attempts and processing ledger.

**Q24.003. How would you restore the intended behavior safely?**

**Answer:** Deduplicate by stable event identity and business key.

**Q24.004. What would you change in the long-term platform design?**

**Answer:** Idempotent event consumers.

**Q24.005. How would you demonstrate that the change actually worked?**

**Answer:** Repeated event produces one committed effect.

### 24.02 — Events arrive out of order

**Q24.006. What is the most likely failure domain or design limitation?**

**Answer:** Event Grid does not guarantee delivery order.

**Q24.007. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Compare event time, sequencer where available and current resource state.

**Q24.008. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use version-aware handler and reconcile current source state.

**Q24.009. What guardrail would you introduce to avoid the same issue?**

**Answer:** Design for reordered notifications.

**Q24.010. What would your production validation criteria be?**

**Answer:** Older event cannot overwrite newer state.

### 24.03 — Webhook subscription validation fails

**Q24.011. What would you investigate first, and why?**

**Answer:** Endpoint doesn't respond to validation handshake correctly.

**Q24.012. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect validation request/response and endpoint access.

**Q24.013. What is your proposed recovery action or implementation approach?**

**Answer:** Implement schema-appropriate validation and reachable endpoint.

**Q24.014. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Automate subscription validation tests.

**Q24.015. What would you test before closing the incident or approving the design?**

**Answer:** Subscription provisioning succeeds and event delivered.

### 24.04 — Webhook returns 401/403 and events missing

**Q24.016. What is your leading diagnosis or architectural concern?**

**Answer:** Handler authentication misconfigured; some errors not retried normally.

**Q24.017. Which specific evidence would you collect before changing production?**

**Answer:** Inspect delivery failure status and dead-letter configuration.

**Q24.018. What corrective action or design choice would you recommend?**

**Answer:** Fix supported authentication and recover dead-lettered events.

**Q24.019. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Test handler auth before subscribing critical source.

**Q24.020. What acceptance test would prove the fix or design is effective?**

**Answer:** Authorized event delivered; unauthorized call rejected.

### 24.05 — Webhook timeout causes repeated deliveries

**Q24.021. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Handler synchronous work exceeds delivery response window.

**Q24.022. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect endpoint response latency and retry metrics.

**Q24.023. How would you restore the intended behavior safely?**

**Answer:** Durably enqueue event quickly then acknowledge; process asynchronously.

**Q24.024. What would you change in the long-term platform design?**

**Answer:** Fast ingestion handler with durable downstream work.

**Q24.025. How would you demonstrate that the change actually worked?**

**Answer:** Delivery latency and duplicates remain controlled.

### 24.06 — Dead-letter storage remains empty despite failures

**Q24.026. What is the most likely failure domain or design limitation?**

**Answer:** Dead-letter destination disabled/inaccessible or failure path not configured.

**Q24.027. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect event subscription DLQ settings, MI and storage network/auth.

**Q24.028. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Configure supported dead-letter destination and permissions.

**Q24.029. What guardrail would you introduce to avoid the same issue?**

**Answer:** Alert on delivery failures and dead-letter write issues.

**Q24.030. What would your production validation criteria be?**

**Answer:** Controlled failed event appears in dead-letter storage.

### 24.07 — BlobCreated trigger starts processing incomplete logical upload

**Q24.031. What would you investigate first, and why?**

**Answer:** Event indicates operation completion semantics, not necessarily business readiness.

**Q24.032. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect event data/API, uploader workflow and file state.

**Q24.033. What is your proposed recovery action or implementation approach?**

**Answer:** Use supported event filters or final manifest/commit marker.

**Q24.034. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Define explicit producer completion contract.

**Q24.035. What would you test before closing the incident or approving the design?**

**Answer:** Only completed intended files processed.

### 24.08 — Filter matches wrong storage folder

**Q24.036. What is your leading diagnosis or architectural concern?**

**Answer:** Subject prefix/suffix does not match actual event subject.

**Q24.037. Which specific evidence would you collect before changing production?**

**Answer:** Inspect event subject and subscription filter.

**Q24.038. What corrective action or design choice would you recommend?**

**Answer:** Correct full subject prefix/suffix and case configuration.

**Q24.039. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Contract test with representative paths.

**Q24.040. What acceptance test would prove the fix or design is effective?**

**Answer:** Only approved folder events delivered.

### 24.09 — Advanced filter on event property fails

**Q24.041. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Wrong JSON key/type/operator or absent property.

**Q24.042. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect actual event schema and filter values.

**Q24.043. How would you restore the intended behavior safely?**

**Answer:** Use supported advanced filter syntax and type.

**Q24.044. What would you change in the long-term platform design?**

**Answer:** Version schema and validate publisher/handler contracts.

**Q24.045. How would you demonstrate that the change actually worked?**

**Answer:** Matching event delivered; missing/nonmatching property handled as designed.

### 24.10 — Event Grid to Service Bus delivery unauthorized

**Q24.046. What is the most likely failure domain or design limitation?**

**Answer:** Event Grid delivery identity lacks sender permission.

**Q24.047. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect event subscription delivery identity and broker auth logs.

**Q24.048. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Assign Azure Service Bus Data Sender at required scope.

**Q24.049. What guardrail would you introduce to avoid the same issue?**

**Answer:** Separate publisher, delivery identity and consumer roles.

**Q24.050. What would your production validation criteria be?**

**Answer:** Event reaches intended queue; other entities unauthorized.

### 24.11 — Event source published but subscription receives none

**Q24.051. What would you investigate first, and why?**

**Answer:** Wrong topic/source, event type or filter.

**Q24.052. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect publish metrics and event subscription scope/filter.

**Q24.053. What is your proposed recovery action or implementation approach?**

**Answer:** Correct source/topic association or filter.

**Q24.054. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Maintain event catalog and subscription ownership.

**Q24.055. What would you test before closing the incident or approving the design?**

**Answer:** Synthetic matching event reaches handler.

### 24.12 — Custom topic private endpoint expected to make webhook delivery private

**Q24.056. What is your leading diagnosis or architectural concern?**

**Answer:** Publisher ingress PE doesn't automatically provide arbitrary private webhook egress.

**Q24.057. Which specific evidence would you collect before changing production?**

**Answer:** Inspect topic tier and supported delivery connectivity.

**Q24.058. What corrective action or design choice would you recommend?**

**Answer:** Use supported private delivery pattern/destination or secure reachable endpoint.

**Q24.059. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Design publisher ingress and handler egress separately.

**Q24.060. What acceptance test would prove the fix or design is effective?**

**Answer:** Publish and delivery succeed via intended supported paths.

### 24.13 — CloudEvents handler expects Event Grid schema

**Q24.061. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Envelope/content type mismatch.

**Q24.062. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect event subscription delivery schema and actual payload.

**Q24.063. How would you restore the intended behavior safely?**

**Answer:** Configure matching schema or support both explicitly.

**Q24.064. What would you change in the long-term platform design?**

**Answer:** Schema-versioned handler and contract testing.

**Q24.065. How would you demonstrate that the change actually worked?**

**Answer:** Handler parses expected payload and preserves event ID.

### 24.14 — Subscription recreated during IaC deploy loses notifications

**Q24.066. What is the most likely failure domain or design limitation?**

**Answer:** Delivery gap while old subscription removed and new one not ready.

**Q24.067. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect resource change history and source event timestamps.

**Q24.068. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use staged replacement/overlap with deduplication where feasible.

**Q24.069. What guardrail would you introduce to avoid the same issue?**

**Answer:** Protect subscription lifecycle and reconcile missed source events.

**Q24.070. What would your production validation criteria be?**

**Answer:** Cutover test accounts for all events across window.

### 24.15 — Event Grid chosen for ordered replayable telemetry

**Q24.071. What would you investigate first, and why?**

**Answer:** Push notification delivery model not equivalent to retained stream.

**Q24.072. What evidence should distinguish this issue from other possible causes?**

**Answer:** Review retention/replay/order and throughput requirements.

**Q24.073. What is your proposed recovery action or implementation approach?**

**Answer:** Use Event Hubs for stream replay or Service Bus for work commands.

**Q24.074. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Select messaging service by semantics, not name.

**Q24.075. What would you test before closing the incident or approving the design?**

**Answer:** Architecture test demonstrates required replay/order behavior.

### 24.16 — Event subscription retries overloaded endpoint

**Q24.076. What is your leading diagnosis or architectural concern?**

**Answer:** Retry traffic can amplify downstream overload.

**Q24.077. Which specific evidence would you collect before changing production?**

**Answer:** Inspect delivery latency, failure codes and retry metrics.

**Q24.078. What corrective action or design choice would you recommend?**

**Answer:** Use durable buffering destination and bounded downstream concurrency.

**Q24.079. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Backpressure-aware event-driven architecture.

**Q24.080. What acceptance test would prove the fix or design is effective?**

**Answer:** Handler outage doesn't overload healthy downstream systems.

### 24.17 — Publisher returns successful acceptance but event not processed

**Q24.081. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Publish acceptance is separate from asynchronous delivery/handler commit.

**Q24.082. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect publish success, delivery success/failure and business processing telemetry.

**Q24.083. How would you restore the intended behavior safely?**

**Answer:** Trace event ID through subscription and handler; recover failed events.

**Q24.084. What would you change in the long-term platform design?**

**Answer:** End-to-end correlation and business completion monitoring.

**Q24.085. How would you demonstrate that the change actually worked?**

**Answer:** Accepted event reconciles to committed effect.

### 24.18 — Multiple subscriptions intentionally receive same event

**Q24.086. What is the most likely failure domain or design limitation?**

**Answer:** Independent fan-out creates one delivery flow per subscription.

**Q24.087. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect subscriptions and consumer ownership.

**Q24.088. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Keep separate handlers with independent idempotency and filters.

**Q24.089. What guardrail would you introduce to avoid the same issue?**

**Answer:** Define ownership per side effect to prevent duplicate business actions.

**Q24.090. What would your production validation criteria be?**

**Answer:** Each intended consumer receives event exactly as its contract requires.

### 24.19 — Event Grid system topic removed during source migration

**Q24.091. What would you investigate first, and why?**

**Answer:** Source association/event subscription lifecycle changed.

**Q24.092. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect source resource ID and system topic/subscription state.

**Q24.093. What is your proposed recovery action or implementation approach?**

**Answer:** Recreate intended event subscriptions on new source.

**Q24.094. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Include event dependencies in migration inventory.

**Q24.095. What would you test before closing the incident or approving the design?**

**Answer:** New source events delivered; old source no longer triggers processing.

### 24.20 — Regional event delivery outage requires reconciliation

**Q24.096. What is your leading diagnosis or architectural concern?**

**Answer:** Notifications can be delayed/lost after retry/dead-letter limits.

**Q24.097. Which specific evidence would you collect before changing production?**

**Answer:** Inspect event metrics, DLQ and authoritative source changes.

**Q24.098. What corrective action or design choice would you recommend?**

**Answer:** Recover dead letters and reconcile source using durable ledger.

**Q24.099. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Source-of-truth reconciliation and tested DR recovery.

**Q24.100. What acceptance test would prove the fix or design is effective?**

**Answer:** All required business changes processed within recovery objective.

---

## 25 Event Hubs

**Configuration recall:** Namespace · hub · partitions · consumer group · consumer · checkpoint · retention / Capture.

**Microsoft Learn:** [Resilient design](https://learn.microsoft.com/en-us/azure/architecture/serverless/event-hubs-functions/resilient-design) · [Troubleshooting](https://learn.microsoft.com/en-us/azure/event-hubs/troubleshooting-guide) · [Geo-replication](https://learn.microsoft.com/en-us/azure/event-hubs/geo-replication)

20 production-style scenarios · 100 questions and answers.

### 25.01 — Billing events expected to go only to billing consumer group

**Q25.001. What is the most likely failure domain or design limitation?**

**Answer:** Consumer groups are independent views of all partitions, not server-side event filters.

**Q25.002. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect hub, consumer group and producer event schema.

**Q25.003. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Filter in consumer or publish to separate hubs when routing/isolation required.

**Q25.004. What guardrail would you introduce to avoid the same issue?**

**Answer:** Use Service Bus topics for broker-side subscription filters when appropriate.

**Q25.005. What would your production validation criteria be?**

**Answer:** Billing processes only intended events; other group can independently read stream.

### 25.02 — One partition overloaded while others idle

**Q25.006. What would you investigate first, and why?**

**Answer:** Partition key distribution creates hot partition.

**Q25.007. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect per-partition ingress/lag and key cardinality.

**Q25.008. What is your proposed recovery action or implementation approach?**

**Answer:** Choose better key distribution while preserving needed ordering.

**Q25.009. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Capacity model based on skew, not average throughput.

**Q25.010. What would you test before closing the incident or approving the design?**

**Answer:** Representative keys distribute load and maintain ordering requirement.

### 25.03 — Consumers scaled beyond partition count with no throughput gain

**Q25.011. What is your leading diagnosis or architectural concern?**

**Answer:** Partition ownership limits parallelism within consumer group.

**Q25.012. Which specific evidence would you collect before changing production?**

**Answer:** Inspect partition count, ownership and instance metrics.

**Q25.013. What corrective action or design choice would you recommend?**

**Answer:** Scale useful processing concurrency or partition strategy as supported.

**Q25.014. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Size partitions and consumers together; avoid assuming every replica reads independently.

**Q25.015. What acceptance test would prove the fix or design is effective?**

**Answer:** Lag falls with effective parallelism.

### 25.04 — Consumer restarts and reprocesses events

**Q25.016. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Checkpoint lags behind committed processing.

**Q25.017. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect checkpoint offsets and sink transaction ledger.

**Q25.018. How would you restore the intended behavior safely?**

**Answer:** Resume from checkpoint and deduplicate; checkpoint after durable processing.

**Q25.019. What would you change in the long-term platform design?**

**Answer:** Idempotent sink and explicit checkpoint strategy.

**Q25.020. How would you demonstrate that the change actually worked?**

**Answer:** Restart does not duplicate side effects.

### 25.05 — Consumer starts at latest and misses historical events

**Q25.021. What is the most likely failure domain or design limitation?**

**Answer:** Initial position used when no valid checkpoint exists.

**Q25.022. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect checkpoint store, starting position and retention.

**Q25.023. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Select intended starting offset/time and replay retained data.

**Q25.024. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document bootstrap and replay procedure.

**Q25.025. What would your production validation criteria be?**

**Answer:** Expected historical range processed and reconciled.

### 25.06 — Checkpoint store access denied

**Q25.026. What would you investigate first, and why?**

**Answer:** Consumer MI lacks storage data rights or network path.

**Q25.027. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect Blob storage audit, checkpoint container and DNS.

**Q25.028. What is your proposed recovery action or implementation approach?**

**Answer:** Grant minimum required Blob Data Contributor access; fix private connectivity.

**Q25.029. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Separate event receiver and checkpoint store permissions.

**Q25.030. What would you test before closing the incident or approving the design?**

**Answer:** Consumer owns partitions and persists checkpoints.

### 25.07 — Different apps share same consumer group unexpectedly

**Q25.031. What is your leading diagnosis or architectural concern?**

**Answer:** Processors compete for partition ownership and may share checkpoint state.

**Q25.032. Which specific evidence would you collect before changing production?**

**Answer:** Inspect consumer group names and checkpoint container/prefix.

**Q25.033. What corrective action or design choice would you recommend?**

**Answer:** Use dedicated consumer group and isolated checkpoint state per logical application.

**Q25.034. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Define consumer group lifecycle in IaC.

**Q25.035. What acceptance test would prove the fix or design is effective?**

**Answer:** Both apps independently receive full intended stream.

### 25.08 — Multiple events for same customer out of order

**Q25.036. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Events spread across partitions or concurrent processing reorders.

**Q25.037. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect partition key and consumer per-partition processing.

**Q25.038. How would you restore the intended behavior safely?**

**Answer:** Use stable business partition key and ordered handler where required.

**Q25.039. What would you change in the long-term platform design?**

**Answer:** Document ordering only within partition and processing constraints.

**Q25.040. How would you demonstrate that the change actually worked?**

**Answer:** Customer event sequence preserved under load.

### 25.09 — Ingress throttling occurs at peak

**Q25.041. What is the most likely failure domain or design limitation?**

**Answer:** Namespace capacity or partition bottleneck exceeded.

**Q25.042. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect IncomingMessages, ThrottledRequests and capacity utilization.

**Q25.043. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Increase supported throughput/capacity or apply producer batching/backoff.

**Q25.044. What guardrail would you introduce to avoid the same issue?**

**Answer:** Capacity plan for peak payload and egress combined.

**Q25.045. What would your production validation criteria be?**

**Answer:** Peak ingestion meets SLA with bounded throttling.

### 25.10 — Consumer lag grows though namespace healthy

**Q25.046. What would you investigate first, and why?**

**Answer:** Downstream processing slower than ingress.

**Q25.047. What evidence should distinguish this issue from other possible causes?**

**Answer:** Compare offsets/latest sequence, sink latency and processor throughput.

**Q25.048. What is your proposed recovery action or implementation approach?**

**Answer:** Optimize/batch sink writes and tune consumer concurrency.

**Q25.049. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Monitor per-partition age/lag and downstream capacity.

**Q25.050. What would you test before closing the incident or approving the design?**

**Answer:** Backlog drains before retention expiry.

### 25.11 — Retention expires before recovery

**Q25.051. What is your leading diagnosis or architectural concern?**

**Answer:** Stream is bounded retention, not permanent archive.

**Q25.052. Which specific evidence would you collect before changing production?**

**Answer:** Inspect oldest retained position and outage duration.

**Q25.053. What corrective action or design choice would you recommend?**

**Answer:** Recover from Event Hubs Capture/archive or source system.

**Q25.054. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Set retention and independent archival strategy based on RPO.

**Q25.055. What acceptance test would prove the fix or design is effective?**

**Answer:** Reconstruct required historical data and resume live processing.

### 25.12 — Capture writes no files

**Q25.056. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Storage identity/network/configuration or capture interval issue.

**Q25.057. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect Capture status, destination config and storage audit logs.

**Q25.058. How would you restore the intended behavior safely?**

**Answer:** Restore destination permission/path and supported Capture settings.

**Q25.059. What would you change in the long-term platform design?**

**Answer:** Monitor archival freshness and storage lifecycle.

**Q25.060. How would you demonstrate that the change actually worked?**

**Answer:** Captured data readable and expected time windows present.

### 25.13 — Kafka client authenticates but cannot consume

**Q25.061. What is the most likely failure domain or design limitation?**

**Answer:** Wrong namespace/entity authorization or Kafka configuration.

**Q25.062. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect client auth settings and Event Hubs Data Receiver grants.

**Q25.063. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Use supported Kafka authentication and correct hub/topic name.

**Q25.064. What guardrail would you introduce to avoid the same issue?**

**Answer:** Standardize client transport and least privilege.

**Q25.065. What would your production validation criteria be?**

**Answer:** Consume expected topic; unauthorized topic denied.

### 25.14 — Event Hubs PE approved but producer fails

**Q25.066. What would you investigate first, and why?**

**Answer:** Private DNS/transport path or namespace authorization missing.

**Q25.067. What evidence should distinguish this issue from other possible causes?**

**Answer:** Resolve namespace servicebus.windows.net and test approved transport.

**Q25.068. What is your proposed recovery action or implementation approach?**

**Answer:** Correct privatelink.servicebus.windows.net resolution; grant Data Sender.

**Q25.069. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Test actual producer runtime before closing public path.

**Q25.070. What would you test before closing the incident or approving the design?**

**Answer:** Producer sends privately; external source denied.

### 25.15 — Partition count change proposed to fix throughput

**Q25.071. What is your leading diagnosis or architectural concern?**

**Answer:** Partition increase support depends on tier; mapping/order may change.

**Q25.072. Which specific evidence would you collect before changing production?**

**Answer:** Inspect current tier and partition-key semantics.

**Q25.073. What corrective action or design choice would you recommend?**

**Answer:** Use supported increase or new hub migration with ordering plan.

**Q25.074. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Choose initial partitions with growth and key distribution in mind.

**Q25.075. What acceptance test would prove the fix or design is effective?**

**Answer:** Migration/load test maintains expected delivery and key ordering.

### 25.16 — Function event trigger retries repeatedly after poison event

**Q25.076. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Batch retry/checkpoint behavior can delay partition progress.

**Q25.077. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect function retry settings, batch exception and offsets.

**Q25.078. How would you restore the intended behavior safely?**

**Answer:** Handle poison event via durable quarantine and controlled checkpoint strategy.

**Q25.079. What would you change in the long-term platform design?**

**Answer:** Design explicit failure semantics for batches.

**Q25.080. How would you demonstrate that the change actually worked?**

**Answer:** Healthy events continue and poison event is recoverable.

### 25.17 — Regional failover alias expected to preserve event backlog

**Q25.081. What is the most likely failure domain or design limitation?**

**Answer:** Metadata Geo-DR differs from supported data geo-replication.

**Q25.082. Which logs, settings, metrics or runtime checks would isolate the problem?**

**Answer:** Inspect namespace DR configuration and actual replication feature.

**Q25.083. What is the minimum appropriate remediation or architectural adjustment?**

**Answer:** Choose supported data replication or archive/replay plan.

**Q25.084. What guardrail would you introduce to avoid the same issue?**

**Answer:** Document event data RPO and producer/consumer cutover.

**Q25.085. What would your production validation criteria be?**

**Answer:** Recovered stream reconciles lost/duplicate events against source.

### 25.18 — Producer batch exceeds event size limit

**Q25.086. What would you investigate first, and why?**

**Answer:** Batch serialized payload exceeds supported publication size.

**Q25.087. What evidence should distinguish this issue from other possible causes?**

**Answer:** Inspect SDK batch size and current tier/protocol limits.

**Q25.088. What is your proposed recovery action or implementation approach?**

**Answer:** Use SDK batch admission and split large payloads; external references if needed.

**Q25.089. How would you make this solution reliable and secure at enterprise scale?**

**Answer:** Enforce event payload contract.

**Q25.090. What would you test before closing the incident or approving the design?**

**Answer:** All batches send successfully and consumer reconstructs logical data.

### 25.19 — Exactly-once analytics requested

**Q25.091. What is your leading diagnosis or architectural concern?**

**Answer:** Event Hubs delivery and checkpointing do not guarantee exactly-once external side effects.

**Q25.092. Which specific evidence would you collect before changing production?**

**Answer:** Inspect sink transaction/idempotency mechanisms.

**Q25.093. What corrective action or design choice would you recommend?**

**Answer:** Use stable event keys and transactional/idempotent sink processing.

**Q25.094. How would you prevent recurrence or reduce the blast radius?**

**Answer:** Define effective-once business outcome independently of delivery count.

**Q25.095. What acceptance test would prove the fix or design is effective?**

**Answer:** Crash/replay test produces correct aggregate without double count.

### 25.20 — Consumer group deleted but client briefly continues

**Q25.096. How would you explain this behavior to the incident bridge or design review?**

**Answer:** Existing client state and service propagation may not stop consumption instantly.

**Q25.097. What would you inspect to confirm or disprove your explanation?**

**Answer:** Inspect consumer group lifecycle, client sessions and authorization.

**Q25.098. How would you restore the intended behavior safely?**

**Answer:** Stop/revoke intended client access as needed; coordinate group deletion.

**Q25.099. What would you change in the long-term platform design?**

**Answer:** Controlled decommission with identity cleanup and checkpoint retention.

**Q25.100. How would you demonstrate that the change actually worked?**

**Answer:** Retired client cannot establish authorized consumption; active groups unaffected.

---


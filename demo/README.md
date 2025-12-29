# 🔴 Demo 1 — Assign Built-in Policy (Portal)
Policy: Require tags on resources<br />
Scope: Subscription

Steps:
1. Azure Portal → Policy
2. Assign policy → Require a tag and its value
3. Scope: Subscription
4. Attempt to deploy resource without tag
5. Deployment fails → explain preventive governance
<br /><br /><br />

# 🔴 Demo 2 — Compliance Dashboard
- Continuous evaluation
- Audit evidence
- Compliance trend over time

### List Custom Policy Assignments
```
az policy assignment list --query "[?name!='SecurityCenterBuiltIn'].{name:name,description:description}" -o table
```
### List Compliance State of specific Custom Policy Assignment
```
$policyAssignmentName = az policy assignment list --query "[?description=='Environment Tag Required'].{name:name}" -o tsv
```
```
az policy state list -o table --query "[?policyAssignmentName=='$policyAssignmentName'].{policyAssignmentName:policyAssignmentName,resourceGroup:resourceGroup,complianceState:complianceState}"
```
<br /><br /><br />

# 🔴 Demo 3 — Remediation Task
- Managed identity permissions
- Auto-fixing drift
- No human intervention

```
az policy remediation create --name enable-diags --policy-assignment <assignmentId> --resource-group <rg-name>
```
<br /><br /><br />
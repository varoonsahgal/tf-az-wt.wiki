
<h2>🔁 Azure vs AWS IAM: Core Concepts Mapping</h2>

Azure | AWS | Description
-- | -- | --
Azure AD Tenant | AWS Organization / IAM Root Account | Identity directory for managing users/groups/apps. In AWS, the "organization" (or standalone account) plays a similar role.
Azure Subscription | AWS Account | The billing + resource boundary. Each AWS account is like a separate Azure subscription.
Azure Resource Group | No exact equivalent | Logical grouping of resources in Azure. AWS may use tags or nested stacks, but has no direct match.
Azure Management Group | AWS Organization Unit (OU) | Grouping for multiple subscriptions/accounts to apply policies.
Azure Role-Based Access Control (RBAC) | AWS IAM (Identity and Access Management) | Fine-grained access control to resources.
Azure IAM (within Azure AD) | AWS IAM Users/Roles/Policies | Azure does use IAM — just within its Azure AD + RBAC system.


<hr>
<h3>TL;DR</h3>
<ul>
<li>
<p>Azure <strong>does use IAM</strong> — it's part of <strong>Azure AD + RBAC</strong>.</p>
</li>
<li>
<p><strong>Azure Subscription ≈ AWS Account</strong></p>
</li>
<li>
<p><strong>Azure Tenant ≈ AWS Org / Directory Root</strong></p>
</li>
</ul>
</body></html>
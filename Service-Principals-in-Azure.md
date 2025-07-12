<html><head></head><body><p>Let’s break down <strong>what a Service Principal is</strong>, how it works in <strong>Azure DevOps pipelines</strong>, whether you can create one independently, and other common use cases.</p>
<hr>
<h2>🔐 What is a <strong>Service Principal</strong>?</h2>
<p>A <strong>Service Principal (SP)</strong> is <strong>an identity for an application or automation tool</strong> to access Azure resources — <strong>not tied to a user account</strong>.</p>
<p>Think of it like this:</p>
<blockquote>
<p>💡 A <strong>user identity</strong> is for a human (like you), but a <strong>service principal</strong> is for a script, tool, or pipeline.</p>
</blockquote>
<p>It lives inside <strong>Azure Active Directory (Azure AD)</strong> and is linked to an <strong>App Registration</strong>.</p>
<hr>
<h2>🛠️ How Terraform in Azure DevOps Uses a Service Principal</h2>
<p>When your Terraform pipeline runs in Azure DevOps, it needs permission to:</p>
<ul>
<li>
<p>Read/write your <strong>remote state</strong> in Azure Blob Storage</p>
</li>
<li>
<p>Create/update Azure resources (like VNets, VMs, etc.)</p>
</li>
</ul>
<p>But the DevOps agent itself is not an Azure identity — so:</p>
<blockquote>
<p>✅ Azure DevOps authenticates to Azure using a <strong>Service Principal</strong>.</p>
</blockquote>
<p>The SP is given <strong>RBAC roles</strong> (e.g., Contributor) on your subscription/resource group so it can create resources securely.</p>
<hr>
<h2>⚙️ Where it fits in a DevOps Pipeline</h2>
<p>Let’s break this down:</p>
<pre><code class="language-yaml">- task: AzureCLI@2
  inputs:
    azureSubscription: 'MyServiceConnection'  # 👈 This internally uses the Service Principal
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      terraform init
      terraform plan
</code></pre>
<ul>
<li>
<p><code inline="">azureSubscription</code>: This refers to a <strong>service connection</strong> in Azure DevOps.</p>
</li>
<li>
<p>That service connection uses a <strong>Service Principal</strong> under the hood to authenticate.</p>
</li>
<li>
<p>The SP is granted <strong>Azure RBAC</strong> (like Contributor on the subscription or resource group).</p>
</li>
</ul>
<hr>
<h2>✅ Can I Create a Service Principal Manually?</h2>
<p><strong>Yes</strong> — and sometimes it's required in locked-down orgs.</p>
<p>Here's how:</p>
<pre><code class="language-bash"># 1. Create App Registration (SP)
az ad sp create-for-rbac \
  --name my-tf-sp \
  --role Contributor \
  --scopes /subscriptions/&lt;SUB_ID&gt; \
  --sdk-auth

# Output contains:
# {
#   "clientId": "...",
#   "clientSecret": "...",
#   "subscriptionId": "...",
#   "tenantId": "...",
#   ...
# }
</code></pre>
<p>Then in DevOps:</p>
<ul>
<li>
<p>Go to <strong>Service Connections &gt; Azure Resource Manager &gt; Manual</strong></p>
</li>
<li>
<p>Paste in the above values</p>
</li>
</ul>
<hr>
<h2>🔁 Other Common Use Cases for Service Principals</h2>

Scenario | Why Use a Service Principal?
-- | --
Terraform CLI or automation scripts | Authenticate non-interactively to Azure
GitHub Actions with Azure | Allow GitHub to deploy to Azure
Azure DevOps pipelines ✅ | Authenticate securely in CI/CD
Custom applications or microservices | Let apps access Azure resources (e.g., Key Vault, Storage)
AKS or AAD-integrated apps | SP is used to allow workloads to call Azure APIs securely


<hr>
</body></html>

# Workload identity Federation vs Service Principal?


<html><head></head><body><p><strong>Workload Identity Federation (WIF)</strong> is a <strong>modern, passwordless way to authenticate Azure Service Principals</strong>, especially useful in CI/CD scenarios. Let's break it down clearly:</p>
<hr>
<h2>🔑 First, recap: What is a <strong>Service Principal</strong>?</h2>
<p>A <strong>Service Principal (SP)</strong> is an identity that represents an application or automation (like Terraform in a DevOps pipeline). It can authenticate to Azure using:</p>
<ul>
<li>
<p>🔐 A <strong>client secret</strong> (password-like credential)</p>
</li>
<li>
<p>🔑 A <strong>certificate</strong></p>
</li>
<li>
<p>✅ <strong>Workload Identity Federation (WIF)</strong> ← modern option</p>
</li>
</ul>
<hr>
<h2>🚀 What is <strong>Workload Identity Federation (WIF)</strong>?</h2>
<p>WIF allows a <strong>Service Principal</strong> to authenticate <strong>without storing a secret or certificate</strong>. Instead, it <strong>trusts an external identity provider (IdP)</strong> — like:</p>
<ul>
<li>
<p>Azure DevOps Pipelines</p>
</li>
<li>
<p>GitHub Actions</p>
</li>
<li>
<p>Other OpenID Connect (OIDC) providers</p>
</li>
</ul>
<blockquote>
<p>✅ WIF lets your Azure SP <strong>trust the identity token issued by Azure DevOps</strong>, so <strong>no secrets or passwords are needed</strong> in the pipeline.</p>
</blockquote>
<hr>
<h2>🔄 How WIF Relates to a Service Principal</h2>

Feature | Traditional SP | SP with WIF
-- | -- | --
Auth method | Client secret or cert | OIDC token via federation
Secret rotation needed | ✅ Yes | ❌ No
Password risk | 🔐 Yes | 🔒 No (token-based)
Used in Azure DevOps? | Yes | ✅ Yes (preferred for modern security)


<hr>
<p></p></body></html>

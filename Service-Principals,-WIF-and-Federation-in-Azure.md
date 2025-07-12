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

# Federation meaning

<html><head></head><body><p> When we say:</p>
<blockquote>
<p><strong>"The Service Principal must be federated with Azure DevOps"</strong></p>
</blockquote>
<p>We mean:</p>
<blockquote>
<p>🔐 You must explicitly <strong>tell Azure AD to trust Azure DevOps</strong> as a source of identity for that <strong>Service Principal</strong>, using a configuration called a <strong>federated identity credential</strong>.</p>
</blockquote>
<p>Let’s break that down clearly:</p>
<hr>
<h2>🧩 What is Federation in This Context?</h2>
<p>Federation means:</p>
<blockquote>
<p>"Instead of authenticating with a password or secret, I (Azure AD) will trust identity tokens issued by a trusted external party (Azure DevOps) — as long as they meet certain rules."</p>
</blockquote>
<p>So, Azure AD doesn’t require a secret — it uses a <strong>token issued by Azure DevOps</strong> (via OIDC) and verifies:</p>
<ul>
<li>
<p>Who issued it (Azure DevOps)</p>
</li>
<li>
<p>What pipeline it came from</p>
</li>
<li>
<p>What project and branch</p>
</li>
<li>
<p>That it matches the federation rule you configured</p>
</li>
</ul>
<hr>
<h2>🔄 How Federation Works in Practice</h2>
<h3>Example Scenario: Azure DevOps wants to run Terraform</h3>
<ol>
<li>
<p>You have a <strong>Service Principal</strong> in Azure (via an App Registration).</p>
</li>
<li>
<p>You want your Azure DevOps pipeline to authenticate <strong>without a client secret</strong>.</p>
</li>
<li>
<p>You:</p>
<ul>
<li>
<p>Go to that App Registration in Azure Portal</p>
</li>
<li>
<p>Add a <strong>Federated Credential</strong></p>
</li>
<li>
<p>Tell Azure: “Trust any token from Azure DevOps pipelines in project <code inline="">my-project</code>, repo <code inline="">my-repo</code>, on branch <code inline="">main</code>.”</p>
</li>
</ul>
</li>
</ol>
<p>Now, when your pipeline runs:</p>
<ul>
<li>
<p>Azure DevOps issues a <strong>signed token (OIDC JWT)</strong> to the pipeline</p>
</li>
<li>
<p>Azure AD sees the token, checks your federation config</p>
</li>
<li>
<p>✅ It says: “I trust this — grant access”</p>
</li>
</ul>
<p>No secrets needed 🎉</p>
<hr>
<h2>🛠 How to Federate a Service Principal with Azure DevOps</h2>
<p>You can configure this in <strong>one of two ways</strong>:</p>
<h3>✅ Option 1: In the Azure Portal</h3>
<ol>
<li>
<p>Go to <strong>Azure Active Directory &gt; App registrations</strong></p>
</li>
<li>
<p>Click your app (SP)</p>
</li>
<li>
<p>Click <strong>Federated credentials &gt; + Add</strong></p>
</li>
<li>
<p>Choose <strong>Azure DevOps</strong></p>
</li>
<li>
<p>Select:</p>
<ul>
<li>
<p>Org</p>
</li>
<li>
<p>Project</p>
</li>
<li>
<p>Repo</p>
</li>
<li>
<p>Branch (or any)</p>
</li>
</ul>
</li>
<li>
<p>Save</p>
</li>
</ol>
<hr>
<h3>✅ Option 2: With Azure CLI</h3>
<pre><code class="language-bash">az ad app federated-credential create \
  --id &lt;app-registration-client-id&gt; \
  --parameters '{
    "name": "devops-token",
    "issuer": "https://vstoken.dev.azure.com/&lt;your-org-id&gt;",
    "subject": "repo:&lt;project&gt;/&lt;repo&gt;:ref:refs/heads/main",
    "audiences": ["api://AzureADTokenExchange"]
  }'
</code></pre>
<hr>
<h2>🔐 Why Federation Is Powerful</h2>
<ul>
<li>
<p>✅ <strong>No secrets to rotate</strong></p>
</li>
<li>
<p>✅ Scoped access per repo/branch</p>
</li>
<li>
<p>✅ Just-in-time, short-lived tokens</p>
</li>
<li>
<p>✅ Complies with <strong>Zero Trust</strong> and <strong>least privilege</strong></p>
</li>
</ul>
<hr>
<h2>✅ Summary</h2>

Term | Meaning
-- | --
Federated with Azure DevOps | Azure AD trusts tokens issued by Azure DevOps pipelines
What you do | Add a Federated Credential to your SP's App Registration
Why it's needed | Allows passwordless, secure access using OIDC
Where to configure | In App Registrations > Federated Credentials (Portal or CLI)


<html><head></head><body><p>Here’s a simple analogy to help make this concrete:</p>
<hr>
<h3>🛂 <strong>Analogy: Airport Security Checkpoint</strong></h3>
<p>Imagine you’re going through airport security.</p>
<h4>✈️ Scenario 1: Traditional (Client Secret)</h4>
<ul>
<li>
<p>You walk up to TSA and show your <strong>passport and boarding pass</strong>.</p>
</li>
<li>
<p>The passport is like the <strong>client ID</strong>.</p>
</li>
<li>
<p>The boarding pass is like the <strong>client secret</strong> — something issued to you in advance, which they verify is valid and hasn't expired.</p>
</li>
</ul>
<p>🔒 Risk: If someone else steals your boarding pass, they could pretend to be you.</p>
<hr>
<h4>✈️ Scenario 2: Workload Identity Federation (WIF)</h4>
<p>Now imagine a <strong>trusted airline employee</strong> walks up to TSA and says:</p>
<blockquote>
<p>“Hey TSA, I personally checked this passenger’s ID and issued them a <strong>digital boarding token</strong> five seconds ago. Here's the token with my signature on it.”</p>
</blockquote>
<p>TSA looks at it and says:</p>
<blockquote>
<p>"I trust you (the airline) as an issuer. And this token matches our policy — it's for a flight departing today and includes the passenger's real ID. You're good to go."</p>
</blockquote>
<hr>
<h3>🔁 In the Azure World:</h3>

Real-World Term | Azure DevOps + WIF Equivalent
-- | --
Passport | App Registration (Client ID)
Boarding Pass | Client Secret
TSA | Azure Active Directory (Azure AD)
Trusted Airline | Azure DevOps (via OIDC token issuer)
Digital Token | OIDC token signed by Azure DevOps
Security Policy | Federated Credential config in Azure AD


<hr>
<h3>✅ The Key Insight</h3>
<p>With <strong>Workload Identity Federation</strong>, you're saying:</p>
<blockquote>
<p>"I don't need to carry a reusable boarding pass (secret) anymore — instead, my trusted airline (Azure DevOps) vouches for me every time with a fresh, verifiable token."</p>
</blockquote>
<p>It's more secure, less risky, and perfect for automation.</p>
<hr></body></html>

# Service Principals

<html><head></head><body><p>✅ <strong>A Service Principal (SP) lives in Azure Active Directory</strong>, now called <strong>Microsoft Entra ID</strong>.</p>
<p>Let’s clarify:</p>
<hr>
<h2>🧠 Where Does a Service Principal Live?</h2>

Concept | Description
-- | --
App Registration | Created in Microsoft Entra ID (Azure AD). It defines the app identity — like a template.
Service Principal | Also lives in Entra ID. It’s the actual instance of the app identity in a tenant that can be assigned permissions (like RBAC).
Azure Subscription | The SP is granted access (RBAC) to subscriptions, resource groups, etc. — but the SP itself lives in Entra ID.


<hr>
<p>Let me know if you’d like a visual diagram or a query to list SPs via Azure CLI or PowerShell!</p></body></html>
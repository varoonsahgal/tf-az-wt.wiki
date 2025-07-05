<html><head></head><body>
<h3>✅ <strong>In Azure, a subscription is a wrapper <em>around</em> resource groups.</strong></h3>
<p>Here’s a clear breakdown of the hierarchy:</p>
<hr>
<h2>🔁 Azure Hierarchy</h2>
<pre><code>Tenant (Azure Active Directory)
│
└── Subscription
    │
    ├── Resource Group A
    │   ├── VM, Storage, DB, etc.
    │
    ├── Resource Group B
    │   └── App Service, Cosmos DB, etc.
    │
    └── Resource Group C
        └── AKS, Key Vault, etc.
</code></pre>
<hr>
<h2>📦 So Yes:</h2>
<ul>
<li>
<p>A <strong>subscription contains one or more resource groups</strong>.</p>
</li>
<li>
<p>A <strong>resource group contains Azure resources</strong> (VMs, web apps, etc.).</p>
</li>
<li>
<p>You <strong>cannot create a resource group without a subscription</strong> — it must belong to exactly one subscription.</p>
</li>
</ul>
<hr>
<h2>📌 What does each layer do?</h2>

Layer | Purpose
-- | --
Tenant | Identity boundary (users, apps, policies) via Azure AD
Subscription | Billing boundary + resource limit container
Resource Group | Logical container for related resources; enables RBAC and lifecycle management
Resource | Actual services like VM, storage, etc.


<hr>

<h2>RGs can NOT be NESTED</h2>

<p>Note that resource groups can NOT be nested - ie you can not have one resource group under another</p>



</body></html>
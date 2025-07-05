<html><head></head><body>


# Are users in azure tied to a subscription?




 <strong>Azure users are not tied to a subscription</strong> directly.</p>
<hr>
<h2>🔑 How It Works:</h2>
<h3>✅ Users belong to a <strong>Microsoft Entra ID tenant</strong> (formerly Azure Active Directory), <strong>not</strong> to a subscription.</h3>
<ul>
<li>
<p>The <strong>tenant</strong> is the identity and access management boundary.</p>
</li>
<li>
<p>The <strong>subscription</strong> is the billing and resource container.</p>
</li>
</ul>
<hr>
<h3>🔄 Relationship Between Users, Tenants, and Subscriptions:</h3>

Concept | Description
-- | --
Tenant | The identity directory where users, groups, roles, and apps live.
User | Exists in the tenant (e.g., john@contoso.com).
Subscription | Linked to a tenant. Users from the tenant can be assigned roles (via RBAC) to access resources in the subscription.


<hr></body></html>
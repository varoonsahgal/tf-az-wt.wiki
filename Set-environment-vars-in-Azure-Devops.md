<html><head></head><body><p>Great — you're ready to let <strong>Terraform authenticate on its own</strong> in Azure DevOps using <code inline="">ARM_CLIENT_ID</code>, <code inline="">ARM_CLIENT_SECRET</code>, etc.</p>
<p>Here’s how to <strong>safely set those environment variables</strong> in your Azure DevOps pipeline.</p>
<hr>
<h2>✅ Goal</h2>
<p>Set these in your pipeline YAML so Terraform can use them:</p>
<pre><code class="language-yaml">env:
  ARM_CLIENT_ID: $(ARM_CLIENT_ID)
  ARM_CLIENT_SECRET: $(ARM_CLIENT_SECRET)
  ARM_TENANT_ID: $(ARM_TENANT_ID)
  ARM_SUBSCRIPTION_ID: $(ARM_SUBSCRIPTION_ID)
</code></pre>
<hr>
<h2>🛠 Step-by-Step: Set Secrets in Azure DevOps</h2>
<h3>🔐 Option 1: Set as Pipeline Variables (UI)</h3>
<ol>
<li>
<p>Go to your Azure DevOps project</p>
</li>
<li>
<p>Pipelines → Select your pipeline → Click <strong>Edit</strong></p>
</li>
<li>
<p>Click <strong>“Variables”</strong> at the top</p>
</li>
<li>
<p>Click <strong>+ Add</strong></p>
</li>
<li>
<p>Add the following <strong>secret variables</strong>:</p>
</li>
</ol>

Name | Value | Check “Keep this value secret”?
-- | -- | --
ARM_CLIENT_ID | your app registration’s client ID | ✅
ARM_CLIENT_SECRET | your service principal secret | ✅
ARM_TENANT_ID | your Azure AD tenant ID | ✅
ARM_SUBSCRIPTION_ID | your Azure subscription ID | ✅


<hr>
</body></html>
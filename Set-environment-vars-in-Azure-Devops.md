<html><head></head><body><p>

To avoid this error:

```
Initializing the backend...
╷
│ Error: Error building ARM Config: Authenticating using the Azure CLI is only supported as a User (not a Service Principal).
│ 
│ To authenticate to Azure using a Service Principal, you can use the separate 'Authenticate using a Service Principal'
│ auth method - instructions for which can be found here: https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/service_principal_client_secret
│ 
│ Alternatively you can authenticate using the Azure CLI by using a User Account.
│ 
│ 
╵
```

<img width="1478" height="484" alt="Screenshot 2025-07-13 at 2 40 32 PM" src="https://github.com/user-attachments/assets/6316dfeb-fdcd-418f-bb12-27e4bbee5760" />

## Create a service principal

In order for TF to talk to our Azure backend, we will need a service principal.  

Go ahead and create one on the CLI like so and change the `name` and add the subscription to the field below as well.  Take note of the output and save it:

```
az ad sp create-for-rbac \
  --name my-tf-sp \
  --role Contributor \
  --scopes /subscriptions/<SUB_ID> \
  --sdk-auth

Output contains:
{
"clientId": "...",
"clientSecret": "...",
"subscriptionId": "...",
"tenantId": "...",
...
}
```

Now we will use those values to let TF auth on its own.

We want to let <strong>Terraform authenticate on its own</strong> in Azure DevOps using <code inline="">ARM_CLIENT_ID</code>, <code inline="">ARM_CLIENT_SECRET</code>, etc.</p>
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
<h3>🔐  Set as Pipeline Variables (UI)</h3>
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
<p>Add the following <strong> variables</strong> - no need to keep them secret for now, just check `let users override`:</p>
</li>
</ol>

Name | Value | Check “Keep this value secret”?
-- | -- | --
ARM_CLIENT_ID | your app registration’s client ID | ✅
ARM_CLIENT_SECRET | your service principal secret | ✅
ARM_TENANT_ID | your Azure AD tenant ID | ✅
ARM_SUBSCRIPTION_ID | your Azure subscription ID | ✅


<hr>

# Referencing the environment variables from YAML:

To reference a variable in YAML, prefix it with a dollar sign and enclose it in parentheses. For example: $(ARM_CLIENT_ID)
To use a variable in a script, use environment variable syntax.
Replace . and space with _, capitalize the letters, and then use your platform's syntax for referencing an environment variable. Examples:
Batch script: %ARM_CLIENT_ID%
PowerShell script: ${env:ARM_CLIENT_ID}
Bash script: $(ARM_CLIENT_ID)
To use a secret variable in a script, you must explicitly map it as an environment variable.

</body></html>
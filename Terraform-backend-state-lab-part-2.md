<html><head></head><body>
<hr>
<h2>🔧 Create Remote State Backend Manually (Before <code inline="">terraform init</code>)</h2>
<p>To use Azure Blob Storage as your remote state backend, you must <strong>create it manually first</strong> — before Terraform can store its state there.</p>
<p>This is a one-time setup. Run the following Azure CLI commands in your terminal:</p>
<hr>
<h3>🪄 Step A: Set a Unique Prefix (Same as in your <code inline="">terraform.tfvars</code>)</h3>
<pre><code class="language-bash">export PREFIX=vs  # 👈 change this to your initials or unique ID
export LOCATION=eastus
</code></pre>
<hr>
<h3>📦 Step B: Create a Resource Group</h3>
<pre><code class="language-bash">az group create --name ${PREFIX}-tfstate-rg --location $LOCATION
</code></pre>
<hr>
<h3>💾 Step C: Create a Storage Account (must be globally unique and lowercase)</h3>
<pre><code class="language-bash">az storage account create \
  --name ${PREFIX}tfstateacct \
  --resource-group ${PREFIX}-tfstate-rg \
  --sku Standard_LRS \
  --encryption-services blob
</code></pre>
<hr>
<h3>📁 Step D: Create a Container for Terraform State</h3>
<pre><code class="language-bash">az storage container create \
  --name tfstate \
  --account-name ${PREFIX}tfstateacct
</code></pre>
<blockquote>
<p>💡 The container name <code inline="">tfstate</code> is hardcoded in your <code inline="">backend.tf</code>, so don’t change it unless you update your Terraform config too.</p>
</blockquote>
<hr>
<h3>🧩 Step E: Update Your <code inline="">backend.tf</code></h3>
<p>Replace the placeholders with your actual values (based on your <code inline="">$PREFIX</code>):</p>
<pre><code class="language-hcl">terraform {
  backend "azurerm" {
    resource_group_name  = "vs-tfstate-rg"
    storage_account_name = "vstfstateacct"
    container_name       = "tfstate"
    key                  = "vs.terraform.tfstate"
  }
}
</code></pre>
<blockquote>
<p>✅ Make sure the <code inline="">"key"</code> value is unique per student.</p>
</blockquote>
<hr>
<h3>🔁 Step F: Reinitialize Terraform</h3>
<p>Now that your backend exists, you can connect to it:</p>
<pre><code class="language-bash">terraform init -reconfigure
</code></pre>
<hr>
<h2>🎓 Recap</h2>

Step | What You Did
-- | --
A–D | Manually created the backend for remote state using the Azure CLI
E | Pointed your Terraform project to the remote backend
F | Reinitialized Terraform to connect to Azure Blob for state


<hr>
</body></html>
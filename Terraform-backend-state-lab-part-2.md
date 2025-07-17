<html><head></head><body>
<hr>
<h2>❓ Why Do We Typically Manually Create the Remote Backend?</h2>
<p>You may wonder:<br>
<strong>"Why not just use Terraform to create the storage account and container it needs for state?  Like we did in part 1"</strong></p>
<p>Great question! Here's the reasoning:</p>
<hr>
<h3>🔄 Terraform Needs a Backend <em>Before</em> It Can Run</h3>
<p>Terraform requires a place to store and read the current state <strong>before</strong> it can apply any configuration. This means:</p>
<ul>
<li>
<p>Terraform must already have access to the <strong>backend</strong> (i.e., the blob container in Azure) at the moment you run <code inline="">terraform init</code>.</p>
</li>
<li>
<p>But if your backend (storage account + container) is something Terraform itself is supposed to create, it can’t do that <strong>until</strong> it has already initialized.</p>
</li>
<li>
<p>This creates a <strong>chicken-and-egg problem</strong> — Terraform needs the backend before it can create it.</p>
</li>
</ul>
<hr>
<h3>🧱 Backend Is Infrastructure <em>for</em> Terraform — Not Managed <em>by</em> Terraform</h3>
<p>The backend is considered <strong>bootstrap infrastructure</strong> — something you must set up <em>once</em> in order to allow Terraform to function properly.</p>
<p>That’s why in most real-world scenarios:</p>

Who Sets It Up? | How?
-- | --
DevOps/Platform Teams | Azure CLI, ARM templates, or Portal
Once per environment | Shared or per-team backends
Only changed rarely | Manually managed outside of IaC


<hr>
</body></html>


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

Read this for more info on organizing state for multiple customers: https://github.com/varoonsahgal/tf-az-wt/wiki/How-to-organize-state-for-different-customers%3F

</body></html>
<html><head></head><body><p>Here's a <strong>simple Terraform drift simulation lab for Azure</strong></p>
<hr>
<h2>🧪 <strong>Exercise: Simulating and Detecting Drift in Azure using Terraform</strong></h2>
<h3>🎯 <strong>Goal</strong></h3>
<p>Understand how Terraform detects <strong>drift</strong> by manually modifying a resource in the Azure Portal and observing the plan output.</p>
<hr>
<h2>🧱 <strong>Step-by-Step Instructions</strong></h2>
<h3>📁 1. Create the following files in your repo</h3>
<hr>
<h4><code inline="">main.tf</code></h4>
<pre><code class="language-hcl">provider "azurerm" {
  features {}
  subscription_id = "d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc"
}

resource "azurerm_resource_group" "example" {
  name     = "tf-drift-lab-rg"
  location = "westus2"
}

resource "azurerm_storage_account" "example" {
  name                     = "tfdriftlabsa123"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = {
    environment = "terraform"
  }
}
</code></pre>
<hr>
<h4><code inline="">variables.tf</code> and <code inline="">outputs.tf</code></h4>
<p>Optional – this exercise doesn't require them. Keep things minimal.</p>
<hr>
<h3>🖥️ 2. Run Terraform Commands</h3>
<pre><code class="language-bash">terraform init
terraform apply -auto-approve
</code></pre>
<p>✅ This will provision a Resource Group and Storage Account in Azure.</p>
<hr>
<h3>🛠️ 3. <strong>Manual Drift Step</strong></h3>
<ol>
<li>
<p>Go to the <strong>Azure Portal</strong>.</p>
</li>
<li>
<p>Navigate to the <strong>Storage Account</strong> that was just created.</p>
</li>
<li>
<p>Click on <strong>Tags</strong>, and <strong>change the value of <code inline="">environment</code> from <code inline="">terraform</code> to <code inline="">manual</code></strong>.</p>
</li>
<li>
<p>Save the changes.</p>
</li>
</ol>
<hr>
<h3>🔎 4. Detect Drift</h3>
<p>Back in your terminal, run:</p>
<pre><code class="language-bash">terraform plan
</code></pre>
<p>You should see output like:</p>
<pre><code class="language-text">  ~ resource "azurerm_storage_account" "example" {
        tags = {
          - environment = "manual"
          + environment = "terraform"
        }
    }
</code></pre>
<p>✅ This is Terraform detecting <strong>drift</strong> — the actual resource in Azure no longer matches what's in <code inline="">.tf</code> and <code inline="">terraform.tfstate</code>.</p>
<hr>
<h2>🧠 <strong>Student Takeaways</strong></h2>

Concept | Insight
-- | --
Drift | Happens when resources change outside of Terraform.
Plan | Detects drift by checking real Azure state vs. config.
Best Practice | Avoid making manual changes in the Azure portal.
Recovery | Terraform can reconcile drift automatically (apply).
Detection-only | Use plan to detect without applying.


<hr>
<h2>🏆 Bonus Challenge</h2>
<p>Have students:</p>
<ul>
<li>
<p>Change the <strong>replication type</strong> (<code inline="">LRS</code> → <code inline="">GRS</code>) manually.</p>
</li>
<li>
<p>Add a new <strong>tag</strong> in Azure not present in the <code inline="">.tf</code> file.</p>
</li>
<li>
<p>Run <code inline="">terraform plan</code> again and observe all proposed changes.</p>
</li>
</ul>
<hr>
<p>Let me know if you’d like this formatted as a GitHub Wiki or LMS-friendly Markdown page!</p></body></html>
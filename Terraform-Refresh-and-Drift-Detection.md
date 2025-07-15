<html><head></head><body><p>Here’s a <strong>Terraform Refresh Lab</strong> designed to help <strong>understand and experience automatic vs. manual refresh behavior</strong>, including drift detection. </p>
<hr>
<h1>🧪 Terraform Refresh Lab: Detecting and Managing Drift in Azure</h1>
<h2>🎯 <strong>Goal</strong></h2>
<p>Help students understand how Terraform’s refresh behavior impacts state, drift detection, and infrastructure correctness.</p>
<hr>
<h2>🛠️ <strong>Setup Instructions</strong></h2>
<h3>📁 1. Create the following file</h3>
<h4><code inline="">main.tf</code></h4>
<pre><code class="language-hcl">provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "tf-refresh-lab-rg"
  location = "westus2"
}

resource "azurerm_storage_account" "example" {
  name                     = "tfrlabsa123456"  # must be globally unique
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = {
    environment = "terraform"
  }
}
</code></pre>
<blockquote>
<p>💡 Tip: Ensure the <code inline="">storage_account</code> name is globally unique (<code inline="">tfrlabsa + random</code>)</p>
</blockquote>
<hr>
<h2>🚀 2. Apply the Initial Terraform Configuration</h2>
<pre><code class="language-bash">terraform init
terraform apply -auto-approve
</code></pre>
<blockquote>
<p>✅ This provisions the Resource Group and Storage Account in Azure with tag: <code inline="">environment = "terraform"</code></p>
</blockquote>
<hr>
<h2>🛠️ 3. Simulate Drift in the Azure Portal</h2>
<ol>
<li>
<p>Go to <strong>Azure Portal</strong></p>
</li>
<li>
<p>Navigate to <strong>Resource Groups &gt; <code inline="">tf-refresh-lab-rg</code> &gt; Storage Account</strong></p>
</li>
<li>
<p>Click <strong>Tags</strong></p>
</li>
<li>
<p>Change <code inline="">environment = terraform</code> → <code inline="">environment = manual</code></p>
</li>
<li>
<p>Click <strong>Save</strong></p>
</li>
</ol>
<hr>
<h2>🔎 4. Compare with Plan</h2>
<h3>Case A: Regular Plan</h3>
<pre><code class="language-bash">terraform plan
</code></pre>
<p>✅ Terraform <strong>auto-refreshes</strong> and detects the drift:</p>
<pre><code class="language-diff">~ tags = {
    - environment = "manual"
    + environment = "terraform"
}
</code></pre>
<hr>
<h3>Case B: Plan Without Refresh</h3>
<pre><code class="language-bash">terraform plan -refresh=false
</code></pre>
<p>⚠️ Terraform <strong>does not detect</strong> the tag change because it never asked Azure what’s really there.</p>
<blockquote>
<p>🧠 It just compares <code inline="">.tf</code> → <code inline="">.tfstate</code> (which is outdated), and reports <strong>no changes</strong>.</p>
</blockquote>
<hr>
<h3>Case C: Run <code inline="">terraform refresh</code></h3>
<pre><code class="language-bash">terraform refresh
</code></pre>
<p>✅ This updates the <code inline="">.tfstate</code> file to reflect <strong>Azure’s real tag</strong>: <code inline="">manual</code></p>
<p>Then run:</p>
<pre><code class="language-bash">terraform plan
</code></pre>
<p>Now you’ll see:</p>
<pre><code class="language-diff">~ tags = {
    - environment = "manual"
    + environment = "terraform"
}
</code></pre>
<p>Because now Terraform compares <code inline="">.tf</code> (desired) to <code inline="">.tfstate</code> (which matches Azure).</p>
<hr>
<h2>📌 Discussion Prompts</h2>
<ul>
<li>
<p>What if we skipped the refresh and trusted the state file?</p>
</li>
<li>
<p>How could this cause production issues?</p>
</li>
<li>
<p>When might <code inline="">-refresh=false</code> be useful?</p>
</li>
</ul>
<hr>
<h2>🧠 Key Takeaways</h2>

Concept | Insight
-- | --
Terraform refreshes automatically | plan and apply will contact Azure by default
Drift | Happens when manual changes are made outside of Terraform
Plan without refresh (-refresh=false) | Dangerous — skips checking real infra, may miss drift
terraform refresh | Updates .tfstate to match Azure, doesn't change resources
.tf is source of truth | Terraform always tries to make reality match your config
Why refresh matters | Prevents acting on stale or incorrect assumptions


<hr>
<h2>🏆 Bonus Challenge</h2>
<p>Try deleting the Storage Account manually in the portal, then run:</p>
<pre><code class="language-bash">terraform plan
</code></pre>
<p>→ What does Terraform do?</p>
<blockquote>
<p>(Hint: it sees the resource missing and offers to <strong>recreate</strong> it)</p>
</blockquote>
<hr>
<p>Would you like this exported as Markdown, a GitHub page, or Google Colab notebook format?</p></body></html>
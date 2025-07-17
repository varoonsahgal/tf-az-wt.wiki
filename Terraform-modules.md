<html><head></head><body>
<p>Here’s a <strong>basic Terraform lab</strong> to introduce <strong>modules</strong>.</p>

<hr>
<h2>🧪 Lab: Intro to Terraform Modules (Azure)</h2>

<h3>🎯 Objective</h3>
<p>Learn how to:</p>
<ul>
<li>Create and use a <strong>Terraform module</strong></li>
<li>Pass input variables to the module</li>
<li>Reuse the module to create multiple Azure resource groups (with unique names)</li>
</ul>

<p><strong>💡 Real-World Context:</strong>  
Modules are how professional teams build reusable, maintainable Terraform code. For example, one module might define how to provision a resource group, another a virtual machine, another a database. Once you write a module, you can call it repeatedly across dev, test, and prod environments—just by passing different input variables.</p>

<hr>
<h3>🗂 Folder Structure</h3>
<pre><code>tf-modules-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── modules/
    └── resource_group/
        ├── main.tf
        └── variables.tf
</code></pre>

<hr>
<h3>🔧 Step-by-Step Instructions</h3>

<h4>1. Create the <strong>module</strong> folder</h4>
<p>In <code>modules/resource_group/main.tf</code>, define the resource:</p>
<pre><code class="language-hcl">resource "azurerm_resource_group" "this" {
  name     = var.name
  location = var.location
}
</code></pre>

<p>In <code>modules/resource_group/variables.tf</code>:</p>
<pre><code class="language-hcl">variable "name" {
  type        = string
  description = "The name of the resource group"
}

variable "location" {
  type        = string
  description = "Azure region for the resource group"
}
</code></pre>

<p><strong>Note:</strong> Modules should be stored in their own subdirectories and never call themselves. You define the module once, then call it from somewhere else (like the root folder).</p>

<hr>
<h4>2. Define the <strong>main configuration</strong></h4>

<p>In your root <code>main.tf</code>, use the module:</p>
<pre><code class="language-hcl">provider "azurerm" {
  features {}
  subscription_id = "d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc" # 👈 Replace with your own
}

module "my_rg" {
  source   = "./modules/resource_group"
  name     = var.unique_rg_name
  location = var.location
}
</code></pre>

<p>In <code>variables.tf</code>:</p>
<pre><code class="language-hcl">variable "unique_rg_name" {
  description = "A unique name for your resource group"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}
</code></pre>

<p>In <code>terraform.tfvars</code>, each student should customize:</p>
<pre><code class="language-hcl">unique_rg_name = "my-rg-varoon"  # 👈 Use YOUR initials or name to make it unique
</code></pre>

<hr>
<h3>✅ Reminder</h3>
<blockquote>
⚠️ <strong>Always make your resource names unique!</strong><br>
In shared labs or cloud environments, using the same name as someone else may cause conflicts or provisioning failures.<br>
👉 A common trick: Append your initials or a timestamp (e.g., <code>"rg-vs-20250717"</code>).
</blockquote>

<hr>
<h3>🚀 Run the Lab</h3>
<pre><code class="language-bash">terraform init
terraform plan
terraform apply
</code></pre>

<p><strong>Optional:</strong> After apply, check the Azure Portal and verify your resource group was created successfully.</p>

<hr>
<h3>📌 Takeaways</h3>

<table>
<tr><th>Concept</th><th>Purpose</th></tr>
<tr><td>Modules</td><td>Reuse and organize code into logical units</td></tr>
<tr><td>Input Vars</td><td>Pass dynamic values into modules</td></tr>
<tr><td>Unique Names</td><td>Prevent name collisions in shared cloud environments</td></tr>
</table>

<hr>
<p><strong>🧠 Bonus Tips:</strong></p>
<ul>
<li>You can call the same module multiple times with different names to create multiple resource groups.</li>
<li>Modules can be stored remotely in GitHub or Terraform Registry for centralized reuse across teams.</li>
<li>In production, modules are often versioned and maintained like libraries.</li>
</ul>

</body></html>

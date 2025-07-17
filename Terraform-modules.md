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

<h4>1. Define the <strong>Module</strong> (Create Module Files)</h4>
<p>In <code>modules/resource_group/main.tf</code>, define what the module actually does — in this case, it provisions a resource group:</p>
<pre><code class="language-hcl">resource "azurerm_resource_group" "this" {
  name     = var.name
  location = var.location
}
</code></pre>

<p>Then, in <code>modules/resource_group/variables.tf</code>, define the inputs this module expects:</p>
<pre><code class="language-hcl">variable "name" {
  type        = string
  description = "The name of the resource group"
}

variable "location" {
  type        = string
  description = "Azure region for the resource group"
}
</code></pre>

<p><strong>What does this mean?</strong> You have now <strong>defined</strong> a reusable component (module) that can create a resource group whenever and wherever it is used.</p>

<p><strong>Important:</strong> A module must live in its own folder and should not call itself. It only becomes usable when you call it from a separate Terraform configuration.</p>

<hr>
<h4>2. <strong>Use</strong> the Module in Your Main Configuration</h4>

<p>In your root-level <code>main.tf</code>, you will <strong>use</strong> the module by pointing to the folder where it was defined and supplying the necessary input variables:</p>
<pre><code class="language-hcl">provider "azurerm" {
  features {}
  subscription_id = "d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc" 
}

module "my_rg" {
  source   = "./modules/resource_group"
  name     = var.unique_rg_name
  location = var.location
}
</code></pre>

<p>This block does <strong>not define</strong> the module — it simply tells Terraform to use a module already defined in <code>./modules/resource_group</code>.</p>

<p>In <code>variables.tf</code>, define values you want to pass in:</p>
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

<p>In <code>terraform.tfvars</code>, customize it with a unique name to avoid collisions:</p>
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
<h3>📦 Sharing & Reusing Modules via GitHub</h3>
<p>You can publish this module to GitHub so your team or organization can reuse it:</p>
<ol>
<li>Create a new GitHub repo (e.g., <code>azure-resource-group-module</code>).</li>
<li>Move your module files (<code>main.tf</code>, <code>variables.tf</code>, <code>outputs.tf</code>) into the root of that repo.</li>
<li>Add a <code>README.md</code> with usage instructions.</li>
<li>Commit and push the code.</li>
<li>To use it in another project, reference it like this:</li>
</ol>

<pre><code class="language-hcl">module "shared_rg" {
  source   = "git::https://github.com/YOUR-ORG/azure-resource-group-module.git"
  name     = var.unique_rg_name
  location = var.location
}
</code></pre>

<p>✅ You can also pin a version or tag:</p>
<pre><code class="language-hcl">source = "git::https://github.com/YOUR-ORG/azure-resource-group-module.git?ref=v1.0.0"
</code></pre>

<hr>
<h3>📌 Takeaways</h3>

<table>
<tr><th>Concept</th><th>Purpose</th></tr>
<tr><td>Module Definition</td><td>Encapsulates reusable logic (like creating a resource group)</td></tr>
<tr><td>Module Usage</td><td>Calls a defined module with specific inputs</td></tr>
<tr><td>Input Vars</td><td>Make modules configurable and flexible</td></tr>
<tr><td>Unique Names</td><td>Avoid resource name collisions in shared environments</td></tr>
<tr><td>GitHub Sharing</td><td>Promotes reuse and versioning across teams</td></tr>
</table>

<hr>
<p><strong>🧠 Bonus Tips:</strong></p>
<ul>
<li>You can call the same module multiple times with different names to create multiple resource groups.</li>
<li>Modules can be stored remotely in GitHub or Terraform Registry for centralized reuse across teams.</li>
<li>In production, modules are often versioned and maintained like libraries — think <code>v1.0.0</code>, <code>v2.1.3</code>, etc.</li>
<li>Always include a <code>README.md</code> with usage instructions and examples when sharing a module.</li>
</ul>

Read here for more details on modules in TF: https://github.com/varoonsahgal/tf-az-wt/wiki/Terraform-modules-%E2%80%90-more-details

and also here for how modules are organized: https://github.com/varoonsahgal/tf-az-wt/wiki/Terraform-module-organization

Varoon's main.tf file here:

<code>
provider "azurerm" {
  features {}
  subscription_id = "d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc" 
}

module "my_rg" {
source   = "git::https://github.com/varoonsahgal/azure-resource-group-module.git"
name     = var.unique_rg_name
location = var.location
}


</code>


</body></html>

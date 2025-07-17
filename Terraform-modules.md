<html><head></head><body><p>Here’s a <strong>basic Terraform lab</strong> to introduce <strong>modules</strong> .</p>
<hr>
<h2>🧪 Lab: Intro to Terraform Modules (Azure)</h2>
<h3>🎯 Objective</h3>
<p>Learn how to:</p>
<ul>
<li>
<p>Create and use a <strong>Terraform module</strong></p>
</li>
<li>
<p>Pass input variables to the module</p>
</li>
<li>
<p>Reuse the module to create multiple Azure resource groups (with unique names)</p>
</li>
</ul>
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
<p>In <code inline="">modules/resource_group/main.tf</code>, define the resource:</p>
<pre><code class="language-hcl">resource "azurerm_resource_group" "this" {
  name     = var.name
  location = var.location
}
</code></pre>
<p>In <code inline="">modules/resource_group/variables.tf</code>:</p>
<pre><code class="language-hcl">variable "name" {
  type        = string
  description = "The name of the resource group"
}

variable "location" {
  type        = string
  description = "Azure region for the resource group"
}
</code></pre>
<hr>
<h4>2. Define the <strong>main configuration</strong></h4>
<p>In your root <code inline="">main.tf</code>, use the module:</p>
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
<p>In <code inline="">variables.tf</code>:</p>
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
<p>In <code inline="">terraform.tfvars</code>, each student should customize:</p>
<pre><code class="language-hcl">unique_rg_name = "my-rg-varoon"  # 👈 Use YOUR name or initials here to make it unique
</code></pre>
<hr>
<h3>✅ Reminder</h3>
<blockquote>
<p>⚠️ <strong>Always make your resource names unique!</strong><br>
In shared labs or cloud environments, using the same name as someone else may cause conflicts or failures.</p>
</blockquote>
<hr>
<h3>🚀 Run the Lab</h3>
<pre><code class="language-bash">terraform init
terraform plan
terraform apply
</code></pre>
<hr>
<h3>📌 Takeaways</h3>

Concept | Purpose
-- | --
Modules | Reuse and organize code
Input Vars | Pass dynamic values into modules
Unique Names | Prevent name collisions in shared cloud envs


<hr></body></html>
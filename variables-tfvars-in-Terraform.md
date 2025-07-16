<html><head></head><body><p>Here’s how you can <strong>convert this lab to Azure</strong>, keeping the same spirit of variable testing using input variables, output values, and <code inline="">.tfvars</code> files. Instead of creating an AWS EC2 instance, we'll create an <strong>Azure Virtual Network (VNet)</strong> and demonstrate tagging it using a variable. This works well because Azure VNets support tags, are easy to provision, and are universally needed.</p>
<hr>
<h2>🧪 Lab: Variables in Terraform with Azure</h2>
<h3>✅ Objective</h3>
<p>Learn how to use input variables, output values, and <code inline="">*.tfvars</code> files in Terraform by provisioning a <strong>Virtual Network in Azure</strong>.</p>
<hr>
<h3>🗂 File Structure</h3>
<pre><code class="language-bash">variables-lab/
├── main.tf
├── variables.tf
├── outputs.tf
└── testing.tfvars
</code></pre>
<hr>
<h3>🔧 <code inline="">main.tf</code> (Think of this like your "function definition")</h3>
<pre><code class="language-hcl">provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "main" {
  name     = var.resource_group_name
  location = var.location
}

resource "azurerm_virtual_network" "main" {
  name                = var.vnet_name
  address_space       = [var.address_space]
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  tags = {
    Name = var.tag_name
  }
}
</code></pre>
<hr>
<h3>🔧 <code inline="">variables.tf</code></h3>
<pre><code class="language-hcl">variable "resource_group_name" {
  description = "Name of the Resource Group"
  type        = string
  default     = "tf-vars-lab-rg"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "westus2"
}

variable "vnet_name" {
  description = "Name of the Virtual Network"
  type        = string
  default     = "tf-vars-vnet"
}

variable "address_space" {
  description = "Address space for the VNet"
  type        = string
  default     = "10.0.0.0/16"
}

variable "tag_name" {
  description = "Value for the Name tag"
  type        = string
  default     = "DefaultVNetTag"
}
</code></pre>
<hr>
<h3>🔧 <code inline="">outputs.tf</code></h3>
<pre><code class="language-hcl">output "vnet_id" {
  description = "The ID of the virtual network"
  value       = azurerm_virtual_network.main.id
}

output "vnet_location" {
  description = "The location of the virtual network"
  value       = azurerm_virtual_network.main.location
}
</code></pre>
<hr>
<h3>🔧 <code inline="">testing.tfvars</code></h3>
<pre><code class="language-hcl">tag_name = "MyCustomTag"
vnet_name = "custom-vnet-from-var"
resource_group_name = "custom-tf-var-rg"
</code></pre>
<hr>
<h3>▶️ Execution Instructions</h3>
<ol>
<li>
<p><strong>Initialize Terraform</strong></p>
</li>
</ol>
<pre><code class="language-bash">terraform init
</code></pre>
<ol start="2">
<li>
<p><strong>Plan with Variable File</strong></p>
</li>
</ol>
<pre><code class="language-bash">terraform plan -var-file="testing.tfvars"
</code></pre>
<ol start="3">
<li>
<p><strong>Apply the Configuration</strong></p>
</li>
</ol>
<pre><code class="language-bash">terraform apply -var-file="testing.tfvars"
</code></pre>
<hr>
<h3>🤔 Discussion</h3>
<ul>
<li>
<p><code inline="">variables.tf</code> declares what inputs are needed. Think of these as <strong>function parameters</strong>.</p>
</li>
<li>
<p><code inline="">testing.tfvars</code> provides <strong>values for those variables</strong>. This is like calling the function with arguments.</p>
</li>
<li>
<p><code inline="">main.tf</code> is where the <strong>variables are used</strong> to configure the Azure resources.</p>
</li>
<li>
<p><code inline="">outputs.tf</code> is like the <strong>return values</strong> from the function.</p>
</li>
</ul>
<hr>
<h3>💡 Key Takeaways</h3>

Concept | Description
-- | --
variable blocks | Declare inputs with optional defaults
*.tfvars file | Assign values to variables
output block | Return resource data after deployment
terraform apply -var-file | Pass external variable values during apply
Reusability | Using variables avoids hardcoded values and increases modularity


<hr>
</body></html>
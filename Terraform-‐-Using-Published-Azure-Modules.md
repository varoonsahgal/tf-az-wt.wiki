<html><head></head><body>
<p>Here’s a <strong> Terraform lab</strong> that shows how to deploy an Azure Virtual Network using the <strong>Azure Verified Module (AVM)</strong> for Virtual Network: <code>Azure/avm-res-network-virtualnetwork/azurerm</code>.</p>

<hr>
<h2>🧪 Lab: Use the Azure Verified Module (AVM) for Virtual Network</h2>

<h3>🎯 Objective</h3>
<p>Learn how to:</p>
<ul>
  <li>Consume a <strong>published AVM module</strong> from the Terraform Registry</li>
  <li>Provide required and optional inputs (address space, subnets, RG, region)</li>
  <li>Compare “use a published module” vs. “build your own”</li>
</ul>

<p><strong>💡 Why Use an AVM Module?</strong><br>
Azure Verified Modules are Microsoft-supported, standards-based building blocks that bundle best-practice configurations (e.g., subnets, peering hooks, diagnostic settings, optional DDoS, locks, role assignments) so you don’t have to reinvent common patterns. They’re designed for reuse, consistency, and accelerated solution development across teams and environments.</p>

<hr>
<h3>🗂 Folder Structure</h3>
<pre><code>avm-vnet-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── (optional) versions.auto.tfvars
</code></pre>

<p><em>Note:</em> Unlike our earlier example, we are pulling the module remotely from the Terraform Registry, so we do <strong>not</strong> create a local <code>modules/</code> folder for the VNet.</p>

<hr>
<h3>🔧 Step-by-Step Instructions</h3>

<h4>0. Prereq: Create (or reference) a Resource Group</h4>
<p>You can create the resource group in this same configuration or re-use one from a prior lab. For simplicity, we’ll create it inline.</p>
<pre><code class="language-hcl">resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
</code></pre>

<hr>
<h4>1. Create <code>main.tf</code></h4>
<p>This root module configures providers and calls the AVM Virtual Network module from the Terraform Registry.</p>
<pre><code class="language-hcl">terraform {
  required_version = ">= 1.9.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"     # Check registry for compatible versions
    }
    azapi = {
      source  = "azure/azapi"
      version = "~> 2.0"
    }
    modtm = {
      source  = "Azure/modtm"
      version = "~> 0.3"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.5"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id  # 👈 Replace or set via TF_VAR_subscription_id
}

# -------------------------------------------------------------------
# Call the AVM Virtual Network module from the Terraform Registry
# -------------------------------------------------------------------
module "vnet" {
  source  = "Azure/avm-res-network-virtualnetwork/azurerm"
  version = "3.0.0"  # 👈 Check registry for latest; pin for repeatable builds

  # Required (or commonly used) inputs:
  name                = var.vnet_name
  location            = var.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = [var.vnet_cidr]

  # Minimal example: create one subnet
  subnets = {
    "subnet1" = {
      name             = "subnet1"
      address_prefixes = [var.subnet1_cidr]
    }
  }
}
</code></pre>

<hr>
<h4>2. Create <code>variables.tf</code></h4>
<pre><code class="language-hcl">variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the resource group (must be unique per student)"
  type        = string
}

variable "location" {
  description = "Azure region to deploy into"
  type        = string
  default     = "eastus"
}

variable "vnet_name" {
  description = "Virtual Network name (use initials to keep unique)"
  type        = string
}

variable "vnet_cidr" {
  description = "CIDR for the VNet address space (e.g., 10.20.0.0/16)"
  type        = string
}

variable "subnet1_cidr" {
  description = "CIDR for the first subnet (e.g., 10.20.1.0/24)"
  type        = string
}
</code></pre>

<hr>
<h4>3. Create <code>terraform.tfvars</code></h4>
<p>Each student must customize these values to keep deployments isolated.</p>
<pre><code class="language-hcl">subscription_id      = "00000000-0000-0000-0000-000000000000"  # 👈 YOUR subscription
resource_group_name  = "rg-vnet-avm-varoon"  # 👈 Make unique!
vnet_name            = "vnet-avm-varoon"
vnet_cidr            = "10.50.0.0/16"
subnet1_cidr         = "10.50.1.0/24"
</code></pre>

<hr>
<h3>🚀 Run the Lab</h3>
<pre><code class="language-bash">terraform init
terraform plan
terraform apply -auto-approve
</code></pre>

<p><strong>After apply:</strong> Confirm the VNet + subnet in the Azure Portal under your resource group.</p>

<hr>
<h3>⚙️ Optional Advanced Configurations</h3>
<p>Uncomment and extend the module block to explore richer features the AVM VNet module exposes:</p>
<ul>
  <li><strong>Multiple subnets</strong> (maps of objects)</li>
  <li><strong>VNet peerings</strong> (connect environments)</li>
  <li><strong>DDoS protection plan association</strong></li>
  <li><strong>Diagnostic settings</strong> to Log Analytics</li>
  <li><strong>Locks</strong> and <strong>role assignments</strong> for governance</li>
</ul>

<p>Example snippet (add inside <code>module "vnet"</code>):</p>
<pre><code class="language-hcl">  # Add a 2nd subnet
  subnets = {
    "subnet1" = {
      name             = "subnet1"
      address_prefixes = [var.subnet1_cidr]
    }
    "app" = {
      name             = "app"
      address_prefixes = ["10.50.2.0/24"]
      network_security_group_resource_id = null # or ID
    }
  }

  # (Optional) Associate a DDoS Protection Plan
  # ddos_protection_plan = {
  #   id     = "/subscriptions/.../resourceGroups/.../providers/Microsoft.Network/ddosProtectionPlans/myPlan"
  #   enable = true
  # }

  # (Optional) Send diagnostics to Log Analytics
  # diagnostic_settings = {
  #   default = {
  #     workspace_resource_id = "/subscriptions/.../resourceGroups/.../providers/Microsoft.OperationalInsights/workspaces/myLaw"
  #     log_groups            = ["allLogs"]
  #     metric_categories     = ["AllMetrics"]
  #   }
  # }
</code></pre>

<hr>
<h3>📊 Compare: Build Your Own vs Use AVM</h3>
<table>
  <tr><th>Approach</th><th>Pros</th><th>Trade-offs</th></tr>
  <tr>
    <td>Roll Your Own Module</td>
    <td>Full control; minimal surface area; tailored to training/demo</td>
    <td>You must maintain; handle breaking provider changes; add features manually</td>
  </tr>
  <tr>
    <td>Use AVM VNet Module</td>
    <td>Microsoft-backed patterns; rich features (subnets, peering, diagnostics, DDoS, locks); promotes consistency across envs</td>
    <td>More variables; may expose features you don’t yet need; must track version updates</td>
  </tr>
</table>

<hr>
<h3>📦 Version Pinning & Updates</h3>
<p>Always pin a module version (e.g., <code>version = "3.0.0"</code>) for reproducible training. Update intentionally after reviewing release notes and testing in non-prod.</p>

<hr>
<h3>✅ Naming Reminder</h3>
<blockquote>
<strong>Use unique names for resource groups and VNets!</strong> Collisions are common in shared labs. Append initials, course code, or date: <code>vnet-avm-vs-20250717</code>.
</blockquote>

<hr>
<h3>🔍 What to Observe</h3>
<ul>
  <li>Check state: run <code>terraform state list</code> to see that many underlying resources are managed through the module.</li>
  <li>Modify a subnet CIDR and re-apply — see what Terraform proposes.</li>
  <li>Pin vs. upgrade the module version and compare plans.</li>
</ul>

<hr>
<h3>📚 Further Exploration</h3>
<ul>
  <li>Review the module’s README and examples in the Registry.</li>
  <li>Inspect its GitHub repo to see how submodules (<code>subnet</code>, <code>peering</code>) can be consumed independently.</li>
  <li>Browse the Azure Verified Modules docs to understand AVM standards, classifications, and governance benefits.</li>
</ul>

</body></html>

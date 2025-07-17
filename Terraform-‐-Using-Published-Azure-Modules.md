<html><head></head><body>
<hr>
<h2>🧪 Lab: Use the Azure Verified Module (AVM) for Virtual Network</h2>
<h3>🎯 Objective</h3>
<p>Learn how to:</p>
<ul>
<li>
<p>Use a <strong>published AVM module</strong> from the Terraform Registry</p>
</li>
<li>
<p>Provide required and optional inputs (address space, subnets, RG, region)</p>
</li>
<li>
<p>Understand trade-offs between using <strong>published modules</strong> vs <strong>building your own</strong></p>
</li>
</ul>
<hr>
<h3>💡 Why Use an AVM Module?</h3>
<p>Azure Verified Modules (AVM) are <strong>Microsoft-supported Terraform modules</strong> that include:</p>
<ul>
<li>
<p>Best-practice configurations (subnets, diagnostics, peering, locks, etc.)</p>
</li>
<li>
<p>Official support and ongoing maintenance</p>
</li>
<li>
<p>Easier reuse across teams and environments</p>
</li>
</ul>
<p>You might use them to:<br>
✅ Save time<br>
✅ Standardize deployments<br>
✅ Avoid reinventing common Azure infrastructure patterns</p>
<p>⚠️ Just make sure to understand what's inside — they can be complex or overkill for small labs.</p>

### ✅ Naming Tip

> Use unique names for everything!
> Example: `vnet-avm-vs-20250717` to avoid clashes in shared environments.

<hr>
<h3>🗂 Folder Structure</h3>
<pre><code>avm-vnet-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
</code></pre>
<hr>
<h3>🔧 Step-by-Step Instructions</h3>
<h4>0. Prerequisite: Create a Resource Group</h4>
<p>In your <code inline="">main.tf</code>, add:</p>
<pre><code class="language-hcl">resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
</code></pre>
<hr>
<h4>1. Create <code inline="">main.tf</code></h4>
<pre><code class="language-hcl">terraform {
  required_version = "&gt;= 1.9.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~&gt; 4.0"
    }
    azapi = {
      source  = "azure/azapi"
      version = "~&gt; 2.0"
    }
    modtm = {
      source  = "Azure/modtm"
      version = "~&gt; 0.3"
    }
    random = {
      source  = "hashicorp/random"
      version = "~&gt; 3.5"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

module "vnet" {
  source  = "Azure/avm-res-network-virtualnetwork/azurerm"
  version = "3.0.0"

  name                = var.vnet_name
  location            = var.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = [var.vnet_cidr]

  subnets = {
    "subnet1" = {
      name             = "subnet1"
      address_prefixes = [var.subnet1_cidr]
    }
  }
}
</code></pre>
<hr>
<h4>2. Create <code inline="">variables.tf</code></h4>
<pre><code class="language-hcl">variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Resource group name (must be unique)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "vnet_name" {
  description = "Virtual Network name"
  type        = string
}

variable "vnet_cidr" {
  description = "VNet address space CIDR"
  type        = string
}

variable "subnet1_cidr" {
  description = "Subnet CIDR"
  type        = string
}
</code></pre>
<hr>
<h4>3. Create <code inline="">terraform.tfvars</code></h4>
<pre><code class="language-hcl">subscription_id      = "00000000-0000-0000-0000-000000000000"  # Replace with yours
resource_group_name  = "rg-avm-vnet-varoon"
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
<p>Then verify the deployment in the Azure Portal.</p>
<hr>
<h3>⚙️ Optional: Advanced Features</h3>
<p>The AVM module also supports:</p>
<ul>
<li>
<p>Multiple subnets</p>
</li>
<li>
<p>NSG and route table associations</p>
</li>
<li>
<p>DDoS protection plans</p>
</li>
<li>
<p>Diagnostic settings to Log Analytics</p>
</li>
<li>
<p>Locks, RBAC, tags, and more</p>
</li>
</ul>
<p>Example of adding another subnet:</p>
<pre><code class="language-hcl">subnets = {
  "subnet1" = {
    name             = "subnet1"
    address_prefixes = [var.subnet1_cidr]
  },
  "app" = {
    name             = "app"
    address_prefixes = ["10.50.2.0/24"]
  }
}
</code></pre>
<hr>
<h3>📊 Build Your Own vs Use AVM</h3>

Option | Pros | Trade-offs
-- | -- | --
Your Own Module | Full control, minimal surface area | More time and maintenance responsibility
Azure AVM Module | Microsoft-backed, rich features, consistent patterns | Complexity, many variables


<hr>
<h3>✅ Naming Tip</h3>
<blockquote>
<p>Use unique names for everything!<br>
Example: <code inline="">vnet-avm-vs-20250717</code> to avoid clashes in shared environments.</p>
</blockquote>
<hr>
<h3>📚 Learn More</h3>
<ul>
<li>
<p><a href="https://registry.terraform.io/modules/Azure/avm-res-network-virtualnetwork/azurerm/latest">AVM VNet module on Terraform Registry</a></p>
</li>
<li>
<p><a href="https://learn.microsoft.com/en-us/azure/developer/terraform/azure-verified-modules-overview">Azure Verified Modules overview</a></p>
</li>
</ul>
<hr>
<p>Let me know if you want this as a downloadable <code inline="">.md</code> or <code inline="">.docx</code> handout!</p></body></html>Absolutely — here's the **clean, copy-pasteable version** of the AVM VNet lab with **correct formatting**, perfect for a GitHub wiki, Google Doc, or LMS upload:

---

## 🧪 Lab: Use the Azure Verified Module (AVM) for Virtual Network

### 🎯 Objective

Learn how to:

* Use a **published AVM module** from the Terraform Registry
* Provide required and optional inputs (address space, subnets, RG, region)
* Understand trade-offs between using **published modules** vs **building your own**

---

### 💡 Why Use an AVM Module?

Azure Verified Modules (AVM) are **Microsoft-supported Terraform modules** that include:

* Best-practice configurations (subnets, diagnostics, peering, locks, etc.)
* Official support and ongoing maintenance
* Easier reuse across teams and environments

You might use them to:
✅ Save time
✅ Standardize deployments
✅ Avoid reinventing common Azure infrastructure patterns

⚠️ Just make sure to understand what's inside — they can be complex or overkill for small labs.

---

### 🗂 Folder Structure

```
avm-vnet-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
```

---

### 🔧 Step-by-Step Instructions

#### 0. Prerequisite: Create a Resource Group

In your `main.tf`, add:

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
```

---

#### 1. Create `main.tf`

```hcl
terraform {
  required_version = ">= 1.9.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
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
  subscription_id = var.subscription_id
}

module "vnet" {
  source  = "Azure/avm-res-network-virtualnetwork/azurerm"
  version = "3.0.0"

  name                = var.vnet_name
  location            = var.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = [var.vnet_cidr]

  subnets = {
    "subnet1" = {
      name             = "subnet1"
      address_prefixes = [var.subnet1_cidr]
    }
  }
}
```

---

#### 2. Create `variables.tf`

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Resource group name (must be unique)"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "vnet_name" {
  description = "Virtual Network name"
  type        = string
}

variable "vnet_cidr" {
  description = "VNet address space CIDR"
  type        = string
}

variable "subnet1_cidr" {
  description = "Subnet CIDR"
  type        = string
}
```

---

#### 3. Create `terraform.tfvars`

```hcl
subscription_id      = "00000000-0000-0000-0000-000000000000"  # Replace with yours
resource_group_name  = "rg-avm-vnet-varoon"
vnet_name            = "vnet-avm-varoon"
vnet_cidr            = "10.50.0.0/16"
subnet1_cidr         = "10.50.1.0/24"
```

---

### 🚀 Run the Lab

```bash
terraform init
terraform plan
terraform apply -auto-approve
```

Then verify the deployment in the Azure Portal.

---

### ⚙️ Optional: Advanced Features

The AVM module also supports:

* Multiple subnets
* NSG and route table associations
* DDoS protection plans
* Diagnostic settings to Log Analytics
* Locks, RBAC, tags, and more

Example of adding another subnet:

```hcl
subnets = {
  "subnet1" = {
    name             = "subnet1"
    address_prefixes = [var.subnet1_cidr]
  },
  "app" = {
    name             = "app"
    address_prefixes = ["10.50.2.0/24"]
  }
}
```

---

### 📊 Build Your Own vs Use AVM

| Option           | Pros                                                 | Trade-offs                               |
| ---------------- | ---------------------------------------------------- | ---------------------------------------- |
| Your Own Module  | Full control, minimal surface area                   | More time and maintenance responsibility |
| Azure AVM Module | Microsoft-backed, rich features, consistent patterns | Complexity, many variables               |

---

### ✅ Naming Tip

> Use unique names for everything!
> Example: `vnet-avm-vs-20250717` to avoid clashes in shared environments.

---

### 📚 Learn More

* [[AVM VNet module on Terraform Registry](https://registry.terraform.io/modules/Azure/avm-res-network-virtualnetwork/azurerm/latest)](https://registry.terraform.io/modules/Azure/avm-res-network-virtualnetwork/azurerm/latest)
* [[Azure Verified Modules overview](https://learn.microsoft.com/en-us/azure/developer/terraform/azure-verified-modules-overview)](https://learn.microsoft.com/en-us/azure/developer/terraform/azure-verified-modules-overview)

---


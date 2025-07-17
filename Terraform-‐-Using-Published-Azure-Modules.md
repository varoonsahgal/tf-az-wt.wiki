<html><head></head><body><p>Here’s an <strong>add-on lab exercise</strong> that teaches you how to use a <strong>published Azure module from the Terraform Registry</strong>, including:</p>
<ul>
<li>
<p>✅ Step-by-step instructions</p>
</li>
<li>
<p>🧠 Why teams use prebuilt modules instead of writing their own</p>
</li>
<li>
<p>⚠️ Key reminders on when this is a good or bad idea</p>
</li>
</ul>
<hr>
<h3>🧪 <strong>Bonus Lab: Using a Public Azure VNet Module from Terraform Registry</strong></h3>
<h4>🎯 <strong>Objective</strong></h4>
<ul>
<li>
<p>Learn how to use a published module from the Terraform Registry</p>
</li>
<li>
<p>Understand trade-offs between using <strong>official/prebuilt modules</strong> vs. <strong>custom-built ones</strong></p>
</li>
</ul>
<hr>
<h3>📚 <strong>Background: Why Use Published Modules?</strong></h3>
<p>Instead of building every module from scratch, Terraform lets you pull <strong>well-tested, documented modules</strong> from the <a href="https://registry.terraform.io/">Terraform Registry</a>. These modules are:</p>
<ul>
<li>
<p>✅ Faster to implement</p>
</li>
<li>
<p>✅ Often maintained by experts (e.g., Microsoft, community, or HashiCorp)</p>
</li>
<li>
<p>✅ Include examples and default best practices</p>
</li>
</ul>
<p>You may use them to:</p>
<ul>
<li>
<p>Save time</p>
</li>
<li>
<p>Promote consistency across projects</p>
</li>
<li>
<p>Avoid re-inventing the wheel</p>
</li>
</ul>
<p>However, be cautious of:</p>
<ul>
<li>
<p>✋ Vendor lock-in or complexity</p>
</li>
<li>
<p>🧪 Overhead for unused features</p>
</li>
<li>
<p>🔐 Auditing the code before production use</p>
</li>
</ul>
<hr>
<h3>🗂 Folder Structure</h3>
<pre><code>vnet-module-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
</code></pre>
<hr>
<h3>🔧 Step-by-Step Instructions</h3>
<h4>1. Create <code inline="">main.tf</code></h4>
<pre><code class="language-hcl">terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~&gt; 3.0"
    }
  }

  required_version = "&gt;= 1.4"
}

provider "azurerm" {
  features {}
  subscription_id = "your-subscription-id"  # 👈 Replace
}

module "vnet" {
  source  = "Azure/vnet/azurerm"
  version = "3.5.0"  # You can check for latest on the Registry

  resource_group_name = var.resource_group_name
  address_space       = ["10.0.0.0/16"]
  location            = var.location
  subnet_prefixes     = ["10.0.1.0/24"]
  subnet_names        = ["subnet1"]
}
</code></pre>
<h4>2. Create <code inline="">variables.tf</code></h4>
<pre><code class="language-hcl">variable "resource_group_name" {
  type        = string
  description = "Name of the resource group where the VNet will be deployed"
}

variable "location" {
  type        = string
  default     = "eastus"
  description = "Azure region"
}
</code></pre>
<h4>3. Create <code inline="">terraform.tfvars</code></h4>
<pre><code class="language-hcl">resource_group_name = "my-vnet-lab-rg"  # 👈 Use a unique name!
</code></pre>
<hr>
<h3>🚀 Run the Lab</h3>
<pre><code class="language-bash">terraform init
terraform plan
terraform apply
</code></pre>
<hr>
<h3>✅ Reminder</h3>
<blockquote>
<p>⚠️ You must create the resource group <strong>before running this module</strong>, or you’ll get an error. You can do it manually, or use a module like the one from the earlier lab.</p>
</blockquote>
<hr>
<h3>🧠 Takeaways</h3>

Option | Pros | Cons
-- | -- | --
Build your own module | Full control, minimal dependencies | Time-consuming, must maintain it yourself
Use registry module | Faster, often community-tested, saves effort | Might include extra config, less flexible sometimes


<hr>
<h3>📦 Terraform Registry Reference</h3>
<p>You can browse published modules here:<br>
👉 <a href="https://registry.terraform.io/modules/Azure/vnet/azurerm/latest">https://registry.terraform.io/modules/Azure/vnet/azurerm/latest</a></p>
<hr>
<p>Let me know if you'd like to pair this with a lab where students <strong>compare a public module to their own implementation</strong>, or <strong>extend this module by wrapping it</strong> in a custom module.</p></body></html>Here’s an **add-on lab exercise** that teaches students how to use a **published Azure module from the Terraform Registry**, including:

* ✅ Step-by-step instructions
* 🧠 Why teams use prebuilt modules instead of writing their own
* ⚠️ Key reminders on when this is a good or bad idea

---

### 🧪 **Bonus Lab: Using a Public Azure VNet Module from Terraform Registry**

#### 🎯 **Objective**

* Learn how to use a published module from the Terraform Registry
* Understand trade-offs between using **official/prebuilt modules** vs. **custom-built ones**

---

### 📚 **Background: Why Use Published Modules?**

Instead of building every module from scratch, Terraform lets you pull **well-tested, documented modules** from the [[Terraform Registry](https://registry.terraform.io/)](https://registry.terraform.io/). These modules are:

* ✅ Faster to implement
* ✅ Often maintained by experts (e.g., Microsoft, community, or HashiCorp)
* ✅ Include examples and default best practices

You may use them to:

* Save time
* Promote consistency across projects
* Avoid re-inventing the wheel

However, be cautious of:

* ✋ Vendor lock-in or complexity
* 🧪 Overhead for unused features
* 🔐 Auditing the code before production use

---

### 🗂 Folder Structure

```
vnet-module-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
```

---

### 🔧 Step-by-Step Instructions

#### 1. Create `main.tf`

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }

  required_version = ">= 1.4"
}

provider "azurerm" {
  features {}
  subscription_id = "your-subscription-id"  # 👈 Replace
}

module "vnet" {
  source  = "Azure/vnet/azurerm"
  version = "3.5.0"  # You can check for latest on the Registry

  resource_group_name = var.resource_group_name
  address_space       = ["10.0.0.0/16"]
  location            = var.location
  subnet_prefixes     = ["10.0.1.0/24"]
  subnet_names        = ["subnet1"]
}
```

#### 2. Create `variables.tf`

```hcl
variable "resource_group_name" {
  type        = string
  description = "Name of the resource group where the VNet will be deployed"
}

variable "location" {
  type        = string
  default     = "eastus"
  description = "Azure region"
}
```

#### 3. Create `terraform.tfvars`

```hcl
resource_group_name = "my-vnet-lab-rg"  # 👈 Use a unique name!
```

---

### 🚀 Run the Lab

```bash
terraform init
terraform plan
terraform apply
```

---

### ✅ Reminder

> ⚠️ You must create the resource group **before running this module**, or you’ll get an error. You can do it manually, or use a module like the one from the earlier lab.

---

### 🧠 Takeaways

| Option                    | Pros                                         | Cons                                                |
| ------------------------- | -------------------------------------------- | --------------------------------------------------- |
| **Build your own module** | Full control, minimal dependencies           | Time-consuming, must maintain it yourself           |
| **Use registry module**   | Faster, often community-tested, saves effort | Might include extra config, less flexible sometimes |

---

### 📦 Terraform Registry Reference

You can browse published modules here:
👉 [https://registry.terraform.io/modules/Azure/vnet/azurerm/latest](https://registry.terraform.io/modules/Azure/vnet/azurerm/latest)

---


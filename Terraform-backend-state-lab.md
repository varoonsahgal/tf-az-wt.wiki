<html><head></head><body><p><strong>Here's a hands-on Terraform lab</strong> to show you how to configure <strong>non-local state</strong> using <strong>Azure Blob Storage</strong> as a backend. 

</p>
<hr>
<h2>🧪 Lab: Using Azure Blob Storage for Remote State in Terraform</h2>
<h3>✅ Objective</h3>
<p>Students will:</p>
<ul>
<li>
<p>Provision an Azure resource group and storage account using Terraform.</p>
</li>
<li>
<p>Configure a <strong>backend</strong> using Azure Blob Storage to manage <strong>remote state</strong>.</p>
</li>
<li>
<p>Use a <strong>unique prefix</strong> per student to avoid collisions.</p>
</li>
<li>
<p>Validate the backend by running <code inline="">terraform plan</code> and <code inline="">terraform apply</code>.</p>
</li>
</ul>
<hr>
<h3>🧱 Prerequisites</h3>
<ul>
<li>
<p>Azure CLI installed &amp; logged in: <code inline="">az login</code></p>
</li>
<li>
<p>Terraform installed (v1.3+ recommended)</p>
</li>
<li>
<p>A pre-created resource group <strong>(optional: <code inline="">state-rg</code>)</strong> and storage account <strong>(optional)</strong> for shared backend setup – or students can create their own.</p>
</li>
<li>
<p><a href="https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs">Terraform Azure Provider Docs</a></p>
</li>
</ul>
<hr>
<h3>📁 File Structure</h3>
<pre><code>remote-state-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── backend.tf
</code></pre>
<hr>
<h3>🧾 Instructions</h3>
<blockquote>
<p>📌 Use your initials or unique ID as a prefix to avoid name conflicts<br>
e.g., <code inline="">vs-remote-tfstate</code>, <code inline="">js-remote-tfstate</code></p>
</blockquote>
<hr>
<h3>1️⃣ Step 1: Setup Variables</h3>
<h4><code inline="">variables.tf</code></h4>
<pre><code class="language-hcl">variable "location" {
  description = "Azure region"
  default     = "eastus"
}

variable "unique_prefix" {
  description = "A unique prefix per student (e.g., initials)"
  type        = string
}
</code></pre>
<h4><code inline="">terraform.tfvars</code> (students will modify this)</h4>
<pre><code class="language-hcl">unique_prefix = "vs"
</code></pre>
<hr>
<h3>2️⃣ Step 2: Create Azure Resources for Remote State</h3>
<h4><code inline="">main.tf</code></h4>
<pre><code class="language-hcl">provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "${var.unique_prefix}-tfstate-rg"
  location = var.location
}

resource "azurerm_storage_account" "sa" {
  name                     = "${var.unique_prefix}tfstateacct"
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_storage_container" "container" {
  name                  = "tfstate"
  storage_account_name  = azurerm_storage_account.sa.name
  container_access_type = "private"
}
</code></pre>
<blockquote>
<p>📝 Storage account names must be globally unique and lowercase (max 24 characters).</p>
</blockquote>
<hr>
<h3>3️⃣ Step 3: Configure Remote State</h3>
<p>Create a new file:</p>
<h4><code inline="">backend.tf</code></h4>
<pre><code class="language-hcl">terraform {
  backend "azurerm" {
    resource_group_name  = "&lt;TO_BE_REPLACED&gt;"
    storage_account_name = "&lt;TO_BE_REPLACED&gt;"
    container_name       = "tfstate"
    key                  = "&lt;TO_BE_REPLACED&gt;.tfstate"
  }
}
</code></pre>
<p>After applying the initial resources, replace the <code inline="">&lt;TO_BE_REPLACED&gt;</code> fields with actual values based on your unique prefix.</p>
<p>Example:</p>
<pre><code class="language-hcl">terraform {
  backend "azurerm" {
    resource_group_name  = "vs-tfstate-rg"
    storage_account_name = "vstfstateacct"
    container_name       = "tfstate"
    key                  = "vs-terraform.tfstate"
  }
}
</code></pre>
<p>Then reinitialize Terraform:</p>
<pre><code class="language-bash">terraform init -reconfigure
</code></pre>
<hr>
<h3>4️⃣ Step 4: Plan and Apply</h3>
<pre><code class="language-bash">terraform plan
terraform apply -auto-approve
</code></pre>
<hr>
<h3>🧹 Clean Up</h3>
<pre><code class="language-bash">terraform destroy -auto-approve
</code></pre>
<p>Then manually delete the <code inline="">.terraform</code> directory if needed:</p>
<pre><code class="language-bash">rm -rf .terraform*
</code></pre>
<hr>
<h3>🧠 Key Takeaways</h3>

Concept | Value
-- | --
Remote State | Centralized state tracking for collaboration
Unique Prefixes | Prevent naming collisions across students
backend block | Defined in backend.tf and not interpolated
State file | Stored in Azure Blob container securely
terraform init | Reinitializes with new backend config


<hr>
<p>Would you like me to generate a version where <strong>you pre-provide the backend storage</strong>, and students only <strong>consume it</strong>, using a pre-configured <code inline="">terraform.tfbackend</code> file?</p></body></html>Here’s a **hands-on Terraform lab** to teach students how to configure **non-local state** using **Azure Blob Storage** as a backend. This lab will enforce unique naming conventions so that **multiple students can run it simultaneously** without conflict.

---

## 🧪 Lab: Using Azure Blob Storage for Remote State in Terraform

### ✅ Objective

Students will:

* Provision an Azure resource group and storage account using Terraform.
* Configure a **backend** using Azure Blob Storage to manage **remote state**.
* Use a **unique prefix** per student to avoid collisions.
* Validate the backend by running `terraform plan` and `terraform apply`.

---

### 🧱 Prerequisites

* Azure CLI installed & logged in: `az login`
* Terraform installed (v1.3+ recommended)
* A pre-created resource group **(optional: `state-rg`)** and storage account **(optional)** for shared backend setup – or students can create their own.
* [[Terraform Azure Provider Docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)

---

### 📁 File Structure

```
remote-state-lab/
├── main.tf
├── variables.tf
├── terraform.tfvars
└── backend.tf
```

---

### 🧾 Instructions

> 📌 Use your initials or unique ID as a prefix to avoid name conflicts
> e.g., `vs-remote-tfstate`, `js-remote-tfstate`

---

### 1️⃣ Step 1: Setup Variables

#### `variables.tf`

```hcl
variable "location" {
  description = "Azure region"
  default     = "eastus"
}

variable "unique_prefix" {
  description = "A unique prefix per student (e.g., initials)"
  type        = string
}
```

#### `terraform.tfvars` (students will modify this)

```hcl
unique_prefix = "vs"
```

---

### 2️⃣ Step 2: Create Azure Resources for Remote State

#### `main.tf`

```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "${var.unique_prefix}-tfstate-rg"
  location = var.location
}

resource "azurerm_storage_account" "sa" {
  name                     = "${var.unique_prefix}tfstateacct"
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_storage_container" "container" {
  name                  = "tfstate"
  storage_account_name  = azurerm_storage_account.sa.name
  container_access_type = "private"
}
```

> 📝 Storage account names must be globally unique and lowercase (max 24 characters).

---

### 3️⃣ Step 3: Configure Remote State

Create a new file:

#### `backend.tf`

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "<TO_BE_REPLACED>"
    storage_account_name = "<TO_BE_REPLACED>"
    container_name       = "tfstate"
    key                  = "<TO_BE_REPLACED>.tfstate"
  }
}
```

After applying the initial resources, replace the `<TO_BE_REPLACED>` fields with actual values based on your unique prefix.

Example:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "vs-tfstate-rg"
    storage_account_name = "vstfstateacct"
    container_name       = "tfstate"
    key                  = "vs-terraform.tfstate"
  }
}
```

Then reinitialize Terraform:

```bash
terraform init -reconfigure
```

---

### 4️⃣ Step 4: Plan and Apply

```bash
terraform plan
terraform apply -auto-approve
```

---

### 🧹 Clean Up

```bash
terraform destroy -auto-approve
```

Then manually delete the `.terraform` directory if needed:

```bash
rm -rf .terraform*
```

---

### 🧠 Key Takeaways

| Concept          | Value                                        |
| ---------------- | -------------------------------------------- |
| Remote State     | Centralized state tracking for collaboration |
| Unique Prefixes  | Prevent naming collisions across students    |
| `backend` block  | Defined in `backend.tf` and not interpolated |
| State file       | Stored in Azure Blob container securely      |
| `terraform init` | Reinitializes with new backend config        |

---


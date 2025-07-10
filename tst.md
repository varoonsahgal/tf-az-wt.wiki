Got it! Here's a **student version** of the lab with **step-by-step instructions**, **hints**, and **solutions hidden inside collapsible sections** — ideal for pasting into a **GitHub Wiki page**. This version *does not* include the full solution up front.

---

# 💻 Lab: Create a Virtual Network and Virtual Machine in Azure with Terraform

## 🎯 Objective

Use Terraform to provision:

* An Azure Resource Group
* A Virtual Network with a Subnet
* A Public IP and Network Interface
* A Linux Virtual Machine (no login access required)

> ⚠️ This lab is focused on **provisioning only** — you will **not connect** to the VM.

---

## 🧰 Prerequisites

* Azure CLI installed & logged in (`az login`)
* Terraform installed: [https://developer.hashicorp.com/terraform/downloads](https://developer.hashicorp.com/terraform/downloads)
* A code editor like VS Code

---

## 📁 Suggested File Structure

```bash
terraform-vm-vnet-lab/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars (optional)
```

---

## ✅ Step-by-Step Instructions

---

### ✅ Step 1: Define the Azure Provider

> 🧠 Use the `azurerm` provider and enable features.

<details>
<summary>💡 Hint</summary>

Use the `provider` block from [[this page](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs).

</details>

<details>
<summary>✅ Solution</summary>

```hcl
provider "azurerm" {
  features {}
}
```

</details>

---

### ✅ Step 2: Create a Resource Group

> 🔧 Define a new resource group using a variable for its name and location.

<details>
<summary>💡 Hint</summary>

Use the `azurerm_resource_group` resource.
[[Resource Group docs](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group)](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group)

</details>

<details>
<summary>✅ Solution</summary>

```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.resource_group
  location = var.location
}
```

</details>

---

### ✅ Step 3: Create a Virtual Network and Subnet

> 🔧 Define a VNet and a subnet inside it.

<details>
<summary>💡 Hint</summary>

Use CIDRs like:

* VNet: `10.0.0.0/16`
* Subnet: `10.0.1.0/24`
  Make sure the subnet links to the VNet.

</details>

<details>
<summary>✅ Solution</summary>

```hcl
resource "azurerm_virtual_network" "vnet" {
  name                = var.vnet_name
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

```hcl
resource "azurerm_subnet" "subnet" {
  name                 = var.subnet_name
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

</details>

---

### ✅ Step 4: Create a Public IP and NIC

> 🌐 Define a Public IP address and a Network Interface that connects to your subnet.

<details>
<summary>💡 Hint</summary>

Use `azurerm_public_ip` and `azurerm_network_interface`.
Attach the public IP to the NIC.

</details>

<details>
<summary>✅ Solution</summary>

```hcl
resource "azurerm_public_ip" "public_ip" {
  name                = "${var.vm_name}-ip"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  allocation_method   = "Dynamic"
}
```

```hcl
resource "azurerm_network_interface" "nic" {
  name                = "${var.vm_name}-nic"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.public_ip.id
  }
}
```

</details>

---

### ✅ Step 5: Create a Linux Virtual Machine (No SSH or Password)

> 🖥️ Deploy a VM using the Ubuntu image. No need to connect to it.

<details>
<summary>💡 Hint</summary>

Use `disable_password_authentication = true`
Include a `source_image_reference` block with:

* Publisher: `"Canonical"`
* Offer: `"UbuntuServer"`
* SKU: `"18.04-LTS"`

</details>

<details>
<summary>✅ Solution</summary>

```hcl
resource "azurerm_linux_virtual_machine" "vm" {
  name                = var.vm_name
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  size                = "Standard_B1s"

  admin_username = "azureuser"
  disable_password_authentication = true

  network_interface_ids = [
    azurerm_network_interface.nic.id,
  ]

  source_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "18.04-LTS"
    version   = "latest"
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
    name                 = "${var.vm_name}-osdisk"
  }
}
```

</details>

---

### ✅ Step 6: Output the Public IP

> 🖨️ Print the public IP after deployment.

<details>
<summary>💡 Hint</summary>

Use the `output` block in a new file `outputs.tf`.

</details>

<details>
<summary>✅ Solution</summary>

```hcl
output "public_ip_address" {
  value = azurerm_public_ip.public_ip.ip_address
}
```

</details>

---

### ✏️ Variables

Create `variables.tf` to hold inputs.

<details>
<summary>💡 Hint</summary>

Define variables like `location`, `resource_group`, `vm_name`, etc.

</details>

<details>
<summary>✅ Sample</summary>

```hcl
variable "location" {
  default = "eastus"
}

variable "resource_group" {
  default = "student-rg"
}

variable "vnet_name" {
  default = "student-vnet"
}

variable "subnet_name" {
  default = "student-subnet"
}

variable "vm_name" {
  default = "student-vm"
}
```

</details>

---

## 🚀 Run It!

From the project folder, run:

```bash
terraform init
terraform plan
terraform apply
```

Type `yes` to confirm and deploy.

---

## 📘 Azure Docs

* [azurerm\_linux\_virtual\_machine](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_virtual_machine)
* [azurerm\_virtual\_network](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network)
* [azurerm\_subnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet)

---

Let me know if you want this published as a GitHub repo or markdown file too.
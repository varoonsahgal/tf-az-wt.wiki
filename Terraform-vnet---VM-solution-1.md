Solution! Here's a **minimal, self-contained Terraform example** that provisions:

* A **Resource Group**
* A **Virtual Network**
* A **Subnet**
* A **Network Interface**
* A **Linux Virtual Machine**

NOTE THAT YOU WOULD HAVE TO CHANGE THE NAMES TO SOMETHING UNIQUE OTHERWISE YOU WILL RUN INTO NAMING CONFLICTS

All the code is broken into logical `.tf` files that you can organize in your Terraform project:

---

### 📁 `main.tf`

```hcl
provider "azurerm" {
  features {}
  subscription_id = "d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc"
}

resource "azurerm_resource_group" "main" {
  name     = "myTFResourceGroup"
  location = "eastus"
}

resource "azurerm_virtual_network" "main" {
  name                = "myTFVNet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
}

resource "azurerm_subnet" "main" {
  name                 = "myTFSubnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_network_interface" "main" {
  name                = "myTFNIC"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name

  ip_configuration {
    name                          = "myIPConfig"
    subnet_id                     = azurerm_subnet.main.id
    private_ip_address_allocation = "Dynamic"
  }
}

resource "azurerm_linux_virtual_machine" "main" {
  name                = "myTFVM"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  size                = "Standard_B1s"
  admin_username      = "azureuser"
  network_interface_ids = [
    azurerm_network_interface.main.id,
  ]
  admin_password = "P@ssword1234!"
  disable_password_authentication = false


  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
    name                 = "myosdisk"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "18.04-LTS"
    version   = "latest"
  }
}
```

---

### 📁 `variables.tf` (Optional)

You can optionally add this to parameterize your config:

```hcl
variable "location" {
  default = "eastus"
}

variable "admin_password" {
  description = "Admin password for the VM"
  type        = string
  sensitive   = true
}
```

Then update `main.tf` to use these if desired.

---

### 📁 `outputs.tf` (Optional)

```hcl
output "vm_private_ip" {
  value = azurerm_network_interface.main.private_ip_address
}

output "vm_id" {
  value = azurerm_linux_virtual_machine.main.id
}
```

---

### ✅ How to Run

1. Save files in a folder.
2. Run:

```sh
terraform init
terraform plan
terraform apply
```


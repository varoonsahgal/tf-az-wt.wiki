---

## 💻 **Lab: Terraform Import in Azure**

### 🎯 **Objective**

Learn how to handle a resource **manually created in the Azure Portal** and **import it into Terraform state**.

### 🧰 **Pre-requisites**

* An Azure subscription with Contributor access
* Terraform installed locally or in Cloud Shell
* Azure CLI installed and authenticated via `az login`

---

## 🧪 **Lab Setup and Steps**

### 1️⃣ Create a working directory

```bash
mkdir tf-import-lab
cd tf-import-lab
touch main.tf
```

---

### 2️⃣ Paste this minimal configuration in `main.tf`

```hcl
provider "azurerm" {
  features {}
  subscription_id = "d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc"

}

resource "azurerm_resource_group" "lab_rg" {
  name     = "varoon-tf-lab-rg"
  location = "eastus"
}
```

> ⚠️ **Change the resource group name to something unique.**

---

### 3️⃣ Initialize and apply

```bash
terraform init
terraform plan
terraform apply -auto-approve
```

✅ Your Terraform-created resource group is now in Azure and in the state file.

---

### 4️⃣ Create a second **resource group manually** in the [Azure Portal](https://portal.azure.com/)

1. Go to the [Azure Portal](https://portal.azure.com/)
2. Create a new Resource Group named something like:

   ```
   varoon-console-rg
   ```
3. Choose the same location (`eastus`) and **no need to add any resources inside it**.

---

### 5️⃣ Run `terraform state list`

You’ll only see:

```
azurerm_resource_group.lab_rg
```

---

### 6️⃣ Now try importing the console-created RG — **but do it wrong**

```bash
terraform import azurerm_resource_group.console /subscriptions/<SUB_ID>/resourceGroups/varoon-console-rg
```

❌ You'll get an error like:

```
Cannot import non-existent resource configuration: azurerm_resource_group.console
```

---

### 7️⃣ Fix the error by adding the correct block to `main.tf`

Update your `main.tf` with this additional block:

```hcl
resource "azurerm_resource_group" "console" {
  name     = "varoon-console-rg"
  location = "eastus"
}
```

---

### 8️⃣ Re-run the import

```bash
terraform import azurerm_resource_group.console /subscriptions/<SUB_ID>/resourceGroups/varoon-console-rg
```

✅ This time it should succeed.

---

### 9️⃣ Verify the state

```bash
terraform state list
```

You should now see:

```
azurerm_resource_group.console
azurerm_resource_group.lab_rg
```

---

## 🧠 **Key Takeaways**

* Terraform **must have a corresponding resource block** before you import.
* Importing allows Terraform to manage resources **not originally created** with Terraform.
* You should **never manually edit the `.tfstate`** file — use `terraform import`.

---

## 🏁 Bonus Challenge (Optional)

Delete one of the imported resources in the Azure Portal (e.g., `varoon-console-rg`) and run:

```bash
terraform plan
```

👉 You'll see Terraform wants to **recreate** the deleted resource — this shows how Terraform ensures desired state consistency.

---

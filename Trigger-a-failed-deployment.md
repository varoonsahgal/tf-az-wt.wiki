We want to **intentionally trigger a failed deployment** so the **Activity Log–based alert** fires.

Here are a few safe and easy ways to simulate a failure in a Terraform pipeline that will generate a **failed `Write` event** in Azure Activity Logs — without damaging anything important.

---

## ✅ Goal

> Cause a failed **write operation** in Azure Resource Manager (ARM) within the resource group scope, so that the **alert on `Status == Failed`** is triggered.

---

## ✅ Option 1: Force an Invalid Terraform Resource

🧪 **Modify the Terraform code to introduce a fake resource type**

```hcl
resource "azurerm_fake_resource" "test" {
  name = "fail-me"
}
```

✅ Result:

* Terraform will attempt to deploy an invalid resource
* ARM will reject it → logs a `Write` failure in the resource group
* Alert rule will trigger (if set to monitor that RG)

<details>
<summary>🔥 Real Error Example</summary>

```
│ Error: Invalid resource type
│
│   on main.tf line 12, in resource "azurerm_fake_resource" "test":
│   12: resource "azurerm_fake_resource" "test" {
│
│ The provider doesn't support resource type "azurerm_fake_resource".
```

</details>

---

## ✅ Option 2: Create a Naming Conflict

🧪 **Try to create a resource that already exists manually**

For example:

* Manually create a Storage Account in the Azure Portal named `mytfstorageacct123`
* Then try to create the same in Terraform

```hcl
resource "azurerm_storage_account" "conflict" {
  name                     = "mytfstorageacct123"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

✅ Result:

* Azure returns a `409 Conflict`
* Activity Log records a failed `Write` in the RG
* Alert is triggered

---

## ✅ Option 3: Use Incorrect Parameters

🧪 Example: Deploy a VM size that’s not available in your region:

```hcl
resource "azurerm_linux_virtual_machine" "fail_vm" {
  name                = "fail-vm"
  size                = "Standard_D999_v999" # Invalid size
  ...
}
```

✅ Result:

* Azure throws `InvalidParameter` or `SkuNotAvailable`
* Triggers an Activity Log failure

---

## ✅ Option 4: Delete a Resource Manually, Then Re-Apply Without Refresh

If you:

1. Delete a resource from the Azure Portal (e.g., a subnet)
2. Re-run `terraform apply` without `terraform refresh`

Terraform tries to update something that no longer exists → fails → logs a failed write.

---

## ✅ How to Confirm It Worked

1. Go to **Azure Portal > Monitor > Activity Log**
2. Filter by:

   * Scope: your resource group
   * Status: `Failed`
   * Time: last 30 minutes

You should see:

* **Operation name**: `Microsoft.Resources/deployments/write`
* **Status**: Failed
* **Caller**: the DevOps service principal

---

## ✅ TL;DR — Easiest Safe Trigger 

```hcl
# Purposely invalid resource type
resource "azurerm_fake_resource" "fail" {
  name = "fail-me"
}
```

1. Add this to `main.tf`
2. Run the pipeline
3. Alert on `Write` failures will trigger within 1–2 minutes

---

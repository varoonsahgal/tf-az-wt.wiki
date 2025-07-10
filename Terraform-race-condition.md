Try running this code:

```
resource "azurerm_resource_group" "rg" {
  name     = "my-rg"
  location = "eastus"
}

resource "azurerm_storage_account" "storage" {
  name                     = "mystorageacct1234"
  location                 = "eastus"
  resource_group_name      = "my-rg" # hardcoded instead of referencing `azurerm_resource_group.rg.name`
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```
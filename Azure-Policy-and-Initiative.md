# 🎓 Lab: Enforcing Compliance with Azure Policy and Initiatives

## 🎯 Objective

Learn how to:
- Use **Azure Policy** to enforce rules on Terraform-deployed resources (e.g., naming, location, tags)
- Use **Initiatives** to group policies into a reusable set
- Simulate a **policy violation** and observe the enforcement

---

## 📘 Background Concepts

| Concept          | Description |
|------------------|-------------|
| **Azure Policy** | A rule that governs resource configurations (e.g., allowed locations) |
| **Initiative**   | A collection of policies grouped under one umbrella |
| **Effect types** | `Deny`, `Audit`, `Append`, `Modify`, etc. |

---

## 🛠️ Step-by-Step: Add Azure Policy to Your Terraform Lab

---

### 🧭 Step 1: Assign a Built-in Policy to a Subscription or Resource Group

**Example: Only allow resources in `westus3`**

#### Assignment:

1. Go to **Azure Portal > Policy**
2. Click **Definitions**
3. Search for **“Allowed locations”**
4. Click on the **built-in policy**
5. Click **“Assign”**
6. Scope: your Terraform resource group (e.g., `mytf-rg`)
7. Set allowed value: `westus3`
8. Click **Next > Next > Create**

<details>
<summary>✅ Solution</summary>
You are now enforcing a rule: all new resources in this RG must be deployed to `westus3`. Terraform will now fail if you try `eastus` or `centralus`.
</details>

---

### 🧪 Step 2: Intentionally Break the Rule in Terraform

Modify your Terraform code:

```hcl
resource "azurerm_resource_group" "example" {
  name     = "compliance-test-rg"
  location = "eastus"  # 🚫 Violates the policy
}
```

Then run your DevOps pipeline.

<details> <summary>✅ Expected Result</summary>
Terraform fails with an error from Azure Policy:
│ Error: creating Resource Group: (Name "compliance-test-rg" / Subscription "xxx"): resources.GroupsClient#CreateOrUpdate: 
│ StatusCode=403 -- Original Error: autorest/azure: Service returned an error. 
│ Code="RequestDisallowedByPolicy"
│ Message="Resource 'compliance-test-rg' was disallowed by policy."
</details>


🧩 Step 3: Create an Initiative
Assignment:
Go to Policy > Definitions

Click + Initiative Definition

Name: terraform-governance-baseline

Add the following built-in policies:

Allowed locations

Enforce tag on resource groups

Click Save

Then go to Assignments > Assign Initiative

Scope: your RG or subscription

Parameters:

Tag name: owner

Tag value: student

<details> <summary>✅ Solution</summary> This initiative enforces: - All resources must be in `westus3` - All RGs must have tag `owner=student` </details>

✅ Optional Step 4: Automate Policy Assignment with Terraform
Azure Policy itself can be managed via Terraform! Example:

```
resource "azurerm_policy_assignment" "allowed_locs" {
  name                 = "enforce-westus3"
  scope                = azurerm_resource_group.example.id
  policy_definition_id = "/providers/Microsoft.Authorization/policyDefinitions/xxxx" # Use correct ID
  parameters           = jsonencode({
    listOfAllowedLocations = { value = ["westus3"] }
  })
}
```


| Concept                     | Value                                               |
|----------------------------|-----------------------------------------------------|
| Azure Policy               | Prevents misconfigured resources                    |
| Initiative                 | Groups policies for consistent governance           |
| Terraform + Azure Policy   | Teaches us real-world compliance enforcement        |
| Failure is expected        | Policy failures are good — they show controls work! |

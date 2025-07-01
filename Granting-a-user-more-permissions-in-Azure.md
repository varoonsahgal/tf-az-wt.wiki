
---

## ✅ GOAL: Give a user more permissions (e.g., Reader or Contributor role)

### Example: Grant "Contributor" access to a user on a **subscription**.

---

## 🌐 **Option 1: [Azure Portal](https://portal.azure.com/) (GUI)**

### Step-by-step:

1. **Sign in** to the [Azure Portal](https://portal.azure.com)

2. In the left menu, click on **"Subscriptions"**

3. Click the subscription where you want to grant access
   *(You can also assign at the resource group or resource level — same process.)*

4. In the subscription menu, click **"Access control (IAM)"**

5. Click **"+ Add" > "Add role assignment"**

6. In the "Role" tab:

   * Select a role (e.g., **Contributor**, **Reader**, **Owner**, or a custom role)
   * Click **Next**

7. In the "Members" tab:

   * Choose **User, group, or service principal**
   * Click **+ Select members**
   * Search and select the **user’s name or email**
   * Click **Select**

8. Click **Next** → then **Review + assign**

✅ Done! The user now has the role you selected.

---

## 💻 **Option 2: Azure CLI**

### Prerequisites:

* Azure CLI installed (`az --version`)
* Logged in (`az login`)
* You know:

  * User's email
  * Role name (e.g., `Contributor`)
  * Subscription ID

### Commands:

```bash
# Set variables
USER_EMAIL="user@example.com"
ROLE="Contributor"
SUBSCRIPTION_ID="your-subscription-id"

# Get the user object ID
USER_ID=$(az ad user show --id $USER_EMAIL --query id -o tsv)

# Assign role
az role assignment create \
  --assignee-object-id $USER_ID \
  --role "$ROLE" \
  --scope "/subscriptions/$SUBSCRIPTION_ID"
```

✅ Done! This assigns the Contributor role to the user for the subscription.

---

## 🧠 Notes

* You can also assign roles at:

  * **Resource group** scope: `/subscriptions/<id>/resourceGroups/<name>`
  * **Specific resource**: `/subscriptions/<id>/resourceGroups/<group>/providers/Microsoft.Compute/virtualMachines/<vm-name>`
* Roles like:

  * `Reader`: View only
  * `Contributor`: Full control except IAM
  * `Owner`: Full control including IAM (use with caution)

---

Would you like to see how to create a **custom role** or apply this via Terraform or Bicep?
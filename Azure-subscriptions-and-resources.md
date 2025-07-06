Do all resources have to be created under a subscription in Azure?


Yes — **in Azure, all resources must be created under a subscription**.

Also remember: All resources must be part of a Resource Group.  A Resource Group is a logical container for Azure resources. It helps you organize, manage, and control access to a collection of resources that usually share the same lifecycle.

---

### 📦 Why?

A **subscription** is the fundamental billing and access boundary in Azure. It defines:

* **Where your resources live**
* **Who can access them (via RBAC)**
* **What limits and quotas apply**
* **How you're billed**

---

### 🧩 Resource Hierarchy in Azure

```
Tenant (Directory)
  └── Subscription
        └── Resource Group
              └── Resources (VMs, Storage, Web Apps, etc.)
```

So when you create a resource (like a VM or storage account), it **must belong to:**

1. A **resource group**
2. That resource group must be in a **subscription**
3. That subscription must be part of a **tenant**

---

### ⚠️ You Cannot:

* Create a resource without a subscription.
* Move a resource across subscriptions unless explicitly supported.
* Share a single resource across subscriptions (though cross-subscription access is possible via RBAC).

---

### 🧪 You Can Check Your Subscription Using:

```bash
az account show
```

Or switch it before creating resources:

```bash
az account set -s "<subscription-name-or-id>"
```

---

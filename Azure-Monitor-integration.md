Here’s a **hands-on lab module** to show you how to **create an Azure Monitor alert** for a **Terraform-deployed VM**, specifically watching for:

* 🔥 **High CPU usage** (real-world signal of performance issue)
* ⚠️ Optional: **Activity Log signal** to detect failed deployments


---

## 💻 **Lab: Monitor Your Terraform-Deployed VM with Azure Monitor**

### 🎯 **Objective**

Set up an Azure Monitor alert rule that watches for **high CPU usage** on a virtual machine deployed via Terraform. This alert will help you respond to resource stress or unexpected activity.

---

## 📋 **Prerequisites**

* A working Azure VM deployed via Terraform
* Access to the Azure Portal
* Permissions to create monitoring rules (Contributor or higher)

---

## 🚀 Step 1: Locate Your VM in Azure

> 🔍 Use the Azure Portal to find your VM

📝 Assignment:

* Find the **Resource Group** and **VM name** from your Terraform output or Azure DevOps pipeline

<details>
<summary>✅ Solution</summary>

You can look in:

* `terraform output`
* Azure DevOps logs after `terraform apply`
* Or go to the Azure Portal → Resource Groups → your group → VM

</details>

---

## 📈 Step 2: Create a CPU Alert Rule

> Set up an alert rule for **CPU usage > 80% over 5 minutes**

📝 Assignment:

1. Go to your **VM resource** in the Azure Portal
2. In the left-hand menu, click **"Alerts" → "New Alert Rule"**
3. Set the **scope** (should already be set to your VM)
4. Under **Condition**:

   * Choose **“CPU Percentage”**
   * Set **Signal Logic**:

     * **Operator**: Greater than
     * **Threshold value**: `80`
     * **Aggregation type**: `Average`
     * **Period**: `5 minutes`
5. Under **Action Group**:

   * Click “Create Action Group”
   * Name: `vm-cpu-alert-group`
   * Action Type: `Email` or `Webhook` (e.g., email yourself)
6. Click **Create Alert Rule**

<details>
<summary>✅ Solution (UI Hints)</summary>

* The signal is under "Metrics" → "CPU Percentage"
* The default namespace is "Virtual Machine Host"
* You must provide your email in the action group step

</details>

---

## 🛠 Step 3: Alert on Failed Terraform Deployment (Activity Log)

> You can monitor if someone creates, updates, or fails a deployment to the resource group.

📝 Assignment:

1. Go to **Monitor > Alerts > New Alert Rule**
2. Set **scope** to the Resource Group used by Terraform
3. For **Signal**, choose:

   * Category: **Administrative**
   * Signal: **"Write"**
4. For **Condition**:

   * Choose "Status equals Failed"
5. Create an action group (email/webhook)
6. Save and create the rule

Trigger a failed deployment by following instructions here: https://github.com/varoonsahgal/tf-az-wt/wiki/Trigger-a-failed-deployment

---

## 🧪 Bonus: Trigger the Alert

🧪 Assignment:
Use a **stress test** on your VM to raise CPU load:

SSH into the VM and run:

```bash
sudo apt update && sudo apt install -y stress
stress --cpu 2 --timeout 180
```

Wait a few minutes and check:

* **Monitor → Alerts**
* You should see an alert triggered

<details>
<summary>✅ Solution</summary>

You may receive an email alert like:

> "CPU Percentage on myVM has exceeded 80% for the last 5 minutes."

</details>

---

## 🧠 Key Takeaways

* Azure Monitor can **proactively detect issues** from Terraform-deployed resources
* You can alert on **metrics (e.g., CPU)** or **activity logs (e.g., failed writes)**
* Alerts are tied to **Action Groups**, which define *how* you're notified

---

Next up: https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-Policy-and-Initiative


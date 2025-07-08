Step-by-Step: Set Up Billing for Azure DevOps Pipelines
---

### 🔗 Step 1: Connect Azure DevOps to an Azure Subscription

1. Go to: `https://dev.azure.com/YOURORGNAME`
2. Click **Organization Settings** (bottom left)
3. Select **Billing** under **General**
4. Click **Set up billing**

   * Sign in with your Azure account
   * Choose the Azure **subscription** you want to use - Datacouch in our case (not datacouch 2)
   * Confirm the connection

---

### 💸 Step 2: Purchase Microsoft-Hosted Parallel Jobs

1. Go to **Organization Settings > Parallel jobs**
2. Under **Microsoft-hosted**, click **Buy parallel jobs**
3. Choose how many concurrent jobs you want (e.g., 1 = \~\$40/month)

---

### 🧠 Notes

* Microsoft-hosted jobs are \~\$40/month per parallel job.
* Self-hosted jobs are **free**, but require your own build agent.
* You can **reduce or remove** purchased jobs anytime in the same settings.
* You must be an **Azure subscription Owner** or Contributor to connect billing.

---


<html><head></head><body>
<h3>❓ When You “Buy 1 Parallel Job,” What Are You Actually Getting?</h3>
<p>You’re <strong>not paying per build</strong>, and you’re <strong>not limited by number of jobs per month</strong>. Instead, you're paying for <strong>concurrent capacity</strong>.</p>
<hr>
<h3>✅ What You’re Paying For</h3>
<ul>
<li>
<p><strong>1 parallel job</strong> means:<br>
→ You can run <strong>1 pipeline job at a time</strong> using Microsoft-hosted agents.</p>
</li>
<li>
<p>You can run <strong>as many total jobs as you want</strong> in a month — they’ll just <strong>queue up</strong> if more than one runs at the same time.</p>
</li>
</ul>
<hr>
<h3>🧠 Example</h3>

Scenario | What Happens
-- | --
You bought 1 parallel job | One pipeline runs at a time; others wait in queue.
You bought 2 parallel jobs | Two pipelines can run at the same time.
You have 5 jobs triggered at once and bought 1 parallel job | 1 runs, 4 are queued until capacity is free.


<hr>
<h3>💡 TL;DR</h3>
<blockquote>
<p>You can run <strong>unlimited pipeline jobs per month</strong>, but <strong>only as many at the same time</strong> as the number of parallel jobs you’ve purchased.</p>
</blockquote>
</body></html>

<html><head></head><body>
<hr>
<h1>🛠️ <strong>Student Instructions: Create Your Own Azure App Service for Java</strong></h1>
<h3>🔰 Objective</h3>
<p>Set up an Azure App Service that runs Java apps (WAR files) using Tomcat. Each student will create <strong>uniquely named resources</strong> to avoid naming collisions.</p>
<hr>
<h2>✅ Step 1: Sign in to the Azure Portal</h2>
<ul>
<li>
<p>Visit: <a href="https://portal.azure.com/">https://portal.azure.com</a></p>
</li>
<li>
<p>Log in with your Azure credentials</p>
</li>
</ul>
<hr>
<h2>✅ Step 2: Start Creating a New App Service</h2>
<ol>
<li>
<p>In the search bar at the top, type: <strong>“App Services”</strong></p>
</li>
<li>
<p>Click <strong>"App Services"</strong>, then click the <strong>"+ Create"</strong> button</p>
</li>
</ol>
<hr>
<h2>✅ Step 3: Fill in the App Service Creation Form</h2>

Field | What to Enter
-- | --
Subscription | Select your active Azure subscription
Resource Group | Click "Create new" → enter a unique name like rg-javaapp-<yourname>
Name (App name) | Enter a globally unique name like javaapp-<yourname> (e.g., javaapp-varoon)
Publish | Choose Code
Runtime Stack | Select Java 11
Java web server stack | Select Tomcat 9.0
Operating System | Choose Linux
Region | Choose the region closest to you or as instructed


<p>Encourage students to <strong>replace <code inline="">&lt;yourname&gt;</code> with their actual first name or initials</strong>.</p>
<hr>
<p>Let me know if you'd like to pair this with DevOps pipeline YAML that deploys the WAR file to the app each student creates!</p></body></html>Absolutely! Here's a clear and classroom-ready **step-by-step guide** your students can follow to create their own **Azure App Service** instance for deploying Java `.war` files — with encouragement to use **unique names** to avoid conflicts.

---

# 🛠️ **Student Instructions: Create Your Own Azure App Service for Java**

### 🔰 Objective

Set up an Azure App Service that runs Java apps (WAR files) using Tomcat. Each student will create **uniquely named resources** to avoid naming collisions.

---

## ✅ Step 1: Sign in to the Azure Portal

* Visit: [https://portal.azure.com/](https://portal.azure.com)
* Log in with your Azure credentials

---

## ✅ Step 2: Start Creating a New App Service

1. In the search bar at the top, type: **“App Services”**
2. Click **"App Services"**, then click the **"+ Create"** button

---

## ✅ Step 3: Fill in the App Service Creation Form

| Field                     | What to Enter                                                                       |
| ------------------------- | ----------------------------------------------------------------------------------- |
| **Subscription**          | Select your active Azure subscription                                               |
| **Resource Group**        | Click "Create new" → enter a unique name like `rg-javaapp-<yourname>`               |
| **Name** (App name)       | Enter a **globally unique** name like `javaapp-<yourname>` (e.g., `javaapp-varoon`) |
| **Publish**               | Choose **Code**                                                                     |
| **Runtime Stack**         | Select **Java 11**                                                                  |
| **Java web server stack** | Select **Tomcat 9.0**                                                               |
| **Operating System**      | Choose **Linux**                                                                    |
| **Region**                | Choose the region closest to you or as instructed                                   |

---

## ✅ Step 4: Configure the Hosting Plan

* Leave defaults for the **App Service Plan**
* You may select **Basic (B1)** tier for testing (lowest-cost option that supports WARs)

---

## ✅ Step 5: Review and Create

1. Click **Review + create**
2. Wait for validation, then click **Create**
3. It will take about 1–2 minutes to deploy

---

## ✅ Step 6: Confirm Your App Service Is Ready

After deployment:

* Click **Go to resource**
* You’ll see the App Service dashboard for your app
* Note your **App Service name** — you’ll need it for deployments (e.g., `javaapp-varoon`)

---

## ✅ Optional: Test the Web App URL

Visit: `https://<your-app-name>.azurewebsites.net`

You’ll see the default App Service welcome page until you deploy your own `.war` file.

---

## 📌 Naming Guidelines (Important in Class Settings)

| Resource       | Naming Convention                   | Example             |
| -------------- | ----------------------------------- | ------------------- |
| App Service    | `javaapp-<yourname>`                | `javaapp-varoon`    |
| Resource Group | `rg-javaapp-<yourname>`             | `rg-javaapp-varoon` |
| App Plan       | Auto-named or use `plan-<yourname>` | `plan-varoon`       |

Encourage students to **replace `<yourname>` with their actual first name or initials**.

---

Let me know if you'd like to pair this with DevOps pipeline YAML that deploys the WAR file to the app each student creates!
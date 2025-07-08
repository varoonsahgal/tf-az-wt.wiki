
## 💻 **Lab: Create a Build Pipeline and Publish Artifacts (Classic Mode)**

### 🎯 **Objective**

Create a simple build pipeline in Azure DevOps Classic UI that:

* Clones a GitHub repo
* Builds a basic Node.js app (or any sample)
* Publishes build artifacts

---

## 🧰 **Prerequisites**

### 0. **Read here for diff between Azure DevOps and Azure Portal:**
https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-DevOps-vs-Azure-Portal

Read here on how to setup billing for your pipeline:
https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-DevOps-Pipelines-Billing-Setup


### 1. **Azure DevOps Account Setup**

If you don’t already have an Azure DevOps account:

1. Go to: [https://dev.azure.com/](https://dev.azure.com)
2. Sign in with your Microsoft account (or create one)
3. When prompted, create a new **Azure DevOps Organization**

   * Use a unique name like: `yourname-devops-org`:


<img width="581" alt="Screenshot 2025-07-07 at 7 04 46 PM" src="https://github.com/user-attachments/assets/ca6705eb-8443-4f49-bbb2-419c4cc0b8fb" />


### 2. **Create a New Azure DevOps Project**

1. Inside your DevOps Organization, click **New Project**
2. Name the project: `PipelineDemo`
3. Set **Visibility** to *Private*
4. Click **Create**

### 3. **Enable Classic Editor **

- The Classic Editor is not visible by default. To enable it:

- In the bottom-left corner, click ⚙️ Organization settings

- In the left-hand menu, under Pipelines, click Settings

- Look for the options:

✅ “Disable creation of classic build pipelines”
✅ “Disable creation of classic release pipelines”


- Make sure these options are unchecked
- This will enable the “Use the classic editor” link when creating new build and release pipelines.

<img width="1124" alt="Screenshot 2025-07-07 at 7 20 30 PM" src="https://github.com/user-attachments/assets/187a1307-e3a5-4db2-9c86-6c3f2ee72e83" />


---

## 🌐 **Sample GitHub Repo**

Students can use this public Node.js repo:
👉 [https://github.com/MicrosoftDocs/pipelines-javascript](https://github.com/MicrosoftDocs/pipelines-javascript)

*Fork this to your GitHub account before using it in the pipeline.*

---

## 🚶‍♂️ **Steps**

### **Step 1: Connect GitHub Repo**

1. In Azure DevOps, go to your project.
2. Click on **Pipelines**.
3. Click on the **“Create Pipeline”** button.
4. Choose **“Use the classic editor”** (link at the bottom).
5. Choose **GitHub** as the source.
6. Click Authorize using OAuth.
7. Select your forked repo (pipelines-javascript in this case) and click **Continue**.

---

### **Step 2: Select a Template**

1. On the "Select a template" screen:

   * Choose **Empty Job**
   * Click **Apply**
<img width="1040" alt="Screenshot 2025-07-07 at 7 37 50 PM" src="https://github.com/user-attachments/assets/d7df7790-8a67-4ded-a707-896cb34a5340" />

---

### **Step 3: Configure Agent**

1. In the Pipeline tab:

   * Rename the pipeline to `BuildAndPublish`
   * Choose **Agent pool** as `Azure Pipelines`
   * Agent specification: leave as **windows-latest**

An agent is a worker machine (like a VM) that carries out the instructions defined in your CI/CD pipeline.

---

### **Step 4: Add Build Tasks**

1. Click on **+** next to **Agent Job 1** to add a task.

#### 4.1 Add “npm install”

* Search: `npm`
* Add **npm** task
* Display name: `Install Dependencies`
* Command: `install`

#### 4.2 Add “npm run build”

* Add another **npm** task
* Display name: `Build App`
* Command: `custom`
* Custom command: `run build`

<img width="1014" alt="Screenshot 2025-07-07 at 7 57 35 PM" src="https://github.com/user-attachments/assets/dfd47ab7-02d2-4305-9d86-38433a3e89e8" />

---

### **Step 5: Publish Artifacts**

1. Add task (click on the "+" on Agent job): **Publish Build Artifacts**
2. Display name: `Publish drop`
3. Path to publish: `$(Build.ArtifactStagingDirectory)`
4. Artifact name: `drop`
5. Publish location: **Azure Pipelines**

<img width="917" alt="Screenshot 2025-07-07 at 7 59 47 PM" src="https://github.com/user-attachments/assets/62e4dc06-f1b5-445f-827d-8dc729cc752a" />

---

### **Step 6: Save and Run**

1. Click **Save & Queue > leave all the defaults alone in popup- then click Save & Run**
2. Click **Run** again to start the pipeline

---

## ✅ **What to Verify**

* Each step shows success in the log
* Under **Pipelines > Builds**, you see the completed run
* Click on the build → **Artifacts tab** → You should see the `drop` artifact available to download

---

## 🧠 **Discussion Questions**

1. What is the difference between `npm install` and `npm run build`?
2. Why are artifacts important in a CI/CD pipeline?
3. What changes would you make to this pipeline for a Python or Java project?

---

## 🏁 **Wrap-Up**

You've successfully created a Classic pipeline that:

* Connects to GitHub
* Runs npm commands
* Publishes build artifacts

This sets the stage for deploying those artifacts in a release pipeline later.

---


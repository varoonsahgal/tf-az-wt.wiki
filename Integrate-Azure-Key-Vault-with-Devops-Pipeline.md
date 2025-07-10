<html><head></head><body><p>Here's a <strong>step-by-step guide to integrating Azure Key Vault with Azure DevOps Pipelines using the UI</strong>, so you can securely inject secrets (like Terraform credentials) from Key Vault into your pipeline jobs.</p>
<hr>
<h2>✅ Goal</h2>
<p>Use Azure Key Vault to securely store secrets like <code inline="">ARM_CLIENT_ID</code>, and retrieve them inside an <strong>Azure DevOps Pipeline</strong>, <strong>without hardcoding</strong> or using DevOps Library.</p>
<hr>
<h2>🔐 Part 1: Create and Configure Azure Key Vault (in Azure Portal)</h2>
<h3>Step 1: Create a Key Vault</h3>
<ol>
<li>
<p>Go to <a href="https://portal.azure.com/">Azure Portal</a></p>
</li>
<li>
<p>Search for <strong>Key Vaults</strong></p>
</li>
<li>
<p>Click <strong>Create</strong></p>
<ul>
<li>
<p>Choose your subscription + resource group</p>
</li>
<li>
<p>Give it a name (e.g., <code inline="">myKeyVault</code>)</p>
</li>
<li>
<p>Select a region</p>
</li>
</ul>
</li>
<li>
<p>Click <strong>Review + Create</strong> → then <strong>Create</strong></p>
</li>
</ol>
<hr>
<h3>Step 2: Add Secrets to Key Vault</h3>
<ol>
<li>
<p>Go to your new Key Vault → <strong>Search for Secrets in search bar</strong> → <strong>+ Generate/Import</strong></p>
</li>
<li>
<p>Add secrets one by one:</p>
</li>
</ol>

Secret Name | Example Value
-- | --
ARM-CLIENT-ID | from service principal
ARM-CLIENT-SECRET | from service principal
ARM-SUBSCRIPTION-ID | your Azure subscription ID
ARM-TENANT-ID | from service principal


<img width="947" alt="Screenshot 2025-07-09 at 11 24 33 PM" src="https://github.com/user-attachments/assets/c31ce75b-751b-4986-a57d-f693cafbb66c" />


<blockquote>
<p>💡 Secret <strong>names must match</strong> how you plan to reference them in your YAML pipeline.</p>
</blockquote>
<hr>
<h3>Step 3: Set Access Policy to Allow Azure DevOps Pipeline</h3>
<p>To let the pipeline access secrets:</p>
<ol>
<li>
<p>In the Key Vault → go to <strong>Access Policies</strong></p>
</li>
<li>
<p>Click <strong>+ Create</strong></p>
</li>
<li>
<p>In <strong>Permissions</strong>:</p>
<ul>
<li>
<p><strong>Secret Permissions</strong> → Check <strong>Get</strong></p>
</li>
</ul>
</li>
<li>
<p>Under <strong>Principal</strong>, click <strong>None selected</strong>, and search for:</p>
<ul>
<li>
<p>Either the <strong>Azure DevOps Service Principal</strong> used in your pipeline service connection <strong>(recommended)</strong></p>
</li>
<li>
<p>Or if you're using <strong>Azure DevOps Managed Identity</strong> (e.g., environment resource), search for that identity</p>
</li>
</ul>
</li>
<li>
<p>Click <strong>Add</strong> → then <strong>Save</strong> the policy</p>
</li>
</ol>
<hr>
<h2>🧱 Part 2: Connect Azure Key Vault in Azure DevOps Pipeline (UI)</h2>
<h3>Step 1: Create or Edit a YAML Pipeline</h3>
<ol>
<li>
<p>In Azure DevOps → go to <strong>Pipelines</strong></p>
</li>
<li>
<p>Click <strong>New Pipeline</strong> (or edit an existing one)</p>
</li>
<li>
<p>Select your <strong>GitHub repo</strong></p>
</li>
<li>
<p>Choose <strong>YAML</strong></p>
</li>
<li>
<p>Paste the following:</p>
</li>
</ol>
<pre><code class="language-yaml">trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
- group: tf-secrets  # optional if using Library
- name: TF_VERSION
  value: '1.6.0'

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'terraform-sp-conn'  # 🟡 This is your DevOps Service Connection name
    KeyVaultName: 'myKeyVault'
    SecretsFilter: '*'
    RunAsPreJob: true

- task: TerraformInstaller@1
  inputs:
    terraformVersion: $(TF_VERSION)

- script: |
    terraform init
    terraform plan -out=tfplan
    terraform apply -auto-approve tfplan
  env:
    ARM_CLIENT_ID: $(ARM-CLIENT-ID)
    ARM_CLIENT_SECRET: $(ARM-CLIENT-SECRET)
    ARM_SUBSCRIPTION_ID: $(ARM-SUBSCRIPTION-ID)
    ARM_TENANT_ID: $(ARM-TENANT-ID)
</code></pre>
<blockquote>
<p>🔐 Secrets are automatically injected as environment variables by <code inline="">AzureKeyVault@2</code>.</p>
</blockquote>
<hr>
<h3>Step 2: Ensure Your Service Connection Has Access</h3>
<ol>
<li>
<p>Go to <strong>Project Settings → Service connections</strong></p>
</li>
<li>
<p>Click your <code inline="">terraform-sp-conn</code> (or whatever name you used)</p>
</li>
<li>
<p>Ensure it is:</p>
<ul>
<li>
<p>Scoped to the correct subscription</p>
</li>
<li>
<p><strong>Has permissions to access the Key Vault</strong></p>
<ul>
<li>
<p>If not, <strong>edit your Key Vault access policy</strong> (see above)</p>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h2>✅ What You Achieve</h2>
<ul>
<li>
<p>Secrets never stored in code</p>
</li>
<li>
<p>Managed securely via Key Vault</p>
</li>
<li>
<p>Accessed automatically by Azure DevOps using <code inline="">AzureKeyVault@2</code></p>
</li>
</ul>
<hr>
<p>Would you like a working repo structure or a full diagram for docs?</p></body></html>Absolutely — here's a **step-by-step guide to integrating Azure Key Vault with Azure DevOps Pipelines using the UI**, so you can securely inject secrets (like Terraform credentials) from Key Vault into your pipeline jobs.

---

## ✅ Goal

Use Azure Key Vault to securely store secrets like `ARM_CLIENT_ID`, and retrieve them inside an **Azure DevOps Pipeline**, **without hardcoding** or using DevOps Library.

---

## 🔐 Part 1: Create and Configure Azure Key Vault (in Azure Portal)

### Step 1: Create a Key Vault

1. Go to [[Azure Portal](https://portal.azure.com/)](https://portal.azure.com)
2. Search for **Key Vaults**
3. Click **Create**

   * Choose your subscription + resource group
   * Give it a name (e.g., `myKeyVault`)
   * Select a region
4. Click **Review + Create** → then **Create**

---

### Step 2: Add Secrets to Key Vault

1. Go to your new Key Vault → **Secrets** → **+ Generate/Import**
2. Add secrets one by one:

| Secret Name           | Example Value              |
| --------------------- | -------------------------- |
| `ARM-CLIENT-ID`       | from service principal     |
| `ARM-CLIENT-SECRET`   | from service principal     |
| `ARM-SUBSCRIPTION-ID` | your Azure subscription ID |
| `ARM-TENANT-ID`       | from service principal     |

> 💡 Secret **names must match** how you plan to reference them in your YAML pipeline.

---

### Step 3: Set Access Policy to Allow Azure DevOps Pipeline

To let the pipeline access secrets:

1. In the Key Vault → go to **Access Policies**
2. Click **+ Create**
3. In **Permissions**:

   * **Secret Permissions** → Check **Get**
4. Under **Principal**, click **None selected**, and search for:

   * Either the **Azure DevOps Service Principal** used in your pipeline service connection **(recommended)**
   * Or if you're using **Azure DevOps Managed Identity** (e.g., environment resource), search for that identity
5. Click **Add** → then **Save** the policy

---

## 🧱 Part 2: Connect Azure Key Vault in Azure DevOps Pipeline (UI)

### Step 1: Create or Edit a YAML Pipeline

1. In Azure DevOps → go to **Pipelines**
2. Click **New Pipeline** (or edit an existing one)
3. Select your **GitHub repo**
4. Choose **YAML**
5. Paste the following:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
- group: tf-secrets  # optional if using Library
- name: TF_VERSION
  value: '1.6.0'

steps:
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'terraform-sp-conn'  # 🟡 This is your DevOps Service Connection name
    KeyVaultName: 'myKeyVault'
    SecretsFilter: '*'
    RunAsPreJob: true

- task: TerraformInstaller@1
  inputs:
    terraformVersion: $(TF_VERSION)

- script: |
    terraform init
    terraform plan -out=tfplan
    terraform apply -auto-approve tfplan
  env:
    ARM_CLIENT_ID: $(ARM-CLIENT-ID)
    ARM_CLIENT_SECRET: $(ARM-CLIENT-SECRET)
    ARM_SUBSCRIPTION_ID: $(ARM-SUBSCRIPTION-ID)
    ARM_TENANT_ID: $(ARM-TENANT-ID)
```

> 🔐 Secrets are automatically injected as environment variables by `AzureKeyVault@2`.

---

### Step 2: Ensure Your Service Connection Has Access

1. Go to **Project Settings → Service connections**
2. Click your `terraform-sp-conn` (or whatever name you used)
3. Ensure it is:

   * Scoped to the correct subscription
   * **Has permissions to access the Key Vault**

     * If not, **edit your Key Vault access policy** (see above)

---

## ✅ What You Achieve

* Secrets never stored in code
* Managed securely via Key Vault
* Accessed automatically by Azure DevOps using `AzureKeyVault@2`

---



---

## ✅ Part 1: Add an Approver to Your Environment

### 🔒 Goal: Gate the `terraform apply` step with manual approval using Azure DevOps Environments

### 👣 Steps:

1. **Go to your Azure DevOps project**

   * Navigate to [https://dev.azure.com/](https://dev.azure.com/)

2. **Open Pipelines > Environments**

   * From the left menu: `Pipelines > Environments`

3. **Create a new environment (or reuse one)**

   * Click **"New environment"**
   * Name it: `terraform-prod`
   * Click **"Create"**

4. **Add an approver**

   * In the `terraform-prod` environment view, click **“Approvals and checks”**
   * Click **“+ Add” → "Approvals"**
   * Select your own user or another project member
   * Optionally:

     * Require a comment
     * Set a timeout
   * Click **“Create”** and then **“Save”**

> ✅ Done! Your environment now requires manual approval before deployment can proceed.

---

## ✅ Part 2: Complete Pipeline YAML (With Manual Approval on Apply)

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
  TF_VERSION: '1.6.0'

stages:
# -------- STAGE 1: PLAN --------
- stage: TerraformPlan
  jobs:
  - job: plan
    displayName: 'Terraform Plan'
    steps:
    - task: TerraformInstaller@1
      inputs:
        terraformVersion: $(TF_VERSION)

    - task: AzureCLI@2
      inputs:
        azureSubscription: 'DataCouch (d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc)'
        scriptType: 'bash'
        scriptLocation: 'inlineScript'
        inlineScript: |
          terraform init
          terraform plan -out=tfplan

    - publish: tfplan
      artifact: terraformPlan

# -------- STAGE 2: APPLY (With Approval) --------
- stage: TerraformApply
  displayName: 'Terraform Apply with Manual Approval'
  dependsOn: TerraformPlan
  condition: succeeded()

  jobs:
  - deployment: apply
    displayName: 'Terraform Apply'
    environment: terraform-prod  # 👈 Must match the name of your environment

    strategy:
      runOnce:
        deploy:
          steps:
          - task: TerraformInstaller@1
            inputs:
              terraformVersion: $(TF_VERSION)

          - task: DownloadPipelineArtifact@2
            inputs:
              artifact: terraformPlan
              path: $(System.DefaultWorkingDirectory)

          - task: AzureCLI@2
            inputs:
              azureSubscription: 'DataCouch (d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc)'
              scriptType: 'bash'
              scriptLocation: 'inlineScript'
              inlineScript: |
                terraform init
                terraform apply -auto-approve tfplan
```

---

## ✅ What Happens Now

* When someone pushes to `main`, the **TerraformPlan** stage runs
* The **TerraformApply** stage is *paused* at the `terraform-prod` environment
* Azure DevOps sends a **notification to the approver**
* Once approved, the pipeline proceeds with `terraform apply`

---


# 🛠️ Do You Need Build and Release Stages for Terraform in Azure DevOps?

## 🚨 Short Answer:
**No, you _don’t need_ traditional "build" and "release" stages when using Terraform in Azure DevOps.**

Terraform doesn't build an app — it provisions infrastructure. Instead of a build artifact, you work with `terraform plan` and `terraform apply`.

---

## ✅ What You Actually Need:

| Stage               | Purpose                                             |
|--------------------|-----------------------------------------------------|
| **Terraform Plan**  | Shows what Terraform will do (preview only)        |
| **Terraform Apply** | Actually makes the changes in Azure                |
| ✅ Optional: **Approval Gate** | Adds manual approval before applying (great for prod) |

---

## 📄 Typical Azure DevOps YAML for Terraform

```yaml
trigger:
- main

stages:
- stage: TerraformPlan
  jobs:
  - job: plan
    steps:
    - script: terraform init
    - script: terraform plan -out=tfplan
    - publish: tfplan

- stage: TerraformApply
  dependsOn: TerraformPlan
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - job: apply
    steps:
    - download: current
    - script: terraform apply tfplan
```

## 🤔 Why the Confusion?
Azure DevOps still uses "Build" and "Release" terminology (especially in classic pipelines). But with Terraform:


"Build" = terraform plan

"Release" = terraform apply


You’re not building an app — you’re provisioning infrastructure.




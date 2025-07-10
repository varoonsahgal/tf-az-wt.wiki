<html><head></head><body>
## Terraform in azure devops - do we need build and release stages?

<p><strong>No, you <em>don't need</em> traditional "build" and "release" stages when using Terraform in Azure DevOps.</strong></p>
<p>Terraform is not like a Java or Node.js app — there's <strong>no build artifact</strong> to compile. Instead, Terraform workflows are more like "plan" → "apply" steps.</p>
<hr>
<h3>✅ What You Actually Need Instead:</h3>

Stage | Purpose
-- | --
Terraform Plan (in a pipeline job) | Generates and shows a preview of infrastructure changes
Terraform Apply (in a separate job or stage) | Applies the changes to Azure
✅ Optional: Manual Approval Gate | Prevents accidental or destructive changes in prod


<hr>
</body></html>
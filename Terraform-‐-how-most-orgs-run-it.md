<html><head></head><body><p>Yes—<strong>most mature organizations</strong> that use Terraform and Azure <strong>do run Terraform in CI/CD pipelines</strong>, especially for production environments.</p>
<p>Here’s how it usually breaks down:</p>
<hr>
<h3>✅ <strong>What Most Organizations Do</strong></h3>

Environment | How Terraform is Run | Why
-- | -- | --
Dev/Test | Often locally or in a pipeline | Fast feedback, experimentation
Staging/Prod | Almost always via pipeline (Azure DevOps, GitHub Actions, etc.) | Auditability, approvals, safety, consistency


<hr>
<h3>💼 <strong>Why It's a Best Practice</strong></h3>
<ol>
<li>
<p><strong>Standardization</strong><br>
Pipelines enforce naming, tagging, region selection, and guardrails via code.</p>
</li>
<li>
<p><strong>Security</strong><br>
No direct <code inline="">az login</code> or credentials needed on local dev machines for prod access. Uses secure service connections.</p>
</li>
<li>
<p><strong>Auditability</strong><br>
Every infra change has a commit, a pipeline run, a plan diff, and optionally, an approval.</p>
</li>
<li>
<p><strong>Change Control</strong><br>
Combined with Git workflows (PRs, code reviews), infra changes go through the same controls as app code.</p>
</li>
<li>
<p><strong>Scalability</strong><br>
Pipelines can deploy to multiple environments, subscriptions, or tenants—easily and repeatably.</p>
</li>
</ol>
<hr>
<h3>🚫 What Organizations Avoid</h3>
<ul>
<li>
<p>Manually running <code inline="">terraform apply</code> from someone's laptop for prod.</p>
</li>
<li>
<p>Hardcoding secrets or skipping <code inline="">terraform plan</code>.</p>
</li>
<li>
<p>Letting everyone have contributor access in Azure without process.</p>
</li>
</ul>
<hr>
<h3>🔍 Real-World Example</h3>
<blockquote>
<p>An enterprise with multiple teams uses:</p>
</blockquote>
<ul>
<li>
<p><strong>Azure Repos + YAML pipelines</strong></p>
</li>
<li>
<p>Each pull request triggers <code inline="">terraform fmt</code>, <code inline="">validate</code>, and <code inline="">plan</code></p>
</li>
<li>
<p><code inline="">apply</code> only runs on <code inline="">main</code> with approval</p>
</li>
<li>
<p>Environments are separated by variable groups or workspaces</p>
</li>
<li>
<p>Secrets come from Key Vault via DevOps service connections</p>
</li>
</ul>
<hr>
</body></html>
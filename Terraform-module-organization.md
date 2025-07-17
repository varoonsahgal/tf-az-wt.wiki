<html><head></head><body><p>Here’s a practical folder structure example that shows <strong>how Terraform projects are typically organized using modules</strong> — both for <strong>reusability</strong> and <strong>environment isolation</strong>.</p>
<hr>
<h3>✅ Simple Project with Modules</h3>
<pre><code>project/
├── main.tf                  # Root module calls child modules
├── variables.tf
├── terraform.tfvars         # Input variable values
├── outputs.tf
├── modules/                 # 🔁 Reusable child modules
│   ├── resource_group/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── virtual_machine/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
</code></pre>
<hr>
<h3>✅ Multi-Environment Project (Dev / Test / Prod)</h3>
<pre><code>terraform-infra/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── test/
│   │   └── ...
│   └── prod/
│       └── ...
├── modules/                # Shared across all environments
│   ├── resource_group/
│   ├── vnet/
│   └── vm/
├── global-variables.tf     # Optional: shared inputs across envs
└── backend.tf              # Remote state config (e.g., Azure Storage, S3)
</code></pre>
<hr>
<h3>🧠 Best Practices for Module Folder Layout</h3>

File | Purpose
-- | --
main.tf | Core resources or logic
variables.tf | Input definitions
outputs.tf | What this module "returns"
README.md | (optional) Docs on how to use the module


<hr>
<h3>🔁 Example: How Root Calls a Module</h3>
<pre><code class="language-hcl">module "vnet" {
  source     = "../modules/vnet"
  name       = var.vnet_name
  cidr_block = var.vnet_cidr
}
</code></pre>
<hr>
</body></html>
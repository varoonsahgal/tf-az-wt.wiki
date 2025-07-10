<html><head></head><body><p>The <strong>way teams organize Terraform codebases</strong> depends on their size, complexity, and how many environments or apps they manage. But there are some <strong>common, battle-tested patterns</strong> used by most mature teams.</p>
<hr>
<h2>🗂️ 1. Common Terraform Codebase Structures</h2>
<h3>✅ <strong>Structure A: Monorepo with Environment Folders (Most Common)</strong></h3>
<pre><code>infrastructure/
├── modules/              # Reusable, shared modules
│   ├── network/
│   ├── vm/
│   └── storage/
├── envs/
│   ├── dev/
│   │   └── main.tf
│   ├── test/
│   │   └── main.tf
│   └── prod/
│       └── main.tf
├── terraform.tfvars
└── README.md
</code></pre>
<h4>✅ Pros:</h4>
<ul>
<li>
<p>Simple, centralized structure.</p>
</li>
<li>
<p>Easy to manage shared modules.</p>
</li>
<li>
<p>Clear separation between environments.</p>
</li>
</ul>
<h4>🔴 Cons:</h4>
<ul>
<li>
<p>Can grow large and slow over time.</p>
</li>
<li>
<p>CI/CD needs to be aware of changes in specific folders.</p>
</li>
</ul>
<hr>
<h3>✅ <strong>Structure B: App-Centric Repos (Multi-repo Pattern)</strong></h3>
<p>Each app or service has its own Terraform repo:</p>
<pre><code>infra-vm-app/
infra-database/
infra-network/
infra-storage/
</code></pre>
<h4>✅ Pros:</h4>
<ul>
<li>
<p>Smaller, more focused repos.</p>
</li>
<li>
<p>Teams can own and deploy independently.</p>
</li>
<li>
<p>Easier CI/CD pipelines.</p>
</li>
</ul>
<h4>🔴 Cons:</h4>
<ul>
<li>
<p>Reusing code is harder without a shared module repo.</p>
</li>
<li>
<p>Version drift unless you standardize modules.</p>
</li>
</ul>
<hr>
<h3>✅ <strong>Structure C: Mono-Module (for Simpler Teams)</strong></h3>
<pre><code>terraform/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
</code></pre>
<h4>✅ Pros:</h4>
<ul>
<li>
<p>Easy for small teams, single-environment use cases.</p>
</li>
</ul>
<h4>🔴 Cons:</h4>
<ul>
<li>
<p>Doesn't scale to multiple environments or teams.</p>
</li>
</ul>
<hr>
<h2>🔁 2. Using Modules for Reuse</h2>
<p>Teams often create <strong>custom modules</strong> to abstract and reuse logic:</p>
<pre><code class="language-hcl">module "webserver" {
  source = "../../modules/vm"
  name   = "web-dev"
  ...
}
</code></pre>
<h3>Typical <code inline="">modules/</code> folder:</h3>
<pre><code>modules/
├── vm/
├── network/
├── storage/
</code></pre>
<p>Each module contains its own <code inline="">main.tf</code>, <code inline="">variables.tf</code>, <code inline="">outputs.tf</code>.</p>
<hr>
<h2>🌍 3. Handling Multiple Environments</h2>
<p>Three common strategies:</p>
<h3>a. <strong>Folder-based</strong></h3>
<pre><code>envs/dev/main.tf
envs/test/main.tf
envs/prod/main.tf
</code></pre>
<h3>b. <strong>Workspaces</strong></h3>
<p>Use <code inline="">terraform workspace</code> to switch environments with shared code.</p>
<h3>c. <strong>Backend + Variable Separation</strong></h3>
<p>Each environment uses the same code, but different:</p>
<ul>
<li>
<p><code inline="">backend.tf</code> with unique storage/account names</p>
</li>
<li>
<p><code inline="">terraform.tfvars</code> per environment</p>
</li>
<li>
<p>Variable groups in CI pipelines</p>
</li>
</ul>
<hr>
<h2>🔐 4. Secrets &amp; Sensitive Values</h2>
<p>Handled via:</p>
<ul>
<li>
<p>Azure Key Vault</p>
</li>
<li>
<p>CI/CD pipeline secrets</p>
</li>
<li>
<p>Do <strong>not</strong> hardcode secrets in <code inline="">.tf</code> files</p>
</li>
</ul>
<hr>
<h2>✅ Best Practices Summary</h2>

Practice | Why
-- | --
Use modules | Reuse code, simplify main logic
Separate environments | Avoid accidental overwrites
Use remote backend | Shared state, safe collaboration
Tag everything | For billing and traceability
Use CI/CD | Automate and secure deployments


<hr>
<p>Would you like a <strong>template repo</strong> showing this kind of structure with Azure examples?</p></body></html>
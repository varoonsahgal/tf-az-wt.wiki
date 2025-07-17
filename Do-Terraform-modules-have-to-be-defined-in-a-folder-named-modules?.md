**Terraform modules do NOT have to be defined in a folder named `modules`.**
That's just a **convention**, not a requirement.

---

### ✅ What **must** be true:

* A **module must live in its own directory** (can be any name).
* The `source` attribute in your `module` block must correctly point to that directory.

---

### 💡 Examples:

#### ✔️ Works (even though folder is not called `modules`):

```
infra/
├── main.tf
├── terraform.tfvars
└── reusable/
    └── rg/
        ├── main.tf
        └── variables.tf
```

```hcl
module "my_rg" {
  source   = "./reusable/rg"
  name     = var.unique_rg_name
  location = var.location
}
```

#### ✔️ Works (called `rg-module`):

```
project/
├── main.tf
└── rg-module/
    └── main.tf
```

```hcl
module "rg" {
  source = "./rg-module"
  name   = "demo-rg"
}
```

#### ❌ Will NOT work if:

* You point to the **wrong path**.
* You try to call a module from **within itself** (i.e., self-referencing).

---

### 🔁 So why do people use a `modules/` folder?

Purely for **organization and clarity** — especially when:

* A repo has many modules (e.g., `network`, `vm`, `storage`)
* You want to group all reusable components in one place

🧠 It's a **best practice**, but **not a rule**.

---


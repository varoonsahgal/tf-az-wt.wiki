Lets setup a pipeline with our Terraform code.

Let's upload some simple terraform code to a Github repository.

Then, you will need to install the TF extension for Azure Devops here:

https://marketplace.visualstudio.com/items?itemName=ms-devlabs.custom-terraform-tasks


Then, in Azure Devops, Create a new non-release pipeline -> Github -> your repo that you created earlier.  Then, when it shows you options, select `Starter pipeline`.

You need to update the default azure-pipeline YML file to something like this - modify the service connection to yours (which allows DevOps to talk to Azure resources):

```
trigger:
- main

pool:
  vmImage: ubuntu-latest

variables:
  TF_VERSION: '1.6.0'

steps:
- task: TerraformInstaller@1
  inputs:
    terraformVersion: $(TF_VERSION)

# ✅ Authenticate to Azure using the service connection
- task: AzureCLI@2
  inputs:
    azureSubscription: 'DataCouch (d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc)'  # Replace with your actual service connection name if necessary
    scriptType: 'bash'
    scriptLocation: 'inlineScript'
    inlineScript: |
      # Init and apply
      terraform init
      terraform plan -out=tfplan
      terraform apply -auto-approve tfplan

```

Go ahead and click on the Save and Run button.

On first run of your TF pipeline you may need to grant permission - go ahead and do so:

<img width="907" alt="Screenshot 2025-07-10 at 12 45 18 AM" src="https://github.com/user-attachments/assets/cd5b6ba2-8cca-4c54-adef-12644b877589" />



You might get this error since you already ran your Terraform in part 1 separately.  So, the resources already exist:

│ Error: A resource with the ID "/subscriptions/d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc/resourceGroups/myTFResourceGroup" already exists - to be managed via Terraform this resource needs to be imported into the State. Please see the resource documentation for "azurerm_resource_group" for more information.

What should you do here?

Well, you really need to store state remotely - 

Add this block to your main.tf file - replace the names with your own, get rid of the `<` and `>`:

```
terraform {
  backend "azurerm" {
    resource_group_name  = "my-rg-<your-name>"
    storage_account_name = "mytfstateacct<your-name>"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
  }
}
```


Terraform expects this storage account to exist already. Just adding it to the main.tf does NOT create it.  

So, you can create it manually via the Azure portal.  (Note: Via the CLI is an option as well)

Please ensure the RG name and SA name match up when you create it in the portal.

Select Blob storage, as Terraform does not support using Azure File Shares as a backend:


<img width="915" height="296" alt="Screenshot 2025-07-12 at 11 06 40 AM" src="https://github.com/user-attachments/assets/e5645bd3-4736-4be2-b943-54b6d11427e6" />

Go with all the defaults and then click on `Review and Create`, and then `Create`.

Then, click on Go to Resource:


Then, search for Containers in the left hand bar:

<img width="1244" height="430" alt="Screenshot 2025-07-12 at 11 10 39 AM" src="https://github.com/user-attachments/assets/9aecd63a-a641-4688-a144-72141c7cb1d2" />

You will need to add a Container with the name `tfstate`:

<img width="1433" height="425" alt="Screenshot 2025-07-12 at 11 12 26 AM" src="https://github.com/user-attachments/assets/d1896baa-0f74-4a53-9418-cfd866654b1f" />

To summarize the steps When creating the storage account:

✅ Choose Blob Storage under Storage account kind (StorageV2, BlobStorage, etc.).

✅ After creation, go to Containers under Data storage.

✅ Click + Container and name it tfstate (or anything you reference in your backend block).

Great question. Here's a **clear explanation** of why a **container** is used in Azure Blob Storage for Terraform:

---

## ✅ Why a **container** is needed in Azure Blob Storage

### 🔹 Think of a container as a folder for blobs

In Azure Blob Storage:

* A **storage account** is the top-level resource.
* A **container** is like a **folder** inside the storage account.
* Inside that container, you store individual **blobs** (files), like `terraform.tfstate`.

---

## 📦 Terraform’s Use Case

Terraform needs to store a **single state file** (e.g., `terraform.tfstate`) and possibly a lock file. It stores that file as a **blob** inside a container.

Your backend config tells Terraform:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "my-rg-vs"
    storage_account_name = "mytfstateacctvs"
    container_name       = "tfstate"         # 👈 This is the container (like a folder)
    key                  = "terraform.tfstate" # 👈 This is the blob (file)
  }
}
```

So in Azure, this means:

```
Storage Account: mytfstateacctvs
└── Container: tfstate
    └── Blob (File): terraform.tfstate
```

---

## 🚀 Why Terraform Needs It

1. ✅ **Organized storage** – you might store multiple `.tfstate` files in one container (e.g., `dev.tfstate`, `prod.tfstate`).
2. ✅ **Granular access control** – Azure allows you to apply policies at the container level.
3. ✅ **State locking** – with the container, Terraform can create a `.tflock` blob to prevent concurrent writes (if you enable locking with Azure Storage).

---

## 🔐 Security Tip

You can use **container-level RBAC** or **private access policies** to tightly control who/what can read or write the state.

---

## ✅ Summary

> The **container** is required because it's the logical bucket inside your Azure Storage Account where Terraform stores the `.tfstate` file as a blob.



## Add a backend block

In your main.tf or in a backend.tf file, add a block here that matches up with the storage account you just created - change the parameters to match yours:

```
terraform {
  backend "azurerm" {
    resource_group_name  = "my-rg-vsahgal"
    storage_account_name = "mytfstateacctvsahgal"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
  }
}

```


When it runs `terraform apply` you will get an error  saying `│ Error: Error building ARM Config: Authenticating using the Azure CLI is only supported as a User (not a Service Principal).` - to fix that read here: 

https://github.com/varoonsahgal/tf-az-wt/wiki/Set-environment-vars-in-Azure-Devops






Your pipeline will run again and this time it should succeed although it will not create any new resources:


<img width="1186" alt="Screenshot 2025-07-10 at 1 12 32 AM" src="https://github.com/user-attachments/assets/985cde0e-c99c-4830-8845-3d45dc7cd80a" />


# Adding a Service Connection

<html><head></head><body>
<p>🔄 <strong>"Service Principal" is now called "App Registration (automatic)" or "App Registration (manual)"</strong><br>
🔐 Credentials are either <strong>Workload Identity Federation</strong> or <strong>Client Secret</strong></p>
</blockquote>
<hr>
<h2>✅ How to Choose Each Option (Modern UI Mapping)</h2>
<h3>🔹 <strong>Identity Type</strong></h3>

UI Option | What it Actually Means | When to Use
-- | -- | --
App registration (automatic) ✅ | Terraform uses a new service principal (SP) that DevOps creates for you | ✅ Most common and easiest choice for pipelines
App registration (manual) | You already created a SP (App Registration) manually in Azure | Use only if your org won’t let DevOps create one
Managed Identity 🧪 | Uses an Azure VM’s or agent's managed identity (not used in classic pipeline context) | Use only with self-hosted agents running in Azure


<p>✅ <strong>Recommended</strong>: <strong>Choose "Secret"</strong> — this will let Azure DevOps store the service principal's client secret securely.</p>
<hr>
<h2>✅ Final Settings</h2>
<ul>
<li>
<p><strong>Identity type</strong>: <code inline="">App registration (automatic)</code></p>
</li>
<li>
<p><strong>Credential type</strong>: <code inline="">Secret</code></p>
</li>
<li>
<p><strong>Scope</strong>: Choose your subscription (or restrict to a specific resource group)</p>
</li>
<li>
<p><strong>Grant access to all pipelines</strong>: ✔ Yes</p>
</li>
<li>
<p><strong>Name</strong>: Use something like <code inline="">AzureSP-TF-Dev</code></p>
</li>
</ul>
<hr>
<h2>🧠 Why This Works</h2>
<p>When you select <code inline="">App Registration (automatic)</code> + <code inline="">Secret</code>:</p>
<ul>
<li>
<p>Azure DevOps automatically creates an <strong>App Registration</strong> (aka Service Principal) in your Azure AD tenant.</p>
</li>
<li>
<p>It gives that SP the proper role assignment (like Contributor) on your subscription or resource group.</p>
</li>
<li>
<p>The <strong>client ID</strong> and <strong>secret</strong> are securely stored in DevOps for pipeline authentication.</p>
</li>
</ul>
<hr>
</body></html>

# Adding approvers

Go here for instructions on that:

https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-devops-and-Terraform-%E2%80%90-Adding-an-Approver


You should see this - note the permission needed:


<img width="1038" alt="Screenshot 2025-07-10 at 1 55 57 AM" src="https://github.com/user-attachments/assets/e82dd425-2d24-47a1-a02a-e9b10cbe6efc" />




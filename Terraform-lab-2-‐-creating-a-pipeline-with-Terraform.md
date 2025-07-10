Lets setup a pipeline with our Terraform code.

Go ahead and upload your terraform from lab 1 to a repository.

Then, you will need to install the TF extension for Azure Devops here:

https://marketplace.visualstudio.com/items?itemName=ms-devlabs.custom-terraform-tasks


Then, in Azure Devops, Create a new non-release pipeline -> Github -> your repo that you created earlier.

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

On first run of your TF pipeline you may need to grant permission - go ahead and do so:

<img width="907" alt="Screenshot 2025-07-10 at 12 45 18 AM" src="https://github.com/user-attachments/assets/cd5b6ba2-8cca-4c54-adef-12644b877589" />



You might get this error since you already ran your Terraform:

│ Error: A resource with the ID "/subscriptions/d52a6d4f-8a6b-4e23-a011-dbb0c8d7eddc/resourceGroups/myTFResourceGroup" already exists - to be managed via Terraform this resource needs to be imported into the State. Please see the resource documentation for "azurerm_resource_group" for more information.

What should you do here?

Well, you really need to store state remotely - read here for more info:

https://github.com/varoonsahgal/tf-azure-workshop/tree/main/module-3#level-2-store-state-in-a-remote-backend


Try and see if you can get it to work with a remote backend.  If not, it's OK!  Not super important as long as you understand the concept.

What you can do for now is just copy over the contents of the terraform.tfstate file that you have locally into your Github repository at the same level as main.tf file.  So, create a new file in Github with the name terraform.tfstate with the same exact contents.  Although keep in mind this is NOT an acceptable solution for a project with many collaborators.


Your pipeline will run again and this time it should succeed although it will not create any new resources:


<img width="1186" alt="Screenshot 2025-07-10 at 1 12 32 AM" src="https://github.com/user-attachments/assets/985cde0e-c99c-4830-8845-3d45dc7cd80a" />


# Adding approvers

Go here for instructions on that:

https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-devops-and-Terraform-%E2%80%90-Adding-an-Approver


You should see this - note the permission needed:


<img width="1038" alt="Screenshot 2025-07-10 at 1 55 57 AM" src="https://github.com/user-attachments/assets/e82dd425-2d24-47a1-a02a-e9b10cbe6efc" />


Next up: Lets add an approver here: https://github.com/varoonsahgal/tf-az-wt/wiki/Azure-devops-and-Terraform-%E2%80%90-Adding-an-Approver




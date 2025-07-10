Lets setup a pipeline with our Terraform code.

Go ahead and upload your terraform from lab 1 to a repository.

Then, you will need to install the TF extension for Azure Devops here:

https://marketplace.visualstudio.com/items?itemName=ms-devlabs.custom-terraform-tasks


Create a new non-release pipeline -> Github -> your repo that you created earlier.

You need to update the default azure-pipeline YML file to something like this:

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




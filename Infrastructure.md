# Azure cloud architecture
TODO: How the application is built. Graphics. etc.

# Terraform
## Terraform state backend
The backend for terraform holds the state file. For this, a resource group called `rg-ticklist-backend` has been created in which there is a storage account called `storageticklistbackend` in which there is a blob storage container called `terraform-state`. Terraform is configured (locally via environment variables and in pipeline via injected environment variables) to use this container as a backend and store its state files in this location.  
## Authentication
### Local testing
Be logged in into Azure CLI via `az login` and initialize the backend with `tf init`.  
**Beware**: It is considered bad practice to perform tf commands altering the infrastructure from outside a pipeline manually.
### In pipelines
Authentication via a technical user (service principal) which has been created in Azure AD. Official guide: https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/service_principal_client_secret.  
We have a DevOps service principal called `sp-ticklist-devops` (AzureAD -> App Registrations -> Create). A client secret has been created and is stored as a secret in the repository under `TICKLIST_SERVICE_PRINCIPAL_CLIENT_SECRET` to be used in pipelines.


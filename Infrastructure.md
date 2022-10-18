# Azure cloud architecture
How the application is built. Graphics. etc.

# Terraform
## Terraform state backend
The backend for terraform holds the state file. For this, a resource group called ´rg-ticklist-backend´ has been created in which there is a storage account called ´storageticklistbackend´ in which there is a blob storage container called ´terraform-state´. Terraform is configured (locally via environment variables and in pipeline via injected environment variables) to use this container as a backend and store its state files in this location. 

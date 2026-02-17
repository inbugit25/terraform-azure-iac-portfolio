# Terraform + Azure DevOps – Secure Azure Environment (Portfolio Project)

This project showcases a production-style Infrastructure-as-Code setup on Azure using:

- Terraform (modular)
- Azure DevOps YAML pipelines
- Azure Key Vault for secrets
- VNet + NSG + public/private subnets
- Windows & Linux VMs (with extensions)
- Multi-environment support (dev/test/prod)

## High-Level Architecture

- **Resource Group** (per environment)
- **Virtual Network** with:
  - `subnet-app` (public)
  - `subnet-db` (private)
- **NSGs**:
  - Public NSG for app subnet
  - Private NSG for db subnet
- **Key Vault**:
  - Environment-specific Key Vault per env
  - Access policy for Azure DevOps SP
  - Secret: `vm-admin-password`
- **Compute**:
  - Windows VM (IIS installed via extension)
  - Linux VM (Nginx installed via extension)
- **Delivery**:
  - Azure DevOps pipelines: dev, test, prod
  - Remote backend per environment

## Structure

- `infra/` – Terraform root and modules  
- `environments/` – tfvars for dev/test/prod  
- `azure-pipelines/` – Azure DevOps YAML pipelines  

## How to Use

1. Create Azure Storage + container for remote state.
2. Create an Azure DevOps Service Connection (Service Principal).
3. Update backend and pipeline settings with your:
   - Subscription
   - Resource Group for backend
   - Storage Account name
   - Container name
   - Service Connection name
4. Run `pipeline-dev.yml` in Azure DevOps.
5. Create `vm-admin-password` secret in the dev Key Vault.
6. Re-run dev pipeline to create VMs with secure credentials.
7. Repeat for test/prod using their pipelines.

## Skills Demonstrated

- Terraform modules (network, NSG, Key Vault, Windows VM, Linux VM)
- Azure DevOps CI/CD with approvals
- Azure networking (VNet, NSGs, subnets)
- Secure secret management with Key Vault
- Environment separation and remote state
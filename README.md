# Azure Cloud Infrastructure Automation (Terraform & DevOps)

[![Terraform](https://img.shields.io/badge/Terraform-1.9%2B-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-IaC_%26_AKS-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

End-to-end enterprise Azure infrastructure automation using **Terraform**, reusable modules, remote state in **Azure Storage**, multi-environment deployments (`dev`, `uat`, `prod`), **Azure DevOps multi-stage YAML** & **GitHub Actions** (OIDC / Workload Identity Federation), **Azure RBAC**, **Key Vault**, **VNet / NSG / Azure Firewall / Private Endpoints / App Gateway / Load Balancer**, **AKS**, **Azure Monitor / Log Analytics**, and automated drift detection.

## Architecture Diagram

```mermaid
graph TD
    CI["Azure DevOps / GitHub Actions (OIDC)"] -->|Terraform Plan/Apply| TF["Remote State (Azure Storage)"]
    TF --> NET["VNet + NSG + Azure Firewall + App Gateway + Private Endpoints"]
    TF --> COMP["AKS + VM + Storage Account + Key Vault"]
    COMP --> MON["Azure Monitor + Log Analytics"]
```

## Quick Start

```bash
cd environments/prod
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

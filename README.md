# Cursor Terraform

This folder contains Terraform code and related configuration for infrastructure managed from this repository.

## Prerequisites

- Terraform (latest stable version)
- Cloud provider credentials configured in your local environment

## Common Commands

Run these commands from the `Cursor_Terraform` directory:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

## Naming Convention

Follow the workspace convention for Terraform resource identifiers:

- Prefix Terraform resource names with `shubham`
- Use descriptive `snake_case` names after the prefix

Example:

```hcl
resource "aws_instance" "shubham_web" {}
```

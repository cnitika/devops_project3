
# DevOps Task 3 - Terraform IaC with Docker

## Objective
Provision a local Docker container using Terraform.

## Steps to Execute
1. Install Terraform and Docker.
2. Initialize Terraform:
   ```bash
   terraform init
   ```
3. Plan the infrastructure:
   ```bash
   terraform plan
   ```
4. Apply the changes:
   ```bash
   terraform apply -auto-approve
   ```
5. Access the container via `http://localhost:8080`.
6. Destroy the infrastructure when done:
   ```bash
   terraform destroy -auto-approve
   ```

## Files Included
- **main.tf**: Terraform configuration to create an Nginx Docker container.
- **execution_logs.txt**: Sample logs of Terraform commands.
# devops_project3

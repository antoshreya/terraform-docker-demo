# Terraform Docker Task

## What I Did
For this task, I learned how to use **Infrastructure as Code (IaC)** with Terraform to create a Docker container automatically.  
Instead of manually creating the container, I wrote a Terraform configuration to define the Docker image and container.

## Tools Used
- **Terraform** – for managing infrastructure as code  
- **Docker** – to run the container  
- **VS Code** – as my code editor  

## Steps I Followed
1. Created a `main.tf` file with:
   - Docker provider setup  
   - Docker image resource (`nginx:latest`)  
   - Docker container resource (`nginx-demo`) with port mapping
2. Ran `terraform init` to initialize the project and download the provider.  
3. Ran `terraform plan` to see what Terraform would create.  
4. Ran `terraform apply` to actually create the container.  
5. Verified the container was running using `docker ps`.  
6. Checked Terraform’s state with `terraform state list`.  
7. Finally, cleaned up by running `terraform destroy`.


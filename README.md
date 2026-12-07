# Enterprise Architecture on AWS (Terraform, IAM)

A three-tier AWS architecture designed and deployed with Terraform, built to practice secure cloud networking and least-privilege access.

## Architecture
- **Network:** VPC with public and private subnets, route tables, and security groups separating tiers
- **Compute/data tiers:** three-tier layout (presentation, application, data) with traffic restricted between tiers
- **Security:** IAM roles and policies following least-privilege permissions for 20+ simulated users
- **Infrastructure as code:** Terraform for repeatable provisioning

## Tools
- AWS (VPC, EC2, S3, IAM)
- Terraform

## Project site
Project documentation from my Saint Louis University final project: https://sites.google.com/view/slu-finalproject-terraform/

## What I practiced
- Designing subnet layouts and routing for tier isolation
- Writing security group rules that allow only required traffic between tiers
- Scoping IAM policies to least privilege instead of broad admin access
- Structuring Terraform so the environment can be recreated consistently

## Add your code
Place your Terraform files (for example `main.tf`, `variables.tf`, `outputs.tf`) in this repo, plus an architecture diagram image:

`![Architecture diagram](docs/architecture.png)`

If your original code is not available, recreate the core VPC/subnet/security-group/IAM resources from your project notes and say so in the commit history - the design decisions above are the part interviewers ask about.

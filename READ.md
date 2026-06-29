# DevOps Project R

## Overview
This project demonstrates a complete DevOps workflow:
- **Docker**: Containerize a static Nginx site
- **Terraform**: Automate AWS EC2 infrastructure
- **GitHub Actions**: CI/CD pipeline for automated deployment
- **AWS Cloud**: Host the application

## Project Structure
- `website/` → Static HTML site
- `Dockerfile` → Builds Nginx container
- `terraform/` → Infrastructure as Code
- `.github/workflows/deploy.yml` → CI/CD pipeline
- `README.md` → Documentation

## Deployment
1. Clone repo
2. Run `terraform init && terraform apply`
3. Push changes to GitHub → CI/CD redeploys automatically

# TravelMemory AWS Infrastructure & Automated Deployment

Automated provisioning and configuration of the **TravelMemory** MERN stack application on AWS (`us-east-1`) using **Terraform** and **Ansible**.

## Architecture Overview
- **VPC (`10.0.0.0/16`)**: Custom VPC with DNS hostnames enabled.
- **Public Subnet (`10.0.1.0/24`)**: Hosts `travelmemory-web-server` (`t2.micro`, Ubuntu 24.04) running Nginx (ports 80/3000) and Node.js/PM2 (port 3001), plus an Internet Gateway and NAT Gateway.
- **Private Subnet (`10.0.2.0/24`)**: Hosts the isolated `travelmemory-db-server` (`t2.micro`, Ubuntu 24.04) running MongoDB 7.0 with authentication enabled, accessible exclusively from the web security group on port `27017` and via SSH bastion ProxyJump.

## Repository Structure
- `terraform/` — Modular IaC definitions (`providers.tf`, `vpc.tf`, `security.tf`, `ec2.tf`, `outputs.tf`).
- `ansible/` — Configuration management (`ansible.cfg`, `inventory.ini`, `db-setup.yml`, `app-setup.yml`).

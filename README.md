# Terraform AWS Infrastructure Automation

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform on AWS.

The infrastructure provisions:

* AWS EC2 Instance (t3.micro)
* AWS Security Group
* Automatic Nginx Installation using EC2 User Data
* Public Web Server accessible via browser

## Technologies Used

* Terraform
* AWS EC2
* AWS Security Groups
* AWS IAM
* AWS CLI
* Ubuntu 24.04
* Nginx

## Architecture

Terraform → AWS EC2 → Security Group → User Data Script → Nginx Web Server

## Deployment Steps

1. terraform init
2. terraform validate
3. terraform plan
4. terraform apply

## Outputs

* EC2 Instance ID
* Public IP Address

## Learning Outcomes

* Infrastructure as Code (IaC)
* AWS Resource Provisioning
* Terraform State Management
* Security Group Configuration
* Automated Server Configuration using User Data
* Web Server Deployment with Nginx

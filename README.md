# project-01-production-web-server
Production-ready AWS infrastructure project featuring VPC, EC2, IAM, Security Groups, Nginx, CloudFormation, Terraform, Ansible and DevOps best practices.
# AWS Production Web Server
# Project Overview
This project demonstrates the deployment of a production-style web server on AWS using a custom VPC, public subnet, Internet Gateway, route table, security group, and an EC2 instance running Nginx.
The goal is to simulate how a Cloud & DevOps Engineer would build the network and compute infrastructure for a web application.

# Business scenario
A development team has completed a web application and requires secure AWS infrastructure to host it.

As the Cloud & DevOps Engineer, my responsibility was to provision the required infrastructure following AWS networking and security best practices.

# Solution Architecture
Internet
↓
Internet Gateway
↓
VPC (10.0.0.0/16)
↓
Public Subnet (10.0.1.0/24)
↓
Route Table
↓
Security Group
↓
EC2 Instance (Amazon Linux 2023)
↓
Nginx Web Server

# Aws Services used
- Amazon VPC
- Public Subnet
- Internet Gateway
- Route Table
- Security Group
- Amazon EC2
- Ubuntu
- Nginx

# Architectural Diagram
# Projects Steps
STEP 1: Create the VPC
Go to AWS Console:

Search: VPC → Click Create VPC
Select:VPC only
Fill in:
Name tag:prod-web-vpc
IPv4 CIDR block: 10.0.0.0/16
Leave everything else as default.
Click: Create VPC

STEP 2: CREATE PUBLIC SUBNET

Now we divide the network.
Go to:
VPC → Subnets → Create subnet
Fill in:
VPC: prod-web-vpc
Subnet name:public-subnet-1
Availability Zone: eu-west-1a
IPv4 CIDR block: 10.0.1.0/24
Click: Create subnet

STEP 3: ENABLE INTERNET ACCESS (IGW)
We need to connect it to the internet.
Create Internet Gateway
Go to:
Internet Gateways → Create
Name: prod-igw
Click: Create
ATTACH IT
Select the IGW → Click: Actions → Attach to VPC

Choose:prod-web-vpc
Click attach

STEP 4: ROUTE TABLE CONFIGURATION

Now we tell AWS how traffic flows.
Go to:
Route Tables
Find the one linked to your VPC.

Edit routes:
Add route:
Destination: 0.0.0.0/0
Target: Internet Gateway (prod-igw)

Associate subnet:
Go to:Subnet Associations
Select:public-subnet-1
Save

STEP 5: SECURITY GROUP (FIREWALL)
Go to:
EC2 → Security Groups → Create

Name:nginx-sg

VPC:prod-web-vpc

Inbound rules:
Add:
1. SSH
Type: SSH
Port: 22
Source: My IP only
2. HTTP
Port: 80
Source: 0.0.0.0/0
3. HTTPS
Port: 443
Source: 0.0.0.0/0

Outbound:
Allow all traffic (default)

STEP 6: LAUNCH EC2 (WEB SERVER)
Go to:
EC2 → Launch Instance

Name:prod-nginx-server
AMI:Ubuntu (Free Tier)
Instance type:t2.micro

Network settings:
VPC: prod-web-vpc
Subnet: public-subnet-1
Auto-assign public IP: Enable
Security Group: nginx-sg

Key pair:
Create new:
Name: prod-key
Download it
Click: Launch Instance

STEP 7: INSTALL NGINX
Once instance is running:
Click:
Connect → EC2 Instance Connect

Run:
sudo apt update -y
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
STEP 8: TEST

Copy your public IP and open in browser:
http://YOUR_PUBLIC_IP

You should see:
NGINX Welcome Page 
# Screenshots
# Security Considerations
- Custom VPC
- Public subnet
- SSH (22) restricted to my IP
- HTTP (80) open
- HTTPS (443) open
- Security Groups configured using least privilege
## Skills Demonstrated

- AWS Networking
- VPC Design
- Security Groups
- EC2 Deployment
- Linux Administration
- Nginx Installation
- Cloud Architecture
- Infrastructure Design

## Lessons Learned

- How VPC networking works
- Difference between public and private subnets
- Importance of route tables
- Internet Gateway configuration
- Security Group best practices
- Deploying a web server on EC2

## Future Improvements

- Deploy infrastructure with Terraform
- Configure with Ansible
- Add Application Load Balancer
- Deploy across multiple Availability Zones
- Add Auto Scaling
- Configure CloudWatch monitoring
# Terraform Automation  

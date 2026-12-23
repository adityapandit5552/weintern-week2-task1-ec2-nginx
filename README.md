# WeIntern Week 2 – Task 1: EC2 Setup and Nginx Deployment

## Project Overview
This project demonstrates the deployment of a web server on an AWS EC2 instance using Ubuntu and Nginx.

The task includes EC2 instance configuration, Security Group setup, SSH connectivity, Nginx installation, website verification, and AMI creation.

## AWS Environment

| Component | Configuration |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Region | Asia Pacific (Mumbai) – ap-south-1 |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu |
| Web Server | Nginx |
| Web Server Port | 80 |
| SSH Port | 22 |

## Implementation Steps

### 1. EC2 Instance
- Used the existing EC2 instance named `Server`.
- Started the instance in AWS Mumbai region.
- Verified that the instance was running.

### 2. Security Group Configuration

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

Removed the publicly accessible MySQL port 3306 rule.

### 3. SSH Connection
Connected to the Ubuntu EC2 instance using SSH and its associated key pair.

### 4. Nginx Installation

Updated Ubuntu package lists, installed Nginx, and configured the service.

Commands used:

    sudo apt update
    sudo apt install nginx -y
    sudo systemctl start nginx
    sudo systemctl enable nginx
    sudo systemctl status nginx

### 5. Website Verification

Accessed the EC2 instance using its Public IPv4 address:

    http://<EC2-PUBLIC-IP>

Verified that the default Nginx welcome page was accessible through the browser.

### 6. AMI Creation

Created an Amazon Machine Image (AMI) from the configured EC2 instance.

- AMI Name: `weintern-week2-ubuntu-nginx`
- AMI Status: Available

Verified the AMI under EC2 → AMIs → Owned by me.

## Screenshots

Implementation screenshots are available in the `screenshots/` directory.

1. EC2 instance running
2. Security Group inbound rules
3. SSH connection
4. Nginx website live in browser
5. AMI creation confirmation

## Outcome

Successfully configured an Ubuntu EC2 instance, installed and started the Nginx web server, verified website accessibility through the public IP address, and created an AMI backup.

---

**Program:** WeIntern – Cloud Computing Internship  
**Week:** 2  
**Task:** 1 – AWS EC2 Setup and Web Server Deployment

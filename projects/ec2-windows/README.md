# Project 1: Launching and Connecting to a Windows EC2 Instance

## Project Overview
This project demonstrates fundamental AWS EC2 skills by launching a Windows instance and establishing secure remote access.

## Step-by-Step Implementation

### 1. AWS Console Setup
- Selected Windows Server 2022 AMI
- Chose t2.micro instance type for cost-effectiveness
- Configured VPC and subnet settings

### 2. Security Configuration
- Created security group with RDP (port 3389) access from my IP only
- Generated and downloaded key pair (.pem file)
- Stored key securely with 400 permissions

### 3. Instance Connection
- Obtained public IP from EC2 dashboard
- Used RDP client with administrator credentials
- Converted .pem to .ppk using PuTTYgen (for PuTTY users)

### 4. Windows Configuration
- Activated Windows Server
- Installed necessary roles and features
- Configured Windows Firewall rules
- Set up user accounts with appropriate permissions

## Security Considerations
- Implemented least privilege access
- Used IP-based security group restrictions
- Regular security updates applied
- Monitoring with CloudWatch alarms

## Cost Management
- Used t2.micro instance type (Free Tier eligible)
- Scheduled instance stop/start to minimize costs
- Enabled detailed billing reports

## Files in This Directory
- rchitecture-diagram.png - Visual representation of the setup
- security-group-rules.json - Security group configuration
- connection-guide.md - Detailed connection instructions

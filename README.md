# Highly Available Web Application on AWS using EC2, ALB & Auto Scaling

## Project Overview

This project demonstrates how to deploy a highly available and scalable web application on AWS using Amazon EC2, Application Load Balancer (ALB), and Auto Scaling Group (ASG).

The architecture uses a custom VPC with public and private subnets distributed across two Availability Zones. The Application Load Balancer distributes incoming HTTP traffic across healthy EC2 instances, while the Auto Scaling Group maintains the desired number of instances and can automatically scale based on demand.

## Architecture

```text
                    Internet Users
                          |
                          |
                   Internet Gateway
                          |
                          |
               Application Load Balancer
                     (Public Subnets)
                          |
                ---------------------
                |                   |
             AZ - 1               AZ - 2
                |                   |
          Private Subnet       Private Subnet
                |                   |
             EC2-Instance       EC2-Instance
                |                   |
                ---------------------
                          |
                  Auto Scaling Group
                    (Min: 2, Max: 4)

         NAT Gateway → Outbound Internet Access
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Creates an isolated virtual network |
| Public Subnets | Host the internet-facing ALB |
| Private Subnets | Host EC2 application instances |
| Internet Gateway | Provides internet connectivity to public subnets |
| NAT Gateway | Allows private instances to access the internet outbound |
| Amazon EC2 | Hosts the web application |
| Application Load Balancer | Distributes incoming HTTP traffic |
| Auto Scaling Group | Maintains and scales EC2 instances |
| Target Group | Registers EC2 instances and performs health checks |
| Security Groups | Controls inbound and outbound traffic |
| Elastic IP | Provides a static public IP for the NAT Gateway |

## Network Configuration

**VPC Configuration**

- VPC Name: `ha-vpc`
- IPv4 CIDR: `10.0.0.0/16`
- Region: `ap-south-1` (Mumbai)
- DNS Hostnames: Enabled
- DNS Resolution: Enabled

**Subnet Configuration**

| Subnet | CIDR Block | Availability Zone | Type |
|---|---|---|---|
| Public-1 | 10.0.1.0/24 | ap-south-1a | Public |
| Public-2 | 10.0.2.0/24 | ap-south-1b | Public |
| Private-1 | 10.0.3.0/24 | ap-south-1a | Private |
| Private-2 | 10.0.4.0/24 | ap-south-1b | Private |

## Implementation Steps

### 1. Create VPC
- Created a custom VPC named `ha-vpc`.
- Configured the IPv4 CIDR block.
- Enabled DNS resolution and DNS hostnames.

### 2. Create Subnets
- Created two public subnets in separate Availability Zones.
- Created two private subnets in separate Availability Zones.
- Enabled auto-assignment of public IPv4 addresses for public subnets.

### 3. Configure Internet Gateway
- Created an Internet Gateway.
- Attached it to the custom VPC.
- Configured the public route table to route internet traffic through the Internet Gateway.

### 4. Configure NAT Gateway
- Created a NAT Gateway in Public-1.
- Allocated and associated an Elastic IP.
- Configured the private route table to route outbound internet traffic through the NAT Gateway.

### 5. Configure Route Tables

**Public Route Table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Associated with both public subnets.

**Private Route Table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

Associated with both private subnets.

### 6. Configure Security Groups

**ALB Security Group**

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | 0.0.0.0/0 |

**EC2 Security Group**

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | ALB Security Group |

EC2 instances accept application traffic only from the Application Load Balancer.

### 7. Create EC2 Launch Template

- Created a Launch Template.
- Selected Amazon Linux 2023 AMI.
- Configured instance type: `t3.micro`.
- Attached the EC2 Security Group.
- Configured User Data to install and start Apache.

**User Data Script**

```bash
#!/bin/bash

dnf update -y
dnf install -y httpd

systemctl enable httpd
systemctl start httpd

echo "Healthy from $(hostname)" > /var/www/html/index.html
```

The script automatically installs Apache and deploys a basic HTML page when an EC2 instance launches.

### 8. Create Target Group

- Target Type: Instances
- Protocol: HTTP
- Port: 80
- Health Check Path: `/`
- Registered targets are managed through the Auto Scaling Group.

### 9. Create Application Load Balancer

- Created an internet-facing Application Load Balancer.
- Selected both public subnets.
- Attached the ALB Security Group.
- Configured an HTTP listener on port 80.
- Forwarded incoming traffic to the target group.

### 10. Create Auto Scaling Group

Created an Auto Scaling Group using the EC2 Launch Template.

**Capacity Configuration**

| Configuration | Value |
|---|---|
| Minimum Capacity | 2 |
| Desired Capacity | 2 |
| Maximum Capacity | 4 |
| Availability Zones | 2 |
| Subnets | Private-1 and Private-2 |
| Target Group | ha-target-group |

The Auto Scaling Group maintains the desired instance capacity and supports automatic scaling through configured scaling policies.

## Application Validation

After completing the configuration:

1. Verified that the Auto Scaling Group launched two EC2 instances.
2. Verified that both instances were running in private subnets.
3. Checked the Target Group health status.
4. Confirmed that both EC2 instances were healthy.
5. Copied the Application Load Balancer DNS name.
6. Accessed the application using the ALB DNS name.
7. Refreshed the browser to observe responses from different EC2 instances.

**Expected Application Output**

```text
Healthy from ip-10-0-3-xxx
```

The hostname identifies the EC2 instance responding to the request.

## Key Features

- Highly available architecture across two Availability Zones.
- Load balancing using Application Load Balancer.
- Automatic EC2 instance replacement through Auto Scaling.
- Scalable infrastructure with minimum and maximum capacity.
- Network isolation using public and private subnets.
- Controlled access using Security Groups.
- Outbound internet connectivity for private instances through NAT Gateway.
- Health monitoring using Target Group health checks.

## Challenges & Learning Outcomes

Through this project, I gained practical experience with:

- Designing AWS VPC network architecture.
- Configuring public and private subnets.
- Understanding Internet Gateway and NAT Gateway.
- Managing route tables and Security Groups.
- Deploying web applications on EC2 using User Data.
- Configuring Application Load Balancer and Target Groups.
- Creating and managing Auto Scaling Groups.
- Understanding high availability and fault tolerance.
- Troubleshooting EC2 connectivity and load balancer health checks.

## Future Improvements

- Implement HTTPS using AWS Certificate Manager.
- Configure Auto Scaling target tracking policies.
- Deploy one NAT Gateway per Availability Zone for improved AZ-level resilience.
- Integrate CloudWatch monitoring and alarms.
- Automate infrastructure provisioning using Terraform.
- Implement CI/CD using Jenkins.

## Author

**Harshad Phule**

- GitHub: https://github.com/Harshadphule
- LinkedIn: https://www.linkedin.com/in/harshad-phule-b0261628b/

---

**Project:** Highly Available Web Application using AWS EC2, Application Load Balancer and Auto Scaling Group.

**Cloud Provider:** Amazon Web Services (AWS)

**Region:** Asia Pacific (Mumbai) – ap-south-1
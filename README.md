# AWS Cloud Infrastructure & High Availability Project

A highly available and scalable web application infrastructure built using Amazon Web Services (AWS).

---

## 1. Project Overview

This project demonstrates the implementation of a highly available and scalable web application infrastructure using AWS. The architecture uses two Availability Zones, an Application Load Balancer, an Auto Scaling Group, and CloudWatch monitoring.

## 2. Architecture

```text
                       INTERNET
                           |
              Application Load Balancer
                           |
                 ---------------------
                 |                   |
                AZ-1                AZ-2
                 |                   |
           Public Subnet        Public Subnet
                 |                   |
           Private Subnet       Private Subnet
                 |                   |
               EC2-1               EC2-2
                 |                   |
                 ------ ASG ----------
                           |
                    Web Application

          CloudWatch  → Monitoring
          AMI         → EC2 Template
```

## 3. AWS Services Used

- Amazon VPC
- Availability Zones
- Public Subnets
- Private Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Amazon EC2
- Amazon Machine Image (AMI)
- Launch Template
- Auto Scaling Group
- Application Load Balancer
- Target Group
- Amazon CloudWatch

## 4. Project Purpose

The main objective of this project is to design a reliable and scalable cloud infrastructure for web application hosting.

The project focuses on:

- **High Availability:** Deploying infrastructure across multiple Availability Zones.
- **Fault Tolerance:** Reducing dependency on a single Availability Zone.
- **Load Distribution:** Distributing incoming traffic across multiple EC2 instances.
- **Automatic Scaling:** Managing EC2 capacity according to configured scaling policies.
- **Infrastructure Monitoring:** Tracking system performance and resource metrics.

**Real-World Use Case:**

This architecture is suitable for businesses that require reliable web application hosting, traffic distribution, automatic scaling, and reduced infrastructure downtime.

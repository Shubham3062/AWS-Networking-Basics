# AWS-Networking-Basics
This project demonstrates a realistic production-style AWS network using a VPC with public and private subnets across multiple AZs, Internet Gateway, NAT Gateways, Application Load Balancer, Auto Scaling Group, EC2, VPC Endpoints, and Route 53 private DNS with SG and NACL.

It is inspired by AWS’s official reference architecture:
“VPC with Public and Private Subnets (NAT)”
but extended to include ALB, ASG, SSM, DNS, Security, and common mistakes beginners make that I've noticed.

This is not a flashy project — it’s a foundational networking project built to understand how cloud networking actually works in production. It's basic but important for almost all scenarios.

## 1. Project Overview

This project implements a standard public/private VPC architecture
similar to what is used in production environments. It includes:

<img width="611" height="481" alt="image" src="https://github.com/user-attachments/assets/c532774e-39c4-4cc5-8565-02622b1155aa" />

-   VPC
-   Public and Private Subnets across multiple Availability Zones
-   Internet Gateway (IGW)
-   NAT Gateway
-   Route Tables
-   Application Load Balancer
-   Auto Scaling Group
-   EC2 Instances in private subnets
-   Security Groups and NACLs
-   VPC Endpoints (S3)
-   Route 53 Private Hosted Zone

This project covers all fundamental networking concepts that every aspiring
DevOps/Cloud beginner must learn before moving on to advanced services.

## 2. Architecture Summary

Traffic flow implemented in this project:

User → ALB (Public Subnet) → Private EC2 (Auto Scaling)
Private EC2 → NAT Gateway → Internet
EC2 → S3 (via VPC Endpoints)
Internal DNS → Route 53 Private Hosted Zone

This setup shows how real production services isolate compute resources,
expose only the load balancer publicly, and secure internal
communication using routing and controlled egress.

## 3. Why These Components Are Used?

### VPC

The base network boundary. All AWS networking concepts are built on top
of it. Think like a protected boundery of a land.

### Public Subnets

Required for anything that needs a public IP or direct access from the
internet, such as: - Load Balancers, NAT Gatways, Bastion hosts

Public subnets get a default route pointing to an Internet Gateway.

### Private Subnets

Used for compute resources that should never be exposed publicly like:
Application EC2 instances, Databases, Internal services

Private subnets route outbound traffic through a NAT Gateway instead of
IGW.

### Internet Gateway

Provides public outbound and inbound internet connectivity for public
subnets.

### NAT Gateway

Allows private EC2 instances to reach the internet for updates, package
installation, OS patches, etc., without exposing them publicly. It expose it's own public IP and protects servers IP.

### Route Tables

Responsible for defining how subnets communicate internally and
externally. It's like a router who shows route for travelling.

### Application Load Balancer

Sits in public subnets and forwards traffic to private EC2 instances according to the load.

### Auto Scaling Group

Dynamically manages EC2 capacity and registers instances with the ALB
Target Group. It scales up and down as needed. 

### Security Groups

Instance-level firewall rules. Stateful. 2nd layer security.

### NACLs

Subnet-level firewall rules. Stateless. 1st layer security.

### VPC Endpoints

Used to access AWS services privately without NAT Gateway charges and internet.

### Route 53 Private Hosted Zone

Provides internal DNS for EC2 instances inside the VPC.

## 4. Step-By-Step Implementation Guide

### Step 1: Create a VPC with Private, Public Subnets in multiple AZ along with RouteTable

<img width="1919" height="1070" alt="Screenshot 2025-12-03 185121" src="https://github.com/user-attachments/assets/fdc0e8df-a461-40bb-b89a-6fc634c35650" />

### Step 2: Add NAT Gateway in each AZs

<img width="584" height="592" alt="Screenshot 2025-12-03 185033" src="https://github.com/user-attachments/assets/146de304-781d-4649-9282-2e1c7628c6ab" />

### Step 3: ASG + Launch Template

<img width="1919" height="1064" alt="Screenshot 2025-12-03 191403" src="https://github.com/user-attachments/assets/a6904558-2374-4529-a552-3ee93e183e75" />

<img width="1919" height="1065" alt="Screenshot 2025-12-03 191038" src="https://github.com/user-attachments/assets/347db176-5867-46c5-b79c-24f15765f87f" />

<img width="1919" height="1065" alt="Screenshot 2025-12-03 191905" src="https://github.com/user-attachments/assets/00d356df-2ef7-498c-86af-fac9aabd5346" />

<img width="1919" height="1065" alt="Screenshot 2025-12-03 192630" src="https://github.com/user-attachments/assets/65ba1d49-8ced-4cce-9852-02a3c5f5dddb" />

### Step 4: Create ALB

<img width="1919" height="1055" alt="Screenshot 2025-12-03 201600" src="https://github.com/user-attachments/assets/2ab05584-67d3-4655-91a1-d5c61b999c22" />

### Step 5: Assign Target Groups to the Private Subnets

<img width="1919" height="1063" alt="Screenshot 2025-12-03 201700" src="https://github.com/user-attachments/assets/c9903460-136a-4d23-900b-1be0ed37609f" />

### Step 6: Testing the Connection

<img width="1919" height="1069" alt="Screenshot 2025-12-03 200215" src="https://github.com/user-attachments/assets/6b89fe74-aa2f-456a-9f6e-b95f358e0fda" />

<img width="1919" height="1064" alt="Screenshot 2025-12-03 200247" src="https://github.com/user-attachments/assets/e9caad0f-bf07-4307-a7e5-df50dc61984b" />

<img width="1919" height="1071" alt="Screenshot 2025-12-03 200303" src="https://github.com/user-attachments/assets/94c546c3-4087-4d42-b75e-26d7de2aab7b" />


## 5. Common Mistakes that Beginners usually Make

1.  Wrong route table associations
2.  Putting EC2 in public subnets
3.  Misconfigured SG rules
4.  Overly restrictive NACLs
5.  NAT Gateway placed in private subnet
6.  No VPC Endpoints
7.  DNS options misconfigured

## 6. What This Project Demonstrates

-   Public/private separation
-   Controlled inbound traffic
-   Outbound internet through NAT
-   High availability
-   Subnet-level routing
-   SG vs NACL behavior
-   Private access to AWS services
-   Internal DNS resolution

## 7. Why This Project Matters

Most real cloud issues originate from networking misconfigurations.
By understanding this architecture, you'll solve problems faster and
design cleaner systems.


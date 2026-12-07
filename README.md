# aws-vpc-peering-project
Implementation of AWS VPC Peering to connect two isolated networks using custom VPCs, subnets, route tables, security groups and EC2 instances.
# AWS VPC Peering – College & Company Network

## Project Overview

This project demonstrates the implementation of AWS VPC Peering to establish private network connectivity between two isolated Virtual Private Clouds (VPCs), representing a College Network and a Company Network.

The project uses Amazon VPC, subnets, route tables, VPC Peering, Security Groups and Amazon EC2 instances.

## Architecture

```mermaid
flowchart TB
    A["College VPC<br/>10.0.0.0/16"]
    B["Company VPC<br/>20.0.0.0/16"]

    A --> C["College Subnet<br/>10.0.1.0/24"]
    B --> D["Company Subnet<br/>20.0.1.0/24"]

    C --> E["College EC2<br/>10.0.1.21"]
    D --> F["Company EC2<br/>20.0.1.163"]

    A <-->|"VPC Peering Connection"| B
```

## AWS Resources Configuration

### 1. Virtual Private Clouds

| Configuration | College VPC | Company VPC |
|---|---|---|
| VPC Name | VPC-1-College | VPC-2-Company |
| IPv4 CIDR | 10.0.0.0/16 | 20.0.0.0/16 |

### 2. Subnets

| Configuration | College | Company |
|---|---|---|
| Subnet Name | Subnet-1-College | Subnet-2-Company |
| IPv4 CIDR | 10.0.1.0/24 | 20.0.1.0/24 |

Both subnets were explicitly associated with their respective VPC route tables.

### 3. VPC Peering

- Peering Connection Name: College-Company-Peering
- Connection Status: Active
- Connected VPCs: College VPC and Company VPC

### 4. Route Table Configuration

**College Route Table**
- Destination: 20.0.0.0/16
- Target: VPC Peering Connection

**Company Route Table**
- Destination: 10.0.0.0/16
- Target: VPC Peering Connection

These routes provide the routing configuration for traffic between the two VPC networks.

### 5. Security Groups

**College-SG**
- Inbound Type: All ICMP - IPv4
- Source: 20.0.0.0/16

**Company-SG**
- Inbound Type: All ICMP - IPv4
- Source: 10.0.0.0/16

Default outbound rules were retained.

### 6. EC2 Instances

| Configuration | College EC2 | Company EC2 |
|---|---|---|
| Instance Name | College-EC2 | Company-EC2 |
| VPC | College VPC | Company VPC |
| Private IP | 10.0.1.21 | 20.0.1.163 |
| Public IP | Disabled | Disabled |
| Instance State | Stopped | Stopped |

Amazon Linux 2023 was used for both instances.

## Implementation Steps

1. Created two separate Virtual Private Clouds.
2. Configured independent IPv4 CIDR blocks.
3. Created a subnet inside each VPC.
4. Created a VPC Peering connection.
5. Accepted the peering request and verified its Active status.
6. Configured route tables for both VPCs.
7. Explicitly associated subnets with their respective route tables.
8. Created Security Groups with ICMP inbound rules.
9. Launched two Amazon EC2 instances.
10. Stopped both instances after completing the AWS configuration.

## Project Objectives

- Understand AWS Virtual Private Cloud architecture.
- Learn private network segmentation using subnets.
- Understand VPC Peering and inter-VPC routing.
- Configure route tables and Security Groups.
- Deploy EC2 instances inside custom VPCs.
- Understand basic AWS networking and cloud infrastructure.

## Project Screenshots

1. VPC Configuration
2. Subnet Configuration
3. VPC Peering Connection
4. College Route Table
5. Company Route Table
6. Security Groups
7. EC2 Instances

## Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- VPC Peering
- Amazon EC2
- Security Groups
- Route Tables
- Amazon Linux 2023

## Key Learnings

Through this project, I gained practical experience in AWS networking, VPC architecture, subnet configuration, route management, Security Group configuration and EC2 deployment.

## Author

**Vimal D**

B.Tech – Artificial Intelligence and Data Science

GitHub: [vimal1708](https://github.com/vimal1708)

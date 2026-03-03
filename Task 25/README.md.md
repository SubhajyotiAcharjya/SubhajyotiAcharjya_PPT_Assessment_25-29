# 🌍 TASK 1 --- Multi-Region Highly Available Web Application (AWS)

## 📌 Project Overview

This project demonstrates the deployment of a **fault-tolerant and
highly available web application** across multiple Availability Zones in
AWS.\
The architecture ensures scalability, reliability, and high availability
using core AWS networking and compute services.

------------------------------------------------------------------------

## 🎯 Objective

Deploy a fault-tolerant web application across multiple Availability
Zones using:

-   Amazon VPC
-   Public & Private Subnets
-   Internet Gateway & NAT Gateway
-   EC2 Instances
-   Application Load Balancer (ALB)
-   Auto Scaling Group (ASG)
-   Amazon S3
-   Amazon CloudWatch

------------------------------------------------------------------------

## 🏗️ Architecture Flowchart

``` mermaid
flowchart TD

    User --> ALB[Application Load Balancer]
    
    subgraph Public Subnets (AZ-1 & AZ-2)
        ALB
        NAT[NAT Gateway]
    end
    
    subgraph Private Subnets (AZ-1 & AZ-2)
        EC2A[EC2 Instance - AZ1]
        EC2B[EC2 Instance - AZ2]
    end
    
    ALB --> EC2A
    ALB --> EC2B
    
    EC2A --> S3[S3 Bucket - Static Assets]
    EC2B --> S3
    
    EC2A --> CW[CloudWatch Monitoring]
    EC2B --> CW
    
    CW --> ASG[Auto Scaling Group]
```

------------------------------------------------------------------------

## 🛠️ Step-by-Step Implementation

### Step 1: Create Custom VPC

-   CIDR Block: `10.0.0.0/16`

### Step 2: Create Subnets

-   2 Public Subnets (Different AZs)
-   2 Private Subnets (Different AZs)

### Step 3: Configure Internet Access

-   Attach Internet Gateway to VPC
-   Configure Public Route Table
-   Create NAT Gateway in Public Subnet
-   Configure Private Route Table via NAT

### Step 4: Launch EC2 Instances

-   Launch 2 EC2 instances in Private Subnets
-   Install web server (Apache/Nginx)
-   Configure sample web page

### Step 5: Configure Security Groups

-   Allow HTTP (Port 80) from ALB
-   Allow SSH (Port 22) from trusted IP
-   Restrict direct public access to EC2

### Step 6: Create Application Load Balancer

-   Deploy ALB in Public Subnets
-   Configure Listener (HTTP:80)
-   Create Target Group
-   Register EC2 instances

### Step 7: Configure Auto Scaling Group

-   Minimum Capacity: 2
-   Desired Capacity: 2
-   Attach to Target Group
-   Enable scaling policy

### Step 8: Create S3 Bucket

-   Upload static assets (images, HTML, CSS)
-   Configure permissions if required

### Step 9: Configure CloudWatch Alarm

-   Metric: CPU Utilization
-   Threshold: \> 70%
-   Action: Trigger Auto Scaling

### Step 10: Testing

-   Access application using ALB DNS Name
-   Verify load balancing between instances
-   Test scaling by generating CPU load

------------------------------------------------------------------------

## 📊 Services Used

  Service            Purpose
  ------------------ --------------------------------
  VPC                Isolated network environment
  Subnets            AZ-level distribution
  Internet Gateway   Public internet access
  NAT Gateway        Private subnet internet access
  EC2                Web server hosting
  ALB                Traffic distribution
  Auto Scaling       Automatic scaling
  S3                 Static storage
  CloudWatch         Monitoring & alarms

------------------------------------------------------------------------

## 📸 Proof of Implementation

Include the following screenshots:

1.  VPC & Subnet configuration\
2.  EC2 instances in private subnet\
3.  ALB Target Group health status\
4.  Auto Scaling Group configuration\
5.  CloudWatch CPU Alarm\
6.  Application running via ALB DNS

------------------------------------------------------------------------

## 🚀 Conclusion

This project demonstrates real-world cloud architecture design
principles including:

-   Fault Tolerance\
-   High Availability\
-   Elastic Scalability\
-   Secure Network Design

It reflects practical understanding of AWS core infrastructure services
and enterprise-level deployment strategies.

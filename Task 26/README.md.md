# 🌐 TASK 2 --- Azure Global Infrastructure + High Availability

## 📌 Project Overview

This project demonstrates deployment of a **highly available virtual
machine infrastructure** in Microsoft Azure using Availability Sets,
Availability Zones, Azure Load Balancer, and Azure Monitor.

The architecture ensures fault tolerance against hardware failures,
zone-level outages, and supports continuous availability of
applications.

------------------------------------------------------------------------

## 🎯 Objective

Deploy a highly available VM infrastructure using:

-   Resource Group
-   Virtual Network (VNet)
-   Availability Set
-   Availability Zones
-   Azure Load Balancer
-   Azure Monitor
-   Storage Account (Diagnostics)

------------------------------------------------------------------------

## 🏗️ Architecture Flowchart

``` mermaid
flowchart TD

    User --> LB[Azure Public Load Balancer]

    subgraph Availability Set
        VM1[VM 1 - Fault Domain 1]
        VM2[VM 2 - Fault Domain 2]
    end

    subgraph Availability Zone 1
        VM3[VM 3 - Zone 1]
    end

    subgraph Availability Zone 2
        VM4[VM 4 - Zone 2]
    end

    LB --> VM1
    LB --> VM2
    LB --> VM3
    LB --> VM4

    VM1 --> Monitor[Azure Monitor]
    VM2 --> Monitor
    VM3 --> Monitor
    VM4 --> Monitor

    Monitor --> Alert[Alert Rules]
    VM1 --> Storage[Storage Account - Diagnostics Logs]
    VM2 --> Storage
    VM3 --> Storage
    VM4 --> Storage
```

------------------------------------------------------------------------

## 🛠️ Step-by-Step Implementation

### Step 1: Create Resource Group

-   Navigate to Azure Portal
-   Create a new Resource Group for organizing resources

### Step 2: Create Virtual Network

-   Define VNet address space
-   Create required subnets

### Step 3: Deploy VMs in Availability Set

-   Create 2 Virtual Machines
-   Assign them to the same Availability Set
-   Ensure different Fault Domains & Update Domains

### Step 4: Deploy VMs in Availability Zones

-   Deploy 2 additional VMs
-   Place them in different Availability Zones (Zone 1 & Zone 2)

### Step 5: Create Public Azure Load Balancer

-   Assign Public IP
-   Configure Frontend IP configuration

### Step 6: Configure Backend Pool

-   Add all 4 VMs to Backend Pool

### Step 7: Configure Health Probe & Load Balancing Rule

-   Create Health Probe (HTTP/Port 80)
-   Configure Load Balancing Rule to distribute traffic

### Step 8: Enable Azure Monitor

-   Enable monitoring for all VMs
-   Create Alert Rule (e.g., CPU \> 70%)

### Step 9: Create Storage Account

-   Enable diagnostic logs
-   Store VM logs and metrics

### Step 10: Testing High Availability

-   Access application using Public IP
-   Shut down one VM
-   Verify traffic automatically routes to healthy VMs

------------------------------------------------------------------------

## 📊 Services Used

  Service               Purpose
  --------------------- ----------------------------------------
  Resource Group        Logical container for Azure resources
  Virtual Network       Network isolation
  Availability Set      Protection against hardware failures
  Availability Zones    Protection against datacenter failures
  Azure Load Balancer   Traffic distribution
  Azure Monitor         Performance monitoring
  Storage Account       Diagnostic log storage

------------------------------------------------------------------------

## 📸 Proof of Implementation

Include the following screenshots:

1.  Resource Group overview\
2.  Virtual Network configuration\
3.  Availability Set configuration\
4.  VMs deployed in different Zones\
5.  Load Balancer Backend Pool\
6.  Health Probe & Rule configuration\
7.  Azure Monitor Alert Rule\
8.  Application running via Public IP\
9.  High availability test (VM stopped scenario)

------------------------------------------------------------------------

## 🚀 Conclusion

This project demonstrates:

-   Fault tolerance using Availability Sets\
-   Zone-level resilience using Availability Zones\
-   Centralized monitoring and alerting\
-   Load-balanced traffic distribution\
-   Production-grade high availability design

The implementation reflects enterprise-level Azure infrastructure best
practices for global availability and resilience.

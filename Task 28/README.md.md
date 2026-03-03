# Hybrid Architecture Simulation

## Objective

Simulate a secure on-prem to cloud architecture using: - Bastion Host
(Jump Server) - Public and Private Subnets - Route Tables - Security
Groups / NSG - Controlled SSH Access

------------------------------------------------------------------------

## Architecture Overview

This project demonstrates a secure hybrid cloud architecture where:

User → Bastion Host (Public Subnet) → Private VM (Private Subnet)

The Private VM is isolated from direct internet access and can only be
accessed through the Bastion Host.

------------------------------------------------------------------------

## Step-by-Step Implementation Guide

### Step 1: Create VPC/VNet with Public and Private Subnets

1.  Create a VPC/VNet (e.g., CIDR: 10.0.0.0/16)
2.  Create:
    -   Public Subnet (e.g., 10.0.1.0/24)
    -   Private Subnet (e.g., 10.0.2.0/24)
3.  Attach Internet Gateway to VPC (for public subnet access).

------------------------------------------------------------------------

### Step 2: Launch Bastion Host in Public Subnet

1.  Launch a VM in the Public Subnet.
2.  Assign a Public IP.
3.  Enable SSH (Port 22).
4.  Attach Security Group allowing:
    -   SSH (22) from your local machine IP only.

------------------------------------------------------------------------

### Step 3: Launch Private VM in Private Subnet

1.  Launch another VM in the Private Subnet.
2.  DO NOT assign a Public IP.
3.  Attach Security Group configured to allow:
    -   SSH only from Bastion Host private IP.

------------------------------------------------------------------------

### Step 4: Configure Security Groups / NSG

Bastion Security Group: - Allow SSH (22) from: - Your public IP

Private VM Security Group: - Allow SSH (22) ONLY from: - Bastion private
IP (e.g., 10.0.1.x)

This ensures layered access control.

------------------------------------------------------------------------

### Step 5: Update Route Tables

Public Subnet Route Table: - 0.0.0.0/0 → Internet Gateway

Private Subnet Route Table: - No direct route to Internet Gateway -
(Optional) NAT Gateway if outbound internet is required

This isolates the Private VM from inbound internet traffic.

------------------------------------------------------------------------

### Step 6: Access Private VM Using Bastion

1.  SSH into Bastion: ssh user@`<Bastion_Public_IP>`{=html}

2.  From Bastion, SSH into Private VM: ssh
    user@`<Private_VM_Private_IP>`{=html}

This creates a secure jump-server architecture.

------------------------------------------------------------------------

### Step 7: Verification

Attempt: ssh user@`<Private_VM_Public_IP>`{=html}

Result: Connection should fail (no public IP assigned).

Also verify: - Private VM is not reachable via ping from the internet. -
Only Bastion can access Private VM over SSH.

------------------------------------------------------------------------

## Traffic Flow Diagram

User \| \| SSH (Port 22) v Bastion Host (Public Subnet) \| \| SSH (Port
22) v Private VM (Private Subnet)

Key Points: - Private VM has no public exposure. - All inbound access is
controlled. - Route tables enforce network isolation. - Security groups
provide instance-level filtering.

------------------------------------------------------------------------

## Security Best Practices

-   Restrict SSH access to specific IP addresses.
-   Use SSH key authentication (disable password login).
-   Enable logging and monitoring.
-   Use Multi-Factor Authentication (MFA) where supported.
-   Regularly rotate SSH keys.

------------------------------------------------------------------------

## Expected Outcome

✔ Bastion Host accessible from internet\
✔ Private VM NOT accessible directly\
✔ Private VM accessible only through Bastion\
✔ Proper route table isolation configured\
✔ Controlled and secure hybrid architecture implemented

------------------------------------------------------------------------

## Conclusion

This simulation demonstrates a secure hybrid cloud pattern using: -
Network segmentation - Jump server architecture - Controlled access
mechanisms - Route isolation

This architecture is widely used in enterprise environments to secure
production workloads.

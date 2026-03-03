# IAM + RBAC + Least Privilege (AWS + Azure)

## 📌 Objective

Implement Role-Based Access Control (RBAC) with Least Privilege
principles in:

-   AWS IAM
-   Azure Microsoft Entra ID

This project demonstrates secure access control by granting only
necessary permissions to users.

------------------------------------------------------------------------

# 🔵 Part 1: AWS IAM Implementation

## Step 1: Create IAM User

-   Go to IAM Dashboard
-   Create user named: **Developer**
-   Enable AWS Management Console access

## Step 2: Attach EC2 Full Access Policy

-   Attach managed policy:
    -   AmazonEC2FullAccess

This allows full control over EC2 services.

------------------------------------------------------------------------

## Step 3: Create Custom Policy (Deny S3 Delete)

Go to IAM → Policies → Create Policy → JSON

Use the following policy:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject",
        "s3:DeleteBucket"
      ],
      "Resource": "*"
    }
  ]
}
```

Policy Name: **DenyS3DeletePolicy**

------------------------------------------------------------------------

## Step 4: Create IAM Role & Attach Policy

-   Create new IAM Role
-   Trusted Entity: AWS Service (EC2 or as required)
-   Attach:
    -   DenyS3DeletePolicy

Assign role to Developer user (or via EC2 instance role as per design).

------------------------------------------------------------------------

## Step 5: Testing (AWS)

✅ EC2: - Launch instance → Should Work

❌ S3: - Try deleting object or bucket → Should Fail (Access Denied)

This confirms Least Privilege enforcement.

------------------------------------------------------------------------

# 🟢 Part 2: Azure RBAC Implementation

## Step 6: Open Azure Portal

Go to: Microsoft Entra ID (formerly Azure AD)

------------------------------------------------------------------------

## Step 7: Create New User

-   Go to Users → New User
-   Create user with required credentials

------------------------------------------------------------------------

## Step 8: Assign Reader Role on Resource Group

-   Go to Resource Group
-   Access Control (IAM)
-   Add Role Assignment
-   Select Role: **Reader**
-   Assign to new user

This allows viewing resources but not modifying them.

------------------------------------------------------------------------

## Step 9: Assign Contributor Role on Specific VM

-   Go to Virtual Machine
-   Access Control (IAM)
-   Add Role Assignment
-   Select Role: **Contributor**
-   Assign to same user

This allows managing that specific VM only.

------------------------------------------------------------------------

# 🔐 Security Concept Demonstrated

  Platform   Role        Scope            Access Level
  ---------- ----------- ---------------- --------------
  AWS        Developer   EC2              Full
  AWS        Developer   S3 Delete        Denied
  Azure      User        Resource Group   Reader
  Azure      User        Specific VM      Contributor

------------------------------------------------------------------------

# 🎯 Key Learnings

-   Principle of Least Privilege
-   Custom IAM Policies
-   Explicit Deny overrides Allow (AWS)
-   Azure RBAC Scope Control
-   Fine-Grained Access Management
-   Secure Multi-Cloud Governance

------------------------------------------------------------------------

# 📷 Proof Required

AWS: - IAM User Screenshot - Custom Policy Screenshot - EC2 Success
Test - S3 Delete Access Denied Screenshot

Azure: - Entra ID User Screenshot - Reader Role Assignment Screenshot -
Contributor Role Assignment Screenshot

------------------------------------------------------------------------

# 🏁 Conclusion

This project demonstrates secure identity and access management across
AWS and Azure using:

-   AWS IAM Policies & Roles
-   Azure RBAC
-   Explicit Deny Rules
-   Scoped Role Assignments

It ensures controlled, minimal, and secure access following enterprise
cloud security best practices.


## 1. Over view 

- Creation of an Azure Storage Account
- Configuration of Azure Blob Storage
- Uploading blobs to a container
- Implementing Role-Based Access Control (RBAC)
- Simulating true Reader-only access using Microsoft Entra ID
- Validating access permissions
## 2. Resource Group Creation

A new Resource Group was created to logically organize all lab resources.

**Resource Group Name:** RG-Azure-Storage-Lab  
**Region:** Central India

## . Storage Account Creation

A General Purpose v2 Storage Account was created with the following configuration:

- Performance: Standard
- Redundancy: Locally Redundant Storage (LRS)
- Account Kind: StorageV2 (General Purpose v2)
- Secure transfer required: Enabled

## 4. Storage Account Overview

After deployment, the Storage Account was successfully provisioned.

Key Properties: - Location: Central India - Replication: LRS - Default Access Tier: Hot - Secure transfer: Enabled

## 5. Blob Container Creation

A Blob container named:

**lab-container**

was created inside the storage account.

## 6. Blob Upload

A sample file was uploaded successfully to test functionality.

Blob Details: - Name: unnamed.jpg - Blob Type: Block Blob - Access Tier: Hot

## 7. Microsoft Entra ID User Creation

A new test user was created to simulate restricted access.

**User Name:** storage-reader-test  
**User Type:** Member

## 8. Role Assignment (RBAC Configuration)

The following role was assigned:

Role: Reader  
Scope: This Storage Account

This ensures read-only access without write permissions.

## 9. Access Validation (Reader-Only Simulation)
The test user logged in using Microsoft Entra ID.

Expected Behavior: - User can view blobs - User cannot upload new blobs - User receives authorization error when attempting write operations

## 10. Effective Access Verification

Using Access Control (IAM) → Check Access:

Verified that: - Owner role is assigned at Subscription level (admin user) - Reader role is assigned to storage-reader-test at resource level
## 11. Security Best Practices Implemented

- Secure transfer required (HTTPS only)
- Least privilege principle applied
- Separate test user for RBAC validation
- No anonymous blob access enabled

## 12. Conclusion

This lab successfully demonstrated:

- Azure Blob Storage configuration
- Microsoft Entra ID user management
- Role-Based Access Control (RBAC)
- Practical validation of Reader-only permissions


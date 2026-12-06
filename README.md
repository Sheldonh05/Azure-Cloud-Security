# Hands-on configuration of access control, encryption key management, and backups in Microsoft Azure, applied to the marketing, accounting, and IT resource groups of a cloud lab environment.

## Configurations Implemented
- Role-Based Access Control (RBAC)
  - Separated access between the accounting, IT, and marketing departments to apply least privilege
  - Assigned each department's security group the Contributor role on its own resource group only
  - Tagged resources by department and verified in Access control (IAM) that each resource group lists only its matching department group
- Azure Key Vault
  - Restricted each department's key vault so that only that department's users hold access
  - Enabled soft delete and purge protection on each vault to prevent permanent loss of encryption keys
- Backups
  - Created a backup policy in a Recovery Services vault with a daily 7:00 PM Eastern Time schedule and 45-day daily retention
  - Set instant recovery snapshot retention to 3 days and assigned the virtual machines to the policy
## Tools
- Microsoft Azure portal
- Microsoft Entra ID (security groups)
- Azure RBAC (Access control / IAM)
- Azure Key Vault
- Azure Backup and Recovery Services vault
- Azure resource tags
## Skills
- Least-privilege access design and role assignment scoping
- Separation of duties between departments
- Encryption key management and protection
- Backup policy design based on recovery point and recovery time objectives
- Mapping security controls to NIST SP 800-53 and PCI DSS requirements
## What I Learned
- Scope drives access. Azure RBAC assignments are inherited from higher scopes, so assigning roles to groups at the resource group level, not to individuals at the subscription level, is the simplest way to apply least privilege.
- Management plane versus data plane. Key Vault Contributor does not grant access to secret values, but with the access policy permission model it can change who has access, which makes it a privilege-escalation path if assigned too broadly.
- Protect the keys as well as the data. Soft delete and purge protection keep deleted keys recoverable. Without the keys, encrypted data can be lost permanently.
- Recovery targets drive backup settings. The recovery point and recovery time objectives determine backup frequency, retention, and snapshot settings, and a backup that nobody verifies does not demonstrate compliance.
- Shared responsibility is where risk hides. Under IaaS, Microsoft secures the platform, but identity configuration, patching, network rules, and data protection remain the customer's job.
- Frameworks become practical when mapped to settings. Linking controls such as NIST AC-2, AC-6, SC-28, and CP-9 to specific Azure configurations made compliance requirements concrete.

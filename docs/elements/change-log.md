# Change Log

This document provides a detailed log of changes, updates, and enhancements made to the Elements API. It includes information on newly introduced features, improvements to existing functionalities, and any fixes applied. Stay up-to-date with the latest modifications to ensure optimal integration and utilization of the API.

## December 16, 2026

### Added

- `/partner/external/v3/general/customers/{customerId}/audit-logs` for retrieving a customer's Cloud Backup for Microsoft 365 audit log records.

- `/partner/external/v3/general/customers/{customerId}/restore-sessions` for retrieving a customer's Cloud Backup for Microsoft 365 restore jobs.

## December 2026

### Added

- `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/data-protection/users/search` for retrieving the protected status of users in the customer's tenant by Cloud Backup for Microsoft 365 and their protected objects.

- `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/customers/batch` for retrieving customers who have been assigned pooled subscriptions from a reseller under the current LAR.

- `/partner/external/v3/general/customers/{customerId}/iaas-paas/backup-status` for retrieving a customer's Cloud Backup for IaaS + PaaS backup status for each module.

- `/partner/external/v3/general/customers/{customerId}/iaas-paas/devops-discovery-details` for retrieving Azure DevOps discovery details of the Cloud Backup for IaaS + PaaS service for a customer.

- `/partner/external/v3/general/customers/{customerId}/iaas-paas/object-count` for retrieving the total and protected object counts by module for a customer's Cloud Backup for IaaS + PaaS service.

- `/partner/external/v3/general/customers/{customerId}/iaas-paas/used-size` for retrieving the protected size for each module in a customer's Cloud Backup for IaaS + PaaS service.

- `/partner/external/v3/general/customers/{customerId}/iaas-paas/storage-profile-size` for retrieving the size and storage type of each storage profile used for a customer's Cloud Backup for IaaS + PaaS service.

- `/partner/external/v3/general/customers/{customerId}/product/{product}/seats/history` for retrieving the daily user seat history for a customer's service.

## October 21, 2026

### Changed

- Enhanced the `partner/external/v3/general/customers/{customerId}/jobs/{jobId}/report-details` endpoint to support additional job types.

## October 2026

### Added 

- Introduced new endpoints for common features.  

  - `/external/v3/general/partners/storage-profile/batch` for retrieving storage profiles.

  - `/partner/external/v3/general/customers/{customerId}/jobs/{jobId}/report-details` for retrieving the backup job report details of the Cloud Backup for Microsoft 365 service. 

  - `/partner/external/v3/general/partners/report/auditlog/{date}` for retrieving common audit log records.

  - `/partner/external/v3/general/partners/t2-reseller/report/auditlog/{date}` for retrieving audit log records under LAR.

- Introduced new endpoints for User management.

  - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/agents` for retrieving information of hybrid agents.

### Changed

- Added the `tenantId` and `lastRunTime` parameters to the  `/partner/external/v3/general/customers/{customerId}/cloud-backup-m365/overview` endpoint.

- Supported Copilot Studio Agents as the value of the `jobModule` parameter in the `/partner/external/v3/general/customers/{customerId}/avpt-products/jobs/batch` endpoint.

## August 26, 2026
### Added 

- Introduced new endpoints for common features:

  - `/partner/external/v3/general/customers/connecttenant` for adding a customer's tenants to modules.

- Introduced new endpoints for large account resellers (LAR):

  - `/partner/external/v3/general/partners/t2-reseller/resellers/batch` for retrieving all resellers under the current LAR.

  - `/partner/external/v3/general/partners/t2-reseller/licenses/batch` for retrieving all pooled subscriptions under the current LAR.

  - `/partner/external/v3/general/partners/t2-reseller/licenses/{licenseId}/usage/batch` for retrieving allocation usage history of a pooled subscription.

  -  `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/licenses` for adding a new pooled subscription to a reseller or updating an existing pooled subscription for a reseller.

  - `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/licenses/batch` for retrieving all pooled subscriptions of a reseller under the current LAR.

  - `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/licenses/accept` for accepting the pooled subscriptions assigned to a reseller.

  - `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/licenses/reject` for rejecting the pooled subscriptions assigned to a reseller.

## August 2026

### Added 

- Introduced new endpoints for common features.  

  - `/partner/external/v3/general/customers/{customerId}/m365/backup/modules/{module}/protected-objects` for retrieving customer's protected objects of Cloud Backup for Microsoft 365.

- Introduced new endpoints for Azure cost management and Azure security management.

  - `/partner/external/v3/acm/customers/{customerId}/tenants/{tenantId}/issues` for retrieving Azure cost issues in a customer's tenant.
  
  - `/partner/external/v3/asm/customers/{customerId}/tenants/{tenantId}/issues` for retrieving Azure risk issues in a customer's tenant.

### Changed

- Supported Azure security management and Cloud Backup for Microsoft 365 services for the `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/product/{productName}/apps` and `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/apps/auth-link` endpoints.

- Added the identity provider type parameter to the `/partner/external/v3/general/customers` endpoint.

## June 2026

### Added 

- Introduced new endpoints for common features.  

   - `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}` for retrieving information of a Microsoft 365 tenant.

   - `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/auth-link` for generating an authorization link that can be used by customers to add their Microsoft 365 tenant to Elements.

   - `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/product/{productName}/apps` for retrieving the status of a service app for a Microsoft 365 tenant.

   - `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/apps/auth-link` for generating an authorization link that can be used by customers to authorize or re-authorize their service apps for a Microsoft 365 tenant.

- Introduced new endpoints for user management. 

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/local-users/{userId}/contact-information` for updating the contact information of a hybrid/local user.

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/local-users/{userId}/general-information` for updating the general information of a hybrid/local user.

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/isexternal` for updating the external user property of a user to indicate whether the user is an external user. 

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/local-users/{userId}/notes` for updateing the notes of a hybrid/local user.

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/local-users/{userId}/office` for updating the office information of a hybrid/local user.

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/local-users/{userId}/office-information` for updating the office location information of a hybrid/local user.

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/local-users/{userId}/profile` for updating the profile of a hybrid/local user.

    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/sponsor` for updating the sponsor of a user.

## April 2026

### Changed
  - Updated the job modules for the `/partner/external/v3/general/customers/{customerId}/products/jobs/batch` endpoint.

## December 2025

### Changed
  - Enhanced the `/partner/external/v3/general/customers/{customerId}/cloud-backup-m365/overview` endpoint to support page pagination.

## October 2025

### Added  

  - Introduced new endpoints for common features. 
    - `/partner/external/v3/general/customers/batch` for retrieving the information of all customers managed by the current partner.
    - `/partner/external/v3/general/customers` for onboarding a customer to the current partner.
    - `/partner/external/v3/general/customers/{customerId}/services` for adding a service for a customer.
    - `/partner/external/v3/general/customers/services/batch` for retrieving the services of customers managed by the current partner.
    - `/partner/external/v3/general/customers/{customerId}/3rd-party-products/type/{type}/tenants/batch` for retrieving the numbers of assigned and available user seats of customer's tenant.
    - `/partner/external/v3/general/customers/{customerId}/avpt-products/type/{productType}/overview` for retrieving the purchased user seats for AvePoint products of the customer.
    - `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/cloud-backup-m365/users/batch` for retrieving the protected status of users in the customer's tenant by Cloud Backup for Microsoft 365.
    - `/partner/external/v3/general/customers/{customerId}/cloud-backup-m365/overview` for retrieving the customer's protected data information of Cloud Backup for Microsoft 365.
    - `/partner/external/v3/general/customers/{customerId}/avpt-products/jobs/batch` for retrieving the job details of the backup services for a specific customer.
    - `/partner/external/v3/general/customers/{customerId}/scan-profiles/batch` for retrieving all scan profiles configured for a specific customer in AvePoint Online Services.
    - `/partner/external/v3/general/customers/{customerId}/scan-profiles/{scanProfileId}` for retrieving the details of a specific scan profile configured in AvePoint Online Services for a customer.
    - `/partner/external/v3/general/customers/{customerId}/scan-profiles/{scanProfileId}/changes` for retrieving the daily scan profile changes in AvePoint Online Services for a customer.
  - Introduced new endpoints for baseline management.  
    - `/partner/external/v3/bm/baselines` for creating a baseline from a tenant to establish benchmarks for tenant configurations.
    - `/partner/external/v3/bm/baselines/batch` for retrieving the general information of baselines.
    - `/partner/external/v3/bm/baselines/{baselineId}/reports` for retrieving the report details of a baseline creation job.
    - `/partner/external/v3/bm/customers/{customerId}/tenants/{tenantId}/process-center/jobs/batch` for retrieving job information from the Process center page.
     - `/partner/external/v3/bm/tenants/batch` for retrieving the general information of tenants added to the Baseline Management module.
     - `/partner/external/v3/bm/customers/{customerId}/tenants/{tenantId}/actions` for monitoring a tenant by performing specific actions to the tenant.
  - Introduced new endpoints for risk management.
    - `/partner/external/v3/rm/customers/{customerId}/tenants/{tenantId}/detection/rules` for retrieving all matched risk rules for a specific tenant.
    - `/partner/external/v3/rm/customers/{customerId}/tenants/{tenantId}/detection/rules/{ruleId}/hit-items` for retrieving the objects that violate a specific risk rule.
  - Introduced new endpoints for user management.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/overview/security/users` for retrieving information of security users in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}` for retrieving information of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/batch` for retrieving information of multiple users in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/account-information` for updating information of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/birthday` for updating the birthday of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/contact-information` for updating the contact information of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/alternate-email-address` for updating the alternate email address of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/general-information` for updating the general information of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/istest` for updating the test user property of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/manager` for updating the manager of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/office` for updating the office information of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/office-information` for updating the office location information of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/users/{userId}/password-setting` for updating the password setting of a specific user in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/overview/security/compliances/workflows` for retrieving information of workflows in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/overview/security/compliances/actions` for retrieving the risky action count in a customer's tenant.
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/overview/security/compliances/workflows/{workflowId}` for retrieving compliance information of a specific workflow in a customer's tenant. 
    - `/partner/external/v3/um/customers/{customerId}/tenants/{tenantId}/overview/security/compliances/signins` for retrieving users' sign-in information in a customer's tenant.
  - Introduced new endpoints for workspace management.
    - `/partner/external/wm/customers/{customerId}/tenants/{tenantId}/overview/workspace`	for retrieving the workspace overview statistics of a specific tenant.
    - `/partner/external/wm/customers/{customerId}/tenants/{tenantId}/overview/data-protection/compliance-rate` for retrieving the compliance statistics of workspaces for a specific tenant.
    - `/partner/external/wm/customers/{customerId}/tenants/{tenantId}/overview/dspm/insights` for retrieving the data security posture statistics of a specific tenant.
    - `/partner/external/wm/customers/{customerId}/tenants/{tenantId}/overview/data-protection/ransomware-detection` for retrieving the data protection statistics of a specific tenant.

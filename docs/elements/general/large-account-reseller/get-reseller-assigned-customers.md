# Retrieve Customer Information of a Reseller

Use this API to retrieve customers who have been assigned pooled subscriptions from a reseller under the current LAR.

## Permission

The following permission is required to call the API. You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
|---|---|
| `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/customers/batch` | elements.t2.resellers.read.all |

## Request

This section provides details on the HTTP method and endpoint used to retrieve customer information.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/partner/external/v3/general/partners/t2-reseller/resellers/{resellerId}/customers/batch` | Retrieve customer information of a managed reseller. |

### URL Parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| resellerId | The ID of the managed reseller whose customer information is requested. | string | Yes |

### Query Parameters

This section outlines the parameters that allow users to specify pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| pageIndex | The starting number of the page to retrieve the customers. The default value is 1. | integer | No |
| pageSize | The number of objects to display on one page. The default value is 50 and the maximum value allowed is 100. | integer | No |

### Request Body Parameters

This section outlines the request body used to specify customers you want to retrieve.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerIds | The ID of the customer to be retrieved. | `list<string>` | No |

## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

| Field | Description | Type |
| --- | --- | --- |
| data | The information of the customers. | `list<ResellerCustomer>` |
| metadata.pageIndex | The current page number. | integer |
| metadata.pageSize | The number of records on the current page. | integer |
| metadata.totalCount | The total number of customers. | integer |

**Customer Information**

| Field | Description | Type |
| --- | --- | --- |
| customerId | The ID of the customer. | string |
| email | The email address of the customer. | string |
| organizationName | The name of the customer's organization. | string |
| product | The pooled subscription code. <ul><li>**32** - Cloud Backup for Salesforce - Backup</li><li>**2048** - Cloud Backup for Microsoft 365</li><li>**4096** - Cloud Management</li><li>**8192** - Cloud Archiving</li><li>**65536** - Opus -  Discovery and analysis</li><li>**131072** - Cloud Backup for Dynamics 365</li><li>**4194304** - Insights for Microsoft 365</li><li>**8388608** - Policies for Microsoft 365</li><li>**16777216** - Fly - Global Objects</li><li>**33554432** - Cloud Backup for Google Workspace</li><li>**67108864** - Cense</li><li>**134217728** - Enpower</li><li>**1073741824** - Cloud Backup for IaaS + PaaS - User Seats</li><li>**257** - TyGraph-Enterprise</li><li>**260** - Cloud Backup for Microsoft 365-Power Platform</li><li>**264** - Opus-Storage Optimization</li><li>**266** - TyGraph - Copilot only</li><li>**270** - Cloud Backup for Exchange Online & OneDrive</li><li>**271** - Cloud Backup for IaaS + PaaS - Capacity (CAP Gateway)</li><li>**272** - Cloud Backup for Salesforce-Backup</li><li>**273** - Cloud Backup for IaaS + PaaS - Units (CAP Gateway)</li><li>**276** - Cloud Backup for IaaS + PaaS - Capacity (SaaS Infrastructure)</li><li>**277** - Insights for Microsoft 365 - Google</li><li>**278** - Azure security management - Capacity (CAP Gateway)</li><li>**279** - Azure security management - Units (CAP Gateway)</li><li>**280** - Azure security management - Capacity (SaaS Infrastructure)</li><li>**281** - Cloud Backup for Google Workspace - Classroom User Seat</li><li>**282** - Cloud Backup for Google Workspace - Classroom Object</li><li>**40** - Baseline management</li><li>**42** - Workspace management</li><li>**49** - User management</li><li>**65** - Workspace management - Storage optimization</li></ul> | integer |
| poolName | The properties of the pooled subscription that has been assigned to the customer. | string |
| allocatedCount | The allocated units to the customer. | integer |
| expirationTime | The expiration time of the pooled subscription in ISO 8601 format. | string |
| unit | The unit of the allocated pooled subscription. | string |
| assignPoolTime | The assigned time of the pooled subscription in ISO 8601 format. | string |
| storageName | The storage type of backup services. | string |

## Request Sample

To use this API, send a POST request to the specified endpoint, including necessary parameters as defined in the references.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/partners/t2-reseller/resellers/1f45g43c-****-bbbb-****-7fs394hn0693/customers/batch?pageIndex=1&pageSize=50
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status code, refer to [Http Status Code](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#http-status-code).

```json
{
    "data": [
        {
            "customerId": "9d32f11c-****-bbbb-****-8fa729bc6103", // The ID of the customer
            "email": "user@domain.com", // The email of the customer
            "organizationName": "Organization Name", // The name of the customer's organization
            "product": 2048, // The pooled subscription code; 2048 represents Cloud Backup for Microsoft 365
            "poolName": "Unlimited organizations, Standard (3‑years retention), Prepaid", // The properties of the pooled subscription
            "allocatedCount": 10, // The allocated count of the pooled subscription to the customer
            "expirationTime": "2025-12-31T23:59:59Z", // The expiration time of the pooled subscription
            "unit": "", // The unit of the pooled subscription
            "assignPoolTime": "2025-10-18T00:00:00Z", // The assigned time of the pooled subscription
            "storageName": "AvePoint storage" // The name of the storage associated with the pooled subscription
        }
    ],
    "metadata": {
        "pageIndex": 1, // The current display page
        "pageSize": 50, // The number of records on the display page
        "totalCount": 1 // The total number of records matching the query parameters
    }
}

```

# Retrieve Cloud Backup for IaaS + PaaS Azure DevOps Discovery Details

Use this API to retrieve Azure DevOps discovery details of the Cloud Backup for IaaS + PaaS service for a customer.

## Permission

The following permission is required to call the API.  
You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/iaas-paas/devops-discovery-details` | `elements.license.read.all` |

## Request

This section outlines the details of the HTTP method and endpoint used to retrieve Azure DevOps discovery details for a customer.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/partner/external/v3/general/customers/{customerId}/iaas-paas/devops-discovery-details` | Retrieves Azure DevOps discovery details. |

### URL Parameters

This section specifies the customer whose DevOps discovery details are requested.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |

### Query Parameters

This section outlines the parameters that allow users to specify pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| pageIndex | The starting number of the page to retrieve the Azure DevOps discovery details. The default value is 1. | integer | No |
| pageSize | The number of records to be retrieved per page. The default value is 50 and the maximum value allowed is 100. | integer | No |

## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

| Field | Description | Type |
| --- | --- | --- |
| data | The Azure DevOps discovery details records. | `list<DevOpsDiscoveryDetails>` |
| metadata.pageIndex | The current page number. | integer |
| metadata.pageSize | The number of records on the current page. | integer |
| metadata.totalCount | The total number of records. | integer |

**DevOps Discovery Details**

This section outlines the fields included in each Azure DevOps discovery details record.

| Field | Description | Type |
| --- | --- | --- |
| organizationId | The organization ID. | string |
| organizationName | The organization name. | string |
| appProfileId | The app profile ID. | string |
| appProfileName | The app profile name. | string |
| totalRepoCount | The total number of repositories. | integer |
| protectedRepoCount | The number of protected repositories. | integer |

## Request Sample

To use this API, send a GET request to the specified endpoint, including pagination query parameters as needed.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/c9a3e7d1-aaaa-bbbb-cccc-3b6f9e2c7a4d/iaas-paas/devops-discovery-details?pageIndex=1&pageSize=50
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status code, refer to [Http Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "organizationId": "3f2a9c1e-****-bbbb-****-1a2b3c4d5e6f", // The organization ID
      "organizationName": "Organization A", // The organization name
      "appProfileId": "a8d4e6f2-****-bbbb-****-9b0c1d2e3f4a", // The app profile ID
      "appProfileName": "Example app profile", // The app profile name
      "totalRepoCount": 20, // The total number of repositories
      "protectedRepoCount": 15 // The number of protected repositories
    }
  ],
  "metadata": {
    "pageIndex": 1, // The current display page
    "pageSize": 50, // The number of records on the display page
    "totalCount": 1 // The total number of records matching the query parameters
  }
}
```

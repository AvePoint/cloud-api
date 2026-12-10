# Retrieve Cloud Backup for IaaS + PaaS Protected Size

Use this API to retrieve the protected size for each module in a customer's Cloud Backup for IaaS + PaaS service.

## Permission

The following permission is required to call the API.  
You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/iaas-paas/used-size` | `elements.license.read.all` |

## Request

This section outlines the details of the HTTP method and endpoint used to retrieve a customer's Cloud Backup for IaaS + PaaS protected size.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/partner/external/v3/general/customers/{customerId}/iaas-paas/used-size` | Retrieves protected size for each service type. |

### URL Parameters

This section specifies the customer whose protected size is requested.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |

### Query Parameters

This section outlines the parameters that allow users to specify pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| pageIndex | The starting number of the page to retrieve the customer's protected size records. The default value is 1. | integer | No |
| pageSize | The number of records to be retrieved per page. The default value is 50 and the maximum value allowed is 100. | integer | No |


## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

| Field | Description | Type |
| --- | --- | --- |
| data | The Cloud Backup for IaaS + PaaS protected size records. | `list<ServiceUsedSize>` |
| metadata.pageIndex | The current page number. | integer |
| metadata.pageSize | The number of records on the current page. | integer |
| metadata.totalCount | The total number of records. | integer |

**Protected Size**

This section outlines the fields included in each protected size record.

| Field | Description | Type |
| --- | --- | --- |
| serviceType | The service module. <ul><li>**1** - Azure Virtual Machine</li><li>**2** - Microsoft Entra ID</li><li>**4** - Azure Storage</li><li>**8** - Amazon EC2</li><li>**64** - Admin Portal Settings</li><li>**128** - Native Azure SQL Backup Monitoring</li><li>**256** - Azure DevOps</li><li>**512** - Azure SQL Backup</li><li>**1024** - Azure AD B2C</li><li>**1025** - Google VM Instance</li><li>**1027** - SQL Server</li><li>**1028** - Azure VMware</li><li>**1029** - Google Cloud Storage</li><li>**1030** - Azure Cosmos DB</li><li>**1031** - Azure PostgreSQL</li><li>**1032** - Entra External ID</li><li>**1033** - Amazon Storage</li><li>**1034** - Azure Kubernetes Service</li><li>**1035** - Amazon Aurora and RDS</li><li>**1036** - Amazon Elastic Kubernetes Service</li><li>**1037** - Google Kubernetes Engine</li></ul> | integer |
| size | The protected size of the module. | long |

## Request Sample

To use this API, send a GET request to the specified endpoint, including pagination query parameters as needed.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/a8d4e6b2-****-bbbb-****-6f2c8d1a4b3e/iaas-paas/used-size?pageIndex=1&pageSize=50
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status code, refer to [Http Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "serviceType": 1, // The service module; 1 represents Virtual Machine
      "size": 1024 // The size used by the module
    }
  ],
  "metadata": {
    "pageIndex": 1, // The current display page
    "pageSize": 50, // The number of records on the display page
    "totalCount": 1 // The total number of records matching the query parameters
  }
}
```

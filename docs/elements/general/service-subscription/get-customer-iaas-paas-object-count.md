# Retrieve Cloud Backup for IaaS + PaaS Objects by Module

Use this API to retrieve the total and protected object counts by module for a customer's Cloud Backup for IaaS + PaaS service.

## Permission

The following permission is required to call the API.  
You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/iaas-paas/object-count` | `elements.license.read.all` |

## Request

This section outlines the details of the HTTP method and endpoint used to retrieve total and protected object counts by module for a customer.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/partner/external/v3/general/customers/{customerId}/iaas-paas/object-count` | Retrieves total and protected object counts by module. |

### URL Parameters

This section specifies the customer whose object counts are requested.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |

### Query Parameters

This section outlines the parameters that allow users to specify pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| pageIndex | The starting number of the page to retrieve the objects. The default value is 1. | integer | No |
| pageSize | The number of records to be retrieved per page. The default value is 50 and the maximum value allowed is 100. | integer | No |

## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

| Field | Description | Type |
| --- | --- | --- |
| data | The object count records. | `list<ObjectCount>` |
| metadata.pageIndex | The current page number. | integer |
| metadata.pageSize | The number of records on the current page. | integer |
| metadata.totalCount | The total number of records. | integer |

**Object Count**

This section outlines the fields included in each object count record.

| Field | Description | Type |
| --- | --- | --- |
| module | Module. <ul><li>**0** - All</li><li>**1** - Azure Virtual Machine</li><li>**2** - Microsoft Entra ID</li><li>**4** - Azure Storage</li><li>**8** - Admin Portal Settings</li><li>**16** - Common</li><li>**32** - Amazon EC2</li><li>**64** - Native Azure SQL Backup Monitoring</li><li>**128** - Azure DevOps</li><li>**256** - Azure SQL Backup</li><li>**512** - Azure AD B2C</li><li>**1024** - Google VM Instance</li><li>**2048** - SQL Server</li><li>**4096** - Azure VMware</li><li>**8192** - Google Cloud Storage</li><li>**16384** - Azure Cosmos DB</li><li>**32768** - Azure PostgreSQL</li><li>**20000** - Amazon Storage</li><li>**20001** - Entra External ID</li><li>**20002** - Azure Kubernetes Service</li><li>**20003** - Amazon Aurora and RDS</li><li>**20004** - Amazon Elastic Kubernetes Service</li><li>**20005** - Google Kubernetes Engine</li></ul> | integer |
| totalObjectCount | The total number of objects of the module. | int64 |
| protectedObjectCount | The number of protected objects of the module. | int64 |

## Request Sample

To use this API, send a GET request to the specified endpoint, including pagination query parameters as needed.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/6c1b8e3d-****-bbbb-****-5a6b7c8d9e0f/iaas-paas/object-count?pageIndex=1&pageSize=50
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status code, refer to [Http Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "module": 1, // The module; 1 represents Virtual Machine
      "totalObjectCount": 120, // The total number of objects
      "protectedObjectCount": 100 // The number of protected objects
    }
  ],
  "metadata": {
    "pageIndex": 1, // The current display page
    "pageSize": 50, // The number of records on the display page
    "totalCount": 1 // The total number of records matching the query parameters
  }
}
```

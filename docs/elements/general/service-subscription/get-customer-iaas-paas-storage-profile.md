# Retrieve Cloud Backup for IaaS + PaaS Storage Profile

Use this API to retrieve the size and storage type of each storage profile used for a customer's Cloud Backup for IaaS + PaaS service.

## Permission

The following permission is required to call the API.  
You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/iaas-paas/storage-profile-size` | `elements.license.read.all` |

## Request

This section outlines the details of the HTTP method and endpoint used to retrieve storage profile information for a customer.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/partner/external/v3/general/customers/{customerId}/iaas-paas/storage-profile-size` | Retrieves storage profile information. |

### URL Parameters

This section specifies the customer whose storage profile information is requested.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |

### Query Parameters

This section outlines the parameters that allow users to specify pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| pageIndex | The starting number of the page to retrieve the storage profile information. The default value is 1. | integer | No |
| pageSize | The number of records to be retrieved per page. The default value is 50 and the maximum value allowed is 100. | integer | No |

## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

| Field | Description | Type |
| --- | --- | --- |
| data | The storage profile records. | `list<StorageProfileSize>` |
| metadata.pageIndex | The current page number. | integer |
| metadata.pageSize | The number of records on the current page. | integer |
| metadata.totalCount | The total number of storage profile records. | integer |

**Storage Profile Records**

This section outlines the fields included in each storage profile record.

| Field | Description | Type |
| --- | --- | --- |
| profileId | The storage profile ID. | string |
| profileName | The storage profile name. | string |
| profileSize | The size of the storage profile. | long |
| storageType | The storage type. <ul><li>**0** - Microsoft Azure Storage</li><li>**1** - AvePoint Storage</li><li>**2** - Amazon S3</li><li>**3** - Amazon Storage - Compatible Storage</li><li>**4** - IBM Storage Protect - S3</li><li>**5** - IBM Cloud Object Storage</li><li>**6** - Amazon Storage</li><li>**7** - Google Cloud Storage</li><li>**8** - GCP Storage</li><li>**9** - SFTP</li><li>**10** - FTP</li></ul> | integer |
| isInvalid | Whether the storage profile is invalid. | boolean |

## Request Sample

To use this API, send a GET request to the specified endpoint, including pagination query parameters as needed.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/7c1e5a9d-****-bbbb-****-9b7f1c5d8e2a/iaas-paas/storage-profile-size?pageIndex=1&pageSize=50
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status code, refer to [Http Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "profileId": "e4b8d2f6-****-bbbb-****-7c2a6e9b1d4f", // The storage profile ID
      "profileName": "Example profile", // The storage profile name
      "profileSize": 1024, // The size of the storage profile
      "storageType": 0, // The storage type; 0 represents Microsoft Azure Storage
      "isInvalid": false // Whether the storage profile is invalid
    }
  ],
  "metadata": {
    "pageIndex": 1, // The current display page
    "pageSize": 50, // The number of records on the display page
    "totalCount": 1 // The total number of records matching the query parameters
  }
}
```

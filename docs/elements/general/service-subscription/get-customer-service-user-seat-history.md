# Retrieve Customer Service User Seat History

Use this API to retrieve the daily user seat history for a customer's service.

## Permission

The following permission is required to call the API.  
You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/product/{product}/seats/history` | `elements.license.read.all` |

## Request

This section outlines the details of the HTTP method and endpoint used to retrieve daily user seat history for a customer.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/partner/external/v3/general/customers/{customerId}/product/{product}/seats/history` | Retrieve daily user seat history for a customer's service. |

### URL Parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |
| product | The service code. Currently, only `2048` (Cloud Backup for Microsoft 365 ) is supported. | integer | Yes |

### Query Parameters

This section outlines the parameters that allow users to specify pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| pageIndex | The starting number of the page to retrieve the history. The default value is 1. | integer | No |
| pageSize | The number of records to be retrieved per page. The default value is 50 and the maximum value allowed is 100. | integer | No |

### Request Body Parameters

This section outlines the request body parameters used to filter history by time range. Specify both `start` and `end` to apply the filter. The range bounds are inclusive. If either value is omitted or blank, the time range is not applied and the data of the last 365 days will be retrieved.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| start | The start time of the history to retrieve in ISO 8601 format. | string | No |
| end | The end time of the history to retrieve in ISO 8601 format. | string | No |

```json
{
  "start": "2026-05-01T12:00:00Z",
  "end": "2026-05-30T12:00:00Z"
}
```

The start time cannot be later than the end time.

## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body. History is grouped by UTC calendar day, and only the latest history for each day is included.

| Field | Description | Type |
| --- | --- | --- |
| data | User seat history records. | `list<CustomerServiceUserSeatHistory>` |
| metadata.pageIndex | The current page number. | integer |
| metadata.pageSize | The number of records on the current page. | integer |
| metadata.totalCount | The total number of matching daily records. | integer |

**User Seat History Records**

This section outlines the fields included in each daily user seat history record.

| Field | Description | Type |
| --- | --- | --- |
| date | The time of the latest history for the day in ISO 8601 format. | string |
| assignedUserSeat | The number of assigned user seats. | integer |
| o365UserSeat | The total number of available user seats. | integer |
| skus | The SKU seat details recorded for the day. | `list<O365SKUS>` |

Each `skus` item contains:

| Field | Description | Type |
| --- | --- | --- |
| licenseId | The license ID. | string |
| licenseName | The license name. | string |
| assignedUserSeat | The number of assigned user seats for the SKU. | integer |

## Request Sample

To use this API, send a POST request to the specified endpoint with pagination query parameters as needed.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/3f2a9c1e-aaaa-bbbb-cccc-2d1b8a5e3c7f/product/2048/seats/history?pageIndex=1&pageSize=50
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status code, refer to [Http Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "date": "2026-05-30T12:00:00Z", // The date of the latest history entry for the day in ISO 8601 format
      "assignedUserSeat": 25, // The number of assigned user seats
      "o365UserSeat": 30, // The number of Microsoft 365 user seats
      "skus": [
        {
          "licenseId": "CCIBOTS_PRIVPREV_VIRAL", // The license ID
          "licenseName": "Microsoft Copilot Studio Viral Trial", // The license name
          "assignedUserSeat": 25 // The number of assigned user seats for the SKU
        }
      ]
    }
  ],
  "metadata": {
    "pageIndex": 1, // The current display page
    "pageSize": 50, // The number of records on the display page
    "totalCount": 1 // The total number of records matching the query parameters
  }
}
```

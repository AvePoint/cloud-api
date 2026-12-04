# Has Archived Site Collection Data

Use this API to check whether archived data exists for a site collection.

## Permission

The following permission is required to call this API.   
You must register an app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
|---|---|
| `/records/restore/site-collections` | records.readwrite.all |

## Request

This section outlines the HTTP method and endpoint used for checking whether archived data exists for a site collection.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/records/restore/site-collections` | Checks whether archived data exists for a site collection. |

## Request Parameters

| Parameter | Description | Type | Required? |
|---|---|---|---|
| scope | The URL of the target site collection. | string | Yes |

## Response

The API response uses the standard Public API response format. The archived data check result is returned in `data`.

| Parameter | Description | Type |
|---|---|---|
| statusCode | The HTTP status code. | integer |
| message | The result message. | string |
| timestamp | The response timestamp. | string |
| traceId | The request trace identifier. | string |
| data | The archived data check result. | object |

**Data Details**

| Parameter | Description | Type |
|---|---|---|
| hasArchivedData | Indicates whether archived data exists for a site collection. | boolean |
| scope | The URL of the target site collection. | string |

## Request Sample

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined. The following request is an API call to the AvePoint Opus environment in the US - East region.

```json
https://graph-us.avepointonlineservices.com/records/restore/site-collections?scope=https://contoso.sharepoint.com/sites/Finance
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

```json
{
  "statusCode": 200, // The HTTP status code
  "message": "OK", // The result message
  "timestamp": "2026-06-29T08:31:12Z", // The response timestamp
  "traceId": "00000000-****-****-****-000000000000", // The request trace identifier
  "data": { // The archived data check result
	"hasArchivedData": true, // Indicates whether archived data exists for a site collection
	"scope": "https://contoso.sharepoint.com/sites/Finance" // The URL of the target site collection
  }
}
```

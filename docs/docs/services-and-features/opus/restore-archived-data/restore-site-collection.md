# Restore Site Collection

Use this API to start a job for restoring the archived data of a site collection.

## Permission

The following permission is required to call this API.   
You must register an app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
|---|---|
| `/records/restore/site-collections` | records.readwrite.all |

## Request

This section outlines the HTTP method and endpoint used to start a job for restoring the archived data of a site collection.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/records/restore/site-collections` | Starts a job for restoring the archived data of a site collection. |

## Request Parameters

The API requires a JSON request body.

| Parameter | Description | Type | Required? |
|---|---|---|---|
| scope | The URL of the target site collection. | string | Yes |
| conflictResolution | The conflict resolution for primary content.<ul><li> **0** - Overwrite</li><li>**1** - Skip</li><li> **2** - Append</li></ul> | integer | No |
| appsConflictResolution | The conflict resolution for app data.<ul><li> **0** - Overwrite</li><li>**1** - Skip</li><li> **2** - Append</li></ul> | integer | No |
| includeWorkflowDefinition | Indicates whether to include workflow definitions in the restore operation. | boolean | No |
| includeSharingLink | Indicates whether to include sharing links in the restore operation. | boolean | No |
| siteAdministratorUserPrincipalName | The User Principal Name (UPN) of the Microsoft 365 account to assign to the Site admins group of the site collection being restored. | string | No |

## Response

The API response uses the standard Public API response format. The restore job identifier is returned in `data`.

| Parameter | Description | Type |
|---|---|---|
| statusCode | The HTTP status code. | integer |
| message | The result message. | string |
| timestamp | The response timestamp. | string |
| traceId | The request trace identifier. | string |
| data | The restore execution result. | object |

**Data Details**

| Parameter | Description | Type |
|---|---|---|
| jobId | The ID of the restore job. You can use this job ID for tracking job status and progress. | string |

## Request Sample

To use this API, send a `POST` request to the specified endpoint, including necessary parameters as defined. The following request is an API call to the AvePoint Opus environment in the US - East region. 

**URL**
```json
https://graph-us.avepointonlineservices.com/records/restore/site-collections
```
**Body (raw-JSON)**

```json
{
  "scope": "https://contoso.sharepoint.com/sites/Finance", // The URL of the target site collection
  "conflictResolution": 1, // The conflict resolution for primary content
  "appsConflictResolution": 1, // The conflict resolution for app data
  "includeWorkflowDefinition": false, // Indicates whether to include workflow definitions in the restore operation
  "includeSharingLink": false, // Indicates whether to include sharing links in the restore operation
  "siteAdministratorUserPrincipalName": "admin@contoso.com", // The User Principal Name (UPN) of the Microsoft 365 account to assign to the Site admins group of the site collection being restored
}
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

```json
{
  "statusCode": 200, // The HTTP status code
  "message": "OK", // The result message
  "timestamp": "2026-06-29T08:31:12Z", // The response timestamp
  "traceId": "00000000-****-****-****-000000000000", // The request trace identifier
  "data": { // The restore execution result
	"jobId": "RS2026****************" // The ID of the restore job
  }
}
```

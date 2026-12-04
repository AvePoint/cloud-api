# Get Restore Job Basic Information and Progress

Use this API to get the basic information and progress of a restore job.

## Permission

The following permission is required to call this API.   
You must register an app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
|---|---|
| `/records/jobs/{jobId}/basic-info` | records.readwrite.all |

## Request

This section outlines the HTTP method and endpoint used to get the basic information and progress of a restore job.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/records/jobs/{jobId}/basic-info` | Gets the basic information and progress of a restore job. |

## Request Parameters

| Parameter | Description | Type | Required? |
|---|---|---|---|
| jobId | The ID of the restore job. | string | Yes |

## Response

The API response uses the standard Public API response format. The restore job details are returned in `data`.

| Parameter | Description | Type |
|---|---|---|
| statusCode | The HTTP status code. | integer |
| message | The result message. | string |
| timestamp | The response timestamp. | string |
| traceId | The request trace identifier. | string |
| data | The restore job basic information and progress. | object |

**Job Details**

| Parameter | Description | Type |
|---|---|---|
| id | The restore job ID. | string |
| status | The restore job status.<ul><li> **-1** - None</li><li>**0** - Waiting</li><li> **1** - In progress</li><li> **2** - Finished</li><li> **3** - Failed</li><li> **4** - Finished with exception</li><li> **5** - Stopped</li><li> **6** - Skipped</li><li> **7** - Stopping</li><li> **8** - Calculating</li><li> **9** - Pending</li><li> **10** - Timed out</li></ul> | integer |
| progress | The percentage of the restore job that has been completed. | integer |
| startTime | The restore job start time. | string |
| finishTime | The restore job finish time. | string |

## Request Sample

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined. The following request is an API call to the AvePoint Opus environment in the US - East region.

```json
https://graph-us.avepointonlineservices.com/records/jobs/RS2026****************/basic-info
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

```json
{
  "statusCode": 200, // The HTTP status code
  "message": "OK", // The result message
  "timestamp": "2026-06-29T08:31:12Z", // The response timestamp
  "traceId": "00000000-****-****-****-000000000000", // The request trace identifier
  "data": { // The restore job basic information and progress result
    "id": "RS2026****************", // The restore job ID
    "status": 2, // The restore job status
    "progress": 75, // The percentage of the restore job that has been completed
    "startTime": "2026-06-29T08:31:12Z", // The restore job start time
    "finishTime": null // The restore job finish time
  }
}
```

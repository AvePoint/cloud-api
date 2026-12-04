# Retrieve Jira Job Details

Get detailed information for a specific Jira backup job (`/backup/saas/jira/jobs/{jobId}` navigation property) from Cloud Backup for SaaS Applications. By invoking the `/backup/saas/jira/jobs/{jobId}` endpoint, users can retrieve detailed job data, providing clear visibility into the performance and results of an individual backup job.

## Permission

The following permission is required to call this API.

| Method | Endpoint | Permission | Description |
| --- | --- | --- | --- |
| GET | `/backup/saas/jira/jobs/{jobId}` | saasbackup.jira.jobs.read.all | Retrieve details for a specific Jira backup job. |

## Path Parameters

The API requires a path parameter to identify which job to retrieve.

| Parameter | Supported values/Format | Behavior | Required? |
| --- | --- | --- | --- |
| `jobId` | string | The unique identifier of the Jira backup job. Example: `IB-JR-20260807072024824` | Yes |

## Responses

The API returns metadata and status information for the requested backup job.

**Retrieved result:**

| Elements | Description | Type |
| --- | --- | --- |
| statusCode | HTTP Response Status Code | integer |
| message | Response message | string |
| errors | List of API error details, including error code, message, request ID, and UTC timestamp | Array of ApiError |
| data | Jira backup job details for successful HTTP responses only | Job |
| requestId | API Request ID | string |

**API Error:**

| Elements | Description | Type |
| --- | --- | --- |
| `code` | Error code or status identifier | string |
| `message` | Human-readable error message | Array of strings |
| `requestId` | Request ID associated with the error | string |
| `date` | Error creation date and time in UTC | date-time |

If the specified job does not exist, the API returns `404 Not Found`. A missing job or other failure is not returned as a successful response with `data: null`. Unsuccessful requests return the API error response.

**Job details:**

| Elements | Description | Type |
| --- | --- | --- |
| jobId | Unique backup job ID | string |
| hostUrl | Host URL of the Jira site associated with this backup job | string |
| serviceType | Backup service type value. Example: Jira | string |
| status | Job execution status: Finished, Finished with exception, or Failed | enum |
| startTime | Backup job start time in ISO 8601 UTC format | date-time |
| endTime | Backup job end time in ISO 8601 UTC format | date-time |
| totalSizeBytes | Total storage consumed by this job in bytes | integer |
| errorCode | Error code for Failed or Finished with exception status when available | string |
| errorMessage | Human-readable failure or exception information when available | string |
| projectCount | Number of Jira projects included in the job result | integer |
| issueCount | Number of Jira issues included in the job result | integer |

## Request Sample

The following request retrieves the specified Jira backup job from the **SaaS Backup public environment**.

```
GET https://graph-public.sharepointguild.com/cloudcr/api/backup/saas/jira/jobs/{jobId}
```

## Response Sample

If successful, this method returns a 200 OK response code and the requested job information in the response body. For details on the HTTP status code, refer to [HttpStatusCode](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#http-status-code).

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "jobId": "IB-JR-20260807072024824",
    "hostUrl": "https://nmq21012002a.atlassian.net",
    "serviceType": "Jira",
    "status": "Finished",
    "startTime": "2026-08-07T07:20:24Z",
    "endTime": "2026-08-07T07:25:05Z",
    "totalSizeBytes": 4406,
    "projectCount": 1,
    "issueCount": 1
  },
  "errors": [],
  "requestId": "40000060-0002-fe00-b63f-84710c7967bb"
}
```
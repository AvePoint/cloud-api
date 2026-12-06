# List Jira Jobs

List Jira backup jobs and get job-related information (`/backup/saas/jira/jobs` navigation property) from Cloud Backup for SaaS Applications. By invoking the `/backup/saas/jira/jobs` endpoint, users can gain comprehensive insights and granular access to job reports, enhancing the ability to manage, analyze, and optimize backup operations with precision and efficiency.

## Permission

The following permission is required to call this API.

| Method | Endpoint | Permission | Description |
| --- | --- | --- | --- |
| GET | `/backup/saas/jira/jobs` | saasbackup.jira.jobs.read.all | Retrieve Jira backup job list metadata. |

## Query Parameters

The API supports several query parameters to refine and customize the data retrieval process. These parameters allow users to specify pagination, job status, and time range. Sorting is not supported.

| Parameter | Description | Type | Required? |
| --- | --- | --- | --- |
| pageIndex | Sets the starting number of the page to get the jobs. The minimum value is 0. The default value is 0. | integer | No |
| pageSize | Sets the number of jobs to display on one page. Valid values are 1–100. The default value is 100. | integer | No |
| status | Sets the job status. Supported values are `Finished`, `Finished with exception`, and `Failed`. The value is case-sensitive and must exactly match a supported value. | enum | No |
| startTime | Sets the start time (UTC time) for the time range. The value must be in ISO 8601 format. | string | No |
| endTime | Sets the end time (UTC time) for the time range. The value must be in ISO 8601 format and must not be earlier than `startTime`. | string | No |

## Responses

The API response provides detailed information about the jobs retrieved. Each job in the response includes various attributes that describe its properties and status.

**Retrieved result:**

| Elements | Description | Type |
| --- | --- | --- |
| statusCode | HTTP Response Status Code | integer |
| message | Error message | string |
| errors | List of API error details including error code, message, request ID, and UTC timestamp | Array of ApiError |
| data | List of job objects | Array of Job |
| requestId | API Request ID | string |
| metadata | API response metadata | ResponseMetadata |

**API Error:**

| Elements | Description | Type |
| --- | --- | --- |
| `code` | Error code or status identifier | string |
| `message` | Human-readable error message | Array of strings |
| `requestId` | Request ID associated with the error | string |
| `date` | Error creation date and time in UTC | date-time |

**Job details:**

| Elements | Description | Type |
| --- | --- | --- |
| jobId | Unique backup job identifier | string |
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

The following request retrieves the first page from the **SaaS Backup public environment**.

```
GET https://graph-public.sharepointguild.com/cloudcr/api/backup/saas/jira/jobs?pageSize=3&pageIndex=0
```

## Response Sample

If successful, this method returns a 200 OK response code and a collection of jobs in the response body. For details on the HTTP status code, refer to [HttpStatusCode](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#http-status-code).

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": [
      {
        "projectCount": 1,
        "issueCount": 1,
        "jobId": "IB-JR-20260807072024824",
        "hostUrl": "https://nmq21012002a.atlassian.net",
        "serviceType": "Jira",
        "status": "Finished",
        "startTime": "2026-08-07T07:20:24Z",
        "endTime": "2026-08-07T07:25:05Z",
        "totalSizeBytes": 4406,
        "errorCode": "",
        "errorMessage": ""
      },
      {
        "projectCount": 1,
        "issueCount": 1,
        "jobId": "IB-JR-20260731045554425",
        "hostUrl": "https://nmq21012002a.atlassian.net",
        "serviceType": "Jira",
        "status": "Finished",
        "startTime": "2026-07-31T04:55:54Z",
        "endTime": "2026-07-31T06:24:22Z",
        "totalSizeBytes": 4406,
        "errorCode": "",
        "errorMessage": ""
      },
      {
        "projectCount": 0,
        "issueCount": 0,
        "jobId": "IB-JR-20260808023628204", 
        "hostUrl": "https://nmq21012002a.atlassian.net",
        "serviceType": "Jira",
        "status": "Failed",
        "startTime": "2026-08-08T02:36:28Z",
        "endTime": "2026-08-19T09:23:52Z",
        "totalSizeBytes": 0,
        "errorCode": "",
        "errorMessage": "Unable to connect to the server, please try again later."
      }
    ],
  "errors": [],
  "requestId": "40000060-0002-fe00-b63f-84710c7967bb",
  "metadata":
  {
	"nextLink":"https://graph-public.sharepointguild.com/cloudcr/api/backup/saas/jira/jobs?pageSize=3&pageIndex=1",
    "totalCount": 4
  }
}
```
# Retrieve Cloud Backup for Microsoft 365 Restore Jobs

Use this API to retrieve a customer's Cloud Backup for Microsoft 365 restore jobs.

## Permission

The following permission is required to call the API. You must register an app through Elements > API app registration to authenticate and authorize access to the Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/restore-sessions` | elements.cbm365restoresession.read.all |

## Request

This section outlines the details of the HTTP method and endpoint used to get restore jobs for a customer.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/partner/external/v3/general/customers/{customerId}/restore-sessions` | Retrieves restore jobs for a customer. |

## URL Parameters

This section outlines the parameter required to specify which customer you want to retrieve restore jobs.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |

## Query Parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| startTime | The inclusive start time of the time range in ISO 8601 format, e.g. `2026-12-01T00:00:00Z`. Cloud Backup for Microsoft 365 restore jobs of which the telemetry record time falls within this time range are included. | string | Yes |
| endTime | The exclusive end time of the time range in ISO 8601 format. The time range must not exceed 30 days. | string | Yes |

## Response

If the request has been successfully processed, a 200 OK response will be returned along with one page of restore jobs in the response body.

**Restore Job Information**:

| Field | Description | Type |
| --- | --- | --- |
| id | The restore job ID.  | string |
| initiatedBy | The user associated with the restore job. | string |
| startTime | The start time of the restore job in ISO 8601 format. | string |
| endTime | The finish time of the restore job in ISO 8601 format. | string |

## Request Sample

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined in the references. 

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/552d****9fe5-a164-****-4990-704a****37f8/restore-sessions?startTime=2026-12-01T00:00:00Z&endTime=2026-12-30T00:00:00Z
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status codes, refer to [HTTP Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
[
  {
    "id": "restore-job-001", // The restore job ID
    "initiatedBy": "user@example.com", // The user associated with the restore job
    "startTime": "2026-12-01T02:00:00+00:00", // The restore job start time 
    "endTime": "2026-12-01T02:05:00+00:00" // The restore job finish time 
  }
]
```


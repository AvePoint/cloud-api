# Retrieve Cloud Backup for Microsoft 365 Audit Logs

Use this API to retrieve Cloud Backup for Microsoft 365 audit log records for a customer.

## Permission

The following permission is required to call the API. You must register an app through Elements > API app registration to authenticate and authorize access to the Elements API. For details, refer to [App Registration](../../../elements/register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/audit-logs` | elements.cbm365auditlog.read.all |

## Request

This section outlines the details of the HTTP method and endpoint used by this API.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/partner/external/v3/general/customers/{customerId}/audit-logs` | Retrieves Cloud Backup for Microsoft 365 audit log records for a customer. |

## URL Parameters

This section describes the query parameters that can be added to the URL when sending a GET request.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |

## Query Parameters

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| startTime | The inclusive start time of the time range in ISO 8601 format, for example `2026-12-01T00:00:00Z`. | string | Yes |
| endTime | The exclusive end time of the time range in ISO 8601 format. The time range must not exceed 30 days. | string | Yes |
| pageSize   | The number of records per page, from 1 to 200. | integer | No |
| skipToken   | The token to query the next page. | string | No |

## Response

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

| Field | Description | Type |
| ----- | -------------- | ------------------- |
| data   | The list of audit log records. | `list<object>` |
| metadata   | Contains total count and skip token to request next page. | `list<string>` |

**List of Audit Log Records**:

| Field | Description | Type |
| --- | --- | --- |
| time | The time of the audit log record in ISO 8601 format. | string |
| user | The user associated with the event. | string |
| ipAddress | The IP address of the event. | string |
| operationComponent | The operation component of Cloud Backup for Microsoft 365. | string |
| event | The event of the audit record. | string|

**Metadata**:

| Field | Description | Type |
| --- | --- | --- |
| skipToken | The token to request next page result. | string |
| totalCount | The total number of matching records. This API does not provide a total count and returns `null`. | integer |

## Request Sample

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined in the references.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/552d****9fe5-a164-****-4990-704a****37f8/audit-logs?startTime=2026-12-01T00:00:00Z&endTime=2026-12-30T00:00:00Z&pageSize=100
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.

For more details on the HTTP status codes, refer to [HTTP Status Code](../../Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "time": "2026-12-01T02:00:00+00:00", // The time of the audit log record
      "user": "user@example.com", // The user associated with the event
      "ipAddress": "123.123.45.67", // The IP address of the event
      "operationComponent": "Restore", // The operation component of Cloud Backup for Microsoft 365
      "event": "Performed restore job." // The audit event name
    }
  ],
  "metadata": {
    "skipToken": "1!48!NjAwZjFlOWYtZDlzYi00Yzl3LTk4ZjctMzlxYzM5Y2vLNZl1!28!MjUxNjA1MTY2OTl4ODQ0MzM5OA--", // The token to request next page result
    "totalCount": null // The total number of records
  }
}
```


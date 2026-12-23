# Delete Site Mappings

Use this API to delete 1 to 100 site mappings per request by specifying their source URLs.

## Permission

The following permission is required to call this API.
You must register an app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
|---|---|
| `/records/restore/site-mappings/deletion` | `records.readwrite.all` |

## Request

TThis section describes the HTTP method and endpoint used to delete site mappings in a batch.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/records/restore/site-mappings/deletion` | Deletes site mappings by their source URLs in a batch. |

## Request Parameters

The request body must be in JSON format.

| Parameter | Description | Type | Required? | Restrictions |
|---|---|---|---|---|
| `sourceSiteUrls` | The list of source site collection URLs whose mappings will be deleted. | array | Yes | Must contain 1 to 100 URLs. A missing, null, empty, or oversized list returns `InvalidBatch`. |
| `sourceSiteUrls[]` | The URL of a source site collection. | string | Yes | Must be a valid HTTP or HTTPS URL. Null or invalid elements return `InvalidMapping`. |

**Matching and Processing Rules**

- Source matching: The API searches for mappings with matching source URLs in the current tenant, ignoring case.
- Processing order: Source URLs are processed in the order they appear in the request.
- Missing mappings: If no mapping matches a source URL, the result is `NotFound`, which counts as a failure.
- Duplicate URLs: Repeated source URLs are processed separately and included in the total count. If only one matching mapping exists and no concurrent changes occur, the first occurrence returns `Deleted`, while the second returns `NotFound`.
- Successful deletion returns the actual deleted mapping ID. Missing, invalid, or conflicting inputs have a null `mappingId`.

## Response

The API returns a JSON response containing the HTTP status code, a summary of the batch, and the result of each deletion.

An HTTP `200` response indicates that processing completed, but individual deletions may still have failed. Check `succeeded`, `failed`, and `results` to determine the outcome.

| Parameter | Description | Type |
|-----|---------------------|---|
| `statusCode` | The HTTP status code. See the HTTP status codes below. | integer |
| `total` | The number of input URLs, including duplicates. | integer |
| `succeeded` | The number of mappings processed successfully. | integer |
| `failed` | The number of mappings that failed. | integer |
| `results` | The processing result for each mapping, in request order. May be empty if batch validation fails. See the result fields below.| array |
| `errorCode` | The batch-level error code if the batch fails; otherwise null. See the error codes below.| string/null |
| `message` | An error description if the batch fails; otherwise null. | string/null |

**Result Fields**

Each object in `results` contains the following fields:

| Parameter | Description | Type |
|---|------------------|---|
| `index` | The zero-based position of the source URL in the `sourceSiteUrls` array. | integer |
| `mappingId` | The ID of the deleted mapping. Returns null if the mapping is not found, the input is invalid, a conflict occurs, or the deletion outcome is uncertain. | string/null |
| `status` | The deletion result: `Deleted`, `NotFound`, or `Failed`. | string |
| `relatedUpdatedCount` | Always returns `0` because deleting a mapping does not update related mappings. | integer |
| `errorCode` | The error code if deletion fails; otherwise null. See the error codes below. | string/null |
| `message` | A localized error message if deletion fails; otherwise null. The message may vary depending on the language settings. | string/null |

**HTTP Status Codes**

| HTTP Status | Description |
|-----|-----|
| 200 | The API has completed processing the request. All, some, or none of the mappings may have been deleted successfully. The top-level `errorCode` is null. Check `succeeded`, `failed`, and `results` for individual outcomes. |
| 400 | The request contains fewer than 1 or more than 100 source URLs, or the list is missing or null. Returns `InvalidBatch`, an empty `results` array, and `0` for both succeeded and failed. |
| 403 | The tenant is unsupported (`UnsupportedTenant`), or the caller lacks the required administrative permission. A permission denial returns only`{"statusCode":403}`. |
| 500 | An unexpected processing error (`DatabaseError`) or cancellation after results are available (`BatchCancelled`). An interrupted deletion may return `OutcomeUnknown`, while unprocessed items return `BatchAborted`. Previously completed deletions are not rolled back. |

**Error Codes**

| Error Code | Description |
|-----|-----|
| `InvalidMapping` | The source URL is invalid. |
| `NotFound` | The mapping was not found; counted as a failure. |

**Batch Outcomes**

Mappings are processed and committed individually. A failure in one mapping does not automatically undo successful changes to other mappings.

- All succeeded: Every mapping is processed successfully.

- Partially succeeded: Some mappings succeed while others fail. Successful changes are retained.

- All failed: No mappings succeed, although the API may return HTTP 200 after completing item processing.

Validation failures and known conflicts do not prevent later mappings from being processed. Unexpected errors may interrupt processing. The current mapping may return `OutcomeUnknown`, and unprocessed mappings may return `BatchAborted`. If cancellation occurs before any result is available, the request may end without a batch response body.

## Request Sample

To use this API, send a POST request to the specified endpoint. The following request is an API call to the AvePoint Opus environment in the US - East region.

**URL**

```json
https://graph-us.avepointonlineservices.com/records/restore/site-mappings/deletion
```

**Request Body (JSON)**

```json
{
  "sourceSiteUrls": [ // The list of source site collection URLs whose mappings will be deleted
    "https://contoso.sharepoint.com/sites/source1",
    "https://contoso.sharepoint.com/sites/source2"
  ]
}
```

## Response Sample

**Successful Response (HTTP 200)**

This example assumes that the source mappings exist. The mapping IDs are the actual deleted records and are illustrative.

```json
{
  "statusCode": 200, // HTTP status code
  "total": 2, // Total number of items in the batch request
  "succeeded": 2, // Number of items successfully processed
  "failed": 0, // Number of items that failed processing
  "results": [
    {
      "index": 0, // Zero-based index of the item in the request array
      "mappingId": "e74af4eb-****-****-****-f70a3a4e4a92", // ID of the deleted mapping
      "status": "Deleted", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": null, // Item-level error code, if any
      "message": null // Item-level error message, if any
    },
    {
      "index": 1, // Zero-based index of the item in the request array
      "mappingId": "e74af4eb-****-****-****-f70a3a4e4a87", // ID of the deleted mapping
      "status": "Deleted", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": null, // Item-level error code, if any
      "message": null // Item-level error message, if any
    }
  ],
  "errorCode": null, // Batch-level error code, if any
  "message": null // Batch-level error message, if any
}
```

**Partial Success Response (HTTP 200)**

This example assumes that `source1` has exactly one mapping, and `source2` has no mapping. No concurrent changes occur during processing. The first item is deleted, while the second returns `NotFound`. IDs and messages are illustrative.

```json
{
  "statusCode": 200, // HTTP status code
  "total": 2, // Total number of items in the batch request
  "succeeded": 1, // Number of items successfully processed
  "failed": 1, // Number of items that failed processing
  "results": [
    {
      "index": 0, // Zero-based index of the item in the request array
      "mappingId": "e74af4eb-****-****-****-f70a3a4e4a92", // ID of the deleted mapping
      "status": "Deleted", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": null, // Item-level error code, if any
      "message": null // Item-level error message, if any
    },
    {
      "index": 1, // Zero-based index of the item in the request array
      "mappingId": null, // ID of the deleted mapping, if any
      "status": "NotFound", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": "NotFound", // Item-level error code, if any
      "message": "The input is invalid or unavailable. Check the request." // Item-level error message, if any
    }
  ],
  "errorCode": null, // Batch-level error code, if any
  "message": "The input is invalid or unavailable. Check the request." // Batch-level error message, if any
}
```

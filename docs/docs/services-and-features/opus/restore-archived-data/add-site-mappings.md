# Add Site Mappings

Use this API to add or update 1 to 100 site mappings per request. When a mapping already exists for a source site, the API updates its target site while retaining the existing mapping ID.

## Permission

The following permission is required to call this API.
You must register an app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
|---|---|
| `/records/restore/site-mappings/batch` | `records.readwrite.all` |

## Request

This section outlines the HTTP method and endpoint used to add or update site mappings in a batch.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/records/restore/site-mappings/batch` | Adds or updates site mappings in a batch. |

## Request Parameters

The request body must be in JSON format.

| Parameter | Description | Type | Required? | Restrictions |
|---|---|---|---|---|
| `items` | A list of site mappings to add or update. | array | Yes | Must contain 1 to 100 items. A missing, null, empty, or oversized list returns `InvalidBatch`. A null item returns `InvalidMapping`. |
| `items[].sourceSiteUrl` | The URL of the source site collection. | string | Yes | Source URLs must be unique within the request (case-insensitive). |
| `items[].targetSiteUrl` | The URL of the target site collection. | string | Yes | The target URL must differ from the source URL (case-insensitive). The source and target must be of the same site type (OneDrive or SharePoint). |
| `isPropagateDependentMappings` | Specifies whether to update existing mappings that directly depend on the new mapping.<br>Valid values:<ul><li>**true** - Enables propagation.</li><li>**false** - Disables propagation. (Default)</li></ul> | boolean | No |-|

**Validation and Processing Rules**

- Processing order: Site mappings are processed in the order they appear in the request. Later mappings can depend on mappings processed earlier in the same request.

- Existing mappings: If a mapping already exists for a source site, the API updates its target site while retaining the existing mapping ID. If the target is unchanged, the result is `Unchanged`, unless propagation updates additional mappings, in which case it returns `Updated`.

- Mapping propagation: Propagation is disabled by default. When enabled, adding B → C updates an existing A → B mapping to A → C and saves B → C. Only directly dependent mappings are updated; propagation does not continue recursively through the mapping chain.

- Self-mapping prevention: If propagation would cause a site to map to itself, the operation would return `SelfMapping` and roll back changes made while processing that item.

- Processing example: If no mappings exist and propagation is enabled, processing A → B followed by B → C results in A → C and B → C. Processing the mappings in reverse order would result in B → C and A → B. Later processing does not change the response statuses of previously processed mappings.

## Response

The API returns a JSON response containing the HTTP status code, a summary of the batch, and the result of each mapping.

An HTTP 200 response indicates that processing completed, but individual mappings may still have failed. Check `succeeded`, `failed`, and `results` to determine the outcome.

| Parameter | Description | Type |
|-----|---------------------|---|
| `statusCode` | The HTTP status code. See the HTTP status codes below. | integer |
| `total` | The number of mappings submitted, including duplicates. Excludes additional mappings updated through propagation. | integer |
| `succeeded` | The number of mappings processed successfully. | integer |
| `failed` | The number of mappings that failed. | integer |
| `results` | The processing result for each mapping, in request order. May be empty if batch validation fails. See the result fields below.| array<object> |
| `errorCode` | The batch-level error code if the batch fails; otherwise null. See the error codes below. | string/null |
| `message` | An error description if the batch fails; otherwise null. | string/null |

**Result Fields**

Each object in the `results` array contains the following fields:

| Parameter | Description | Type |
|---|---|---|
| `index` | The zero-based position of the mapping in `items`. | integer |
| `mappingId` | The mapping ID. Existing mappings retain their IDs when updated. Returns null if the ID is unavailable. | string/null |
| `status` | The result: `Created`, `Updated`, `Unchanged`, or `Failed`. | string |
| `relatedUpdatedCount` | The number of additional mappings updated through propagation, excluding the current mapping. | integer |
| `errorCode` | The item-level error code if processing fails; otherwise null. See the error codes below. | string/null |
| `message` | A localized error description if processing fails; otherwise null. Message wording may vary. | string/null |

**HTTP Status Codes**

| HTTP Status | Description |
|------|------|
| 200 | The API completed processing the request. All, some, or none of the mappings may have succeeded. The batch-level `errorCode` is null. Check `succeeded`, `failed`, and `results` for individual outcomes. |
| 400 | The mapping list is missing, null, empty, or contains more than 100 items. Returns `InvalidBatch`, an empty `results` array, and `0` for both `succeeded` and `failed`. |
| 403 | The tenant is unsupported (`UnsupportedTenant`), or the caller lacks the required administrative permission. Administrative permission denial returns only `{"statusCode":403}`. |
| 500 | An unexpected processing error (`DatabaseError`) or cancellation after results are available (`BatchCancelled`). An uncertain mapping update may return `OutcomeUnknown`, while unprocessed mappings return `BatchAborted`. Previously completed changes are not rolled back. |

Invalid JSON or model-binding errors may also return HTTP `400` without the standard API response structure. Authentication failures are handled by the host.

**Error Codes**

| Error Code | Description |
|------|------|
| `InvalidMapping` | The mapping input is invalid or missing. |
| `DuplicateSource` | The source appears more than once in the batch. |
| `SelfMapping` |The mapping or propagation would cause a site to map to itself. |
| `TargetSiteNotFound` | The target site cannot be found when target validation is enabled. |
| `SourceTypeMismatch` | The source and target are different site types. |

**Batch Processing Outcomes**

Mappings are processed and committed individually. A failure in one mapping does not automatically undo successful changes to other mappings.

- All succeeded: Every mapping is processed successfully.

- Partially succeeded: Some mappings succeed while others fail. Successful changes are retained.

- All failed: No mappings succeed, although the API may return HTTP 200 after completing item processing.

Validation failures and known conflicts do not prevent later mappings from being processed. Unexpected errors may interrupt processing. The current mapping may return `OutcomeUnknown`, and unprocessed mappings may return `BatchAborted`. If cancellation occurs before any result is available, the request may end without a batch response body.

## Request Sample

To use this API, send a POST request to the specified endpoint. The following request is an API call to the AvePoint Opus environment in the US - East region.

**URL**

```json
https://graph-us.avepointonlineservices.com/records/restore/site-mappings/batch
```

**Request Body (JSON)**

```json
{
  "items": [ // The list of site mappings to add or update
    {
      "sourceSiteUrl": "https://contoso.sharepoint.com/sites/source1",
      "targetSiteUrl": "https://contoso.sharepoint.com/sites/target1"
    },
    {
      "sourceSiteUrl": "https://contoso.sharepoint.com/sites/source2",
      "targetSiteUrl": "https://contoso.sharepoint.com/sites/target2"
    }
  ],
  "isPropagateDependentMappings": false // Specifies whether to update existing mappings that directly depend on the new mapping
}
```

## Response Sample

**Successful Response (HTTP 200)**

This example assumes that the sources have no existing mappings and the targets pass validation. The displayed mapping IDs are illustrative.

```json
{
  "statusCode": 200, // HTTP status code
  "total": 2, // Total number of items in the batch request
  "succeeded": 2, // Number of items successfully processed
  "failed": 0, // Number of items that failed processing
  "results": [
    {
      "index": 0, // Zero-based index of the item in the request array
      "mappingId": "e74af4eb-****-****-****-f70a3a4e4a92", // ID of the created mapping
      "status": "Created", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": null, // Item-level error code, if any
      "message": null // Item-level error message, if any
    },
    {
      "index": 1, // Zero-based index of the item in the request array
      "mappingId": "e74af4eb-****-****-****-f70a3a4e4a87", // ID of the created mapping
      "status": "Created", // Status of the item processing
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

This example assumes that the first mapping succeeds, but the second item is null and fails validation. The mapping IDs and error messages are illustrative.

```json
{
  "statusCode": 200, // HTTP status code
  "total": 2, // Total number of items in the batch request
  "succeeded": 1, // Number of items successfully processed
  "failed": 1, // Number of items that failed processing
  "results": [
    {
      "index": 0, // Zero-based index of the item in the request array
      "mappingId": "e74af4eb-****-****-****-f70a3a4e4a92", // ID of the created mapping
      "status": "Created", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": null, // Item-level error code, if any
      "message": null // Item-level error message, if any
    },
    {
      "index": 1, // Zero-based index of the item in the request array
      "mappingId": null, // ID of the created mapping, if any
      "status": "Failed", // Status of the item processing
      "relatedUpdatedCount": 0, // Number of related mappings updated due to propagation
      "errorCode": "InvalidMapping", // Item-level error code, if any
      "message": "The input is invalid or unavailable. Check the request." // Item-level error message, if any
    }
  ],
  "errorCode": null, // Batch-level error code, if any
  "message": "The input is invalid or unavailable. Check the request." // Batch-level error message, if any
}
```
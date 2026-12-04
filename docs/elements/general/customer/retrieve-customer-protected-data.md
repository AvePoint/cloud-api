# Retrieve Customer Tenant Users with Protected Objects

Use this API to retrieve the protected status of users in the customer's tenant by Cloud Backup for Microsoft 365 and their protected objects.

## Permission

The following permission is required to call the API.  
You must register an app through Elements > API app registration to authenticate and authorize your access to Elements API. For details, refer to [App Registration](../../register-app.md).

| API | Permission |
| --- | --- |
| `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/data-protection/users/search` | elements.cbprotected.read.all |

## Request

This section outlines the details of the HTTP method and endpoint used to retrieve the protected users and objects.

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/partner/external/v3/general/customers/{customerId}/tenants/{tenantId}/data-protection/users/search` | Retrieve one page of tenant users and their protected objects.|

## URL Parameters

This section outlines the parameters required to specify which customer tenant you want to retrieve.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| customerId | The ID of the customer. | string | Yes |
| tenantId | The ID of the customer's tenant. | string | Yes |

## Request Body Parameters

This section outlines the request body parameters used to specify users and pagination.

| Parameter | Description | Type | Required |
| --- | --- | --- | --- |
| userEmails | The email address of the tenant user to be retrieved. In the first request, user emails cannot be empty. If you leave it empty, all users with emails are retrieved. | string[] | No |
| pageSize | The number of users to display on one page. The default value is 100 and the maximum value allowed is 100. | integer | No |
| skipToken | The `skipToken` value returned by a previous response. Omit it for the first page. | string | No |

When `skipToken` is provided, the API follows the next page token and does not apply `userEmails` or `pageSize` to that request.

## Response

If the request has been successfully processed, a 200 OK response will be returned along with one page of users in the response body.

| Field | Description | Type |
| --- | --- | --- |
| data | The users on the current page. | object[] |
| metadata | Pagination information. | object |

**User Information**

| Field | Description | Type |
| --- | --- | --- |
| username | The user's email address. | string |
| protectedObjects | The user's protected objects. | object[] |

**Protected Object Information**

| Field | Description | Type |
| --- | --- | --- |
| userId | The ID of the user. | string |
| email | The email address of the user. | string |
| displayName | The display name of the protected object. | string |
| mailboxType | The mailbox type. <ul><li> User Mailbox</li><li> Resource Mailbox</li><li> In-Place Archive Mailbox</li><li> Shared Mailbox</li><li> Public Folder</li><li> Recoverable Items Folder</li></ul>| string |
| containerName | The container name. | string |
| tenantId | The ID of the Microsoft 365 tenant. | string |
| size | The size (bytes) of the protected object in the Microsoft 365 tenant. | long |
| moduleStatus | The protection status by module. | object[] |

**Module Status**

| Field | Description | Type |
| --- | --- | --- |
| module | The backup module. <ul><li>**0** - Mailbox</li><li>**2** - OneDrive</li></ul> | integer |
| isProtected | The protected status of the module.<ul><li>**true** - Protected</li><li>**false** - Not protected</li></ul> | boolean |

**Pagination Information**

| Field | Description | Type |
| --- | --- | --- |
| skipToken | The token for the next page. Use it as `skipToken` in the next request; null indicates no next page. | string |
| totalCount | The total count. This API does not support the count and returns null. | integer |

## Request Sample

To use this API, send a POST request to the specified endpoint, including necessary parameters as defined in the references.

```json
https://graph.avepointonlineservices.com/partner/external/v3/general/customers/f162****-b9d4-****-a165-97db****fc15/tenants/0eaab044-****-4a92-****-93c6****711e/data-protection/users/search
```

## Response Sample

If the request has been successfully processed, a 200 OK response will be returned along with the requested information displayed in the response body.
For more details on the HTTP status code, refer to [Http Status Code](../../../elements/Use-AvePoint-Graph-API.md#http-status-code).

```json
{
  "data": [
    {
      "username": "user@example.com", // The email address of the tenant user
      "protectedObjects": [
        {
          "userId": "39af****-83cd-****-b2af-c917****13de", // The ID of the tenant user
          "email": "user@example.com", // The email address of the tenant user
          "displayName": "Example User", // The display name of the protected object
          "mailboxType": "UserMailbox", // The type of the mailbox
          "containerName": "Example Container", // The name of the container in the AOS scan profile
          "tenantId": "0eaab044-****-4a92-****-93c6****711e", // The ID of the Microsoft 365 tenant
          "size": 1024, // The size (bytes) of the protected object in the Microsoft 365 tenant
          "moduleStatus": [
            {
              "module": 0, // The backup module: 0 represents Mailbox
              "isProtected": true // Whether the module is protected; true represents protected
            }
          ]
        }
      ]
    }
  ],
  "metadata": {
    "skipToken": "4hoOmj2XZvar5*Ir*7+C*Vg3IY*go3eL*9kUtd7JZtmF4FYLdd0grwanhaLnrg==", // The token for the next page
    "totalCount": null // This API does not support the total count.
  }
}
```
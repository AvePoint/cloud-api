# Retrieve Objects in the Overview Report

Use this API to access and retrieve information about your Microsoft 365 objects in EnPower > **Overview** report, including Groups, SharePoint Online Group Team sites, other SharePoint sites collections, and Teams.

## Permission

The following permission is required to call the API. You must register the app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
| --- | --- |
| `/m365management/objects` | enpower.data.read.all |

## Request

This section provides details on the HTTP method and endpoint used to retrieve object overview information.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/m365management/objects` | Retrieves your workspace information. |

## Query Parameters

The API supports several query parameters to refine and customize the data retrieval process.

| Parameters | Description | Type | Required |
| --- | --- | --- | --- |
| top | The number of object records returned on each page. The default number is 100. Use a number from 1 to 1000. | integer | No |
| tenant | The GUID of tenant in which data of objects are retrieved. By default, objects from all tenants are retrieved. | string | No |
| workspaceType | The object type to retrieve. By default, all types are retrieved.<br>Valid values:<ul><li>**0** for Groups</li><li>**1** for Group team sites</li><li>**2** for SharePoint site collections</li><li>**3** for Teams</li></ul> | integer | No |


## Responses

The API response provides detailed information about the objects retrieved. Each object in the response includes various attributes that describe its properties and status.

| Elements | Description | Type |
| --- | --- | --- |
| overviews | A list containing object information. Refer to [Object Details](#object-details).| list |
| totalCount | Number of objects retrieved. on the current page. | integer |
| nextLink | Reference to the next page of results. | string |

### Object Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The identifier of the source object row, returned without reconstructing it. | string |
| objectId | The identifier of the underlying Microsoft 365 object. Different object types may share the same object ID. | string |
| workspaceType | The type of the object.<br>Valid values:<ul><li>**0** for Group</li><li>**1** for Group team site</li><li>**2** for SharePoint site collection</li><li>**3** for Team</li></ul> | integer |
| workspaceStatus | The status of the object.<br>Valid values:<ul><li>**0** for Active</li><li>**1** for Archived</li><li>**2** for No Access</li><li>**3** for No additions</li><li>**4** for Reactivating</li><li>**5** for Read only</li><li>**6** for Recently archived</li><li>**7** for Unlock</li></ul> | integer |
| displayName | The display name of the object. | string |
| email | The email address of the object. Can be null, particularly for site resources. | string |
| tenant | The tenant that the object belongs to. Refer to [Tenant Details](#tenant-details). | object |
| container | The container that the object belongs to. Refer to [Container Details](#container-details). | object |
| membership | Owner and member counts. Refer to [Membership Details](#membership-details). | object |
| storage | Storage information of  the object. Refer to [Storage Details](#storage-details). | object |
| activity | Activity statistics of the object. Refer to [Activity Details](#activity-details). | object |
| group | Group summary information. Refer to [Group Details](#group-details). | object |
| site | Site summary information. Refer to [Site Details](#site-details). | object |
| onPremises | On-premises summary information. Refer to [On-Premises Details](#on-premises-details). | object |
| additionalProperties | Cloud Governance information of the object. Refer to [Cloud Governance Details](#cloud-governance-details). | object |

### Optional Objects in the Response

A workspace response includes nested objects for related information, such as `group`, `site`, and `onPremises`. These objects are populated based on the available source data, not only on the value of `workspaceType`. If the required source data is unavailable, the corresponding object is returned as `null`.

The following table shows when each optional object is returned. These conditions apply to every workspace type.

| workspaceType | group | site | onPremises |
| --- | --- | --- | --- |
| **0** - Group | Returned when source `GroupType` is available | Returned when source `SiteConnectedGroupId` is available | Returned when source `OPObjectId` is available |
| **1** - Group-connected Site | Returned when source `GroupType` is available | Returned when source `SiteConnectedGroupId` is available | Returned when source `OPObjectId` is available |
| **2** - SharePoint Site | Returned when source `GroupType` is available | Returned when source `SiteConnectedGroupId` is available | Returned when source `OPObjectId` is available |
| **3** - Team | Returned when source `GroupType` is available | Returned when source `SiteConnectedGroupId` is available | Returned when source `OPObjectId` is available |

For example, a Group team site can include both `group` and `site` information when the related source data is available. The `onPremises` object is returned whenever `OPObjectId` is available, regardless of the `workspaceType` or `group.sourceType` value.

The `tenant`, `container`, `membership`, `storage`, `activity`, and `additionalProperties` objects are included for every workspace type, although individual properties may be `null` or unavailable.

Before reading the properties of `group`, `site`, or `onPremises`, check whether the object is `null`. A returned object can also contain properties whose values are `null`.

### Tenant Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the tenant. | string |
| domain | The domain of the tenant.| string |

### Container Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the container. Can be null. | string |
| name | The name of the container.| string |

### Membership Details

| Elements | Description | Type |
| --- | --- | --- |
| ownerCount | The number of object owners. | integer |
| memberCount | The number of workspace members. | integer |

### Storage Details

| Elements | Description | Type |
| --- | --- | --- |
| usedGB | The storage used by the object in GB, calculated from source StorageUsed in MB divided by 1024. | number |
| maximumGB | The maximum storage in GB, calculated from source StorageLimit in MB divided by 1024. | number |

### Activity Details

| Elements | Description | Type |
| --- | --- | --- |
| lastActivity | The last activity time, formatted as yyyy-MM-dd HH:mm:ss. | string |
| last7DaysActivityCount | The activity count in the last 7 days. | integer |
| last30DaysActivityCount | The activity count in the last 30 days. | integer |
| last90DaysActivityCount | The activity count in the last 90 days. | integer |

### Group Details

| Elements | Description | Type |
| --- | --- | --- |
| groupType | The type of the Group.<br>Valid values:<ul><li>**1** for Microsoft 365 Group</li><li>**2** for Security group</li><li>**4** for Distribution group</li><li>**8** for Mail-enabled security group</li><li>**-1** for Unknown</li></ul> | integer |
| sourceType | The source of the Group.<br>Valid values:<ul><li>**1** for Cloud</li><li>**2** for On-premises</li><li>**4** for Hybrid</li><li>**8** for Pending to be hybrid</li></ul> | integer |
| membershipType | The membership type of the Group.<br>Valid values:<ul><li>**1** for Assigned</li><li>**2** for Dynamic</li><li>**-1** for Unknown</li></ul> | integer |
| vivaStatus | Indicates whether the Group is connected to a Viva Engage community.<br>Valid values:<ul><li>**1** for Not Connected</li><li>**2** for Connected</li><li>**-1** for Unknown</li></ul> | integer |
| groupScope | The scope of the on-premises Group.<br>Valid values:<ul><li>**4** for Domain local</li><li>**8** for Global</li><li>**16** for Universal</li></ul> | integer |

### Site Details

| Elements | Description | Type |
| --- | --- | --- |
| url | The URL of the SharePoint Online site. | string |
| connectedGroupId | The ID of the Group connected to the Group team site. | string |
| siteAdminCount | The number of the site administrators. | integer |

### On-Premises Details

| Elements | Description | Type |
| --- | --- | --- |
| objectId | The ID of the on-premises object. | string |
| domainName | The on-premises domain name. | string |
| container | The on-premises container details. Refer to [Container Details](#container-details). | object |

### Cloud Governance Details

| Elements | Description | Type |
| --- | --- | --- |
| isRegistered | Indicates whether the source workspace is registered in Cloud Governance.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| primaryContact | The primary contact of the object. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| secondaryContact | The secondary contact of the object. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| claimStatus | The Cloud Governance contact election claim status.<br>Valid values:<ul><li>**0** for Unclaimed</li><li>**1** for Claiming</li><li>**2** for Claimed</li><li>**3** for Failed</li><li>**4** for Overdue</li></ul> | integer |
| contactElectionProfile | The name of the contact election profile applied to the object. | string |
| renewal | The renewal information of the object. Refer to [Renewal Details](#renewal-details). | object |

### Renewal Details

| Elements | Description | Type |
| --- | --- | --- |
| profile | The renewal profile name.| string |
| phase | The current Cloud Governance phase.<br>Valid values:<ul><li>**0** for Confirmed</li><li>**1** for Import processing</li><li>**2** for Pending confirmation of governance details</li><li>**3** for Import completed with exception</li><li>**4** for Governance details confirmation overdue</li><li>**5** for Renewal pending</li><li>**6** for Renewal overdue</li><li>**7** for Renewal in progress</li><li>**8** for Renewal completed with exception</li><li>**9** for Locked</li><li>**10** for Renewal canceled</li><li>**11** for Preparing renewal report</li><li>**12** for Invalid</li><li>**13** for Archived</li><li>**14** for Escalation</li><li>**15** for IT renewal canceled</li><li>**16** for Lifecycle action pending approval</li></ul> | integer |
| assignees | The renewal phase assignee details. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| phaseStartTime | The phase start time, formatted as yyyy-MM-dd HH:mm:ss. | string |
| dueDate | The renewal due date, formatted as yyyy-MM-dd HH:mm:ss. | string |
| nextDate | The next renewal date, formatted as yyyy-MM-dd HH:mm:ss. | string |
| lastTime | The last renewal time, formatted as yyyy-MM-dd HH:mm:ss. | string |
| lastRenewedBy | The latest user who  renewed the object. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |

### Cloud Governance User Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier for the user. When returned property is phase assignees, multiple assignees are separated by semicolons.| string |
| displayName | The display name for the user. When returned property is phase assignees, multiple assignees are separated by semicolons. | string |
| email | The email address for the user. When returned property is phase assignees, multiple assignees are separated by semicolons. | string |
| tenantId | The ID of the tenant that the user belongs to. | string |
| userPrincipalName | The user principal name of the user. | string |
| objectId | The unique identifier for the user. This is the same as the id returned above. |
| jobTitle | The job title of the user. | string |
| department | The department of the user. | string |
| companyName | The company name of the user. | string |
| office | The office of the user. | string |
| city | The city of the user. | string |
| countryOrRegion | The country or region of the user. | string |

## Request Sample

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined in the references. This will return the relevant object details in a structured format, enabling easy integration with other systems or applications. The following request is an API call to the EnPower environment in the US - East region. Replace the sample tenant GUID with your tenant ID.

```
https://graph-us.avepointonlineservices.com/m365management/objects
```

To retrieve no more than 50 Teams from a specific tenant:

```
https://graph-us.avepointonlineservices.com/m365management/objects?tenant=22222222-****-****-8222-222222222222&workspaceType=3&top=50
```


## Response Sample

If the request is successfully processed, a 200 OK response is returned with the requested workspace informati<!--  -->on. For details on HTTP status codes, refer to [HTTP Status Code](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#http-status-code).

```json
{
  "overviews": [
    {
      "id": "11111111-****-****-****-111111111111_0", // The identifier of the source object row
      "objectId": "11111111-****-****-****-111111111111", // The identifier of the underlying Microsoft 365 object
      "workspaceType": 0, // The type of the object
      "workspaceStatus": 0, // The status of the object
      "displayName": "Sample Group", // The display name of the object
      "email": "sample-group@sample.onmicrosoft.com", // The email address of the object
      "tenant": {
        "id": "22222222-****-****-****-222222222222", // The unique identifier of the tenant
        "domain": "sample.onmicrosoft.com" // The domain of the tenant
      },
      "container": {
        "id": "33333333-****-****-****-333333333333", // The unique identifier of the container
        "name": "Sample Objects" // The name of the container
      },
      "membership": {
        "ownerCount": 2, // The number of object owners
        "memberCount": 10 // The number of workspace members
      },
      "storage": {
        "usedGB": 1.5, // The storage used by the object in GB
        "maximumGB": 10.0 // The maximum storage in GB
      },
      "activity": {
        "lastActivity": "2026-11-03 00:00:00", // The last activity time formatted as yyyy-MM-dd HH:mm:ss
        "last7DaysActivityCount": 35, // The activity count in the last 7 days
        "last30DaysActivityCount": 70, // The activity count in the last 30 days
        "last90DaysActivityCount": 140 // The activity count in the last 90 days
      },
      "group": {
        "groupType": 1, // The type of the Group
        "sourceType": 1, // The source of the Group
        "membershipType": 1, // The membership type of the Group
        "vivaStatus": null, // Indicates whether the Group is connected to a Viva Engage community
        "groupScope": null // The scope of the on-premises Group
      },
      "site": null, // Site summary information
      "onPremises": null, // On-premises summary information
      "additionalProperties": {
        "isRegistered": false, // Indicates whether the source workspace is registered in Cloud Governance
        "primaryContact": null, // The primary contact of the object
        "secondaryContact": null, // The secondary contact of the object
        "claimStatus": null, // The Cloud Governance contact election claim status
        "contactElectionProfile": null, // The name of the contact election profile applied to the object
        "renewal": {
          "profile": null, // The renewal profile name
          "phase": null, // The current Cloud Governance phase
          "assignees": null, // The renewal phase assignee details
          "phaseStartTime": "", // The phase start time formatted as yyyy-MM-dd HH:mm:ss
          "dueDate": "", // The renewal due date formatted as yyyy-MM-dd HH:mm:ss
          "nextDate": "", // The next renewal date formatted as yyyy-MM-dd HH:mm:ss
          "lastTime": "", // The last renewal time formatted as yyyy-MM-dd HH:mm:ss
          "lastRenewedBy": null // The latest user who renewed the object
        }
      }
    }
  ],
  "totalCount": 1, // Number of objects retrieved on the current page
  "nextLink": null // Reference to the next page of results
}
```
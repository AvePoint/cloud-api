# Retrieve Group Details

Use this API to access and retrieve information about your Microsoft 365 Groups, security groups, distribution groups, and mail-enabled security groups.

## Permission

You must register the app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
| --- | --- |
| `/m365management/groups` | enpower.data.read.all |

## Request

This section provides details on the HTTP method and endpoint used to retrieve Group information.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/m365management/groups` | Retrieves your Groups' information. |

## Query Parameters

The API supports several query parameters to refine and customize the data retrieval process.

| Parameters | Description | Type | Required |
| --- | --- | --- | --- |
| top | The number of Group records returned on each page. The default number is 100. Use a number from 1 to 1000. | integer | No |
| tenant | The tenant in which data of Groups are retrieved. By default, Groups from all tenants are retrieved. | string | No |
| groupType | The types of Groups to retrieve. By default, all types of Groups are retrieved.<br>Valid values:<ul><li>**1** for Microsoft 365 Groups</li><li>**2** for Security groups</li><li>**3** for Distribution groups</li><li>**4** for Mail-enabled security groups</li></ul> | integer | No |

## Responses

The API response provides detailed information about the Groups retrieved. Each environment in the response includes various attributes that describe its properties and status.

| Elements | Description | Type |
| --- | --- | --- |
| groups | A list containing environments with detailed information. For the detailed list of responses, refer to [Group Details](#group-details). An empty result is returned as an empty list. | list |
| totalCount | Total number of Groups retrieved on the current page. | integer |
| nextLink | Reference to the next page of results. | string |

### Group Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the Group. | string |
| displayName | The display name of the Group. | string |
| description | The description of the Group. | string |
| groupType | The type of the Group.<br>Valid values:<ul><li>**1** for Microsoft 365 Group</li><li>**2** for Security group</li><li>**3** for Distribution group</li><li>**4** for Mail-enabled security group</li><li>**-1** for Unknown</li></ul> | integer |
| sourceType | The source of the Group.<br>Valid values:<ul><li>**1** for Cloud</li><li>**2** for On-premises</li><li>**4** for Hybrid</li><li>**8** for Pending to be hybrid</li></ul> | integer |
| securityEnabled | Indicates whether the Group is security-enabled.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| isAssignableToRole | Indicates whether the Microsoft Entra roles can be assigned to this Group.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| visibility | The visibility of the Group.<br>Valid values:<ul><li>**1** for Public</li><li>**2** for Private</li><li>**4** for Membership hidden</li><li>**-1** for Unknown</li></ul> | integer |
| sensitivityLabelName | The name of the sensitivity label applied to the Group. | string |
| roleDisplayNames | The display namess of the assigned roles, separated by semicolon and space. Can be null when unavailable. | string |
| createdDateTime | The creation time in UTC ISO 8601 format. Can be null when unavailable. | string |
| firstScanTime | The time when the Group was initially scanned into EnPower in UTC ISO 8601 format. Can be null when unavailable. | string |
| lastActiveDate | The time for the latest Group activity in UTC ISO 8601 format. Can be null when unavailable. | string |
| tenant | The tenant that the Group belongs to. Refer to [Tenant Details](#tenant-details). | object |
| container | The container that the Group belongs to. Refer to [Container Details](#container-details). | object |
| membership | The membership type and member counts. Refer to [Membership Details](#membership-details). | object |
| mail | The Group's email settings and mailbox size. Refer to [Mail Details](#mail-details). | object |
| connectedSite | The Group's connected SharePoint site. Refer to [Connected Site Details](#connected-site-details). | object |
| hasConnectedTeams | Indicates whether the Group has connected to a Microsoft Teams.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| hasConnectedViva | Indicates whether the Group is connected to a Viva Engage community.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| onPremises | If the group is hybrid or pending to be hybrid, the on-premises properties of the groups are returned. Refer to [On-Premises Details](#on-premises-details). | object |
| additionalProperties | The Cloud Governance information of the Group. Refer to [Cloud Governance Details](#cloud-governance-details). | object |

### Tenant Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the tenant. | string |
| domain | The domain of the tenant. | string |

### Container Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the container. | string |
| name | The name of the container. | string |

### Membership Details

| Elements | Description | Type |
| --- | --- | --- |
| membershipType | The membership type of the Group.<br>Valid values:<ul><li>**1** for Assigned</li><li>**2** for Dynamic</li><li>**-1** for Unknown</li></ul> | integer |
| ownerCount | The number of Group owners. | integer |
| memberCount | The number of Group members. | integer |
| externalMemberCount | The number of external Group members. | integer |

### Mail Details

| Elements | Description | Type |
| --- | --- | --- |
| address | The email address of the Group. | string |
| nickname | The mail nickname of the Group. | string |
| enabled | Indicates whether the Group is mail-enabled.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| aliases | The Group's aliases, with proxy address protocol prefixes removed and duplicates excluded. An empty list is returned when unavailable. | list |
| hideFromAddressLists | Indicates whether the Group is hidden from the address list.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| allowExternalSenders | Indicates the whether external senders are allowed to send emails to the Group. Security groups return false; on-premises Groups use the on-premises mail-enabled value.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| mailboxSizeGB | The mailbox size used by this Group in GB, calculated from bytes divided by 1024 cubed and rounded to four decimal places.| number |

### Connected Site Details

| Elements | Description | Type |
| --- | --- | --- |
| url | The URL of the connected SharePoint site. | string |
| status | The status of the connected site.<br>Valid values:<ul><li>**0** for Unknown</li><li>**1** for Unlock</li><li>**2** for Read Only</li><li>**3** for No access</li><li>**4** for No additions</li><li>**5** for Archived</li><li>**6** for Recently archived</li><li>**7** for Reactivating</li></ul> | integer |
| storageUsedGB | The used site storage in GB, calculated from MB divided by 1024 and rounded to four decimal places. Can be null. | number |

### On-Premises Details

| Elements | Description | Type |
| --- | --- | --- |
| domainName | The on-premises domain name. | string |
| groupScope | The scope of the on-premises Group.<br>Valid values:<ul><li>**4** for Domain local</li><li>**8** for Global</li><li>**16** for Universal</li></ul> | integer |
| distinguishedName | The distinguished name of the Group. | string |
| syncEnabled | Indicates whether on-premises synchronization is enabled. <br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| samAccountName | The SAM account name of the Group. | string |
| mailEnabled | Indicates whether the on-premises group is mail-enabled.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| organizationUnit | The organizational unit or container path derived from the distinguished name. | string |
| container | The on-premises container. Refer to [Container Details](#container-details). | object |
| managedBy | The display name of the on-premises manager. Can be null when the manager's display name is unavailable. | object |


### Cloud Governance Details

| Elements | Description | Type |
| --- | --- | --- |
| isRegistered | Indicates whether the Group is registered in Cloud Governance. | boolean |
| primaryContact | The primary contact of the Group. Can be null. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| secondaryContact | The secondary contact of the Group. Can be null. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| enableDynamicMembership | The Cloud Governance dynamic membership setting. Can be null. | boolean |
| claimStatus | The Cloud Governance contact election claim status.<br>Valid values:<br>**0** for Unclaimed<br>**1** for Claiming<br>**2** for Claimed<br>**3** for Failed<br>**4** for Overdue | integer |
| contactElectionProfile | The name of the applied contact election profile. Can be null when no profile is applied or available. | string |
| renewal | Renewal information. Refer to [Renewal Details](#renewal-details). | object |

### Renewal Details

| Elements | Description | Type |
| --- | --- | --- |
| profile | The name of the applied renewal profile. | string |
| phase | The current Cloud Governance phase.<br>Valid values:<ul><li>**0** for Confirmed</li><li>**1** for Import processing</li><li>**2** for Pending confirmation of governance details</li><li>**3** for Import completed with exception</li><li>**4** for Governance details confirmation overdue</li><li>**5** for Renewal pending</li><li>**6** for Renewal overdue</li><li>**7** for Renewal in progress</li><li>**8** for Renewal completed with exception</li><li>**9** for Locked</li><li>**10** for Renewal canceled</li><li>**11** for Preparing renewal report</li><li>**12** for Invalid</li><li>**13** for Archived</li><li>**14** for Escalation</li><li>**15** for IT renewal canceled</li><li>**16** for Lifecycle action pending approval</li></ul> | integer |
| assignees | The current renewal phase assignee information. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| phaseStartTime | The phase start time in UTC ISO 8601 format. Can be null. | string |
| dueDate | The renewal due date in UTC ISO 8601 format. Can be null. | string |
| nextDate | The next renewal date in UTC ISO 8601 format. Can be null. | string |
| lastTime | The last renewal time in UTC ISO 8601 format. Can be null. | string |
| lastRenewedBy | The latest user who renewed the Group. Refer to [Cloud Governance Contact Details](#cloud-governance-contact-details). | object |

### Cloud Governance User Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the user. | string |
| displayName | The display name of the user. | string |
| email | The email address of the user. | string |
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

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined in the references. This will return the relevant Group details in a structured format, enabling easy integration with other systems or applications. The following requests use the AvePoint Graph API host in the US - East region.

```
https://graph-us.avepointonlineservices.com/m365management/groups
```

To retrieve no more than 50 Microsoft 365 Groups in a specific tenant:

```
https://graph-us.avepointonlineservices.com/m365management/groups?tenant=sampletenant&groupType=1&top=50
```


## Response Sample

If the request is successfully processed, a 200 OK response is returned with the requested Group information. For details on HTTP status codes, refer to [HTTP Status Code](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#http-status-code).

```json
{
  "groups": [
    {
      "id": "11111111-****-****-****-111111111111", // The unique identifier of the Group
      "displayName": "Sample Microsoft 365 Group", // The display name of the Group
      "description": "Sample Group description", // The description of the Group
      "groupType": 1, // The type of the Group
      "sourceType": 1, // The source of the Group
      "securityEnabled": false, // Indicates whether the Group is security-enabled
      "isAssignableToRole": false, // Indicates whether Microsoft Entra roles can be assigned to the Group
      "visibility": 1, // The visibility of the Group
      "sensitivityLabelName": null, // The name of the sensitivity label applied to the Group
      "roleDisplayNames": null, // The assigned role display names separated by a semicolon and a space
      "createdDateTime": "2026-11-01T00:00:00.0000000Z", // The creation time in UTC ISO 8601 format
      "firstScanTime": "2026-11-02T00:00:00.0000000Z", // The time when the Group was initially scanned into EnPower in UTC ISO 8601 format
      "lastActiveDate": null, // The latest Group activity time in UTC ISO 8601 format
      "tenant": { 
        "id": "22222222-****-****-****-222222222222", // The unique identifier of the tenant
        "domain": "sample.onmicrosoft.com" // The domain of the tenant
      },
      "container": { 
        "id": "33333333-****-****-****-333333333333", // The unique identifier of the container
        "name": "Sample Groups" // The name of the container
      },
      "membership": { 
        "membershipType": 1, // The membership type of the Group
        "ownerCount": 2, // The number of Group owners
        "memberCount": 10, // The number of Group members
        "externalMemberCount": 1 // The number of external Group members
      },
      "mail": { 
        "address": "sample-group@sample.onmicrosoft.com", // The email address of the Group
        "nickname": "sample-group", // The mail nickname of the Group
        "enabled": true, // Indicates whether the Group is mail-enabled
        "aliases": ["sample-group@sample.onmicrosoft.com"], // The Group aliases with protocol prefixes removed and duplicates excluded
        "hideFromAddressLists": false, // Indicates whether the Group is hidden from the address list
        "allowExternalSenders": false, // Indicates whether external senders can send emails to the Group
        "mailboxSizeGB": 0.25 // The mailbox size used by the Group in GB
      },
      "connectedSite": { 
        "url": "https://sample.sharepoint.com/sites/sample-group", // The URL of the connected SharePoint site
        "status": 0, // The status of the connected site
        "storageUsedGB": 1.5 // The used site storage in GB
      },
      "hasConnectedTeams": true, // Indicates whether the Group has connected to Microsoft Teams
      "hasConnectedViva": false, // Indicates whether the Group is connected to a Viva Engage community
      "onPremises": null, // The on-premises properties for a hybrid or pending-to-be-hybrid Group
      "additionalProperties": { 
        "isRegistered": false, // Indicates whether the Group is registered in Cloud Governance
        "primaryContact": null, // The primary contact of the Group
        "secondaryContact": null, // The secondary contact of the Group
        "enableDynamicMembership": null, // The Cloud Governance dynamic membership setting
        "claimStatus": null, // The Cloud Governance contact election claim status
        "contactElectionProfile": null, // The name of the applied contact election profile
        "renewal": {
          "profile": null, // The name of the applied renewal profile
          "phase": null, // The current Cloud Governance phase
          "assignees": null, // The current renewal phase assignee information
          "phaseStartTime": null, // The phase start time in UTC ISO 8601 format
          "dueDate": null, // The renewal due date in UTC ISO 8601 format
          "nextDate": null, // The next renewal date in UTC ISO 8601 format
          "lastTime": null, // The last renewal time in UTC ISO 8601 format
          "lastRenewedBy": null // The latest user who renewed the Group
        }
      }
    }
  ],
  "totalCount": 1, // Total number of Groups retrieved on the current page
  "nextLink": null // Reference to the next page of results
}
```
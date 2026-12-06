# Retrieve SharePoint Online Site Details

Use this API to access and retrieve information about your SharePoint Online sites.

## Permission

You must register the app through AvePoint Online Services > App registrations to authenticate and authorize your access to AvePoint Graph API. For details, refer to [Authentication and Authorization](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#authentication-and-authorization).

| API | Permission |
| --- | --- |
| `/m365management/sharepointsites` | enpower.data.read.all |

## Request

This section provides details on the HTTP method and endpoint used to retrieve SharePoint Online site information.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/m365management/sharepointsites` | Retrieves your SharePoint Online sites' information. |

## Query Parameters

The API supports several query parameters to refine and customize the data retrieval process.

| Parameters | Description | Type | Required |
| --- | --- | --- | --- |
| top | The number of site records returned on each page. The default number is 100. Use a number from 1 to 1000. | integer | No |
| tenant | The GUID of tenant in which data of sites are retrieved. By default, sites from all tenants are retrieved. | string | No |
| siteType | The type of sites to retrieve. The value default is **0**.<br>Valid values:<ul><li>**0** for SharePoint site collections (not connected to Groups) </li><li>**1** for Group team sites</li></ul> | integer | No |

## Responses

The API response provides detailed information about the sites retrieved. Each site in the response includes various attributes that describe its properties and status.

| Elements | Description | Type |
| --- | --- | --- |
| sharepoints | A list containing detailed site information. Refer to [SharePoint Site Details](#sharepoint-site-details). | list |
| totalCount | The number of sites returned on the current page,. | integer |
| nextLink | Reference to the next page of results. | string |

### SharePoint Site Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the site. | string |
| displayName | The display name of the site. | string |
| url | The URL of the site. | string |
| geoLocation | The geographic location reported for the site. | string |
| siteStatus | The status of the site.<br>Valid values:<ul><li>**0** for Unknown</li><li>**1** for Unlock</li><li>**2** for Read only</li><li>**3** for No Access</li><li>**4** for No additions</li><li>**5** for Archived</li><li>**6** for Recently archived</li><li>**7** for Reactivating</li></ul> | integer |
| restrictContentFromM365Copilot | Indicates whether the site's content is restricted from Microsoft 365 Copilot. <br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| siteAdminCount | The number of site administrators. | integer |
| templateName | The site template name. | string |
| createdDateTime | The creation time of the site, formatted as yyyy-MM-dd HH:mm:ss. | string |
| scanTime | The last time the site was successfully added to or refreshed in EnPower by an incremental scan, formatted as yyyy-MM-dd HH:mm:ss. For an existing site that is updated by a full scan, this value remains unchanged as the initial scan time. | string |
| createdFrom | The reported creation source of the site. | string |
| externalSharing | The external sharing setting of the site.<br>Valid values:<ul><li>**0** for Disabled</li><li>**1** for External user sharing only</li><li>**2** for External User and guest sharing</li><li>**3** for Existing external user sharing only</li></ul> | integer |
| tenant | The tenant that the site belongs to. Refer to [Tenant Details](#tenant-details). | object |
| container | The container that the site belongs to. Refer to [Container Details](#container-details). | object |
| hubSite | Hub site information. Refer to [Hub Site Details](#hub-site-details). | object |
| owner | The site owner. Refer to [Site Contact Details](#site-contact-details). | object |
| createdBy | The site creator. Refer to [Site Contact Details](#site-contact-details). | object |
| storage | Storage information of the site. Refer to [Storage Details](#storage-details). | object |
| activity | Activity statistics of the site. Refer to [Activity Details](#activity-details). | object |
| sensitivityLabel | Details of sensitivity label applied to the site. Refer to [Sensitivity Label Details](#sensitivity-label-details). | object |
| informationBarriers | Information barrier settings of the site. Refer to [Information Barriers Details](#information-barriers-details). | object |
| connectedTeams |Information of Teams/Groups connected to the site. Refer to [Connected Team Details](#connected-team-details). | object |
| additionalProperties | Details of Cloud Governance information. Refer to [Cloud Governance Details](#cloud-governance-details). | object |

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

### Hub Site Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The reported hub site ID. | string |
| displayName | The display name of the hub site. | string |
| isHubSite | Indicates whether the current site is a hub site.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |

### Site Contact Details

| Elements | Description | Type |
| --- | --- | --- |
| displayName | The display name of the contact. | string |
| email | The email address of the contact. | string |

### Storage Details

| Elements | Description | Type |
| --- | --- | --- |
| maximumGB | The maximum storage in GB, calculated from MB divided by 1024. | number |
| usedGB | The used storage in GB, calculated from MB divided by 1024. | number |
| usedPercentage | The percentage of storage used. It is calculated by dividing used MB by maximum MB, rounding the result to four decimal places, and multiplying by 100. | number |

### Activity Details

| Elements | Description | Type |
| --- | --- | --- |
| lastActivity | The latest time of the site activity, formatted as yyyy-MM-dd HH:mm:ss. | string |
| fileViewedOrEditedCount | The number of file views or edits reported for the site.| integer |
| pageViewCount | The reported number of page views. | integer |
| pageVisitCount | The reported number of page visits. | integer |
| fileStoredCount | The reported number of stored files. | integer |
| last7DaysActivityCount | The activity count in the last 7 days.  | integer |
| last30DaysActivityCount | The activity count in the last 30 days. | integer |
| last90DaysActivityCount | The activity count in the last 90 days. | integer |

### Sensitivity Label Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The unique identifier of the sensitivity applied. | string |
| name | The name of the sensitivity applied. | string |

### Information Barriers Details

| Elements | Description | Type |
| --- | --- | --- |
| mode | The information barrier mode.<br>Valid values:<ul><li>**0** for Not applicable</li><li>**1** for Open</li><li>**2** for Explicit</li><li>**3** for Implicit</li><li>**4** for Owner moderated</li><li>**5** for Mixed</li></ul> | integer |
| segmentCount | The number of information barrier segments. | integer |
| segmentDisplayNames | The segment display names. A| list |

### Connected Team Details

| Elements | Description | Type |
| --- | --- | --- |
| id | The ID of the connected Team/Group. | string |
| teamName | The corresponding Team name for the connected Group. | string |
| groupEmail | The email address of the connected Team/Group. | string |

### Cloud Governance Details

| Elements | Description | Type |
| --- | --- | --- |
| isRegistered | Indicates whether the site is registered in Cloud Governance.<br>Valid values:<ul><li>**true** for yes</li><li>**false** for no</li></ul> | boolean |
| primaryContact | The primary contact of the site. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| secondaryContact | The secondary contact of the site. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| claimStatus | The Cloud Governance contact election claim status.<br>Valid values:<ul><li>**0** for Unclaimed</li><li>**1** for Claiming</li><li>**2** for Claimed</li><li>**3** for Failed</li><li>**4** for Overdue</li></ul> | integer |
| contactElectionProfile | The name of contact election profile applied to the site. | string |
| renewal | The detailed renewal information of the site. Refer to [Renewal Details](#renewal-details). | object |

### Renewal Details

| Elements | Description | Type |
| --- | --- | --- |
| profile | The name of renewal profile applied to the site. Can be null. | string |
| phase | The current Cloud Governance phase.<br>Valid values:<ul><li>**0** for Confirmed</li><li>**1** for Import processing</li><li>**2** for Pending confirmation of governance details</li><li>**3** for Import completed with exception</li><li>**4** for Governance details confirmation overdue</li><li>**5** for Renewal pending</li><li>**6** for Renewal overdue</li><li>**7** for Renewal in progress</li><li>**8** for Renewal completed with exception</li><li>**9** for Locked</li><li>**10** for Renewal canceled</li><li>**11** for Preparing renewal report</li><li>**12** for Invalid</li><li>**13** for Archived</li><li>**14** for Escalation</li><li>**15** for IT renewal canceled</li><li>**16** for Lifecycle action pending approval</li></ul> | integer |
| assignees | The current renewal phase assignee information. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |
| phaseStartTime | The phase start time in UTC ISO 8601 format. | string |
| dueDate | The renewal due date in UTC ISO 8601 format. | string |
| nextDate | The next renewal date in UTC ISO 8601 format. | string |
| lastTime | The last renewal time in UTC ISO 8601 format. | string |
| lastRenewedBy | The latest user who renewed the site. Refer to [Cloud Governance User Details](#cloud-governance-user-details). | object |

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

To use this API, send a GET request to the specified endpoint, including necessary parameters as defined in the references. This will return the relevant SharePoint site details in a structured format, enabling easy integration with other systems or applications. The following requests use the AvePoint Graph API host in the US - East region.

```
https://graph-us.avepointonlineservices.com/m365management/sharepointsites
```

To retrieve no more than 50 SharePoint site collections not connected to Groups in a specific tenant:

```
https://graph-us.avepointonlineservices.com/m365management/sharepointsites?tenant=22222222-****-****-****-222222222222&siteType=0&top=50
```


## Response Sample

If the request is successfully processed, a 200 OK response is returned with the requested site information. For details on HTTP status codes, refer to [HTTP Status Code](https://learn.avepoint.com/docs/Use-AvePoint-Graph-API.html#http-status-code).

```json
{
  "sharepoints": [
    {
      "id": "44444444-****-****-****-444444444444", // The unique identifier of the site
      "displayName": "Sample Communication Site", // The display name of the site
      "url": "https://sample.sharepoint.com/sites/communication", // The URL of the site
      "geoLocation": "NAM", // The geographic location reported for the site
      "siteStatus": 0, // The status of the site
      "restrictContentFromM365Copilot": false, // Indicates whether the site content is restricted from Microsoft 365 Copilot
      "siteAdminCount": 2, // The number of site administrators
      "templateName": "SITEPAGEPUBLISHING#0", // The site template name
      "createdDateTime": "2026-11-01 00:00:00", // The creation time of the site formatted as yyyy-MM-dd HH:mm:ss
      "scanTime": "2026-11-02 00:00:00", // The last time the site was successfully added to or refreshed in EnPower by an incremental scan.
      "createdFrom": null, // The reported creation source of the site
      "externalSharing": 0, // The external sharing setting of the site
      "tenant": {
        "id": "22222222-****-****-****-222222222222", // The unique identifier of the tenant
        "domain": "sample.onmicrosoft.com" // The domain of the tenant
      },
      "container": {
        "id": "33333333-****-****-****-333333333333", // The unique identifier of the container
        "name": "Sample Sites" // The name of the container
      },
      "hubSite": {
        "id": "00000000-0000-0000-0000-000000000000", // The reported hub site ID
        "displayName": null, // The display name of the hub site
        "isHubSite": false // Indicates whether the current site is a hub site
      },
      "owner": {
        "displayName": "Sample Owner", // The display name of the contact
        "email": "owner@sample.onmicrosoft.com" // The email address of the contact
      },
      "createdBy": {
        "displayName": "Sample Creator", // The display name of the contact
        "email": "creator@sample.onmicrosoft.com" // The email address of the contact
      },
      "storage": {
        "maximumGB": 10.0, // The maximum storage in GB calculated from MB divided by 1024
        "usedGB": 1.5, // The used storage in GB calculated from MB divided by 1024
        "usedPercentage": 15.0 // The percentage of storage used
      },
      "activity": {
        "lastActivity": "2026-11-03 00:00:00", // The latest site activity time formatted as yyyy-MM-dd HH:mm:ss
        "fileViewedOrEditedCount": 5, // The number of file views or edits reported for the site
        "pageViewCount": 20, // The reported number of page views
        "pageVisitCount": 10, // The reported number of page visits
        "fileStoredCount": 100, // The reported number of stored files
        "last7DaysActivityCount": 35, // The activity count in the last 7 days
        "last30DaysActivityCount": 70, // The activity count in the last 30 days
        "last90DaysActivityCount": 140 // The activity count in the last 90 days
      },
      "sensitivityLabel": {
        "id": "00000000-0000-0000-0000-000000000000", // The unique identifier of the sensitivity label
        "name": null // The name of the sensitivity label
      },
      "informationBarriers": {
        "mode": 0, // The information barrier mode
        "segmentCount": 0, // The number of information barrier segments
        "segmentDisplayNames": [] // The segment display names
      },
      "connectedTeams": null, // Information about the Groups and Teams connected to the site
      "additionalProperties": {
        "isRegistered": false, // Indicates whether the site is registered in Cloud Governance
        "primaryContact": null, // The primary contact of the site
        "secondaryContact": null, // The secondary contact of the site
        "claimStatus": null, // The Cloud Governance contact election claim status
        "contactElectionProfile": null, // The name of the contact election profile applied to the site
        "renewal": {
          "profile": null, // The name of the renewal profile applied to the site
          "phase": null, // The current Cloud Governance phase
          "assignees": null, // The current renewal phase assignee information
          "phaseStartTime": "", // The phase start time in UTC ISO 8601 format
          "dueDate": "", // The renewal due date in UTC ISO 8601 format
          "nextDate": "", // The next renewal date in UTC ISO 8601 format
          "lastTime": "", // The last renewal time in UTC ISO 8601 format
          "lastRenewedBy": null // The latest user who renewed the site
        }
      }
    }
  ],
  "totalCount": 1, // The number of sites returned on the current page
  "nextLink": null // Reference to the next page of results
}
```
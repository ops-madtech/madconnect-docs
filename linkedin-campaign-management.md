---
tags:
  - campaign-creation-trafficking
---

# LinkedIn - Campaign Management

MadConnect connects to the LinkedIn Marketing API so you can create and manage LinkedIn campaign groups, campaigns, creatives and image or video assets by sending requests in MadConnect's standard format. MadConnect maps each request to LinkedIn and returns a normalized result, including the IDs you need for the next step.

## Use Case

Launch and manage LinkedIn Ads campaigns from your own tools or from another system, using the same request format as MadConnect's other campaign connectors. Typical uses:

* Build a campaign structure (campaign group, campaign, creative) from a plan held in another system
* Upload image or video assets and attach them to sponsored creatives
* Activate, pause, update budgets or schedules, and list campaigns without opening Campaign Manager

## Connector Overview

| Field             | Description                                                                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type    | Destination                                                                                                                                       |
| Data Type         | Campaign Management                                                                                                                               |
| Connection Mode   | Synchronous. Use it with an API Sync source                                                                                                       |
| Resources         | Campaign group, campaign, creative, creative asset                                                                                                |
| Supported Actions | Create, Get, List, Update, Activate, Pause, Delete (see [Supported Actions](linkedin-campaign-management.md#supported-actions) for each resource) |
| API Version       | LinkedIn Marketing API `202607` by default, with Rest.li protocol 2.0.0                                                                           |

LinkedIn's campaign group is the top-level container and carries the objective. A campaign is the delivery unit that holds targeting, schedule, cost model and optimization. A creative attaches content to a campaign.

MadConnect validates each request against the selected resource and operation before it calls LinkedIn. API versions change over time; use the version configured for your MadConnect deployment and account.

## Required Credentials

### Authentication

Configure LinkedIn three-legged OAuth credentials for the destination: `clientId`, `secretId` (client secret) and `refreshToken`. The authorization must include the `rw_ads` scope. MadConnect exchanges the refresh token for an access token when it runs a request. Keep your LinkedIn credentials in the saved destination credentials, and use your separate MadConnect token when calling the Sync API.

### Access Requirements

* An ad account on LinkedIn Campaign Manager. The authorized member must hold the **Campaign Manager**, **Account Manager** or **Account Billing Admin** role on it. **Creative Manager** can manage ads and creatives but not campaigns, and **Viewer** is read-only even with `rw_ads`.
* The LinkedIn Page (organization) that owns the sponsored content and uploaded media
* Any content or lead form references used by your campaign
* Your MadConnect API access (the Sync API address and your MadConnect token)

LinkedIn checks account access, organization ownership, objective compatibility and eligibility every time it processes a request.

### Know These Before Configuring

| You need           | Where to obtain it                                                                       |
| ------------------ | ---------------------------------------------------------------------------------------- |
| Ad account ID      | Campaign Manager, from the target ad account                                             |
| Organization ID    | The LinkedIn Page that owns the sponsored content and uploaded media                     |
| Campaign group ID  | Returned when the connector creates a campaign group, or taken from an existing group    |
| Campaign ID        | Returned when the connector creates a campaign, or taken from an existing campaign       |
| Image or video URN | Returned by `creativeAsset` create, for example `urn:li:image:...` or `urn:li:video:...` |
| Creative ID        | Returned by `creative` create; a sponsored creative URN                                  |
| Lead form URN      | The form attached to the campaign, when using lead generation                            |

Send account and object IDs as strings. Numeric IDs and supported `urn:li:...` values are accepted for most campaign objects. Keep media URNs intact; they are not numeric object IDs.

## One-Time Setup

The MadConnect UI is used only to save your credentials and create the API (Sync) connection. Every later action goes through requests.

**Save Destination Credentials**

* Open the LinkedIn Campaign destination configuration in MadConnect
* Save your LinkedIn credentials and save the configuration

**Create the Connection**

* Create a connection with **API Sync** as the source and **LinkedIn Campaign** as the destination
* Select the saved destination credentials, complete any required connection fields, give the connection a clear name, and save it

**Note the Connection ID**

* Open **My Connections** and copy the connection's ID. Send it as `connectionId` in every request

## How LinkedIn Ads Are Organized

```
Ad account
  Campaign group    objective, shared budget, schedule
    Campaign        targeting, delivery schedule, cost model, optimization
      Creative      sponsored content attached to the campaign
        Image or video URN (uploaded asset)
```

For a new image creative: upload the image, create a campaign group, create a campaign inside that group, then create a creative using the campaign ID and the image URN. Video creatives follow the same order after the video is uploaded and processed. Create the campaign group as `DRAFT` and the campaign as `PAUSED` or `DRAFT` while you configure them. A creative can be created as `DRAFT` and activated later; activating an eligible creative may start LinkedIn review.

## Supported Actions

| Resource        | Operations                                         | Notes                                                                    |
| --------------- | -------------------------------------------------- | ------------------------------------------------------------------------ |
| `campaignGroup` | create, get, list, update, delete, activate, pause | Top-level container; carries the objective and an optional shared budget |
| `campaign`      | create, get, list, update, delete, activate, pause | Delivery unit and targeting level                                        |
| `creative`      | create, get, list, update, delete, activate, pause | Creates sponsored creatives from existing content or uploaded media      |
| `creativeAsset` | create, get, list, update, delete                  | Create uploads images and videos; delete archives media where supported  |

Updates use LinkedIn partial updates. `activate` and `pause` are status updates. Deleting does not always remove an object: LinkedIn hard-deletes only `DRAFT` campaigns and campaign groups, and the connector sets other objects to the status LinkedIn allows (for example `PENDING_DELETION`).

## IDs Each Action Needs

| Resource        | Create and list                                                                                                                           | Get, update, delete, activate or pause                                                     |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `campaignGroup` | `accountId`; create also needs `campaign.name`, `campaign.status` and a schedule                                                          | `accountId`, `campaignGroupId`                                                             |
| `campaign`      | `accountId`, `campaignGroupId`; create also needs name, status, schedule, cost, budget and targeting (see Campaign Fields)                | `accountId`, `campaignId`                                                                  |
| `creative`      | `accountId`; create needs `campaignId` and either a content reference or inline creative inputs                                           | `accountId`, `creativeId`                                                                  |
| `creativeAsset` | Create needs `accountId`, `organizationId` and `asset.image.sourceUrl` or `asset.video.sourceUrl`; list needs `accountId` and `assetType` | Get, update and delete need `assetId`; include `accountId` where the operation requires it |

Parent IDs must refer to objects in the intended ad account. Save every returned ID or URN for later requests.

## How to Send a Request

Send every request to:

```
POST <MadConnect Sync API address>/gateway/v1/sync/execute
Authorization: Bearer <MadConnect token>
Content-Type: application/json
```

Use a distinct `idempotencyKey` for each intended change. The payload holds only the resource's fields; LinkedIn credentials never belong in it. Dates in `runSchedule` are epoch milliseconds. The connector also accepts supported ISO-8601 values and converts them; include a time zone when you send a date and time. The schedule end is exclusive.

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaignGroup",
  "operation": "create",
  "idempotencyKey": "linkedin-group-001",
  "waitForResult": true,
  "payload": {
    "accountId": "123456789",
    "campaign": {
      "name": "Summer Launch",
      "status": "DRAFT",
      "objectiveType": "WEBSITE_VISIT",
      "runSchedule": { "start": 1798761600000, "end": 1801440000000 }
    }
  }
}
```

### Request Validation

MadConnect validates the resource and operation payload before calling LinkedIn. Missing required fields, invalid enum values and malformed IDs return `VALIDATION_ERROR` without a request to LinkedIn.

### The Answer You Get Back

```json
{
  "runId": "<runId>",
  "connectionId": "<connectionId>",
  "resource": "campaignGroup",
  "operation": "create",
  "operationKey": "CAMPAIGNGROUP/CREATE",
  "status": "SUCCESS",
  "result": { "campaignGroupId": "635137195" },
  "errors": null
}
```

A create result may hold only the new ID; use `get` to retrieve the saved fields. Send the header `rawResponse: true` to include LinkedIn's original response as `platformResponse` on success. Failures always include the original response.

### Long Requests

If the gateway returns `status: PENDING`, poll the run until it reaches a final status:

```
GET <MadConnect Sync API address>/gateway/v1/sync/runs/<runId>
```

Video upload and processing can take longer than ordinary requests. Gateway wait limits depend on your deployment.

### Lists, Page by Page

```json
{ "accountId": "123456789", "pageSize": 100 }
```

List requests accept `pageSize` and `pageToken`. Send the previous page's `metadata.nextPageToken` as `pageToken` until no token is returned. The maximum page size is 1000. Campaign and creative lists can be filtered by supported identifiers or status values; send only filters documented for the operation.

## Field Mapping

### Campaign Group Fields

`"resource": "campaignGroup"`

| Field                                 | Meaning                                                                                                                                                                                                                                |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountId`                           | Ad account ID used to route the request. Required on every operation                                                                                                                                                                   |
| `campaign.name`                       | Campaign group name                                                                                                                                                                                                                    |
| `campaign.status`                     | Group state. Create supports `ACTIVE` or `DRAFT`; use `DRAFT` for setup, then activate                                                                                                                                                 |
| `campaign.objectiveType`              | Objective shared by every campaign in the group, such as `BRAND_AWARENESS`, `WEBSITE_VISIT`, `ENGAGEMENT`, `LEAD_GENERATION`, `VIDEO_VIEWS`, `WEBSITE_CONVERSIONS` or `JOB_APPLICANTS`. Optional, and cannot be changed after creation |
| `campaign.runSchedule.start` / `.end` | Inclusive start and exclusive end in epoch milliseconds. Start is required; end is required when a total budget is set                                                                                                                 |
| `campaign.totalBudget`                | Lifetime group budget, for example `{"amount":"5000","currencyCode":"USD"}`. Amounts are major currency units and the currency must match the account                                                                                  |
| `campaign.dailyBudget`                | Daily budget. Only valid with dynamic budget optimization                                                                                                                                                                              |
| `campaign.budgetOptimization`         | Optional bid and budget optimization settings                                                                                                                                                                                          |

### Campaign Fields

`"resource": "campaign"`

| Field                                           | Meaning                                                                                                                                                                                            |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountId` / `campaignId` / `campaignGroupId`  | Account routing ID, campaign ID and parent group ID                                                                                                                                                |
| `campaign.name` / `campaign.status`             | Name and delivery state. Create supports `ACTIVE`, `PAUSED` or `DRAFT`                                                                                                                             |
| `campaign.type`                                 | Ad format family: `SPONSORED_UPDATES`, `TEXT_AD`, `SPONSORED_INMAILS` or `DYNAMIC`                                                                                                                 |
| `campaign.costType`                             | Billing model: `CPM`, `CPC` or `CPV`                                                                                                                                                               |
| `campaign.objectiveType`                        | If sent, must match the objective inherited from the group                                                                                                                                         |
| `campaign.optimizationTargetType`               | Optimization target such as `MAX_CLICK`, `MAX_IMPRESSION`, `MAX_LEAD`, `MAX_VIDEO_VIEW` or `MAX_CONVERSION`. Some objective combinations need it set explicitly                                    |
| `campaign.targetingCriteria`                    | LinkedIn include and exclude targeting. Include at least one location facet                                                                                                                        |
| `campaign.locale`                               | Country and language, for example `{"country":"US","language":"en"}`                                                                                                                               |
| `campaign.runSchedule`                          | Start and end in epoch milliseconds; end is exclusive                                                                                                                                              |
| `campaign.dailyBudget` / `campaign.totalBudget` | Campaign budget as a Money object. LinkedIn requires one of the two. Amounts are major currency units                                                                                              |
| `campaign.unitCost`                             | Bid amount as a Money object. Required by LinkedIn on create                                                                                                                                       |
| `campaign.politicalIntent`                      | Political advertising declaration, such as `NOT_POLITICAL` or `NOT_DECLARED`. Required by LinkedIn on create; from 2026-12-15 LinkedIn rejects EU-targeted campaigns created without a declaration |
| `campaign.offsiteDeliveryEnabled`               | Whether eligible delivery on LinkedIn's partner sites and apps is on. Required by LinkedIn on create                                                                                               |

Objective, cost type, optimization target and format combinations must be supported by LinkedIn and by the account. The connector supplies common defaults for several objectives; some combinations still need an explicit optimization target or unit cost.

### Creative Fields

`"resource": "creative"`

| Field                                                 | Meaning                                                           |
| ----------------------------------------------------- | ----------------------------------------------------------------- |
| `accountId` / `campaignId`                            | Account and parent campaign                                       |
| `creative.content.reference`                          | Existing content reference, such as an eligible post or share URN |
| `creative.inlineContent.post.author`                  | Organization URN that owns the sponsored post                     |
| `creative.inlineContent.post.commentary`              | Optional post text                                                |
| `creative.inlineContent.post.content.media.id`        | Uploaded image or video URN                                       |
| `creative.intendedStatus`                             | State at creation: `ACTIVE`, `PAUSED` or `DRAFT`                  |
| `creative.leadgenCallToAction.destination` / `.label` | Lead form URN and call-to-action label, where applicable          |

The shorthand request in Example 4 (`organizationId`, `assetId`, `name`) builds an inline sponsored post from the organization and the media URN. Creative `get` returns serving and review fields by default, including `isServing`, `servingHoldReasons` and `review`. A successful create or activation does not guarantee delivery; check these fields after LinkedIn review.

### Creative Asset Fields

`"resource": "creativeAsset"`

| Operation    | Inputs and behavior                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Image upload | `accountId`, `organizationId` and `asset.image.sourceUrl`. Returns an image URN. JPEG, PNG or GIF images                                      |
| Video upload | `accountId`, `organizationId` and `asset.video.sourceUrl`. The connector starts the upload, sends the parts, finalizes, then checks the video |
| Get asset    | `assetId` as a LinkedIn image or video URN                                                                                                    |
| List assets  | `accountId` and `assetType` (`IMAGE` or `VIDEO`), with optional status and paging filters                                                     |
| Update asset | Rename an image, or set the media library status to `ACTIVE` or `ARCHIVED`                                                                    |
| Delete asset | LinkedIn has no general hard delete for media; deleting archives the asset                                                                    |

The source URL must be reachable over public HTTP or HTTPS and must not contain embedded credentials. Media URNs and sponsored creative IDs are different: pass the media URN when creating the creative, and the creative ID when reading or managing it.

## Examples

Replace IDs, dates, currency and creative content with values valid for your account.

### 1. Upload an Image

```json
{
  "connectionId": "<connectionId>",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "linkedin-image-001",
  "waitForResult": true,
  "payload": {
    "accountId": "123456789",
    "organizationId": "9876543",
    "asset": { "image": { "sourceUrl": "https://cdn.example.com/summer.jpg" } }
  }
}
```

Save `result.assetId` as the image URN (for example `urn:li:image:...`).

### 2. Create a Campaign Group

Use the request shown under [How to Send a Request](linkedin-campaign-management.md#how-to-send-a-request). Save `result.campaignGroupId` for the next step.

### 3. Create a Campaign

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "linkedin-campaign-001",
  "waitForResult": true,
  "payload": {
    "accountId": "123456789",
    "campaignGroupId": "<campaignGroupId from step 2>",
    "campaign": {
      "name": "US Website Visits",
      "status": "PAUSED",
      "type": "SPONSORED_UPDATES",
      "costType": "CPC",
      "optimizationTargetType": "MAX_CLICK",
      "unitCost": { "amount": "5.00", "currencyCode": "USD" },
      "dailyBudget": { "amount": "75", "currencyCode": "USD" },
      "politicalIntent": "NOT_POLITICAL",
      "offsiteDeliveryEnabled": false,
      "locale": { "country": "US", "language": "en" },
      "runSchedule": { "start": 1798761600000, "end": 1801440000000 },
      "targetingCriteria": {
        "include": {
          "and": [
            { "or": { "urn:li:adTargetingFacet:locations": ["urn:li:geo:103644278"] } }
          ]
        }
      }
    }
  }
}
```

The location URN is an example. Use a location facet valid for your targeting plan. Save `result.campaignId` for creative creation.

### 4. Create an Inline Image Creative

```json
{
  "connectionId": "<connectionId>",
  "resource": "creative",
  "operation": "create",
  "idempotencyKey": "linkedin-creative-001",
  "waitForResult": true,
  "payload": {
    "accountId": "123456789",
    "campaignId": "<campaignId from step 3>",
    "organizationId": "9876543",
    "assetId": "<image URN from step 1>",
    "name": "Summer launch image",
    "intendedStatus": "DRAFT"
  }
}
```

Save `result.creativeId`. The creative ID is not the image URN.

### 5. Activate the Campaign Group, Campaign and Creative

Send each activation as a separate request with its own idempotency key.

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "activate",
  "idempotencyKey": "linkedin-campaign-activate-001",
  "waitForResult": true,
  "payload": {
    "accountId": "123456789",
    "campaignId": "<campaignId from step 3>"
  }
}
```

Repeat with `resource: "campaignGroup"` and `campaignGroupId`, then `resource: "creative"` and `creativeId`. A creative may stay under review or be rejected; check `review`, `servingHoldReasons` and `isServing` with a `get` request.

### 6. List Campaigns

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "list",
  "idempotencyKey": "linkedin-campaign-list-001",
  "waitForResult": true,
  "payload": { "accountId": "123456789", "pageSize": 100 }
}
```

For later pages, send the previous response's `metadata.nextPageToken` as `payload.pageToken`.

### 7. Update a Campaign Budget

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "update",
  "idempotencyKey": "linkedin-campaign-budget-001",
  "waitForResult": true,
  "payload": {
    "accountId": "123456789",
    "campaignId": "<campaignId>",
    "dailyBudget": { "amount": "75", "currencyCode": "USD" }
  }
}
```

Budget amounts use major currency units and must match the ad account's currency. LinkedIn decides which budget levels and strategies the account and campaign group allow.

## Errors

A failure returns `status: FAILED`, `result: null` and an `errors` array. Validation errors happen before any LinkedIn call. Platform failures include LinkedIn's raw reply as `platformResponse`.

| Problem                                       | What to check                                                                                                                                            |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Invalid or missing account ID                 | Use the ad account ID and confirm the authorized member holds a role that can manage campaigns                                                           |
| OAuth rejected or unauthorized                | Check the saved refresh token, client credentials, member consent and the `rw_ads` scope                                                                 |
| Missing required schedule or targeting        | Add `runSchedule` and a valid location facet where the resource needs them                                                                               |
| Invalid objective or cost combination         | Match the campaign objective to its group and use compatible cost and optimization settings                                                              |
| Budget rejected                               | Send a Money object with a major-unit amount in the account currency; check the budget level and strategy                                                |
| Campaign create rejected for political intent | Send `campaign.politicalIntent`; it is required for EU-targeted campaigns from 2026-12-15                                                                |
| Image or video upload fails                   | Check the public source URL, the image format, organization ownership and video processing state                                                         |
| Media ID rejected in creative                 | Pass the image or video URN from the upload, not a numeric ID or a creative ID                                                                           |
| Creative not serving                          | Read the creative's review status and serving hold reasons; LinkedIn review may be pending or may have rejected it                                       |
| Delete does not remove the object             | LinkedIn hard-deletes only draft objects; others are archived or set to pending deletion                                                                 |
| Rate limit response (429)                     | LinkedIn limits calls per day for the app and for each member, and resets at midnight UTC. Retry after the reset, or when the error says it is retryable |
| Invalid response                              | MadConnect reports `INVALID_RESPONSE` when response data or required HTTP metadata is malformed                                                          |

## Known Limitations

* Create campaign groups as `DRAFT` and campaigns as `PAUSED` or `DRAFT` while you assemble the campaign. Activate each level deliberately after checking its parent, schedule, targeting and budget.
* The campaign objective is set on the group and cannot be changed after creation. Plan it before you create the group.
* For a non-default campaign group, LinkedIn lets you update only the name and status; budget and schedule changes need a new group.
* Campaign IDs and media URNs play different roles. A creative refers to the campaign ID and the uploaded media URN; later management uses the sponsored creative ID.
* Money amounts are major currency units sent as strings. Do not convert them to minor units.
* Epoch timestamps are in milliseconds, and the end of `runSchedule` is exclusive.
* A successful change confirms the request, not approval or delivery. Creative activation can start LinkedIn review; check the serving and review fields.
* LinkedIn deletion depends on status. A draft object may be hard-deleted; other objects are archived or moved to pending deletion.
* LinkedIn caps an ad account at 5,000 campaigns and 1,000 active campaigns, a non-default campaign group at 2,000 campaigns, and a campaign at 15 active and 85 inactive creatives (as of 2026-12).
* LinkedIn retires each Marketing API version about one year after release. MadConnect updates the version your deployment uses.
* This connector does not create ad accounts, organizations, lead forms or source posts. Prepare these in LinkedIn first.

For field requirements, see LinkedIn's official [Campaign Management API](https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads/account-structure/create-and-manage-campaigns) and [Campaign Groups API](https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads/account-structure/create-and-manage-campaign-groups) documentation. LinkedIn is a trademark of LinkedIn Corporation. Its name and logo are used here only to identify the platform, and their use does not imply endorsement.

---
tags:
  - agentic-enabled
  - campaign-creation-trafficking
---

# Meta - Campaign Management

{% hint style="info" %}
**Agentic Enabled** — run this connector from AI agents in Claude, ChatGPT and Gemini, or directly through the MadConnect Sync API.
{% endhint %}

MadConnect connects to the Meta Marketing API so you can create and manage Meta ad campaigns, ad sets, ads, creatives and creative assets (image uploads, video uploads and story definitions) by sending simple requests in MadConnect's standard format. MadConnect turns each request into the right Meta call and gives you back a clear answer with the Meta IDs you need for the next step.

## How This Connector Works

This is a **synchronous, request-driven** connector, not a UI-configured batch connector like most others in this space. You drive it in real time through the MadConnect Sync API, or through AI agents in Claude, ChatGPT and Gemini. The MadConnect UI is only used once: to save your Meta credentials and create the API (Sync) connection. After that, every create, get, list, update, activate, pause and delete happens through the request/response flow described below, not through scheduled syncs.

## Connector Overview

| Field             | Description                                                                                                                                           |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type    | Destination                                                                                                                                           |
| Data Type         | Campaign Management                                                                                                                                   |
| Connection Mode   | Synchronous                                                                                                                                           |
| Description       | Create, read, update, activate, pause and delete Meta campaigns, ad sets, ads and creatives; upload image and video assets and create story creatives |
| Primary Use Case  | Launching and managing Meta ad campaigns from your own tools or from an AI agent, using one standard format for all ad platforms                      |
| Supported Actions | Create, Get, List, Update, Activate, Pause, Delete (see [Supported Actions](meta-campaign-management.md#supported-actions) for each object)           |
| How You Use It    | MadConnect Sync API, or AI agents in Claude, ChatGPT and Gemini                                                                                       |
| API Version       | Graph API v26.0 \[confirm: Graph API v26.0]                                                                                                           |

## Prerequisites

### Authentication

Configure the destination with a Meta access token. Keep your Meta token in the saved destination credentials, and use your separate MadConnect token when calling the Sync API or working through an AI agent.

### Access Requirements

* Access to the target Meta ad account, with permission to manage its advertising objects
* For story creatives: an accessible Facebook Page, and, when used, a connected Instagram identity
* Any pixel, application, catalog or product set IDs required by your advertising objective — Meta validates account access and object eligibility when it processes each request
* Your MadConnect API access (the Sync API address and your MadConnect token)

### Know These Before Configuring

| You need                      | Where to obtain it                                             |
| ----------------------------- | -------------------------------------------------------------- |
| Ad account ID                 | Select the account in Meta Ads Manager and copy its account ID |
| Facebook Page ID              | Open the Page's settings or business asset details             |
| Instagram identity ID         | Use the Instagram identity connected to your business and Page |
| Pixel or dataset ID           | Select the relevant data source in Meta Events Manager         |
| Application or product set ID | Use the relevant app dashboard or Commerce Manager asset       |

Send IDs as strings. Account IDs may be numeric or prefixed with `act_` — the connector builds the correct account endpoint either way. Other resource IDs must be positive numeric strings. An uploaded image hash is a media reference, not a numeric object ID — keep it separate from your IDs.

## One-Time Setup

The MadConnect UI is used only once, to save your credentials and create the API (Sync) connection that your requests and AI agents will use from then on.

**Save Destination Credentials**

* Open the Meta Ads Campaign destination configuration in MadConnect
* Save your Meta access token and save the configuration \[confirm: one-time UI setup path and whether auth is OAuth or a pasted access token]

**Create the Connection**

* Create a connection with **API (Sync)** as the source and **Meta Ads Campaign** as the destination
* Select your saved destination credentials, complete any required connection fields, give the connection a clear name, and save it

**Note the Connection ID**

* Open **My Connections** and copy the ID of your new connection — send it as `connectionId` in every request

**Start Sending Requests**

* Send requests to the MadConnect Sync API (see [How to Send a Request](meta-campaign-management.md#how-to-send-a-request)), or use an AI agent once agent access is set up (see [Using This Connector from an AI Agent](meta-campaign-management.md#using-this-connector-from-an-ai-agent))
* Everything you create starts **PAUSED**, so nothing spends money until you **activate** it

## How Meta Ads Are Organized

```
Ad account
  Campaign       objective and optional campaign budget
    Ad set       targeting, schedule, optimization and budget
      Ad         references an ad creative

Image or video -> story creative -> ad
```

For a typical website image ad: upload an image, create a story creative using the returned image hash, create a campaign, create an ad set inside that campaign, then create an ad using the story creative ID. Create every delivery object with status `PAUSED` and activate it separately when you're ready.

## Supported Actions

| Resource        | Operations                                                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `campaign`      | create, get, list, update, delete, activate, pause                                                                           |
| `adSet`         | create, get, list, update, delete, activate, pause                                                                           |
| `ads`           | create, get, list, update, delete, activate, pause                                                                           |
| `creative`      | create, get, list, update, delete                                                                                            |
| `creativeAsset` | create, get, list, update, delete; create supports an image upload branch, a video upload branch and a story-creative branch |

Use the resource values `campaign`, `adSet`, `ads`, `creative` and `creativeAsset` exactly as written \[confirm: resource/field naming — `adSet` / `ads` vs the `adset` / `ad` naming used by other MadConnect campaign connectors]. Create, get, list, update and delete are available for every applicable resource; activate and pause are available for campaign, ad set and ads only.

## IDs Each Action Needs

| Resource        | Create and list                                                    | Get, update, delete, activate or pause                       |
| --------------- | ------------------------------------------------------------------ | ------------------------------------------------------------ |
| `campaign`      | `accountId`                                                        | `campaignId`                                                 |
| `adSet`         | `accountId`; create also needs `campaignId`                        | `adSetId`                                                    |
| `ads`           | `accountId`; create also needs `adSetId` and `creative.creativeId` | `adId`                                                       |
| `creative`      | `accountId`                                                        | `creativeId`                                                 |
| `creativeAsset` | `accountId` and an asset branch selector                           | `assetId` for the video and story operations that support it |

Parent IDs must refer to accessible objects in the intended ad account. Meta makes the final decision on which fields and combinations are valid for a given operation — MadConnect's field mapper does not enforce every Meta business rule, so a well-formed request can still be refused by Meta itself.

## How to Send a Request

Send every request to:

```
POST <MadConnect Sync API address>/gateway/v1/sync/execute
```

Authenticate with your MadConnect token using your deployment's Sync API header configuration. Use a distinct `idempotencyKey` for each intended mutation — sending the same key again returns the same result rather than doing anything twice. The payload holds only the resource's fields; your credentials never belong in it.

Before calling Meta, MadConnect validates your payload against the schema for the selected resource and operation. This covers every supported create, get, list, update and delete action, plus activate and pause for campaign, ad set and ads. Invalid input returns `VALIDATION_ERROR` and is never sent on to Meta.

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "meta-campaign-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "name": "Summer Sale",
    "objective": "OUTCOME_TRAFFIC",
    "status": "PAUSED",
    "compliance": {
      "specialCategories": []
    }
  }
}
```

## Using This Connector from an AI Agent

Once agent access is set up on your MadConnect account \[confirm: link to MadConnect's agent-access page], Claude, ChatGPT and Gemini can run this connector's actions — create, get, list, update, activate, pause and delete — through your API (Sync) connection, without you writing any request JSON yourself.

For example, you could ask your agent:

* "Create a paused Meta traffic campaign with a US ad set and a link ad using this image."
* "Pause the Summer Sale ad set and show me its current budget."
* "List my active Meta campaigns and activate the one named Summer Sale 2026."

Keep in mind that every ad your agent creates starts **PAUSED**, and activation waits for Meta's own review to clear before the ad can actually start delivering.

## The Answer You Get Back

```json
{
  "runId": "<runId>",
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "create",
  "operationKey": "CAMPAIGN/CREATE",
  "correlationId": "<correlationId>",
  "pollUrl": "/v1/sync/runs/<runId>",
  "submittedAt": "<timestamp>",
  "executedAt": "<timestamp>",
  "durationMs": 440,
  "status": "SUCCESS",
  "result": {
    "campaignId": "120000000001"
  },
  "errors": null
}
```

| Part               | Meaning                                                                                                                                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `status`           | `SUCCESS` or `FAILED` — check this first                                                                                                                                                                           |
| `result`           | The object in MadConnect's standard field names. A create response may hold only the new ID (for example `result.campaignId`); use `get` to retrieve the item's other saved fields. `null` when the request failed |
| `errors`           | `null` on success; on failure, the list of reasons (see [Errors](meta-campaign-management.md#errors))                                                                                                              |
| `runId`, `pollUrl` | The ID of this request, and where to fetch its result again                                                                                                                                                        |

Send the header `rawResponse: true` to also get Meta's original response at the root as `platformResponse`. It's left out of ordinary successful responses.

## Long Requests

When the Sync gateway returns a `runId` with status `PENDING`, fetch the run with the endpoint below and keep checking until you get a terminal result. Uploads can take longer than ordinary object operations, and gateway wait limits depend on your deployment.

```
GET <MadConnect Sync API address>/gateway/v1/sync/runs/<runId>
```

## Lists, Page by Page

```json
{
  "accountId": "1234567890",
  "pageSize": 50
}
```

`pageSize` accepts 1 to 200 and defaults to 50. Read records from `result.campaigns`, `result.adSets`, `result.ads`, `result.creatives` or `result.creativeAssets`, as appropriate, and read `nextPageToken` and `hasMore` from `result`. Send `nextPageToken` as `payload.pageToken` to fetch the next page. Pagination controls only apply to `list`. Optional field selections use Meta's own documented field names, such as `id` and `name`, rather than the standard camelCase response field names.

## About customFields

Use the exact standard camelCase field names for everything that has one. `customFields` holds only the Meta settings MadConnect explicitly maps — it isn't an unrestricted pass-through. Unknown fields, conflicting values and read-only fields on a write are all rejected. For example, ad set targeting is configured under `customFields.targeting` in this connector.

## Data Dictionary

The tables below cover the primary fields for setup and website advertising. Optional fields depend on your Meta objective and object type. Dates should include a time zone, for example `2026-11-01T00:00:00+00:00` \[confirm: whether budget and bid amounts are passed to Meta in minor units (for example 2000 = $20.00), unlike this connector's Snapchat and TikTok siblings, which take normal currency amounts].

### Campaign Fields

`"resource": "campaign"`

| Field                                     | Meaning                                                                                                                                                                             |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `accountId` / `campaignId`                | Account routing ID, or an existing campaign's ID                                                                                                                                    |
| `name` / `objective` / `status`           | Name, Meta objective and delivery status. Send `status: "PAUSED"` explicitly during setup                                                                                           |
| `buyingType`                              | Meta's buying type                                                                                                                                                                  |
| `compliance.specialCategories`            | Meta's special ad categories; send `[]` when none apply                                                                                                                             |
| `compliance.specialCategoryCountries`     | Special ad category countries                                                                                                                                                       |
| `budget[].timeUnit` and `budget[].amount` | Daily budget: `timeUnit` must be `"daily"`; `amount` is an integer \[confirm: campaign daily budget shape — `budget[].timeUnit` + `amount` vs. the ad set's `budget[].dailyBudget`] |
| `budget[].lifeTime`                       | Lifetime budget. Don't combine with a daily budget                                                                                                                                  |
| `budget[].spendCap.amount`                | Spend cap                                                                                                                                                                           |
| `bid[].strategy` / `bid[].amount`         | Bid strategy and bid amount                                                                                                                                                         |
| `optimization.type`                       | Campaign optimization type                                                                                                                                                          |
| `startTime` / `endTime`                   | Read-only on the campaign in this connector — set delivery scheduling on the ad set instead                                                                                         |

Common objectives: `OUTCOME_AWARENESS`, `OUTCOME_TRAFFIC`, `OUTCOME_ENGAGEMENT`, `OUTCOME_LEADS`, `OUTCOME_APP_PROMOTION` and `OUTCOME_SALES`. Choose an objective together with ad set settings that Meta accepts for your account.

### Ad Set Fields

`"resource": "adSet"`

| Field                                                                | Meaning                                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `accountId` / `adSetId` / `campaignId`                               | Account ID, an existing ad set's ID, and its parent campaign's ID                |
| `name` / `status` / `destinationType`                                | Name, delivery status and destination type                                       |
| `startTime` / `endTime`                                              | Delivery schedule                                                                |
| `budget[].dailyBudget` / `budget[].lifeTime`                         | Daily or lifetime amount — choose the budget level that fits your campaign setup |
| `bid[].strategy` / `bid[].amount`                                    | Meta bidding strategy and amount                                                 |
| `billing.billingEvent` / `optimization.goal`                         | Billing event and optimization goal, such as `IMPRESSIONS` and `LINK_CLICKS`     |
| `customFields.targeting.geoLocations.countries`                      | Country code list, such as `["US"]`                                              |
| `customFields.targeting.minAge` / `maxAge`                           | Age range                                                                        |
| `customFields.targeting.publisherPlatforms`                          | Publisher placement list                                                         |
| `customFields.targeting.fbPositions` / `devicePlatforms` / `genders` | Additional targeting controls                                                    |
| `customFields.promotedObject`                                        | Pixel, custom event, application, store URL, Page or product set references      |
| `schedules` / `attribution` / `frequency`                            | Structured scheduling, attribution and frequency settings                        |

### Ad Fields

`"resource": "ads"`

| Field                        | Meaning                                                         |
| ---------------------------- | --------------------------------------------------------------- |
| `accountId` / `adId`         | Account ID, or an existing ad's ID                              |
| `adSetId`                    | Parent ad set ID                                                |
| `name` / `status`            | Ad name and delivery status                                     |
| `creative.creativeId`        | The ID returned by a creative, or story creative, creation call |
| `customFields.trackingSpecs` | Meta tracking specifications                                    |
| `adlabels` / `bid`           | Ad labels and bid fields                                        |

### Creative Fields

`"resource": "creative"`

The creative resource maps fields such as `identity.actorId`, `identity.socialAccountId`, `copy.primaryText`, `copy.headline`, `destination.linkUrl`, `callToAction.type`, `media.image.assetId`, `media.video.assetId` and `tracking.urlParameters` to Meta's equivalents. These fields do not, on their own, build a full Meta story-style object — for a new Page story with a link and image, use the `creativeAsset` story branch below instead.

For an ad built from an existing Facebook post, the creative mapper accepts `platform: [{"name": "FACEBOOK", "assetId": "<pageId_postId>"}]`. A small set of fields (the Instagram permalink, a platform's effective asset ID, and an internal DCO extension flag) are read-only and only ever come back in responses. Updates are limited to whatever Meta allows for the underlying creative.

### Creative Asset Fields

`"resource": "creativeAsset"`

| Branch         | Inputs and behavior                                                                                                                             |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Image upload   | `asset.image.sourceUrl` and optional `asset.name`. Public HTTP(S) image download, up to 30 MiB. Create only. Returns an image hash as `assetId` |
| Video upload   | `asset.video.sourceUrl` or the other documented video upload fields                                                                             |
| Story creative | `creativeAsset.type` selects `IMAGE`, `VIDEO`, `LINK`, `CAROUSEL`, `TEXT` or `POST`                                                             |
| Story identity | `creativeAsset.identity.pageId`; optional `instagramActorId`                                                                                    |
| LINK story     | `creativeAsset.link.url`, `message`, `headline` and `description`; `creativeAsset.media.assetId` supplies the image hash                        |
| POST reference | `creativeAsset.type: "POST"` with `post.postId`. Don't also define new media                                                                    |

Supply `asset` or `creativeAsset`, never both \[confirm: creativeAsset operations differing for image vs. video vs. story — which get/list/update/delete combinations each branch actually supports]. Story creation returns a Meta ad creative ID under `result.assetId` — use that ID as `creative.creativeId` when creating an ad. Image hashes are only valid in media fields, never as an object ID. Standalone `asset.image` supports create only; image get, list, update and delete are not available through this branch. Story collection and platform-extension inputs are rejected because no unambiguous mapping is defined for them.

## Examples

### 1. Upload an Image

```json
{
  "connectionId": "<connectionId>",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "summer-image-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "asset": {
      "name": "Summer banner",
      "image": {
        "sourceUrl": "https://cdn.example.com/summer.png"
      }
    }
  }
}
```

Save `result.assetId` as your image's hash. The URL must be publicly accessible — private network addresses, and redirects to them, are rejected.

### 2. Create a Website Story Creative

```json
{
  "connectionId": "<connectionId>",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "summer-story-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "creativeAsset": {
      "type": "LINK",
      "name": "Summer Website",
      "identity": {
        "pageId": "1234567891"
      },
      "media": {
        "assetId": "<image hash from step 1>"
      },
      "link": {
        "url": "https://www.example.com/summer",
        "message": "Explore our summer collection",
        "headline": "Shop the summer sale"
      }
    }
  }
}
```

Save this response's `result.assetId` as your ad creative ID — it's different from the image hash returned in step 1.

### 3. Create a Campaign

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "summer-campaign-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "name": "Summer Sale 2026",
    "status": "PAUSED",
    "objective": "OUTCOME_TRAFFIC",
    "buyingType": "AUCTION",
    "compliance": {
      "specialCategories": []
    }
  }
}
```

### 4. Create an Ad Set

```json
{
  "connectionId": "<connectionId>",
  "resource": "adSet",
  "operation": "create",
  "idempotencyKey": "summer-adset-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "campaignId": "<campaignId from step 3>",
    "name": "US Website Traffic",
    "status": "PAUSED",
    "budget": [
      { "dailyBudget": 2000 }
    ],
    "bid": [
      { "strategy": "LOWEST_COST_WITHOUT_CAP" }
    ],
    "billing": { "billingEvent": "IMPRESSIONS" },
    "optimization": { "goal": "LINK_CLICKS" },
    "destinationType": "WEBSITE",
    "customFields": {
      "targeting": {
        "geoLocations": { "countries": ["US"] },
        "minAge": 18,
        "maxAge": 65
      }
    }
  }
}
```

This example uses an ad set budget, since no campaign budget was set in step 3. The value `2000` is passed directly to Meta \[confirm: whether this is in minor units, i.e. $20.00, or a normal $2,000 daily budget] — use the amount appropriate for your currency and budget.

### 5. Create an Ad

```json
{
  "connectionId": "<connectionId>",
  "resource": "ads",
  "operation": "create",
  "idempotencyKey": "summer-ad-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "adSetId": "<adSetId from step 4>",
    "name": "Summer Ad 1",
    "status": "PAUSED",
    "creative": {
      "creativeId": "<story assetId from step 2>"
    }
  }
}
```

For ads, create always sets status to `PAUSED`; if status is left out, MadConnect supplies `PAUSED` automatically \[confirm: whether requesting `status: "ACTIVE"` on an ad create fails validation outright here, rather than being silently downgraded to `PAUSED` as it is for campaigns and ad sets]. Use activate after creation.

### 6. Activate the Campaign

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "activate",
  "idempotencyKey": "summer-campaign-activate-001",
  "waitForResult": true,
  "payload": {
    "campaignId": "<campaignId from step 3>"
  }
}
```

Activate the ad set with resource `adSet` and `payload.adSetId`, then the ad with resource `ads` and `payload.adId`, as separate requests with their own idempotency keys. Campaign and ad set activation sets status to `ACTIVE`; pause sets it back to `PAUSED`. Ad activation waits for Meta's review to clear before the ad is actually set `ACTIVE` — a rejected ad returns a failure without activating.

### 7. Change an Ad Set Budget

```json
{
  "connectionId": "<connectionId>",
  "resource": "adSet",
  "operation": "update",
  "idempotencyKey": "summer-adset-budget-001",
  "waitForResult": true,
  "payload": {
    "adSetId": "<adSetId>",
    "budget": [
      { "dailyBudget": 3000 }
    ]
  }
}
```

### 8. List Campaigns

```json
{
  "connectionId": "<connectionId>",
  "resource": "campaign",
  "operation": "list",
  "idempotencyKey": "summer-campaign-list-001",
  "waitForResult": true,
  "payload": {
    "accountId": "1234567890",
    "pageSize": 50
  }
}
```

## Errors

A failure returns status `FAILED`, `result: null` and an `errors` array. Request validation failures use `VALIDATION_ERROR` and occur before any Meta call. Platform refusals include Meta's raw reply at the root as `platformResponse`. Each error entry carries a standardized code, message, category, retryability flag and details.

```json
{
  "status": "FAILED",
  "result": null,
  "platformResponse": {
    "error": { "code": 100, "message": "<Meta error message>" }
  },
  "errors": [
    {
      "errorCode": "API_001",
      "message": "API request failed",
      "category": "DESTINATION_ERROR",
      "isRetryable": false,
      "details": { "errorMessage": "<readable reason>" },
      "subErrors": [
        { "clientCode": "100", "clientMessage": "<Meta error message>" }
      ]
    }
  ]
}
```

| Problem                         | What to check                                                                            |
| ------------------------------- | ---------------------------------------------------------------------------------------- |
| Unknown or read-only field      | Use the documented camelCase contract and remove read-only values from writes            |
| Invalid ID or missing access    | Use the correct numeric object ID and a token with access to that account and asset      |
| Invalid budget                  | Use integer values in Meta's native units and the budget field for the selected resource |
| Targeting rejected              | Check countries, age fields, objective and account restrictions                          |
| Image download failure          | Use a public image URL, keep the image below the size limit, and check redirects         |
| Image hash used as an object ID | Use the hash only in media fields; use the story creative ID on the ad                   |
| Invalid response                | MadConnect reports an invalid-response error for malformed response data                 |
| Token rejected                  | Replace or renew the destination access token and verify access before retrying          |

## Additional Considerations

* Create campaigns and ad sets in `PAUSED` status while you set them up.
* Ads are always created `PAUSED`; an `ACTIVE` create status is rejected.
* Inspect your objects before activation. Ad activation waits for Meta's asynchronous review to clear before setting `ACTIVE`. A successful API mutation confirms the operation went through, not that an ad is actually delivering — check effective delivery state in Ads Manager.
* Use exact field casing: `adSetId`, `creativeId`, `assetId` and `lifeTime`. Campaign daily budgets use `timeUnit` and `amount`; ad set daily budgets use `dailyBudget`. Campaign `startTime` and `endTime` are read-only in this connector.
* Choose a budget level compatible with your campaign setup, and don't send a daily and a lifetime campaign budget together.
* Parent changes, creative edits and deletions remain subject to Meta's own platform restrictions; use pause when you intend a temporary stop rather than a permanent change.
* Image upload, video upload and story creation each produce a different kind of reference. Save each result under a distinct name in your integration.
* This connector doesn't create Pages, ad accounts, pixels, applications, audiences or catalogs — provision those separately in Meta and use their IDs where this connector supports them.

For platform field requirements, see the official [Meta Marketing API documentation](https://developers.facebook.com/docs/marketing-apis/).

---
tags:
  - agentic-enabled
  - campaign-creation-trafficking
---

# Google CM360 - Campaign Management

{% hint style="info" %}
**Agentic Enabled** — run this connector from AI agents in Claude, ChatGPT and Gemini, or directly through the MadConnect Sync API.
{% endhint %}

MadConnect connects to the Campaign Manager 360 API, letting you create and manage CM360 trafficking — campaigns, placements, ads, creatives and creative files (images, HTML5 zips, videos and audio) — by sending simple requests in MadConnect's standard format. MadConnect turns each request into the right CM360 call and gives you back a clear answer.

## Connector Overview

| Field             | Description                                                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Connector Type    | Destination                                                                                                                                            |
| Data Type         | Campaign management (ad serving / trafficking)                                                                                                         |
| Connection Mode   | Synchronous                                                                                                                                            |
| Description       | Create, read, update, activate, pause and archive CM360 campaigns, placements, ads and creatives, and upload creative files                            |
| Primary Use Case  | Trafficking CM360 campaigns from your own tools, using one standard format for all ad platforms                                                        |
| Supported Actions | Create, Get, List, Update, Activate, Pause, Delete (archive) (see [Supported Actions](cm360-campaign-management.md#supported-actions) for each object) |
| How You Use It    | Real-time requests through the MadConnect Sync API                                                                                                     |
| API Version       | Campaign Manager 360 API v5                                                                                                                            |

## Prerequisites

### Authentication

This connector uses OAuth. You sign in with your Google account through MadConnect and approve access to Campaign Manager 360 — no manual key entry is needed.

If your team has been given Google OAuth details directly, you can tick **Allow me to enter the tokens manually** and paste the client ID, client secret and refresh token instead. They must come from a Google OAuth app approved with the `https://www.googleapis.com/auth/dfatrafficking` scope — otherwise CM360 refuses the requests.

### Access Requirements

* A Google account with a **CM360 user profile** in your CM360 network
* A user role on that profile that allows creating and editing campaigns, placements, ads and creatives (without it CM360 answers error 1005)
* Access to the target **advertiser**
* At least one **site** set up in CM360 (placements run on a site) and a **landing page** on the advertiser
* Your MadConnect API access (the Sync API address and your MadConnect token)

### Know These Before Configuring

| You need        | What it is                                               | When you need it             |
| --------------- | -------------------------------------------------------- | ---------------------------- |
| User profile ID | Your CM360 user profile. CM360 needs it in every request | Always (`payload.profileId`) |
| Advertiser ID   | The CM360 advertiser your campaigns belong to            | Always (`payload.accountId`) |
| Landing page ID | A landing page of the advertiser                         | To create campaigns          |
| Site ID         | The site (or directory site) a placement runs on         | To create placements         |
| Connection ID   | Your MadConnect connection to CM360                      | Sent with every request      |

## Steps to Find Your CM360 IDs

1. Sign in at [campaignmanager.google.com](https://campaignmanager.google.com)
2. **User profile ID:** go to **Admin** → **User profiles** and find your user. The ID is in the **ID** column. (Developers can also get it from CM360's `userProfiles.list`.)
3. **Advertiser ID:** go to **Advertisers**. The ID is shown next to the advertiser name.
4. **Landing page ID:** open the advertiser → **Landing pages**. The ID is shown next to each landing page. Create one here first if the advertiser has none.
5. **Site ID:** go to **Sites** (or open a campaign → **Sites**). The ID is shown next to the site name.

Keep these ready before you start sending requests.

## Setting Up the Connector in MadConnect

**Connect Your Google Account**

* Go to **Connections** → **My Connectors** → **Google Campaign Manager 360**
* Open the **Configuration** tab
* Under **Connect to Google Account**, click the button and sign in with the Google account that has your CM360 user profile, then approve access
* When it's done, the button shows **Connected - Click to Reconnect**
* Click **Save**

If your Google login ever expires, come back here and click **Connected - Click to Reconnect**.

**Create the Connection**

1. Go to **Connections** → **Create Connection**
2. **Select Source:** choose **API (Sync)**. No source configuration is needed. Click **Next**
3. **Select Destination:** choose **Google Campaign Manager 360**
   * Under **Destination Credentials**, pick your saved configuration (for example **My Configuration**)
   * No destination configuration is needed
   * Click **Next**
4. **Review:** enter a clear **Connection Name** (for example `sync_api_to_cm360_campaign`), check the source and destination, then click **Save Connection**

**Note the Connection ID**

* Open **My Connections** and copy the ID of your new connection. You send it as `connectionId` in every request.

**Start Sending Requests**

* Send requests to the MadConnect Sync API (see [How to Send a Request](cm360-campaign-management.md#how-to-send-a-request))
* Placements and ads are always created **PAUSED** (even if you send `ACTIVE`), so nothing serves until you **activate** them

## How CM360 Ads Are Organised

```
Advertiser
 └── Campaign        your flight dates and landing page
      └── Placement  where the ad runs (site, size, cost)   = "Ad set" in MadConnect
           └── Ad    which creatives run on the placement, when, and for whom

Creative             what people see: image, HTML5, video, audio or a third-party tag
                     (linked to a campaign so its ads can use it)
Creative asset       the files a creative uses (image, HTML5 zip, video, audio)
```

**Build in this order:**

1. **Campaign** — you get a `campaignId`. It comes first because every creative must be linked to a campaign
2. **Creative assets** — upload each file, one per request (you get an `assetId` and `asset.name`)
3. **Creative** — the ad's look, using the uploaded files and the `campaignId` (you get a `creativeId`). MadConnect creates the creative and then links it to the campaign, so the campaign's ads can use it
4. **Placement** — inside the campaign (you get an `adSetId`). Created paused
5. **Ad** — on the placement, using the `creativeId` (you get an `adId`). Created paused
6. **Turn it on** — **activate** the placement and the ad. The ad needs at least one active creative

Each step gives you an ID that you use in the next step. A creative can be used in many ads of its campaign. Campaigns have no on/off: a campaign is active until you archive it.

## Supported Actions

| Action           | Campaign      | Placement (adset) | Ad | Creative | Creative Asset |
| ---------------- | ------------- | ----------------- | -- | -------- | -------------- |
| create           | ✅             | ✅                 | ✅  | ✅        | ✅              |
| get              | ✅             | ✅                 | ✅  | ✅        | ❌              |
| list             | ✅             | ✅                 | ✅  | ✅        | ❌              |
| update           | ✅             | ✅                 | ✅  | ✅        | ❌              |
| activate / pause | ❌ (no on/off) | ✅                 | ✅  | ✅        | ❌              |
| delete (archive) | ✅             | ✅                 | ✅  | ✅        | ❌              |

* **pause** stops something; you can turn it on again with **activate**
* **delete** archives it: CM360 has no real delete. Archived items stay in CM360 and are hidden from normal lists
* **update** changes only the fields you send — but not the status: use **activate**, **pause** or **delete** for that
* CM360 campaigns have no on/off switch. They are `ACTIVE` until you archive them

### What Delete (Archive) Does

| You archive    | What happens                                                           | Before you can archive                                                                                                       |
| -------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Campaign       | Only the campaign is archived                                          | Archive or pause its ads first, including CM360's own default ads: CM360 refuses a campaign that still has active ads (7029) |
| Placement      | Only the placement is archived. Its ads are **not** paused or archived | —                                                                                                                            |
| Ad             | The ad is turned off and archived                                      | —                                                                                                                            |
| Creative       | The creative is turned off and archived                                | —                                                                                                                            |
| Creative asset | Cannot be archived or deleted                                          | CM360 has no call to change or delete an uploaded file. Google's docs do not say if or when an unused file is removed        |

Archive bottom-up: ads first, then placements, then the campaign. An archived placement cannot be changed or archived again (11136).

### IDs Each Action Needs

Every request also needs `profileId`.

| Action           | Campaign     | Placement                                 | Ad                                     | Creative                   | Creative Asset |
| ---------------- | ------------ | ----------------------------------------- | -------------------------------------- | -------------------------- | -------------- |
| create           | `accountId`  | `campaignId`                              | `accountId` + `campaignId` + `adSetId` | `accountId` + `campaignId` | `accountId`    |
| get              | `campaignId` | `adSetId`                                 | `adId`                                 | `creativeId`               | —              |
| list             | `accountId`  | — (`campaignId` or `accountId` to narrow) | `accountId`                            | `accountId`                | —              |
| update           | `campaignId` | `adSetId`                                 | `adId`                                 | `creativeId`               | —              |
| activate / pause | —            | `adSetId`                                 | `adId`                                 | `creativeId`               | —              |
| delete           | `campaignId` | `adSetId`                                 | `adId`                                 | `creativeId`               | —              |

## How to Send a Request

Send every request to:

```
POST <MadConnect Sync API address>/gateway/v1/sync/execute
```

with your MadConnect token in the headers. Add the header `rawResponse: true` if you also want CM360's original answer back (see below). The body always looks like this:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "q4-campaign-001",
  "waitForResult": true,
  "payload": { "...": "the details" }
}
```

| Field            | What to put                                                                                                                                 | Required    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `connectionId`   | Your connection ID                                                                                                                          | Yes         |
| `resource`       | `campaign`, `adset` (placement), `ad`, `creative` or `creativeAsset`                                                                        | Yes         |
| `operation`      | `create`, `get`, `list`, `update`, `activate`, `pause` or `delete`                                                                          | Yes         |
| `idempotencyKey` | A new unique name for each request (letters, numbers, `- _ . :`). Sending the same key again returns the same result and does nothing twice | Yes         |
| `waitForResult`  | `true` = wait for the answer, `false` = get the answer later                                                                                | Recommended |
| `correlationId`  | Your own tracking ID                                                                                                                        | No          |
| `payload`        | The details of what you want (see the field tables below)                                                                                   | Yes         |

Note: the placement resource is `adset`, and the ad resource is `ad`.

### The Answer You Get Back

```json
{
  "runId": "7c1e0001-5a2b-5c3d-8e4f-000000000001",
  "status": "SUCCESS",
  "result": { "campaignId": "34567890", "name": "ACME_Q4_Display_US", "status": "ACTIVE" },
  "platformResponse": { "...": "CM360's answer, unchanged (only with the rawResponse: true header, or when CM360 refused)" },
  "errors": null
}
```

| Part               | Meaning                                                                                                                                                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status`           | `SUCCESS` or `FAILED` — check this first                                                                                                                                                                                                    |
| `result`           | The object in MadConnect's standard field names, including its ID (`campaignId`, `adSetId`, `adId`, `creativeId`, or `assetId` for an upload). `null` when the request failed                                                               |
| `platformResponse` | CM360's own answer, exactly as it came. **Always included when CM360 refused the request.** On success, only when the request sends the header `rawResponse: true`. Never included when MadConnect stopped the request before calling CM360 |
| `errors`           | `null` on success; when the request failed, the list of reasons (see [Errors](cm360-campaign-management.md#errors))                                                                                                                         |
| `runId`, `pollUrl` | The ID of this request, and where to fetch the result again                                                                                                                                                                                 |

* Campaign and placement dates come back as dates only (`2027-01-31`)
* CM360 details that have no standard name come back under `customFields`, with CM360's own names (for example `createInfo`, `lastModifiedInfo`)
* After a creative create, the answer shows what you sent plus `creativeId` and `campaignId`. Use **get** to see the full creative

#### Fields Only in the Answer

Most fields come back under the same name you send them with. These are only ever in the answer:

| Resource       | Field                                          | CM360 field            | Meaning                                                                                        |
| -------------- | ---------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------- |
| Campaign       | `status`                                       | `archived`             | `ACTIVE` or `ARCHIVED`                                                                         |
| Creative asset | `assetId`                                      | `id`                   | The uploaded file's ID. Send it in the creative as `assetId`                                   |
| Creative asset | `asset.name`                                   | `assetIdentifier.name` | The file name CM360 kept (it may rename the file). Send it in the creative as `assetName`      |
| Creative asset | `asset.type`                                   | `assetIdentifier.type` | The file type (`HTML_IMAGE`, `HTML`, `VIDEO`, `AUDIO`). Send it in the creative as `assetType` |
| Creative asset | `customFields.clickTags[]`                     | `clickTags`            | For an HTML5 zip: the click tags CM360 found in the zip                                        |
| Any            | `customFields.createInfo` / `lastModifiedInfo` | same                   | When the item was made and last changed                                                        |

### OpenAPI Specification

Every request and every reply is also described in an OpenAPI 3.1 file (`cm360_campaign_universal_openapi_spec.yaml`). `resource` and `operation` choose the action, and the file explains each field: what it means in CM360, its allowed values, its limits and its "required only if…" rules. Each rule says who checks it. Rules checked by MadConnect are checked before anything is sent to CM360 (for example, the end date cannot be before the start date); when one does not match, `details.errorMessage` says what to fix in plain words. All other rules are checked by CM360, and CM360's own error message is returned in `details.errorMessage` (for example `7024: Campaign should have at least one landing page.`). You can also check a request against the file yourself before sending it.

### Long Requests

With `"waitForResult": true`, MadConnect waits up to about 25 seconds. If it takes longer (for example a large video upload), or if you sent `false`, you get:

```json
{ "runId": "de686eda-cc07-4e25-9fc5-fea9182b2d87", "status": "PENDING" }
```

Ask for the result with:

```
GET <MadConnect Sync API address>/gateway/v1/sync/runs/de686eda-cc07-4e25-9fc5-fea9182b2d87
```

`PENDING` or `RUNNING` — ask again in a few seconds. `SUCCESS` or `FAILED` — done. `TIMEOUT` — it took too long; try again.

### Lists, Page by Page

Send `pageSize`. It goes to CM360 as is: CM360 allows up to 1000. If you leave it out, CM360 sends up to 1000 records per page:

```json
"payload": { "profileId": "11223344", "accountId": "8765432", "pageSize": 50 }
```

The answer holds the records plus `nextPageToken` and `hasMore`. For the next page, send the same request with `"pageToken": "<nextPageToken>"`. Stop when `hasMore` is `false`. If a page token is old or not valid, CM360 answers with an internal error — start the list again without `pageToken`.

To list less:

* **Placements:** `campaignId` (only that campaign), `status` (`ACTIVE`, `PAUSED`, `ARCHIVED`), `costType`
* **Ads:** `campaignId`, `adSetId` (only that placement), `creativeIds[]`, `status`
* **Creatives:** `campaignId` (only creatives linked to it), `format.adType`, `status`
* **Campaigns:** `status` (`ACTIVE` or `ARCHIVED`)

More CM360 filters (for example `searchString`, `ids`, `sortField`, `sortOrder`) go under `customFields.filtering`.

### About customFields

Most settings have a standard MadConnect name (like `payload.name` or `payload.frequency[].max`). CM360-only settings go under `payload.customFields`, with **CM360's own name and shape** — for example CM360's `tagFormats` becomes `customFields.tagFormats`. MadConnect sends them as they are. An unknown name is refused with a clear message.

## Data Dictionary

Every request sends `payload.profileId` (your CM360 user profile ID). Campaign and placement dates use the format `2027-01-31` (a date with a time is also accepted; only the date part is kept, as written). Ad times use the format `2027-01-01T00:00:00Z`. Values with a fixed list (like `costType`) take CM360's own value, sent as given.

### Campaign Fields

`"resource": "campaign"`

| Standard Field                                           | CM360 Field                 | Meaning and Values                                                                                                                    | Required                |
| -------------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| `payload.profileId`                                      | user profile in the URL     | Your CM360 user profile ID                                                                                                            | Yes                     |
| `payload.accountId`                                      | `advertiserId`              | The advertiser that owns the campaign                                                                                                 | Yes (create, list)      |
| `payload.campaignId`                                     | `id`                        | Which campaign                                                                                                                        | For get, update, delete |
| `payload.name`                                           | `name`                      | Less than 512 characters, unique within the advertiser                                                                                | Yes                     |
| `payload.startTime`                                      | `startDate`                 | First day of the campaign (date only)                                                                                                 | Yes                     |
| `payload.endTime`                                        | `endDate`                   | Last day (date only). On or after the start                                                                                           | Yes                     |
| `payload.externalId`                                     | `externalId`                | Your own ID for the campaign (for example from your planning system). Kept as sent                                                    | No                      |
| `payload.comment`                                        | `comment`                   | A note on the campaign. Less than 256 characters                                                                                      | No                      |
| `payload.status`                                         | `archived`                  | Only in answers and list filters: `ACTIVE` or `ARCHIVED`. Not sent on create or update                                                | No                      |
| `payload.customFields.defaultLandingPageId`              | `defaultLandingPageId`      | An existing landing page of the advertiser. CM360 needs it on create (7024)                                                           | Yes (create)            |
| `payload.customFields.euPoliticalAdsDeclaration`         | `euPoliticalAdsDeclaration` | `CONTAINS_EU_POLITICAL_ADS` or `DOES_NOT_CONTAIN_EU_POLITICAL_ADS`. CM360 needs it on create (7077)                                   | Yes (create)            |
| `payload.customFields.eventTagOverrides[]`               | same                        | Turn an advertiser event tag on or off for this campaign: `[{"id": "7654321", "enabled": false}]`. Only impression event tags (21523) | No                      |
| `payload.customFields.audienceSegmentGroups[]`           | `audienceSegmentGroups`     | Audience segment groups; each group needs 2 to 100 segments (7041)                                                                    | No                      |
| `payload.customFields.creativeOptimizationConfiguration` | same                        | How creatives are optimised. Every configuration name in the campaign must be different (7056)                                        | No                      |
| `payload.customFields.adBlockingConfiguration`           | same                        | Ad blocking. Works only when the campaign has ad blocking settings in CM360 Verification (7065)                                       | No                      |
| `payload.customFields.measurementPartnerLink`            | same                        | Measurement partner. Works only when a partner is linked to the advertiser first (7014)                                               | No                      |

**Can be updated:** name, dates, external ID, comment and the CM360-only settings above. Campaigns have no activate or pause.

### Placement Fields

`"resource": "adset"`. A CM360 placement is where the ad runs: one site, one main size and a cost.

| Standard Field                                            | CM360 Field                             | Meaning and Values                                                                                                                                                                                                                      | Required                                 |
| --------------------------------------------------------- | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `payload.profileId`                                       | user profile in the URL                 | Your CM360 user profile ID                                                                                                                                                                                                              | Yes                                      |
| `payload.campaignId`                                      | `campaignId`                            | The campaign it belongs to                                                                                                                                                                                                              | Yes (create)                             |
| `payload.adSetId`                                         | `id`                                    | Which placement                                                                                                                                                                                                                         | For get, update, activate, pause, delete |
| `payload.accountId`                                       | `advertiserId`                          | The advertiser. Can be left out: CM360 takes it from the campaign                                                                                                                                                                       | No                                       |
| `payload.name`                                            | `name`                                  | 512 characters or less                                                                                                                                                                                                                  | Yes                                      |
| `payload.status`                                          | `activeStatus`                          | `ACTIVE` or `PAUSED`. On create it is always `PAUSED`, even if you send `ACTIVE`; use **activate** / **pause** to change it                                                                                                             | No                                       |
| `payload.startTime` / `payload.endTime`                   | `pricingSchedule.startDate` / `endDate` | Placement dates (date only). Must be inside the campaign dates (11025)                                                                                                                                                                  | Yes                                      |
| `payload.costType`                                        | `pricingSchedule.pricingType`           | `PRICING_TYPE_CPM`, `PRICING_TYPE_CPC`, `PRICING_TYPE_CPA`, `PRICING_TYPE_FLAT_RATE_IMPRESSIONS`, `PRICING_TYPE_FLAT_RATE_CLICKS`, `PRICING_TYPE_CPM_ACTIVEVIEW`                                                                        | Yes                                      |
| `payload.creativeSizes[].width` / `height`                | `size` / `additionalSizes`              | Size in pixels. The first item is the main size, the others are extra sizes. MadConnect finds CM360's size ID for you                                                                                                                   | Yes (at least one)                       |
| `payload.externalId`                                      | `externalId`                            | Your own ID for the placement. Kept as sent                                                                                                                                                                                             | No                                       |
| `payload.comment`                                         | `comment`                               | A note on the placement                                                                                                                                                                                                                 | No                                       |
| `payload.customFields.siteId`                             | `siteId`                                | The site the placement runs on. Cannot change later                                                                                                                                                                                     | Yes: `siteId` **or** `directorySiteId`   |
| `payload.customFields.directorySiteId`                    | `directorySiteId`                       | A directory site instead of a site. Cannot change later                                                                                                                                                                                 |                                          |
| `payload.customFields.placementGroupId`                   | same                                    | Link the placement to an existing placement group (made in CM360) of the same campaign and site. Both must have the same status, active or paused (11068). To delete (archive) a placement in a group, archive the group in CM360 first | No                                       |
| `payload.customFields.primary`                            | same                                    | Roadblock groups only: `true` makes this the group's primary placement. Works only while the group has no primary (11067); a primary cannot be set back to `false` (11069)                                                              | No                                       |
| `payload.customFields.compatibility`                      | `compatibility`                         | `DISPLAY`, `DISPLAY_INTERSTITIAL`, `IN_STREAM_VIDEO`, `IN_STREAM_AUDIO`                                                                                                                                                                 | Yes                                      |
| `payload.customFields.paymentSource`                      | `paymentSource`                         | `PLACEMENT_AGENCY_PAID` or `PLACEMENT_PUBLISHER_PAID`. Cannot change later                                                                                                                                                              | Yes                                      |
| `payload.customFields.tagFormats[]`                       | `tagFormats`                            | Ad tag formats, e.g. `PLACEMENT_TAG_STANDARD`, `PLACEMENT_TAG_JAVASCRIPT`, `PLACEMENT_TAG_IFRAME_JAVASCRIPT`                                                                                                                            | Yes                                      |
| `payload.customFields.pricingSchedule.pricingPeriods[]`   | `pricingSchedule.pricingPeriods`        | Flights with their own dates and cost. `rateOrCostNanos` is the price × 1,000,000,000 (5.00 = 5000000000). Must be inside the placement dates (11079)                                                                                   | No                                       |
| `payload.customFields.videoSettings`                      | `videoSettings`                         | Video settings. Sending them makes the placement an in-stream video placement                                                                                                                                                           | No                                       |
| `payload.customFields.lookbackConfiguration`              | same                                    | Conversion lookback. CM360 may refuse a post-impression window above 14 days (1055)                                                                                                                                                     | No                                       |
| `payload.customFields.allowOnYoutube` / `youtubeSettings` | same                                    | YouTube serving. Needs YouTube permission on the CM360 account (11146 / 11142)                                                                                                                                                          | No                                       |
| `payload.customFields.adBlockingOptOut`                   | same                                    | Works only when ad blocking is on for the campaign or site (11129)                                                                                                                                                                      | No                                       |
| `payload.customFields.conversionDomainOverride`           | same                                    | Send `conversionDomainValue` as a full URL starting with `http://` or `https://` (11139). CM360 gives it an ID                                                                                                                          | No                                       |

**Can be updated:** name, dates, cost type, sizes, external ID, comment, compatibility, tag formats and most CM360-only settings. **Fixed after create:** site, directory site, payment source.

**Changing the dates:** CM360 makes one pricing period over the placement dates when you create it. When you change `startTime` / `endTime`, MadConnect moves that period with the dates (this makes one extra read of the placement). Pricing periods you set yourself must fit the new dates, or send new ones.

### Ad Fields

`"resource": "ad"`. In CM360 the targeting, schedule and frequency cap live on the ad.

| Standard Field                                          | CM360 Field                                         | Meaning and Values                                                                                                                                 | Required                                 |
| ------------------------------------------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `payload.profileId`                                     | user profile in the URL                             | Your CM360 user profile ID                                                                                                                         | Yes                                      |
| `payload.accountId`                                     | `advertiserId`                                      | The advertiser                                                                                                                                     | Yes (create, list)                       |
| `payload.campaignId`                                    | `campaignId`                                        | The campaign it belongs to                                                                                                                         | Yes (create)                             |
| `payload.adId`                                          | `id`                                                | Which ad                                                                                                                                           | For get, update, activate, pause, delete |
| `payload.adSetId`                                       | `placementAssignments[].placementId`                | The placement the ad runs on (one per ad)                                                                                                          | Yes (create)                             |
| `payload.name`                                          | `name`                                              | Less than 256 characters                                                                                                                           | Yes                                      |
| `payload.status`                                        | `active` + `archived`                               | `ACTIVE` or `PAUSED`. On create it is always `PAUSED`, even if you send `ACTIVE`; use **activate** / **pause**                                     | No                                       |
| `payload.startTime` / `payload.endTime`                 | `startTime` / `endTime`                             | When the ad serves. The start cannot be in the past (12029)                                                                                        | Yes                                      |
| `payload.creativeIds[]`                                 | `creativeRotation.creativeAssignments[].creativeId` | The creatives the ad rotates. Each one must be linked to the ad's campaign (12043). The ad can be activated only with at least one active creative | Recommended                              |
| `payload.destination.linkUrl`                           | `clickThroughUrl` of each creative                  | Where people go when they click. Used for every creative of the ad. CM360 needs a click URL on standard ads (12017 without it)                     | Yes (standard ads)                       |
| `payload.comment`                                       | `comments`                                          | A note on the ad                                                                                                                                   | No                                       |
| `payload.customFields.type`                             | `type`                                              | `AD_SERVING_STANDARD_AD`, `AD_SERVING_CLICK_TRACKER`, `AD_SERVING_TRACKING`, `AD_SERVING_BRAND_SAFE_AD`                                            | Yes                                      |
| `payload.customFields.priority`                         | `deliverySchedule.priority`                         | 1 to 16 (1 = served first). 8 is sent as `AD_PRIORITY_08`                                                                                          | Yes (standard ads, 12054)                |
| `payload.customFields.deliverySchedule.impressionRatio` | same                                                | How often the ad serves next to others on the placement                                                                                            | Yes (standard ads)                       |
| `payload.customFields.creativeRotation`                 | same                                                | Rotation (e.g. `CREATIVE_ROTATION_TYPE_RANDOM`) and per-creative settings in `creativeAssignments[]`, in the same order as `creativeIds`           | No                                       |
| `payload.customFields.dynamicClickTracker`              | same                                                | For click trackers only. Cannot change later                                                                                                       | With `AD_SERVING_CLICK_TRACKER`          |
| `payload.customFields.targetingTemplateId`              | same                                                | Use a saved targeting template instead of your own targeting                                                                                       | No                                       |
| `payload.customFields.eventTagOverrides[]`              | same                                                | Turn an advertiser event tag on or off for this ad: `[{"id": "7654321", "enabled": true}]`. Only impression event tags (21523)                     | No                                       |

**Frequency cap** — the most times one person sees the ad, under `payload.frequency[]`. Send exactly one item:

| Standard Field              | CM360 Field                                 | Meaning                                             | Example |
| --------------------------- | ------------------------------------------- | --------------------------------------------------- | ------- |
| `frequency[].max`           | `deliverySchedule.frequencyCap.impressions` | Most times, 1 to 15                                 | `3`     |
| `frequency[].timeUnit`      | `deliverySchedule.frequencyCap.duration`    | `MINUTES`, `HOURS`, `DAYS` or `WEEKS`               | `DAYS`  |
| `frequency[].timeUnitCount` | `deliverySchedule.frequencyCap.duration`    | How many units. The whole window is at most 90 days | `1`     |

**Targeting** — who sees the ad, under `payload.targeting`:

| Standard Field                                | CM360 Field                                   | Values and Example                                                                                                   |
| --------------------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `targeting.geo.include.countries[]`           | `geoTargeting.countries`                      | 2-letter codes: `["US", "CA"]`                                                                                       |
| `targeting.geo.exclude.countries[]`           | `geoTargeting.countries` + `excludeCountries` | Countries to leave out. CM360 keeps one country list: if you send both include and exclude, only include is used     |
| `targeting.geo.include.regions[].id`          | `geoTargeting.regions`                        | US and Canadian regions: the code (`US-AL`), the name (`Alabama`) or the CM360 region ID (`1`). Returned as the code |
| `targeting.geo.include.metros[].id`           | `geoTargeting.metros`                         | Metro (DMA) codes, e.g. `501` (New York)                                                                             |
| `targeting.geo.include.postalCodes[].code`    | `geoTargeting.postalCodes`                    | Postal codes, e.g. `10001`                                                                                           |
| `targeting.demographics.languages[]`          | `languageTargeting.languages`                 | Language codes, e.g. `["en"]`                                                                                        |
| `targeting.devices.os[].type`                 | `technologyTargeting.operatingSystems`        | `IOS`, `ANDROID`, `WINDOWS_11`, `WINDOWS_10`, `MACOS`, `LINUX`, `ROKU`, and the other values in the OpenAPI file     |
| `targeting.devices.platforms[]`               | `technologyTargeting.platformTypes`           | `MOBILE`, `DESKTOP`, `TABLET`, `CONNECTED_TV`                                                                        |
| `targeting.devices.connectionTypes[]`         | `technologyTargeting.connectionTypes`         | `WIFI`, `CELL`                                                                                                       |
| `targeting.devices.carriers[]`                | `technologyTargeting.mobileCarriers`          | The carrier name as CM360 lists it (`AT&T`) or its CM360 ID (`70090`). Returned as the ID                            |
| `targeting.audiences.include[]` / `exclude[]` | `remarketingListExpression`                   | CM360 remarketing list IDs                                                                                           |

A carrier name used in several countries (for example Vodafone) is matched to the ad's targeted countries or regions; if that is not enough, the request is refused with the IDs to choose from. Only whole countries can be left out: excluding regions, metros or postal codes is refused. Do not target a city together with its region or DMA (12143 / 12154). Browser targeting goes in `customFields.technologyTargeting.browsers[]` and needs `browserVersionId` (2018).

Example: change an ad's targeting to Alabama (sent by name), Ontario (sent by code), the New York metro, one postal code, and AT\&T and T-Mobile users. T-Mobile is in several countries; the US and Canadian regions pick the US one:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "ad",
  "operation": "update",
  "idempotencyKey": "acme-q4-ad-targeting-001",
  "waitForResult": true,
  "payload": {
    "profileId": "11223344",
    "adId": "567890123",
    "targeting": {
      "geo": { "include": {
        "regions": [ { "id": "Alabama" }, { "id": "CA-ON" } ],
        "metros": [ { "id": "501" } ],
        "postalCodes": [ { "code": "10001" } ]
      } },
      "devices": { "carriers": ["AT&T", "T-Mobile"] }
    }
  }
}
```

In the reply, regions come back as codes (`US-AL`, `CA-ON`) and carriers as CM360 IDs (`70090`, `70093`).

**Ad schedule** — when the ad serves, under `payload.schedules[]`:

| Standard Field                          | CM360 Field                      | Meaning                                                        | Example                |
| --------------------------------------- | -------------------------------- | -------------------------------------------------------------- | ---------------------- |
| `schedules[].interval[]`                | `dayPartTargeting.daysOfWeek`    | The days                                                       | `["MONDAY", "FRIDAY"]` |
| `schedules[].startMinute` / `endMinute` | `dayPartTargeting.hoursOfDay`    | Minutes after midnight, whole hours (540 = 9:00)               | `540` / `720`          |
| `schedules[].timezoneType`              | `dayPartTargeting.userLocalTime` | `USER` (the viewer's time) or `ADVERTISER` (America/New\_York) | `USER`                 |

CM360 runs the **same hours on every chosen day**. Several schedules work only if together they make one "days × hours" grid (for example Monday 9–12 and Friday 9–12). Different hours on different days are refused. A window shorter than one hour is refused; overnight windows (22:00–02:00) work. Minutes that are not a whole hour use the hour part (9:30 is read as 9:00). All schedules must use the same `timezoneType`.

**Can be updated:** name, dates, placement, creatives, click URL, comment, frequency cap, targeting, schedule and CM360-only settings. Changing delivery, creatives, the click URL, geo or device targeting makes one extra read of the ad, so the parts you did not send are kept. Sending `creativeIds` replaces the ad's creative list; a creative already on the ad keeps its settings.

### Creative Fields

`"resource": "creative"`. Upload the files first as creative assets. Every new creative is linked to a campaign, so that campaign's ads can use it.

| Standard Field                                        | CM360 Field                        | Meaning and Values                                                                                                                                                                                                                                                                         | Required                                 |
| ----------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------- |
| `payload.profileId`                                   | user profile in the URL            | Your CM360 user profile ID                                                                                                                                                                                                                                                                 | Yes                                      |
| `payload.accountId`                                   | `advertiserId`                     | The advertiser that owns the creative                                                                                                                                                                                                                                                      | Yes (create, list)                       |
| `payload.creativeId`                                  | `id`                               | Which creative                                                                                                                                                                                                                                                                             | For get, update, activate, pause, delete |
| `payload.campaignId`                                  | campaign link                      | The campaign to link the creative to. On update, links an existing creative to a campaign                                                                                                                                                                                                  | Yes (create)                             |
| `payload.name`                                        | `name`                             | Less than 256 characters                                                                                                                                                                                                                                                                   | Yes                                      |
| `payload.format.adType`                               | `type`                             | `DISPLAY` (images and HTML5), `DISPLAY_REDIRECT`, `CUSTOM_DISPLAY`, `CUSTOM_DISPLAY_INTERSTITIAL`, `INTERNAL_REDIRECT`, `INSTREAM_VIDEO`, `INSTREAM_VIDEO_REDIRECT`, `INSTREAM_AUDIO`, `VPAID_LINEAR_VIDEO`, `TRACKING_TEXT` and the other values in the OpenAPI file. Cannot change later | Yes                                      |
| `payload.status`                                      | `active`                           | `ACTIVE` or `PAUSED`. Created with the status you send; left out = not active                                                                                                                                                                                                              | No                                       |
| `payload.creativeSizes[].width` / `height`            | `size` / `additionalSizes`         | Size in pixels. First item = main size                                                                                                                                                                                                                                                     | For display types                        |
| `payload.image[].assetId` / `assetName` / `assetType` | `creativeAssets[].assetIdentifier` | An uploaded image or HTML5 zip: copy `assetId`, `asset.name` and `asset.type` from the upload answer                                                                                                                                                                                       | For image and HTML5                      |
| `payload.image[].role`                                | `creativeAssets[].role`            | `PRIMARY` (the main file), `BACKUP_IMAGE` (HTML5 backup image)                                                                                                                                                                                                                             | For image and HTML5                      |
| `payload.video.assetId` / `assetName`                 | `creativeAssets[]`                 | The uploaded video                                                                                                                                                                                                                                                                         | For `INSTREAM_VIDEO`                     |
| `payload.audio.assetId` / `assetName`                 | `creativeAssets[]`                 | The uploaded audio                                                                                                                                                                                                                                                                         | For `INSTREAM_AUDIO`                     |
| `payload.thirdParty.additionalHtml`                   | `htmlCode`                         | A third-party HTML / JavaScript tag                                                                                                                                                                                                                                                        | For `CUSTOM_DISPLAY`                     |
| `payload.thirdParty.vastUrl`                          | `redirectUrl`                      | A third-party VAST tag URL                                                                                                                                                                                                                                                                 | For `INSTREAM_VIDEO_REDIRECT`            |
| `payload.customFields.redirectUrl`                    | `redirectUrl`                      | The ad URL of a redirect creative                                                                                                                                                                                                                                                          | For `DISPLAY_REDIRECT`                   |
| `payload.customFields.clickTags[]`                    | `clickTags`                        | HTML5 exits: `name`, `eventName` and `clickThroughUrl` for each                                                                                                                                                                                                                            | For HTML5                                |
| `payload.customFields.backupImageTargetWindow`        | same                               | e.g. `{ "targetWindowOption": "NEW_WINDOW" }`                                                                                                                                                                                                                                              | For HTML5                                |
| `payload.customFields.backupImageReportingLabel`      | same                               | Reporting name of the backup image                                                                                                                                                                                                                                                         | For HTML5                                |
| `payload.customFields.thirdPartyUrls[]`               | `thirdPartyUrls`                   | Third-party tracking URLs: `thirdPartyUrlType` + `url`. In-stream video and audio only                                                                                                                                                                                                     | No                                       |

**HTML5 creatives** (`DISPLAY` with an HTML zip as the `PRIMARY` file) also need a backup image (`BACKUP_IMAGE`, 8248), `customFields.backupImageTargetWindow` (8027), `customFields.backupImageReportingLabel` and an `eventName` on every click tag (8169). CM360 reads the click tags from the zip when you upload it (they are in the upload answer): send them back on the creative and add an `eventName` to each.

**Tracking URLs on video and audio:** CM360 no longer accepts impression or click tracking URLs on creatives — use event tags instead. So `video.tracking` and `audio.tracking` are refused, and in `customFields.thirdPartyUrls[]` CM360 refuses the types `IMPRESSION`, `CLICK_TRACKING` and `SURVEY` (9106). The `VIDEO_…` types (for example `VIDEO_START`, `VIDEO_COMPLETE`) work. On display creatives, CM360 does not keep third-party URLs.

**Can be updated:** name, sizes, files, tags, URLs and CM360-only settings. Sending `image[]` replaces only the images; the video and audio stay (and the other way round). CM360 may refuse a new size on a creative that ads already use (8039). **Fixed after create:** the creative type.

**Default ads:** when a creative is linked to a campaign, CM360 adds its own default ad for that size (for example _300x250 Default Web Ad_) and puts the creative on it. You cannot create these ads yourself. CM360 turns the default ad **on** when the creative is created `ACTIVE` and the campaign already has a placement of the same size; otherwise it stays off (turning the creative on later does not turn it on). An active default ad blocks archiving the creative (8042) and the campaign (7029). When you retire them, archive the default ad first with the ad delete operation (an ad list with the campaign ID finds it). Do not turn default ads off on a live placement: CM360 uses them to fill the placement when no other ad serves.

**Rich media** creatives are built in Google Studio, not through this connector.

### Creative Asset Fields

`"resource": "creativeAsset"`. Each create uploads one file and gives back `assetId` and `asset.name` for the creative.

| asset.type   | What it is                                                                        | Use it in the creative as                        |
| ------------ | --------------------------------------------------------------------------------- | ------------------------------------------------ |
| `HTML_IMAGE` | An image (jpg, png, gif). Use this for every image, including HTML5 backup images | `image[]` with `assetType: HTML_IMAGE`           |
| `HTML`       | An HTML5 zip                                                                      | `image[]` with `assetType: HTML`, role `PRIMARY` |
| `VIDEO`      | A video (mp4, mov, webm and more)                                                 | `video`                                          |
| `AUDIO`      | An audio file (mp3, m4a, wav, ogg)                                                | `audio`                                          |

| Standard Field       | CM360 Field             | Meaning                                                                                                            | Required |
| -------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------ | -------- |
| `payload.profileId`  | user profile in the URL | Your CM360 user profile ID                                                                                         | Yes      |
| `payload.accountId`  | `advertiserId`          | The advertiser whose library gets the file                                                                         | Yes      |
| `payload.asset.type` | `assetIdentifier.type`  | `HTML_IMAGE`, `HTML`, `VIDEO` or `AUDIO`                                                                           | Yes      |
| `payload.asset.url`  | the file                | A public `https://` link. MadConnect downloads the file and uploads it to CM360. Up to 1 GB                        | Yes      |
| `payload.asset.name` | `assetIdentifier.name`  | File name with its extension. Left out: taken from the URL. CM360 may rename it — use `asset.name` from the answer | No       |

MadConnect checks the real file type from the file itself: an image sent as `VIDEO`, or a file that is not a zip sent as `HTML`, is refused before upload. Files over 30 MB are uploaded in parts for you. Creative assets cannot be read, listed, changed or deleted through this connector: CM360 offers only the upload call. To use a different file, upload it again and use the new `assetId` on the creative. Google's docs do not say what happens to an uploaded file that no creative uses, or if and when it is removed, so upload a file only when you are about to create the creative that uses it.

## Examples

### 1. Create a Campaign

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "acme-q4-campaign-001",
  "waitForResult": true,
  "payload": {
    "profileId": "11223344",
    "accountId": "8765432",
    "name": "ACME_Q4_Display_US",
    "startTime": "2027-01-01",
    "endTime": "2027-01-31",
    "customFields": {
      "defaultLandingPageId": "23456789",
      "euPoliticalAdsDeclaration": "DOES_NOT_CONTAIN_EU_POLITICAL_ADS"
    }
  }
}
```

The answer's `result.campaignId` is your campaign's ID.

### 2. Upload an Image

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "acme-q4-image-001",
  "waitForResult": true,
  "payload": {
    "profileId": "11223344",
    "accountId": "8765432",
    "asset": { "type": "HTML_IMAGE", "url": "https://cdn.example.com/acme_300x250.jpg", "name": "acme_300x250.jpg" }
  }
}
```

The answer's `result.assetId` and `result.asset.name` are what the creative needs (as `assetId` and `assetName`).

### 3. Create a Display Creative

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creative",
  "operation": "create",
  "idempotencyKey": "acme-q4-creative-001",
  "waitForResult": true,
  "payload": {
    "profileId": "11223344",
    "accountId": "8765432",
    "campaignId": "34567890",
    "name": "ACME_Q4_300x250_v1",
    "status": "ACTIVE",
    "format": { "adType": "DISPLAY" },
    "creativeSizes": [ { "width": 300, "height": 250 } ],
    "image": [
      { "assetId": "789012345", "assetName": "acme_300x250.jpg", "assetType": "HTML_IMAGE", "role": "PRIMARY" }
    ]
  }
}
```

`campaignId` is from step 1; `assetId` and `assetName` are the `assetId` and `asset.name` from step 2.

### 4. Create a Placement

A 300 x 250 display placement on your site, priced by CPM:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "create",
  "idempotencyKey": "acme-q4-placement-001",
  "waitForResult": true,
  "payload": {
    "profileId": "11223344",
    "campaignId": "34567890",
    "name": "ACME_Q4_Site_300x250",
    "startTime": "2027-01-01",
    "endTime": "2027-01-31",
    "costType": "PRICING_TYPE_CPM",
    "creativeSizes": [ { "width": 300, "height": 250 } ],
    "customFields": {
      "siteId": "1234567",
      "compatibility": "DISPLAY",
      "paymentSource": "PLACEMENT_AGENCY_PAID",
      "tagFormats": ["PLACEMENT_TAG_STANDARD"]
    }
  }
}
```

### 5. Create an Ad

US and Canada, at most 3 times a day per person:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "ad",
  "operation": "create",
  "idempotencyKey": "acme-q4-ad-001",
  "waitForResult": true,
  "payload": {
    "profileId": "11223344",
    "accountId": "8765432",
    "campaignId": "34567890",
    "adSetId": "456789012",
    "name": "ACME_Q4_Ad_300x250",
    "startTime": "2027-01-01T00:00:00Z",
    "endTime": "2027-01-31T23:59:59Z",
    "creativeIds": ["678901234"],
    "destination": { "linkUrl": "https://www.example.com/q4" },
    "frequency": [ { "max": 3, "timeUnit": "DAYS", "timeUnitCount": 1 } ],
    "targeting": { "geo": { "include": { "countries": ["US", "CA"] } } },
    "customFields": { "type": "AD_SERVING_STANDARD_AD", "priority": 8, "deliverySchedule": { "impressionRatio": "1" } }
  }
}
```

`adSetId` is from step 4; `creativeIds` holds the `creativeId` from step 3.

### 6. Turn It On

When you are ready, activate the placement and the ad (each one separately). An ad can be activated only if at least one of its creatives is active (12058):

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "ad",
  "operation": "activate",
  "idempotencyKey": "acme-q4-ad-activate-001",
  "waitForResult": true,
  "payload": { "profileId": "11223344", "adId": "567890123" }
}
```

### 7. Change a Placement's End Date

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "update",
  "idempotencyKey": "acme-q4-placement-dates-001",
  "waitForResult": true,
  "payload": { "profileId": "11223344", "adSetId": "456789012", "endTime": "2027-01-25" }
}
```

The new end date must stay inside the campaign dates. To go past the campaign's end, update the campaign first.

## Errors

When something goes wrong, the answer has `"status": "FAILED"` and an `errors` list.

**MadConnect stopped the request** — something is missing or not allowed. Nothing was sent to CM360. Fix what `details.errorMessage` says (`result` is `null` and there is no `platformResponse`):

```json
{ "errorCode": "VALIDATION_ERROR", "message": "Request validation failed", "category": "VALIDATION_ERROR",
  "isRetryable": false, "details": { "errorMessage": "payload.endTime must be on or after payload.startTime (CM360 keeps dates only)." }, "subErrors": [] }
```

A field the action does not take is refused the same way, so a typo never gets lost silently. The fields each action takes are the ones in the Data Dictionary and the OpenAPI specification; anything under `customFields` is checked against its own list.

**What MadConnect checks, and what CM360 checks:** MadConnect checks only what it needs to build the call and to map the standard fields (IDs, field names, dates, status, sizes, targeting values, frequency and schedule settings, file type and size), plus a few settings CM360 no longer accepts (`video.tracking` / `audio.tracking`). Everything else — value lists, number limits and which settings go together — is checked by CM360, and CM360's own message comes back to you as below.

**CM360 refused the request** (`result` is `null`; CM360's full answer is in `platformResponse`):

```json
{
  "errorCode": "API_001",
  "message": "API request failed",
  "details": { "errorMessage": "7001: Campaign with the ID 1 can't be found." },
  "category": "DESTINATION_ERROR",
  "isRetryable": false,
  "subErrors": [ { "clientCode": "7001", "clientMessage": "Campaign with the ID 1 can't be found." } ]
}
```

| errorCode  | Meaning                                                      | Try again?                                            |
| ---------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| `API_001`  | CM360 refused the request (reason in `details.errorMessage`) | No — fix the request (unless `isRetryable` is `true`) |
| `API_003`  | Too many requests                                            | Yes — wait a little                                   |
| `AUTH_003` | Google login expired                                         | No — reconnect in MadConnect                          |
| `AUTH_004` | No permission for this action (for example 1005)             | No — check your CM360 user role                       |

**Common CM360 codes:**

| Code                        | Meaning                                                                             | What to do                                                                                              |
| --------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 7001 / 11010 / 12001 / 8001 | Campaign / placement / ad / creative not found                                      | Check the ID                                                                                            |
| 6000 / 1029                 | Advertiser not found, or not the campaign's advertiser                              | Check `accountId`                                                                                       |
| 1005                        | Your user profile cannot change this                                                | Ask your CM360 admin for a role that can                                                                |
| 7024                        | Campaign without a landing page                                                     | Send `customFields.defaultLandingPageId`                                                                |
| 7077                        | Campaign without the EU political ads answer                                        | Send `customFields.euPoliticalAdsDeclaration`                                                           |
| 7029                        | Campaign still has active ads                                                       | Pause or archive its ads first, including CM360's own default ads (ad list with the campaign ID)        |
| 11025                       | Placement dates outside the campaign dates                                          | Fix the dates, or change the campaign dates first                                                       |
| 11079                       | Pricing periods outside the placement dates                                         | Fix the periods                                                                                         |
| 11067                       | The roadblock group already has a primary placement                                 | Add the placement without `primary`, then change the group's primary in CM360                           |
| 11068                       | Placement and its placement group have different statuses                           | Activate or pause both the same way. To delete a placement in a group, archive the group in CM360 first |
| 11069                       | A primary placement set back to not primary                                         | Change the group's primary placement in CM360                                                           |
| 11136                       | Placement is archived                                                               | Archived placements cannot change                                                                       |
| 12054                       | Ad without a priority                                                               | Send `customFields.priority`                                                                            |
| 12017                       | Ad without a click URL                                                              | Send `destination.linkUrl`                                                                              |
| 12029                       | Ad start time in the past                                                           | Use a start time from now on                                                                            |
| 12058                       | None of the ad's creatives is active                                                | Activate a creative first                                                                               |
| 12043                       | Creative not linked to the ad's campaign                                            | Link it (creative update with `campaignId`)                                                             |
| 12245                       | Creative does not fit the placement (for example a display ad on a video placement) | Use a matching placement or creative                                                                    |
| 21523                       | Event tag override for a tag that is not an impression event tag                    | Use an impression event tag of the advertiser                                                           |
| 8248 / 8027 / 8169          | HTML5 creative is missing its backup image, target window or reporting names        | Add them (see [Creative Fields](cm360-campaign-management.md#creative-fields))                          |
| 8157                        | A new video or audio is still being processed                                       | Try again after a few minutes                                                                           |
| 9106                        | Impression or click tracking URL refused                                            | Use event tags                                                                                          |
| 100012                      | File type does not fit its role (for example an `IMAGE` file in a display creative) | Upload images as `HTML_IMAGE`                                                                           |
| 8039                        | New size refused on a creative used by ads                                          | Make a new creative                                                                                     |
| 8042                        | Creative is the only active creative of an active ad                                | Archive or pause that ad first, including CM360's own default ad for the creative's size                |
| INTERNAL                    | CM360 internal error (for example an old page token)                                | Try again; for lists, start without `pageToken`                                                         |

## Additional Considerations

* **Always created paused:** placements and ads are always created `PAUSED`, even if you send `ACTIVE` — the create still succeeds. Use **activate** to start them and **pause** to stop them — update never changes the status. Creatives are created with the status you send.
* **Live ads need:** an active ad on an active placement, with at least one active creative, inside the campaign dates.
* **Dates:** campaign and placement dates are dates only. A date with a time is cut to its date as written (`2027-01-01T10:00:00Z` → `2027-01-01`). Placement dates must be inside the campaign dates. An ad's start time cannot be in the past.
* **Delete is archive:** CM360 has no delete. Archive ads first, then placements, then the campaign. Archiving a placement does not stop its ads.
* **Creatives belong to a campaign:** every new creative is linked to the `campaignId` you send. To use a creative in another campaign, send a creative update with only `creativeId` and the new `campaignId`.
* **Files:** upload first, then use the `assetId` **and** `asset.name` from the answer. A new video or audio needs a few minutes of CM360 processing before an active creative can use it (8157).
* **Images are `HTML_IMAGE`:** use `HTML_IMAGE` for every image. An `IMAGE` file is refused in a display creative (100012).
* **Video placements:** sending `customFields.videoSettings` turns a placement into an in-stream video placement; display ads then cannot run on it (12245).
* **Sending a get reply back as an update:** you can take a get result, change what you need, and send it back as update. Fields you did not change are left out, and so are fields that only describe the item (`createInfo`, `lastModifiedInfo` and similar). Changing a field that cannot change, or the status, is still refused. This makes one extra read of the item before the update.
* **Ads on several placements** (made in the CM360 UI): `adSetId` shows the first one; the full list is in `customFields.placementAssignments`.
* **Ad tags:** MadConnect does not return placement ad tags. Copy them from the CM360 UI.
* **Not supported:** creating advertisers, sites, landing pages, audiences or targeting templates (made in CM360 and used here by ID), placement groups, and rich media creatives (built in Google Studio).
* **Login expired:** if you get `AUTH_003`, open the connector's Configuration tab and click **Connected - Click to Reconnect**.

For more information, see the official [Campaign Manager 360 API documentation](https://developers.google.com/doubleclick-advertisers).

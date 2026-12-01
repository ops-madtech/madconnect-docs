---
tags:
  - agentic-enabled
  - campaign-creation-trafficking
---

# Google DV360 - Campaign Management

{% hint style="info" %}
**Agentic Enabled** — run this connector from AI agents in Claude, ChatGPT and Gemini, or directly through the MadConnect Sync API.
{% endhint %}

MadConnect connects to the Google Display & Video 360 (DV360) API, letting you create and manage DV360 campaigns, insertion orders, line items, creatives and creative assets (image, HTML5 and video files) by sending simple requests in MadConnect's standard format. MadConnect turns each request into the right DV360 call and gives you back a clear answer.

**How this connector works:** This is a synchronous, request-driven connector, not a scheduled batch sync. You drive it through the MadConnect Sync API or through AI agents in Claude, ChatGPT and Gemini. The MadConnect UI is used only once, to save your credentials and create the API (Sync) connection.

## Connector Overview

| Field                       | Description                                                                                                                                                                                                |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type              | Destination                                                                                                                                                                                                |
| Data Type                   | Campaign management                                                                                                                                                                                        |
| Description                 | Create, read, update, activate, pause and delete DV360 campaigns, insertion orders, line items and creatives, and upload creative assets                                                                   |
| Primary Use Case            | Launching and managing DV360 campaigns from your own tools, using one standard format for all ad platforms                                                                                                 |
| Supported Actions           | Create, Get, List, Update, Activate, Pause, Delete (see [Supported Actions](dv360-campaign-management.md#supported-actions) for each object)                                                               |
| How You Use It              | MadConnect Sync API, or AI agents in Claude, ChatGPT and Gemini                                                                                                                                            |
| Connection Mode             | Synchronous                                                                                                                                                                                                |
| API Version                 | Display & Video 360 API v4                                                                                                                                                                                 |
| API / Documentation Release | Display & Video 360 API v4: public beta 13 February 2025, generally available 27 March 2025, no sunset date announced (v4 is the latest version; v5 is in public beta). This documentation: November 2026. |

## Prerequisites

### Authentication

This connector uses Google OAuth. You sign in with your Google account through MadConnect and approve the Display & Video 360 permission — no manual key entry is needed. MadConnect keeps the refresh token and renews the access token for you.

If your team uses its own Google Cloud OAuth app, you can tick **Allow me to enter the tokens manually** and enter the client ID, client secret and refresh token instead. The refresh token must be issued for the `https://www.googleapis.com/auth/display-video` scope — otherwise DV360 refuses the requests.

### Access Requirements

* A Google account with a Standard or Admin user role on each DV360 advertiser you manage
* The Display & Video 360 API enabled in the Google Cloud project behind the OAuth app
* Your MadConnect API access (the Sync API address and your MadConnect token)

### Know These Before Configuring

| You need                | What it is                                                    | When you need it                       |
| ----------------------- | ------------------------------------------------------------- | -------------------------------------- |
| Advertiser ID           | The DV360 advertiser your campaigns belong to (`accountId`)   | Always                                 |
| Creative asset files    | Public https:// links to your image, HTML5 ZIP or video files | To upload creative assets              |
| Floodlight activity IDs | Your Floodlight conversion activities                         | Only for line item conversion counting |
| Connection ID           | Your MadConnect connection to DV360                           | Sent with every request                |

## Steps to Find Your DV360 IDs

1. Sign in at [displayvideo.google.com](https://displayvideo.google.com).
2. **Advertiser ID**: open the advertiser → **Advertiser settings** → **Basic details**. The ID is also in the page URL after `/a/`.
3. **Floodlight activity IDs**: in the advertiser's Floodlight configuration (DV360 or Campaign Manager 360).
4. **Campaign, insertion order, line item and creative IDs**: shown in the **ID** column of each list in DV360. Objects you create through MadConnect return their ID in the answer.

Keep these ready before you start sending requests.

## Setting Up the Connector in MadConnect

### Connect Your Google Account

1. Go to **Connections** → **My Connectors** → **DV360 Campaign**.
2. Open the **Configuration** tab.
3. Click the sign-in button, sign in with the Google account that has access to your advertisers, then approve the Display & Video 360 permission.
4. Click **Save**.

If your Google sign-in ever expires or is revoked, come back here and sign in again.

### Create the Connection

1. Go to **Connections** → **Create Connection**.
2. **Select Source**: choose **API (Sync)**. No source configuration is needed. Click **Next**.
3. **Select Destination**: choose **DV360 Campaign**.
4. Under **Destination Credentials**, pick your saved configuration.
5. No destination configuration is needed. Click **Next**.
6. **Review**: enter a clear **Connection Name** (for example `sync_api_to_dv360_campaign`), check the source and destination, then click **Save Connection**.

### Note the Connection ID

Open **My Connections** and copy the ID of your new connection. You send it as `connectionId` in every request.

### Start Sending Requests

* Send requests to the MadConnect Sync API (see [How to Send a Request](dv360-campaign-management.md#how-to-send-a-request)).
* Insertion orders and line items are always created as `DRAFT`, so nothing spends money until you activate them.

## How DV360 Is Organized

```
Advertiser
├── Campaign: your goal, planned dates and campaign budgets
│   └── Insertion order (resource adset): budget segments, pacing and KPI
│       └── Line item (resource ad): bid, budget and creatives
├── Creative: what people see (an image, HTML5 or video creative)
└── Creative asset: the uploaded file a creative uses (image, HTML5 ZIP, video)
```

Build in this order:

1. **Creative assets**: upload your file (you get an `assetId`).
2. **Creative**: the ad's look, using the `assetId` (you get a `creativeId`).
3. **Campaign**: you get a `campaignId`.
4. **Insertion order**: inside the campaign (you get an `adSetId`).
5. **Line item**: inside the insertion order (you get an `adId`).
6. **Attach creatives**: update the line item with `creativeIds`.
7. **Activate**: the insertion order, then each line item.

Each step gives you an ID that you use in the next step. A creative can be attached to many line items.

## Supported Actions

| Action           | Campaign | Insertion Order | Line Item | Creative | Creative Asset |
| ---------------- | -------- | --------------- | --------- | -------- | -------------- |
| create           | ✅        | ✅               | ✅         | ✅        | ✅              |
| get              | ✅        | ✅               | ✅         | ✅        | ❌              |
| list             | ✅        | ✅               | ✅         | ✅        | ❌              |
| update           | ✅        | ✅               | ✅         | ✅        | ❌              |
| activate / pause | ✅        | ✅               | ✅         | ❌        | ❌              |
| delete           | ✅        | ✅               | ✅         | ✅        | ❌              |

* `pause` stops something; you can turn it on again with `activate`.
* `update` changes only the fields you send. It can also set status (`ACTIVE`, `PAUSED` or `ARCHIVED`).
* `delete` removes it forever, and DV360 deletes only archived objects: update status to `ARCHIVED` first.
* Creative assets can only be uploaded: DV360 has no way to read, list, change or delete them afterwards.

### IDs Each Action Needs

| Action           | Campaign                   | Insertion Order            | Line Item               | Creative                   | Creative Asset |
| ---------------- | -------------------------- | -------------------------- | ----------------------- | -------------------------- | -------------- |
| create           | `accountId`                | `accountId` + `campaignId` | `accountId` + `adSetId` | `accountId`                | `accountId`    |
| get              | `accountId` + `campaignId` | `accountId` + `adSetId`    | `accountId` + `adId`    | `accountId` + `creativeId` | —              |
| list             | `accountId`                | `accountId`                | `accountId`             | `accountId`                | —              |
| update           | `accountId` + `campaignId` | `accountId` + `adSetId`    | `accountId` + `adId`    | `accountId` + `creativeId` | —              |
| activate / pause | `accountId` + `campaignId` | `accountId` + `adSetId`    | `accountId` + `adId`    | —                          | —              |
| delete           | `accountId` + `campaignId` | `accountId` + `adSetId`    | `accountId` + `adId`    | `accountId` + `creativeId` | —              |

Every DV360 address includes the advertiser, so `accountId` is needed on every action. The ID must belong to that advertiser, otherwise DV360 answers `NOT_FOUND`.

## How to Send a Request

Send every request to:

```http
POST <MadConnect Sync API address>/gateway/v1/sync/execute
```

with your MadConnect token in the headers (`Authorization: Bearer <token>` and `X-madconnect-auth: Bearer <token>`). Add the header `rawResponse: true` if you also want DV360's original answer back (see below). The body always looks like this:

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "campaign",
 "operation": "create",
 "idempotencyKey": "dv360-campaign-create-001",
 "waitForResult": true,
 "payload": {
  "...": "the details"
 }
}
```

| Field            | What to put                                                                            | Required    |
| ---------------- | -------------------------------------------------------------------------------------- | ----------- |
| `connectionId`   | Your connection ID                                                                     | Yes         |
| `resource`       | `campaign`, `adset` (insertion order), `ad` (line item), `creative` or `creativeAsset` | Yes         |
| `operation`      | `create`, `get`, `list`, `update`, `activate`, `pause` or `delete`                     | Yes         |
| `idempotencyKey` | A new unique value for each request                                                    | Yes         |
| `waitForResult`  | `true` = wait for the answer, `false` = get the answer later                           | Recommended |
| `correlationId`  | Your own tracking ID, returned in the answer                                           | No          |
| `payload`        | The details of what you want (see the Data Dictionary below)                           | Yes         |

**Note:** the insertion order resource is `adset`, and the line item resource is `ad`. Their IDs are `adSetId` and `adId`.

## Using This Connector from an AI Agent

Once agent access is set up on your MadConnect account, Claude, ChatGPT and Gemini can run this connector's actions through your API (Sync) connection.

Example prompts:

* "Create a paused DV360 campaign with an insertion order and a display line item for US desktop."
* "List my active DV360 line items and pause the ones tied to the Q4 campaign."
* "Upload this HTML5 ZIP as a creative asset, create a 300x250 creative from it, and attach it to a line item."

New insertion orders and line items always start as `DRAFT`, and campaigns can be created `PAUSED`, so nothing spends until someone activates it.

### The Answer You Get Back

```json
{
 "runId": "<runId>",
 "status": "SUCCESS",
 "result": {
  "campaignId": "1000001",
  "name": "Q4 Brand Awareness",
  "status": "PAUSED"
 },
 "platformResponse": {
  "...": "DV360's answer, unchanged (only with the rawResponse: true header, or when DV360 refused)"
 },
 "errors": null
}
```

| Part               | Meaning                                                                                                                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `status`           | `SUCCESS` or `FAILED` — check this first                                                                                                                                                         |
| `result`           | The object in MadConnect's standard field names, including its ID (`campaignId`, `adSetId`, `adId`, `creativeId` or `assetId`). On delete, the ID that was deleted. null when the request failed |
| `platformResponse` | DV360's own answer, exactly as it came. Always included when DV360 refused the request. On success, only when the request sends the header `rawResponse: true`                                   |
| `errors`           | null on success; when the request failed, the list of reasons (see Errors)                                                                                                                       |
| `runId`, `pollUrl` | The ID of this request, and where to fetch the result again                                                                                                                                      |

* Money comes back in normal amounts (50000 means 50,000.00 in the advertiser's currency).
* Dates come back as `YYYY-MM-DD`; `updatedTime` and `createdTime` are in UTC (ending in `Z`).
* DV360 details that have no standard name come back natively under `customFields` — for example a campaign's `campaignGoal` and `campaignBudgets` (with their `budgetId`), an insertion order's `kpi`, a line item's `lineItemType`, and the line items a creative is attached to (`lineItemIds`).

#### Fields Only in the Answer

Most fields come back under the same name you send them with. These are only ever in the answer (never sent in a request):

| Resource                             | Field                                    | DV360 field                   | Meaning                                                                                    |
| ------------------------------------ | ---------------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------ |
| Campaign, insertion order, line item | `updatedTime`                            | `updateTime`                  | When DV360 last changed the object                                                         |
| Insertion order, line item           | `reservationType`                        | `reservationType`             | How the inventory is bought, for example `RESERVATION_TYPE_NOT_GUARANTEED`                 |
| Line item                            | `campaignId`                             | `campaignId`                  | The campaign the line item is in                                                           |
| Line item                            | `warningMessages`                        | `warningMessages`             | DV360 warnings, for example `NO_VALID_CREATIVE` until a creative is attached               |
| Creative                             | `review.status`                          | `reviewStatus.approvalStatus` | `PENDING_NOT_SERVABLE`, `PENDING_SERVABLE`, `APPROVED_SERVABLE` or `REJECTED_NOT_SERVABLE` |
| Creative                             | `review.details`                         | `reviewStatus`                | DV360's creative, landing page, content and exchange review statuses                       |
| Creative                             | `image.url` / `video.url`                | `assets[].asset.content`      | Where DV360 serves the file from (HTML5: in `customFields.assets`)                         |
| Creative                             | `createdTime`, `mediaDuration`           | `createTime`, `mediaDuration` | When it was created; video length                                                          |
| Creative asset                       | `assetId`                                | `mediaId`                     | The uploaded file's ID — use it in the creative                                            |
| Creative asset                       | `asset.url`                              | `content`                     | Where DV360 serves the file from                                                           |
| Creative asset                       | `asset.details[0].fileSize` / `fileType` | —                             | Size in bytes and file type of the uploaded file                                           |

### OpenAPI Specification

Every request and every reply is also described in an OpenAPI file (`dv360_campaign_universal_openapi_spec.yaml`). resource and operation choose the action, and the file explains each field: what it means on DV360, its allowed values, its limits and when it is required. MadConnect checks the payload against it before anything is sent to DV360: unknown fields, wrong values (enums are upper case), more than one entry where DV360 takes one, and fields the action does not take are refused with `VALIDATION_ERROR`.

### Long Requests

With `"waitForResult": true`, MadConnect waits for the answer. If it takes longer (for example a large video upload, which can take up to 4 minutes), or if you sent `false`, you get:

```json
{
 "runId": "<runId>",
 "status": "PENDING"
}
```

Ask for the result with:

```http
GET <MadConnect Sync API address>/gateway/v1/sync/runs/<runId>
```

* `PENDING` or `RUNNING`: ask again in a few seconds.
* `SUCCESS` or `FAILED`: done.

### Lists, Page by Page

Send `accountId` and `pageSize` (1 to 200; 100 if you leave it out):

```json
"payload": { "accountId": "1234567", "pageSize": 50 }
```

The answer holds the records (`result.campaigns`, `result.insertionOrders`, `result.lineItems` or `result.creatives`) plus `nextPageToken` and `hasMore`. For the next page, send the same request with `"pageToken": "<nextPageToken>"`. Stop when `hasMore` is false.

Optional: `sort` (sent to DV360 as `orderBy`, for example `displayName desc`) and `customFields.filter`, a DV360 filter such as `entityStatus="ENTITY_STATUS_ACTIVE"`. Creatives also take filters such as `lineItemIds:3000001`.

### About customFields

Most settings have a standard MadConnect name (like `payload.name` or `payload.budget[].lifeTime`). DV360 settings without one go under `payload.customFields`, using DV360's own field names and values — for example `customFields.kpi`, `customFields.lineItemType`, `partnerCosts` or a creative's `trackerUrls`. They are added after the standard fields and win if both set the same thing. Fields DV360 sets itself (such as the IDs, name and `updateTime`) are refused.

Three of them are required on create, because DV360 requires them and the standard has no field for them: a campaign's `customFields.campaignGoal.performanceGoal`, an insertion order's `customFields.kpi` and a line item's `customFields.lineItemType`. Each resource's table below lists the `customFields` the connector expects.

## Data Dictionary

All money is sent in normal amounts in the advertiser's currency. Dates use YYYY-MM-DD (an ISO date-time also works; DV360 keeps only the date). Send IDs as strings.

Money is in normal amounts, not micros. DV360's own API uses micros (1.00 = 1,000,000); MadConnect converts for you. Send 50000 for 50,000.00 — do not send 50000000000. Amounts come back in normal amounts too.

### Campaign Fields

`"resource": "campaign"`

| Standard Field                                      | DV360 Field                                | Meaning and Values                                                                                                                                                                                                                                                                                               | Required                                                 |
| --------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `payload.accountId`                                 | `advertiserId` (path)                      | DV360 advertiser the campaign belongs to. Used in every URL.                                                                                                                                                                                                                                                     | Required                                                 |
| `payload.campaignId`                                | `campaignId` (path)                        | Existing campaign. Returned by create.                                                                                                                                                                                                                                                                           | For update, get, delete, activate, pause                 |
| `payload.name`                                      | `displayName`                              | Campaign name, max 240 bytes UTF-8.                                                                                                                                                                                                                                                                              | Required on create                                       |
| `payload.status`                                    | `entityStatus`                             | Create: `ACTIVE` or `PAUSED`. Update: `ACTIVE`, `PAUSED` or `ARCHIVED` (archive before delete).                                                                                                                                                                                                                  | Required on create                                       |
| `payload.objective`                                 | `campaignGoal.campaignGoalType`            | `BRAND_AWARENESS`, `AWARENESS`, `REACH`, `VIDEO_VIEWS` -> `BRAND_AWARENESS`; `ONLINE_ACTION`, `TRAFFIC`, `ENGAGEMENT`, `LEADS`, `CONVERSIONS` -> `ONLINE_ACTION`; `APP_INSTALL`, `APP_PROMOTION` -> `APP_INSTALL`; `OFFLINE_ACTION`, `OFFLINE_SALES` -> `OFFLINE_ACTION`.                                        | Required on create                                       |
| `payload.startTime`                                 | `campaignFlight.plannedDates.startDate`    | Planned start. Must be today or later. Time of day is dropped. Also the start date of each new campaign budget.                                                                                                                                                                                                  | Required on create (or `flight[].startDate`)             |
| `payload.endTime`                                   | `campaignFlight.plannedDates.endDate`      | Planned end. Also the end date of each new campaign budget: DV360 requires both dates on every campaign budget.                                                                                                                                                                                                  | Optional (needed when `budget[]` adds a campaign budget) |
| `payload.flight[].startDate` / `endDate`            | `campaignFlight.plannedDates`              | Alternative to `startTime`/`endTime`. One entry only.                                                                                                                                                                                                                                                            | Optional                                                 |
| `payload.flight[].budget`                           | `campaignFlight.plannedSpendAmountMicros`  | Planned spend in advertiser currency. DV360 uses it to track spend in the UI; it does not limit serving.                                                                                                                                                                                                         | Optional                                                 |
| `payload.budget[].lifeTime`                         | `campaignBudgets[].budgetAmountMicros`     | Campaign budget in advertiser currency: the total amount the linked insertion order budget segments can spend. Each `budget[]` entry is one DV360 campaign budget; must be greater than 0. DV360 campaigns have no daily budget. A campaign created without `budget[]` has an unlimited budget.                  | Optional                                                 |
| `payload.budget[].amount` + `timeUnit`              | `campaignBudgets[].budgetAmountMicros`     | Same as `lifeTime`. `timeUnit` must be `LIFETIME`.                                                                                                                                                                                                                                                               | Optional                                                 |
| Set by the connector                                | `campaignBudgets[].budgetUnit`             | Always `BUDGET_UNIT_CURRENCY`: `budget[]` amounts are in advertiser currency. Immutable in DV360.                                                                                                                                                                                                                | —                                                        |
| Set by the connector                                | `campaignBudgets[].displayName`            | Each new budget is named "Budget" plus its position in budget\[]. Existing budgets keep their name on update.                                                                                                                                                                                                    | —                                                        |
| Set by the connector                                | `campaignBudgets[].dateRange`              | Each new budget takes the campaign planned dates: `startTime` and `endTime` from the request, or on update the campaign's current dates when they are not sent. Existing budgets keep their dates.                                                                                                               | —                                                        |
| Set by the connector                                | `campaignBudgets[].externalBudgetSource`   | New budgets have no external source.                                                                                                                                                                                                                                                                             | —                                                        |
| Set by the connector                                | `campaignBudgets[].budgetId`               | On update the connector reads the campaign first. In `budget[]` order, each existing budget keeps its `budgetId`, name, unit and dates and takes the new amount; extra entries become new budgets and budgets past the end of `budget[]` are removed. DV360 creates a new budget when `budgetId` is missing.     | —                                                        |
| `payload.frequency[].maxImpressions`                | `frequencyCap.maxImpressions`              | Impressions per window. One frequency entry only.                                                                                                                                                                                                                                                                | Required on create (or `customFields.frequencyCap`)      |
| `payload.frequency[].max` + `event`                 | `frequencyCap.maxImpressions` / `maxViews` | `event` `IMPRESSIONS` (default) or `VIEWS`.                                                                                                                                                                                                                                                                      | Optional                                                 |
| `payload.frequency[].timeUnit`                      | `frequencyCap.timeUnit`                    | `LIFETIME`, `MONTHS`, `WEEKS`, `DAYS`, `HOURS`, `MINUTES`.                                                                                                                                                                                                                                                       | Required with a cap                                      |
| `payload.frequency[].timeUnitCount`                 | `frequencyCap.timeUnitCount`               | Number of time units in the window.                                                                                                                                                                                                                                                                              | Optional (default 1)                                     |
| `payload.customFields`                              | `Campaign` (any writable field)            | Native DV360 Campaign fields for settings with no standard field, merged into the request body after the standard mapping; they win on conflict. Output-only fields are rejected. The rows below list the ones the connector expects; any other writable Campaign field can be sent the same way.                | Optional                                                 |
| `payload.customFields.campaignGoal.performanceGoal` | `campaignGoal.performanceGoal`             | Campaign performance goal (no standard field): `performanceGoalType` `PERFORMANCE_GOAL_TYPE_CPM`, `CPC`, `CPA`, `CPIAVC`, `CTR`, `VIEWABILITY` or `OTHER`, with `performanceGoalAmountMicros` (currency x 1,000,000), `performanceGoalPercentageMicros` (percent x 10,000) or `performanceGoalString` (`OTHER`). | Required on create                                       |
| `payload.customFields.frequencyCap`                 | `frequencyCap`                             | No frequency cap. `frequency[]` covers limited caps.                                                                                                                                                                                                                                                             | Optional (instead of `frequency[]`)                      |
| `payload.customFields.campaignBudgets`              | `campaignBudgets`                          | Replaces the budgets built from `budget[]`; use it only for budget settings with no standard field: `externalBudgetSource` `EXTERNAL_BUDGET_SOURCE_MEDIA_OCEAN`, `externalBudgetId`, `invoiceGroupingId`, `prismaConfig`, or `BUDGET_UNIT_IMPRESSIONS`.                                                          | Optional                                                 |

**Campaign budgets:** each `budget[]` entry is one DV360 campaign budget. A new budget is named "Budget 1", "Budget 2" and so on, in the advertiser's currency, for the campaign's planned dates — so the campaign needs both a start and an end date. On update, MadConnect reads the campaign first so each existing budget keeps its `budgetId`; leaving out `budget[]` keeps the budgets as they are.

**Can be updated:** name, status, objective, dates, planned spend, budgets and frequency cap; the performance goal through `customFields.campaignGoal.performanceGoal`.

### Insertion Order Fields

`"resource": "adset"`

| Standard Field                                                              | DV360 Field                                                                                 | Meaning and Values                                                                                                                                                                                                                                                                                                                                                                                                            | Required                                            |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `payload.accountId`                                                         | `advertiserId` (path)                                                                       | DV360 advertiser the insertion order belongs to. Used in every URL.                                                                                                                                                                                                                                                                                                                                                           | Required                                            |
| `payload.adSetId`                                                           | `insertionOrderId` (path)                                                                   | Existing insertion order. Returned by create.                                                                                                                                                                                                                                                                                                                                                                                 | For update, get, delete, activate, pause            |
| `payload.campaignId`                                                        | `campaignId`                                                                                | Parent campaign.                                                                                                                                                                                                                                                                                                                                                                                                              | Required on create                                  |
| `payload.name`                                                              | `displayName`                                                                               | Insertion order name.                                                                                                                                                                                                                                                                                                                                                                                                         | Required on create                                  |
| `payload.status`                                                            | `entityStatus`                                                                              | Always created as `DRAFT`; use `activate`. Update: `ACTIVE`, `PAUSED` or `ARCHIVED`.                                                                                                                                                                                                                                                                                                                                          | Optional                                            |
| `payload.pacing.type`                                                       | `pacing.pacingType`                                                                         | `AHEAD`, `ASAP` or `EVEN`. The period follows the daily cap: `PACING_PERIOD_DAILY` with `budget[].dailyBudget` or `dailyImps`, otherwise `PACING_PERIOD_FLIGHT` on create.                                                                                                                                                                                                                                                    | Required on create                                  |
| `payload.frequency[].maxImpressions`                                        | `frequencyCap.maxImpressions`                                                               | Impressions per window. One frequency entry only.                                                                                                                                                                                                                                                                                                                                                                             | Required on create (or `customFields.frequencyCap`) |
| `payload.frequency[].max` + `event`                                         | `frequencyCap.maxImpressions` / `maxViews`                                                  | `event` `IMPRESSIONS` (default) or `VIEWS`.                                                                                                                                                                                                                                                                                                                                                                                   | Optional                                            |
| `payload.frequency[].timeUnit`                                              | `frequencyCap.timeUnit`                                                                     | `LIFETIME`, `MONTHS`, `WEEKS`, `DAYS`, `HOURS`, `MINUTES`.                                                                                                                                                                                                                                                                                                                                                                    | Required with a cap                                 |
| `payload.frequency[].timeUnitCount`                                         | `frequencyCap.timeUnitCount`                                                                | Number of time units in the window.                                                                                                                                                                                                                                                                                                                                                                                           | Optional (default 1)                                |
| `payload.budget[].lifeTime`                                                 | `budget.budgetSegments[i].budgetAmountMicros`                                               | One budget segment per entry, in advertiser currency. Segment i takes the dates of flight\[i], else `startTime`/`endTime`.                                                                                                                                                                                                                                                                                                    | Required on create (or `lifeTimeImps`)              |
| `payload.budget[].lifeTimeImps`                                             | `budget.budgetSegments[i].budgetAmountMicros`                                               | Impression segment: sets `budget.budgetUnit` `BUDGET_UNIT_IMPRESSIONS` (create only). Use `lifeTime` or `lifeTimeImps` on every entry, not both.                                                                                                                                                                                                                                                                              | Optional (instead of `lifeTime`)                    |
| `payload.budget[].dailyBudget`                                              | `pacing.dailyMaxMicros`                                                                     | Daily spend cap; sets pacing period `DAILY`.                                                                                                                                                                                                                                                                                                                                                                                  | Optional                                            |
| `payload.budget[].dailyImps`                                                | `pacing.dailyMaxImpressions`                                                                | Daily impression cap; sets pacing period `DAILY`.                                                                                                                                                                                                                                                                                                                                                                             | Optional                                            |
| `payload.flight[].startDate` / `endDate`                                    | `budget.budgetSegments[i].dateRange`                                                        | flight\[i] gives the dates of budget segment i.                                                                                                                                                                                                                                                                                                                                                                               | Required per segment (or `startTime`/`endTime`)     |
| `payload.startTime`                                                         | `budget.budgetSegments[i].dateRange.startDate`                                              | Start date for segments without `flight[]` dates.                                                                                                                                                                                                                                                                                                                                                                             | Optional                                            |
| `payload.endTime`                                                           | `budget.budgetSegments[i].dateRange.endDate`                                                | End date for segments without `flight[]` dates.                                                                                                                                                                                                                                                                                                                                                                               | Optional                                            |
| `payload.bid[].strategy`                                                    | `bidStrategy.<kind>`                                                                        | `FIXED`, `MAXIMIZE_SPEND`, `LOWEST_COST_WITHOUT_CAP`, `LOWEST_COST_WITH_BID_CAP`. One entry. Optional in DV360: without `bid[]`, DV360 sets a fixed bid by default; a `bid[]` entry with an amount and no strategy is sent as a fixed bid. Automated bids need `customFields.bidStrategy.maximizeSpendAutoBid.performanceGoalType`.                                                                                           | Optional                                            |
| `payload.bid[].amount`                                                      | `fixedBid.bidAmountMicros` / `maxAverageCpmBidAmountMicros` / `performanceGoalAmountMicros` | Fixed CPM bid, auto-bid CPM cap, or goal amount.                                                                                                                                                                                                                                                                                                                                                                              | Required for `FIXED`                                |
| `payload.optimization.goal`                                                 | `optimizationObjective`                                                                     | `CONVERSION`, `CLICK`, `BRAND_AWARENESS`, `CUSTOM` or `NO_OBJECTIVE`.                                                                                                                                                                                                                                                                                                                                                         | Optional                                            |
| `payload.customFields`                                                      | `InsertionOrder` (any writable field)                                                       | Native DV360 InsertionOrder fields for settings with no standard field, merged into the request body after the standard mapping; they win on conflict. Output-only fields are rejected. The rows below list the ones the connector expects; any other writable InsertionOrder field can be sent the same way.                                                                                                                 | Optional                                            |
| `payload.customFields.kpi`                                                  | `kpi`                                                                                       | Insertion order KPI (no standard field): `kpiType` (`KPI_TYPE_CPM`, `CPC`, `CPA`, `CTR`, `VIEWABILITY`, `CPIAVC`, `CPE`, `CPV`, `CLICK_CVR`, `IMPRESSION_CVR`, `VCPM`, `VTR`, `AUDIO_COMPLETION_RATE`, `VIDEO_COMPLETION_RATE`, `CPCL`, `CPCV`, `TOS10`, `MAXIMIZE_PACING`, `CUSTOM_IMPRESSION_VALUE_OVER_COST`, `OTHER`) with `kpiAmountMicros`, `kpiPercentageMicros` or `kpiString`, and `kpiAlgorithmId` for custom KPIs. | Required on create                                  |
| `payload.customFields.insertionOrderType`                                   | `insertionOrderType`                                                                        | `RTB` or `OVER_THE_TOP`. Create only.                                                                                                                                                                                                                                                                                                                                                                                         | Optional (DV360 default `RTB`)                      |
| `payload.customFields.pacing.pacingPeriod`                                  | `pacing.pacingPeriod`                                                                       | Overrides the period the connector derives from the daily cap.                                                                                                                                                                                                                                                                                                                                                                | Optional                                            |
| `payload.customFields.budget.automationType`                                | `budget.automationType`                                                                     | `NONE`, `BUDGET` or `BID_BUDGET` budget automation.                                                                                                                                                                                                                                                                                                                                                                           | Optional                                            |
| `payload.customFields.budget.budgetSegments`                                | `budget.budgetSegments`                                                                     | Replaces the segments built from `budget[]`; use it for a segment description or `campaignBudgetId` (the `budgetId` of a campaign budget).                                                                                                                                                                                                                                                                                    | Optional                                            |
| `payload.customFields.bidStrategy.maximizeSpendAutoBid.performanceGoalType` | `bidStrategy.maximizeSpendAutoBid.performanceGoalType`                                      | Goal of an automated bid (`bid[].strategy` `MAXIMIZE_SPEND` / `LOWEST_COST_*`): `CPA`, `CPC`, `VIEWABLE_CPM`, `CUSTOM_ALGO`, `CIVA`, `IVO_TEN`, `AV_VIEWED` or `REACH`, with the `BIDDING_STRATEGY_PERFORMANCE_GOAL_TYPE_` prefix.                                                                                                                                                                                            | Required for automated bids                         |
| `payload.customFields.integrationDetails`                                   | `integrationDetails`                                                                        | `integrationCode` and details.                                                                                                                                                                                                                                                                                                                                                                                                | Optional                                            |
| `payload.customFields.frequencyCap`                                         | `frequencyCap`                                                                              | No frequency cap. `frequency[]` covers limited caps.                                                                                                                                                                                                                                                                                                                                                                          | Optional (instead of `frequency[]`)                 |

**Can be updated:** name, status, pacing type, daily cap, frequency cap, budget segments and their dates, bid and optimization goal; the KPI and other DV360-only settings through `customFields`. **Fixed after create:** the budget unit (`lifeTime` or `lifeTimeImps`) and `customFields.insertionOrderType`.

### Line Item Fields

`"resource": "ad"`

| Standard Field                                     | DV360 Field                                                                                 | Meaning and Values                                                                                                                                                                                                                                                                                                                                                                                                          | Required                                                               |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `payload.accountId`                                | `advertiserId` (path)                                                                       | DV360 advertiser the line item belongs to. Used in every URL.                                                                                                                                                                                                                                                                                                                                                               | Required                                                               |
| `payload.adId`                                     | `lineItemId` (path)                                                                         | Existing line item. Returned by create.                                                                                                                                                                                                                                                                                                                                                                                     | For update, get, delete, activate, pause                               |
| `payload.adSetId`                                  | `insertionOrderId`                                                                          | Parent insertion order.                                                                                                                                                                                                                                                                                                                                                                                                     | Required on create                                                     |
| `payload.name`                                     | `displayName`                                                                               | Line item name.                                                                                                                                                                                                                                                                                                                                                                                                             | Required on create                                                     |
| `payload.status`                                   | `entityStatus`                                                                              | Always created as `DRAFT`; use `activate`. Update: `ACTIVE`, `PAUSED` or `ARCHIVED`.                                                                                                                                                                                                                                                                                                                                        | Optional                                                               |
| `payload.flight[].startDate` / `endDate`           | `flight.dateRange`                                                                          | Custom flight dates (`LINE_ITEM_FLIGHT_DATE_TYPE_CUSTOM`). Without dates the line item inherits the insertion order's flight.                                                                                                                                                                                                                                                                                               | Optional                                                               |
| `payload.startTime`                                | `flight.dateRange.startDate`                                                                | Alternative to `flight[].startDate`.                                                                                                                                                                                                                                                                                                                                                                                        | Optional                                                               |
| `payload.endTime`                                  | `flight.dateRange.endDate`                                                                  | Alternative to `flight[].endDate`.                                                                                                                                                                                                                                                                                                                                                                                          | Optional                                                               |
| `payload.budget[].lifeTime`                        | `budget.maxAmount`                                                                          | Line item budget in advertiser currency. One entry. Sets a `FIXED` allocation on create.                                                                                                                                                                                                                                                                                                                                    | Optional                                                               |
| `payload.budget[].maxImpressions`                  | `budget.maxAmount`                                                                          | Impression budget when the insertion order budget unit is `IMPRESSIONS`. Sets a `FIXED` allocation on create.                                                                                                                                                                                                                                                                                                               | Optional                                                               |
| `payload.budget[].dailyBudget`                     | `pacing.dailyMaxMicros`                                                                     | Daily spend cap; sets pacing period `DAILY`, and an `UNLIMITED` allocation on create when it is the only budget.                                                                                                                                                                                                                                                                                                            | Optional                                                               |
| `payload.budget[].dailyImps`                       | `pacing.dailyMaxImpressions`                                                                | Daily impression cap; sets pacing period `DAILY`.                                                                                                                                                                                                                                                                                                                                                                           | Optional                                                               |
| `payload.budget[].markup.type`                     | `partnerRevenueModel.markupType`                                                            | Partner revenue model: `CPM`, `MEDIA_COST_MARKUP` or `TOTAL_MEDIA_COST_MARKUP`.                                                                                                                                                                                                                                                                                                                                             | Required on create                                                     |
| `payload.budget[].markup.amount`                   | `partnerRevenueModel.markupAmount`                                                          | `CPM`: currency amount. Markups: percent.                                                                                                                                                                                                                                                                                                                                                                                   | Required on create                                                     |
| `payload.pacing.type`                              | `pacing.pacingType`                                                                         | `AHEAD`, `ASAP` or `EVEN`. The period follows the daily cap: `PACING_PERIOD_DAILY` with `budget[].dailyBudget` or `dailyImps`, otherwise `PACING_PERIOD_FLIGHT` on create.                                                                                                                                                                                                                                                  | Required on create                                                     |
| `payload.frequency[].maxImpressions`               | `frequencyCap.maxImpressions`                                                               | Impressions per window. One frequency entry only.                                                                                                                                                                                                                                                                                                                                                                           | Required on create, except Demand Gen (or `customFields.frequencyCap`) |
| `payload.frequency[].max` + `event`                | `frequencyCap.maxImpressions` / `maxViews`                                                  | `event` `IMPRESSIONS` (default) or `VIEWS`.                                                                                                                                                                                                                                                                                                                                                                                 | Optional                                                               |
| `payload.frequency[].timeUnit`                     | `frequencyCap.timeUnit`                                                                     | `LIFETIME`, `MONTHS`, `WEEKS`, `DAYS`, `HOURS`, `MINUTES`.                                                                                                                                                                                                                                                                                                                                                                  | Required with a cap                                                    |
| `payload.frequency[].timeUnitCount`                | `frequencyCap.timeUnitCount`                                                                | Number of time units in the window.                                                                                                                                                                                                                                                                                                                                                                                         | Optional (default 1)                                                   |
| `payload.bid[].strategy`                           | `bidStrategy.<kind>`                                                                        | `FIXED`, `MAXIMIZE_SPEND`, `LOWEST_COST_WITHOUT_CAP`, `LOWEST_COST_WITH_BID_CAP`, `PERFORMANCE_GOAL`, `COST_CAP`. One entry. DV360 requires a bid strategy on every line item, so `bid[]` is required on create; `FIXED` is used when strategy is left out. Automated bids need `customFields.bidStrategy.<kind>.performanceGoalType`. Demand Gen line items use `customFields.bidStrategy.demandGenBid` instead of bid\[]. | Required on create                                                     |
| `payload.bid[].amount`                             | `fixedBid.bidAmountMicros` / `maxAverageCpmBidAmountMicros` / `performanceGoalAmountMicros` | Fixed CPM bid, auto-bid CPM cap, or goal amount.                                                                                                                                                                                                                                                                                                                                                                            | Required for `FIXED`                                                   |
| `payload.creativeIds[]`                            | `creativeIds`                                                                               | Assigned creatives; this is how creatives are attached to a line item. The list sent replaces the line item's current creatives, so send every creative it should keep. DV360 does not allow creative changes on YouTube & Partners, mobile app inventory and out-of-home line items; for Demand Gen line items Google does not document it either way.                                                                     | Optional                                                               |
| `payload.app.androidPackageName`                   | `mobileApp.appId`                                                                           | Android app (Play store package) for app install line items.                                                                                                                                                                                                                                                                                                                                                                | Required for app install (one of the two)                              |
| `payload.app.iosAppStoreId`                        | `mobileApp.appId`                                                                           | iOS app (App Store ID) for app install line items.                                                                                                                                                                                                                                                                                                                                                                          | Required for app install (one of the two)                              |
| `payload.targeting.expansion.enabled`              | `targetingExpansion.enableOptimizedTargeting`                                               | Optimized targeting.                                                                                                                                                                                                                                                                                                                                                                                                        | Optional                                                               |
| `payload.customFields`                             | `LineItem` (any writable field)                                                             | Native DV360 LineItem fields for settings with no standard field, merged into the request body after the standard mapping; they win on conflict. Output-only fields are rejected. The rows below list the ones the connector expects; any other writable LineItem field can be sent the same way.                                                                                                                           | Optional                                                               |
| `payload.customFields.lineItemType`                | `lineItemType`                                                                              | `LINE_ITEM_TYPE_DISPLAY_DEFAULT`, `_DISPLAY_MOBILE_APP_INSTALL`, `_VIDEO_DEFAULT`, `_VIDEO_MOBILE_APP_INSTALL`, `_VIDEO_OVER_THE_TOP`, `_AUDIO_DEFAULT` or `_DEMAND_GEN`. Create only.                                                                                                                                                                                                                                      | Required on create                                                     |
| `payload.customFields.flight.flightDateType`       | `flight.flightDateType`                                                                     | Switch back to the insertion order's flight.                                                                                                                                                                                                                                                                                                                                                                                | Optional                                                               |
| `payload.customFields.budget.budgetAllocationType` | `budget.budgetAllocationType`                                                               | Overrides the allocation the connector derives (`FIXED` with an amount, `UNLIMITED` with only a daily cap).                                                                                                                                                                                                                                                                                                                 | Optional                                                               |
| `payload.customFields.pacing.pacingPeriod`         | `pacing.pacingPeriod`                                                                       | Overrides the period the connector derives from the daily cap.                                                                                                                                                                                                                                                                                                                                                              | Optional                                                               |
| `payload.customFields.bidStrategy`                 | `bidStrategy`                                                                               | Goal of an automated bid: `<kind>.performanceGoalType` (`CPA`, `CPC`, `VIEWABLE_CPM`, `CUSTOM_ALGO`, `CIVA`, `IVO_TEN`, `AV_VIEWED`, `REACH` with the `BIDDING_STRATEGY_PERFORMANCE_GOAL_TYPE_` prefix). Demand Gen: `demandGenBid`.                                                                                                                                                                                        | Required for automated bids                                            |
| `payload.customFields.conversionCounting`          | `conversionCounting`                                                                        | Conversion counting: `postViewCountPercentageMillis` (percent x 1,000) and `floodlightActivityConfigs` (`floodlightActivityId`, `postClickLookbackWindowDays`, `postViewLookbackWindowDays`).                                                                                                                                                                                                                               | Optional                                                               |
| `payload.customFields.containsEuPoliticalAds`      | `containsEuPoliticalAds`                                                                    | EU political advertising declaration.                                                                                                                                                                                                                                                                                                                                                                                       | Required by DV360 for EU                                               |
| `payload.customFields.excludeNewExchanges`         | `excludeNewExchanges`                                                                       | Exclude newly added exchanges.                                                                                                                                                                                                                                                                                                                                                                                              | Optional                                                               |
| `payload.customFields.optimizeFixedBidding`        | `optimizeFixedBidding`                                                                      | Optimize fixed bids.                                                                                                                                                                                                                                                                                                                                                                                                        | Optional                                                               |
| `payload.customFields.integrationDetails`          | `integrationDetails`                                                                        | `integrationCode` and details.                                                                                                                                                                                                                                                                                                                                                                                              | Optional                                                               |
| `payload.customFields.frequencyCap`                | `frequencyCap`                                                                              | No frequency cap. `frequency[]` covers limited caps.                                                                                                                                                                                                                                                                                                                                                                        | Optional (instead of `frequency[]`)                                    |

**Attaching creatives:** send `creativeIds` on create or update. The list replaces the line item's current creatives, so send every creative it should keep.

**Can be updated:** name, status, flight, budget, markup, pacing type, frequency cap, bid, creatives, app and targeting expansion; DV360-only settings through `customFields`. **Fixed after create:** the line item type (`customFields.lineItemType`) and its insertion order.

### Creative Fields

`"resource": "creative"`. Upload the file first as a creative asset.

| Standard Field                   | DV360 Field                     | Meaning and Values                                                                                                                                 | Required                     |
| -------------------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| `payload.accountId`              | `advertiserId` (path)           | DV360 advertiser the creative belongs to. Used in every URL.                                                                                       | Required                     |
| `payload.creativeId`             | `creativeId` (path)             | Existing creative. Returned by create.                                                                                                             | For update, get, delete      |
| `payload.name`                   | `displayName`                   | Creative name, max 240 bytes UTF-8.                                                                                                                | Required on create           |
| `payload.status`                 | `entityStatus`                  | Create: `ACTIVE` or `PAUSED`. Update: `ACTIVE`, `PAUSED` or `ARCHIVED` (archive before delete).                                                    | Optional (default `ACTIVE`)  |
| `payload.format.type`            | `creativeType`                  | `IMAGE`, `HTML5` or `VIDEO`. Cannot change after create; on update it is needed with `destination.linkUrl` or `creativeSizes`.                     | Required on create           |
| `payload.creativeSizes[].width`  | `dimensions.widthPixels`        | Width in pixels; one `creativeSizes` entry. Not sent for `VIDEO`.                                                                                  | Required for `IMAGE`/`HTML5` |
| `payload.creativeSizes[].height` | `dimensions.heightPixels`       | Height in pixels; one `creativeSizes` entry. Not sent for `VIDEO`.                                                                                 | Required for `IMAGE`/`HTML5` |
| `payload.image.assetId`          | `assets[].asset.mediaId`        | `assetId` from `creativeAsset` create.                                                                                                             | Required for `IMAGE`         |
| `payload.video.assetId`          | `assets[].asset.mediaId`        | `assetId` from `creativeAsset` create (the video).                                                                                                 | Required for `VIDEO`         |
| `payload.destination.linkUrl`    | `exitEvents[].url`              | Click-through URL.                                                                                                                                 | Required on create           |
| Set by the connector             | `hostingSource`                 | Creatives are hosted in DV360.                                                                                                                     | —                            |
| Set by the connector             | `assets[].role`                 | The uploaded file is the main asset.                                                                                                               | —                            |
| Set by the connector             | `exitEvents[].type` / `name`    | Default exit event; click tag name `clickTag` for HTML5 and video, unset for image.                                                                | —                            |
| `payload.customFields`           | `Creative` (any writable field) | Native DV360 Creative fields merged last. Output-only and immutable fields are rejected. An HTML5 creative takes its ZIP in `customFields.assets`. | Optional                     |
| `payload.customFields.assets`    | `assets[]`                      | The HTML5 ZIP (no standard field): the `assetId` from `creativeAsset` create as `asset.mediaId`, role `ASSET_ROLE_MAIN`.                           | Required for `HTML5`         |

**Can be updated:** name, status, size and click-through URL. When you change the size or the click-through URL, also send `format.type`. **Fixed after create:** the creative type and its file.

### Creative Asset Fields

`"resource": "creativeAsset"`. Each create uploads one file and gives back an `assetId` that a creative uses.

| `asset.type` | What it is                                             | Use the `assetId` in the creative as                            |
| ------------ | ------------------------------------------------------ | --------------------------------------------------------------- |
| `IMAGE`      | PNG, JPG or GIF, max 10 MB                             | `image.assetId`                                                 |
| `HTML5`      | A ZIP file, max 200 MB                                 | `customFields.assets[0].asset.mediaId` (role `ASSET_ROLE_MAIN`) |
| `VIDEO`      | MP4, MOV, WEBM and other DV360 video formats, max 1 GB | `video.assetId`                                                 |

| Standard Field                     | DV360 Field              | Meaning and Values                                                                                                                                      | Required                 |
| ---------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `payload.accountId`                | `advertiserId` (path)    | DV360 advertiser the asset is uploaded to. Assets belong to one advertiser.                                                                             | Required                 |
| `payload.asset.type`               | —                        | `IMAGE` (PNG, JPG, GIF, up to 10 MB), `HTML5` (ZIP, up to 200 MB) or `VIDEO` (MP4, MOV, WEBM and other DV360 formats, up to 1 GB). The file must match. | Required                 |
| `payload.asset.source`             | —                        | Where the file comes from. Only `url` (a public hosted file).                                                                                           | Optional (default `url`) |
| `payload.asset.details[].url`      | media part of the upload | Public http(s) URL of the file.                                                                                                                         | Required (one entry)     |
| `payload.asset.details[].fileName` | filename (metadata part) | Max 240 bytes UTF-8, with extension. Defaults to the URL's file name.                                                                                   | Optional                 |
| `payload.asset.name`               | —                        | Label returned in the reply.                                                                                                                            | Optional                 |

Creative assets cannot be read, listed, updated or deleted afterwards — keep the `assetId` from the answer. An asset belongs to one advertiser; upload the file again for another advertiser.

## Examples

### 1. Upload an HTML5 File

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "creativeAsset",
 "operation": "create",
 "idempotencyKey": "dv360-creativeasset-create-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "asset": {
   "type": "HTML5",
   "source": "url",
   "name": "Spring HTML5",
   "details": [
    {
     "url": "https://cdn.example.com/creatives/spring_300x250.zip"
    }
   ]
  }
 }
}
```

The answer:

```json
{
 "runId": "<runId>",
 "connectionId": "95258b7015d54008",
 "resource": "creativeAsset",
 "operation": "create",
 "operationKey": "CREATIVEASSET/CREATE",
 "correlationId": null,
 "pollUrl": "/v1/sync/runs/<runId>",
 "submittedAt": "<timestamp>",
 "executedAt": "<timestamp>",
 "durationMs": 0,
 "status": "SUCCESS",
 "result": {
  "assetId": "5000001",
  "accountId": "1234567",
  "asset": {
   "type": "HTML5",
   "name": "Spring HTML5",
   "url": "https://s0.2mdn.net/1234567/spring_300x250.zip",
   "details": [
    {
     "url": "https://cdn.example.com/creatives/spring_300x250.zip",
     "fileName": "spring_300x250.zip",
     "fileSize": 184320,
     "fileType": "zip"
    }
   ]
  }
 },
 "errors": null
}
```

The answer's `result.assetId` is your file's ID.

### 2. Create a Creative

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "creative",
 "operation": "create",
 "idempotencyKey": "dv360-creative-create-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "name": "Spring_300x250",
  "status": "ACTIVE",
  "format": {
   "type": "HTML5"
  },
  "creativeSizes": [
   {
    "width": 300,
    "height": 250
   }
  ],
  "destination": {
   "linkUrl": "https://brand.example/landing"
  },
  "customFields": {
   "assets": [
    {
     "asset": {
      "mediaId": "5000001"
     },
     "role": "ASSET_ROLE_MAIN"
    }
   ]
  }
 }
}
```

The answer's `result.creativeId` is your creative's ID. New creatives start with review status `PENDING_NOT_SERVABLE`.

### 3. Create a Campaign

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "campaign",
 "operation": "create",
 "idempotencyKey": "dv360-campaign-create-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "name": "Q4 Brand Awareness",
  "status": "PAUSED",
  "objective": "BRAND_AWARENESS",
  "startTime": "2027-01-01",
  "endTime": "2027-03-31",
  "budget": [
   {
    "lifeTime": 50000
   }
  ],
  "frequency": [
   {
    "maxImpressions": 3,
    "timeUnit": "DAYS",
    "timeUnitCount": 1
   }
  ],
  "customFields": {
   "campaignGoal": {
    "performanceGoal": {
     "performanceGoalType": "PERFORMANCE_GOAL_TYPE_CPM",
     "performanceGoalAmountMicros": "6500000"
    }
   }
  }
 }
}
```

The answer:

```json
{
 "runId": "<runId>",
 "connectionId": "95258b7015d54008",
 "resource": "campaign",
 "operation": "create",
 "operationKey": "CAMPAIGN/CREATE",
 "correlationId": null,
 "pollUrl": "/v1/sync/runs/<runId>",
 "submittedAt": "<timestamp>",
 "executedAt": "<timestamp>",
 "durationMs": 0,
 "status": "SUCCESS",
 "result": {
  "campaignId": "1000001",
  "accountId": "1234567",
  "name": "Q4 Brand Awareness",
  "status": "PAUSED",
  "objective": "BRAND_AWARENESS",
  "startTime": "2027-01-01",
  "endTime": "2027-03-31",
  "budget": [
   {
    "lifeTime": 50000
   }
  ],
  "frequency": [
   {
    "maxImpressions": 3,
    "timeUnit": "DAYS",
    "timeUnitCount": 1
   }
  ],
  "customFields": {
   "campaignGoal": {
    "campaignGoalType": "CAMPAIGN_GOAL_TYPE_BRAND_AWARENESS",
    "performanceGoal": {
     "performanceGoalType": "PERFORMANCE_GOAL_TYPE_CPM",
     "performanceGoalAmountMicros": "6500000"
    }
   },
   "campaignBudgets": [
    {
     "displayName": "Budget 1",
     "budgetUnit": "BUDGET_UNIT_CURRENCY",
     "budgetAmountMicros": "50000000000",
     "dateRange": {
      "startDate": {
       "year": 2027,
       "month": 1,
       "day": 1
      },
      "endDate": {
       "year": 2027,
       "month": 3,
       "day": 31
      }
     },
     "externalBudgetSource": "EXTERNAL_BUDGET_SOURCE_NONE"
    }
   ]
  },
  "updatedTime": "2026-11-02T10:00:00.000Z"
 },
 "errors": null
}
```

The campaign gets one campaign budget of 50,000 for its planned dates. The answer shows it under `result.customFields.campaignBudgets` with the `budgetId` DV360 gave it.

### 4. Create an Insertion Order

Two budget segments, even pacing, fixed bid:

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "adset",
 "operation": "create",
 "idempotencyKey": "dv360-insertionorder-create-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "campaignId": "1000001",
  "name": "Q4 Display IO",
  "pacing": {
   "type": "EVEN"
  },
  "frequency": [
   {
    "maxImpressions": 5,
    "timeUnit": "WEEKS",
    "timeUnitCount": 1
   }
  ],
  "bid": [
   {
    "strategy": "FIXED",
    "amount": 3
   }
  ],
  "budget": [
   {
    "lifeTime": 30000
   },
   {
    "lifeTime": 20000
   }
  ],
  "flight": [
   {
    "startDate": "2027-01-01",
    "endDate": "2027-01-31"
   },
   {
    "startDate": "2027-02-01",
    "endDate": "2027-03-31"
   }
  ],
  "optimization": {
   "goal": "BRAND_AWARENESS"
  },
  "customFields": {
   "insertionOrderType": "RTB",
   "kpi": {
    "kpiType": "KPI_TYPE_CPM",
    "kpiAmountMicros": "4000000"
   }
  }
 }
}
```

The insertion order is created as `DRAFT`.

### 5. Create a Line Item

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "ad",
 "operation": "create",
 "idempotencyKey": "dv360-lineitem-create-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "adSetId": "2000001",
  "name": "Q4 Display LI",
  "flight": [
   {
    "startDate": "2027-01-01",
    "endDate": "2027-01-31"
   }
  ],
  "budget": [
   {
    "lifeTime": 10000,
    "markup": {
     "type": "TOTAL_MEDIA_COST_MARKUP",
     "amount": 10
    }
   }
  ],
  "pacing": {
   "type": "EVEN"
  },
  "frequency": [
   {
    "maxImpressions": 3,
    "timeUnit": "DAYS",
    "timeUnitCount": 1
   }
  ],
  "bid": [
   {
    "strategy": "FIXED",
    "amount": 4
   }
  ],
  "customFields": {
   "lineItemType": "LINE_ITEM_TYPE_DISPLAY_DEFAULT",
   "containsEuPoliticalAds": "DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING"
  }
 }
}
```

The line item is created as `DRAFT`.

### 6. Attach Creatives

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "ad",
 "operation": "update",
 "idempotencyKey": "dv360-lineitem-update-creatives-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "adId": "3000001",
  "creativeIds": [
   "4000001",
   "4000002",
   "4000003"
  ]
 }
}
```

The answer:

```json
{
 "runId": "<runId>",
 "connectionId": "95258b7015d54008",
 "resource": "ad",
 "operation": "update",
 "operationKey": "ADS/UPDATE",
 "correlationId": null,
 "pollUrl": "/v1/sync/runs/<runId>",
 "submittedAt": "<timestamp>",
 "executedAt": "<timestamp>",
 "durationMs": 0,
 "status": "SUCCESS",
 "result": {
  "adId": "3000001",
  "accountId": "1234567",
  "campaignId": "1000001",
  "adSetId": "2000001",
  "name": "Q4 Display LI",
  "status": "PAUSED",
  "flight": [
   {
    "startDate": "2027-01-01",
    "endDate": "2027-01-31"
   }
  ],
  "budget": [
   {
    "lifeTime": 10000,
    "markup": {
     "type": "TOTAL_MEDIA_COST_MARKUP",
     "amount": 10
    }
   }
  ],
  "pacing": {
   "type": "EVEN"
  },
  "creativeIds": [
   "4000001",
   "4000002",
   "4000003"
  ],
  "frequency": [
   {
    "maxImpressions": 3,
    "timeUnit": "DAYS",
    "timeUnitCount": 1
   }
  ],
  "bid": [
   {
    "strategy": "MAXIMIZE_SPEND",
    "amount": 8
   }
  ],
  "customFields": {
   "flight": {
    "flightDateType": "LINE_ITEM_FLIGHT_DATE_TYPE_CUSTOM",
    "dateRange": {
     "startDate": {
      "year": 2027,
      "month": 1,
      "day": 1
     },
     "endDate": {
      "year": 2027,
      "month": 1,
      "day": 31
     }
    }
   },
   "budget": {
    "budgetAllocationType": "LINE_ITEM_BUDGET_ALLOCATION_TYPE_FIXED",
    "maxAmount": "10000000000"
   },
   "pacing": {
    "pacingType": "PACING_TYPE_EVEN",
    "pacingPeriod": "PACING_PERIOD_FLIGHT"
   },
   "partnerRevenueModel": {
    "markupType": "PARTNER_REVENUE_MODEL_MARKUP_TYPE_TOTAL_MEDIA_COST_MARKUP",
    "markupAmount": "10000"
   },
   "bidStrategy": {
    "maximizeSpendAutoBid": {
     "maxAverageCpmBidAmountMicros": "8000000",
     "performanceGoalType": "BIDDING_STRATEGY_PERFORMANCE_GOAL_TYPE_CPC"
    }
   },
   "lineItemType": "LINE_ITEM_TYPE_DISPLAY_DEFAULT",
   "containsEuPoliticalAds": "DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING"
  },
  "updatedTime": "2026-11-02T10:10:00.000Z"
 },
 "errors": null
}
```

These three creatives replace any creatives the line item had.

### 7. Turn It On

When you are ready, activate the insertion order, then each line item (each one separately):

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "adset",
 "operation": "activate",
 "idempotencyKey": "dv360-insertionorder-activate-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "adSetId": "2000001"
 }
}
```

### 8. Change a Line Item Bid

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "ad",
 "operation": "update",
 "idempotencyKey": "dv360-lineitem-update-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "adId": "3000001",
  "bid": [
   {
    "strategy": "MAXIMIZE_SPEND",
    "amount": 8
   }
  ],
  "customFields": {
   "bidStrategy": {
    "maximizeSpendAutoBid": {
     "performanceGoalType": "BIDDING_STRATEGY_PERFORMANCE_GOAL_TYPE_CPC"
    }
   }
  }
 }
}
```

Only the fields you send are changed. The automated bid's goal type has no standard field, so it goes in `customFields.bidStrategy`.

### 9. Archive and Delete

DV360 deletes only archived objects. First archive:

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "campaign",
 "operation": "update",
 "idempotencyKey": "dv360-campaign-archive-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "campaignId": "1000001",
  "status": "ARCHIVED"
 }
}
```

Then delete:

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "campaign",
 "operation": "delete",
 "idempotencyKey": "dv360-campaign-delete-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "campaignId": "1000001"
 }
}
```

Delete is permanent. Insertion orders, line items and creatives work the same way.

### 10. Change a Campaign Budget

```json
{
 "connectionId": "95258b7015d54008",
 "resource": "campaign",
 "operation": "update",
 "idempotencyKey": "dv360-campaign-update-001",
 "waitForResult": true,
 "payload": {
  "accountId": "1234567",
  "campaignId": "1000001",
  "name": "Q4 Brand Awareness (v2)",
  "budget": [
   {
    "lifeTime": 60000
   }
  ]
 }
}
```

MadConnect reads the campaign first, so the existing campaign budget keeps its `budgetId` and takes the new amount (60,000). A `budget[]` entry beyond the existing budgets adds a new campaign budget.

## Errors

When something goes wrong, the answer has `"status": "FAILED"` and an `errors` list.

MadConnect stopped the request — something is missing or not allowed. Nothing was sent to DV360. Fix what `details.errorMessage` says (`result` is null and there is no `platformResponse`):

```json
{
 "errorCode": "VALIDATION_ERROR",
 "message": "Request validation failed",
 "category": "VALIDATION_ERROR",
 "isRetryable": false,
 "details": {
  "errorMessage": "payload contains unsupported fields: adId."
 },
 "subErrors": []
}
```

DV360 refused the request (`result` is null; DV360's full answer is in `platformResponse`):

```json
{
 "errorCode": "API_001",
 "message": "API request failed",
 "category": "DESTINATION_ERROR",
 "isRetryable": false,
 "details": {
  "errorMessage": "Request contains an invalid argument. | campaign.campaign_flight.planned_dates.start_date: Start date must not be in the past."
 },
 "subErrors": [
  {
   "clientCode": "INVALID_ARGUMENT",
   "clientMessage": "Request contains an invalid argument. | campaign.campaign_flight.planned_dates.start_date: Start date must not be in the past."
  }
 ]
}
```

| `errorCode`        | Meaning                                                                                   | Try again?                                                                                                     |
| ------------------ | ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `VALIDATION_ERROR` | MadConnect refused the request before calling DV360 (reason in `details.errorMessage`)    | No — fix the request                                                                                           |
| `API_001`          | DV360 refused the request (reason in `details.errorMessage`, DV360's code in `subErrors`) | Only when `isRetryable` is true (for example `RESOURCE_EXHAUSTED`) — wait and retry; otherwise fix the request |

Common DV360 codes:

| Code                  | Meaning                                                                          | What to do                                                                    |
| --------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `INVALID_ARGUMENT`    | A value DV360 does not accept (the field is named after the `\|` in the message) | Fix that field, for example a start date in the past                          |
| `FAILED_PRECONDITION` | Delete before archiving                                                          | Update status to `ARCHIVED`, then delete                                      |
| `PERMISSION_DENIED`   | No access to this advertiser                                                     | Give the signed-in Google account a role on the advertiser; check `accountId` |
| `NOT_FOUND`           | Not found                                                                        | Check the ID and that it belongs to `accountId`                               |
| `RESOURCE_EXHAUSTED`  | Too many requests (DV360 quota)                                                  | Wait a little and try again                                                   |
| `UNAVAILABLE`         | DV360 is briefly unavailable                                                     | Try again later                                                               |

Common MadConnect messages:

| Message                                                                      | What to do                                                                                        |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `payload` contains unsupported fields                                        | Use the field names in the Data Dictionary for that resource and action                           |
| … is not one of \[…]                                                         | Use one of the listed values; enums are upper case (`BRAND_AWARENESS`, `EVEN`, `DAYS`)            |
| A new campaign budget needs the campaign `startTime` and `endTime`           | Send `startTime` and `endTime` (or `flight[]` dates) with `budget[]`                              |
| `budget[0]` needs dates                                                      | Give insertion order budget segment i the dates of `flight[i]`, or send `startTime` and `endTime` |
| DV360 campaign create needs `customFields.campaignGoal.performanceGoal`      | Send the performance goal in `customFields.campaignGoal.performanceGoal`                          |
| DV360 adset create needs `customFields.kpi`                                  | Send the KPI in `customFields.kpi`                                                                |
| DV360 ad create needs `customFields.lineItemType`                            | Send the line item type in `customFields.lineItemType`                                            |
| `bid[].strategy` needs `customFields.bidStrategy.<kind>.performanceGoalType` | Send the automated bid's goal type in `customFields.bidStrategy`                                  |
| `format.type` `IMAGE` takes `image.assetId`                                  | Send the asset block that matches `format.type`                                                   |
| `creativeSizes` are not sent for `VIDEO` creatives                           | Leave out `creativeSizes` for video; DV360 reads the size from the file                           |
| `asset.type` `IMAGE` needs a png/jpg/gif file                                | The file at the URL must match `asset.type`                                                       |
| DV360 allows at most … bytes                                                 | Use a smaller file (image 10 MB, ZIP 200 MB, video 1 GB)                                          |

## Additional Considerations

* **Created as `DRAFT`:** insertion orders and line items are always created as `DRAFT`. Activate the insertion order and then each line item when their creatives are in place. Campaigns and creatives take `ACTIVE` or `PAUSED` on create.
* **Delete needs archive first:** DV360 deletes only archived objects, and delete is permanent. Update the status to `ARCHIVED`, then delete. Use `pause` if you may need it again.
* **Dates:** a campaign's start date must be today or later. DV360 keeps only the calendar date.
* **Budgets:** campaigns have no daily budget in DV360; set daily caps on the insertion order or line item (`budget[].dailyBudget` or `budget[].dailyImps`). A campaign or insertion order `budget[]` can hold several entries; line item budget, flight, bid and frequency take one entry.
* **Attaching creatives replaces the list:** `creativeIds` on a line item replaces its creatives. Send every creative it should keep, and do not change the same line item's creatives elsewhere at the same time.
* **Targeting:** only `targeting.expansion.enabled` (DV360 optimized targeting) is mapped. Geo, audience, device and schedule targeting are not managed by this connector; set them in DV360.
* **Read-only line items:** YouTube & Partners, mobile app inventory and out-of-home line items cannot be created or updated through the DV360 API.
* **Creative review:** new creatives start as `PENDING_NOT_SERVABLE` and serve only once DV360 approves them. Read the status with `get` on the creative.
* **Files:** creative asset files are downloaded from public URLs; files behind a login cannot be fetched. HTML5 creatives use the click tag name `clickTag`.
* **Not supported:** targeting and audiences (managed in DV360), YouTube & Partners line items, and reading, listing or deleting uploaded assets.

For more information, see the official [Display & Video 360 API documentation](https://developers.google.com/display-video/api/reference/rest/v4).

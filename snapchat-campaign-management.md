---
tags:
  - agentic-enabled
  - campaign-creation-trafficking
---

# Snapchat - Campaign Management

{% hint style="info" %}
**Agentic Enabled** — run this connector from AI agents in Claude, ChatGPT and Gemini, or directly through the MadConnect Sync API.
{% endhint %}

MadConnect connects to the Snapchat Marketing API, letting you create and manage Snapchat ads — campaigns, ad squads, ads, creatives and creative assets (images, videos and more) — by sending simple requests in MadConnect's standard format. MadConnect turns each request into the right Snapchat call and gives you back a clear answer.

**How this connector works:** this is a synchronous, request-driven connector — not a scheduled batch sync. You send one request, MadConnect calls Snapchat immediately, and you get an answer back in the same response. Customers drive it either through the MadConnect Sync API directly, or through an AI agent (Claude, ChatGPT or Gemini) acting on their behalf. The MadConnect UI is only used once, to save your Snapchat credentials and create the API (Sync) connection — after that, everything runs through requests, not through clicking around a UI.

## Connector Overview

| **Field**         | **Description**                                                                                                                                 |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type    | Destination                                                                                                                                     |
| Data Type         | Campaign management                                                                                                                             |
| Description       | Create, read, update, pause, activate and delete Snapchat campaigns, ad squads, ads, creatives and creative assets                              |
| Primary Use Case  | Launching and managing Snapchat ads from your own tools, using one standard format for all ad platforms                                         |
| Supported Actions | Create, Get, List, Update, Activate, Pause, Delete (see [Supported Actions](snapchat-campaign-management.md#supported-actions) for each object) |
| Connection Mode   | Synchronous                                                                                                                                     |
| How You Use It    | MadConnect Sync API, or AI agents in Claude, ChatGPT and Gemini                                                                                 |
| API Version       | Snapchat Marketing API v1                                                                                                                       |

## Prerequisites

### Authentication

This connector uses OAuth. You sign in with your Snapchat account through MadConnect and approve access — no manual key entry is needed.

If your team has been given Snapchat tokens directly, you can tick **Allow me to enter the tokens manually** and paste them instead. These tokens must come from a Snapchat app approved with the **snapchat-marketing-api** scope — otherwise Snapchat refuses the requests.

### Access Requirements

* A Snapchat Business account with access to the target **ad account**
* A role on that ad account that allows creating and editing ads
* To run ads live: a payment method on the Snapchat organization, and Snapchat's review approval of each ad
* Your MadConnect API access (the Sync API address and your MadConnect token)

### Know These Before Configuring

| **You need**      | **What it is**                             | **When you need it**         |
| ----------------- | ------------------------------------------ | ---------------------------- |
| Ad account ID     | The Snapchat ad account your ads belong to | Always                       |
| Public Profile ID | Your brand's public profile on Snapchat    | To create creatives          |
| Pixel ID          | The Snap Pixel on your website             | Only for website sales goals |
| Snap App ID       | Your app, registered in Snapchat           | Only for app goals           |
| Connection ID     | Your MadConnect connection to Snapchat     | Sent with every request      |

### Steps to Find Your Snapchat IDs

1. Sign in at [ads.snapchat.com](https://ads.snapchat.com)
2. **Ad account ID:** open the account menu → **Ad Accounts** → select your account. The ID is shown in the account details.
3. **Public Profile ID:** go to **Public Profiles** and open your profile.
4. **Pixel ID:** go to **Events Manager** → select your pixel.
5. **Snap App ID:** go to **Business Settings** → **Apps** → select your app.

Keep these ready before you start sending requests.

## One-Time Setup

The MadConnect UI is only needed once, to connect your Snapchat account and create the API (Sync) connection. After that, every day-to-day action — creating, reading, updating, activating, pausing or deleting campaigns, ad squads, ads, creatives and creative assets — happens through requests, not through the UI.

**Connect Your Snapchat Account**

\[confirm: setup path is "Connections → My Connectors" (as in the source spec) rather than "My Platforms" (used by some other MadConnect connector docs) — confirm the current path for this connector before publishing]

* Go to **Connections → My Connectors → Snapchat (Ads Campaign)**
* Open the **Configuration** tab
* Under **Connect to Snapchat Account**, click the button and sign in with Snapchat, then approve access
* When it's done, the button shows **Connected - Click to Reconnect**
* Click **Save**

If your Snapchat login ever expires, come back here and click **Connected - Click to Reconnect**.

**Create the Connection**

1. Go to **Connections → Create Connection**
2. **Select Source:** choose **API (Sync)**. No source configuration is needed. Click **Next**
3. **Select Destination:** choose **Snapchat (Ads Campaign)**
   * Under **Destination Credentials**, pick your saved configuration (for example **My Configuration**)
   * No destination configuration is needed
   * Click **Next**
4. **Review:** enter a clear **Connection Name** (for example `sync_api_to_snapchat_campaign`), check the source and destination, then click **Save Connection**

**Note the Connection ID**

* Open **My Connections** and copy the ID of your new connection. You send it as `connectionId` in every request.

**Start Sending Requests**

* Send requests to the MadConnect Sync API (see [How to Send a Request](snapchat-campaign-management.md#how-to-send-a-request))
* Everything you create starts **PAUSED** (even if you send ACTIVE), so nothing spends money until you **activate** it

## Object Model

How Snapchat ads are organized:

```
Ad account
 └── Campaign       your goal and total budget
      └── Ad Squad  who sees the ads, when, and how much to spend
           └── Ad   the ad people see (it uses a creative)

Creative            what people see: image or video, headline, button
Creative asset      the files and items a creative uses
                     (image, video, playable, lead form, disclaimer)
```

**Build in this order:**

1. **Creative assets** — upload your image or video (you get an `assetId`)
2. **Creative** — the ad's look, using the `assetId` (you get a `creativeId`)
3. **Campaign** — you get a `campaignId`
4. **Ad Squad** — inside the campaign (you get an `adSetId`)
5. **Ad** — inside the ad squad, using the `creativeId`

Each step gives you an ID that you use in the next step. A creative can be used in many ads.

## Supported Actions

| **Action**       | **Campaign** | **Ad Squad** | **Ad** | **Creative**  | **Creative Asset** |
| ---------------- | ------------ | ------------ | ------ | ------------- | ------------------ |
| create           | ✅            | ✅            | ✅      | ✅             | ✅                  |
| get              | ✅            | ✅            | ✅      | ✅             | ✅                  |
| list             | ✅            | ✅            | ✅      | ✅             | ✅                  |
| update           | ✅            | ✅            | ✅      | ✅             | ❌                  |
| activate / pause | ✅            | ✅            | ✅      | ❌ (no status) | ❌                  |
| delete           | ✅            | ✅            | ✅      | ✅             | ❌                  |

* **pause** stops something; you can turn it on again with **activate**
* **delete** removes it forever — Snapchat cannot undo it
* **update** changes only the fields you send — but not the status: update refuses status; use **activate** or **pause** for that

### What Delete Removes

Deleting a campaign or ad squad also deletes everything inside it. Snapchat does not ask you to delete those items first.

| **You delete** | **Also deleted**                                                                               | **Not deleted**                                      |
| -------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Campaign       | Its ad squads and their ads                                                                    | Creatives and creative assets                        |
| Ad squad       | Its ads                                                                                        | The campaign, creatives and creative assets          |
| Ad             | Nothing                                                                                        | The ad squad, campaign, creative and creative assets |
| Creative       | Nothing. Refused while any ad still uses it, even a paused ad (E36149). Delete those ads first | Creative assets                                      |
| Creative asset | Cannot be deleted. Snapchat has no delete for creative assets                                  | —                                                    |

### IDs Each Action Needs

| **Action**       | **Campaign**           | **Ad Squad**            | **Ad**                           | **Creative**           | **Creative Asset**                               |
| ---------------- | ---------------------- | ----------------------- | -------------------------------- | ---------------------- | ------------------------------------------------ |
| create           | accountId              | campaignId              | adSetId                          | accountId              | accountId                                        |
| get              | campaignId             | adSetId                 | adId                             | creativeId             | assetId (+ asset.type for lead form, disclaimer) |
| list             | accountId              | accountId or campaignId | accountId, campaignId or adSetId | accountId              | accountId (+ asset.type)                         |
| update           | accountId + campaignId | campaignId + adSetId    | adSetId + adId                   | accountId + creativeId | —                                                |
| activate / pause | accountId + campaignId | campaignId + adSetId    | adSetId + adId                   | —                      | —                                                |
| delete           | campaignId             | adSetId                 | adId                             | creativeId             | —                                                |

The ID pairs must belong together: the ad squad must be inside that campaign, and the ad inside that ad squad. Otherwise Snapchat answers "not found".

## How to Send a Request

Send every request to:

```
POST <MadConnect Sync API address>/gateway/v1/sync/execute
```

with your MadConnect token in the headers. Add the header `rawResponse: true` if you also want Snapchat's original answer back (see [Response](snapchat-campaign-management.md#response) below). The body always looks like this:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "summer-campaign-001",
  "waitForResult": true,
  "payload": { "...": "the details" }
}
```

| **Field**      | **What to put**                                                                                                                             | **Required** |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| connectionId   | Your connection ID                                                                                                                          | Yes          |
| resource       | `campaign`, `adset` (ad squad), `ad`, `creative` or `creativeAsset`                                                                         | Yes          |
| operation      | `create`, `get`, `list`, `update`, `activate`, `pause` or `delete`                                                                          | Yes          |
| idempotencyKey | A new unique name for each request (letters, numbers, `- _ . :`). Sending the same key again returns the same result and does nothing twice | Yes          |
| waitForResult  | `true` = wait for the answer, `false` = get the answer later                                                                                | Recommended  |
| correlationId  | Your own tracking ID                                                                                                                        | No           |
| payload        | The details of what you want (see the [Data Dictionary](snapchat-campaign-management.md#data-dictionary) below)                             | Yes          |

Note: the ad squad resource is `adset`, and the ad resource is `ad`.

### Long Requests

With `"waitForResult": true`, MadConnect waits up to about 25 seconds. If it takes longer (for example a large video upload), or if you sent `false`, you get:

```json
{ "runId": "de686eda-cc07-4e25-9fc5-fea9182b2d87", "status": "PENDING" }
```

Ask for the result with:

```
GET <MadConnect Sync API address>/gateway/v1/sync/runs/de686eda-cc07-4e25-9fc5-fea9182b2d87
```

PENDING or RUNNING — ask again in a few seconds. SUCCESS or FAILED — done. TIMEOUT — it took too long; try again.

### Lists, Page by Page

Send `pageSize`. It goes to Snapchat as is: Snapchat allows 1 to 1100; for anything else you get Snapchat's own error (E2726). If you leave it out, Snapchat sends every record in one answer (no next page):

```json
"payload": { "accountId": "22225ba6-7559-4000-9663-bace8adff5f2", "pageSize": 50 }
```

The answer holds the records plus `nextPageToken` and `hasMore`. For the next page, send the same request with `"pageToken": "<nextPageToken>"`. Stop when `hasMore` is false.

Optional for campaigns, ad squads and ads (under `customFields`): `sort` (`updated_at-desc` or `created_at-desc`) **or** `readDeletedEntities` (`true`) — not both. For creatives: `sort`, and filters `format.adType` and `review.status`.

With `accountId`, a list returns everything in the ad account. To list less:

* Ad squads of one campaign: send `campaignId`.
* Ads of one campaign: send `campaignId`. Ads of one ad squad: send `adSetId`. If both are sent, `adSetId` is used (the smaller list).

`accountId` is not needed when `campaignId` or `adSetId` is sent. A list with none of them is refused.

### About customFields

Most settings have a standard MadConnect name (like `payload.name` or `payload.budget[].dailyBudget`). A few Snapchat-only settings go under `payload.customFields`, written in **camelCase** — for example Snapchat's `placement_v2.config` becomes `customFields.placementV2.config`. MadConnect turns it back into Snapchat's name. An unknown name is refused with a clear message.

### OpenAPI Specification

Every request and every reply is also described in an OpenAPI 3.1 file (`snapchat_campaign_universal_openapi_spec.yaml`). `resource` and `operation` choose the action, and the file explains each field: what it means on Snapchat, its allowed values, its limits and its "required only if…" rules. Each rule says who checks it. Rules checked by MadConnect are checked before anything is sent to Snapchat (for example, an ad squad takes a daily **or** a lifetime budget, not both); when one does not match, `details.errorMessage` says what to fix in plain words. All other rules are checked by Snapchat, and Snapchat's own error message is returned in `details.errorMessage` (for example `E2006`: missing headline when an `APP_INSTALL` creative has no headline). You can also check a request against the file yourself before sending it.

## Using This Connector from an AI Agent

Once agent access is set up on your MadConnect account, Claude, ChatGPT and Gemini can run this connector's actions — create, get, list, update, activate, pause and delete — through your API (Sync) connection, so you can manage Snapchat campaigns by asking in plain language instead of writing requests by hand. \[confirm: link to MadConnect's agent-access page]

Example prompts:

* "Create a paused Snapchat campaign called Summer Sale with a $50 daily budget"
* "List all my active Snapchat ad squads in account 22225ba6-7559-4000-9663-bace8adff5f2"
* "Pause the ad squad called US 18-34 and tell me its current budget"

Because everything you create always starts **PAUSED** — even if ACTIVE is requested — an agent can safely build out a full campaign (creative, campaign, ad squad and ad) without anything going live. Nothing spends money until a person reviews it and activates it.

## Response

### The Answer You Get Back

```json
{
  "runId": "731e01a6-8dd9-4aa0-8b0f-4685821b2d0f",
  "status": "SUCCESS",
  "result": { "campaignId": "6b2f1c3e-…", "name": "Summer Sale", "status": "PAUSED" },
  "platformResponse": { "...": "Snapchat's answer, unchanged (only with the rawResponse: true header, or when Snapchat refused)" },
  "errors": null
}
```

| **Part**         | **Meaning**                                                                                                                                                                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| status           | `SUCCESS` or `FAILED` — check this first                                                                                                                                                                                                             |
| result           | The object in MadConnect's standard field names, including its ID (`campaignId`, `adSetId`, `adId`, `creativeId` or `assetId`). On delete, the ID that was deleted. `null` when the request failed                                                   |
| platformResponse | Snapchat's own answer, exactly as it came. **Always included when Snapchat refused the request.** On success, only when the request sends the header `rawResponse: true`. Never included when MadConnect stopped the request before calling Snapchat |
| errors           | `null` on success; when the request failed, the list of reasons (see [Errors](snapchat-campaign-management.md#errors))                                                                                                                               |
| runId, pollUrl   | The ID of this request, and where to fetch the result again                                                                                                                                                                                          |

* Money comes back in normal amounts (50 means 50.00)
* Times come back in UTC (ending in Z)
* Snapchat details that have no standard name come back under `customFields`
* Read options you send (`customFields.readDeletedEntities`, `customFields.sort`) are not repeated in the answer
* If Snapchat adds warnings to a request that worked (for example, ad squad dates outside the campaign), they are in the object's `customFields.subRequestWarnings` as a list of `code` and `message`

### Fields Only in the Answer

Most fields come back under the same name you send them with. These are only ever in the answer (never sent in a request):

| **Resource**   | **Field**                      | **Snapchat field**                       | **Meaning**                                                                                                                   |
| -------------- | ------------------------------ | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Creative       | processingStatus               | packaging\_status                        | Whether Snapchat has finished preparing the creative (e.g. SUCCESS)                                                           |
| Creative       | secondaryId                    | semantic\_id                             | A second ID Snapchat gives the creative                                                                                       |
| Creative       | review.status / review.details | review\_status / review\_status\_details | Snapchat's review result (e.g. PENDING\_REVIEW, DISAPPROVED) and the reasons. `review.status` can also filter a creative list |
| Creative asset | status                         | media\_status                            | PENDING\_UPLOAD until the file is uploaded, then READY                                                                        |

## Data Dictionary

All money is sent in normal amounts (50 = 50.00 in your ad account's currency). Dates use the format `2026-11-01T00:00:00.000-07:00`. Include your time zone (like `-07:00`); a date without one is taken as UTC.

**Money is in normal amounts, not micro-currency.** Snapchat's own API uses micro-currency (1.00 = 1,000,000 micro); MadConnect converts for you. Send `20` for 20.00 — do **not** send `20000000`. A micro value would be read as a normal amount: `2000000` means a budget of 2,000,000.00. Amounts come back in normal amounts too.

### Campaign Fields

`"resource": "campaign"`

| **Standard Field**                                          | **Snapchat Field**                              | **Meaning and Values**                                                                                                                                 | **Required**               |
| ----------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------- |
| payload.accountId                                           | ad\_account\_id                                 | Your ad account ID                                                                                                                                     | Yes (create, list, update) |
| payload.campaignId                                          | id                                              | Which campaign                                                                                                                                         | For get, update, delete    |
| payload.name                                                | name                                            | Any text, max 375 characters                                                                                                                           | Yes                        |
| payload.status                                              | status                                          | ACTIVE or PAUSED. On create it is always PAUSED, even if you send ACTIVE (no error); use **activate** / **pause** to change it (update refuses status) | No                         |
| payload.objective                                           | objective\_v2\_properties.objective\_v2\_type   | AWARENESS\_AND\_ENGAGEMENT, SALES, TRAFFIC, APP\_PROMOTION, LEADS                                                                                      | Recommended                |
| payload.startTime                                           | start\_time                                     | When it starts. Not in the past                                                                                                                        | Yes                        |
| payload.endTime                                             | end\_time                                       | When it ends. After the start                                                                                                                          | No                         |
| payload.buyingType                                          | buy\_model                                      | AUCTION (default) or RESERVED. A Smart Budget campaign must send AUCTION (left out, Snapchat answers E2797). Cannot change later                       | No                         |
| payload.budget\[].dailyBudget                               | daily\_budget\_micro                            | Budget per day. Minimum 20 in your ad account's currency (e.g. $20, £20, 20 kr). One budget only                                                       | No                         |
| payload.budget\[].lifeTime                                  | lifetime\_spend\_cap\_micro                     | Total budget. Minimum 20 in your ad account's currency. Not with RESERVED                                                                              | No                         |
| payload.app.applicationId                                   | mobile\_app\_properties.mobile\_app\_id         | Snap App ID (app campaigns). Cannot change later                                                                                                       | No                         |
| payload.app.optimizationType                                | mobile\_app\_properties.app\_optimization\_type | SKAN, UNIFIED, UNIFIED\_WITH\_SKAN\_MEASURE                                                                                                            | No                         |
| payload.attribution.iosSkanEnabled                          | mobile\_app\_properties.skad\_network\_status   | true = use Apple's iOS measurement                                                                                                                     | No                         |
| payload.app.iosAppStoreId                                   | measurement\_spec.ios\_app\_id                  | Apple App Store ID, numbers only                                                                                                                       | No                         |
| payload.app.androidPackageName                              | measurement\_spec.android\_app\_url             | Android package name, e.g. com.example.app                                                                                                             | No                         |
| payload.catalog.productCatalogId                            | product\_properties.catalog\_id                 | Product catalog (product ads). Cannot change later                                                                                                     | No                         |
| payload.customFields.objectiveV2Properties.promotionType    | objective\_v2\_properties.promotion\_type       | APP\_INSTALL, APP\_REENGAGEMENT, PROMOTE\_PLACES, PROMOTE\_SHOWS                                                                                       | No                         |
| payload.customFields.regulations.restrictedDeliverySignals  | regulations.restricted\_delivery\_signals       | true for housing, credit or job ads (the account must allow it)                                                                                        | No                         |
| payload.customFields.regulations.candidateBallotInformation | regulations.candidate\_ballot\_information      | Political ad information (some US states)                                                                                                              | No                         |
| payload.customFields.reservedType                           | reserved\_type                                  | REACH\_AND\_FREQUENCY (only with RESERVED)                                                                                                             | No                         |

**Smart Budget** — one campaign budget that Snapchat shares across all ad squads:

| **Standard Field**                                                                                                                                                                                                       | **Snapchat Field**                                  | **Meaning and Values**                                                                                                  | **Required**         |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------- |
| payload.pacing.level                                                                                                                                                                                                     | pacing\_level                                       | CAMPAIGN = Smart Budget. AD\_SQUAD = normal (default)                                                                   | No                   |
| payload.bid\[].strategy                                                                                                                                                                                                  | shared\_properties.shared\_ad\_squad\_bid\_strategy | AUTO\_BID, LOWEST\_COST\_WITH\_MAX\_BID, TARGET\_COST. One bid only                                                     | With Smart Budget    |
| payload.bid\[].bidAmount \[confirm: naming — this campaign-level Smart Budget field is `bid[].bidAmount`, while the ad squad-level field below is `bid[].amount`; confirm both names are intentional and not a doc typo] | shared\_properties.target\_cost\_in\_micro          | Target cost per result (5 = 5.00)                                                                                       | No                   |
| payload.optimization.goal                                                                                                                                                                                                | shared\_properties.shared\_optimization\_goal       | Same goals as the ad squad (list below). Every ad squad's goal must match. Which goals work depends on the bid strategy | With Smart Budget    |
| payload.conversion.pixelId                                                                                                                                                                                               | shared\_properties.shared\_pixel\_id                | Your pixel ID                                                                                                           | With PIXEL\_PURCHASE |
| payload.customFields.sharedProperties.sharedConversionWindow                                                                                                                                                             | shared\_properties.shared\_conversion\_window       | SWIPE\_28DAY\_VIEW\_1DAY or SWIPE\_7DAY                                                                                 | With PIXEL\_PURCHASE |
| payload.customFields.sharedProperties.sharedConversionLocation                                                                                                                                                           | shared\_properties.shared\_conversion\_location     | APP, WEB, CALL, TEXT, LEAD\_FORM                                                                                        | No                   |

**Can be updated:** name, start and end time, budgets, objective, pacing level, bid strategy and target cost, goal, pixel, App Store IDs, promotion type and shared settings.

**App Store IDs on update:** the iOS and Android IDs are replaced together — send both, or the one you leave out is removed.

### Ad Squad Fields

`"resource": "adset"`

| **Standard Field**                                                                                      | **Snapchat Field**                        | **Meaning and Values**                                                                                                                                                                                                 | **Required**                  |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| payload.campaignId                                                                                      | campaign\_id                              | The campaign it belongs to                                                                                                                                                                                             | Yes                           |
| payload.adSetId                                                                                         | id                                        | Which ad squad                                                                                                                                                                                                         | For get, update, delete       |
| payload.accountId                                                                                       | ad\_account\_id                           | Your ad account                                                                                                                                                                                                        | For list                      |
| payload.name                                                                                            | name                                      | Any text, max 375 characters                                                                                                                                                                                           | Yes                           |
| payload.status                                                                                          | status                                    | ACTIVE or PAUSED. On create it is always PAUSED, even if you send ACTIVE (no error); use **activate** / **pause** to change it (update refuses status). Exception: a Reach & Frequency ad squad must be sent as ACTIVE | No                            |
| payload.startTime / payload.endTime                                                                     | start\_time / end\_time                   | When it runs                                                                                                                                                                                                           | Needed with a lifetime budget |
| payload.customFields.type                                                                               | type                                      | SNAP\_ADS (normal) or LENS. Cannot change later                                                                                                                                                                        | Yes                           |
| payload.budget\[].dailyBudget                                                                           | daily\_budget\_micro                      | Budget per day. Any positive amount                                                                                                                                                                                    | One budget only               |
| payload.budget\[].lifeTime                                                                              | lifetime\_budget\_micro                   | Total budget. Needs start and end time. At least $5 a day (or the local equivalent in your ad account's currency) × the days of the run (7 days = $35); less is refused by Snapchat (E2762)                            | One budget only               |
| payload.bid\[].strategy                                                                                 | bid\_strategy                             | AUTO\_BID, LOWEST\_COST\_WITH\_MAX\_BID, TARGET\_COST                                                                                                                                                                  | Yes                           |
| payload.bid\[].amount \[confirm: naming — see note on the campaign-level `bid[].bidAmount` field above] | bid\_micro                                | Your bid, minimum 0.01                                                                                                                                                                                                 | With max bid or target cost   |
| payload.pacing.type                                                                                     | pacing\_type                              | STANDARD (default) or ACCELERATED                                                                                                                                                                                      | No                            |
| payload.billing.billingEvent                                                                            | billing\_event                            | IMPRESSION. Cannot change later                                                                                                                                                                                        | Yes                           |
| payload.optimization.goal                                                                               | optimization\_goal                        | What Snapchat optimizes for (list below). Cannot change later                                                                                                                                                          | Yes                           |
| payload.conversion.pixelId                                                                              | pixel\_id                                 | Your pixel ID                                                                                                                                                                                                          | For PIXEL\_… goals            |
| payload.attribution.clickWindowDays + viewWindowDays                                                    | conversion\_window                        | 28 + 1, or 7 + 0                                                                                                                                                                                                       | For PIXEL\_… goals            |
| payload.app.applicationId                                                                               | event\_sources.MOBILE\_APP                | Snap App ID                                                                                                                                                                                                            | For app goals                 |
| payload.attribution.iosSkanEnabled                                                                      | skadnetwork\_properties.enroll\_action    | true = Apple's iOS measurement (iOS only)                                                                                                                                                                              | No                            |
| payload.attribution.skOverlayEnabled                                                                    | skadnetwork\_properties.enable\_skoverlay | true = show a "Get the app" banner                                                                                                                                                                                     | No                            |
| payload.customFields.placementV2.config                                                                 | placement\_v2.config                      | AUTOMATIC (Snapchat chooses) or CUSTOM                                                                                                                                                                                 | Yes                           |
| payload.customFields.placementV2.platforms\[]                                                           | placement\_v2.platforms                   | \["SNAPCHAT"] (only with CUSTOM)                                                                                                                                                                                       | With CUSTOM                   |
| payload.customFields.placementV2.snapchatPositions\[]                                                   | placement\_v2.snapchat\_positions         | INTERSTITIAL\_USER, INTERSTITIAL\_CONTENT, INTERSTITIAL\_SPOTLIGHT, INSTREAM, PUBLIC\_STORIES\_INSTREAM, FEED, CAMERA, CHAT\_FEED                                                                                      | With CUSTOM                   |
| payload.customFields.brandSafetyConfig.inventoryOption                                                  | brand\_safety\_config.inventory\_option   | FULL\_INVENTORY (default) or LIMITED\_INVENTORY                                                                                                                                                                        | No                            |

**Optimization goals:** IMPRESSIONS, SWIPES, VIDEO\_VIEWS, VIDEO\_VIEWS\_15\_SEC, STORY\_OPENS, USES, APP\_INSTALLS, APP\_PURCHASE, APP\_SIGNUP, APP\_ADD\_TO\_CART, APP\_REENGAGE\_OPEN, APP\_REENGAGE\_PURCHASE, PIXEL\_PAGE\_VIEW, PIXEL\_ADD\_TO\_CART, PIXEL\_PURCHASE, PIXEL\_SIGNUP, LANDING\_PAGE\_VIEW, LEAD\_FORM\_SUBMISSIONS.

**Targeting** — who sees the ads, under `payload.targeting`. At least one country is required.

| **Standard Field**                              | **Snapchat Field**                                 | **Values and Example**                                                                                                   |
| ----------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| targeting.geo.include.countries\[]              | targeting.geos\[].country\_code                    | 2-letter codes: \["US", "CA"]. At least one country is needed: here, or as the country of a region, metro or postal code |
| targeting.geo.include.regions\[]                | targeting.geos\[].region\_id                       | \[{ "country": "US", "id": "ca" }]                                                                                       |
| targeting.geo.include.metros\[]                 | targeting.geos\[].metro\_id                        | \[{ "country": "US", "id": "501" }]                                                                                      |
| targeting.geo.include.postalCodes\[]            | targeting.geos\[].postal\_code                     | \[{ "country": "US", "code": "90291" }]                                                                                  |
| targeting.geo.include.circles\[]                | targeting.locations\[].circles                     | latitude, longitude, radius, unit (METERS, KILOMETERS, FEET, MILES)                                                      |
| targeting.geo.include.locationCategories\[]     | targeting.locations\[].location\_type              | id (e.g. LOI\_15004), proximity, unit                                                                                    |
| targeting.geo.exclude                           | targeting.geos\[] (excluded)                       | Places to leave out — same fields as include (not circles or location categories)                                        |
| targeting.demographics.ageMin / ageMax          | targeting.demographics\[].min\_age / max\_age      | Min 13–35, max 13–55                                                                                                     |
| targeting.demographics.ageGroups\[]             | targeting.demographics\[].age\_groups              | 13-17, 18-20, 21-24, 25-34, 35+ (instead of ageMin / ageMax)                                                             |
| targeting.demographics.genders\[]               | targeting.demographics\[].gender                   | One of MALE, FEMALE, OTHER. Leave out for everyone                                                                       |
| targeting.demographics.languages\[]             | targeting.demographics\[].languages                | e.g. \["en"]                                                                                                             |
| targeting.devices.os\[]                         | targeting.devices\[]                               | type (IOS, ANDROID, WEB), versionMin, versionMax                                                                         |
| targeting.devices.connectionTypes\[]            | targeting.devices\[].connection\_type              | WIFI or CELL                                                                                                             |
| targeting.devices.carriers\[] / models\[]       | targeting.devices\[].carrier\_id / marketing\_name | Carrier IDs / phone models                                                                                               |
| targeting.audiences.include\[] / exclude\[]     | targeting.segments\[].segment\_id                  | Your saved Snapchat audience IDs                                                                                         |
| targeting.interests.include\[] / exclude\[]     | targeting.interests\[].category\_id                | Snapchat interest IDs                                                                                                    |
| targeting.appInstallState                       | targeting.app\_install\_states\[]                  | state (INSTALLED, NOT\_INSTALLED, ALL) + appIds\[]                                                                       |
| targeting.expansion.enabled                     | targeting.enable\_targeting\_expansion             | true = Snapchat may also reach similar people                                                                            |
| payload.customFields.targeting.regulatedContent | targeting.regulated\_content                       | true for regulated products like alcohol                                                                                 |

**Frequency cap** — the most times one person sees your ads, under `payload.frequency[]`:

| **Standard Field**         | **Snapchat Field**       | **Meaning**            | **Example** |
| -------------------------- | ------------------------ | ---------------------- | ----------- |
| frequency\[].event         | frequency\_cap\_type     | What to count          | IMPRESSIONS |
| frequency\[].max           | frequency\_cap\_count    | Most times             | 3           |
| frequency\[].timeUnit      | frequency\_cap\_interval | HOURS or DAYS          | DAYS        |
| frequency\[].timeUnitCount | time\_interval           | How many hours or days | 1           |

Only with goals IMPRESSIONS, SWIPES, VIDEO\_VIEWS, VIDEO\_VIEWS\_15\_SEC, STORY\_OPENS, USES.

**Ad schedule** — when ads run, under `payload.schedules[]` (needs a lifetime budget):

| **Standard Field**                   | **Snapchat Field**              | **Meaning**                                      | **Example**           |
| ------------------------------------ | ------------------------------- | ------------------------------------------------ | --------------------- |
| schedules\[].timeUnit                | ad\_scheduling\_config          | Always DAYS                                      | DAYS                  |
| schedules\[].interval\[]             | days in ad\_scheduling\_config  | The days                                         | \["MONDAY", "FRIDAY"] |
| schedules\[].startMinute / endMinute | hours in ad\_scheduling\_config | Minutes after midnight, whole hours (540 = 9:00) | 540 / 1020            |
| schedules\[].timezoneType            | —                               | USER (the viewer's time zone)                    | USER                  |

**Smart Budget spend limits** — only for ad squads under a Smart Budget campaign (they have no budget of their own), under `payload.budget[].optimization[]`: `timeUnit` (DAILY or LIFETIME, matching the campaign budget), `minSpend`, `maxSpend`.

**Reach & Frequency** — under `payload.goal`: send `reach` and `impressions` together, copied from your Snapchat forecast. MadConnect sets the rest for you.

**Can be updated:** name, dates, budget, bid, schedule, pacing, frequency cap, pixel, app, targeting, placement and brand safety. **Fixed after create:** type, billing event, optimization goal, conversion window.

### Ad Fields

`"resource": "ad"`

| **Standard Field**                                           | **Snapchat Field**                             | **Meaning and Values**                                                                                                                                              | **Required**            |
| ------------------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| payload.adSetId                                              | ad\_squad\_id                                  | The ad squad it belongs to                                                                                                                                          | Yes                     |
| payload.adId                                                 | id                                             | Which ad                                                                                                                                                            | For get, update, delete |
| payload.accountId                                            | ad\_account\_id                                | Your ad account                                                                                                                                                     | For list                |
| payload.name                                                 | name                                           | Any text, max 375 characters                                                                                                                                        | Yes                     |
| payload.status                                               | status                                         | ACTIVE or PAUSED. On create it is always PAUSED, even if you send ACTIVE (no error); use **activate** / **pause** to change it (update refuses status)              | No                      |
| payload.creative.creativeId                                  | creative\_id                                   | An existing creative. Cannot change later                                                                                                                           | Yes                     |
| payload.creative.type                                        | type                                           | Snapchat's ad type, sent as given (see table below). Cannot change later                                                                                            | Yes                     |
| payload.startTime / payload.endTime                          | start\_time / end\_time                        | Optional. Snapchat accepts them but does not use or keep them: the ad runs within its ad squad's dates, and replies do not show ad dates. Set dates on the ad squad | No                      |
| payload.customFields.thirdPartyPaidImpressionTrackingUrls\[] | third\_party\_paid\_impression\_tracking\_urls | Impression tracking links (DoubleClick, Nielsen, IAS)                                                                                                               | No                      |
| payload.customFields.thirdPartyOnSwipeTrackingUrls\[]        | third\_party\_on\_swipe\_tracking\_urls        | Swipe tracking links (DoubleClick)                                                                                                                                  | No                      |

**Ad type.** Send Snapchat's ad type in `creative.type`. It must fit the creative's type (`payload.format.adType`) and the ad squad type:

| **creative.type (ad type)**                                 | **What the ad does**                             | **Creative type it needs**                            | **Ad squad type** |
| ----------------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------- | ----------------- |
| SNAP\_AD                                                    | Shows the image or video                         | SNAP\_AD                                              | SNAP\_ADS         |
| REMOTE\_WEBPAGE                                             | Opens a website                                  | WEB\_VIEW                                             | SNAP\_ADS         |
| APP\_INSTALL                                                | Opens the app store                              | APP\_INSTALL                                          | SNAP\_ADS         |
| DEEP\_LINK                                                  | Opens a page in your app                         | DEEP\_LINK                                            | SNAP\_ADS         |
| STORY                                                       | Story ad (several ads behind one tile)           | COMPOSITE                                             | SNAP\_ADS         |
| LEAD\_GENERATION                                            | Opens a sign-up form                             | LEAD\_GENERATION                                      | SNAP\_ADS         |
| AD\_TO\_CALL / AD\_TO\_MESSAGE                              | Starts a call / a message                        | same                                                  | SNAP\_ADS         |
| LENS, AD\_TO\_LENS                                          | AR lens                                          | same                                                  | LENS              |
| LENS\_REMOTE\_WEBPAGE, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK | Lens that opens a website / app store / app page | LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK | LENS              |

**Lens creatives** (LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK) need `identity.actorId` (Public Profile); `identity.brandName` (max 25 characters) is optional. The Lens goes in `image.assetId` (for AD\_TO\_LENS: `adInteraction.lensAssetId`; for the AR button: `arExperience.lensAssetId`) as its lens media ID: the LENS\_PACKAGE asset in the creative asset list. Snapchat creates that asset once the Lens passes Snapchat's ads review and is linked to the ad account on its Lens page (Snapchat Business Manager, Lens Folders). App icons for LENS\_APP\_INSTALL / LENS\_DEEP\_LINK must be at most 256 x 256.

**Can be updated:** name, start and end time, tracking links.

### Creative Fields

`"resource": "creative"`. Upload the image or video first as a creative asset.

| **Standard Field**              | **Snapchat Field**                              | **Meaning and Values**                                                                                                                                                                        | **Required**               |
| ------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| payload.accountId               | ad\_account\_id                                 | Your ad account                                                                                                                                                                               | Yes (create, list, update) |
| payload.creativeId              | id                                              | Which creative                                                                                                                                                                                | For get, update, delete    |
| payload.name                    | name                                            | Any text                                                                                                                                                                                      | Yes                        |
| payload.format.adType           | type                                            | SNAP\_AD, WEB\_VIEW, APP\_INSTALL, DEEP\_LINK, COMPOSITE, PREVIEW, LEAD\_GENERATION, AD\_TO\_CALL, AD\_TO\_MESSAGE, LENS, AD\_TO\_LENS, LENS\_WEB\_VIEW, LENS\_APP\_INSTALL, LENS\_DEEP\_LINK | Yes                        |
| payload.identity.actorId        | profile\_properties.profile\_id                 | Your Public Profile ID                                                                                                                                                                        | Yes                        |
| payload.identity.brandName      | brand\_name                                     | Brand name shown on the ad                                                                                                                                                                    | No                         |
| payload.copy.headline           | headline                                        | Headline, max 34 characters                                                                                                                                                                   | Yes                        |
| payload.image.assetId           | top\_snap\_media\_id                            | Main image (assetId). Send image **or** video                                                                                                                                                 | Yes                        |
| payload.video.assetId           | top\_snap\_media\_id                            | Main video (assetId)                                                                                                                                                                          | Yes                        |
| payload.image.cropPosition      | top\_snap\_crop\_position                       | OPTIMIZED, MIDDLE, TOP, BOTTOM. Used for the main image or video                                                                                                                              | No                         |
| payload.callToAction.type       | call\_to\_action                                | Button text, e.g. SHOP\_NOW, INSTALL\_NOW, OPEN\_APP                                                                                                                                          | Depends on type            |
| payload.destination.linkUrl     | web\_view\_properties.url                       | Website link (https://…)                                                                                                                                                                      | For WEB\_VIEW              |
| payload.destination.deepLinkUrl | deep\_link\_properties.deep\_link\_uri          | App link, e.g. myapp://product/1                                                                                                                                                              | For DEEP\_LINK             |
| payload.destination.fallbackUrl | deep\_link\_properties.web\_view\_fallback\_url | Website if the app is not installed                                                                                                                                                           | No                         |

**Extra fields by creative type:**

| **Creative Type**              | **Standard Field**                                       | **Snapchat Field**                                | **Meaning**                                                                                                                                                 |
| ------------------------------ | -------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| APP\_INSTALL                   | payload.app.name                                         | app\_install\_properties.app\_name                | App name                                                                                                                                                    |
|                                | payload.app.iosAppStoreId                                | app\_install\_properties.ios\_app\_id             | Apple App Store ID                                                                                                                                          |
|                                | payload.app.androidPackageName                           | app\_install\_properties.android\_app\_url        | Android package name                                                                                                                                        |
|                                | payload.app.iconAssetId                                  | app\_install\_properties.icon\_media\_id          | App icon (assetId)                                                                                                                                          |
|                                | payload.app.endCards.iosAssetIds\[] / androidAssetIds\[] | …\_app\_end\_card\_media\_ids                     | End card images (assetId)                                                                                                                                   |
|                                | payload.playable.assetId                                 | playable\_media\_properties.playable\_media\_id   | Playable demo (assetId)                                                                                                                                     |
| DEEP\_LINK                     | payload.app.name, payload.app.iconAssetId                | deep\_link\_properties.app\_name, icon\_media\_id | App name and icon                                                                                                                                           |
| COMPOSITE (Story)              | payload.story.creativeIds\[]                             | composite\_properties.creative\_ids               | 1–20 existing creatives                                                                                                                                     |
| PREVIEW (story tile)           | payload.story.coverImageAssetId                          | preview\_properties.preview\_media\_id            | Tile image                                                                                                                                                  |
|                                | payload.story.coverHeadline                              | preview\_properties.preview\_headline             | Tile text                                                                                                                                                   |
| LEAD\_GENERATION               | payload.adInteraction.leadFormId                         | lead\_generation\_form\_id                        | Your lead form (assetId)                                                                                                                                    |
| AD\_TO\_CALL / AD\_TO\_MESSAGE | payload.adInteraction.phoneNumberId                      | …phone\_number\_id                                | Verified phone number (verify it in Snap Ads Manager first; these ads are only available in the US, France, Qatar, Saudi Arabia, Egypt, Kuwait and the UAE) |
| LENS family                    | payload.adInteraction.lensAssetId                        | ad\_to\_lens\_properties.lens\_media\_id          | Your lens                                                                                                                                                   |
| Any type                       | payload.compliance.offerDisclaimerId                     | offer\_disclaimer\_id                             | Offer disclaimer (assetId)                                                                                                                                  |
| Partnership ads                | payload.branding.partnershipType                         | creator\_partnership\_type                        | AD\_PARTNERSHIP or BRAND\_PARTNERSHIP                                                                                                                       |
|                                | payload.branding.creatorProfileId                        | creator\_profile\_properties.profile\_id          | The creator                                                                                                                                                 |

**Can be updated:** name and most settings (headline, media, link, button and others). When you change a type-specific field, also send `payload.format.adType`. **Fixed after create:** the creative type, lead form and catalog settings. Snapchat may pause ads that use an edited creative — check them afterwards.

**Delete:** a creative used by an ad cannot be deleted. Delete the ad first.

**Media ID on get and list:** Snapchat's reply does not say whether a creative's main media is an image or a video. So get and list return its ID in `customFields.topSnapMediaId`, not in `image.assetId` / `video.assetId` as create does. An update that does not send a new image or video does the same. To reuse it, send it as `image.assetId` or `video.assetId`. A creative asset get on that ID shows which one (`asset.type`).

### Creative Asset Fields

`"resource": "creativeAsset"`. Each create gives back an `assetId` that a creative uses.

| **asset.type** | **What it is**                           | **Use the assetId in the creative as**        |
| -------------- | ---------------------------------------- | --------------------------------------------- |
| IMAGE          | png or jpg, max 5 MB                     | image.assetId, app icon, end card, story tile |
| VIDEO          | mp4 or mov, up to 1 GB, vertical (9:16)  | video.assetId                                 |
| PLAYABLE       | zip (index.html + config.json), max 5 MB | playable.assetId                              |
| LEAD\_FORM     | A sign-up form for a lead ad             | adInteraction.leadFormId                      |
| DISCLAIMER     | Offer or legal text                      | compliance.offerDisclaimerId                  |

**Files (image, video, playable)** — `asset.source` says where the file comes from, and `asset.details` holds exactly one entry:

| **asset.source** | **Send in asset.details\[0]**               | **What MadConnect does**                                                   |
| ---------------- | ------------------------------------------- | -------------------------------------------------------------------------- |
| url              | url (a public https:// link), optional name | Downloads the file and uploads it to Snapchat                              |
| creator\_code    | creatorCode, profileId                      | Uses a creator's Snap, from the code the creator shared                    |
| post             | postId                                      | Uses one of your own public Snaps                                          |
| combine\_posts   | postIds\[] (same size), taggedProfileId     | Joins several Snaps into one video (can take up to 60 minutes)             |
| copy             | sourceAccountId, sourceAssetId              | Copies a ready image or video from another ad account in your organization |

With url you can also send:

* `details[0].usage`: `["APP_END_CARD"]` for an app end card image
* `details[0].aiContentSource`: `USER_AI_GEN` if the file was made with AI

| **Asset Type** | **Standard Field**              | **Snapchat Field**                         | **Meaning**                                                                | **Required** |
| -------------- | ------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------- | ------------ |
| LEAD\_FORM     | asset.name                      | lead\_generation\_forms.name               | Form name                                                                  | Yes          |
|                | asset.leadForm.title            | title                                      | Title, max 25 characters                                                   | Yes          |
|                | asset.leadForm.description      | description                                | Text, max 180 characters                                                   | Yes          |
|                | asset.leadForm.questions\[]     | form\_fields                               | Questions; must include FIRST\_NAME, LAST\_NAME and EMAIL or PHONE\_NUMBER | Yes          |
|                | asset.leadForm.privacyPolicyUrl | privacy\_policy\_url                       | Your privacy policy link                                                   | No           |
|                | asset.leadForm.endPage          | end\_page\_properties + default\_end\_page | Button and text shown after sign-up                                        | No           |
| DISCLAIMER     | asset.name                      | offer\_disclaimers.name                    | Disclaimer name                                                            | Yes          |
|                | asset.disclaimer.renderType     | disclaimer\_render\_type                   | STATIC or DYNAMIC                                                          | Yes          |
|                | asset.disclaimer.text           | disclaimer\_text                           | The text, max 5000 characters                                              | For STATIC   |

**Get and list:** images, videos and playables need only `assetId` (get) or `accountId` (list). For lead forms and disclaimers, also send `asset.type` (LEAD\_FORM, DISCLAIMER). A disclaimer get also needs `accountId`.

Creative assets cannot be updated or deleted through this connector.

## Examples

### 1. Upload an Image

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "summer-image-001",
  "waitForResult": true,
  "payload": {
    "accountId": "22225ba6-7559-4000-9663-bace8adff5f2",
    "asset": {
      "type": "IMAGE",
      "source": "url",
      "details": [ { "url": "https://cdn.example.com/summer.png", "name": "Summer banner" } ]
    }
  }
}
```

The answer's `result.assetId` is your image's ID.

### 2. Create a Website Creative

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creative",
  "operation": "create",
  "idempotencyKey": "summer-creative-001",
  "waitForResult": true,
  "payload": {
    "accountId": "22225ba6-7559-4000-9663-bace8adff5f2",
    "name": "Summer Website",
    "format": { "adType": "WEB_VIEW" },
    "identity": { "actorId": "<your Public Profile ID>" },
    "copy": { "headline": "Shop the summer sale" },
    "image": { "assetId": "<assetId from step 1>" },
    "destination": { "linkUrl": "https://www.example.com" },
    "callToAction": { "type": "SHOP_NOW" }
  }
}
```

### 3. Create a Campaign

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "summer-campaign-001",
  "waitForResult": true,
  "payload": {
    "accountId": "22225ba6-7559-4000-9663-bace8adff5f2",
    "name": "Summer Sale 2026",
    "status": "PAUSED",
    "objective": "AWARENESS_AND_ENGAGEMENT",
    "startTime": "2026-11-01T00:00:00.000-07:00",
    "endTime": "2026-11-30T23:59:00.000-08:00",
    "budget": [ { "dailyBudget": 50 } ]
  }
}
```

### 4. Create an Ad Squad

US, ages 18–34, automatic placement, $20 a day:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "create",
  "idempotencyKey": "summer-adsquad-001",
  "waitForResult": true,
  "payload": {
    "campaignId": "<campaignId from step 3>",
    "name": "US 18-34",
    "status": "PAUSED",
    "bid": [ { "strategy": "AUTO_BID" } ],
    "budget": [ { "dailyBudget": 20 } ],
    "billing": { "billingEvent": "IMPRESSION" },
    "optimization": { "goal": "SWIPES" },
    "targeting": {
      "geo": { "include": { "countries": ["US"] } },
      "demographics": { "ageMin": 18, "ageMax": 34 }
    },
    "customFields": { "type": "SNAP_ADS", "placementV2": { "config": "AUTOMATIC" } }
  }
}
```

### 5. Create an Ad

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "ad",
  "operation": "create",
  "idempotencyKey": "summer-ad-001",
  "waitForResult": true,
  "payload": {
    "adSetId": "<adSetId from step 4>",
    "name": "Summer Ad 1",
    "status": "PAUSED",
    "creative": { "creativeId": "<creativeId from step 2>", "type": "REMOTE_WEBPAGE" }
  }
}
```

### 6. Turn It On

When you are ready, activate the campaign, the ad squad and the ad (each one separately):

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "activate",
  "idempotencyKey": "summer-campaign-activate-001",
  "waitForResult": true,
  "payload": { "accountId": "22225ba6-7559-4000-9663-bace8adff5f2", "campaignId": "<campaignId>" }
}
```

### 7. Change a Budget

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "update",
  "idempotencyKey": "summer-adsquad-budget-001",
  "waitForResult": true,
  "payload": { "campaignId": "<campaignId>", "adSetId": "<adSetId>", "budget": [ { "dailyBudget": 30 } ] }
}
```

## Errors

When something goes wrong, the answer has `"status": "FAILED"` and an `errors` list.

**MadConnect stopped the request** — something is missing or not allowed. Nothing was sent to Snapchat. Fix what `details.errorMessage` says (same error format as below; `result` is `null` and there is no `platformResponse`):

```json
{ "errorCode": "VALIDATION_ERROR", "message": "Request validation failed", "category": "VALIDATION_ERROR",
  "isRetryable": false, "details": { "errorMessage": "payload.endTime must be after payload.startTime." }, "subErrors": [] }
```

A field the action does not take is refused the same way, so a typo never gets lost silently: `payload.budget[0] contains unsupported fields: dailyBudgt`. The fields each action takes are the ones in the [Data Dictionary](snapchat-campaign-management.md#data-dictionary) and the OpenAPI specification; anything under `customFields` is checked against its own list.

**What MadConnect checks, and what Snapchat checks**: MadConnect checks only what it needs to build the call and to map the standard fields (IDs, field names, dates, status, the creative's type, call-to-action values, attribution windows, file type and size), plus a few settings that Snapchat would otherwise save wrongly or answer with an unclear message (for example an unknown campaign objective, which Snapchat saves as `UNRECOGNIZED`; a field the creative's type does not use; both a daily and a lifetime ad squad budget; a link that is not an https URL; `sort` together with `readDeletedEntities`). Everything else — value lists, number limits (name length, minimum budget, page size) and which settings go together — is checked by Snapchat, and Snapchat's own message comes back to you as below.

**Snapchat refused the request** (`result` is `null`; Snapchat's full answer is in `platformResponse`):

```json
{
  "errorCode": "API_001",
  "message": "API request failed",
  "details": { "errorMessage": "E3003: Resource can not be found" },
  "category": "DESTINATION_ERROR",
  "isRetryable": false,
  "subErrors": [ { "clientCode": "E3003", "clientMessage": "Resource can not be found" } ]
}
```

| **errorCode** | **Meaning**                                                   | **Try again?**                        |
| ------------- | ------------------------------------------------------------- | ------------------------------------- |
| API\_001      | Snapchat refused the request (reason in details.errorMessage) | No — fix the request                  |
| API\_003      | Too many requests                                             | Yes — wait a little                   |
| API\_004      | Snapchat answered without a result                            | No                                    |
| AUTH\_003     | Snapchat login expired                                        | No — reconnect Snapchat in MadConnect |
| AUTH\_004     | No access to this ad account                                  | No — check your access                |

**Common Snapchat codes:**

| **Code**      | **Meaning**                                                                                | **What to do**                                                      |
| ------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| E3003         | Not found                                                                                  | Check the ID and that the ID pair belongs together                  |
| E3002         | No access                                                                                  | Check the ad account and your connection                            |
| E2501         | Creative was rejected by Snapchat                                                          | Try once more, then use another creative                            |
| E2709         | Media ID is not valid                                                                      | Check the assetId                                                   |
| E2004         | Start or end time not valid                                                                | Fix the dates                                                       |
| E2761         | Lifetime budget without dates                                                              | Add start and end time                                              |
| E2202         | Ad squad budgets are higher than the campaign allows                                       | Lower them or raise the campaign budget                             |
| E2006         | A required field is missing (e.g. headline)                                                | Add the field named in the message                                  |
| E1008         | A value is too long or too small (e.g. name over 375 characters, campaign budget under 20) | Fix the value named in the message                                  |
| E2771         | The ad squad needs a bid                                                                   | Add payload.bid\[].strategy                                         |
| E2402         | Bid below the minimum (0.01)                                                               | Raise payload.bid\[].amount                                         |
| E2797         | A Smart Budget campaign without buyingType                                                 | Send payload.buyingType AUCTION                                     |
| E2652         | The creative needs a Public Profile                                                        | Add payload.identity.actorId                                        |
| E3191 / E3193 | Tracking URL is not https, or its domain is not on Snapchat's approved list                | Use an approved https tracking URL                                  |
| E2726         | Page size outside 1–1100                                                                   | Send payload.pageSize between 1 and 1100                            |
| E1100         | Unknown sort value                                                                         | Use a sort value from the field's allowed list                      |
| E2405         | Pixel not valid                                                                            | Check the pixel ID                                                  |
| E3017         | The pixel has not recorded this event yet                                                  | Choose another goal or wait                                         |
| E2401         | Targeting not valid or audience too small                                                  | Widen your targeting                                                |
| E36149        | Creative is used by an ad                                                                  | Delete the ad first                                                 |
| E3004         | The item does not exist or was already deleted                                             | Check the ID; a second delete of the same item gives this           |
| E1002         | Snapchat could not use the request address                                                 | Usually the ad account ID is wrong or not linked to your connection |

Snapchat's messages use Snapchat's own field names and **micro-currency**. For example, _"spendCapInMicro … is below the minimum value: 20000000"_ means the budget must be at least 20.00 (20,000,000 micro = 20.00).

## Additional Considerations

* **Always created paused**: campaigns, ad squads and ads are always created PAUSED, even if you send ACTIVE — the create still succeeds. Use the **activate** operation to start them (example 6) and **pause** to stop them — update never changes the status. Paused items never spend money. Exception: Reach & Frequency ad squads, which Snapchat requires to be ACTIVE at create.
* **Live ads need three things**: the campaign, ad squad and ad must all be ACTIVE, and Snapchat must approve the ad. New ads start with review status PENDING.
* **Budgets**: campaign budgets are at least 20 in your ad account's currency (e.g. $20, £20, 20 kr). An ad squad has a daily **or** a lifetime budget, never both. Under a Smart Budget campaign, ad squads have no budget of their own.
* **Dates**: include your time zone (a date without one is taken as UTC). The end must be after the start (time zones are taken into account). On create, Snapchat accepts a start in the past and saves it as sent; when you change an ad squad's start later, Snapchat's rule is that the new start must be now or later. A lifetime budget needs both dates.
* **Date without a time**: a date alone means the start of that day, 00:00 UTC. `2027-01-31` means `2027-01-31T00:00:00Z`, not `2027-01-31T23:59:59Z`. So an end date of `2027-01-31` stops the item when 31 January begins, and nothing runs on that day. To include the whole last day, send the time too (`2027-01-31T23:59:59Z`) or send the next day (`2027-02-01`).
* **Some settings cannot change later**: campaign buying type, app and catalog; ad squad type, billing event and optimization goal; the ad's creative; the creative's type. To change these, create a new one.
* **Clearing an end date**: on update, send `"endTime": null` to remove a campaign's or ad squad's end date. Snapchat refuses this where an end date is needed (for example with a lifetime budget). A campaign without an end date shows `INVALID_START_TIME_AFTER_END_TIME` in `customFields.deliveryStatus`. This is Snapchat's own status for every campaign without an end date, not an error.
* **Sending a get reply back as an update**: you can take a get result, change what you need, and send it back as update. Fields you did not change are left out, and so are fields that only describe the item (createdAt, updatedAt, deliveryStatus, reviewStatus and similar). Changing a setting that cannot change, or the status, is still refused. This makes one extra read of the item before the update.
* **Ad squad commercials setting**: `customFields.forcedViewSetting` can change only while the ad squad has no ads.
* **Delete is permanent**: Snapchat cannot restore deleted items. Deleting a campaign or ad squad also deletes everything inside it (see [What Delete Removes](snapchat-campaign-management.md#what-delete-removes)). Use pause if you may need it again.
* **Reading deleted items**: a normal get of a deleted campaign, ad squad or ad fails with E3003. To read it anyway, send `customFields.readDeletedEntities: true`. A deleted item keeps the status it had when it was deleted (for example PAUSED) and shows `customFields.deleted: true`. Check `customFields.deleted` to know whether it is deleted.
* **Videos must be vertical**: Snapchat refuses widescreen (16:9) videos. Use 9:16.
* **Playable files**: the playable's page must call Snapchat's install action (`ScPlayableAd.onCTAClick()` or `mraid.open()`).
* **App end card images**: upload them with `usage: ["APP_END_CARD"]`, or Snapchat refuses them in an app install creative.
* **Not supported**: creating audiences, Public Profiles, lenses or phone numbers (made in Snapchat Ads Manager and used here by ID), and carousel, audio, tag or URL assets.
* **Login expired**: if you get AUTH\_003, open the connector's Configuration tab and click **Connected - Click to Reconnect**.

For more information, see the official [Snapchat Marketing API documentation](https://developers.snap.com/api/marketing-api/Ads-API/introduction).

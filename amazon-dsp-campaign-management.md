---
tags:
  - agentic-enabled
  - campaign-creation-trafficking
---

# Amazon Ads - Campaign Management

{% hint style="info" %}
**Agentic Enabled** — run this connector from AI agents in Claude, ChatGPT and Gemini, or directly through the MadConnect Sync API.
{% endhint %}

MadConnect connects to the Amazon Ads API, letting you create and manage Amazon DSP ads — campaigns, ad sets, targets, creatives and creative assets (images and videos) — by sending simple requests in MadConnect's standard format. MadConnect turns each request into the right Amazon call and gives you back a clear answer.

**How this connector works:** this is a synchronous, request-driven connector, not a scheduled batch sync. Each request is sent through the MadConnect Sync API or run by an AI agent in Claude, ChatGPT or Gemini, and the answer comes back right away. The MadConnect UI is used only once, to save your credentials and create the API (Sync) connection.

## Connector Overview

| Field             | Description                                                                                                                                              |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type    | Destination                                                                                                                                              |
| Data Type         | Campaign management                                                                                                                                      |
| Description       | Create, read, update, pause and activate Amazon DSP campaigns, ad sets and creatives; create, read and delete targets; register and read creative assets |
| Primary Use Case  | Launching and managing Amazon DSP ads from your own tools, using one standard format for all ad platforms                                                |
| Supported Actions | Create, Get, List, Update, Activate, Pause, Delete (see [Supported Actions](amazon-dsp-campaign-management.md#supported-actions) for each object)        |
| How You Use It    | MadConnect Sync API, or AI agents in Claude, ChatGPT and Gemini                                                                                          |
| Connection Mode   | Synchronous                                                                                                                                              |

## Prerequisites

### Authentication

This connector uses OAuth. You sign in with your Amazon Ads account through MadConnect and approve access — no manual key entry is needed.

If your team has been given Amazon credentials directly, you can tick **Allow me to enter the tokens manually** and paste the **Client Id**, **Secret Id**, **Access Token** and **Refresh Token** instead. These must come from a Login with Amazon app approved for the Amazon Ads API with the **advertising::campaign\_management** scope — otherwise Amazon refuses the requests. MadConnect renews the access token for you before every request.

### Access Requirements

* An Amazon Ads account with access to Amazon DSP
* Access to the target **DSP advertiser**, with a role that allows creating and editing campaigns
* To run ads live: Amazon's approval of each creative
* Your MadConnect API access (the Sync API address and your MadConnect token)

### Know These Before Configuring

| You need                  | What it is                                                              | When you need it                                |
| ------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------- |
| DSP advertiser account ID | The Amazon DSP advertiser your campaigns belong to                      | Always (campaigns, ad sets, targets, creatives) |
| Advertising profile ID    | Your Amazon Ads profile — a different ID from the advertiser account ID | To read creative assets                         |
| Product category IDs      | Amazon's IDs for the product categories you advertise                   | To create ad sets                               |
| Connection ID             | Your MadConnect connection to Amazon                                    | Sent with every request                         |

## Steps to Find Your Amazon IDs

1. Sign in at [advertising.amazon.com](https://advertising.amazon.com) and open **Amazon DSP**
2. **DSP advertiser account ID:** open the **Advertisers** list. The ID is shown next to each advertiser.
3. **Advertising profile ID:** ask your Amazon Ads account team; it is the profile linked to your advertiser.
4. **Product category IDs:** ask your Amazon Ads account team for the categories that match your products.

Keep these ready before you start sending requests.

## Setting Up the Connector in MadConnect

**Connect Your Amazon Ads Account**

* Go to **Connections** → **My Connectors** → **Amazon Ads (campaign)**
* Open the **Configurations** tab
* Under **Connect to Amazon Account**, click the button and sign in with Amazon, then approve access
* When it's done, the button shows **Connected - Click to Reconnect**
* Click **Save**

If your Amazon login ever expires, come back here and click **Connected - Click to Reconnect**.

**Create the Connection**

1. Go to **Connections** → **Create Connection**
2. **Select Source:** choose **API (Sync)**. No source configuration is needed. Click **Next**
3. **Select Destination:** choose **Amazon Ads (campaign)**
   * Under **Destination Credentials**, pick your saved configuration (for example **My Configuration**)
   * No destination configuration is needed
   * Click **Next**
4. **Review:** enter a clear **Connection Name** (for example sync\_api\_to\_amazon\_dsp\_campaign), check the source and destination, then click **Save Connection**

**Note the Connection ID**

* Open **My Connections** and copy the ID of your new connection. You send it as connectionId in every request.

**Start Sending Requests**

* Send requests to the MadConnect Sync API (see [How to Send a Request](amazon-dsp-campaign-management.md#how-to-send-a-request))
* Campaigns, ad sets and creatives start **PAUSED** (even if you send ACTIVE), so nothing spends money until you **activate** them

## How Amazon DSP Ads Are Organized

```
DSP advertiser
 └── Campaign        your goal, flight dates and total budget
      └── Ad Set   bid, schedule, pacing and inventory type
           ├── Target    who or what you reach (keyword, product, audience, place, device…)
           └── Creative  the ad people see (image, video, audio or a third-party tag)
Creative asset       the image or video file a creative uses
```

**Build in this order:**

1. **Creative assets** — register your image or video (you get an assetId)
2. **Campaign** — you get a campaignId
3. **Ad Set** — inside the campaign (you get an adSetId)
4. **Targets** — inside the ad set
5. **Creative** — inside the ad set, using the assetId. This one request also places the creative in the ad set. Save customFields.adAssociationId from the answer: you need it to turn the creative on or off later

Each step gives you an ID that you use in the next step.

## Supported Actions

| Action           | Campaign | Ad Set | Target | Creative | Creative Asset |
| ---------------- | -------- | ------ | ------ | -------- | -------------- |
| create           | ✅        | ✅      | ✅      | ✅        | ✅              |
| get              | ✅        | ✅      | ✅      | ✅        | ✅              |
| list             | ✅        | ✅      | ✅      | ✅        | ✅              |
| update           | ✅        | ✅      | ❌      | ✅        | ❌              |
| activate / pause | ✅        | ✅      | ❌      | ✅        | ❌              |
| delete           | ❌        | ❌      | ✅      | ❌        | ❌              |

* **pause** stops something; you can turn it on again with **activate**
* **delete** removes a target forever. Amazon has no delete for campaigns, ad sets or creatives — use **pause** instead
* **update** changes only the fields you send. A target cannot be changed: delete it and create a new one
* A creative asset cannot be changed or deleted: register a new version instead

### IDs Each Action Needs

Every action on campaigns, ad sets, targets and creatives also needs accountId.

| Action           | Campaign   | Ad Set     | Target             | Creative   | Creative Asset      |
| ---------------- | ---------- | ---------- | ------------------ | ---------- | ------------------- |
| create           | accountId  | campaignId | adSetId            | adSetId    | —                   |
| get              | campaignId | adSetId    | adSetId + targetId | creativeId | profileId + assetId |
| list             | accountId  | accountId  | accountId          | accountId  | profileId           |
| update           | campaignId | adSetId    | —                  | creativeId | —                   |
| activate / pause | campaignId | adSetId    | —                  | creativeId | —                   |
| delete           | —          | —          | targetId           | —          | —                   |

The IDs must belong together: the target or creative must be inside that ad set, and the ad set inside that campaign. Otherwise Amazon answers "not found".

## How to Send a Request

Send every request to:

```
POST <MadConnect Sync API address>/gateway/v1/sync/execute
```

with your MadConnect token in the headers. Add the header rawResponse: true if you also want Amazon's original answer back (see below). The body always looks like this:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "q3-campaign-001",
  "waitForResult": true,
  "payload": { "...": "the details" }
}
```

| Field          | What to put                                                                                                                                | Required    |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------- |
| connectionId   | Your connection ID                                                                                                                         | Yes         |
| resource       | campaign, adset, target, creative or creativeAsset                                                                                         | Yes         |
| operation      | create, get, list, update, activate, pause or delete                                                                                       | Yes         |
| idempotencyKey | A new unique name for each request (letters, numbers, - \_ . :). Sending the same key again returns the same result and does nothing twice | Yes         |
| waitForResult  | true = wait for the answer, false = get the answer later                                                                                   | Recommended |
| correlationId  | Your own tracking ID                                                                                                                       | No          |
| payload        | The details of what you want (see the field tables below)                                                                                  | Yes         |

Note: Amazon calls a creative an "ad". You always send creativeId; MadConnect sends it to Amazon as adId.

### The Answer You Get Back

```json
{
  "runId": "731e01a6-8dd9-4aa0-8b0f-4685821b2d0f",
  "status": "SUCCESS",
  "result": { "campaignId": "587673741928966411", "name": "Q3 Brand Campaign", "status": "PAUSED" },
  "platformResponse": { "...": "Amazon's answer, unchanged (only with the rawResponse: true header, or when Amazon refused)" },
  "errors": null
}
```

| Part             | Meaning                                                                                                                                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| status           | SUCCESS or FAILED — check this first                                                                                                                                                                                                         |
| result           | The object in MadConnect's standard field names, including its ID (campaignId, adSetId, targetId, creativeId or assetId). On delete, the IDs that were deleted. null when the request failed                                                 |
| platformResponse | Amazon's own answer, exactly as it came. **Always included when Amazon refused the request.** On success, only when the request sends the header rawResponse: true. Never included when MadConnect stopped the request before calling Amazon |
| errors           | null on success; when the request failed, the list of reasons (see [Errors](amazon-dsp-campaign-management.md#errors))                                                                                                                       |
| runId, pollUrl   | The ID of this request, and where to fetch the result again                                                                                                                                                                                  |

* Money comes back in normal amounts (50 means 50.00)
* Times come back in UTC (ending in Z)
* Amazon details that have no standard name come back under customFields, using Amazon's own names. Inside a list item (a budget, flight, frequency cap, fee or label) they come back under that item's own customFields, e.g. budget\[0].customFields.budgetValue.monetaryBudgetValue.monetaryBudget.currencyCode

#### Fields Only in the Answer

Most fields come back under the same name you send them with. These are only ever in the answer (never sent in a request):

| Resource         | Field                                                      | Amazon field                                   | Meaning                                                                                                         |
| ---------------- | ---------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Campaign, Ad Set | status = ARCHIVED                                          | state                                          | Permanently stopped. Can be read and used as a list filter, never set                                           |
| Creative         | customFields.deliveryStatus / customFields.deliveryReasons | status.deliveryStatus / status.deliveryReasons | Whether the ad is delivering, and why not (e.g. AD\_POLICING\_PENDING\_REVIEW, CAMPAIGN\_PAUSED)                |
| Creative         | customFields.lastUpdatedDateTime                           | lastUpdatedDateTime                            | When Amazon last changed the ad                                                                                 |
| Creative         | customFields.marketplaceScope                              | marketplaceScope                               | Which Amazon stores the ad covers                                                                               |
| Creative         | customFields.creative                                      | creative                                       | A creative type this connector does not create (made in Amazon's own tools), returned exactly as Amazon sent it |

### OpenAPI Specification

Every request and every reply is also described in an OpenAPI 3.1 file (amazon\_campaign\_universal\_openapi\_spec.yaml). resource and operation choose the action, and the file lists each action's fields, allowed values and "required only if…" rules (for example, a VIDEO creative needs payload.video.assetId). MadConnect checks every request against this file before anything is sent to Amazon; when something does not match, details.errorMessage says what to fix in plain words (for example Amazon campaign create requires at least one of payload.countries or payload.customFields.marketplaces to be set.). You can also check a request against the file yourself before sending it.

### Long Requests

With "waitForResult": true, MadConnect waits up to about 25 seconds. If it takes longer (for example registering a large video), or if you sent false, you get:

```json
{ "runId": "de686eda-cc07-4e25-9fc5-fea9182b2d87", "status": "PENDING" }
```

Ask for the result with:

```
GET <MadConnect Sync API address>/gateway/v1/sync/runs/de686eda-cc07-4e25-9fc5-fea9182b2d87
```

PENDING or RUNNING — ask again in a few seconds. SUCCESS or FAILED — done. TIMEOUT — it took too long; try again.

### Lists, Page by Page

Send pageSize as a whole number. MadConnect sends it as is, and Amazon checks it against its own limits below. If you leave it out, MadConnect sends no size and Amazon uses its own default:

| List                       | pageSize  | Left out, Amazon gives |
| -------------------------- | --------- | ---------------------- |
| Campaign, Ad Set, Creative | 1 to 100  | 100 per page           |
| Target                     | 1 to 5000 | 5000 per page          |
| Creative Asset             | 1 to 500  | 25 per page            |

A pageSize outside the range is refused by Amazon, and you get Amazon's message back.

```json
"payload": { "accountId": "520724305968518499", "pageSize": 50 }
```

The answer holds the records (campaigns, adSets, targets, creatives or assets) plus pageSize (the size you sent, or Amazon's default from the table if you sent none), nextPageToken and hasMore. For the next page, send the same request with "pageToken": "". Stop when hasMore is false.

Optional filters:

| Resource       | Filter fields                                                                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Campaign       | campaignId, status (ACTIVE, PAUSED, ARCHIVED); several at once: customFields.campaignIds\[] (up to 1,000), customFields.statuses\[]                             |
| Ad Set         | campaignId, adSetId, status; several at once: customFields.campaignIds\[] (up to 100), customFields.adSetIds\[] (up to 1,000), customFields.statuses\[]         |
| Target         | adSetId, targetType; several at once: customFields.adSetIds\[] (up to 100), customFields.targetTypes\[], customFields.statuses\[]                               |
| Creative       | several at once: customFields.creativeIds\[] (up to 100)                                                                                                        |
| Creative asset | asset.searchText, customFields.filterCriteria, customFields.sortCriteria (see [Creative Asset Fields](amazon-dsp-campaign-management.md#creative-asset-fields)) |

### About customFields

Most settings have a standard MadConnect name (like payload.name or payload.budget\[].amount). A few Amazon-only settings go under payload.customFields, using Amazon's own names (already camelCase) — for example Amazon's creativeRotationType stays customFields.creativeRotationType. An unknown name is refused with a clear message.

## Using This Connector from an AI Agent

Once agent access is set up on your MadConnect account, Claude, ChatGPT and Gemini can run this connector's actions through your API (Sync) connection.

Example prompts:

* Create a paused Amazon DSP campaign called Holiday Launch with a $500 daily budget
* List the campaigns in my Amazon DSP advertiser account
* Pause the Fall Prospecting ad set

Campaigns, ad sets and creatives are created paused and stay paused until someone activates them.

## Data Dictionary

All money is sent in normal amounts (50 = 50.00 in your advertiser's currency). Dates use the format 2026-07-01T00:00:00Z. Include your time zone (Z for UTC, or like -07:00).

**Money is in normal amounts.** Amazon's API also uses normal amounts, so what you send is what Amazon gets: send 1000 for a 1,000.00 daily budget. Fee percentages are numbers from 0 to 100: send 5 for 5%, not 0.05.

### Campaign Fields

"resource": "campaign"

| Standard Field                                                                 | Amazon Field                                                           | Meaning and Values                                                                                                             | Required                                      |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| payload.accountId                                                              | Amazon-Ads-AccountId (header)                                          | Your DSP advertiser account ID                                                                                                 | Yes                                           |
| payload.campaignId                                                             | campaignId                                                             | Which campaign                                                                                                                 | For get, update, activate, pause              |
| payload.name                                                                   | name                                                                   | The campaign's name                                                                                                            | Yes                                           |
| payload.status                                                                 | state                                                                  | ACTIVE or PAUSED. On create it is always PAUSED, even if you send ACTIVE (no error); use **activate** / **pause** to change it | No                                            |
| payload.adProduct                                                              | adProduct                                                              | Only AMAZON\_DSP (Amazon DSP's only ad product); it is also sent when you leave it out                                         | No                                            |
| payload.countries\[]                                                           | countries                                                              | One country code, e.g. \["US"]. Cannot change later                                                                            | Yes, unless customFields.marketplaces is sent |
| payload.adomains\[]                                                            | adomains                                                               | Your advertiser website domains, e.g. \["example.com"]                                                                         | No                                            |
| payload.bid\[].strategy                                                        | optimizations.bidSettings.bidStrategy                                  | SPEND\_BUDGET\_IN\_FULL or PRIORITIZE\_KPI\_TARGET                                                                             | Yes                                           |
| payload.budget\[].timeUnit                                                     | budgets\[].recurrenceTimePeriod                                        | DAILY, LIFETIME or MONTHLY. Up to 2 budgets                                                                                    | No                                            |
| payload.budget\[].amount                                                       | budgets\[].budgetValue.monetaryBudgetValue.monetaryBudget.value        | The budget amount                                                                                                              | With a budget                                 |
| payload.flight\[].startDate / endDate                                          | flights\[].startDateTime / endDateTime                                 | When the flight runs. Up to 150 flights                                                                                        | Yes                                           |
| payload.flight\[].budget                                                       | flights\[].budget.budgetValue.monetaryBudgetValue.monetaryBudget.value | The flight's budget. Every flight needs its own; budget\[] is the separate repeating (daily / lifetime) budget                 | Yes                                           |
| payload.flight\[].id / name                                                    | flights\[].flightId / name                                             | An existing flight's ID (to change it on update) and its name                                                                  | No                                            |
| payload.frequency\[].maxImpressions                                            | frequencies\[].eventMaxCount                                           | Most times one person sees the ad. Up to 3 caps                                                                                | No                                            |
| payload.frequency\[].timeUnit / timeUnitCount                                  | frequencies\[].timeUnit / timeCount                                    | DAYS, HOURS or MINUTES, and how many                                                                                           | With a cap                                    |
| payload.frequency\[].frequencyTargetingSetting                                 | frequencies\[].frequencyTargetingSetting                               | USER or HOUSEHOLD                                                                                                              | With a cap                                    |
| payload.fees.feeType                                                           | fees\[].feeType                                                        | AGENCY                                                                                                                         | No                                            |
| payload.fees.feeValue / feeValueType                                           | fees\[].feeValue / feeValueType                                        | The fee, 0–100 (5 = 5%), and PERCENTAGE\_OF\_BUDGET                                                                            | With a fee                                    |
| payload.app.applicationId                                                      | skanAppId                                                              | Your iOS App Store app ID (app campaigns using Apple's SKAdNetwork)                                                            | No                                            |
| payload.customFields.marketplaces\[]                                           | marketplaces                                                           | One Amazon marketplace code, instead of countries. Cannot change later                                                         | No                                            |
| payload.customFields.purchaseOrderNumber                                       | purchaseOrderNumber                                                    | Your purchase order number. Send null on update to clear it                                                                    | No                                            |
| payload.customFields.optimizations.goalSettings.kpi / kpiValue                 | optimizations.goalSettings.kpi / kpiValue                              | The goal Amazon optimizes for (e.g. REACH) and its target value                                                                | No                                            |
| payload.customFields.optimizations.budgetSettings.budgetAllocation             | optimizations.budgetSettings.budgetAllocation                          | AUTO or MANUAL                                                                                                                 | No                                            |
| payload.customFields.optimizations.budgetSettings.flightBudgetRolloverStrategy | optimizations.budgetSettings.flightBudgetRolloverStrategy              | NO\_ROLLOVER, PRIOR\_BUDGET\_ROLLOVER, CUMULATIVE\_BUDGET\_ROLLOVER                                                            | No                                            |
| payload.customFields.optimizations.primaryInventoryTypes\[]                    | optimizations.primaryInventoryTypes                                    | AUDIO, DISPLAY, VIDEO\_OLV, VIDEO\_STV                                                                                         | No                                            |
| payload.customFields.autoCreationSettings.autoManageCampaign                   | autoCreationSettings.autoManageCampaign                                | true = let Amazon manage the campaign                                                                                          | No                                            |
| payload.customFields.tags\[]                                                   | tags                                                                   | Labels: \[{ "key": "COMMENTS", "value": "Q3 push" }]                                                                           | No                                            |

**Can be updated:** name, bid strategy, budgets, flights, frequency caps, fees, domains, app ID and the customFields settings. **Fixed after create:** ad product, countries and marketplaces. **Status is not changed by update:** use **activate** or **pause** (an update that sends status is refused).

### Ad Set Fields

"resource": "adset"

| Standard Field                                                                          | Amazon Field                                                       | Meaning and Values                                                                                                                                                                                                                                  | Required                         |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| payload.accountId                                                                       | Amazon-Ads-AccountId (header)                                      | Your DSP advertiser account ID                                                                                                                                                                                                                      | Yes                              |
| payload.campaignId                                                                      | campaignId                                                         | The campaign it belongs to. Cannot change later                                                                                                                                                                                                     | Yes                              |
| payload.adSetId                                                                         | adGroupId                                                          | Which ad set                                                                                                                                                                                                                                        | For get, update, activate, pause |
| payload.name                                                                            | name                                                               | The ad set's name                                                                                                                                                                                                                                   | Yes                              |
| payload.status                                                                          | state                                                              | ACTIVE or PAUSED. On create it is always PAUSED, even if you send ACTIVE (no error); use **activate** / **pause** to change it                                                                                                                      | No                               |
| payload.startTime / payload.endTime                                                     | startDateTime / endDateTime                                        | When it runs (separate from the campaign's flight)                                                                                                                                                                                                  | Yes                              |
| payload.bid\[].amount                                                                   | bid.baseBid                                                        | Your base bid (CPM)                                                                                                                                                                                                                                 | Yes                              |
| payload.bid\[].strategy                                                                 | optimization.bidStrategy                                           | SPEND\_BUDGET\_IN\_FULL, PRIORITIZE\_KPI\_TARGET or USE\_CAMPAIGN\_STRATEGY                                                                                                                                                                         | Yes                              |
| payload.pacing.deliveryCurve                                                            | pacing.deliveryProfile                                             | ASAP (spend right away), EVEN (spread evenly) or PACE\_AHEAD                                                                                                                                                                                        | Yes                              |
| payload.budget\[].timeUnit / amount                                                     | budgets\[].recurrenceTimePeriod / …monetaryBudget.value            | DAILY, LIFETIME or MONTHLY, and the amount. Up to 3 budgets                                                                                                                                                                                         | No                               |
| payload.frequency\[].max                                                                | frequencies\[].eventMaxCount                                       | Most times one person sees the ad (campaigns call this maxImpressions). Up to 3 caps                                                                                                                                                                | No                               |
| payload.frequency\[].timeUnit / timeUnitCount / frequencyTargetingSetting               | frequencies\[].timeUnit / timeCount / frequencyTargetingSetting    | Same as campaign                                                                                                                                                                                                                                    | With a cap                       |
| payload.fees.feeType                                                                    | fees\[].feeType                                                    | AMAZON\_AUDIENCE, AMAZON\_DSP, MANAGED\_SERVICE\_FEE, OMNICHANNEL\_METRICS, THIRD\_PARTY\_APPLIED, THIRD\_PARTY\_AUDIENCE, THIRD\_PARTY\_TARGETING. One fee here; for more (Amazon allows up to 7) send Amazon's own fees list in customFields.fees | No                               |
| payload.fees.feeValue                                                                   | fees\[].feeValue                                                   | The fee amount                                                                                                                                                                                                                                      | With a fee                       |
| payload.fees.thirdPartyProvider                                                         | fees\[].thirdPartyProvider                                         | COM\_SCORE, CPM\_1, CPM\_2, CPM\_3, DOUBLE\_CLICK\_CAMPAIGN\_MANAGER, DOUBLE\_VERIFY, INTEGRAL\_AD\_SCIENCE                                                                                                                                         | With a fee                       |
| payload.fees.addToBudgetSpentAmount                                                     | fees\[].addToBudgetSpentAmount                                     | true = the fee counts against the budget                                                                                                                                                                                                            | With a fee                       |
| payload.customFields.advertisedProductCategoryIds\[]                                    | advertisedProductCategoryIds                                       | 1–500 product category IDs, e.g. \["493"]                                                                                                                                                                                                           | Yes                              |
| payload.customFields.creativeRotationType                                               | creativeRotationType                                               | RANDOM or WEIGHTED                                                                                                                                                                                                                                  | Yes                              |
| payload.customFields.inventoryType                                                      | inventoryType                                                      | AAP\_MOBILE\_APP, AMAZON\_MOBILE\_DISPLAY, AUDIO, AUDIO\_AMAZON\_DEAL, DISPLAY, LIVE\_EVENTS, ONLINE\_VIDEO, PODCAST, STANDARD\_DISPLAY, STREAMING\_TV, STREAMING\_TV\_AMAZON\_DEAL, VIDEO. Cannot change later                                     | Yes                              |
| payload.customFields.targetingSettings.amazonViewability.viewabilityTier                | targetingSettings.amazonViewability.viewabilityTier                | ALL\_TIERS, LESS\_THAN\_40\_PERCENT, GREATER\_THAN\_40\_PERCENT … GREATER\_THAN\_70\_PERCENT                                                                                                                                                        | Yes                              |
| payload.customFields.targetingSettings.amazonViewability.includeUnmeasurableImpressions | targetingSettings.amazonViewability.includeUnmeasurableImpressions | true = also buy impressions that cannot be measured                                                                                                                                                                                                 | Yes                              |
| payload.customFields.targetingSettings.timeZoneType                                     | targetingSettings.timeZoneType                                     | ADVERTISER\_REGION or VIEWER (for time-of-day targeting)                                                                                                                                                                                            | Yes                              |
| payload.customFields.targetingSettings.userLocationSignal                               | targetingSettings.userLocationSignal                               | CURRENT or MULTIPLE\_SIGNALS                                                                                                                                                                                                                        | Yes                              |
| payload.customFields.targetingSettings.automatedTargetingTactic                         | targetingSettings.automatedTargetingTactic                         | AWARENESS, CUSTOMER\_ACQUISITION, MAXIMIZE\_PERFORMANCE, PROSPECTING, REMARKETING, RETENTION, SEARCH. Create only                                                                                                                                   | No                               |
| payload.customFields.targetingSettings.defaultAudienceTargetingMatchType                | targetingSettings.defaultAudienceTargetingMatchType                | EXACT or SIMILAR                                                                                                                                                                                                                                    | No                               |
| payload.customFields.targetingSettings.enableLanguageTargeting                          | targetingSettings.enableLanguageTargeting                          | true = serve only where the language matches the creative                                                                                                                                                                                           | No                               |
| payload.customFields.targetingSettings.tacticsConvertersExclusionType                   | targetingSettings.tacticsConvertersExclusionType                   | NO\_EXCLUSION or RECENT\_CONVERTERS                                                                                                                                                                                                                 | No                               |
| payload.customFields.targetingSettings.targetedPGDealId                                 | targetingSettings.targetedPGDealId                                 | A programmatic guaranteed deal ID                                                                                                                                                                                                                   | No                               |
| payload.customFields.targetingSettings.videoCompletionTier                              | targetingSettings.videoCompletionTier                              | ALL\_TIERS or GREATER\_THAN\_10\_PERCENT … GREATER\_THAN\_90\_PERCENT                                                                                                                                                                               | No                               |
| payload.customFields.bid.maxAverageBid                                                  | bid.maxAverageBid                                                  | Highest average bid                                                                                                                                                                                                                                 | No                               |
| payload.customFields.optimization.budgetSettings.budgetAllocation / dailyMinSpendValue  | optimization.budgetSettings.budgetAllocation / dailyMinSpendValue  | AUTO or MANUAL, and a daily minimum spend                                                                                                                                                                                                           | No                               |
| payload.customFields.purchaseOrderNumber                                                | purchaseOrderNumber                                                | Your purchase order number. Send null on update to clear it                                                                                                                                                                                         | No                               |
| payload.customFields.tags\[]                                                            | tags                                                               | One label: \[{ "key": "COMMENTS", "value": "Q4 launch" }]                                                                                                                                                                                           | No                               |

**Can be updated:** name, dates, bid, pacing, budgets, frequency caps, fees and the customFields settings. **Fixed after create:** campaign, inventory type and automated targeting tactic. **Status is not changed by update:** use **activate** or **pause** (an update that sends status is refused).

### Target Fields

"resource": "target". Each target is one kind, chosen with payload.targetType. Send only the fields for that kind.

| Standard Field     | Amazon Field                  | Meaning and Values                                                                                                                     | Required          |
| ------------------ | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| payload.accountId  | Amazon-Ads-AccountId (header) | Your DSP advertiser account ID                                                                                                         | Yes               |
| payload.adSetId    | adGroupId                     | The ad set it belongs to                                                                                                               | Yes (create, get) |
| payload.targetId   | targetId                      | Which target                                                                                                                           | For get           |
| payload.targetId   | targetIds (one-item list)     | The one target to delete — one target per call                                                                                         | For delete        |
| payload.targetType | targetType                    | The kind of target (table below)                                                                                                       | Yes               |
| payload.status     | state                         | ACTIVE or PAUSED. A target is always created active (sent to Amazon as ENABLED), whatever you send, because it cannot be changed later | No                |
| payload.negative   | negative                      | true = leave these out (exclusion). Default false                                                                                      | No                |

**Target types and their fields:**

| targetType                                                                                   | Standard Fields                                                                                                                                            | Amazon Field                                                                 | Example                                                                                                 |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| KEYWORD                                                                                      | keyword, matchType                                                                                                                                         | targetDetails.keywordTarget.keyword / matchType                              | "keyword": "wireless headphones", "matchType": "BROAD"                                                  |
| PRODUCT                                                                                      | product.id, product.type, matchType                                                                                                                        | targetDetails.productTarget.product.productId / productIdType / matchType    | "product": { "id": "B08XYZ1234", "type": "ASIN" }                                                       |
| PRODUCT\_CATEGORY                                                                            | product.categoryId                                                                                                                                         | targetDetails.productCategoryTarget…productCategoryId                        | "product": { "categoryId": "493" }                                                                      |
| AUDIENCE                                                                                     | audience.id, audience.groupId, audience.inGroupOperator, audience.acrossGroupOperator (ALL or ANY)                                                         | targetDetails.audienceTarget.\*                                              | "audience": { "id": "778899" }                                                                          |
| LOCATION                                                                                     | locationId                                                                                                                                                 | targetDetails.locationTarget.locationId                                      | "locationId": "loc-123"                                                                                 |
| APP                                                                                          | app.applicationId, app.type (MOBILE, STREAMING\_TV)                                                                                                        | targetDetails.appTarget.appId / appType                                      | "app": { "applicationId": "com.example.app", "type": "MOBILE" }                                         |
| DEVICE                                                                                       | device.type (MOBILE, DESKTOP, CONNECTED\_TV, CONNECTED\_DEVICE), device.os (IOS, ANDROID), device.environment (APP, WEB), device.orientation, device.model | targetDetails.deviceTarget.\*                                                | "device": { "type": "MOBILE" }                                                                          |
| DAYPART                                                                                      | daypart.dayOfWeek, daypart.startTime, daypart.endTime                                                                                                      | targetDetails.dayPartTarget.dayOfWeek / timeOfDay                            | "daypart": { "dayOfWeek": "MONDAY", "startTime": "09:00Z", "endTime": "17:00Z" }                        |
| CONTENT\_CATEGORY / CONTENT\_GENRE                                                           | content.category / content.genre                                                                                                                           | targetDetails.contentCategoryTarget / contentGenreTarget                     | "content": { "genre": "COMEDY" }                                                                        |
| VIDEO\_CONTENT\_DURATION                                                                     | content.duration                                                                                                                                           | targetDetails.videoContentDurationTarget.duration                            | —                                                                                                       |
| BRAND\_SAFETY\_TIER                                                                          | brandSafety.tier (STANDARD, EXPANDED, RESTRICTIVE)                                                                                                         | targetDetails.brandSafetyTierTarget.brandSafetyTier                          | "brandSafety": { "tier": "STANDARD" }                                                                   |
| BRAND\_SAFETY\_CATEGORY                                                                      | brandSafety.category                                                                                                                                       | targetDetails.brandSafetyCategoryTarget.brandSafetyCategory                  | —                                                                                                       |
| INVENTORY\_SOURCE                                                                            | inventorySource.id, inventorySource.type (AMAZON, APD, DEAL, INVENTORY\_GROUP, THIRD\_PARTY\_EXCHANGE)                                                     | targetDetails.inventorySourceTarget.\*                                       | "inventorySource": { "id": "src-123", "type": "DEAL" }                                                  |
| VIDEO\_AD\_FORMAT                                                                            | adFormat.type (INSTREAM, OUTSTREAM, FULL\_EPISODE\_PLAYER)                                                                                                 | targetDetails.videoAdFormatTarget.videoAdFormat                              | —                                                                                                       |
| CONTENT\_INSTREAM\_POSITION / CONTENT\_OUTSTREAM\_POSITION                                   | adFormat.instreamPosition (PRE\_ROLL, MID\_ROLL, POST\_ROLL, UNKNOWN) / adFormat.outstreamPosition                                                         | targetDetails.contentInstreamPositionTarget / contentOutstreamPositionTarget | —                                                                                                       |
| FOLD\_POSITION / NATIVE\_CONTENT\_POSITION                                                   | position.fold / position.native                                                                                                                            | targetDetails.foldPositionTarget / nativeContentPositionTarget               | —                                                                                                       |
| PLACEMENT\_TYPE                                                                              | placementType                                                                                                                                              | targetDetails.placementTypeTarget.placementType                              | —                                                                                                       |
| DOMAIN, CONTENT\_RATING, THIRD\_PARTY, THEME, AD\_INITIATION, AD\_PLAYER\_SIZE, SKIPPABILITY | `customFields.targetDetails.<kind>Target.*` (Amazon's own names)                                                                                           | `targetDetails.<kind>Target.*`                                               | "customFields": { "targetDetails": { "skippabilityTarget": { "skippabilityType": "NON\_SKIPPABLE" } } } |

**Targets cannot be updated.** To change one, delete it and create a new one.

### Creative Fields

"resource": "creative". Register the image, video or audio file first as a creative asset.

| Standard Field                       | Amazon Field                  | Meaning and Values                                                                                                                                                                                                                                                                                                              | Required                                                  |
| ------------------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| payload.accountId                    | Amazon-Ads-AccountId (header) | Your DSP advertiser account ID                                                                                                                                                                                                                                                                                                  | Yes                                                       |
| payload.adSetId                      | adGroupId (its own link call) | Which ad set this ad belongs to. Amazon's ad has no field for this — creating a creative also creates a separate link between the ad and the ad set. Cannot change later                                                                                                                                                        | Yes (create)                                              |
| payload.creativeId                   | adId                          | Which creative                                                                                                                                                                                                                                                                                                                  | For get, update, activate, pause                          |
| payload.format.adType                | adType                        | DISPLAY, VIDEO, AUDIO or THIRD\_PARTY. Cannot change later                                                                                                                                                                                                                                                                      | Yes (create)                                              |
| payload.format.adProduct             | adProduct                     | Only AMAZON\_DSP (Amazon DSP's only ad product); it is also sent when you leave it out                                                                                                                                                                                                                                          | No                                                        |
| payload.name                         | name                          | The creative's name                                                                                                                                                                                                                                                                                                             | Yes (create)                                              |
| payload.status                       | _(its own link call)_         | ACTIVE or PAUSED (ACTIVE is sent to Amazon as ENABLED). This controls the ad set link, not the ad itself — the ad is always created ENABLED and stays that way. On create the link is always PAUSED, even if you send ACTIVE (no error); use **activate** to turn it on. Update cannot change it: use **activate** or **pause** | No                                                        |
| payload.startTime                    | _(its own link call)_         | When this ad starts running in this ad set. Leave it out and it runs for the ad set's whole schedule                                                                                                                                                                                                                            | No                                                        |
| payload.endTime                      | _(its own link call)_         | When this ad stops running in this ad set                                                                                                                                                                                                                                                                                       | No                                                        |
| payload.language                     | `<type>Settings.language`     | Locale, e.g. en\_US                                                                                                                                                                                                                                                                                                             | Yes                                                       |
| payload.marketplaces\[]              | marketplaces                  | Which Amazon stores the ad applies to                                                                                                                                                                                                                                                                                           | No                                                        |
| payload.customFields.tags\[]         | tags                          | Labels: \[{ "key": "COMMENTS", "value": "Q3" }]                                                                                                                                                                                                                                                                                 | No                                                        |
| payload.customFields.weight          | _(its own link call)_         | Only matters if the ad set splits traffic between several ads — this ad's share                                                                                                                                                                                                                                                 | No                                                        |
| payload.customFields.adAssociationId | _(its own link call)_         | The id of the ad-to-ad-set link. Always sent back when the ad is created. Send it back to change startTime, endTime or weight (update) or the status (activate / pause)                                                                                                                                                         | Yes, for update/activate/pause when changing any of those |

**Creative types:**

| format.adType | What the ad is                                                                                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DISPLAY       | An image ad. **1 image per ad** for now (Amazon allows up to 20)                                                                                                                                                           |
| VIDEO         | A video ad, online video or streaming TV                                                                                                                                                                                   |
| AUDIO         | A sound ad (podcast, streaming audio), always with one companion image on screen                                                                                                                                           |
| THIRD\_PARTY  | Served from your own ad server; no file is uploaded to Amazon                                                                                                                                                              |
| COMPONENT     | **Not supported.** Amazon builds this ad from many pieces (headlines and several image shapes); each needs its own upload, so one ad would take 9 to 43 Amazon calls. Sending it is refused before anything reaches Amazon |

**Extra fields by creative type:**

| Creative Type | Standard Field                                                  | Amazon Field                                            | Meaning                                                                                                                              | Required             |
| ------------- | --------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------- |
| DISPLAY       | payload.image\[].assetId / assetVersion                         | standardDisplaySettings.customImages\[]                 | The image (exactly 1)                                                                                                                | Yes                  |
|               | payload.image\[].crop.top / left / width / height / applyBorder | customImages\[].formatProperties\[]                     | Crop the image                                                                                                                       | No                   |
|               | payload.creativeSizes\[].width / height                         | standardDisplaySettings.creativeSizes\[]                | Ad size in pixels, e.g. 300 x 250                                                                                                    | Yes                  |
|               | payload.compliance.adChoicesPosition                            | standardDisplaySettings.adChoicesPosition               | TOP\_RIGHT, TOP\_LEFT, BOTTOM\_RIGHT, BOTTOM\_LEFT                                                                                   | Yes                  |
|               | payload.display.callToAction.url + deepLinkingBehavior          | …clickToUrlDisplayCallToActionSettings                  | Where the ad links to, and ENABLED / DISABLED app links (send both)                                                                  | No                   |
|               | payload.display.tracking.clickUrls\[] / impressionUrls\[]       | clickTrackingUrls / impressionTrackingUrls              | Tracking links: \[{ "url": "https://…" }]                                                                                            | No                   |
| VIDEO         | payload.video.assetId / assetVersion                            | onlineVideoSettings.videos / streamingTvSettings.videos | The video                                                                                                                            | Yes                  |
|               | payload.video.format.subType                                    | —                                                       | ONLINE (default) or STREAMING\_TV                                                                                                    | No                   |
|               | payload.video.products\[].productId / productIdType             | …Settings.products                                      | Advertised products (ASIN). Online video: 1 product; streaming TV: several                                                           | No                   |
|               | payload.video.callToAction.configurations\[]                    | …Settings.callToActions\[]                              | Buttons: type ADD\_TO\_CART (needs position), CLICK\_TO\_URL (needs url + deepLinkingBehavior) or LEARN\_MORE (needs position + url) | No                   |
|               | payload.video.tracking.clickUrls\[] / impressionUrls\[]         | clickTrackingUrls / impressionTrackingUrls              | Tracking links. Streaming TV has impression tracking only                                                                            | No                   |
| AUDIO         | payload.audio.assetId / assetVersion                            | standardAudioSettings.audio                             | The audio file                                                                                                                       | Yes                  |
|               | payload.image\[]                                                | standardAudioSettings.companionImages                   | The companion image (exactly 1)                                                                                                      | Yes                  |
|               | payload.copy.headline                                           | standardAudioSettings.headlines                         | Headline, max 20 characters                                                                                                          | Yes                  |
|               | payload.audio.callToAction.url                                  | …clickToUrlAudioCallToActionSettings.url                | Where the ad links to                                                                                                                | No                   |
|               | payload.audio.products\[].productId / productIdType             | standardAudioSettings.products\[]                       | Advertised products (ASIN)                                                                                                           | No                   |
|               | payload.audio.tracking.impressionUrls\[]                        | impressionTrackingUrls                                  | Impression tracking links (audio has no click tracking)                                                                              | No                   |
| THIRD\_PARTY  | payload.thirdParty.format.subType                               | —                                                       | DISPLAY or VIDEO                                                                                                                     | Yes                  |
|               | payload.thirdParty.tagHostingSource                             | thirdPartyDisplaySettings.thirdPartyTagHostingSource    | Your ad tag (DISPLAY)                                                                                                                | Yes, unless hostedBy |
|               | payload.thirdParty.vastUrl                                      | thirdPartyVideoSettings.vastUrl                         | Your VAST link (VIDEO)                                                                                                               | Yes, unless hostedBy |
|               | payload.thirdParty.hostedBy                                     | publisherHostedCreativeSource                           | GOOGLE\_AD\_MANAGER                                                                                                                  | No                   |
|               | payload.thirdParty.additionalHtml                               | thirdPartyDisplaySettings.additionalHtml                | Extra HTML (DISPLAY)                                                                                                                 | No                   |
|               | payload.creativeSizes\[], payload.compliance.adChoicesPosition  | same as DISPLAY                                         | DISPLAY only                                                                                                                         | With DISPLAY         |
|               | payload.thirdParty.tracking.clickUrls\[] / impressionUrls\[]    | clickTrackingUrls / impressionTrackingUrls              | Tracking links (click tracking for DISPLAY only)                                                                                     | No                   |

**Can be updated:** name, marketplaces, labels and the ad's content go in one update call. startTime, endTime and customFields.weight go in the same update call but need customFields.adAssociationId — send both kinds of change together and this still works, just as one call to you. **Fixed after create:** the ad set and the creative type.

**Not returned by get/list:** adSetId, status, startTime, endTime, customFields.weight and customFields.adAssociationId — get/list only read the ad itself, not its ad set link, so none of these come back on a read. They are only returned by create and update.

### Creative Asset Fields

"resource": "creativeAsset". Each create gives back an assetId that a creative uses. This uses Amazon's Creative Asset Library, which needs your **advertising profile ID** (profileId) to read assets.

| Standard Field                                                 | Amazon Field                             | Meaning and Values                                                                                                                                       | Required        |
| -------------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| payload.profileId                                              | Amazon-Advertising-API-Scope (header)    | Your advertising profile ID (not the advertiser account ID)                                                                                              | For get, list   |
| payload.accountId                                              | Amazon-Ads-AccountId (header)            | Your DSP advertiser account ID                                                                                                                           | No              |
| payload.asset.source                                           | —                                        | How the file is sent. Only url: a public link MadConnect downloads                                                                                       | No              |
| payload.asset.details\[0].url                                  | url                                      | A public https:// link to the file. MadConnect downloads it, checks it, and uploads it to Amazon. One file only. The older payload.asset.url still works | Yes (create)    |
| payload.asset.details\[0].fileType                             | —                                        | The file's format: jpg, jpeg, png, mp4, mov, wmv or avi. If you send it, it must match the real file                                                     | No              |
| payload.asset.details\[0].fileSize                             | —                                        | The file size in bytes. If you send it, it must match the real file                                                                                      | No              |
| payload.asset.name                                             | name                                     | The asset's name                                                                                                                                         | Yes (create)    |
| payload.asset.type                                             | assetType                                | IMAGE or VIDEO                                                                                                                                           | Yes (create)    |
| payload.asset.subType\[]                                       | assetSubTypeList                         | LOGO, PRODUCT\_IMAGE, AUTHOR\_IMAGE, LIFESTYLE\_IMAGE, OTHER\_IMAGE, BACKGROUND\_VIDEO                                                                   | No              |
| payload.asset.versionInfo.linkedAssetId / versionNotes         | versionInfo.linkedAssetId / versionNotes | Register a new version of an existing asset, with notes                                                                                                  | No              |
| payload.customFields.registrationContext.associatedPrograms\[] | registrationContext.associatedPrograms   | programName AMAZON\_DSP + metadata.dspAdvertiserId (your advertiser account ID)                                                                          | Yes for DSP     |
| payload.customFields.asinList\[]                               | asinList                                 | Products shown in the asset                                                                                                                              | No              |
| payload.customFields.tags\[]                                   | tags                                     | Labels as plain text: \["summer\_sale"]                                                                                                                  | No              |
| payload.customFields.skipAssetSubTypesDetection                | skipAssetSubTypesDetection               | true = Amazon does not guess the sub-type                                                                                                                | No              |
| payload.assetId / payload.asset.version                        | assetId / version                        | Which asset (get). Leave out the version to get every version                                                                                            | assetId for get |
| payload.asset.searchText                                       | text                                     | Search words (list)                                                                                                                                      | No              |
| payload.customFields.filterCriteria.valueFilters\[]            | filterCriteria.valueFilters              | valueField (TAG, ASIN, CAMPAIGN\_NAME, CAMPAIGN\_ID, PROGRAM, ASSET\_TYPE, ASSET\_SUB\_TYPE, APPROVED\_AD\_POLICY, ASSET\_EXTENSION) + values\[]         | No              |
| payload.customFields.filterCriteria.rangeFilters\[]            | filterCriteria.rangeFilters              | field, min, max                                                                                                                                          | No              |
| payload.customFields.sortCriteria.field / order                | sortCriteria.field / order               | CREATED\_TIME, SIZE, NAME, IMAGE\_HEIGHT, IMAGE\_WIDTH, EXTENSION; ASC or DESC                                                                           | No              |

Creative assets cannot be updated or deleted through this connector. To change one, register a new version with asset.versionInfo.linkedAssetId.

**File check before upload.** MadConnect reads the first bytes of the downloaded file to find its real format; the file name or link does not matter. If the file is not allowed, nothing is uploaded to Amazon and the request is refused with a clear message, for example The file is gif; Amazon accepts jpg, png for IMAGE.

| Asset type | Formats            | Largest file |
| ---------- | ------------------ | ------------ |
| IMAGE      | jpg, png           | 5 MB         |
| VIDEO      | mp4, mov, wmv, avi | 500 MB       |

The video codec (for example H.264) is not checked by MadConnect. Amazon checks it, and each ad placement can have its own smaller limits (see Amazon's [ad specs](https://advertising.amazon.com/resources/ad-specs/)).

## Examples

### 1. Register an Image

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "q3-image-001",
  "waitForResult": true,
  "payload": {
    "profileId": "3211012345678901",
    "asset": {
      "name": "Summer Sale Banner",
      "type": "IMAGE",
      "source": "url",
      "details": [ { "url": "https://cdn.example.com/summer-sale.jpg", "fileType": "jpg" } ]
    },
    "customFields": {
      "registrationContext": {
        "associatedPrograms": [
          { "programName": "AMAZON_DSP", "metadata": { "dspAdvertiserId": "520724305968518499" } }
        ]
      }
    }
  }
}
```

The answer gives result.assetId and result.asset.version: use them as image\[].assetId and image\[].assetVersion in the creative.

### 2. Create a Campaign

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "q3-campaign-001",
  "waitForResult": true,
  "payload": {
    "accountId": "520724305968518499",
    "name": "Q3 Brand Campaign",
    "countries": ["US"],
    "bid": [ { "strategy": "SPEND_BUDGET_IN_FULL" } ],
    "budget": [ { "timeUnit": "DAILY", "amount": 1000 } ],
    "flight": [
      { "startDate": "2026-07-01T00:00:00Z", "endDate": "2026-09-30T23:59:59Z", "budget": 20000 }
    ]
  }
}
```

### 3. Create an Ad Set

US mobile app inventory, $2.50 base bid, $500 a day:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "create",
  "idempotencyKey": "q3-adset-001",
  "waitForResult": true,
  "payload": {
    "accountId": "520724305968518499",
    "campaignId": "<campaignId from step 2>",
    "name": "Fall Prospecting",
    "startTime": "2026-07-01T00:00:00Z",
    "endTime": "2026-09-30T23:59:59Z",
    "bid": [ { "amount": 2.5, "strategy": "PRIORITIZE_KPI_TARGET" } ],
    "pacing": { "deliveryCurve": "EVEN" },
    "budget": [ { "timeUnit": "DAILY", "amount": 500 } ],
    "customFields": {
      "advertisedProductCategoryIds": ["493"],
      "creativeRotationType": "RANDOM",
      "inventoryType": "AAP_MOBILE_APP",
      "targetingSettings": {
        "amazonViewability": { "includeUnmeasurableImpressions": false, "viewabilityTier": "ALL_TIERS" },
        "timeZoneType": "ADVERTISER_REGION",
        "userLocationSignal": "CURRENT"
      }
    }
  }
}
```

### 4. Add a Keyword Target

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "target",
  "operation": "create",
  "idempotencyKey": "q3-target-001",
  "waitForResult": true,
  "payload": {
    "accountId": "520724305968518499",
    "adSetId": "<adSetId from step 3>",
    "targetType": "KEYWORD",
    "keyword": "wireless headphones",
    "matchType": "BROAD"
  }
}
```

### 5. Create a Display Creative

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creative",
  "operation": "create",
  "idempotencyKey": "q3-creative-001",
  "waitForResult": true,
  "payload": {
    "accountId": "520724305968518499",
    "adSetId": "<adSetId from step 3>",
    "format": { "adType": "DISPLAY" },
    "name": "Summer Display Ad",
    "language": "en_US",
    "compliance": { "adChoicesPosition": "TOP_RIGHT" },
    "creativeSizes": [ { "width": 300, "height": 250 } ],
    "image": [ { "assetId": "<assetId from step 1>", "assetVersion": "1" } ],
    "display": {
      "callToAction": { "url": "https://www.amazon.com/dp/B08XYZ1234", "deepLinkingBehavior": "DISABLED" }
    }
  }
}
```

The answer (it also repeats every field you sent):

```json
{
  "status": "SUCCESS",
  "result": {
    "creativeId": "amzn1.ad.xyz",
    "adSetId": "991234567890123456",
    "name": "Summer Display Ad",
    "status": "PAUSED",
    "customFields": { "adAssociationId": "assoc-9f8e7d6c5b4a" }
  },
  "errors": null
}
```

Keep result.creativeId and customFields.adAssociationId: you need both to activate or pause the creative.

**Good to know about creatives and their ad set:**

* **One request does two things.** Amazon keeps the ad and its place in an ad set as two separate things (Amazon calls the second one an "ad association"). Creating a creative makes both for you.
* **What status means for a creative.** The ad itself is always switched on in Amazon. What you switch on or off is whether the ad runs in its ad set. A new creative always starts PAUSED in its ad set, even if you send ACTIVE, just like a new campaign or ad set. Activate it when you are ready.
* **Activate and pause work on that place in the ad set.** Activating a creative makes it start running in its ad set; pausing it stops it there. Both need customFields.adAssociationId.
* **Update does not change status.** Use activate or pause. Update can change the ad's content (name, image, text), and also when it runs in the ad set (startTime, endTime) and its share of the ad set's traffic (customFields.weight, used when the ad set's rotation is WEIGHTED). The last three need customFields.adAssociationId.
* **Save customFields.adAssociationId.** Only create and update return it. Get and list do not, and neither do they return adSetId, status, startTime, endTime or weight.
* **A creative stays in its ad set.** To use the same ad in another ad set, create a new creative there.
* **If create fails at the second part** (placing the ad in the ad set), the ad may already exist in Amazon. The error message says so. Check in Amazon before sending the same create again, or you may end up with two ads.

### 6. Turn It On

When you are ready, activate the campaign, the ad set and the creative (each one separately):

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "activate",
  "idempotencyKey": "q3-campaign-activate-001",
  "waitForResult": true,
  "payload": { "accountId": "520724305968518499", "campaignId": "<campaignId>" }
}
```

The ad set is the same with "resource": "adset" and adSetId. A creative also needs the adAssociationId you saved from step 5:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creative",
  "operation": "activate",
  "idempotencyKey": "q3-creative-activate-001",
  "waitForResult": true,
  "payload": {
    "accountId": "520724305968518499",
    "creativeId": "<creativeId>",
    "customFields": { "adAssociationId": "<adAssociationId from step 5>" }
  }
}
```

Targets need no activation: they are always on once created.

### 7. Change a Budget

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "update",
  "idempotencyKey": "q3-adset-budget-001",
  "waitForResult": true,
  "payload": { "accountId": "520724305968518499", "adSetId": "<adSetId>", "budget": [ { "timeUnit": "DAILY", "amount": 750 } ] }
}
```

## Errors

When something goes wrong, the answer has "status": "FAILED" and an errors list.

**MadConnect stopped the request** — something is missing or not allowed. Nothing was sent to Amazon. Fix what details.errorMessage says (same error format as below; result is null and there is no platformResponse):

```json
{ "errorCode": "VALIDATION_ERROR", "message": "Request validation failed", "category": "VALIDATION_ERROR",
  "isRetryable": false, "details": { "errorMessage": "Amazon creative create: format.adType COMPONENT is not supported. Use DISPLAY, VIDEO, AUDIO or THIRD_PARTY." }, "subErrors": [] }
```

A field the action does not take is refused the same way, so a typo never gets lost silently. The fields each action takes are the ones in the Data Dictionary and the OpenAPI specification; anything under customFields is checked against its own list.

**Amazon refused the request** (result is null; Amazon's full answer is in platformResponse). Amazon's own code is in subErrors\[].clientCode, and fieldPath shows which field it was about:

This is the same when Amazon refuses an earlier part of a request that needs more than one Amazon call: creating the ad inside a creative create, or the file upload inside a creative asset create. The error names that part, for example Amazon creative create: creating the ad failed: ....

```json
{
  "errorCode": "API_001",
  "message": "API request failed",
  "details": { "errorMessage": "Budget value is below the minimum allowed." },
  "category": "DESTINATION_ERROR",
  "isRetryable": false,
  "subErrors": [ { "clientCode": "FIELD_VALUE_IS_BELOW_MINIMUM_LIMIT", "clientMessage": "Budget value is below the minimum allowed.", "fieldPath": "budgets[0]" } ]
}
```

| errorCode | Meaning                                                     | Try again?                          |
| --------- | ----------------------------------------------------------- | ----------------------------------- |
| API\_001  | Amazon refused the request (reason in details.errorMessage) | No — fix the request                |
| API\_003  | Too many requests                                           | Yes — wait a little                 |
| API\_004  | Amazon answered without a result                            | No                                  |
| AUTH\_003 | Amazon login expired                                        | No — reconnect Amazon in MadConnect |
| AUTH\_004 | No access to this advertiser                                | No — check your access              |

**Common Amazon codes:**

| Code                                                                              | Meaning                                        | What to do                                          |
| --------------------------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------- |
| RESOURCE\_ID\_NOT\_FOUND / NOT\_FOUND                                             | Not found                                      | Check the ID and that the IDs belong together       |
| RESOURCE\_DOES\_NOT\_BELONG\_TO\_PARENT                                           | The ID is under a different campaign or ad set | Use the right parent ID                             |
| FORBIDDEN / UNAUTHORIZED                                                          | No access                                      | Check the advertiser account ID and your connection |
| FIELD\_VALUE\_IS\_INVALID                                                         | A value is not allowed                         | Check the field named in fieldPath                  |
| FIELD\_VALUE\_IS\_BELOW\_MINIMUM\_LIMIT / FIELD\_VALUE\_IS\_ABOVE\_MAXIMUM\_LIMIT | A number is too small or too big               | Change the amount                                   |
| FIELD\_VALUE\_CANNOT\_EDIT                                                        | This field cannot change after create          | Create a new one instead                            |
| DATE\_CANNOT\_BE\_IN\_PAST / DATE\_TOO\_SOON                                      | Start date not valid                           | Fix the dates                                       |
| ARCHIVED\_RESOURCE\_CANNOT\_EDIT / ARCHIVED\_PARENT\_CANNOT\_CREATE               | The campaign or ad set is archived             | Use an active one                                   |
| ASSET\_NOT\_READY                                                                 | The image or video is still being processed    | Wait and try again                                  |
| UNSUPPORTED\_MARKETPLACE                                                          | The country or marketplace is not available    | Choose another country                              |
| TOO\_MANY\_REQUESTS                                                               | Too many requests                              | Wait a little and try again                         |

## Additional Considerations

* **Always created paused**: campaigns, ad sets and creatives are always created PAUSED, even if you send ACTIVE — the create still succeeds. Use the **activate** operation to start them (example 6) and **pause** to stop them. Paused items never spend money.
* **Targets are always created active**: whatever status you send, a new target is created active, because a target cannot be changed after it is created. To stop one, delete it.
* **No delete for campaigns, ad sets or creatives**: Amazon cannot delete them. Use pause. Amazon may later mark them ARCHIVED (permanently stopped); you can see and filter that status but never set it.
* **Delete behavior** (from Amazon's API documentation)
  * **Campaign:** no delete. Amazon's API has no delete for campaigns. Use pause. Nothing under it changes.
  * **Ad set:** no delete. Use pause. Its campaign, creatives and targets stay.
  * **Creative (ad):** no delete. Use pause; this pauses its link to the ad set. Its ad set and campaign stay.
  * **Target:** delete removes only that one target. Its ad set, campaign and creatives stay.
  * **Creative asset:** no delete. Amazon's Creative Asset Library has no delete call, so this connector has none either. To replace an asset, register a new version.
  * **Archived items:** once Amazon marks a campaign or ad set ARCHIVED, nothing new can be made inside it and nothing in it can be changed (Amazon errors ARCHIVED\_PARENT\_CANNOT\_CREATE, ARCHIVED\_PARENT\_CANNOT\_EDIT, ARCHIVED\_RESOURCE\_CANNOT\_EDIT).
* **Targets cannot be updated**: delete the target and create a new one.
* **Lists and objects**: bid, budget, flight and frequency are always lists, even with one entry. fees is always one object; for more ad set fees, send Amazon's own fees list in customFields.fees.
* **What MadConnect checks, and what Amazon checks**: MadConnect checks only what it needs to build the right Amazon call: IDs, the shape and type of each field, values it uses to pick the call (status, adProduct, format.adType, targetType, sub-types, call-to-action type, asset type), dates (any ISO 8601 date; the end must be after the start), field names (a typo is refused, never ignored), values Amazon would drop without telling you, and the asset file (real format and size). Amazon's own limits (name length, how many items, number ranges), value lists and rules between fields are checked by Amazon. Then you get Amazon's code and message back, for example API\_001 with FIELD\_VALUE\_IS\_BELOW\_MINIMUM\_LIMIT. The OpenAPI specification lists Amazon's values and limits as notes on each field, and says who checks each rule.
* **Dates**: send any ISO 8601 date or date and time, for example 2026-10-01, 2026-10-01T10:00, 2026-10-01T10:00:00Z or 2026-10-01T10:00:00+05:30. A date without a time zone is read as UTC. Numbers and forms like 01/10/2026 are refused. An end date must be after its start date (flight, ad set, creative link); otherwise the request is refused before anything is sent to Amazon.
* **Date without a time**: a date alone means the start of that day, 00:00 UTC. 2027-01-31 means 2027-01-31T00:00:00Z, not 2027-01-31T23:59:59Z. So an end date of 2027-01-31 stops the item when 31 January begins, and nothing runs on that day. To include the whole last day, send the time too (2027-01-31T23:59:59Z) or send the next day (2027-02-01).
* **Every campaign needs a flight**: a start date, an end date and a budget. Up to 150 flights per campaign.
* **One country per campaign**: send one country in countries (or one marketplace in customFields.marketplaces). It cannot change later.
* **Some settings cannot change later**: the campaign's ad product and country; the ad set's campaign, inventory type and automated targeting tactic; the creative's ad set and type. To change these, create a new one.
* **Display creatives use 1 image** for now. Amazon allows up to 20, but each image needs its own upload.
* **Component creatives are not supported**: one would need 9 to 43 Amazon calls. A Component ad made in Amazon's own tools still shows up in get and list, with its details under customFields.creative.
* **Live ads need**: the campaign, ad set and creative all ACTIVE, and Amazon's approval of the creative (see customFields.deliveryStatus on the creative).
* **Creative assets need the profile ID**: reading assets uses profileId, a different ID from your advertiser account ID.
* **Creative asset files**: IMAGE takes jpg or png up to 5 MB; VIDEO takes mp4, mov, wmv or avi up to 500 MB. The real file is checked before anything is uploaded.
* **Login expired**: if you get AUTH\_003, open the connector's Configurations tab and click **Connected - Click to Reconnect**.

For more information, see the official [Amazon Ads API documentation](https://advertising.amazon.com/API/docs/en-us/home).

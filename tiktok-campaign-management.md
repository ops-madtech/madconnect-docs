---
tags:
  - agentic-enabled
  - campaign-creation-trafficking
---

# TikTok - Campaign Management

{% hint style="info" %}
**Agentic Enabled** — run this connector from AI agents in Claude, ChatGPT and Gemini, or directly through the MadConnect Sync API.
{% endhint %}

MadConnect connects to the TikTok Marketing API, letting you create and manage TikTok ads — campaigns, ad groups, ads, creatives and creative assets (videos, images and carousel music) — by sending simple requests in MadConnect's standard format. MadConnect turns each request into the right TikTok call and gives you back a clear answer.

**How this connector works:** this is a synchronous, request-driven connector. You don't schedule pulls or syncs — you (or an AI agent acting on your behalf) send a request, and MadConnect calls TikTok and hands the answer straight back. You drive it through the MadConnect Sync API, or through AI agents in Claude, ChatGPT and Gemini. The MadConnect UI is used only once: to save your TikTok credentials (as a configuration) and create the API (Sync) connection — everything after that happens through requests, not through the UI.

## Connector Overview

| Field             | Description                                                                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type    | Destination                                                                                                                                                      |
| Data Type         | Campaign management                                                                                                                                              |
| Description       | Create, read, update, pause, activate and delete TikTok campaigns, ad groups and ads; read and change an ad's creative; upload videos, images and carousel music |
| Primary Use Case  | Launching and managing TikTok ads from your own tools, using one standard format for all ad platforms                                                            |
| Supported Actions | Create, Get, List, Update, Activate, Pause, Delete (see [Supported Actions](tiktok-campaign-management.md#supported-actions) for each object)                    |
| Connection Mode   | Synchronous                                                                                                                                                      |
| How You Use It    | MadConnect Sync API, or AI agents in Claude, ChatGPT and Gemini                                                                                                  |
| API Version       | TikTok API for Business (Marketing API) v1.3                                                                                                                     |

## Prerequisites

### Authentication

This connector uses OAuth. You sign in with your TikTok For Business account through MadConnect and approve access — no manual key entry is needed. TikTok's access token does not expire, so you normally connect only once.

If your team has been given a TikTok access token directly, you can tick **Allow me to enter the tokens manually** in the configuration form and paste it into the **Access Token** field instead. The token must come from a TikTok Marketing API app that has the **Ad account management**, **Ads management** and **Creative management** permissions (and **Pixel management** for website sales goals) — otherwise TikTok refuses the requests.

### Access Requirements

* A TikTok For Business account with access to the target ad account (advertiser)
* A role on that ad account that allows creating and editing ads
* To run ads live: a payment method on the ad account, and TikTok's review approval of each ad
* An identity to post the ads as: a TikTok account linked to the ad account (needed for ads on TikTok itself), or a custom identity (only for ads that run on Pangle or the Global App Bundle, not on TikTok)
* Your MadConnect API access (the Sync API address and your MadConnect token)

### Know These Before Configuring

| You need       | What it is                                                                                               | When you need it                  |
| -------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------- |
| Ad account ID  | The TikTok ad account (advertiser) your ads belong to                                                    | Always                            |
| Identity ID    | The TikTok account (or custom identity) the ads are posted as                                            | To create ads                     |
| TikTok post ID | An existing TikTok post to run as a Spark Ad                                                             | Only for ads made from a post     |
| Pixel ID       | The TikTok Pixel on your website — its number ID, not the pixel code shown in Events Manager (see below) | Only for website conversion goals |
| App ID         | Your app, registered in TikTok                                                                           | Only for app goals                |
| Connection ID  | Your MadConnect connection to TikTok                                                                     | Sent with every request           |

### Steps to Find Your TikTok IDs

1. Sign in at ads.tiktok.com
2. **Ad account ID:** open the account menu (top right) and select your ad account. The ID is shown under the account name, and in the page address as `aadvid=…`.
3. **Identity ID:** link your TikTok account in **Business Center → Assets → TikTok accounts**, and give the ad account access to it. Its posts then show in **Assets → Creative Library → TikTok posts**.
4. **Pixel:** go to **Assets → Events Manager → Data sources** and select your pixel. The pixel must have received events (its status must not say "Not ready for campaign") before an ad group can use it.
   * **Pixel code vs pixel ID:** Events Manager shows the pixel _code_ (letters and numbers, e.g. `D2INQEJC77U0CGBH6BHG`). TikTok's API needs the pixel's _number ID_ (a long number, e.g. `7012345678901234567`), and refuses the code. Events Manager does not show the number ID; get it from TikTok's pixel list in the Marketing API (`/pixel/list/`) or ask your TikTok representative.
5. **App ID:** go to **Assets → Events Manager → App**.

Keep these ready before you start sending requests.

## Setting Up the Connector in MadConnect

### Connect Your TikTok Account

* Go to **My Platforms → TikTok (Campaign)**
* Open the **Configurations** tab and click **Add New Configuration** (or the edit icon on an existing one)
* Enter a **Configuration Name** so you can recognize these credentials later (see [Managing Multiple Configurations](tiktok-campaign-management.md#managing-multiple-configurations))
* Click **Connect to TikTok Account** and sign in with TikTok For Business, then approve access for your ad account
* Or, if you were given a TikTok access token: tick **Allow me to enter the tokens manually** and paste it into **Access Token**
* When it's done, the button shows that the account is connected
* Click **Save**

If you add new ad accounts or TikTok asks you to approve new permissions, open the configuration (edit icon) and connect the TikTok account again.

### Create the Connection

1. Go to **Connections → Create Connection**
2. **Select Source:** choose **API (Sync)**. No source configuration is needed. Click **Next**
3. **Select Destination:** choose **TikTok (Campaign)**
   * Under **Destination Credentials**, pick your saved configuration (for example _My Configuration_)
   * No destination configuration is needed
   * Click **Next**
4. **Review:** enter a clear **Connection Name** (for example `sync_api_to_tiktok_campaign`), check the source and destination, then click **Save Connection**

### Note the Connection ID

* Open **My Connections** and copy the ID of your new connection. You send it as `connectionId` in every request.

### Start Sending Requests

* Send requests to the MadConnect Sync API (see [How to Send a Request](tiktok-campaign-management.md#how-to-send-a-request))
* Everything you create starts **PAUSED** (even if you send `ACTIVE`), so nothing spends money until you activate it

## Managing Multiple Configurations

A configuration is a saved set of credentials for this connector. You can save more than one, for example one per client, region, or account owner. Each connection then uses whichever configuration you pick.

### Add a New Configuration

1. Go to **My Platforms** and open **TikTok (Campaign)**
2. Open the **Configurations** tab
3. Click **+ Add New Configuration**. A blank form opens.
4. Enter a **Configuration Name** (e.g. "Client A – US", "Client B – EU")
5. Connect the TikTok account for this configuration
6. Click **Save**

### Update or Delete an Existing Configuration

1. In the **Configurations** tab, find the configuration in the list. The list shows each configuration's name, status, how many connections use it, and when it was last updated.
2. To update it, click the edit icon, change the fields you need and click **Save**. Credentials are masked for security.
3. To remove it, click the delete icon

### Use a Configuration in a Connection

When you create a connection, the destination has a **Configuration** dropdown under **Destination Credentials**.

* Select the configuration whose credentials this connection should use
* The rest of the connection settings are entered separately for each connection

### Tips

* **Use clear names:** the name is the only thing you see in the dropdown, so include the client or account in it
* **One configuration, many connections:** one saved configuration can be used by any number of connections
* **Separate access, separate configuration:** if two clients sign in with different TikTok accounts, save each as its own configuration

## How TikTok Ads Are Organized

```
Ad account
 └── Campaign       your goal (objective) and, optionally, the budget
      └── Ad Group  who sees the ads, where, when, and how much to spend
           └── Ad   the ad people see — its creative (identity, video or
                    images, text, button, link) is part of the ad

Creative            the creative part of an ad, read and changed through the ad
Creative asset      the files an ad uses (video, image, carousel music)
```

Build in this order:

1. **Creative assets** — upload your video, its cover image, or carousel images and music (you get an `assetId`)
2. **Campaign** — you get a `campaignId`
3. **Ad Group** — inside the campaign (you get an `adSetId`)
4. **Ad** — inside the ad group, with the creative fields and the asset IDs (you get an `adId`)

Each step gives you an ID that you use in the next step. TikTok has no separate creative object: the creative lives inside its ad, so the creative resource reads and changes the creative part of an existing ad, using its `adId`.

**Manual and Smart+.** TikTok has two kinds of campaign, and MadConnect picks the right one for you:

* **Smart+** (TikTok automates targeting and creative mixing): campaigns with objective `APP_PROMOTION`, `WEB_CONVERSIONS` or `LEAD_GENERATION`
* **Manual:** every other objective (`REACH`, `TRAFFIC`, `VIDEO_VIEWS`, `ENGAGEMENT`, …)

Ad groups and ads follow their parent: an ad group in a Smart+ campaign is a Smart+ ad group, and so on. A few fields work on only one kind; MadConnect says so clearly if you send one to the other.

## Supported Actions

| Action               | Campaign | Ad Group | Ad | Creative             | Creative Asset |
| -------------------- | -------- | -------- | -- | -------------------- | -------------- |
| `create`             | ✅        | ✅        | ✅  | ❌ (made with its ad) | ✅              |
| `get`                | ✅        | ✅        | ✅  | ✅                    | ✅              |
| `list`               | ✅        | ✅        | ✅  | ✅                    | ✅              |
| `update`             | ✅        | ✅        | ✅  | ✅                    | ❌              |
| `activate` / `pause` | ✅        | ✅        | ✅  | ❌ (use the ad)       | ❌              |
| `delete`             | ✅        | ✅        | ✅  | ❌ (delete the ad)    | ❌              |

* `pause` stops something; you can turn it on again with `activate`
* `delete` removes it forever — TikTok cannot undo it. A deleted item still reads back, with status `DELETED`
* `update` changes only the fields you send — but not the status: use `activate` or `pause` for that
* `update` also takes a `get` reply sent back: fields that `update` cannot change are left out when they hold the current value; a changed one (e.g. objective, status) is refused

## What Delete Removes

Deleting a campaign or ad group also deletes everything inside it. TikTok does not ask you to delete those items first.

| You delete     | Also deleted                                                                                              | Not deleted                                |
| -------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Campaign       | Its ad groups and their ads                                                                               | Creative assets (videos, images, music)    |
| Ad group       | Its ads                                                                                                   | The campaign and creative assets           |
| Ad             | Its creative (the creative is part of the ad)                                                             | The ad group, campaign and creative assets |
| Creative       | Cannot be deleted on its own. Delete the ad                                                               | —                                          |
| Creative asset | Cannot be deleted through this connector. It stays in the library even after the ads using it are deleted | —                                          |

Items deleted this way also read back with status `DELETED`, and `customFields.secondaryStatus` shows why (for example `ADGROUP_STATUS_CAMPAIGN_DELETE`: the ad group was deleted with its campaign). Deleting an item that is already deleted is refused by TikTok (`40002`).

## IDs Each Action Needs

Every request needs `accountId` (your ad account ID). On top of that:

| Action               | Campaign     | Ad Group                     | Ad                                            | Creative                                      | Creative Asset           |
| -------------------- | ------------ | ---------------------------- | --------------------------------------------- | --------------------------------------------- | ------------------------ |
| `create`             | —            | `campaignId`                 | `adSetId`                                     | —                                             | — (+ `asset.type`)       |
| `get`                | `campaignId` | `adSetId`                    | `adId`                                        | `adId`                                        | `assetId` + `asset.type` |
| `list`               | —            | optional `campaignId` filter | optional `adSetId` and/or `campaignId` filter | optional `adSetId` and/or `campaignId` filter | `asset.type`             |
| `update`             | `campaignId` | `adSetId`                    | `adId`                                        | `adId`                                        | —                        |
| `activate` / `pause` | `campaignId` | `adSetId`                    | `adId`                                        | —                                             | —                        |
| `delete`             | `campaignId` | `adSetId`                    | `adId`                                        | —                                             | —                        |

The IDs must belong to that ad account. Otherwise MadConnect answers that the item "was not found in ad account …".

## How to Send a Request

Send every request to:

```
POST <MadConnect Sync API address>/gateway/v1/sync/execute
```

with your MadConnect token in the headers. Add the header `rawResponse: true` if you also want TikTok's original answer back (see below). The body always looks like this:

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

| Field            | What to put                                                                                                                                 | Required    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| `connectionId`   | Your connection ID                                                                                                                          | Yes         |
| `resource`       | `campaign`, `adset` (ad group), `ad`, `creative` or `creativeAsset`                                                                         | Yes         |
| `operation`      | `create`, `get`, `list`, `update`, `activate`, `pause` or `delete`                                                                          | Yes         |
| `idempotencyKey` | A new unique name for each request (letters, numbers, `- _ . :`). Sending the same key again returns the same result and does nothing twice | Yes         |
| `waitForResult`  | `true` = wait for the answer, `false` = get the answer later                                                                                | Recommended |
| `correlationId`  | Your own tracking ID                                                                                                                        | No          |
| `payload`        | The details of what you want (see the field tables below)                                                                                   | Yes         |

Note: the ad group resource is `adset`, and the ad resource is `ad`.

## Using This Connector from an AI Agent

Once agent access is set up on your MadConnect account, Claude, ChatGPT and Gemini can run this connector's actions through your API (Sync) connection — for example:

* "Create a paused TikTok traffic campaign with an $80 daily budget targeting US women 18–34"
* "Pause the ad group called 'US - Traffic - 18-34' and tell me its current status"
* "List all active TikTok campaigns on this ad account"

See \[confirm: link to MadConnect's agent-access page] to set this up. Because everything you create starts **PAUSED**, an agent can safely build out a full campaign — campaign, ad group, ad and creative — and a person on your team can review and activate it later.

## The Answer You Get Back

```json
{
  "runId": "731e01a6-8dd9-4aa0-8b0f-4685821b2d0f",
  "status": "SUCCESS",
  "result": { "campaignId": "1882002019570034", "name": "Summer Sale", "status": "PAUSED" },
  "platformResponse": { "...": "TikTok's answer, unchanged (only with the rawResponse: true header, or when TikTok refused)" },
  "errors": null
}
```

| Part               | Meaning                                                                                                                                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `status`           | `SUCCESS` or `FAILED` — check this first                                                                                                                                                                                                   |
| `result`           | The object in MadConnect's standard field names, including its ID (`campaignId`, `adSetId`, `adId` or `assetId`). On delete, the ID that was deleted. `null` when the request failed                                                       |
| `platformResponse` | TikTok's own answer, exactly as it came. Always included when TikTok refused the request. On success, only when the request sends the header `rawResponse: true`. Never included when MadConnect stopped the request before calling TikTok |
| `errors`           | `null` on success; when the request failed, the list of reasons (see [Errors](tiktok-campaign-management.md#errors))                                                                                                                       |
| `runId`, `pollUrl` | The ID of this request, and where to fetch the result again                                                                                                                                                                                |

* Money comes back in normal amounts (`50` means `50.00`)
* Times come back in UTC (ending in `Z`)
* TikTok details that have no standard name come back under `customFields` (for example `createTime`, `modifyTime`, `secondaryStatus`)
* Read options you send (`customFields.fields`, `customFields.filtering`) are not repeated in the answer
* Lists hold one record per item, under `campaigns`, `adSets`, `ads`, `creatives` or `assets`

### Fields Only in the Answer

Most fields come back under the same name you send them with. These are only ever in the answer (never sent in a request):

| Resource       | Field                                                                           | TikTok Field                                   | Meaning                                                                                   |
| -------------- | ------------------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Ad             | `review.status`                                                                 | `secondary_status`                             | TikTok's delivery and review status, e.g. `AD_STATUS_CAMPAIGN_DISABLE`, `AD_STATUS_AUDIT` |
| Ad, Creative   | `campaignId` (ad only), `customFields.campaignName`, `customFields.adgroupName` | `campaign_id`, `campaign_name`, `adgroup_name` | Where the ad sits                                                                         |
| Creative asset | `status`                                                                        | —                                              | `READY` when the file can be used in an ad, otherwise `PROCESSING`                        |
| Creative asset | `asset.details[0].url`                                                          | `preview_url` / `image_url` / `url`            | A link to view the file. It works only for a few hours                                    |

### OpenAPI Specification

Every request and every reply is also described in an OpenAPI 3.1 file (`tiktok_campaign_universal_openapi_spec.yaml`). `resource` and `operation` choose the action, and the file explains each field: what it means on TikTok, its allowed values, its limits and its "required only if…" rules. Each rule says who checks it. Rules checked by MadConnect are checked before anything is sent to TikTok (for example, a lifetime budget needs `payload.endTime`); when one does not match, `details.errorMessage` says what to fix in plain words. All other rules are checked by TikTok, and TikTok's own error message is returned in `details.errorMessage`. You can also check a request against the file yourself before sending it.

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

Send `pageSize` as a whole number. TikTok takes: campaigns, ad groups and manual ads 1 to 1000; Smart+ ads 1 to 100; videos and images 1 to 100; music 1 to 200 (TikTok refuses other sizes with its own message). If you leave it out, TikTok uses its own default (10; 20 for videos and images; 200 for music):

```json
"payload": { "accountId": "7538139653560369153", "pageSize": 50 }
```

The answer holds the records plus `nextPageToken` and `hasMore`. For the next page, send the same request with `"pageToken": "<nextPageToken>"`. Stop when `hasMore` is `false`.

Filters:

* Ad groups: `campaignId` lists only that campaign's ad groups. Ads and creatives: `adSetId` lists only that ad group's ads, and `campaignId` lists only that campaign's ads. Send both and only ads that match both come back
* Campaigns, ad groups, ads and creatives: TikTok's own filters under `customFields.filtering`, in camelCase — for example `{"primaryStatus": "STATUS_ALL"}` to include deleted items, or `{"objectiveType": "TRAFFIC"}`. `customFields.fields` limits which TikTok fields come back
* Creative assets: `customFields.filtering` (for example `{"videoName": "summer"}`) and, for videos, `customFields.sortField` (`CREATE_TIME` or `MODIFY_TIME`)

Lists include manual and Smart+ items together.

Lists leave out deleted items unless you send `customFields.filtering` `{"primaryStatus": "STATUS_ALL"}`. A `get` always returns the item, whatever its status, including deleted items; to filter by status, use a `list`.

### About customFields

Most settings have a standard MadConnect name (like `payload.name` or `payload.budget[].dailyBudget`). TikTok-only settings go under `payload.customFields`, written in camelCase — for example TikTok's `placement_type` becomes `customFields.placementType`. MadConnect turns it back into TikTok's name. An unknown name is refused with a clear message, and so is a setting that the item's kind (manual or Smart+) does not take. The full list for each action is in the OpenAPI specification.

## Data Dictionary

All money is sent in normal amounts (`50` = `50.00` in your ad account's currency). Dates use the format `2026-12-01T07:00:00Z`. Include your time zone (like `-07:00` or `Z`); a date without one is taken as UTC.

Some settings are "allowlist-only". TikTok turns them on per ad account (for example the `PRODUCT_SALES` objective, Search Ads, or some catalog types). If your ad account does not have them, TikTok refuses the request. Ask your TikTok representative.

### Campaign Fields

`"resource": "campaign"`

| Standard Field                                        | TikTok Field                       | Meaning and Values                                                                                                                                                                                                                               | Required                                                               |
| ----------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `payload.accountId`                                   | `advertiser_id`                    | Your ad account ID                                                                                                                                                                                                                               | Yes                                                                    |
| `payload.campaignId`                                  | `campaign_id`                      | Which campaign                                                                                                                                                                                                                                   | For `get`, `update`, `activate`, `pause`, `delete`                     |
| `payload.name`                                        | `campaign_name`                    | Any text, max 512 characters                                                                                                                                                                                                                     | Yes                                                                    |
| `payload.status`                                      | `operation_status`                 | `ACTIVE` or `PAUSED`. On create it is always `PAUSED`, even if you send `ACTIVE` (no error); use `activate` / `pause` to change it                                                                                                               | No                                                                     |
| `payload.objective`                                   | `objective_type`                   | `REACH`, `TRAFFIC`, `VIDEO_VIEWS`, `ENGAGEMENT`, `LEAD_GENERATION`, `APP_PROMOTION`, `WEB_CONVERSIONS`, `PRODUCT_SALES`. Decides manual or Smart+ (see [above](tiktok-campaign-management.md#how-tiktok-ads-are-organized)). Cannot change later | Yes                                                                    |
| `payload.budget[].dailyBudget`                        | `budget` + `budget_mode`           | Budget per day. One budget only                                                                                                                                                                                                                  | No                                                                     |
| `payload.budget[].lifeTime`                           | `budget` + `budget_mode`           | Total budget. One budget only                                                                                                                                                                                                                    | No                                                                     |
| `payload.pacing.level`                                | `budget_optimize_on`               | `CAMPAIGN` = Campaign Budget Optimization on (one budget shared by the ad groups; a budget is then required). `AD_SET` = off. Default: off on manual, on for Smart+. Cannot change later                                                         | No                                                                     |
| `payload.compliance.specialCategories[]`              | `special_industries`               | `HOUSING`, `EMPLOYMENT`, `CREDIT` (mainly for US and Canada advertisers)                                                                                                                                                                         | No                                                                     |
| `payload.app.promotionType`                           | `app_promotion_type`               | `APP_INSTALL`, `APP_RETARGETING`, `MINIS`                                                                                                                                                                                                        | With `APP_PROMOTION`                                                   |
| `payload.app.applicationId`                           | `app_id`                           | TikTok's app ID (not the store ID). Only for iOS 14 Dedicated campaigns                                                                                                                                                                          | With `IOS14_CAMPAIGN`                                                  |
| `payload.attribution.iosSkanEnabled`                  | `disable_skan_campaign` (opposite) | `true` = use Apple's iOS measurement. Smart+ iOS 14 campaigns only                                                                                                                                                                               | No                                                                     |
| `payload.customFields.requestId`                      | `request_id`                       | A whole number as text (up to 64-bit). Sending the same value again within 10 seconds does not create a second campaign                                                                                                                          | Yes for Smart+ (`APP_PROMOTION`, `WEB_CONVERSIONS`, `LEAD_GENERATION`) |
| `payload.customFields.salesDestination`               | `sales_destination`                | `WEBSITE`, `APP`, `WEB_AND_APP`, `TIKTOK_SHOP`. Cannot change later                                                                                                                                                                              | With `WEB_CONVERSIONS`                                                 |
| `payload.customFields.campaignType`                   | `campaign_type`                    | `REGULAR_CAMPAIGN` (default) or `IOS14_CAMPAIGN`                                                                                                                                                                                                 | No                                                                     |
| `payload.customFields.budgetMode`                     | `budget_mode`                      | Overrides the budget mode MadConnect picks: `BUDGET_MODE_DAY`, `BUDGET_MODE_DYNAMIC_DAILY_BUDGET`, `BUDGET_MODE_TOTAL`, `BUDGET_MODE_INFINITE`                                                                                                   | No                                                                     |
| `payload.customFields.isSearchCampaign`               | `is_search_campaign`               | `true` = Search Ads campaign                                                                                                                                                                                                                     | No                                                                     |
| `payload.customFields.catalogEnabled` / `catalogType` | `catalog_enabled` / `catalog_type` | Use a product catalog (Smart+)                                                                                                                                                                                                                   | No                                                                     |
| `payload.customFields.poNumber`                       | `po_number`                        | Purchase order number                                                                                                                                                                                                                            | No                                                                     |

**Budget mode.** MadConnect picks TikTok's budget mode from your budget: on manual campaigns a daily budget is `BUDGET_MODE_DAY`; on Smart+ campaigns with Campaign Budget Optimization it is a dynamic daily budget (an average per day over a week; one day can reach 125%). A manual `REACH`, `VIDEO_VIEWS` or `ENGAGEMENT` campaign takes a daily budget only with `pacing.level` `CAMPAIGN`.

**Can be updated:** name, budget amount (the budget type cannot change; on manual campaigns at least 105% of the spend so far), special categories (manual: remove only), PO number. **Fixed after create:** objective, Campaign Budget Optimization, sales destination, search campaign.

### Ad Group Fields

`"resource": "adset"`

| Standard Field                                           | TikTok Field                                           | Meaning and Values                                                                                                                                                                                       | Required                                           |
| -------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `payload.accountId`                                      | `advertiser_id`                                        | Your ad account                                                                                                                                                                                          | Yes                                                |
| `payload.campaignId`                                     | `campaign_id`                                          | The campaign it belongs to                                                                                                                                                                               | Yes (create)                                       |
| `payload.adSetId`                                        | `adgroup_id`                                           | Which ad group                                                                                                                                                                                           | For `get`, `update`, `activate`, `pause`, `delete` |
| `payload.name`                                           | `adgroup_name`                                         | Any text, max 512 characters                                                                                                                                                                             | Yes                                                |
| `payload.status`                                         | `operation_status`                                     | `ACTIVE` or `PAUSED`. On create it is always `PAUSED`, even if you send `ACTIVE` (no error); use `activate` / `pause` to change it                                                                       | No                                                 |
| `payload.startTime`                                      | `schedule_start_time`                                  | When it starts, as any ISO 8601 date or date-time (e.g. `2027-01-31T10:00:00Z`, `2027-01-31T10:00:00+05:30` or `2027-01-31`; no time zone = UTC). Up to 12 hours in the past; cannot change once started | Yes                                                |
| `payload.endTime`                                        | `schedule_end_time`                                    | When it ends, as any ISO 8601 date or date-time. Leave out to run until stopped (daily budget only)                                                                                                      | With a lifetime budget                             |
| `payload.destinationType`                                | `promotion_type`                                       | Where people go, e.g. `WEBSITE`, `APP_ANDROID`, `APP_IOS`, `LEAD_GENERATION`. Cannot change later                                                                                                        | Yes, except manual `REACH` / `VIDEO_VIEWS`         |
| `payload.optimization.goal`                              | `optimization_goal`                                    | What TikTok optimizes for, e.g. `CLICK`, `REACH`, `CONVERT`, `INSTALL`, `LEAD_GENERATION`, `VALUE`. Cannot change later                                                                                  | Yes                                                |
| `payload.optimization.subEvent`                          | `secondary_optimization_event`                         | Second goal, with `INSTALL` or `VALUE`. Manual only                                                                                                                                                      | No                                                 |
| `payload.billing.billingEvent`                           | `billing_event`                                        | `CPC`, `CPM`, `CPV`, `OCPM`. Filled from the goal when left out                                                                                                                                          | No                                                 |
| `payload.budget[].dailyBudget`                           | `budget` + `budget_mode`                               | Budget per day. Not needed under Campaign Budget Optimization                                                                                                                                            | One budget only                                    |
| `payload.budget[].lifeTime`                              | `budget` + `budget_mode`                               | Total budget. Needs `endTime`                                                                                                                                                                            | One budget only                                    |
| `payload.bid[].strategy`                                 | `bid_type`                                             | `BID_TYPE_NO_BID` (maximum delivery) or `BID_TYPE_CUSTOM` (cost cap)                                                                                                                                     | Under Campaign Budget Optimization and on Smart+   |
| `payload.bid[].amount`                                   | `bid_price` / `conversion_bid_price`                   | Your target cost. Lower than the budget                                                                                                                                                                  | With `BID_TYPE_CUSTOM`                             |
| `payload.bid[].roasFloor`                                | `roas_bid`                                             | Minimum return on ad spend (0.01–1,000), with goal `VALUE`                                                                                                                                               | No                                                 |
| `payload.pacing.type`                                    | `pacing`                                               | `PACING_MODE_SMOOTH` or `PACING_MODE_FAST`. Manual only                                                                                                                                                  | Yes, unless Campaign Budget Optimization is on     |
| `payload.conversion.pixelId`                             | `pixel_id`                                             | Your pixel's number ID — not the pixel code shown in Events Manager (TikTok refuses the code). The pixel must have received events                                                                       | With goal `CONVERT` or `VALUE`                     |
| `payload.conversion.eventType`                           | `optimization_event`                                   | The pixel event, e.g. `SHOPPING` (purchase), `ON_WEB_REGISTER`, `FORM`, `ON_WEB_CART`                                                                                                                    | With a pixel                                       |
| `payload.conversion.customConversionId`                  | `custom_conversion_id`                                 | A custom conversion                                                                                                                                                                                      | No                                                 |
| `payload.app.applicationId`                              | `app_id`                                               | TikTok's app ID                                                                                                                                                                                          | For app goals                                      |
| `payload.catalog.productCatalogId`                       | `catalog_id`                                           | Product catalog                                                                                                                                                                                          | For catalog ads                                    |
| `payload.attribution.clickWindowDays` + `viewWindowDays` | `click_attribution_window` / `view_attribution_window` | Click days 0, 1, 7, 14, 28; view days 0, 1, 7. Cannot change later                                                                                                                                       | No                                                 |
| `payload.customFields.placementType`                     | `placement_type`                                       | `PLACEMENT_TYPE_AUTOMATIC` (TikTok chooses) or `PLACEMENT_TYPE_NORMAL`. Cannot change later                                                                                                              | No                                                 |
| `payload.customFields.placements[]`                      | `placements`                                           | `PLACEMENT_TIKTOK`, `PLACEMENT_PANGLE`, `PLACEMENT_GLOBAL_APP_BUNDLE`. Cannot change later                                                                                                               | With `PLACEMENT_TYPE_NORMAL`                       |
| `payload.customFields.requestId`                         | `request_id`                                           | A whole number as text, as for campaigns                                                                                                                                                                 | Yes for Smart+                                     |
| `payload.customFields.targetingOptimizationMode`         | `targeting_optimization_mode`                          | Smart+: `AUTOMATIC` (default) or `MANUAL`                                                                                                                                                                | No                                                 |

**Targeting** — who sees the ads, under `payload.targeting`. At least one location is required.

| Standard Field                                | TikTok Field                             | Values and Example                                                                                                                                                                               |
| --------------------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `targeting.geo.include.countries[]`           | `location_ids`                           | 2-letter codes `["US", "CA"]` (MadConnect turns them into TikTok's location IDs and back), or TikTok location IDs `["6252001"]`. Once an ad group targets the US, an update cannot remove the US |
| `targeting.geo.include.regions[]`             | `location_ids`                           | States, provinces or cities as TikTok location IDs: `[{ "id": "5332921" }]`                                                                                                                      |
| `targeting.geo.include.metros[]`              | `location_ids`                           | DMA / metro areas as TikTok location IDs: `[{ "id": "…" }]`                                                                                                                                      |
| `targeting.geo.include.postalCodes[]`         | `zipcode_ids`                            | TikTok zip code IDs: `[{ "code": "…" }]`                                                                                                                                                         |
| `targeting.demographics.ageGroups[]`          | `age_groups`                             | `AGE_13_17`, `AGE_18_24`, `AGE_25_34`, `AGE_35_44`, `AGE_45_54`, `AGE_55_100`                                                                                                                    |
| `targeting.demographics.genders[]`            | `gender`                                 | `MALE` or `FEMALE`. Leave out (or send both) for everyone                                                                                                                                        |
| `targeting.demographics.languages[]`          | `languages`                              | Language codes, e.g. `["en"]`                                                                                                                                                                    |
| `targeting.devices.os[]`                      | `operating_systems` + `min_…_version`    | One system: `[{ "type": "ANDROID", "versionMin": "8.0" }]` (`ANDROID` or `IOS`)                                                                                                                  |
| `targeting.devices.connectionTypes[]`         | `network_types`                          | `WIFI` or `CELL` (2G–5G). `CELL` is saved as 2G, 3G, 4G and 5G, and `get` shows those                                                                                                            |
| `targeting.devices.carriers[]` / `models[]`   | `carrier_ids` / `device_model_ids`       | Carrier IDs / device model IDs                                                                                                                                                                   |
| `targeting.audiences.include[]` / `exclude[]` | `audience_ids` / `excluded_audience_ids` | Your saved TikTok audience IDs                                                                                                                                                                   |
| `targeting.interests.include[]`               | `interest_category_ids`                  | TikTok interest IDs                                                                                                                                                                              |
| `targeting.expansion.smartAudience`           | `smart_audience_enabled`                 | `true` = TikTok may reach similar people                                                                                                                                                         |
| `targeting.expansion.interests`               | `smart_interest_behavior_enabled`        | `true` = smart interests and behaviors                                                                                                                                                           |

On Smart+ ad groups with `targetingOptimizationMode` `AUTOMATIC`, TikTok uses only locations, languages, operating system and excluded audiences.

**Frequency cap** — manual `REACH` ad groups only, under `payload.frequency[]`:

| Standard Field              | TikTok Field         | Meaning                                     | Example |
| --------------------------- | -------------------- | ------------------------------------------- | ------- |
| `frequency[].max`           | `frequency`          | Most times one person sees the ads (1–1000) | 3       |
| `frequency[].timeUnit`      | —                    | Always `DAYS`                               | `DAYS`  |
| `frequency[].timeUnitCount` | `frequency_schedule` | How many days (1–30)                        | 7       |

**Ad schedule** — when ads run, under `payload.schedules[]` (in your ad account's time zone, in 30-minute steps):

| Standard Field                          | TikTok Field          | Meaning                             | Example                |
| --------------------------------------- | --------------------- | ----------------------------------- | ---------------------- |
| `schedules[].timeUnit`                  | `dayparting`          | Always `DAYS`                       | `DAYS`                 |
| `schedules[].interval[]`                | days in `dayparting`  | The days                            | `["MONDAY", "FRIDAY"]` |
| `schedules[].startMinute` / `endMinute` | hours in `dayparting` | Minutes after midnight (540 = 9:00) | `540` / `1260`         |

**Can be updated:** name, dates (start only before it starts), budget amount, bid, schedule, frequency cap, targeting and most `customFields` settings. **Fixed after create:** destination type, optimization goal, billing event, pixel, placements, attribution windows and the budget type.

### Ad Fields

`"resource": "ad"`. The creative is part of the ad: you send the identity, media, text, button and link with the ad.

| Standard Field                                                    | TikTok Field                                                     | Meaning and Values                                                                                                                                                                                                   | Required                                           |
| ----------------------------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `payload.accountId`                                               | `advertiser_id`                                                  | Your ad account                                                                                                                                                                                                      | Yes                                                |
| `payload.adSetId`                                                 | `adgroup_id`                                                     | The ad group it belongs to                                                                                                                                                                                           | Yes (create)                                       |
| `payload.adId`                                                    | `ad_id` / `smart_plus_ad_id`                                     | Which ad                                                                                                                                                                                                             | For `get`, `update`, `activate`, `pause`, `delete` |
| `payload.campaignId`                                              | `campaign_id`                                                    | List only one campaign's ads                                                                                                                                                                                         | No (list)                                          |
| `payload.name`                                                    | `ad_name`                                                        | Any text, max 512 characters, no emoji. `""` lets TikTok name it after its ID                                                                                                                                        | Yes (manual)                                       |
| `payload.status`                                                  | `operation_status`                                               | `ACTIVE` or `PAUSED`. On create it is always `PAUSED`, even if you send `ACTIVE` (no error); use `activate` / `pause` to change it                                                                                   | No                                                 |
| `payload.creative.type`                                           | `ad_format`                                                      | `SINGLE_VIDEO`, `SINGLE_IMAGE` (manual only), `CAROUSEL_ADS`, `CATALOG_CAROUSEL`, `LIVE_CONTENT` (manual only). Carousel types cannot change later                                                                   | Yes                                                |
| `payload.identity.actorId`                                        | `identity_id`                                                    | Who the ad is posted as                                                                                                                                                                                              | Yes                                                |
| `payload.customFields.identityType`                               | `identity_type`                                                  | `TT_USER` or `BC_AUTH_TT` (a linked TikTok account), `AUTH_CODE` (a post shared with you by its creator), `CUSTOMIZED_USER` (custom identity; not on the TikTok placement)                                           | Yes                                                |
| `payload.customFields.identityAuthorizedBcId`                     | `identity_authorized_bc_id`                                      | The Business Center that owns the TikTok account                                                                                                                                                                     | With `BC_AUTH_TT`                                  |
| `payload.customFields.darkPostStatus`                             | `dark_post_status` (Smart+: `ad_configuration.dark_post_status`) | `ON` or `OFF`. `ON` = an ads-only post that does not show on the TikTok account's profile. Needed with an uploaded video when the TikTok account is in Ads Only Mode                                                 | No                                                 |
| `payload.identity.brandName`                                      | `display_name`                                                   | Name shown on website or display ads (1–40 characters). Manual only                                                                                                                                                  | No                                                 |
| `payload.video.assetId`                                           | `video_id`                                                       | Uploaded video (assetId)                                                                                                                                                                                             | For `SINGLE_VIDEO` (or a TikTok post)              |
| `payload.video.thumbnailAssetId`                                  | `image_ids`                                                      | Video cover image (assetId). Same shape as the video (9:16 for a vertical video)                                                                                                                                     | With `video.assetId`                               |
| `payload.image[].assetId`                                         | `image_ids`                                                      | Images: 1 for `SINGLE_IMAGE`, 1–35 for `CAROUSEL_ADS`, in order                                                                                                                                                      | For image ads                                      |
| `payload.audio.assetId`                                           | `music_id`                                                       | Carousel music (assetId)                                                                                                                                                                                             | For `CAROUSEL_ADS`                                 |
| `payload.platform[]`                                              | `tiktok_item_id`                                                 | An existing TikTok post to run as a Spark Ad: `[{ "assetType": "post", "assetId": "<post ID>" }]`                                                                                                                    | With `AUTH_CODE`                                   |
| `payload.component.bodyTexts[]`                                   | `ad_text` (Smart+: `ad_text_list`)                               | Ad text, always a list — also for one text: `["Shop the summer sale"]`. Manual ads: exactly 1. Smart+ ads: 1–5, TikTok mixes them. Max 100 characters each                                                           | Yes (unless the ad uses a TikTok post)             |
| `payload.component.callToAction.types[]`                          | `call_to_action` (Smart+: `call_to_action_list`)                 | Button, always a list — also for one: `["SHOP_NOW"]`. Manual ads: exactly 1. Smart+ ads: 1–3. Values include `SHOP_NOW`, `LEARN_MORE`, `SIGN_UP`, `DOWNLOAD_NOW`, `INSTALL_NOW`, `CONTACT_US`, `BOOK_NOW` and others | Yes on the TikTok and Pangle placements            |
| `payload.customFields.callToActionId`                             | `call_to_action_id`                                              | A CTA portfolio (TikTok picks the best button) instead of `component.callToAction.types[]`                                                                                                                           | No                                                 |
| `payload.destination.linkUrl`                                     | `landing_page_url`                                               | Website link (`https://…`)                                                                                                                                                                                           | For website ads                                    |
| `payload.destination.deepLinkUrl`                                 | `deeplink`                                                       | App link for people who have your app                                                                                                                                                                                | No                                                 |
| `payload.tracking.urlParameters`                                  | `utm_params`                                                     | URL parameters, e.g. `utm_source=tiktok&utm_campaign=summer` (up to 14). Put them in `linkUrl` too — TikTok does not add them to the link                                                                            | No                                                 |
| `payload.video.tracking.impressionUrls[].url` / `clickUrls[].url` | `impression_tracking_url` / `click_tracking_url`                 | Third-party trackers (one each)                                                                                                                                                                                      | No                                                 |
| `payload.app.name`                                                | `app_name`                                                       | App name in app ads (1–40 characters). Manual only                                                                                                                                                                   | No                                                 |
| `payload.adInteraction.leadFormId`                                | `page_id`                                                        | Instant Form or Instant Page                                                                                                                                                                                         | For lead ads                                       |
| `payload.compliance.regulatoryDisclaimer.text`                    | `disclaimer_text`                                                | Text-only disclaimer (TikTok placement only; cannot be removed once added)                                                                                                                                           | No                                                 |

**Smart+ ads** — TikTok mixes several texts, buttons and videos and keeps what works:

| Standard Field                           | TikTok Field          | Meaning                                                                                   | Limit             |
| ---------------------------------------- | --------------------- | ----------------------------------------------------------------------------------------- | ----------------- |
| `payload.component.bodyTexts[]`          | `ad_text_list`        | Ad texts                                                                                  | 1–5               |
| `payload.component.callToAction.types[]` | `call_to_action_list` | Buttons                                                                                   | 1–3               |
| `payload.customFields.creativeList[]`    | `creative_list`       | More creatives after the first one (more videos, carousels or TikTok posts), in camelCase | Up to 50 in total |

Texts and buttons are always lists, on manual and Smart+ ads, in requests and in answers. The standard media fields (`video`, `image`, `platform`) make the first creative. On update, the creatives you send replace the ad's whole list.

**Can be updated:** name, identity, media, texts, button, links, tracking and most `customFields` settings. Changing only the name, identity, media or texts of a manual ad sends just those changes; anything else resends the whole ad with your changes (MadConnect does this for you). **Fixed after create:** the ad group and carousel types.

### Creative Fields

`"resource": "creative"`. A TikTok creative lives inside its ad, so there is no creative `create` or `delete`: create the ad with its creative fields, and delete the ad to remove it. The creative resource reads and changes the creative part of an ad.

| Standard Field          | TikTok Field                 | Meaning and Values                      | Required          |
| ----------------------- | ---------------------------- | --------------------------------------- | ----------------- |
| `payload.accountId`     | `advertiser_id`              | Your ad account                         | Yes               |
| `payload.adId`          | `ad_id` / `smart_plus_ad_id` | The ad whose creative this is           | Yes (get, update) |
| `payload.adSetId`       | `adgroup_id`                 | List only one ad group's creatives      | No (list)         |
| `payload.campaignId`    | `campaign_id`                | List only one campaign's creatives      | No (list)         |
| `payload.format.adType` | `ad_format`                  | Same values as the ad's `creative.type` | No                |

Every other creative field is the same as in the Ad Fields table: identity, video, image, audio, platform, component, destination, tracking, `app.name`, adInteraction, compliance and the matching `customFields`. The ad-only fields `name`, `status` and `adSetId` are not taken by a creative update and do not come back on a creative `get` — use the ad for those.

**Can be updated:** everything in the creative. To rename the ad, use the ad's update.

### Creative Asset Fields

`"resource": "creativeAsset"`. Each `create` gives back an `assetId` that an ad uses. Files go into your ad account's TikTok Asset Library.

| asset.type | What it is                                                      | Use the assetId in the ad as                          |
| ---------- | --------------------------------------------------------------- | ----------------------------------------------------- |
| `VIDEO`    | mp4, mov, mpeg, avi or 3gp, up to 500 MB                        | `video.assetId`                                       |
| `IMAGE`    | jpg, png or gif (a gif is stored as a still image), up to 50 MB | `video.thumbnailAssetId` (cover) or `image[].assetId` |
| `AUDIO`    | Carousel music: mp3 only, up to 10 MB                           | `audio.assetId`                                       |

**File checks** — before uploading, MadConnect reads the start of the file to find its real type (not the file name). A file of another type is refused with a clear message, and nothing is sent to TikTok. `fileType` and `fileSize`, when sent, must match the real file. TikTok checks the video and audio content (codec) itself.

**Files** — `asset.source` says where the file comes from (`url`: a public `https://` link), and `asset.details` holds exactly one entry with `name`, `fileType` and `fileSize`.

**Get and list:** send `asset.type` too — TikTok IDs do not say which kind of file they are.

Creative assets cannot be updated or deleted through this connector.

## Examples

**1. Upload a Video**

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creativeAsset",
  "operation": "create",
  "idempotencyKey": "summer-video-001",
  "waitForResult": true,
  "payload": {
    "accountId": "7538139653560369153",
    "asset": {
      "type": "VIDEO",
      "source": "url",
      "details": [ { "url": "https://cdn.example.com/summer.mp4", "name": "Summer video" } ]
    }
  }
}
```

The answer's `result.assetId` is your video's ID. Upload the cover the same way with `"type": "IMAGE"` (same shape as the video).

**2. Create a Campaign**

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "create",
  "idempotencyKey": "summer-campaign-001",
  "waitForResult": true,
  "payload": {
    "accountId": "7538139653560369153",
    "name": "Summer Sale 2026",
    "status": "PAUSED",
    "objective": "TRAFFIC",
    "budget": [ { "dailyBudget": 50 } ]
  }
}
```

**3. Create an Ad Group**

US, women 18–34 on Android, TikTok placement, weekdays 9:00–21:00, $80 a day:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "create",
  "idempotencyKey": "summer-adgroup-001",
  "waitForResult": true,
  "payload": {
    "accountId": "7538139653560369153",
    "campaignId": "<campaignId from step 2>",
    "name": "US - Traffic - 18-34",
    "startTime": "2026-12-01T07:00:00Z",
    "destinationType": "WEBSITE",
    "optimization": { "goal": "CLICK" },
    "pacing": { "type": "PACING_MODE_SMOOTH" },
    "budget": [ { "dailyBudget": 80 } ],
    "bid": [ { "strategy": "BID_TYPE_NO_BID" } ],
    "schedules": [ { "timeUnit": "DAYS", "interval": ["MONDAY", "TUESDAY", "WEDNESDAY", "THURSDAY", "FRIDAY"], "startMinute": 540, "endMinute": 1260 } ],
    "targeting": {
      "geo": { "include": { "countries": ["US"] } },
      "demographics": { "ageGroups": ["AGE_18_24", "AGE_25_34"], "genders": ["FEMALE"] },
      "devices": { "os": [ { "type": "ANDROID" } ], "connectionTypes": ["WIFI", "CELL"] }
    },
    "customFields": { "placementType": "PLACEMENT_TYPE_NORMAL", "placements": ["PLACEMENT_TIKTOK"] }
  }
}
```

**4. Create an Ad**

A Spark Ad posted as your linked TikTok account, with the video from step 1:

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "ad",
  "operation": "create",
  "idempotencyKey": "summer-ad-001",
  "waitForResult": true,
  "payload": {
    "accountId": "7538139653560369153",
    "adSetId": "<adSetId from step 3>",
    "name": "Summer Ad 1",
    "status": "PAUSED",
    "creative": { "type": "SINGLE_VIDEO" },
    "identity": { "actorId": "<your identity ID>" },
    "video": { "assetId": "<video assetId>", "thumbnailAssetId": "<cover image assetId>" },
    "component": { "bodyTexts": ["Shop the summer sale"], "callToAction": { "types": ["SHOP_NOW"] } },
    "destination": { "linkUrl": "https://www.example.com/summer?utm_source=tiktok" },
    "tracking": { "urlParameters": "utm_source=tiktok" },
    "customFields": { "identityType": "TT_USER" }
  }
}
```

**5. Change an Ad's Text (Creative Update)**

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "creative",
  "operation": "update",
  "idempotencyKey": "summer-creative-text-001",
  "waitForResult": true,
  "payload": {
    "accountId": "7538139653560369153",
    "adId": "<adId from step 4>",
    "component": { "bodyTexts": ["Free delivery this week"] }
  }
}
```

**6. Turn It On**

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "campaign",
  "operation": "activate",
  "idempotencyKey": "summer-campaign-activate-001",
  "waitForResult": true,
  "payload": { "accountId": "7538139653560369153", "campaignId": "<campaignId>" }
}
```

**7. Change a Budget**

```json
{
  "connectionId": "a1b2c3d4e5f60718",
  "resource": "adset",
  "operation": "update",
  "idempotencyKey": "summer-adgroup-budget-001",
  "waitForResult": true,
  "payload": { "accountId": "7538139653560369153", "adSetId": "<adSetId>", "budget": [ { "dailyBudget": 120 } ] }
}
```

## Errors

When something goes wrong, the answer has `"status": "FAILED"` and an `errors` list.

**MadConnect stopped the request** — nothing was sent to TikTok; fix what `details.errorMessage` says (`result` is `null`, no `platformResponse`). A field the action does not take is refused the same way, so a typo never gets lost silently.

**TikTok refused the request** (`result` is `null`; TikTok's full answer is in `platformResponse`; TikTok's own code is in `subErrors[].clientCode`):

```json
{
  "errorCode": "API_001",
  "message": "API request failed",
  "details": { "errorMessage": "40002: The aspect ratio of your thumbnail couldn't match your video" },
  "category": "DESTINATION_ERROR",
  "isRetryable": false,
  "subErrors": [ { "clientCode": "40002", "clientMessage": "The aspect ratio of your thumbnail couldn't match your video" } ]
}
```

| errorCode | Meaning                                   | Try again?                                                    |
| --------- | ----------------------------------------- | ------------------------------------------------------------- |
| `API_001` | TikTok refused the request                | Only when `isRetryable` is `true` — otherwise fix the request |
| `API_004` | TikTok answered without a readable result | No                                                            |

**Common TikTok codes:** `40001` no permission / ad account doesn't exist; `40002` a value is not valid or not allowed; `40100` too many requests; `40105` access token not valid; `51071` TikTok service error; `40053` the video ID is not valid.

## Additional Considerations

* **Always created paused:** campaigns, ad groups and ads are always created `PAUSED`, even if you send `ACTIVE`. Use `activate` / `pause` to change status — `update` never does.
* **Live ads need three things:** the campaign, ad group and ad must all be `ACTIVE`, and TikTok must approve the ad.
* **Identity and placement:** ads on the TikTok placement must be posted as a TikTok account (`TT_USER`, `BC_AUTH_TT`) or use an authorized post (`AUTH_CODE`). A custom identity (`CUSTOMIZED_USER`) works only on Pangle and the Global App Bundle.
* **Spark Ads:** run an existing TikTok post with `payload.platform[]` and a linked TikTok account.
* **Budgets:** an ad group has a daily or a lifetime budget, never both. Under Campaign Budget Optimization, the campaign holds the budget.
* **Dates:** include your time zone (a date without one is taken as UTC). A lifetime budget needs an end time.
* **Some settings cannot change later:** campaign objective, Campaign Budget Optimization and sales destination; ad group destination type, optimization goal, billing event, pixel and placements; carousel ad types.
* **Delete is permanent:** TikTok cannot restore deleted items. Use `pause` if you may need it again.
* **Pixel:** send the pixel's number ID, not the pixel code shown in Events Manager.
* **Smart+ needs more than manual:** a Smart+ campaign and ad group need `customFields.requestId`, a ready pixel, app ID or Instant Form depending on objective.
* **Call to action:** ads on the TikTok and Pangle placements need a button.
* **Manual Sales, App and Lead campaigns are ending:** from 01 Jan 2027 TikTok stops creating manual (non-Search) Sales, App Promotion and Lead Generation campaigns; existing ones can still be read, updated, paused and deleted.
* **Not supported:** creating identities, pixels, audiences, Instant Forms or catalogs, Reach & Frequency campaigns, and uploading files from anything other than a public link.
* **Permissions changed:** if you get `40001` after your TikTok app gets new permissions, reconnect the TikTok account in the connector's Configurations tab.

For more information, see the official TikTok Marketing API documentation.

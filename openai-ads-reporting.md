# OpenAI Ads - Reporting

MadConnect connects to the OpenAI Ads API, letting you pull daily advertising performance data (impressions, clicks, spend, conversions, sales and more) for ads running in ChatGPT, directly from a client's OpenAI Ads account into your own data warehouse.

## Connector Overview

| Field                       | Description                                                                                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Connector Type              | Source                                                                                                                                    |
| Data Type                   | Reporting                                                                                                                                 |
| Description                 | Retrieve daily delivery and conversion insights from an OpenAI Ads account                                                                |
| Primary Use Case            | Campaign performance reporting, blending OpenAI Ads data with other ad platforms                                                          |
| Supported Actions           | Read                                                                                                                                      |
| API Version                 | OpenAI Ads API v1 (OpenAPI specification version 2.3.0)                                                                                   |
| API / Documentation Release | v1 initial release (no date published by OpenAI); documentation last updated October 26, 2026; latest reporting change September 30, 2026 |

## Prerequisites

### Authentication

This connector uses an API key. The key is created by the client in OpenAI Ads Manager and entered once into MadConnect. No sign-in or consent screen is involved at run time.

Each API key belongs to exactly one ad account, so data is always pulled from the account the key was created in. To report on several ad accounts, create one key and one platform configuration per account.

### Access Requirements

* An active OpenAI Ads account with access to Ads Manager
* Permission to create API keys in Ads Manager **Settings**
* Outbound HTTPS access to `api.ads.openai.com`

### Know These Before Configuring

* The **Aggregation Level** you want to report at: Ad Account, Campaign, Ad Group or Ad. This decides how detailed each row is and which dimensions are available.
* The **dimensions** (e.g. date, campaign name, country) and **metrics** (e.g. impressions, clicks, spend, conversions) you want in the report. If no metric is selected, impressions are pulled by default.

## Steps to Obtain an API Key

1. Sign in to OpenAI Ads Manager at [ads.openai.com](https://ads.openai.com)
2. Open the **Settings** page
3. Create a new **Advertiser API key** and give it a recognizable name (e.g. `MadConnect Reporting`)
4. Copy the key immediately and keep it ready to enter into MadConnect

Treat the key like a password. If it is lost or exposed, revoke it in Ads Manager **Settings** and create a new one.

## Setting Up the Connector in MadConnect

**Add Platform**

* Go to **My Platforms** → **Add Platform**
* Select **OpenAI Ads (Source)** and click **Configure**

**Authenticate**

* Paste the API key into the **API Key** field
* Click **Save** — status shows **Configured**

**Create Connection**

* Choose **OpenAI Ads** as the source
* Choose the **Aggregation Level**: Ad Account, Campaign, Ad Group or Ad
* Select your **Dimensions** and **Metrics** from the dropdowns
* Choose your destination (S3, Snowflake, BigQuery, etc.)

**Set Date Window**

Choose **Fixed Window** or **Rolling Window (Loop Back)**. Both are fully supported.

_Fixed Window_

* Select a **Start Date** and **End Date**. The same dates are used on every run, which is useful for pulling one specific historical period or backfilling data
* Both dates are included in full: 11/01/2026 to 11/10/2026 returns all 10 days
* The time picked with each date does not matter; only the calendar date is used
* If the End Date is today or later, data is pulled up to yesterday. If the whole range is in the future, the run completes with an empty result
* The Start Date can be up to 5 years back and must not be after the End Date

_Rolling Window (Loop Back)_

* Enter the number of days to look back. The date range is recalculated at every scheduled run, going back that many days from the run date
* Today is never included, because the day is not complete yet; the window ends at yesterday

**Run or Schedule**

* Run a **Manual Pull** for one-time data retrieval
* Or set up a **Scheduled Sync** for recurring pulls (e.g. daily)

**Review and Save Connection**

* Review the configuration and click **Save**

## Data Dictionary

### Aggregation Levels

The aggregation level sets the level of detail of each row. Dimensions for a lower level are not available at a higher level — for example, Ad Name needs the Ad level.

| Aggregation Level | Available Entity Dimensions                                               |
| ----------------- | ------------------------------------------------------------------------- |
| Ad Account        | `account_id`, `account_name`                                              |
| Campaign          | Ad Account dimensions + `campaign_id`, `campaign_name`, `campaign_status` |
| Ad Group          | Campaign dimensions + `ad_group_id`, `ad_group_name`, `ad_group_status`   |
| Ad                | Ad Group dimensions + `ad_id`, `ad_name`, `ad_status`                     |

`date`, `country`, `device` and `platform` are available at every level.

### Dimensions

| Dimension                                           | Description                                                                |
| --------------------------------------------------- | -------------------------------------------------------------------------- |
| `date`                                              | Report day (YYYY-MM-DD). Always included automatically as the first column |
| `account_id` / `account_name`                       | Ad account ID and name                                                     |
| `campaign_id` / `campaign_name` / `campaign_status` | Campaign ID, name and status                                               |
| `ad_group_id` / `ad_group_name` / `ad_group_status` | Ad group ID, name and status                                               |
| `ad_id` / `ad_name` / `ad_status`                   | Ad ID, name and status                                                     |
| `country`                                           | Country where the ad was shown                                             |
| `device`                                            | Device type                                                                |
| `platform`                                          | Platform where the ad was shown (e.g. iOS, Android, web)                   |

### Metrics

| Metric             | Type         | Description                                                                      |
| ------------------ | ------------ | -------------------------------------------------------------------------------- |
| `impressions`      | Whole number | Number of times ads were shown. Pulled by default when no metric is selected     |
| `clicks`           | Whole number | Number of clicks                                                                 |
| `spend`            | Currency     | Amount spent, in the ad account currency                                         |
| `ctr`              | Decimal      | Click-through rate                                                               |
| `cpc`              | Currency     | Cost per click                                                                   |
| `cpm`              | Currency     | Cost per 1,000 impressions                                                       |
| `conversions`      | Whole number | Attributed conversions                                                           |
| `cpa`              | Currency     | Cost per conversion                                                              |
| `post_click_cvr`   | Decimal      | Conversion rate after a click                                                    |
| `attributed_sales` | Currency     | Attributed order value. Adds an `attributed_sales_currency` column automatically |
| `roas`             | Decimal      | Return on ad spend                                                               |

### Sample Report Output (Campaign Level)

| Column          | Example Value  | Notes                                |
| --------------- | -------------- | ------------------------------------ |
| `date`          | 2026-11-15     | Always included automatically        |
| `campaign_name` | Holiday Launch | Text                                 |
| `country`       | United States  | Text                                 |
| `impressions`   | 15420          | Whole number                         |
| `clicks`        | 342            | Whole number                         |
| `spend`         | 128.50         | Currency, in the ad account currency |
| `conversions`   | 18             | Whole number                         |

Each selected dimension and metric becomes a column in your destination, in the order selected. If a value is not returned for a row, the column is still present and left empty.

## Additional Considerations

* **Daily data**: every row represents one day. Dates follow the ad account's timezone.
* **Today is excluded**: data is pulled up to yesterday, since the current day is incomplete and conversions may still be arriving.
* **Historical range**: up to 5 years back. A Fixed Window longer than one year is automatically split into one-year requests and delivered as one result — no manual action needed.
* **Large reports**: if a report has more rows than fit in one response, MadConnect automatically retrieves the remaining pages.
* **Rate limits**: OpenAI allows 600 requests per minute per endpoint and 1,200 per minute overall. If the limit is reached, MadConnect waits and retries automatically.
* **Conversion attribution**: conversion metrics use OpenAI's default attribution — 30-day click and 1-day view, based on the ad interaction date. Since September 30, 2026, conversion totals include view-through conversions and can differ from reports pulled before that date. Impressions, clicks and spend are not affected.
* **One account per key**: each API key covers a single ad account. Use a separate platform configuration for each account.
* **No data in range**: if no activity matches the selected date range, the run completes successfully with an empty result.
* **Read-only**: this connector only reads reporting data. It never creates or changes anything in the client's OpenAI Ads account.

For more information, see the official [OpenAI Ads API documentation](https://developers.openai.com/ads).

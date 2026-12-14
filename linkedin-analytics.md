# LinkedIn - Reporting - Analytics

MadConnect connects to LinkedIn's Ad Analytics API to pull LinkedIn Ads reporting data (impressions, clicks, spend and other performance metrics) into your own data destination.

## Connector Overview

| Field              | Value                                                                             |
| ------------------ | --------------------------------------------------------------------------------- |
| Connector Type     | Source                                                                            |
| Data Type          | Reporting                                                                         |
| Purpose            | Retrieve LinkedIn Ads analytics, follow API pagination, and write results to CSV. |
| Authentication     | OAuth 2.0                                                                         |
| API Endpoint       | `GET https://api.linkedin.com/rest/adAnalytics`                                   |
| API Version Header | `LinkedIn-Version`; connector default is `202610`.                                |
| Output             | CSV output file for non-empty results.                                            |
| Release Date       | November 2026                                                                     |

## Access Requirements

* A LinkedIn account with access to the advertising data being requested.
* A LinkedIn developer application with the required Marketing API access and OAuth permissions for the account.
* A MadConnect LinkedIn platform connection authenticated through OAuth 2.0.
* Outbound HTTPS access to `api.linkedin.com`.

## Configure the Connector

1. Make LinkedIn available under **My Platforms** in MadConnect.
2. Authenticate the LinkedIn platform connection using the account that can access the required advertising data.
3. Create a LinkedIn Reporting source connection.
4. Configure the source settings below, including a start date and at least one facet.
5. Select the connection in a source flow and configure the required output and schedule settings.

## Source Configuration

| Field             | Required           | Default                 | Description                                                                                                                                                              |
| ----------------- | ------------------ | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `accounts`        | One facet required | —                       | LinkedIn sponsored account URNs or numeric account IDs. Numeric IDs are converted to `urn:li:sponsoredAccount:{id}`.                                                     |
| `campaigns`       | One facet required | —                       | Sponsored campaign URNs or numeric campaign IDs.                                                                                                                         |
| `campaignGroups`  | One facet required | —                       | Sponsored campaign group URNs or numeric IDs.                                                                                                                            |
| `companies`       | One facet required | —                       | Organization URNs or numeric organization IDs.                                                                                                                           |
| `shares`          | One facet required | —                       | LinkedIn share URNs. Numeric IDs are not converted.                                                                                                                      |
| `accountId`       | No                 | —                       | Alternative account identifier; used as `accounts` only when `accounts` is not set.                                                                                      |
| `entityId`        | No                 | —                       | Alternative account identifier; checked after `accountId` when `accounts` is not set.                                                                                    |
| `reportType`      | No                 | `statistics`            | Finder type: `statistics` or `analytics`.                                                                                                                                |
| `dimensions`      | No                 | `CAMPAIGN`              | One to three dimensions for `statistics`; exactly one for `analytics`. A comma-separated string or list is accepted. `pivots` and `dimension` are also accepted aliases. |
| `metrics`         | No                 | `impressions`, `clicks` | Requested metric fields as a comma-separated string or list.                                                                                                             |
| `timeGranularity` | No                 | `DAILY`                 | LinkedIn reporting time granularity.                                                                                                                                     |
| `campaignType`    | No                 | —                       | Optional LinkedIn campaign type filter.                                                                                                                                  |
| `sortByField`     | No                 | —                       | Optional sort field. Must be provided together with `sortByOrder`.                                                                                                       |
| `sortByOrder`     | No                 | —                       | Optional sort order. Must be provided together with `sortByField`.                                                                                                       |
| `startDate`       | Yes                | —                       | Start of the reporting date range in ISO date or datetime format.                                                                                                        |
| `endDate`         | No                 | —                       | End of the reporting date range in ISO date or datetime format; must be on or after `startDate`.                                                                         |
| `timezone`        | No                 | —                       | Accepted, but not currently applied. The date range is interpreted from the supplied ISO date values.                                                                    |
| `objectiveType`   | No                 | —                       | Accepted, but not currently applied to the reporting request.                                                                                                            |

At least one of `accounts`, `campaigns`, `campaignGroups`, `companies`, or `shares` must contain a value. A pivot alone does not satisfy LinkedIn's finder requirement. Facet values may be full LinkedIn URNs; numeric IDs are accepted for all listed facets except `shares`.

`dateRange` and `pivotValues` are always requested. The connector adds configured metrics to those fields and supports at most 20 requested fields in total.

### Example

```json
{
  "accounts": "123456789",
  "campaigns": "",
  "campaignGroups": "",
  "companies": "",
  "shares": "",
  "reportType": "analytics",
  "pivots": ["ACCOUNT"],
  "metrics": ["impressions", "clicks", "landingPageClicks", "costInLocalCurrency", "costInUsd"],
  "timeGranularity": "ALL",
  "campaignType": "TEXT_AD",
  "sortByField": "IMPRESSIONS",
  "sortByOrder": "ASCENDING",
  "startDate": "2026-11-15T00:00:00-09:00",
  "endDate": "2026-11-18T00:00:00-09:00",
  "timezone": "America/Anchorage",
  "objectiveType": "ENGAGEMENT"
}
```

The connector converts numeric account IDs to LinkedIn URNs before making the API request.

## Reporting Finders

| reportType   | API query                               | Dimension requirements                                    |
| ------------ | --------------------------------------- | --------------------------------------------------------- |
| `statistics` | `q=statistics`, with `pivots=List(...)` | One to three dimensions. Default dimension is `CAMPAIGN`. |
| `analytics`  | `q=analytics`, with `pivot=...`         | Exactly one dimension.                                    |

The selected finder and dimensions must also be supported by LinkedIn for the requested account, metrics, time range, and granularity.

## Output

Results from all pages are combined in the CSV file. Empty responses do not produce a file.

| Result status | Meaning                                                                         |
| ------------- | ------------------------------------------------------------------------------- |
| `success`     | Report data was returned and written to a CSV file.                             |
| `empty`       | LinkedIn returned no records.                                                   |
| `failure`     | The request could not be completed; review the error details and configuration. |

## Troubleshooting

| Symptom                   | Check                                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| Access token is missing   | Re-authenticate the LinkedIn platform connection and verify OAuth setup.                             |
| Finder requires a facet   | Add at least one supported facet; dimensions alone are insufficient.                                 |
| Invalid date error        | Provide `startDate` as an ISO date and ensure `endDate` is not earlier.                              |
| Invalid dimension count   | Use one to three dimensions for `statistics` or exactly one for `analytics`.                         |
| Too many requested fields | Reduce metrics; `dateRange` and `pivotValues` count toward the 20-field limit.                       |
| LinkedIn HTTP error       | Verify account access, API permissions, requested fields, facet values, date range, and API version. |
| No output file            | Check for `empty` status; a CSV is created only when the API returns records.                        |

For more information, see LinkedIn's [Ads Reporting documentation](https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/ads-reporting).

# OpenAI Ads - Audience - Custom Audiences

MadConnect connector guide for creating and maintaining OpenAI Ads custom audiences from audience files.

## Connector Overview

| Field          | Value                                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------ |
| Connector Type | Destination                                                                                                  |
| Data Type      | Audience Activation                                                                                          |
| Purpose        | Create audiences and add or replace audience membership using CSV uploads; archive audiences when requested. |
| Authentication | OpenAI Ads API key sent as a Bearer token                                                                    |
| API Base URL   | `https://api.ads.openai.com/v1`                                                                              |

## API and Documentation Version

| Item                                       | Value                                                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| API version                                | v1, shown in the official API base URL and endpoint examples.                                                      |
| Documentation version                      | Current live OpenAI Ads Custom Audiences documentation. The page has no separately numbered documentation version. |
| API release date                           | Not stated on the official Custom Audiences documentation page or Ads documentation index.                         |
| Documentation release or last-updated date | Not stated on the official page.                                                                                   |
| Verified against official documentation    | 17 November 2026                                                                                                   |

OpenAI publishes the API route version as v1, but does not publish a Custom Audiences API release date or a revision number for this documentation page. Do not infer a release date from the API version.

## Official References

* [Custom Audiences API](https://developers.openai.com/ads/custom-audiences)
* [OpenAI Ads documentation index](https://developers.openai.com/ads/llms.txt)
* [OpenAI Ad Tools Terms](https://openai.com/policies/ad-tools-terms/)

## Access Requirements

* An OpenAI Ads account and an Ads API key created in Ads Manager settings.
* Store the key in the MadConnect connector secret field `access_token`. The connector sends it as `Authorization: Bearer ...`.
* Allow outbound HTTPS access to `api.ads.openai.com`.
* The API key can access only audiences associated with its ad account.
* Use only first-party audience data you have the right to use. OpenAI Custom Audiences are not supported for campaigns targeting the EEA or Switzerland.

## Configure Connector

1. Create an Ads API key in OpenAI Ads Manager.
2. Add the OpenAI Audience Destination platform in MadConnect and save the key as `access_token`.
3. Create a destination connection and map the source data to the MadConnect audience fields listed below.
4. Choose the appropriate load and schedule settings for the source. The connector groups rows by action and audience, then sends a separate upload for each group.

## Supported Actions

| Input action | Connector behavior                                                                                                                                                                  | API operation                         |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `add`        | Adds file identifiers to an existing audience. Existing audience is selected by `segment_id` or exact active `segment_name`.                                                        | `POST /custom_audiences/{id}/add`     |
| `replace`    | Replaces all membership for an existing audience with the supplied full snapshot. Requires a current membership revision.                                                           | `POST /custom_audiences/{id}/replace` |
| `delete`     | Archives the entire audience. It does not remove only the identifiers in the file.                                                                                                  | `POST /custom_audiences/{id}/archive` |
| `update`     | If `segment_id` is supplied, adds members to that audience. Otherwise, an exact active name match is added to; if no match exists, the connector creates an audience from the file. | `/add` or `POST /custom_audiences`    |

{% hint style="warning" %}
**Important:** The OpenAI API has a separate `/remove` membership endpoint, but this connector does not expose it. Input action `delete` means archive, not member removal. Direct input action `create` is not supported; use `update` to create when the audience name does not exist.
{% endhint %}

## Input Data Dictionary

Column names are case-insensitive. Standard audience columns are normalized before grouping and CSV creation.

| MadConnect input column | OpenAI field or use   | Requirements                                                                                     |
| ----------------------- | --------------------- | ------------------------------------------------------------------------------------------------ |
| `action`                | Connector operation   | `add`, `replace`, `delete`, or `update`.                                                         |
| `segment_id`            | Custom audience ID    | OpenAI audience identifier, commonly `caud_...`. Recommended when updating an existing audience. |
| `segment_name`          | API `name`            | Required when creating or resolving an audience by name; at least three characters.              |
| `segment_description`   | API `description`     | Optional. Used when `update` creates a missing audience.                                         |
| `email`                 | `email`               | Raw email; connector trims whitespace. OpenAI trims and lowercases it.                           |
| `email_sha256`          | `email_sha256`        | Precomputed 64-character hexadecimal SHA-256 digest of normalized email.                         |
| `phone`                 | `phone_number`        | Raw phone in E.164 format, including `+` and country code.                                       |
| `phone_sha256`          | `phone_number_sha256` | Precomputed 64-character hexadecimal SHA-256 digest of normalized E.164 phone.                   |
| `gaid`                  | `gaid`                | Raw nonzero hyphenated UUID. Do not hash it before upload.                                       |

If both a standard column and its OpenAI-specific column are populated with different values on the same row, input validation fails before API calls. Unused identifier cells may be blank. At least one supported identifier must be present in each upload group.

## Identifier Preparation

* **Email:** trim surrounding whitespace. Do not remove dots or plus tags. OpenAI lowercases raw email before matching.
* **Phone:** provide a valid E.164 value such as `+12025550123`.
* **Hashed email and phone:** provide SHA-256 hex, exactly 64 hexadecimal characters. Hash UTF-8 normalized values without a trailing newline; do not use Base64.
* **GAID:** provide the raw nonzero hyphenated UUID. OpenAI normalizes and hashes it internally.
* **Mixed identifier CSVs** use `identifier_resolution: auto`. Each populated identifier is a candidate; unused cells can be empty.

## File Upload and Size Handling

The official OpenAI limit is 500,000,000 bytes per uploaded file. The connector builds UTF-8 CSV and splits larger generated files at row boundaries. Each chunk includes its own CSV header and stays within the configured limit. A single row larger than the limit cannot be split and fails validation.

* **Create:** create the audience using the first chunk, then add remaining chunks.
* **Add:** submit each chunk with `/add`.
* **Replace:** submit the first chunk with `/replace`, then append remaining chunks with `/add` so the final membership represents the full snapshot.

{% hint style="warning" %}
**Replace limitation:** Multi-file replacement is not atomic. If a later chunk fails, the audience may contain only part of the desired membership. Reconcile membership before retrying.
{% endhint %}

## API Request Flow

| Purpose          | Endpoint                              | Request details                                                                                                            |
| ---------------- | ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Upload CSV       | `POST /uploads`                       | Multipart file with `purpose=custom_audience`. Response supplies `file_id`.                                                |
| Create audience  | `POST /custom_audiences`              | Sends `name`, `file_id`, `filename`, `mimetype`, `file_size`, and `identifier_resolution=auto`; `description` is optional. |
| Read audience    | `GET /custom_audiences/{id}`          | Used to wait for readiness and read `membership_revision`.                                                                 |
| Add members      | `POST /custom_audiences/{id}/add`     | Sends `file_id`, `identifier_resolution=auto`, and `expected_revision` when available.                                     |
| Replace members  | `POST /custom_audiences/{id}/replace` | Sends `file_id`, `identifier_resolution=auto`, and required `expected_revision`.                                           |
| Archive audience | `POST /custom_audiences/{id}/archive` | Archives the audience; no membership file is uploaded.                                                                     |

Each membership request includes a unique `Idempotency-Key`. Add and Replace are asynchronous. The connector waits for the audience to be ready and waits between dependent chunks. The final membership operation can still be processing when the connector returns; the result includes its `operation_id` and status.

## Reports and Errors

Successful connector output includes `segment_info` entries with `segment_id`, `segment_name`, `action`, and `status`, plus per-operation results. Input validation, unsupported actions, missing audience identifiers, invalid identifier formats, and an oversized single row are reported as structured connector errors.

## Important Notes

* Multiple audience/action groups may be provided in one source file; the connector creates a separate upload for each group.
* Audience name lookup uses exact matching and excludes archived audiences. Ambiguous active matches require `segment_id`.
* Membership revisions protect Replace requests from stale updates. Refresh current audience state before manual retries.
* API acceptance does not mean membership processing has finished. Use the returned operation ID to check final status when needed.
* Only upload first-party data with required rights, notices, consent, and legal basis.

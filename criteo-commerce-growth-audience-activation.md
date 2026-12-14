# Criteo - Audience - Commerce Growth

MadConnect integrates with the Criteo Marketing Solutions API to sync customer data to Criteo Commerce Growth contact list audience segments.

## Connector Overview

| Field                    | Value                                                                                                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Source / Destination** | Destination                                                                                                                                                                                                   |
| **Connector Type**       | Audience                                                                                                                                                                                                      |
| **Data Type**            | Audience                                                                                                                                                                                                      |
| **Description**          | Sync customer data to Criteo Commerce Growth to enable precise targeting and personalized advertising experiences. This connector supports the creation and updating of contact list-based audience segments. |
| **Supported Actions**    | Create / Add / Remove                                                                                                                                                                                         |
| **Criteo API**           | Criteo Marketing Solutions API, version 2026-07                                                                                                                                                               |

## Prerequisites

To activate the connector, ensure the following:

### Active Criteo Commerce Growth Account

Ensure your organization has access to Criteo Commerce Growth with API permissions enabled for managing audience segments.

### Authentication Requirements

**OAuth Authentication**: Authenticate your Criteo Commerce Growth account using OAuth within MadConnect.

### Permission Requirements

The authenticating user must have permissions to manage contact list audience segments via API.

* The Criteo app must include the **Marketing Solutions** product with **Audience – Manage** permission (scope `MarketingSolutions_Audience_Manage`).
* Consent must be granted for the Marketing Solutions advertiser used in the connection.

{% hint style="warning" %}
Without this scope, every request fails with `missing-scope: MarketingSolutions_Audience_Manage`.
{% endhint %}

## Configure Connector

To configure the **Criteo Commerce Growth - Audience** API connector in MadConnect, follow these steps:

1. **Navigate to the My Platforms Section** – In the MadConnect UI, go to **My Platforms**.
2. **Add a New Platform** – Click **Add Platform**.
3. **Select Criteo Commerce Growth - Audience** – Choose the **Criteo Commerce Growth - Audience** tile and click **Configure**.
4. **Go to Configuration** – Navigate to the **Configuration** tab.
5. **Sign in with Criteo** – Click the **Sign in with Criteo** button.
6. **Authenticate with Criteo** – You will be redirected to Criteo's login page. Sign in using your Criteo account credentials.
7. **Authorize MadConnect** – Grant MadConnect permission to manage audiences in Criteo Commerce Growth.
8. **Verify Configuration** – Ensure the connector status is marked as **Configured** under **My Platforms**.

## Connection Configuration (UI Fields)

| Field         | Required | Description                                                                                                         |
| ------------- | -------- | ------------------------------------------------------------------------------------------------------------------- |
| Advertiser ID | Yes      | Criteo Marketing Solutions advertiser ID. New audience segments are created under this advertiser (`advertiserId`). |

## Audience Schema

### Identifier Field

* **Field Name**: `email`
* **Data Type**: String
* **Description**: Email address of the user. The connector sends email identifiers to Criteo (`identifierType: email`). Empty values are skipped.

### Segment Name Field

* **Field Name**: `segment_name`
* **Data Type**: String
* **Description**: The name of the segment being created.
* **Example**: `Summer_Promo_Buyers`

### Segment ID Field

* **Field Name**: `segment_id`
* **Data Type**: String
* **Description**: Unique identifier for the audience segment assigned by Criteo. Required when removing users.
* **Example**: `abcdef123456`

### Action Field

* **Field Name**: `action`
* **Data Type**: String
* **Accepted Values**: `add` or `create` (add users), `remove`, `delete` or `opt-out` (remove users)
* **Example**: `add`

## How the Schema Works in MadConnect

### Audience Creation

* If a `segment_name` is provided and `segment_id` is not, MadConnect will create a new contact list segment in Criteo using the provided name, under the Advertiser ID of the connection.
* The `action` field must be set to `add` (or `create`) during audience creation.
* After the segment is created, MadConnect adds all email addresses in the file to it. The new segment ID is returned in **Reports → info**.
* If the same `segment_name` appears in more than one file of the same transfer, the segment is created once and the other files add to it.

### Managing Existing Audiences

* If a `segment_id` exists, IDs will be added or removed based on the `action` field (`add` → add; `remove` / `delete` / `opt-out` → remove).
* Removing users requires `segment_id`.
* Any valid ID field sent to Criteo that the connector supports will be used for matching.

### Criteo API Calls Used

| Operation      | Criteo API call                                                                           | Body                                                                                      |
| -------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Create segment | `POST /2026-07/marketing-solutions/audience-segments/create`                              | `type: AudienceSegment`, `name`, `advertiserId`, `description`, `contactList: {}`         |
| Add users      | `PATCH /2026-07/marketing-solutions/audience-segments/{audience-segment-id}/contact-list` | `type: ContactlistAmendment`, `operation: add`, `identifierType: email`, `identifiers`    |
| Remove users   | `PATCH /2026-07/marketing-solutions/audience-segments/{audience-segment-id}/contact-list` | `type: ContactlistAmendment`, `operation: remove`, `identifierType: email`, `identifiers` |

### Limits and Behavior

* Identifiers are sent in chunks of 30,000 per request (Criteo limit: 50,000 per request).
* Empty email values are skipped.
* Criteo returns 200 even when a segment is only partially created; problems are listed in the response errors.
* Criteo processes audience updates daily at 0h and 12h UTC, and changes can take around 5 hours to reach live campaigns.

### UI Enhancements

* Users can configure additional metadata (e.g., audience source, lifespan) via dropdowns in the MadConnect UI.
* These settings can be modified at the connection level as needed.

For more details on the Criteo Commerce Growth API, refer to the [Criteo Audience Segments documentation](https://developers.criteo.com/marketing-solutions/docs/audience-segments#manage-contact-lists).

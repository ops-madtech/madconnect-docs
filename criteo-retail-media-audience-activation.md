# Criteo - Audience - Retail Media

MadConnect integrates with the Criteo Retail Media API to sync first-party audience data to Criteo Retail Media contact list audience segments.

## Connector Overview

| Field                    | Value                                                                                                                                                                                                                                                     |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Source / Destination** | Destination                                                                                                                                                                                                                                               |
| **Connector Type**       | Audience Activation                                                                                                                                                                                                                                       |
| **Data Type**            | Audience                                                                                                                                                                                                                                                  |
| **Description**          | Sync first-party audience data to Criteo Retail Media, enabling precise targeting for retail media campaigns. This connector allows advertisers to create and update audience segments for personalized ad delivery within Criteo's retail media network. |
| **Supported Actions**    | Create / Add / Remove                                                                                                                                                                                                                                     |
| **Criteo API**           | Criteo Retail Media API, version 2026-07 (contact list audience segments)                                                                                                                                                                                 |

## Prerequisites

To activate the connector, ensure the following:

### Active Criteo Retail Media Account

Ensure you have an active Criteo Retail Media account with the necessary permissions to manage audience segments.

### Authentication Requirements

**OAuth Authentication**: Authenticate your Criteo Retail Media account using OAuth within MadConnect.

* The Criteo app must have the **Retail media platform** product with the **Audiences – Manage** permission (scope `RetailMedia_Audience_Manage`).

### Necessary Information

* **Retailer ID** is mandatory when creating a segment.
* The Account ID and Retailer ID are entered in the connection (see Connection Configuration below).

## Configure Connector

To configure the **Criteo Retail Media - Audience** API connector in MadConnect, follow these steps:

1. **Navigate to the My Platforms Section** – In the MadConnect UI, go to **My Platforms**.
2. **Add a New Platform** – Click **Add Platform**.
3. **Select Criteo Retail Media - Audience** – Choose the **Criteo Retail Media - Audience** tile and click **Configure**.
4. **Go to Configuration** – Navigate to the **Configuration** tab.
5. **Sign in with Criteo** – Click the **Sign in with Criteo** button.
6. **Authenticate with Criteo** – You will be redirected to Criteo's login page. Sign in using your Criteo account credentials.
7. **Authorize MadConnect** – Grant MadConnect permission to manage audiences in Criteo Retail Media.
8. **Verify Configuration** – Ensure the connector status is marked as **Configured** under **My Platforms**.

## Connection Configuration (UI Fields)

| Field       | Required | Description                                                                                                |
| ----------- | -------- | ---------------------------------------------------------------------------------------------------------- |
| Account ID  | Yes      | Criteo Retail Media account ID. New segments are created under this account (`accountId` in the API path). |
| Retailer ID | Yes      | Criteo retailer ID the segment is linked to (`retailerId`). Required by Criteo when creating a segment.    |

## Audience Schema

### Identifier Field

* **Field Name**: `email_sha256`
* **Data Type**: String (SHA-256 hashed)
* **Description**: Hashed email address of the user. The connector sends email identifiers to Criteo (`identifierType: email`). Empty values are skipped.

### Segment Name Field

* **Field Name**: `segment_name`
* **Data Type**: String
* **Description**: The name of the audience being created in Criteo Retail Media.
* **Example**: `Holiday_Shoppers_Q4`

### Segment ID Field

* **Field Name**: `segment_id`
* **Data Type**: String
* **Description**: Unique identifier for the audience segment assigned by Criteo. Required when removing users.
* **Example**: `123456789`

### Action Field

* **Field Name**: `action`
* **Data Type**: String
* **Accepted Values**: `add` or `create` (add users), `remove`, `delete` or `opt-out` (remove users)
* **Example**: `add`

## How the Schema Works in MadConnect

### Audience Creation

* If a `segment_name` is provided and `segment_id` is not, MadConnect will create a new audience in Criteo using the provided name, under the Account ID and Retailer ID of the connection.
* The `action` field must be set to `add` (or `create`) during audience creation.
* After the segment is created, MadConnect adds all email addresses in the file to it. The new segment ID is returned in **Reports → info**.
* If the same `segment_name` appears in more than one file of the same transfer, the segment is created once and the other files add to it.

### Managing Existing Audiences

* If a `segment_id` exists, IDs will be added or removed based on the `action` field (`add` → add; `remove` / `delete` / `opt-out` → remove).
* Removing users requires `segment_id`.
* Any valid ID field sent to Criteo that the connector supports will be used for matching.

{% hint style="info" %}
The connector does not delete segments or clear a whole contact list; `delete` and `opt-out` only remove the users in the file.
{% endhint %}

### Criteo API Calls Used

| Operation      | Criteo API call                                                                            | Body                                                                                              |
| -------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Create segment | `POST /2026-07/retail-media/accounts/{accountId}/audience-segments/create`                 | `type: AudienceSegment`, `name`, `description`, `retailerId`, `contactList.identifierType: Email` |
| Add users      | `POST /2026-07/retail-media/audience-segments/{audienceSegmentId}/contact-list/add-remove` | `type: AddRemoveContactlist`, `operation: add`, `identifierType: email`, `identifiers`            |
| Remove users   | `POST /2026-07/retail-media/audience-segments/{audienceSegmentId}/contact-list/add-remove` | `type: AddRemoveContactlist`, `operation: remove`, `identifierType: email`, `identifiers`         |

### Limits and Behavior

* Identifiers are sent in chunks of 30,000 per request (Criteo limit: 50,000 identifiers per request).
* Empty email values are skipped.
* Criteo uses a partial approval model: requests return 200 OK even if an item fails, with the problem listed in warnings/errors (e.g. `name-must-be-unique`, `name-must-not-be-empty`, `segment-not-found`). Use a new `segment_name` for each new segment.
* Only Contact List segments are created through the API; event-based segments are not supported in the stable API.
* Criteo processes audience updates daily at 0h and 12h UTC, and changes can take around 5 hours to reach live campaigns.

### UI Enhancements

* Users can configure additional metadata (e.g., audience source, lifespan) via dropdowns in the MadConnect UI.
* These settings can be modified at the connection level as needed.

For more details on the Criteo Retail Media Audience API, refer to the [Criteo API documentation](https://developers.criteo.com/retail-media/docs/audience-segment-endpoints).

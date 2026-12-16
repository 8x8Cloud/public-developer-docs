# CC Historical Analytics Detailed Report

## Approach for JSON vs XLSX/CSV

The common `historical-metrics` endpoint has a limitation where the JSON `/data` response is limited to 10,000 records. The XLSX/CSV download available at `historical-metrics/detailed-report` does not have this limitation. An XLSX download holds at most 1,000,000 rows (a larger report's XLSX holds the first 1,000,000, with a truncation notice and without the total row), and a CSV download at most 3,000,000; see [6b. Get Report Download](/analytics/docs/cc-historical-analytics-summary-report#6b-get-report-download-csvxlsx).

To overcome this limitation the `historical-metrics/detailed-report` endpoint is available to allow for consumers to access JSON format data for large result sets expected with detailed reports.

> ❗️ **Requirement: for CSV/XLSX content**
>
> Leverage the `historical-metrics` endpoint. CSV/XLSX is not available via `historical-metrics/detailed-report`
>
>

> ❗️**Strong Recommendation: for JSON content**
>
> Leverage the `historical-metrics/detailed-report` endpoint and the result set won't be limited to 10,000 records.
>
> This guarantees a full result set regardless of the size of the response.
>
>

> 📘 **You will need a working API key to begin**
>
> [How to get API Keys](/analytics/docs/how-to-get-api-keys)
>
>

The base URL is region specific, based on the location of your Contact Center tenant.

* United States: `https://api.8x8.com/analytics/cc/{version}/historical-metrics/`
* Europe: `https://api.8x8.com/eu/analytics/cc/{version}/historical-metrics/`
* Asia-Pacific: `https://api.8x8.com/au/analytics/cc/{version}/historical-metrics/`
* Canada: `https://api.8x8.com/ca/analytics/cc/{version}/historical-metrics/`
* {version} to be replaced by current Version. As of August 2025 this is 8 resulting in /v8/

## 1. Authenticate to retrieve access token

[OAuth Authentication for 8x8 XCaaS APIs](/analytics/docs/oauth-authentication-for-8x8-xcaas-apis) is used to get a temporary `access_token` for use in with this API

**Outputs For Next Step:**

* access_token
* expires_in

The following steps will use the access_token as a Bearer Token form of authentication. This takes the form of the  

`Authorization` header being set to `Bearer access_token` (Space between Bearer and the access_token)

## 2 Multitenancy support

If the API is used for a multitenant customer the requests should contain *"X-Tenant-Info"* header variable where needs to specify the desired tenantId. The "X-Tenant-Info" header is not mandatory in case of a single tenant customer.

The following error messages could be returned when dealing with a multitenant customer:

* if for a multitenant customer request the *"X-Tenant-Info"* header is not provided the HTTP 400 code along with *"Bad request: X-Tenant-Info header is missing."* message will be returned
* if a wrong tenantId is provided the HTTP 400 code along with *"Bad request: Invalid value for X-Tenant-Info header."* message will be returned

## 3. Get Available Report Types

CC Historical Analytics allows the consumer to get a listing of the available reports including information about their options and available data.

> 📘 **Available Detailed Reports**
>
> Currently `detailed-reports-interaction-details` and `detailed-reports-agent-status-change` are the available detailed interaction reports. For detailed Post-call survey reports, see the [Post Call Survey](/analytics/docs/customer-experience-post-call-survey) section.
>
>

Additional information about each of the reports and detailed definitions of metrics can be found in the [Interaction Details Report Metrics Glossary](#31-interaction-details-report-metrics-glossary) and [Agent Status Change Detailed Report Metrics Glossary](#32-agent-status-change-detailed-report-metrics-glossary)

### Parameters

**Method: GET**

#### Headers

| Name | Required | Description | Example |
| --- | --- | --- | --- |
| Authorization | ✓ | Pass the access_token returned from the authentication request as a Bearer token `Bearer {access_token}` | Bearer kfjdfi3jfopajdkf93fa9pjfdoiap |

#### Path

| Name | Required | Description | Example |
| --- | --- | --- | --- |
| version | ✓ | The current version is `v8` | v8 |
| report-type | ☐ | Specific report type to get information on. Omit this parameter to get all report types. | agent-status-by-status-code |

[API reference](/analytics/reference/cc-historical-analytics-report-types)

### Report Types Request

The response shows each `report-type` that's available.

all report typessingle report type

```bash
curl --location --request GET 'https://api.8x8.com/analytics/cc/v8/historical-metrics/report-types' \
     --header 'Authorization: Bearer {access_token}'

```

```bash
curl --location --request GET 'https://api.8x8.com/analytics/cc/v8/historical-metrics/report-types/detailed-reports-interaction-details' \
     --header 'Authorization: Bearer {access_token}' 

```

### Report Types Response

The response shows each `report-type` that's available.

**Outputs For Next Step:**  

For detailed reports the response has a number of elements to guide the usage:

* `type` each report type has a unique definition
* `metrics` these are the available metrics for the report type. When creating a report. See the [Interaction Details Report Metrics Glossary](#31-interaction-details-report-metrics-glossary) and [Agent Status Change Detailed Report Metrics Glossary](#32-agent-status-change-detailed-report-metrics-glossary) for additional detail on the definition of the available metrics
  * if no metrics are specified: All metrics will be returned
  * if metrics are specified: ONLY the specified metrics will be returned
* `searchQuery` Provides information on the searchable fields and the operators for those searches. See [searchQuery](/analytics/docs/cc-historical-analytics-detailed-report#searchquery) below for more detailed description.
  * `fields` field name of searchable field
  * `operators` list of valid operators

Generic Example:

```json
    [
        {
            "type": "report type name",
            "metrics": [
                "report metric 1",
                "report metric 2"
            ],
            "searchQuery": {
                "fields": [
                    "searchable field 1",
                    "searchable field 2"
                ],
                "operators": [
                    "=",
                    "!=",
                    ">",
                    ">=",
                    "<=",
                    "<",
                    "contains",
                    "not-in",
                    "in",
                    "is-empty",
                    "is-not-empty"
                ]
            }
        }
    ]

```

**Sample Response for single report type**

```json
{
    "type": "detailed-reports-interaction-details",
    "metrics": [
        "agentNotes",
        "blindTransferToAgent",
        "blindTransferToQueue",
        "campaignId",
        "campaignName",
        "caseFollowUp",
        "caseNumber",
        "channelId",
        "coldTransfers",
        "conferencesEstablished",
        "consultationsEstablished",
        "contactedParty",
        "contactedPartyType",
        "creationTime",
        "customerName",
        "destination",
        "destinationType",
        "direction",
        "dispositionAction",
        "externalTransactionData",
        "finishedTime",
        "interactionId",
        "interactionLabels",
        "interactionType",
        "ivrTreatmentDuration",
        "mediaType",
        "originalInteractionId",
        "originalTransactionId",
        "origination",
        "outboundPhoneCode",
        "outboundPhoneCodeId",
        "outboundPhoneCodeList",
        "outboundPhoneCodeListId",
        "outboundPhoneCodeText",
        "outboundPhoneShortCode",
        "participantAssignNumber",
        "participantBusyDuration",
        "participantHandlingDuration",
        "participantHandlingEndTime",
        "participantHold",
        "participantHoldDuration",
        "participantId",
        "participantLongestHoldDuration",
        "participantName",
        "participantOfferAction",
        "participantOfferActionTime",
        "participantOfferDuration",
        "participantOfferTime",
        "participantProcessingDuration",
        "participantType",
        "participantWrapUpDuration",
        "participantWrapUpEndTime",
        "queueId",
        "queueName",
        "queueTime",
        "queueWaitDuration",
        "recordId",
        "time",
        "transactionId",
        "transferPhoneCode",
        "transferPhoneCodeId",
        "transferPhoneCodeList",
        "transferPhoneCodeListId",
        "transferPhoneCodeText",
        "transferPhoneShortCode",
        "transferTarget",
        "transferTargetType",
        "transferType",
        "warmTransfersCompleted",
        "wrapUpCode",
        "wrapUpCodeId",
        "wrapUpCodeList",
        "wrapUpCodeListId",
        "wrapUpCodeText",
        "wrapUpShortCode"
    ],
    "searchQuery": {
        "fields": [
            "agentNotes",
            "blindTransferToAgent",
            "blindTransferToQueue",
            "campaignId",
            "campaignName",
            "caseFollowUp",
            "caseNumber",
            "channelId",
            "coldTransfers",
            "conferencesEstablished",
            "consultationsEstablished",
            "contactedParty",
            "contactedPartyType",
            "creationTime",
            "customerName",
            "destination",
            "destinationType",
            "direction",
            "dispositionAction",
            "externalTransactionData",
            "finishedTime",
            "interactionId",
            "interactionLabels",
            "interactionType",
            "ivrTreatmentDuration",
            "mediaType",
            "originalInteractionId",
            "originalTransactionId",
            "origination",
            "outboundPhoneCode",
            "outboundPhoneCodeId",
            "outboundPhoneCodeList",
            "outboundPhoneCodeListId",
            "outboundPhoneCodeText",
            "outboundPhoneShortCode",
            "participantAssignNumber",
            "participantBusyDuration",
            "participantHandlingDuration",
            "participantHandlingEndTime",
            "participantHold",
            "participantHoldDuration",
            "participantId",
            "participantLongestHoldDuration",
            "participantName",
            "participantOfferAction",
            "participantOfferActionTime",
            "participantOfferDuration",
            "participantOfferTime",
            "participantProcessingDuration",
            "participantType",
            "participantWrapUpDuration",
            "participantWrapUpEndTime",
            "queueId",
            "queueName",
            "queueTime",
            "queueWaitDuration",
            "recordId",
            "time",
            "transactionId",
            "transferPhoneCode",
            "transferPhoneCodeId",
            "transferPhoneCodeList",
            "transferPhoneCodeListId",
            "transferPhoneCodeText",
            "transferPhoneShortCode",
            "transferTarget",
            "transferTargetType",
            "transferType",
            "warmTransfersCompleted",
            "wrapUpCode",
            "wrapUpCodeId",
            "wrapUpCodeList",
            "wrapUpCodeListId",
            "wrapUpCodeText",
            "wrapUpShortCode"
        ],
        "operators": [
            "=",
            "!=",
            ">",
            ">=",
            "<=",
            "<",
            "contains",
            "not-in",
            "in",
            "is-empty",
            "is-not-empty"
        ]
    }
}

```

## 3.1. Interaction Details Report Metrics Glossary

This glossary provides comprehensive definitions for all metrics available in the `detailed-reports-interaction-details` report type. Use this reference when selecting metrics for your reports and understanding the data returned.

<details>
<summary>Click to expand Metrics Glossary</summary>

**Version** indicates minimum CC Historical Analytics API version where metric became available.

| Field                            | Version | Description | Allowed Filter Operators                     | Predefined Filter Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|----------------------------------|---------|-------------|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agentNotes`                     | v3+ | Free-text notes added by the agent on the interaction for reference and quality purposes. These notes can be used for documentation, follow-up actions, or quality assurance. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `blindTransferToAgent`           | v3+ | **Deprecated.** This column is deprecated and will be removed in a future release. Use participant-level `coldTransfers` on rows where `transferTargetType` is Agent instead. At interaction level the two do not line up: `coldTransfers` totals every cold transfer, and `transferTargetType` lists every target, warm transfers included. The API keeps serving it for the foreseeable future; later it stops being populated for new data, and eventually it is removed.<br><br>Total blind transfers initiated and received by an agent outside queues | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `blindTransferToQueue`           | v3+ | **Deprecated.** This column is deprecated and will be removed in a future release. Use participant-level `coldTransfers` on rows where `transferTargetType` is Queue instead. At interaction level the two do not line up: `coldTransfers` totals every cold transfer, and `transferTargetType` lists every target, warm transfers included. The API keeps serving it for the foreseeable future; later it stops being populated for new data, and eventually it is removed.<br><br>Total blind transfers to queues initiated by an agent, or, from CCA 2.16, by a supervisor who transferred a parked interaction to a queue | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `campaignId`                     | v3+ | Unique identifier of the outbound campaign associated with this interaction. This field is populated when the interaction originates from an outbound campaign. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `campaignName`                   | v3+ | Human-readable name of the outbound campaign associated with this interaction. This field is populated when the interaction originates from an outbound campaign. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `caseFollowUp`                   | v3+ | The CRM case follow-up associated with the interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `caseNumber`                     | v3+ | The CRM case associated with the interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `channelId`                      | v3+ | The channel through which an incoming interaction was directed. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `channelName`                    | v7+ | A unique name for the channel that allows you to easily identify the location of an interaction. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `chatType`                       | v6+ | The specific digital channel platform used for chat-based interactions. Possible values:<br>• **ChatApi**: Standard 8x8 Chat API integration<br>• **RCS**: Rich Communication Services messaging<br>• **SMS**: Short Message Service text messaging<br>• **Facebook**: Facebook Messenger<br>• **Twitter**: Twitter Direct Messages<br>• **WebChat**: Browser-based web chat<br>• **Viber**: Viber messaging platform<br>• **WhatsApp**: WhatsApp messaging platform | in, not-in, is-empty, is-not-empty | chatApi, webChat, facebook, twitter, rcs, sms, whatsApp, viber                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `coldTransfers`                  | v8+ | Number of cold transfers initiated by the participant; the cold counterpart of `warmTransfersCompleted`. Present only on the participant row of whoever initiated the transfer: the agent, or, from CCA 2.16, the Supervisor row when a supervisor transferred a parked interaction to a queue (0 on other participant rows). At interaction level, this is the total across all participants. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `conferencesEstablished`         | v3+ | Total number of conferences established by the agent | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `consultationsEstablished`       | v3+ | Times a consultation call the agent placed while handling or wrapping up a customer interaction was answered by another agent. From CCA 2.16 a consultation counts only if the agent placed it while handling or wrapping up a customer interaction: not while their only other interaction was an internal call, an internal chat or a verification call, nor while the customer interaction was being offered to them, monitored or parked; and it is not counted if the customer interaction had already finished when the callee answered. Consultations with more than two agents taking part, which were not counted before, now count. Answered consultations to an external phone number are not counted. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `contactedParty`                 | v8+ | The party the agent — or the platform, for post-call survey callbacks and verification calls — dialled: the destination of an outbound call, outbound SMS or outbound email, and of an internal or consultation call. Its form follows `contactedPartyType`: the dialled phone number (equal to `customerPhone` on an outbound call or SMS that was not placed as a consultation, where the dialled party is the customer; empty `customerPhone` on a consultation to an external number), the destination email address, or the called agent's name. Empty on inbound interactions, inbound chats, agent-initiated web chats and customer-requested callbacks, and on an internal or consultation call that never reached the called agent (the agent was on break or logged out, or the caller hung up first): `contactedPartyType` is then empty too. From CCA 2.16. An agent, queue or channel that has been renamed since the interaction is shown as `Current Name (Old Name)`, as in `queueName` and the other name columns; phone numbers, email addresses and 8x8 Telephony destinations are shown as recorded. The `in` and `not-in` filters match the name recorded with the interaction, not the current name; `contains` matches the recorded or the current name. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `contactedPartyType`             | v8+ | The kind of party the agent dialled; the same vocabulary as `transferTargetType`. Possible values:<br>• **External**: An external phone number or email address (outbound calls, campaigns, callbacks, post-call survey callbacks, verification calls, consultation calls to an external number, outbound emails, outbound SMS)<br>• **Agent**: Another agent (internal calls, and consultation calls placed to an agent)<br>• **Queue**: A queue<br>• **Telephony**: An 8x8 Telephony destination: a Unified Communications extension or number<br>• **Channel**: A contact center channel<br>From CCA 2.16 only `External` and `Agent` are produced; queue, 8x8 Telephony and channel contacted parties await a platform improvement that identifies the dialled party on agent-initiated calls. | in, not-in, is-empty, is-not-empty | agent, queue, external, telephony, channel |
| `creationTime`                   | v3+ | Timestamp when the interaction was created | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `customerEmail`                  | v8+ | Email address of the customer involved in the interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `customerJourneyDuration`        | v3+ | Time duration a customer spent on an interaction including script time, queue time, handling time, hold time, and post-call survey time (when applicable) | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `customerLineTerminationReason`  | v8+ | The termination reason telephony reported for the customer's line. When the agent's line fails, the platform usually clears the customer's line with the same reason, so most agent-side drops show here too. Best effort, phone only. **Normal Clearing** is also reported when the platform cleared the customer's line in an orderly way, such as a cancel, a transfer or a dialler deadline. **Platform Failure** is reported when the media server crashed or shut down during the call, **Media Timeout** when no audio was received for too long, **Maximum Duration Reached** when the call reached its maximum duration, **Dialler Abandon** when the customer answered a dialler call but no agent was connected, and **Answer Machine Detected** when the dialler detected an answering machine on a Progressive or Predictive campaign call and ended the call. **Unknown** is reported for any other cause that is not one of the listed values. `null` for other media, for a call still in progress, for calls that ended before CCA 2.16, and when telephony gave no cause. | in, not-in, contains, is-empty, is-not-empty | Normal Clearing, Call Rejected, No Answer, User Busy, Unallocated Number, Invalid Number Format, No User Responding, Normal Unspecified, Number Changed, No Route to Destination, Destination Out of Order, Temporary Failure, Recovery on Timer Expiry, Incompatible Destination, Mandatory Information Element Missing, Exchange Routing Error, Interworking, Network Out of Order, No Circuit Available, Service Not Implemented, Subscriber Absent, Switching Equipment Congestion, Requested Channel Unavailable, Outgoing Call Barred, Incoming Call Barred, Service Unavailable, Platform Failure, Media Timeout, Maximum Duration Reached, Dialler Abandon, Answer Machine Detected, Unknown |
| `customerName`                   | v3+ | The name of the customer, if available | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `customerPhone`                  | v8+ | Phone number of the customer involved in the interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `destination`                    | v3+ | Where a transfer or forward finally landed the interaction: the latest transfer or forward in the interaction that did not target an agent. Its form follows `destinationType`: the queue's name for a queue, a voicemail queue or a callback queue; `<extension> @ <pbx>` (for example `1024 @ cckrypton`) or the phone number for an 8x8 Telephony destination; the value as delivered (normally the phone number) for an external destination; the channel's name for a channel. A later transfer or forward replaces an earlier destination, with one exception: after a cold transfer to an 8x8 Telephony destination, an external number or a channel, the forward the platform reports for the answered leg does not replace it, because that leg names the same party. Empty when the interaction was never transferred or forwarded, or was transferred only to agents; a conference and a forward to an agent's individual voicemail do not set it.<br><br>**Meaning changed from CCA 2.16:** `destination` no longer shows an agent's name, the customer phone number or email address the agent or the platform dialled, or the other participant of an internal or consultation call. The dialled party of an outbound, internal or consultation interaction is reported in `contactedParty` (the number dialled for a customer-requested callback is in `customerPhone`), and the agents who took part are reported on the participant rows. Transfers to a queue and platform forwards to another queue, to a voicemail queue or to a callback queue, which left `destination` empty before, now populate it, and an 8x8 extension is shown as `<extension> @ <pbx>` instead of the bare extension number. Interactions recorded before CCA 2.16 keep their earlier `destination` value, so a report spanning the upgrade mixes both meanings, and filters on an agent name or a dialled number match only the older interactions. From CCA 2.16, a queue, voicemail queue, callback queue or channel that has been renamed since the interaction is shown as `Current Name (Old Name)`, as in `queueName` and the other name columns; 8x8 Telephony and external destinations, and the destinations of interactions recorded before CCA 2.16, are shown as recorded. The `in` and `not-in` filters match the name recorded with the interaction, not the current name; `contains` matches the recorded or the current name. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `destinationQueueId`             | v8+ | The unique ID of the last queue an interaction was routed to, even if the interaction didn't wait in that queue. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `destinationQueueName`           | v8+ | The name of the last queue an interaction was routed to, even if the interaction didn't wait there. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `destinationType`                | v8+ | The kind of place a transfer or forward finally landed the interaction: the kind of the party `destination` names. Possible values:<br>• **Queue**: A queue, reached by a blind transfer to a queue or by the platform forwarding the interaction from one queue to another<br>• **VoicemailQueue**: A voicemail queue, reached by a platform forward to voicemail<br>• **CallbackQueue**: A callback queue, reached by a platform forward to callback<br>• **Telephony**: An 8x8 Telephony destination: an 8x8 extension, shown as `<extension> @ <pbx>`, or an 8x8 phone number reached by a cold transfer<br>• **External**: An external phone number, including a forward to an external IVR. An 8x8 phone number reached by a forward or a warm transfer also reports `External`, because the platform does not distinguish it from an external number, and so does a channel reached by its phone number until CCA can identify channel numbers<br>• **Channel**: A contact center channel<br>There is deliberately no `Agent` value: a transfer to an agent never sets a destination. A queue kind can come with an empty `destination` when the queue is not known to the tenant. Empty when no transfer or forward set a destination, and on interactions recorded before CCA 2.16. From CCA 2.16. | in, not-in, is-empty, is-not-empty | queue, voicemailQueue, callbackQueue, telephony, external, channel |
| `direction`                      | v3+ | Indicates whether the interaction was initiated by the customer or by the agent, or is an internal, consultation or verification call. Possible values:<br>• **InboundDir**: Customer-initiated interaction, including a voicemail a customer left (from CCA 2.16)<br>• **OutboundDir**: Agent-initiated interaction, other than an internal, consultation or verification call (from CCA 2.16 those report `InternalDir`)<br>• **InternalDir** (from CCA 2.16): Internal or consultation call, including a consultation call to an external party, and a verification call the platform places to the agent's own endpoint (`OutboundDir` is reserved for customer-facing outbound calls). Before CCA 2.16 internal, consultation and verification calls and voicemails had no direction. Filters using `is-empty` on `direction` therefore stop matching them from CCA 2.16: use `in` with `internal` for internal, consultation and verification calls, and for voicemails `in` with `inbound` together with `mediaType` `in` `voiceMail`, since `inbound` also matches every inbound call, chat and email. A date range that spans the upgrade needs both conditions, `is-empty` for the interactions reported before CCA 2.16 and `in` for those reported from CCA 2.16 on.<br><br>For phone calls, this indicates the call direction. For chats, this reflects who started the conversation. For emails, this shows whether it was an incoming customer email or an outgoing agent email. | in, not-in, is-empty, is-not-empty | inbound, outbound, internal |
| `dispositionAction`              | v3+ | Automated action assigned to the interaction that determines how subsequent contact attempts are handled in campaigns. Possible values:<br>• **NoCode**: No automated action applies<br>• **TryAgain**: Automatically retry contact per campaign settings<br>• **ScheduleCallback**: Schedule callback with agent<br>• **DoNotCall**: Mark record as non-contactable | in, not-in, is-empty, is-not-empty | noCode, tryAgain, scheduleCallback, doNotCall                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `externalTransactionData`        | v3+ | Custom data passed from external systems or CRM integrations associated with the interaction. This field contains integration-specific information that can be used for reporting and analysis. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `facebookId`                     | v7+ | Unique Facebook identifier associated with a customer interaction, if available | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `finishedTime`                   | v3+ | Timestamp when the interaction was finished | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `interactionDuration`            | v3+ | Total time spent in script, queue, and handling. Does not include wrap-up time. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `interactionId`                  | v3+ | Contact Center's internal interaction ID | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `interactionLabels`              | v3+ | A list of labels that represent important events that took place in the interaction; see below for possible values:<br>• **Queued**: Interaction placed into a queue awaiting an available agent<br>• **Dequeued**: Previously queued interaction was removed from the queue<br>• **Abandoned**: Customer ended the interaction while waiting in queue before reaching an agent<br>• **TransferredToAgent**: An agent transferred the interaction to another agent, cold or warm (from CCA 2.16). On interactions reported before CCA 2.16 it marked routing to an agent: the script's direct agent transfer, an assignment after leaving a queue, or the called agent of an internal or consultation call<br>• **Rejected**: Agent declined the interaction when it was offered<br>• **OfferingTimeout**: Agent did not respond to the interaction offer within the timeout period<br>• **Handled**: Agent accepted and processed the interaction<br>• **TransferredToQueue**: Interaction was transferred to another queue by the agent<br>• **Deleted**: Interaction was removed from the system<br>• **ForwardedToQueue**: Script forwarded the interaction to a queue<br>• **ForwardedToVoicemail**: Script directed the interaction to a voicemail system<br>• **ForwardedToCallback**: Interaction was scheduled for a callback<br>• **EndedInIvr**: Customer disconnected while in the IVR before reaching queue, agent, or voicemail<br>• **ConsultationEstablished**: A consultation call the agent placed while handling or wrapping up this interaction was answered by another agent<br>• **UnknownOutcome**: System could not determine the final outcome of the interaction<br>• **Canceled**: Scheduled callback expired without agent availability or was cancelled<br>• **ForwardedToExternalNumber**: Interaction was routed to an external phone number<br>• **OutboundSmsSent**: Outbound SMS or RCS message was successfully sent<br>• **VideoSmsSent**: Video SMS or RCS message was successfully sent<br>• **RepliedToEmail**: Agent sent a response to the customer's email<br>• **PostCallSurveyCallback**: Post-call survey was scheduled as a callback interaction<br>• **PostCallSurveyStayOnCall**: Customer remained on the call to complete the post-call survey<br>• **ForwardedToExternalIvr**: Interaction was routed to an external IVR system<br>• **ForwardedToAgentIndividualVoicemail**: Interaction was directed to a specific agent's personal voicemail<br>• **BlindTransfer**: A cold (blind) transfer to an agent, on interactions reported before CCA 2.16; such a transfer is reported as TransferredToAgent since. `blindTransfer` stays accepted as a filter value<br>• **TransferToAnotherNumber**: The interaction was transferred, cold or warm, to a party outside the contact center: a phone number, an 8x8 Telephony destination or a channel. Before CCA 2.16 only a warm transfer of an inbound or internal call reported it; a cold transfer to a party outside the contact center had no label<br>• **DirectAgentAccess**: The script routed the interaction straight to an agent with its direct agent transfer, by Direct Agent Access (the caller dialled the agent's number in an IVR menu). Internal and consultation calls report neither DirectAgentAccess nor DirectAgentRouting<br>• **DirectAgentRouting**: The script routed the interaction straight to an agent with its direct agent transfer, by Direct Agent Routing (the Set Agent / Transfer to Agent script objects). Internal and consultation calls report neither DirectAgentAccess nor DirectAgentRouting<br>• **ConferenceEstablished**: Multi-party conference call was created<br>• **Reassigned**: A supervisor reassigned a parked interaction to another agent<br>• **Parked**: An agent parked the interaction (an email set aside to be picked up again later)<br>• **EmailForwarded**: An agent forwarded the email<br>• **ForwardedToNumberFromQueue**: The queue forwarded the call to an external phone number| in, not-in, is-empty, is-not-empty | queued, dequeued, abandoned, transferredToAgent, rejected, offeringTimeout, handled, transferredToQueue, deleted, forwardedToQueue, forwardedToVoicemail, forwardedToCallback, endedInIvr, consultationEstablished, unknownOutcome, canceled, forwardedToExternalNumber, outboundSmsSent, videoSmsSent, repliedToEmail, postCallSurveyCallback, postCallSurveyStayOnCall, forwardedToExternalIvr, forwardedToAgentIndividualVoicemail, blindTransfer, transferToAnotherNumber, directAgentAccess, directAgentRouting, conferenceEstablished, reassigned, parked, emailForwarded, forwardedToNumberFromQueue |
| `interactionType`                | v3+ | Categorizes how the interaction came about. From CCA 2.16 every interaction has a type. Interactions reported before CCA 2.16 have an empty `interactionType` when they are inbound calls, chats, emails or voicemails, outbound chats or outbound emails, so a filter with `is-empty` matches only interactions reported before CCA 2.16. From CCA 2.16 these interactions report `Standard`, and so do the plain outbound calls that reported `OutboundCall` before: `in` `standard` matches outbound chats, outbound emails and outbound calls as well, so a report that kept to inbound interactions with `is-empty` combines `in` `standard` with `direction` `in` `inbound`. A date range that spans the upgrade needs both conditions, `is-empty` for the interactions reported before CCA 2.16 and `in` `standard` with `direction` for those reported from CCA 2.16 on. Possible values:<br>• **Standard**: An interaction that is none of the special cases below — an inbound call, chat, email or voicemail, an outbound chat (SMS or agent-started web chat), an outbound email, or an outbound call the agent placed that is not a campaign, consultation or internal call. From CCA 2.16.<br>• **OutboundCall** (deprecated): Outbound call made by agent manually, as opposed to other options (campaign, callback). Occurs only on interactions reported before CCA 2.16; from CCA 2.16 such a call reports Standard. Still accepted as a filter value, so older outbound calls can be found.<br>• **Callback**: Inbound call selected for callback<br>• **VerificationCall**: Verification call (reports `direction` = `InternalDir` from CCA 2.16)<br>• **InternalCall**: Call to a party that is not truly external — another agent, a queue, an 8x8 Telephony destination or a channel — that the agent did not place while handling or wrapping up a customer interaction (reports `direction` = `InternalDir` from CCA 2.16). From CCA 2.16 a consultation attempt the callee never answered is no longer an InternalCall but a ConsultationCall. An agent-placed call to a queue, an 8x8 Telephony destination or a channel reports Standard from CCA 2.16 (OutboundCall before) until the platform identifies the dialled party on agent-initiated calls (see `contactedPartyType`).<br>• **ConsultationCall**: Call an agent placed while handling or wrapping up a customer interaction — a call, chat, email or voicemail with a customer — whatever party was dialled, an external number included; it is a consultation whether or not it was answered (reports `direction` = `InternalDir` from CCA 2.16). Before CCA 2.16 this value required the callee to answer, exactly two agents taking part, and accepted any concurrent interaction, including other internal calls; from CCA 2.16 calls placed mid-handling to an external number move here from OutboundCall, and consultations placed while the agent had no customer interaction in handling or wrap-up (only an internal call, an internal chat or a verification call besides, or a customer interaction being offered to them, monitored or parked) move to InternalCall.<br>• **Campaign**: Campaign call<br>• **PostCallSurveyCallback**: Callback for post-call survey | in, not-in, is-empty, is-not-empty | standard, outboundCall, callback, verificationCall, internalCall, consultationCall, campaign, postCallSurveyCallback                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `interactionUrl`                 | v8+ | The full address of the interaction's Interaction Details page in 8x8 Analytics for Contact Center, on the host of the tenant's region: `https://<host>/t/<tenant ID>/interaction/<interaction ID>`, for example `https://analytics.8x8.com/t/acme01/interaction/int-19c0d1`. Filled on every interaction row, an interaction still in progress included; empty on participant rows. In the XLSX export the address is a clickable link. Cannot be used in a `searchQuery`. From CCA 2.16. | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `ivrTreatmentDuration`           | v3+ | Total time caller spent in IVR, excluding queue time | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `journeyId`                      | v8+ | A unique ID that groups all segments of an interaction across transfers, representing the full customer journey. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `mediaType`                      | v3+ | The communication channel type for the interaction. Possible values: Phone, Chat, Email, VoiceMail | in, not-in, is-empty, is-not-empty | phone, chat, email, voiceMail                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `originalInteractionId`          | v3+ | The interaction ID of the parent interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `originalTransactionId`          | v3+ | The transaction ID of the parent interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `origination`                    | v3+ | The point where the interaction originated from | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outboundPhoneCode`              | v3+ | The Menu Name of the outbound phone code item chosen by the agent (optional, outbound only) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outboundPhoneCodeId`            | v3+ | The ID of the outbound phone code item (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outboundPhoneCodeList`          | v3+ | The code list the code is part of (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outboundPhoneCodeListId`        | v3+ | The ID of the outbound phone code list the code is part of (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outboundPhoneCodeText`          | v3+ | The Report Text of the outbound phone code item (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outboundPhoneShortCode`         | v3+ | The Short Code of the outbound phone code item (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `outcome`                        | v3+ | The final outcome label of the interaction, indicating how it concluded. This represents the terminal state of the interaction from the system's perspective. Possible values are the same as those defined in the interactionLabels field above. From CCA 2.16, TransferredToAgent is never an Outcome: after a transfer to an agent, the Outcome is the receiving agent's handling (Handled, Rejected, OfferingTimeout, …). From CCA 2.16, a cold transfer to a party outside the contact center ends on TransferToAnotherNumber. | in, not-in, is-empty, is-not-empty | queued, dequeued, abandoned, transferredToAgent, rejected, offeringTimeout, handled, transferredToQueue, deleted, forwardedToQueue, forwardedToVoicemail, forwardedToCallback, endedInIvr, consultationEstablished, unknownOutcome, canceled, forwardedToExternalNumber, outboundSmsSent, videoSmsSent, repliedToEmail, postCallSurveyCallback, postCallSurveyStayOnCall, forwardedToExternalIvr, forwardedToAgentIndividualVoicemail, blindTransfer, transferToAnotherNumber, directAgentAccess, directAgentRouting, conferenceEstablished, reassigned, parked, emailForwarded, forwardedToNumberFromQueue |
| `participantAssignNumber`        | v3+ | An ordinal number for each agent assignment (first agent gets 1, second agent gets 2, and so on) | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantAssignReason`        | v8+ | Reason the interaction was assigned to this participant. Possible values:<br>• **Initiated**: Agent initiated an internal call or an outbound call<br>• **Offered**: Standard queue assignment, direct agent call, callback, or campaign<br>• **Parked**: On interactions reported before CCA 2.14 only, the participant row of a park operation by this agent; not a filter value<br>• **Unparked**: Agent received a previously parked interaction back<br>• **ConferenceJoined**: Agent joined a conference call<br>• **TransferReceived**: Agent received a blind or warm transfer<br>• **SupervisorAction**: The participant row for a supervisor action; the specific action is in the `supervisorAction` field<br>• **Reassigned**: The agent received a parked interaction that a supervisor reassigned to them | in, not-in, is-empty, is-not-empty | initiated, offered, unparked, conferenceJoined, transferReceived, supervisorAction, reassigned                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `participantAssignTime`          | v8+ | Timestamp when the participant row was assigned to the participant. Similar to `participantOfferTime` but reflects the assignment moment, which differs for parked / unparked / transferred interactions | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantBusyDuration`        | v3+ | Combined time agents spent in Offering, Handling, and Wrap-up states | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantComments`            | v8+ | Agent notes captured during park or wrap-up operations. Returned as a JSON array of `{timestamp, participantId, participantName, comment}` objects in the JSON API response, and as a JSON-encoded string in CSV/XLSX exports | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantFocus`               | v8+ | Number of times an interaction was placed in focus state for a participant (agent). Tracks how many focus/unfocus transitions occurred during an interaction. Focus time represents the duration when agents are actively viewing and engaging with a chat or email interaction, as opposed to performing other tasks such as consulting knowledge bases or documentation. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantFocusDuration`       | v8+ | Total cumulative duration that a participant (agent) spent with the interaction in focus state. Focus time measures when agents are actively viewing and working on a chat or email interaction window, versus time spent on other activities like researching information or accessing external resources. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantGroupId`             | v3+ | The unique identifier of the specific group to which an agent belongs | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantGroupName`           | v3+ | The name of the specific group to which an agent belongs | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantHandlingDuration`    | v3+ | Time between Offer Action Time and Handling End Time, calculated individually per participant | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantHandlingEndTime`     | v3+ | Timestamp for when the 'handling' phase of the interaction finished | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantHandlingOutcome`     | v8+ | How the participant's handling of the interaction concluded. Possible values:<br>• **WrapUp**: Handling ended and was followed by wrap-up<br>• **Finished**: Handling ended without wrap-up<br>• **Parked**: Handling ended because the interaction was parked<br>• **RepliedAndParked**: The agent replied to the email and parked it<br>• **Replied**: The agent replied to the email and ended their handling without parking it<br>• **Forwarded**: The agent forwarded the email and ended their handling<br>• **Transferred**: The agent ended their handling by transferring the interaction, cold or warm<br>• **UnknownOutcome**: Outcome could not be determined | in, not-in, is-empty, is-not-empty | wrapUp, finished, parked, repliedAndParked, replied, forwarded, transferred, unknownOutcome                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `participantHold`                | v3+ | Counter of times the agent placed a call on hold | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantHoldDuration`        | v3+ | The total duration of time the call was put on hold | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantId`                  | v3+ | If the participant is an agent, then the agent ID; empty for external numbers | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantLongestHoldDuration` | v3+ | The longest continuous duration for which the call was put on hold | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantLongestFocusDuration` | v8+ | Longest single continuous focus period for a participant (agent) on a specific interaction. Represents the maximum uninterrupted duration when an agent remained actively engaged with the interaction window without switching away to other tasks. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantLongestMuteDuration` | v3+ | The longest continuous mute period by any agent during the interaction. This identifies the maximum single mute duration. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantMute`                | v3+ | Count of times agents muted their audio during the interaction. This metric tracks how many times the mute function was activated. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantMuteDuration`        | v3+ | Total cumulative time agents spent on mute during the interaction. This represents the sum of all mute periods. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantName`                | v3+ | An agent name to whom the interaction was assigned, or a customer's display name. From CCA 2.16, the destination participant that a cold transfer adds (see `participantType`) is named here too: `<extension> @ <pbx>` or the phone number for a `Telephony` destination, and the channel name — empty when the channel is not known to the tenant's configuration — for a `Channel` destination. From CCA 2.16, the participant a warm transfer or a conference adds is named the same way as a warm transfer's `transferTarget`: `<extension> @ <pbx>` for an 8x8 extension delivered with its pbx, otherwise the number as delivered (a bare extension included), or the display name when the participant has no number. Interactions recorded before CCA 2.16 keep their earlier name. Agent names, and from CCA 2.16 channel names, are shown as `Current Name (Old Name)` when the agent or channel has been renamed since the interaction, as in `queueName` and the other name columns; customers' display names, 8x8 Telephony destinations and phone numbers are shown as recorded. The `in` and `not-in` filters match the name recorded with the interaction, not the current name; `contains` matches the recorded name or the current name of an agent or, from CCA 2.16, a channel. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantOfferAction`         | v3+ | Action taken in response to an interaction offer. Multiple offer actions can occur if interaction is offered multiple times. Possible values:<br>• **Accepted**: Agent accepted the offer<br>• **Rejected**: Agent explicitly rejected the offer<br>• **OfferTimeout**: Agent did not respond within timeout period<br>• **Abandoned**: Customer hung up during offer while interaction was queued<br>• **CustomerHangUp**: Customer hung up during offer while interaction was not queued<br>• **UnknownOutcome**: The interaction dropped while it was still being offered to the agent | in, not-in, is-empty, is-not-empty | accepted, rejected, offerTimeout, abandoned, customerHangUp, unknownOutcome                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `participantOfferActionTime`     | v3+ | Timestamp for when the participant took the action | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantOfferDuration`       | v3+ | Duration between agent offer time and agent action time | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantOfferTime`           | v3+ | Timestamp for when the interaction was offered to the participant | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantParkDuration`        | v8+ | Time the interaction was parked on this participant's row, including a park that began when a supervisor reassigned the parked interaction to this agent (the row with `participantAssignReason` = Reassigned). At interaction level, this is the total across all participants. Parked duration is NOT included in `participantHandlingDuration` | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantPark`              | v8+ | Number of times the interaction was parked on this participant's row. Each unpark starts a new participant row, so a row counts at most 1 park; repeated park / unpark cycles show as several rows. When a supervisor reassigns a parked interaction to another agent, the interaction stays parked and moves to that agent, so the receiving agent's Reassigned row (`participantAssignReason` = Reassigned) counts 1 park even though that agent did not park it. At interaction level, this is the total across all participants, so each reassign adds 1 | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantProcessingDuration`  | v3+ | Combined time spent by agents in Handling and Wrap-up states | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantType`                | v3+ | The type of participant in the interaction. A cold transfer to an 8x8 Telephony destination or to a channel adds that destination as a participant, which stays on the interaction until the interaction ends. Possible values:<br>• **Agent**: An agent the interaction was offered to or assigned to<br>• **ExternalNumber**: An external phone number that took part in the interaction<br>• **Supervisor**: A supervisor who acted on a parked interaction<br>• **Telephony** (from CCA 2.16): The 8x8 Telephony destination of a cold transfer: a Unified Communications (UC) extension, shown as `<extension> @ <pbx>` (for example `1024 @ cckrypton`, falling back to the destination as delivered when the pbx is not known), or a UC phone number. A UC extension that a warm transfer or a conference adds as a participant also reports `Telephony`, shown as `<extension> @ <pbx>` and matching a warm transfer's `transferTargetType`, when the platform delivers the extension with its pbx; an extension delivered without its pbx, and a UC phone number reached by a warm transfer or a conference, report `ExternalNumber`<br>• **Channel** (from CCA 2.16): The contact center channel of a cold transfer, shown by its channel name (empty when the channel is not known to the tenant's configuration) | in, not-in, is-empty, is-not-empty | agent, externalNumber, supervisor, telephony, channel                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `participantWrapUpDuration`      | v3+ | Duration between the start-post-processing and end-post-processing times | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `participantWrapUpEndTime`       | v3+ | Timestamp for when the agent finished wrap-up | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `pcsAvgNormalizedScore`          | v8+ | Average normalized post-call survey score (0–100, no decimals). `null` when the survey has no scorable answers, and also `null` when the interaction has no post-call survey — the two cases are distinguished by whether `pcsSurveyId` is `null`. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `pcsQuestionNormalizedScores`    | v8+ | Normalized post-call survey score (0–100, no decimals) of each scored question, as a JSON array of `{questionId, normalizedScore, questionTitle}` objects; skipped, invalid and voice comment answers have no item. From CCA 2.16: `null` when `pcsAvgNormalizedScore` is `null`, never an empty array; interactions surveyed before CCA 2.16 return `null` even when `pcsAvgNormalizedScore` is set. See the note on `pcsQuestionNormalizedScores` below. | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `pcsSurveyId`                    | v8+ | The post-call survey ID associated with the interaction. `null` when the interaction has no post-call survey. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `pcsSurveyName`                  | v8+ | The name of the post-call survey associated with the interaction, resolved from the survey ID. `null` when the interaction has no post-call survey. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `pcsVoiceMessageCount`           | v8+ | Number of voice-recording responses in the post-call survey. `0` when the interaction has a post-call survey with no voice responses; `null` when the interaction has no post-call survey. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `queueId`                        | v3+ | A unique identifier for the queue. This is an optional column. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `queueName`                      | v3+ | The name of the queue through which the interaction was directed. This is an optional column. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `queueTime`                      | v3+ | The exact timestamp when the interaction entered the queue. This marks the moment when the interaction became available for agent assignment. | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `queueWaitDuration`              | v3+ | Time spent waiting in queue between queued and first accepted events | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `recordId`                       | v3+ | Identifier for the record associated with a campaign. This field is populated when the interaction originates from an outbound campaign. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `recordingFileNames`             | v3+ | List of all recording file names associated with this interaction. Multiple recordings are comma-separated. This field helps locate and access recorded media for quality assurance and compliance. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `scheduleHours`                  | v3+ | Indicates whether the interaction occurred during scheduled business hours or outside hours. Possible values:<br>• **Open**: Interaction occurred during scheduled business hours<br>• **Closed**: Interaction occurred outside scheduled business hours | in, not-in, is-empty, is-not-empty | open, closed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `state`                          | v3+ | Current processing state of the interaction within the system workflow. This indicates where the interaction is in its lifecycle. Possible values:<br>• **InScript**: Interaction is being processed through a Script<br>• **WaitingInQueue**: Interaction is queued waiting for an available agent<br>• **Handling**: Interaction is actively being handled by an agent<br>• **Finished**: Interaction has been completed<br>• **TransferredToExternalNumber**: Interaction was transferred to another phone number<br>• **InWrapUp**: Agent is completing post-interaction wrap-up activities<br>• **WaitingForInitiator**: Interaction is waiting for the initiating party to respond<br>• **DelayedCallback**: Interaction is scheduled for a future callback<br>• **Parked**: Interaction is parked, set aside by an agent to be resumed later | in, not-in, is-empty, is-not-empty | inScript, waitingInQueue, waitingForInitiator, delayedCallback, handling, transferredToExternalNumber, inWrapUp, finished, parked                                                                                                                                                                                                                                                                                                                                                                                                           |
| `subject`                        | v8+ | The subject of the first email in an email interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `supervisorAction`               | v8+ | The action a supervisor performed on a parked interaction. Present only on the Supervisor participant row (`participantType` = Supervisor). Possible values:<br>• **Transfer**: The supervisor transferred the parked interaction to a queue. From CCA 2.16, the transfer's `blindTransferToQueue`, `coldTransfers`, `transferTarget`, `transferTargetType` and `transferType` are on this Supervisor row, not on the row of the agent who had the interaction parked<br>• **Reassign**: The supervisor reassigned the parked interaction to another agent | in, not-in, is-empty, is-not-empty | transfer, reassign |
| `terminatedBy`                   | v3+ | Indicates which party initiated the termination of the interaction. Possible values:<br>• **Agent**: The agent ended the interaction<br>• **Customer**: The customer ended the interaction<br>• **System**: The system automatically terminated the interaction | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `time`                           | v3+ | The date and time stamp of the creation of the interaction. | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `timeToAbandon`                  | v3+ | Duration between the interaction entering the queue and the customer abandoning before agent connection. This metric only applies to abandoned interactions and measures how long the customer waited in queue before disconnecting. | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transactionId`                  | v3+ | Also known as the "Token ID" or just "Transaction" in the old reports | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferPhoneCode`              | v8+ | The Menu Name of the outbound phone code item the agent chose on a transfer. On a cold transfer, that code is the one picked with the transfer; on a warm transfer, the one picked on the transfer's consultation call. Empty when no code was chosen, and for transfers to an agent or a queue, for consultations that end without a transfer or become a conference, and for transfers that 8x8 Engage agents make through Unified Communications. Present only on the participant row of the agent who initiated the transfer; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. From CCA 2.16. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferPhoneCodeId`            | v8+ | The ID of the outbound phone code item the agent chose on a transfer. On a cold transfer, that code is the one picked with the transfer; on a warm transfer, the one picked on the transfer's consultation call. Empty when no code was chosen, and for transfers to an agent or a queue, for consultations that end without a transfer or become a conference, and for transfers that 8x8 Engage agents make through Unified Communications. Present only on the participant row of the agent who initiated the transfer; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. From CCA 2.16. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferPhoneCodeList`          | v8+ | The name of the outbound phone code list containing the code the agent chose on a transfer. On a cold transfer, that code is the one picked with the transfer; on a warm transfer, the one picked on the transfer's consultation call. Empty when no code was chosen, and for transfers to an agent or a queue, for consultations that end without a transfer or become a conference, and for transfers that 8x8 Engage agents make through Unified Communications. Present only on the participant row of the agent who initiated the transfer; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. From CCA 2.16. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferPhoneCodeListId`        | v8+ | The ID of the outbound phone code list containing the code the agent chose on a transfer. On a cold transfer, that code is the one picked with the transfer; on a warm transfer, the one picked on the transfer's consultation call. Empty when no code was chosen, and for transfers to an agent or a queue, for consultations that end without a transfer or become a conference, and for transfers that 8x8 Engage agents make through Unified Communications. Present only on the participant row of the agent who initiated the transfer; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. From CCA 2.16. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferPhoneCodeText`          | v8+ | The Report Text of the outbound phone code item the agent chose on a transfer. On a cold transfer, that code is the one picked with the transfer; on a warm transfer, the one picked on the transfer's consultation call. Empty when no code was chosen or the item has no Report Text, and for transfers to an agent or a queue, for consultations that end without a transfer or become a conference, and for transfers that 8x8 Engage agents make through Unified Communications. Present only on the participant row of the agent who initiated the transfer; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. An item without a Report Text keeps an empty entry in that list, so each position lines up with `transferPhoneCodeId`. From CCA 2.16. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferPhoneShortCode`         | v8+ | The Short Code of the outbound phone code item the agent chose on a transfer. On a cold transfer, that code is the one picked with the transfer; on a warm transfer, the one picked on the transfer's consultation call. Empty when no code was chosen or the item has no Short Code, and for transfers to an agent or a queue, for consultations that end without a transfer or become a conference, and for transfers that 8x8 Engage agents make through Unified Communications. Present only on the participant row of the agent who initiated the transfer; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. An item without a Short Code keeps an empty entry in that list, so each position lines up with `transferPhoneCodeId`. From CCA 2.16. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transfers`                      | v3+ | **Deprecated.** This column is deprecated and will be removed in a future release. Use the participant-level `transferTargetType`, `transferType` and `transferTarget` columns instead. The API keeps serving it for the foreseeable future; later it stops being populated for new data, and eventually it is removed.<br><br>List of transfer types performed during the interaction lifecycle. Multiple transfer types are comma-separated. Possible values:<br>• **BlindTransfer**: Call was transferred without agent consultation<br>• **TransferToAnotherNumber**: Call was transferred to an external phone number<br>• **TransferToAgent**: Call was transferred directly to another agent<br>• **TransferToQueue**: Call was transferred to another queue<br>A cold transfer is represented in this list only when its destination is an agent or a queue. For every other destination — an external phone number, an 8x8 Telephony destination (a Unified Communications extension or number), or a channel — VCC does not yet raise a transfer label, so the transfer does not appear here. Use the participant-level `transferType` and `transferTargetType` columns to find those transfers. | in, not-in, is-empty, is-not-empty | blindTransfer, transferToAnotherNumber, transferToAgent, transferToQueue                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `transferTarget`                 | v8+ | The destination's name: the receiving agent's name, the queue's name, or the external phone number. For a warm or cold transfer to an 8x8 extension, the extension shown as `<extension> @ <pbx>` (for example `1024 @ cckrypton`); for a cold transfer to an 8x8 phone number, that number. For a cold transfer to a channel, the channel's name. Present only on the participant row of whoever initiated the transfer: the agent, or, from CCA 2.16, the Supervisor row when a supervisor transferred a parked interaction to a queue; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. From CCA 2.16, an agent, queue or channel that has been renamed since the interaction is shown as `Current Name (Old Name)`, as in `queueName` and the other name columns, on the participant row and in the interaction-level list alike; 8x8 Telephony and external destinations are shown as recorded. Interactions recorded before CCA 2.16 show the interaction-level list as recorded, and `contains` matches only their recorded names. The `in` and `not-in` filters match the name recorded with the interaction, not the current name; `contains` matches the recorded or the current name. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transferTargetType`             | v8+ | The kind of destination the participant transferred the interaction to. Present only on the participant row of whoever initiated the transfer: the agent, or, from CCA 2.16, the Supervisor row when a supervisor transferred a parked interaction to a queue; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. Possible values:<br>• **Agent**: Transferred to another agent<br>• **Queue**: Transferred to a queue<br>• **External**: Transferred to an external phone number. A warm transfer to an 8x8 phone number also reports `External`, because the platform does not distinguish it from an external number<br>• **Telephony**: Transferred to an 8x8 Telephony destination: an 8x8 extension, by a warm or a cold transfer, shown as `<extension> @ <pbx>`, or an 8x8 phone number, by a cold transfer<br>• **Channel**: Cold transferred to a contact center channel | in, not-in, is-empty, is-not-empty | agent, queue, external, telephony, channel |
| `transferType`                   | v8+ | Whether the transfer was cold or warm. Present only on the participant row of whoever initiated the transfer: the agent, or, from CCA 2.16, the Supervisor row when a supervisor transferred a parked interaction to a queue; empty on other participant rows. At interaction level, aggregates as a comma-separated list across participants, like `transfers`. Possible values:<br>• **Cold**: The agent left the interaction before the destination answered (a blind transfer). On the Supervisor row, from CCA 2.16: the supervisor transferred a parked interaction to a queue<br>• **Warm**: The agent consulted the destination before completing the transfer | in, not-in, is-empty, is-not-empty | cold, warm |
| `twitterId`                      | v7+ | Unique Twitter identifier associated with a customer interaction, if available | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `warmTransfersCompleted`         | v3+ | Total number of warm transfers done during an interaction | =, !=, >, >=, <, <=, is-empty, is-not-empty  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `wrapUpCode`                     | v3+ | The Menu Name of the wrap-up code list item that was used by the agent (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `wrapUpCodeId`                   | v3+ | The ID of the wrap-up code list item that was used by the agent (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `wrapUpCodeList`                 | v3+ | The wrap-up code list the code is part of (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `wrapUpCodeListId`               | v3+ | The ID of the wrap-up code list the code is part of (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `wrapUpCodeText`                 | v3+ | The Report Text of the wrap-up code list item that was used by the agent (optional). From CCA 2.16, an item without a Report Text keeps an empty entry in the list instead of being dropped, so each position lines up with the other wrap-up code columns. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `wrapUpShortCode`                | v3+ | The Short Code of the wrap-up code list item that was used by the agent (optional). From CCA 2.16, an item without a Short Code keeps an empty entry in the list instead of being dropped, so each position lines up with the other wrap-up code columns. | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

</details>

**Note on the `pcs*` post-call survey metrics:** these describe the survey attributed to that one interaction, not to the customer's journey as a whole. A single survey response can relate to more than one interaction in the same journey — for example when a call is transferred between queues, or when the survey is taken as a callback. In those cases the response is attributed to exactly one of the interactions: that row carries the `pcs*` values and the other rows return `null`.

A `null` `pcsSurveyId` therefore means no survey is attributed to *this interaction*, which is not the same as the customer not having been surveyed. This matters when reconciling against the `detailed-reports-survey` report, where one survey response may list several interaction IDs while only one of them carries the columns here. For survey callbacks in particular, the interaction whose `outcome` is `PostCallSurveyCallback` is not the one holding the data — the interaction whose `interactionType` is `PostCallSurveyCallback` is.

**Note on `pcsQuestionNormalizedScores`:** each item gives one question's score on the same 0–100 scale as `pcsAvgNormalizedScore`, and `normalizedScore` has the same value as `results[].normalizedScore` in the `detailed-reports-survey` report for the same survey response:

```json
{
  "key": "pcsQuestionNormalizedScores",
  "label": "PCS Question Normalized Scores",
  "value": [
    { "questionId": "1", "normalizedScore": 100, "questionTitle": "Was your issue resolved?" },
    { "questionId": "2", "normalizedScore": 50, "questionTitle": null }
  ]
}
```

* `questionId` is a string, because some question IDs are not numeric. A question ID is unique only within its survey, so read it together with `pcsSurveyId`.
* `questionTitle` is the question's current title, the same value as `results[].questionTitle` in the `detailed-reports-survey` report for the same survey and question (see [Post Call Survey](/analytics/docs/customer-experience-post-call-survey)). It is `null` when the question can't be found. Titles can be edited and can repeat, so match on `questionId`, not on the title.
* In CSV and XLSX output from the `historical-metrics` endpoint, the cell holds the same JSON array as text. In CSV the cell is quoted, with its inner quotes doubled: `"[{""questionId"":""1"",""normalizedScore"":100,""questionTitle"":""Was your issue resolved?""},{""questionId"":""2"",""normalizedScore"":50,""questionTitle"":null}]"`. The cell is empty when the value is `null`.
* The field cannot be filtered or sorted. A `searchQuery` term on it is rejected with a `400` validation error.

## 3.2. Agent Status Change Detailed Report Metrics Glossary

This glossary provides comprehensive definitions for all metrics available in the `detailed-reports-agent-status-change` report type. Use this reference when selecting metrics for your reports and understanding the data returned.

<details>
<summary>Click to expand Metrics Glossary</summary>

**Version** indicates minimum CC Historical Analytics API version where metric became available.

| Field                            | Version | Description | Allowed Filter Operators                     | Predefined Filter Values                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|----------------------------------|---------|-------------|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agent`                          | v4+ | The name of the agent for whom the status change was recorded | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `agentGroup`                     | v4+ | The name of the specific group to which an agent belongs | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `agentGroupId`                   | v4+ | The unique identifier of the specific group to which an agent belongs | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `agentId`                        | v4+ | The unique identifier for the agent | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `interactionId`                  | v4+ | Contact Center's internal interaction ID. This identifier links the agent actions to active interactions (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `status`                         | v4+ | The agent status change or action that occurred. Possible values:<br>• **loggedIn**: Agent logged into the system<br>• **loggedOut**: Agent logged out of the system<br>• **available**: Agent is available for interactions<br>• **onBreak**: Agent is on break<br>• **workingOffline**: Agent is working offline<br>• **stopNew**: Agent stopped accepting new interactions<br>• **resumeStopNew**: Agent resumed accepting new interactions<br>• **wrapUp**: Agent is in wrap-up state<br>• **offered**: Interaction was offered to the agent<br>• **initiated**: Agent initiated an interaction<br>• **accepted**: Agent accepted an offered interaction<br>• **rejected**: Agent rejected an offered interaction<br>• **timeout**: Agent did not respond to interaction offer within timeout<br>• **handling**: Agent is actively handling an interaction<br>• **putOnHold**: Agent placed interaction on hold<br>• **holdResumed**: Agent resumed interaction from hold<br>• **muted**: Agent muted their audio during the interaction<br>• **unmuted**: Agent unmuted their audio during the interaction<br>• **parked**: Agent parked an interaction<br>• **unparked**: Agent took a parked interaction back | in, not-in, is-empty, is-not-empty | onBreak, available, workingOffline, offered, initiated, accepted, rejected, timeout, stopNew, resumeStopNew, wrapUp, loggedIn, loggedOut, handling, putOnHold, holdResumed, muted, unmuted, parked, unparked                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `statusCode`                     | v4+ | The Menu Name of the status code item chosen by the agent (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `statusCodeId`                   | v4+ | The ID of the status code item (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `statusCodeList`                 | v4+ | The code list the code is part of (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `statusCodeListId`               | v4+ | The ID of the status code list the code is part of (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `statusCodeShortCode`            | v4+ | The Short Code of the status code item (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `statusCodeText`                 | v4+ | The Report Text of the status code item (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `time`                           | v4+ | The date and time stamp of the status change event | Not filterable                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transactionId`                  | v4+ | Also known as the "Token ID" or just "Transaction" in the old reports. This identifier links the agent actions to active interactions (optional) | in, not-in, contains, is-empty, is-not-empty |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

</details>

## 4. Creating a report

> 📘 **This sample is applicable to ALL detailed report types**
>
> The values in passed in will be specific to the report-type but the concepts are applicable to all detailed reports.
>
>

### Parameters

**Method:** POST

#### Headers

| Name          | Required | Description                                                                                              | Example                              |
| ------------- | -------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Authorization | ✓        | Pass the access_token returned from the authentication request as a Bearer token `Bearer {access_token}` | Bearer kfjdfi3jfopajdkf93fa9pjfdoiap |

#### Path

| Name    | Required | Description                 | Example |
| ------- | -------- | --------------------------- | ------- |
| version | ✓        | The current version is `v8` | v8      |

#### Body

| Name                                       | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Example                                                                                                                                                                      |
| ------------------------------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type                                       | ✓        | The report type. Acceptable values are the types returned from the `report-types` API                                                                                                                                                                                                                                                                                                                                                                                                          | agent-status-by-status-code                                                                                                                                                  |
| title                                      | ✓        | The report title, which allows only the characters listed below: letters from A to Z, a to z, 0 to 9, whitespaces or ! - \_ . \* ' ( ). If the report is later downloaded as a file, the title is used as the filename.                                                                                                                                                                                                                                                                        | agent-status-by-status-code                                                                                                                                                  |
| dateRange.start                            | ✓        | The start of the report period: only events and records on or after this date and time are included. It is a local date and time in `timezone`, in the ISO 8601 format YYYY-MM-DDTHH:MM:SS.SSSZ, for example 2019-09-01T00:00:00.000Z. See [dateRange](/analytics/docs/cc-historical-analytics-summary-report#daterange). | 2019-09-01T00:00:00.000Z |
| dateRange.end                              | ✓        | The end of the report period: only events and records before this date and time are included. It is a local date and time in `timezone`, in the ISO 8601 format YYYY-MM-DDTHH:MM:SS.SSSZ. To include a whole day, use the next midnight, for example 2019-09-02T00:00:00.000Z for all of 1 September. Unlike summary reports, detailed reports are not limited to whole 15-minute intervals. See [dateRange](/analytics/docs/cc-historical-analytics-summary-report#daterange).       | 2019-09-02T00:00:00.000Z |
| timezone                                   | ☐        | The timezone of the report ([IANA Time Zones](https://www.iana.org/time-zones). Examples America/New_York, Europe/Helsinki [Wikipedia Time Zone List](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)). The `dateRange` and `intraDayTimeRange` values are local times in this timezone. Accepted timezone values are those that are configured for the tenant. The value can be the tenant’s default timezone or a value defined as an optional timezone. If no value is specified, the tenant’s default timezone is used | Europe/Helsinki |
| intraDayTimeRange.start                    | ☐        | See [IntraDayTimeRange](/analytics/docs/cc-historical-analytics-summary-report#intradaytimerange). The start time for the intraDayTimeRange. The format is hh:mm:ss                                                                                                                                                                                                                                                                                                                            | 08:30:00                                                                                                                                                                     |
| intraDayTimeRange.end                      | ☐        | See [IntraDayTimeRange](/analytics/docs/cc-historical-analytics-summary-report#intradaytimerange). The end time for the intraDayTimeRange. The end must be at least 5 minutes after the start. The format is hh:mm:ss                                                                                                                                                                                                                                                                          | 17:00:00                                                                                                                                                                     |
| metrics                                    | ☐        | Can be omitted and all available metrics will be returned, or an array of `metrics` can be specified and only these metrics will be returned. See [metrics](/analytics/docs/cc-historical-analytics-detailed-report#metrics)                                                                                                                                                                                                                                                                   | "metrics": [<br />"accepted",<br />"acceptedInSla",<br />"acceptedInSlaPercentage",<br />"acceptedPercentage",<br />"totalAbandoned",<br />"totalAbandonedPercentage"<br />] |
| searchQuery                                | ☐        | See [searchQuery](/analytics/docs/cc-historical-analytics-detailed-report#searchquery)                                                                                                                                                                                                                                                                                                                                                                                                         | true                                                                                                                                                                         |
| includeParticipants                        | ☐        | Only valid for detailed-reports-interaction-details report type. Default is false. see [includeParticipants](/analytics/docs/cc-historical-analytics-detailed-report#includeparticipants)                                                                                                                                                                                                                                                                                                      | true                                                                                                                                                                         |
| reportSettings.showOngoingInteractions     | ☐        | Allows interactions to be displayed that are not still ongoing and have partial data representing the current state of that interaction.                                                                                                                                                                                                                                                                                                                                                       | true                                                                                                                                                                         |
| reportSettings.showInteractionsStateInTime | ☐        | This parameter can be combined with *showOngoingInteractions* to show interactions as they were when providing a time range not up to the present, showing interactions in the ongoing state for when the time range ends.                                                                                                                                                                                                                                                                     | true                                                                                                                                                                         |

#### intraDayTimeRange

This parameter is used to specify a time range filter which applies within each day of the report. If this parameter is not specified, data will be returned for the complete time frame described in the mandatory dateRange object.

> 🚧 **intraDayTimeRange minimum size and alignment**
>
> The *end* must be 5 minutes after the start for detailed reports and 15 minutes after the start for summary reports. For summary reports other than Script Paths, the *start* and *end* must also be multiples of 15 minutes, such as 08:15 or 17:45. Other values are rejected.
>
>

* *start*: the start time for the intraDayTimeRange. The format is hh:mm:ss
* *end*: the end time for the intraDayTimeRange. The format is hh:mm:ss

If the requirement is to only see data between 8:30am and 5pm on each day the intraDayTimeRange would be passed as follows

```json
"intraDayTimeRange": 
{
        "start": "08:30:00",
        "end": "17:00:00"
}

```

#### metrics

can be omitted and all available metrics will be returned, or an array of `metrics` can be specified and only these metrics will be returned.

> 📘 **Metrics Example**
>
> If the requirement is to only have a subset of the the available metrics for the report type, we specify the required metrics
>
> * if no metrics are specified (omitted entirely or empty array): All metrics will be returned
> * if metrics are specified: ONLY the specified metrics will be returned
>
> [Interaction Details Report Metrics Glossary](#31-interaction-details-report-metrics-glossary) and [Agent Status Change Detailed Report Metrics Glossary](#32-agent-status-change-detailed-report-metrics-glossary) provide detail on the definitions of the available metrics
>
>

multiple metrics

```json
"metrics":  [
  "agentNotes",
  "caseNumber",
  "channelId",
  "creationTime",
  "customerName",
  "destination",
  "direction",
  "finishedTime",
  "interactionId",
  "interactionType",
  "mediaType",
  "queueName",
  "transactionId",
  "ivrTreatmentDuration",
  "queueName"
]

```

#### searchQuery

This parameter can be completely omitted Or an empty array can be passed to signify no filter.

> 📘 **searchQuery logical operation.**
>
> The searchQuery object is an array which can include one or several objects, each acting as a filter containing the fields: field, operator, and value. If multiple filter objects are specified, the relation between them is logical AND
>
>

> 📘 **searchQuery operators are type specific**
>
> * Numeric Fields ( durations like `busyDuration` and counts like `warmTransfersCompleted`:
>   * `=, <, >, !=, >=, <=, is-empty, is-not-empty`
>   * for durations (like `participantWrapUpDuration`, `ivrTreatmentDuration`) 1s => 1 second, 10m => 10 minutes, 3h => 3 hours, 7d => 7 days
> * Id fields (like `interactionId`) and names (like `queueName`) `contains, is-empty, is-not-empty`
> * Fields with a fixed set of values (like `direction` or `outcome`): `in, not-in, is-empty, is-not-empty`; the value of `in` and `not-in` is an array of the field's Predefined Filter Values, spelled exactly as listed there (lowerCamelCase: `parked`, not the `Parked` a report returns, which answers 400)
>

Sample Search Queries (click for details)

no searchQueryagentNotes containsqueueName is one offilter queueName contains and ivrTreatmentDuration >= 10 seconds

```json
"searchQuery": [
] 

```

```json
"searchQuery": [
    {
        "field": "agentNotes",
        "operator": "contains",
        "value": "order"
    }
]

```

```json
"searchQuery": [
    {
        "field": "queueName",
        "operator": "in",
        "value": ["US Sales", "EU Sales"]
    }
]

```

```json
"searchQuery":[
    {
        "field": "queueName",
        "operator": "contains",
        "value": "Sales"
    },
    {
        "field": "ivrTreatmentDuration",
        "operator": ">=",
        "value": "10s"
    }
]

```

### Create Report Request

In this example we are running the report from 3rd August to 2nd September, we are only interested in the periods between 8:30am and 5pm on each day.  

The data returned will only be where agentNotes contains "order" and queueName is "US Sales" or "EU Sales" and the ivrTreatementDuration was greater than or equal to 10 seconds.

```bash
curl --location --request POST 'https://api.8x8.com/analytics/cc/v8/historical-metrics/detailed-reports' \
--header 'Authorization: Bearer {access_token}' \
--header 'Content-Type: application/json' \
--data-raw '{
    "type": "detailed-reports-interaction-details",
    "title": "US-EU Sales-Orders-10-secondsIVR",
    "dateRange": {
        "start": "2022-08-03T00:00:00.000Z",
        "end": "2022-09-03T00:00:00.000Z"
    },
    "timezone": "America/Chicago",
    "intraDayTimeRange": {
        "start": "08:30:00",
        "end": "17:00:00"
    },
    "metrics":[
      "agentNotes",
      "caseNumber",
      "channelId",
      "creationTime",
      "customerName",
      "destination",
      "direction",
      "finishedTime",
      "interactionId",
      "interactionType",
      "mediaType",
      "queueName",
      "transactionId",
      "ivrTreatmentDuration",
      "queueName"
   ],
   "searchQuery":[
        {
            "field": "agentNotes",
            "operator": "contains",
            "value": "order"
        },
        {
            "field": "ivrTreatmentDuration",
            "operator": ">=",
            "value": "10s"
        },
        {
            "field": "queueName",
            "operator": "in",
            "value": ["US Sales", "EU Sales"]
        }
    ]
}'

```

### Create Report Response

For an accepted request to create a report the response will be 200 OK

#### Headers

* **Link**: The Link header will provide details on how to access the data

```text
[https://api.8x8.com/analytics/cc/v<<versionCCAHistorical](https://api.8x8.com/analytics/cc/v<<versionCCAHistorical)>/historical-metrics/detailed-reports/2853641/data?size=100>; rel="data"`

```

> 📘 **Successful Creation always results in DONE**
>
> There is no need to poll for status with detailed reports, this is a variation from summary reports.
>
>

#### Body

* **id**: this is the identifier for the generated report
* **status**: this is the status of the request for a newly created report.
  * DONE : the report has been generated
  * FAILED : the report has failed to generate

```json
{
    "id": 2710192,
    "status": "DONE"
}

```

## 5. Accessing Report Data

> 🚧 **Accessing the report Data**
>
> The data is available via JSON ONLY from `historical-metrics/detailed-reports`
>
> CSV/XLS responses are available from the `historical-metrics` endpoint use the [CC Historical Analytics Summary Report](/analytics/docs/cc-historical-analytics-summary-report) process for CSV/XLSX output of detailed reports
>
>

### Parameters

**Method:** GET

#### Headers

| Name | Required | Description | Example |
| --- | --- | --- | --- |
| Authorization | ✓ | Pass the access_token returned from the authentication request as a Bearer token `Bearer {access_token}` | Bearer kfjdfi3jfopajdkf93fa9pjfdoiap |

#### Path

| Name | Required | Description | Example |
| --- | --- | --- | --- |
| version | ✓ | The current version is `v8` | v8 |
| report-id | ✓ | Report id to get data for | 2853641 |

#### Query

| Name | Required | Description | Example |
| --- | --- | --- | --- |
| size | ☐ | The number of records to return in each page. Default is 100. Maximum is 1000 | 100 |
| lastDocumentId | ☐/✓ | This MUST BE OMITTED in the request for the initial page. Then the value MUST BE PASSED in subsequent requests See [Headers & Pagination](/analytics/docs/cc-historical-analytics-detailed-report#headers--pagination) for more information | agent-status-by-status-code |

### Report Data Request

First PageSubsequent Page

```bash
curl --location --request GET 'api.8x8.com/analytics/cc/v8/historical-metrics/detailed-reports/2853641/data?size=100' \
--header 'Authorization: Bearer access_token'

```

```bash
curl --location --request GET 'api.8x8.com/analytics/cc/v8/historical-metrics/detailed-reports/2853641/data?size=100&lastDocumentId=eyJzZWFyY2hBZnRlciI6WzE2NDQ0NzA0MzQ5NzIsOTQ1MDExNzMwMjhdfQ%3D%3D' \
--header 'Authorization: Bearer access_token'

```

### Report Data Response

#### Headers & Pagination

* **Link**: The Link header will provide a link to the next page in the data if there are additional pages by using the lastDocumentId to index into the result set `[https://api.8x8.com/analytics/cc/v<<versionCCAHistorical](https://api.8x8.com/analytics/cc/v<<versionCCAHistorical)>/historical-metrics/detailed-reports/2710192/data?size=3&lastDocumentId=eyJzZWFyY2hBZnRlciI6WzE2NDQ0NzA0MzQ5NzIsOTQ1MDExNzMwMjhdfQ%3D%3D>; rel="next"`
* **X-Page-Size**: size of the requested pages
* **X-Total-Pages**: total number of pages for the report, 1 if only one page.
* **X-Total-Elements**: total number of elements for the report
* **Last-Document-Id**: the id of the last record in this page. Input to subsequent request to get the next page.

**Pagination**

When requesting the first page the `lastDocumentId` **MUST BE OMMITTED**

When requesting subsequent pages use the returned value of the Last-Document-Id header in as the `lastDocumentId` of the following request. The Last-Document-Id will change on each request.

When the last page is reached:

* `Link` Header will not be present
* `Last-Document-Id` Header will not be present

#### Body

The body will be an array as shown below.

* The array could be empty if there are no records in the result
* If not empty the array will contain one or more objects as described here  

* **total**: is `null` for detailed reports  

* **items**: array of the dimensions and metrics being returned. There will be one object for each.  

* *key*: the value will be the name of the dimension/metric  

* *label*: the value will be the human friendly name of the dimension/metric  

* *value*: the value will be the value of the dimension/metric. The value could be a string, could represent an array of values (ex. *["Queued", "Handled" ]*) or an object. Date and time values follow the [Date and time format](/analytics/docs/cc-historical-analytics-detailed-report#date-and-time-format).

The *finishedTime* metric has the following format:

```json
{
  "key": "finishedTime",
  "label": "Finished Time",
  "value": {
    "value": "2023-07-03T16:02:59.857+03:00",
    "ongoing": false
  }
}

```

The following duration metrics have the bellowed format :

*queueWaitDuration, ivrTreatmentDuration, interactionDuration, customerJourneyDuration, participantOfferDuration, participantHandlingDuration, participantWrapUpDuration, participantProcessingDuration, participantBusyDuration, participantHoldDuration, participantLongestHoldDuration, participantMuteDuration, participantLongestMuteDuration, participantFocusDuration, participantLongestFocusDuration*

```json
{
  "key": "interactionDuration",
  "label": "Interaction Duration",
  "value": {
    "value": 32281,
    "ongoing": false
  }
}

```

where the `value` field is the value of the metric itself, could be represented as a time format in case of *finishedTime* metric and as milliseconds for the rest of the above duration metrics. The `ongoing` field shows if the value is on its final state (*=false*) or the value could still be changed since the interaction is still ongoing (*=true*).

To get also the ongoing interactions the *reportSettings.showOngoingInteractions* request parameter should be set to *true*, otherwise the ongoing interactions will not be returned and the *ongoing* metric field will always be *false*.

Sample example response:

```json
[
  {
    "total": null,
    "items": [
      {
        "key": "time",
        "label": "Time",
        "value": "2023-07-03T16:02:27.576+03:00"
      },
      {
        "key": "agentNotes",
        "label": "Agent Notes",
        "value": null
      },
      {
        "key": "creationTime",
        "label": "Creation Time",
        "value": "2023-07-03T16:02:27.576+03:00"
      },
      {
        "key": "customerName",
        "label": "Customer Name",
        "value": null
      },
      {
        "key": "destination",
        "label": "Destination",
        "value": "16693335195"
      },
      {
        "key": "direction",
        "label": "Direction",
        "value": "OutboundDir"
      },
      {
        "key": "dispositionAction",
        "label": "Disposition Action",
        "value": null
      },
      {
        "key": "externalTransactionData",
        "label": "External Transaction Data",
        "value": null
      },
      {
        "key": "finishedTime",
        "label": "Finished Time",
        "value": {
          "value": "2023-07-03T16:02:59.857+03:00",
          "ongoing": false
        }
      },
      {
        "key": "interactionDuration",
        "label": "Interaction Duration",
        "value": {
          "value": 32281,
          "ongoing": false
        }
      },
      {
        "key": "interactionId",
        "label": "Interaction ID",
        "value": "int-1891bd8e8f8-DcOBzKtHEIa7sb0WsK7VtUCdB-phone-01-analyticsna12manu01"
      },
      {
        "key": "interactionLabels",
        "label": "Labels",
        "value": [
          "Queued",
          "Handled"
        ]
      },
      {
        "key": "mediaType",
        "label": "Media Type",
        "value": "Phone"
      },
      {
        "key": "participantBusyDuration",
        "label": "Busy Duration",
        "value": {
          "value": 32277,
          "ongoing": false
        }
      },
      {
        "key": "participantHandlingDuration",
        "label": "Handling Duration",
        "value": {
          "value": 16347,
          "ongoing": false
        }
      }
    ]
  }
]

```

#### Date and time format

In every API version, each date and time value in the data of a detailed report (`detailed-reports-interaction-details`, `detailed-reports-agent-status-change` and `detailed-reports-survey`) is an [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) string with seconds and exactly three fractional digits, in the report's timezone:

`YYYY-MM-DDTHH:MM:SS.sss±HH:MM`

When the offset is zero it is written as `Z`: `YYYY-MM-DDTHH:MM:SS.sssZ`.

For example, 1:00 PM on 7 January 2024 in a report with a UTC+03:00 timezone is returned as `2024-01-07T13:00:00.000+03:00`, and the same instant in a report with a UTC timezone is returned as `2024-01-07T10:00:00.000Z`.

* **Ongoing metrics**: when a date and time metric is returned as an object with `value` and `ongoing` fields (for example *finishedTime*), the inner `value` uses the same format.
* **Participants**: the date and time fields inside `participants` (for example `participantOfferTime`, `participantOfferActionTime`, `participantHandlingEndTime` and `participantWrapUpEndTime`) use the same format. See [includeParticipants](/analytics/docs/cc-historical-analytics-detailed-report#includeparticipants).
* **Participant comments**: the `timestamp` of each `participantComments` entry is always in UTC (`YYYY-MM-DDTHH:MM:SS.sssZ`), whatever the report's timezone.
* **Empty values**: a date and time metric that has no value is returned empty (for example `null`).
* **Precision**: values are precise to the millisecond. Any finer precision is truncated.

An ongoing *finishedTime* in a report with a UTC+03:00 timezone:

```json
{
  "key": "finishedTime",
  "label": "Finished Time",
  "value": {
    "value": "2024-01-07T13:00:00.000+03:00",
    "ongoing": true
  }
}

```

A `participantComments` entry in the same report, in UTC:

```json
{
  "timestamp": "2024-01-07T10:00:00.000Z",
  "participantId": "agsN41dY9PQtyhLSd9_xqQeg",
  "participantName": "Vlad Supervisor 2",
  "comment": "Customer asked for a callback"
}

```

#### includeParticipants

When *detailed-reports-interaction-details* report type is created with *includeParticipants* =`true` flag, the report response return also the `participants` field which contains the following participant metrics:

* `blindTransferToAgent`
* `blindTransferToQueue'`
* `coldTransfers`
* `conferencesEstablished`
* `consultationsEstablished`
* `participantAssignNumber`
* `participantBusyDuration`
* `participantFocus`
* `participantFocusDuration`
* `participantHandlingDuration`
* `participantHandlingEndTime`
* `participantHold`
* `participantHoldDuration`
* `participantId`
* `participantLongestFocusDuration`
* `participantLongestHoldDuration`
* `participantName`
* `participantOfferAction`
* `participantOfferActionTime`
* `participantOfferDuration`
* `participantOfferTime`
* `participantProcessingDuration`
* `participantType`
* `participantWrapUpDuration`
* `participantWrapUpEndTime`
* `transferPhoneCode`
* `transferPhoneCodeId`
* `transferPhoneCodeList`
* `transferPhoneCodeListId`
* `transferPhoneCodeText`
* `transferPhoneShortCode`
* `transferTarget`
* `transferTargetType`
* `transferType`
* `warmTransfersCompleted`
* `wrapUpCode`
* `wrapUpCodeId`
* `wrapUpCodeList`
* `wrapUpCodeListId`
* `wrapUpCodeText`
* `wrapUpShortCode`

From v7 the flag also applies to the CSV download: each participant is written as a row below its interaction, and the
file gains a leading `Row Type` column valued `Interaction` or `Participant`. Participant rows repeat `Time`,
`Interaction ID`, `Transaction ID`, `Journey ID`, `Channel Name`, `Channel ID`, `Queue Name`, `Queue ID` and
`Media Type` from their interaction; the remaining interaction-level columns are blank. Only interactions with two or
more participants produce participant rows. The version the report was *created* with decides, so a report created at
v6 and downloaded through the v8 URL returns no participant rows.

Sample response when includeParticipants is true

```json
[
  {
    "total": null,
    "items": [
      {
        "key": "participants",
        "label": "Participants",
        "value": [
          {
            "participantAssignNumber": 1,
            "participantType": "Agent",
            "participantId": "agsN41dY9PQtyhLSd9_xqQeg",
            "participantName": "Vlad Supervisor 2",
            "participantOfferTime": "2022-09-14T23:58:31.347-07:00",
            "participantOfferAction": "OfferTimeout",
            "participantOfferActionTime": "2022-09-14T23:59:01.350-07:00",
            "participantOfferDuration": {
              "value": 2438,
              "ongoing": false
            },
            "participantHandlingEndTime": "2023-07-03T16:02:46.364+03:00",
            "participantHandlingDuration": {
              "value": 16347,
              "ongoing": false
            },
            "participantWrapUpEndTime": "2023-07-03T16:02:59.856+03:00",
            "participantWrapUpDuration": {
              "value": 13492,
              "ongoing": false
            },
            "participantProcessingDuration": {
              "value": 29839,
              "ongoing": false
            },
            "participantBusyDuration": {
              "value": 32277,
              "ongoing": false
            },
            "warmTransfersCompleted": 0,
            "blindTransferToAgent": 0,
            "blindTransferToQueue": 0,
            "coldTransfers": 0,
            "transferPhoneCode": null,
            "transferPhoneCodeId": null,
            "transferPhoneCodeList": null,
            "transferPhoneCodeListId": null,
            "transferPhoneCodeText": null,
            "transferPhoneShortCode": null,
            "transferTarget": null,
            "transferTargetType": null,
            "transferType": null,
            "consultationsEstablished": 0,
            "conferencesEstablished": 0,
            "participantHold": 0,
            "participantHoldDuration": 0,
            "participantLongestHoldDuration": 0,
            "wrapUpCode": [],
            "wrapUpCodeId": [],
            "wrapUpCodeList": [],
            "wrapUpCodeListId": [],
            "wrapUpCodeText": [],
            "wrapUpShortCode": []
          },
          {
            "participantAssignNumber": 2,
            "participantType": "Agent",
            "participantId": "agsN41dY9PQtyhLSd9_xqQeg",
            "participantName": "Vlad Supervisor 2",
            "participantOfferTime": "2022-09-14T23:59:46.074-07:00",
            "participantOfferAction": "Accepted",
            "participantOfferActionTime": "2022-09-14T23:59:50.001-07:00",
            "participantOfferDuration": {
              "value": 2438,
              "ongoing": false
            },
            "participantHandlingEndTime": "2023-07-03T16:02:46.364+03:00",
            "participantHandlingDuration": {
              "value": 16347,
              "ongoing": false
            },
            "participantWrapUpEndTime": "2023-07-03T16:02:59.856+03:00",
            "participantWrapUpDuration": {
              "value": 13492,
              "ongoing": false
            },
            "participantProcessingDuration": {
              "value": 29839,
              "ongoing": false
            },
            "participantBusyDuration": {
              "value": 32277,
              "ongoing": false
            },
            "warmTransfersCompleted": 0,
            "blindTransferToAgent": 0,
            "blindTransferToQueue": 0,
            "coldTransfers": 0,
            "transferPhoneCode": null,
            "transferPhoneCodeId": null,
            "transferPhoneCodeList": null,
            "transferPhoneCodeListId": null,
            "transferPhoneCodeText": null,
            "transferPhoneShortCode": null,
            "transferTarget": null,
            "transferTargetType": null,
            "transferType": null,
            "consultationsEstablished": 0,
            "conferencesEstablished": 0,
            "participantHold": 0,
            "participantHoldDuration": 0,
            "participantLongestHoldDuration": 0,
            "wrapUpCode": [],
            "wrapUpCodeId": [],
            "wrapUpCodeList": [],
            "wrapUpCodeListId": [],
            "wrapUpCodeText": [],
            "wrapUpShortCode": []
          }
        ]
      },
      {
        "key": "time",
        "label": "Time",
        "value": "2022-09-14T23:58:31.234-07:00"
      },
      {
        "key": "agentNotes",
        "label": "Agent Notes",
        "value": null
      },
      {
        "key": "blindTransferToAgent",
        "label": "Blind Transfer To Agent",
        "value": "0"
      },
      {
        "key": "blindTransferToQueue",
        "label": "Blind Transfer To Queue",
        "value": "0"
      },
      {
        "key": "campaignId",
        "label": "Campaign ID",
        "value": null
      },
      {
        "key": "campaignName",
        "label": "Campaign Name",
        "value": null
      },
      {
        "key": "caseFollowUp",
        "label": "Case Follow Up",
        "value": null
      },
      {
        "key": "caseNumber",
        "label": "Case Number",
        "value": "0"
      },
      {
        "key": "channelId",
        "label": "Channel ID",
        "value": "roxana_chat_channel1"
      },
      {
        "key": "coldTransfers",
        "label": "Cold Transfers",
        "value": "0"
      },
      {
        "key": "conferencesEstablished",
        "label": "Conferences Established",
        "value": "0"
      },
      {
        "key": "consultationsEstablished",
        "label": "Consultations Established",
        "value": "0"
      },
      {
        "key": "contactedParty",
        "label": "Contacted Party",
        "value": null
      },
      {
        "key": "contactedPartyType",
        "label": "Contacted Party Type",
        "value": null
      },
      {
        "key": "creationTime",
        "label": "Creation Time",
        "value": "2022-09-14T23:58:31.234-07:00"
      },
      {
        "key": "customerName",
        "label": "Customer Name",
        "value": null
      },
      {
        "key": "destination",
        "label": "Destination",
        "value": null
      },
      {
        "key": "destinationType",
        "label": "Destination Type",
        "value": null
      },
      {
        "key": "direction",
        "label": "Direction",
        "value": "InboundDir"
      },
      {
        "key": "dispositionAction",
        "label": "Disposition Action",
        "value": null
      },
      {
        "key": "externalTransactionData",
        "label": "External Transaction Data",
        "value": null
      },
      {
        "key": "finishedTime",
        "label": "Finished Time",
        "value": "2022-09-14T23:59:57.040-07:00"
      },
      {
        "key": "interactionId",
        "label": "Interaction ID",
        "value": "int-1833ff122bc-9a3951e984fe40a6a010ed5802d3088f-chat-01-analyticsna12manu01"
      },
      {
        "key": "interactionLabels",
        "label": "Labels",
        "value": [
          "Queued",
          "OfferingTimeout",
          "Handled"
        ]
      },
      {
        "key": "interactionType",
        "label": "Type",
        "value": "Standard"
      },
      {
        "key": "ivrTreatmentDuration",
        "label": "IVR Treatment Duration",
        "value": null
      },
      {
        "key": "mediaType",
        "label": "Media Type",
        "value": "Chat"
      },
      {
        "key": "originalInteractionId",
        "label": "Original Interaction ID",
        "value": null
      },
      {
        "key": "originalTransactionId",
        "label": "Original Transaction ID",
        "value": null
      },
      {
        "key": "origination",
        "label": "Origination",
        "value": null
      },
      {
        "key": "outboundPhoneCode",
        "label": "Outbound Phone Code",
        "value": null
      },
      {
        "key": "outboundPhoneCodeId",
        "label": "Outbound Phone Code ID",
        "value": null
      },
      {
        "key": "outboundPhoneCodeList",
        "label": "Outbound Phone Code List",
        "value": null
      },
      {
        "key": "outboundPhoneCodeListId",
        "label": "Outbound Phone Code List ID",
        "value": null
      },
      {
        "key": "outboundPhoneCodeText",
        "label": "Outbound Phone Code Text",
        "value": null
      },
      {
        "key": "outboundPhoneShortCode",
        "label": "Outbound Phone Short Code",
        "value": null
      },
      {
        "key": "participantAssignNumber",
        "label": "Assign #",
        "value": "2"
      },
      {
        "key": "participantBusyDuration",
        "label": "Busy Duration",
        "value": "0:00:41"
      },
      {
        "key": "participantHandlingDuration",
        "label": "Handling Duration",
        "value": "0:00:04"
      },
      {
        "key": "participantHandlingEndTime",
        "label": "Handling End Time",
        "value": "2022-09-14T23:59:54.300-07:00"
      },
      {
        "key": "participantHold",
        "label": "Hold",
        "value": "0"
      },
      {
        "key": "participantHoldDuration",
        "label": "Hold Duration",
        "value": "0:00:00"
      },
      {
        "key": "participantId",
        "label": "Participant ID",
        "value": [
          "agsN41dY9PQtyhLSd9_xqQeg"
        ]
      },
      {
        "key": "participantLongestHoldDuration",
        "label": "Longest Hold Duration",
        "value": "0:00:00"
      },
      {
        "key": "participantName",
        "label": "Participant",
        "value": [
          "Vlad Supervisor 2"
        ]
      },
      {
        "key": "participantOfferAction",
        "label": "Offer Action",
        "value": [
          "Accepted",
          "OfferTimeout"
        ]
      },
      {
        "key": "participantOfferActionTime",
        "label": "Offer Action Time",
        "value": "2022-09-14T23:59:01.350-07:00"
      },
      {
        "key": "participantOfferDuration",
        "label": "Offer Duration",
        "value": "0:00:34"
      },
      {
        "key": "participantOfferTime",
        "label": "Offer Time",
        "value": "2022-09-14T23:58:31.347-07:00"
      },
      {
        "key": "participantProcessingDuration",
        "label": "Processing Duration",
        "value": "0:00:07"
      },
      {
        "key": "participantType",
        "label": "Participant Type",
        "value": [
          "Agent"
        ]
      },
      {
        "key": "participantWrapUpDuration",
        "label": "Wrap Up Duration",
        "value": "0:00:03"
      },
      {
        "key": "participantWrapUpEndTime",
        "label": "Wrap Up End Time",
        "value": "2022-09-14T23:59:57.039-07:00"
      },
      {
        "key": "queueId",
        "label": "Queue ID",
        "value": "412"
      },
      {
        "key": "queueName",
        "label": "Queue Name",
        "value": "roxana_chat_queue"
      },
      {
        "key": "queueTime",
        "label": "Queue Time",
        "value": "2022-09-14T23:58:31.346-07:00"
      },
      {
        "key": "queueWaitDuration",
        "label": "Queue Wait Duration",
        "value": "0:01:19"
      },
      {
        "key": "recordId",
        "label": "Record ID",
        "value": null
      },
      {
        "key": "transactionId",
        "label": "Transaction ID",
        "value": "1816"
      },
      {
        "key": "transferPhoneCode",
        "label": "Transfer Phone Code",
        "value": null
      },
      {
        "key": "transferPhoneCodeId",
        "label": "Transfer Phone Code ID",
        "value": null
      },
      {
        "key": "transferPhoneCodeList",
        "label": "Transfer Phone Code List",
        "value": null
      },
      {
        "key": "transferPhoneCodeListId",
        "label": "Transfer Phone Code List ID",
        "value": null
      },
      {
        "key": "transferPhoneCodeText",
        "label": "Transfer Phone Code Text",
        "value": null
      },
      {
        "key": "transferPhoneShortCode",
        "label": "Transfer Phone Short Code",
        "value": null
      },
      {
        "key": "transferTarget",
        "label": "Transfer Target",
        "value": null
      },
      {
        "key": "transferTargetType",
        "label": "Transfer Target Type",
        "value": null
      },
      {
        "key": "transferType",
        "label": "Transfer Type",
        "value": null
      },
      {
        "key": "warmTransfersCompleted",
        "label": "Warm Transfers Completed",
        "value": "0"
      },
      {
        "key": "wrapUpCode",
        "label": "Wrap Up Code",
        "value": []
      },
      {
        "key": "wrapUpCodeId",
        "label": "Wrap Up Code ID",
        "value": []
      },
      {
        "key": "wrapUpCodeList",
        "label": "Wrap Up Code List",
        "value": []
      },
      {
        "key": "wrapUpCodeListId",
        "label": "Wrap Up Code List ID",
        "value": []
      },
      {
        "key": "wrapUpCodeText",
        "label": "Wrap Up Code Text",
        "value": []
      },
      {
        "key": "wrapUpShortCode",
        "label": "Wrap Up Short Code",
        "value": []
      }
    ]
  },
  {
    "total": null,
    "items": [
      {
        "key": "participants",
        "label": "Participants",
        "value": []
      },
      {
        "key": "time",
        "label": "Time",
        "value": "2022-09-14T10:15:50.320-07:00"
      },
      {
        "key": "agentNotes",
        "label": "Agent Notes",
        "value": null
      },
      {
        "key": "blindTransferToAgent",
        "label": "Blind Transfer To Agent",
        "value": null
      },
      {
        "key": "blindTransferToQueue",
        "label": "Blind Transfer To Queue",
        "value": null
      },
      {
        "key": "campaignId",
        "label": "Campaign ID",
        "value": null
      },
      {
        "key": "campaignName",
        "label": "Campaign Name",
        "value": null
      },
      {
        "key": "caseFollowUp",
        "label": "Case Follow Up",
        "value": null
      },
      {
        "key": "caseNumber",
        "label": "Case Number",
        "value": null
      },
      {
        "key": "channelId",
        "label": "Channel ID",
        "value": "12029635128"
      },
      {
        "key": "coldTransfers",
        "label": "Cold Transfers",
        "value": null
      },
      {
        "key": "conferencesEstablished",
        "label": "Conferences Established",
        "value": null
      },
      {
        "key": "consultationsEstablished",
        "label": "Consultations Established",
        "value": null
      },
      {
        "key": "contactedParty",
        "label": "Contacted Party",
        "value": null
      },
      {
        "key": "contactedPartyType",
        "label": "Contacted Party Type",
        "value": null
      },
      {
        "key": "creationTime",
        "label": "Creation Time",
        "value": "2022-09-14T10:15:50.320-07:00"
      },
      {
        "key": "customerName",
        "label": "Customer Name",
        "value": "Relative Ferdinand"
      },
      {
        "key": "destination",
        "label": "Destination",
        "value": null
      },
      {
        "key": "destinationType",
        "label": "Destination Type",
        "value": null
      },
      {
        "key": "direction",
        "label": "Direction",
        "value": "InboundDir"
      },
      {
        "key": "dispositionAction",
        "label": "Disposition Action",
        "value": null
      },
      {
        "key": "externalTransactionData",
        "label": "External Transaction Data",
        "value": null
      },
      {
        "key": "finishedTime",
        "label": "Finished Time",
        "value": "2022-09-14T10:16:55.513-07:00"
      },
      {
        "key": "interactionId",
        "label": "Interaction ID",
        "value": "int-1833cfff2af-L7NxZXoe0ttnABJQ2innePQuP-phone-01-analyticsna12manu01"
      },
      {
        "key": "interactionLabels",
        "label": "Labels",
        "value": [
          "Queued",
          "Dequeued"
        ]
      },
      {
        "key": "interactionType",
        "label": "Type",
        "value": "Standard"
      },
      {
        "key": "ivrTreatmentDuration",
        "label": "IVR Treatment Duration",
        "value": "0:00:05"
      },
      {
        "key": "mediaType",
        "label": "Media Type",
        "value": "Phone"
      },
      {
        "key": "originalInteractionId",
        "label": "Original Interaction ID",
        "value": null
      },
      {
        "key": "originalTransactionId",
        "label": "Original Transaction ID",
        "value": null
      },
      {
        "key": "origination",
        "label": "Origination",
        "value": "2068096167"
      },
      {
        "key": "outboundPhoneCode",
        "label": "Outbound Phone Code",
        "value": null
      },
      {
        "key": "outboundPhoneCodeId",
        "label": "Outbound Phone Code ID",
        "value": null
      },
      {
        "key": "outboundPhoneCodeList",
        "label": "Outbound Phone Code List",
        "value": null
      },
      {
        "key": "outboundPhoneCodeListId",
        "label": "Outbound Phone Code List ID",
        "value": null
      },
      {
        "key": "outboundPhoneCodeText",
        "label": "Outbound Phone Code Text",
        "value": null
      },
      {
        "key": "outboundPhoneShortCode",
        "label": "Outbound Phone Short Code",
        "value": null
      },
      {
        "key": "participantAssignNumber",
        "label": "Assign #",
        "value": null
      },
      {
        "key": "participantBusyDuration",
        "label": "Busy Duration",
        "value": null
      },
      {
        "key": "participantHandlingDuration",
        "label": "Handling Duration",
        "value": null
      },
      {
        "key": "participantHandlingEndTime",
        "label": "Handling End Time",
        "value": null
      },
      {
        "key": "participantHold",
        "label": "Hold",
        "value": null
      },
      {
        "key": "participantHoldDuration",
        "label": "Hold Duration",
        "value": null
      },
      {
        "key": "participantId",
        "label": "Participant ID",
        "value": null
      },
      {
        "key": "participantLongestHoldDuration",
        "label": "Longest Hold Duration",
        "value": null
      },
      {
        "key": "participantName",
        "label": "Participant",
        "value": null
      },
      {
        "key": "participantOfferAction",
        "label": "Offer Action",
        "value": null
      },
      {
        "key": "participantOfferActionTime",
        "label": "Offer Action Time",
        "value": null
      },
      {
        "key": "participantOfferDuration",
        "label": "Offer Duration",
        "value": null
      },
      {
        "key": "participantOfferTime",
        "label": "Offer Time",
        "value": null
      },
      {
        "key": "participantProcessingDuration",
        "label": "Processing Duration",
        "value": null
      },
      {
        "key": "participantType",
        "label": "Participant Type",
        "value": null
      },
      {
        "key": "participantWrapUpDuration",
        "label": "Wrap Up Duration",
        "value": null
      },
      {
        "key": "participantWrapUpEndTime",
        "label": "Wrap Up End Time",
        "value": null
      },
      {
        "key": "queueId",
        "label": "Queue ID",
        "value": "332"
      },
      {
        "key": "queueName",
        "label": "Queue Name",
        "value": "CexInboundDemo"
      },
      {
        "key": "queueTime",
        "label": "Queue Time",
        "value": "2022-09-14T10:15:55.443-07:00"
      },
      {
        "key": "queueWaitDuration",
        "label": "Queue Wait Duration",
        "value": "0:01:00"
      },
      {
        "key": "recordId",
        "label": "Record ID",
        "value": null
      },
      {
        "key": "transactionId",
        "label": "Transaction ID",
        "value": "1807"
      },
      {
        "key": "transferPhoneCode",
        "label": "Transfer Phone Code",
        "value": null
      },
      {
        "key": "transferPhoneCodeId",
        "label": "Transfer Phone Code ID",
        "value": null
      },
      {
        "key": "transferPhoneCodeList",
        "label": "Transfer Phone Code List",
        "value": null
      },
      {
        "key": "transferPhoneCodeListId",
        "label": "Transfer Phone Code List ID",
        "value": null
      },
      {
        "key": "transferPhoneCodeText",
        "label": "Transfer Phone Code Text",
        "value": null
      },
      {
        "key": "transferPhoneShortCode",
        "label": "Transfer Phone Short Code",
        "value": null
      },
      {
        "key": "transferTarget",
        "label": "Transfer Target",
        "value": null
      },
      {
        "key": "transferTargetType",
        "label": "Transfer Target Type",
        "value": null
      },
      {
        "key": "transferType",
        "label": "Transfer Type",
        "value": null
      },
      {
        "key": "warmTransfersCompleted",
        "label": "Warm Transfers Completed",
        "value": null
      },
      {
        "key": "wrapUpCode",
        "label": "Wrap Up Code",
        "value": null
      },
      {
        "key": "wrapUpCodeId",
        "label": "Wrap Up Code ID",
        "value": null
      },
      {
        "key": "wrapUpCodeList",
        "label": "Wrap Up Code List",
        "value": null
      },
      {
        "key": "wrapUpCodeListId",
        "label": "Wrap Up Code List ID",
        "value": null
      },
      {
        "key": "wrapUpCodeText",
        "label": "Wrap Up Code Text",
        "value": null
      },
      {
        "key": "wrapUpShortCode",
        "label": "Wrap Up Short Code",
        "value": null
      }
    ]
  }
]

```

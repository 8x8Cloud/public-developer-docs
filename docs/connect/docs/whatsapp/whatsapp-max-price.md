---
sidebar_label: 'Max Price'
---

# WhatsApp Max Price for Marketing Messages

:::info Early Access
Max price is available as an Early Access feature. To get access, contact your 8x8 account manager.
:::

By default, WhatsApp charges every marketing message at Meta's standard rate for the destination country. Max price lets you set the highest price you are willing to pay for each delivered message instead: Meta charges that price or less, and you see the actual cost in the delivery receipt once the message is delivered.

Max price applies to marketing templates only, and 8x8 sends these templates through Meta's Marketing Messages API (formerly MM Lite) for you. This page covers the concepts behind max price, then the exact API and webhook details for using it on the 8x8 platform, an integration checklist, and the limitations that apply.

## Conceptual Foundation & Core Architecture

### Rate Card vs Max Price

Every marketing template uses one of two pricing modes, and the mode depends on whether the template has an `optimizationSpec` object.

| Aspect | Rate Card (Default) | Max Price |
| --- | --- | --- |
| **Who sets the price** | Meta publishes a rate for each country. | You set a max price on the template, and Meta charges that price or less. |
| **When the cost is known** | Before you send, because it is the standard rate. | After delivery, when the cost arrives in the delivery receipt. |
| **What you pay** | The standard rate for each delivered message. | Meta's actual cost for each delivered message, never above your max price. |
| **How you enable it** | Nothing to set. | Add `optimizationSpec.bidAmount` to the template. |

You can set a max price equal to, lower than, or higher than the standard rate:

- **Same as the standard rate:** you pay no more than the rate you already pay.
- **Lower than the standard rate:** you reach more customer groups at a lower cost.
- **Higher than the standard rate:** you can raise the delivery rate in busy periods, such as holidays and peak sales periods.

**The Key Concept**

**A max price is a ceiling, not a budget.** It limits the price of one delivered message, but it does not limit how much a campaign spends in total.

### How the Max Price Is Calculated

You set the max price in three places: the template sets the base amount and can also set a multiplier for each country, and each send can set a multiplier for that one message.

```text
max price per message = bidAmount / 1000 × country multiplier × per-message multiplier
```

- **`bidAmount`:** the highest price per 1,000 delivered messages, set on the template.
- **Country multiplier:** the value for the recipient's country in `bidCountryMultiplierOverrides`, and a country that is not in the map uses `1.0`.
- **Per-message multiplier:** the value of `bidSpec.perMessageBidMultiplier` in the send request, which is `1.0` if you omit it.

**The Unit Rule**

`bidAmount` is an integer. **It is the price per 1,000 delivered messages, in the smallest unit of the channel billing currency**, as Meta treats that unit. The field carries no currency, so 8x8 reads it in the billing currency of the channel.

To convert a price per message into `bidAmount`:

- **Zero-decimal currency (for example IDR):** multiply the price per message by 1,000.
- **Two-decimal currency (for example EUR or USD):** multiply the price per message by 100,000.

| Currency | Price per Message | `bidAmount` |
| --- | --- | --- |
| IDR | Rp586.33 | `586330` |
| EUR | €0.06 | `6000` |
| USD | $0.05 | `5000` |

> **Important: Confirm the Unit Before You Set a Max Price**
>
> Meta treats IDR as a zero-decimal currency, so a price of Rp586.33 per message is `586330`, not `58633000`. The larger value is 100 times too high, and nothing rejects it. Confirm the unit for each new currency before you set a max price, for example by comparing the price levels from the [reach estimate](#estimating-reach-and-cost) with your standard rate.

**Multiplier Rules**

- **Country multipliers:** each value must be greater than `0` and at most `10`, and one template accepts up to 240 entries with ISO 3166-1 alpha-2 country codes as keys.
- **Per-message multiplier:** the value must be greater than `0`, and Meta documents no upper limit.

The multipliers multiply each other, so **check the final product before you send.**

**Meta's Guidance**

- **Set the price on the template.** The template price is the signal Meta uses to optimize delivery.
- **Set `bidAmount` to the highest price you accept.** Then use a per-message multiplier below `1` to scale a message down: for example, a `bidAmount` of `100000` with a multiplier of `0.5` gives a max price of `50000` per 1,000 messages for that message.
- **Ramp up traffic gradually.** Send a small volume with a new max price template before you send at scale.
- **Test before you commit.** Meta suggests an A/B test with similar audiences and the same time window: no max price, the standard rate, a higher price, and a lower price.

### Worked Example: One Campaign in IDR

A retailer that pays for WhatsApp in Indonesian rupiah (IDR) sends a flash sale promotion to customers in Indonesia, Malaysia, Singapore, and Hong Kong. Each step below shows what the retailer does, the 8x8 request or response, and the result.

**Step 0: Estimate reach and cost before you choose a price**

The retailer checks how many customers in Indonesia it can reach at different prices. The estimate takes no price, because Meta returns price levels that it chooses.

**Request:**

```http
GET https://chatapps.8x8.com/api/v1/whatsapp/subaccounts/{subAccountId}/channels/{channelId}/maxPricing/reachEstimate?countries=ID&dateInterval=L7D
```

**Response:**

```json
{
  "currency": "IDR",
  "isEstimate": true,
  "levels": [
    {
      "bidAmount": 351798,
      "users": 1000,
      "deliveriesLowerBound": 1,
      "deliveriesUpperBound": 201,
      "costLowerBound": 229383.02050509,
      "costUpperBound": 341909.85066447
    }
  ]
}
```

**Result:** the values are per 1,000 messages, so divide them by 1,000. This level is a max price of Rp351.80 per message, 0.6 times the Indonesia standard rate of Rp586.33, and Meta expects 1 to 201 deliveries from 1,000 users, at Rp229.38 to Rp341.91 per delivered message. This level reaches few customers, so the retailer chooses a higher max price: Rp600, just above the standard rate.

**Step 1: Set the max price and the country multipliers on the template**

The retailer creates the template with a max price of Rp600 for each delivered message. The API counts the price per 1,000 messages, so Rp600 is `600000`. Meta's standard rate is higher in Malaysia and Singapore, so the retailer sets a higher max price there: Malaysia gets Rp1,200, a little below its standard rate of Rp1,227, and Singapore gets Rp1,080, a little above its standard rate of Rp1,045. The retailer lowers the max price for Hong Kong, while Indonesia is not in the map and keeps Rp600.

**Request:**

```http
POST https://chatapps.8x8.com/api/v1/accounts/{accountId}/channels/{channelId}/templates
```

```json
{
  "name": "template_name",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
    {
      "type": "BODY",
      "text": "Template text."
    }
  ],
  "optimizationSpec": {
    "bidAmount": 600000,
    "bidCountryMultiplierOverrides": {
      "MY": 2.0,
      "SG": 1.8,
      "HK": 0.8
    }
  }
}
```

**Result:** every message sent with this template has these max prices.

| Country | Meta's Standard Rate | Country Multiplier | Max Price for This Country |
| --- | --- | --- | --- |
| **Indonesia** | Rp586.33 | Not listed, so `1.0` | Rp600 |
| **Malaysia** | Rp1,227 | `2.0` | Rp600 × 2.0 = Rp1,200 |
| **Singapore** | Rp1,045 | `1.8` | Rp600 × 1.8 = Rp1,080 |
| **Hong Kong** | Rp1,045 | `0.8` | Rp600 × 0.8 = Rp480 |

**Step 2: Send each message with a per-message multiplier**

This is a flash sale, so the retailer wants more of these messages delivered and adds `bidSpec.perMessageBidMultiplier` of `1.2` to every send request, while the template does not change. This is the request for the customer in Malaysia:

**Request:**

```http
POST https://chatapps.8x8.com/api/v1/subaccounts/{subAccountId}/messages
```

```json
{
  "user": {
    "msisdn": "+60123456789"
  },
  "type": "template",
  "content": {
    "template": {
      "name": "template_name",
      "language": "en_US",
      "components": [],
      "bidSpec": {
        "perMessageBidMultiplier": 1.2
      }
    }
  }
}
```

**Result:** the requests to the other three countries are the same, except for `user.msisdn`, because Meta finds the country from the phone number. The max price for each message is the max price for the country × 1.2.

| Country | Calculation | Max Price for This Message |
| --- | --- | --- |
| **Indonesia** | `600000 / 1000 × 1.0 × 1.2` | Rp720 |
| **Malaysia** | `600000 / 1000 × 2.0 × 1.2` | Rp1,440 |
| **Singapore** | `600000 / 1000 × 1.8 × 1.2` | Rp1,296 |
| **Hong Kong** | `600000 / 1000 × 0.8 × 1.2` | Rp576 |

**Step 3: Read the actual price after delivery**

Meta decides the actual price of each delivered message, which is never above the max price for that message, and the price arrives in the delivery receipt. This is the receipt for the Malaysia message:

**Delivery Receipt:**

```json
{
  "version": 9,
  "namespace": "ChatApps",
  "eventType": "outbound_message_status_changed",
  "description": "ChatApps outbound message delivery receipt",
  "payload": {
    "umid": "<UNIQUE_MESSAGE_ID>",
    "batchId": "<BATCH_ID>",
    "clientMessageId": "<YOUR_MESSAGE_ID>",
    "clientBatchId": "<YOUR_BATCH_ID>",
    "subAccountId": "<SUBACCOUNT_ID>",
    "channel": "whatsapp",
    "user": {
      "msisdn": "<USER_PHONE_NUMBER>",
      "channelUserId": "<WHATSAPP_BSUID>"
    },
    "status": {
      "state": "delivered",
      "detail": "delivered_to_recipient",
      "timestamp": "2026-12-01T03:14:22.00Z"
    },
    "whatsapp": {
      "pricingCategory": "marketing_lite_dynamic",
      "templateId": "1281032340757288",
      "price": 1215,
      "currency": "IDR"
    }
  }
}
```

**Result:** the Malaysia message cost Rp1,215, below its max price of Rp1,440, and the other receipts carry their own prices:

| Country | Max Price for This Message | Actual Price (Example) |
| --- | --- | --- |
| **Indonesia** | Rp720 | Rp552 |
| **Malaysia** | Rp1,440 | Rp1,215 |
| **Singapore** | Rp1,296 | Rp905 |
| **Hong Kong** | Rp576 | Rp441 |

A message that is not delivered costs nothing, and you can also read the price later with [Message Details](#message-details).

> **Note**
>
> The standard rates are Meta's marketing rates in IDR from 1 October 2026, rounded to the nearest rupiah, and Meta can change them, so see Meta's [WhatsApp pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) page for the current rates. The actual prices are examples only, because Meta sets the real price of each message.

### What You Pay

- **Delivered messages:** you pay Meta's actual cost for each delivered message. **The cost is never above your max price.**
- **Messages that are not delivered:** you pay nothing.
- **When you see the cost:** only after delivery, when the cost arrives in the `delivered_to_recipient` and `read` delivery receipts but not in the earlier receipts.
- **Pricing category:** a max price message reports `marketing_lite_dynamic`.
- **Final charge:** your final charge appears on your invoice, and the price in the delivery receipt can differ slightly from it.

### Platform Send Behavior

To send a max price template, you use the same Send Message endpoint and the same request as for any template. **You do not choose a Meta API, and you do not add a required field.** For each message, 8x8 reads the template and the send request, then decides two things: which Meta API sends the message, and which max price applies.

**Which Meta API sends the message:** the template decides this.

| If the Template... | 8x8 Does This |
| --- | --- |
| Has a max price (`optimizationSpec` is set) | Sends the message through Meta's Marketing Messages API, automatically. |
| Has no max price | Sends the message the same way as today, at Meta's standard rate. |

**Which max price applies:** the send request decides this, with the optional `bidSpec.perMessageBidMultiplier`.

| If the Send Request... | And the Template... | Result |
| --- | --- | --- |
| Has no `bidSpec` | Has a max price | The template max price applies, with the country multiplier. |
| Has `bidSpec.perMessageBidMultiplier` | Has a max price | 8x8 passes the multiplier to Meta, and the max price for this message is the template max price × the country multiplier × the per-message multiplier. |
| Has `bidSpec.perMessageBidMultiplier` | Has no max price | 8x8 ignores `bidSpec`, and the message is charged at Meta's standard rate. |

### Key Platform Limitations & Constraints

Design your workflows around the following limitations.

| Limitation | Details | 8x8 Error Code |
| --- | --- | --- |
| **Marketing Templates Only** | Max price applies to templates in the `MARKETING` category, but it does not apply to utility or authentication templates. | None |
| **Phone Number Recipients Only** | You cannot send a max price template to a [Business-Scoped User ID](./whatsapp-business-scoped-user-ids.md) (BSUID), so send the message to the recipient's `msisdn`. The 8x8 error is mapped from Meta's `131062`. | `1054` |
| **Supported Countries** | Some countries do not support max price, so see Meta's list of [supported countries](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/get-started#geographic-availability-of-features). The 8x8 error is mapped from Meta's `131065`. | `1057` |
| **Price Changes Take Time** | Meta says a new max price can take up to one hour to apply after an update, and messages sent in this period may perform worse. If you change a price outside 8x8, for example in WhatsApp Manager, the change appears in 8x8 only after the template syncs. | None |
| **Billing Currency** | `bidAmount` has no currency field, so 8x8 reads it in the billing currency of the channel. The message fails if 8x8 cannot match or find that currency. | `1056`, `1059` |
| **Highest Supported Max Price** | A message fails when its max price is above the supported maximum. | `1058` |
| **Early Access Behavior** | Max price is in early access: Meta treats max price as a beta feature and says the per-message multiplier can change during the beta period. | None |

## 8x8 Developer & API Reference

You use max price through three existing 8x8 objects: the template, the send request, and the delivery receipt, plus one new endpoint that gives you a reach estimate. Authenticate as described in [WhatsApp over 8x8 API](./whatsapp-over-8x8-api.md#authentication).

### Estimating Reach and Cost

Use the reach estimate to choose a max price. **You do not send a price.** Meta returns a set of price levels that it chooses, and each level shows the expected deliveries and cost for 1,000 users.

**Endpoint:**

```http
GET https://chatapps.8x8.com/api/v1/whatsapp/subaccounts/{subAccountId}/channels/{channelId}/maxPricing/reachEstimate
```

**Path Parameters:**

- `{subAccountId}`: the ID of your subaccount.
- `{channelId}`: the ID of the WhatsApp channel.

**Query Parameters:**

- `countries` (required): a comma-separated list of ISO 3166-1 alpha-2 country codes to estimate, for example `ID` or `ID,MY`.
- `dateInterval` (required): the lookback period for the historical data. Use `L1D`, `L7D`, `L14D`, or `L28D` for 1, 7, 14, or 28 days.

**Example Request: Indonesia, Last 7 Days**

```http
GET https://chatapps.8x8.com/api/v1/whatsapp/subaccounts/{subAccountId}/channels/{channelId}/maxPricing/reachEstimate?countries=ID&dateInterval=L7D
```

**Example Response: Indonesia, Last 7 Days**

```json
{
  "currency": "IDR",
  "isEstimate": true,
  "levels": [
    {
      "bidAmount": 351798,
      "users": 1000,
      "deliveriesLowerBound": 1,
      "deliveriesUpperBound": 201,
      "costLowerBound": 229383.02050509,
      "costUpperBound": 341909.85066447
    }
  ]
}
```

**Key Fields:**

- `currency`: the currency of the amounts in the response.
- `isEstimate`: `true`, because Meta calculates the values from historical data.
- `levels`: the price levels Meta offers.
- `levels[].bidAmount`: the max price for this level, per 1,000 deliveries, in the smallest unit of the currency.
- `levels[].users`: the number of users the estimate uses, which Meta fixes at 1,000 during the beta.
- `levels[].deliveriesLowerBound` and `levels[].deliveriesUpperBound`: the expected range of delivered messages at this level.
- `levels[].costLowerBound` and `levels[].costUpperBound`: the expected range of the average cost per 1,000 deliveries, in the same unit as `bidAmount`.

**How to Read a Level**

To get values per message, divide `bidAmount` and the cost bounds by 1,000 for a zero-decimal currency such as IDR, or by 100,000 for a two-decimal currency. For a reading of this example, see Step 0 of the [worked example](#worked-example-one-campaign-in-idr).

> **Note**
>
> Meta's estimates are for planning only, and they do not guarantee future delivery or cost.

### Creating a Template with a Max Price

Add the `optimizationSpec` object to a marketing template request. **If you omit `optimizationSpec`, the template uses the standard rate.**

**Endpoint:**

```http
POST https://chatapps.8x8.com/api/v1/accounts/{accountId}/channels/{channelId}/templates
```

**Path Parameters:**

- `{accountId}`: the ID of your account.
- `{channelId}`: the ID of the WhatsApp channel.

**Example Request: Template with a Max Price of Rp600 and Country Multipliers**

```json
{
  "name": "template_name",
  "language": "en_US",
  "category": "MARKETING",
  "components": [
    {
      "type": "BODY",
      "text": "Template text."
    }
  ],
  "optimizationSpec": {
    "bidAmount": 600000,
    "bidCountryMultiplierOverrides": {
      "MY": 2.0,
      "SG": 1.8,
      "HK": 0.8
    }
  }
}
```

**Key Fields:**

- `category`: `"MARKETING"`. **Max price applies to this category only.**
- `optimizationSpec.bidAmount`: the max price per 1,000 delivered messages, in the smallest unit of the channel's billing currency. The value must be greater than `0`. In this example, `600000` is Rp600 per message.
- `optimizationSpec.bidCountryMultiplierOverrides`: optional. A map of country code to multiplier, where each value must be greater than `0` and at most `10`. This example leaves Indonesia out, so Indonesia uses `1.0`.

For the full template request, see the [Add WhatsApp template API reference](/connect/reference/add-whatsapp-template).

<!-- NEEDS SOURCE: whether and how the 8x8 API or the 8x8 Connect portal updates the max price of an existing template. -->

### Reading a Template's Max Price

The template list returns each template with all of its fields, and a template with a max price also has an `optimizationSpec` object that you can use to confirm the max price of a template.

**Endpoint:**

```http
GET https://chatapps.8x8.com/api/v1/accounts/{accountId}/channels/{channelId}/templates
```

**Path Parameters:**

- `{accountId}`: the ID of your account.
- `{channelId}`: the ID of the WhatsApp channel.

**Example Response: Template with a Max Price of Rp600 and Country Multipliers**

```json
{
  "templates": [
    {
      "channelId": "ec36a867-3dd4-e911-814a-02d85f55fce8",
      "channelName": "My WhatsApp instance",
      "templateName": "template_name",
      "language": "en_US",
      "languageName": "English (US)",
      "components": [
        {
          "type": "BODY",
          "text": "Template text."
        }
      ],
      "category": "MARKETING",
      "categoryName": "Marketing",
      "status": "APPROVED",
      "statusName": "Approved",
      "createdAt": "2026-12-01T02:10:15.00Z",
      "updatedAt": "2026-12-01T02:10:15.00Z",
      "optimizationSpec": {
        "bidAmount": 600000,
        "bidCountryMultiplierOverrides": {
          "MY": 2.0,
          "SG": 1.8,
          "HK": 0.8
        }
      }
    }
  ]
}
```

**Key Fields:**

- `optimizationSpec`: the max price of the template, and it is absent when the template uses the standard rate.
- `optimizationSpec.bidAmount`: the max price per 1,000 delivered messages.
- `optimizationSpec.bidCountryMultiplierOverrides`: the country multipliers, keyed by country code.

> **Note**
>
> A price you changed in the last hour may not show yet, because the value can lag by up to one hour. For a description of every field, see the [Get WhatsApp templates API reference](/connect/reference/get-whatsapp-templates).

### Sending a Max Price Template

Send the template with the standard Send Message endpoint. **The request does not change, except for one optional object: `content.template.bidSpec`.**

**Endpoint:**

```http
POST https://chatapps.8x8.com/api/v1/subaccounts/{subAccountId}/messages
```

**Path Parameters:**

- `{subAccountId}`: the ID of your subaccount.

**Example Request: Malaysia Message with a Per-Message Multiplier of 1.2**

```json
{
  "user": {
    "msisdn": "+60123456789"
  },
  "type": "template",
  "content": {
    "template": {
      "name": "template_name",
      "language": "en_US",
      "components": [],
      "bidSpec": {
        "perMessageBidMultiplier": 1.2
      }
    }
  }
}
```

**Key Fields:**

- `user.msisdn`: the recipient's phone number. **Max price templates need a phone number.** Do not send to `channelUserId` only.
- `content.template.bidSpec.perMessageBidMultiplier`: optional. A number greater than `0` that multiplies the template max price for this message, with a default of `1.0`.

For this message, the max price is `600000 / 1000 × 2.0 × 1.2`, which is Rp1,440.

The Send Message Batch endpoint accepts the same `bidSpec` object. See the [Send message](/connect/reference/send-message) and [Send message batch](/connect/reference/send-message-many) API references.

### Delivery Receipts

Delivery receipts for max price templates follow the standard [format for outbound Chat Apps](/connect/docs/delivery-receipts-for-outbound-chatapps#whatsapp-max-priced-template-delivered). **You need delivery receipt version 9 to see the price.**

**Example Payload: Delivered Receipt for the Malaysia Message (DR v9)**

```json
{
  "version": 9,
  "namespace": "ChatApps",
  "eventType": "outbound_message_status_changed",
  "description": "ChatApps outbound message delivery receipt",
  "payload": {
    "umid": "<UNIQUE_MESSAGE_ID>",
    "batchId": "<BATCH_ID>",
    "clientMessageId": "<YOUR_MESSAGE_ID>",
    "clientBatchId": "<YOUR_BATCH_ID>",
    "subAccountId": "<SUBACCOUNT_ID>",
    "channel": "whatsapp",
    "user": {
      "msisdn": "<USER_PHONE_NUMBER>",
      "channelUserId": "<WHATSAPP_BSUID>"
    },
    "status": {
      "state": "delivered",
      "detail": "delivered_to_recipient",
      "timestamp": "2026-12-01T03:14:22.00Z"
    },
    "whatsapp": {
      "pricingCategory": "marketing_lite_dynamic",
      "templateId": "1281032340757288",
      "price": 1215,
      "currency": "IDR"
    }
  }
}
```

**Key Fields:**

- `whatsapp.pricingCategory`: `"marketing_lite_dynamic"` for a template with a max price.
- `whatsapp.price`: the price WhatsApp reports for the message, as a JSON number, and in this example Rp1,215 is below the max price of Rp1,440. **The price is in the currency's base unit for one message, not in the smallest unit for 1,000 messages.** 8x8 keeps the precision that WhatsApp reports and omits trailing zeros, so a price of €0.060 arrives as `0.06`.
- `whatsapp.currency`: the three-letter ISO 4217 code of `price`, and it is always present with `price`.

**When the Price Appears**

- `price` and `currency` appear only on the `delivered_to_recipient` and `read` receipts.
- The earlier `queued` and `delivered_to_operator` receipts do not carry them.
- A message that is not delivered has no price.

<!-- UNCONFIRMED: Meta documents the cost on both the delivered and the read events. That the two events carry the same charge for one message comes from internal live tests, not from Meta's docs. Confirm with engineering before publishing the advice to count one charge for each umid. -->

Count one charge for each `umid`, and do not add the price from the `delivered_to_recipient` receipt and the `read` receipt of the same message.

> 📘 **Webhook Version**
>
> The `price` and `currency` fields are available in delivery receipt version 9, so if your account still uses the deprecated Wavecell webhook format, see the [Webhook Migration Guide](/connect/docs/webhook-migration-guide).

### Message Details

Use the Retrieve Message Details endpoint to read the price of a message after delivery, which helps when you missed a webhook.

**Endpoint:**

```http
GET https://chatapps.8x8.com/api/v1/subaccounts/{subAccountId}/messages/{umid}
```

**Path Parameters:**

- `{subAccountId}`: the ID of the subaccount that sent the message.
- `{umid}`: the unique message ID that 8x8 returned when you sent the message.

**Example Response: Malaysia Message**

```json
{
  "data": [
    {
      "umid": "<UNIQUE_MESSAGE_ID>",
      "subAccountId": "<SUBACCOUNT_ID>",
      "channel": "WhatsApp",
      "channelId": "<CHANNEL_ID>",
      "direction": "outbound",
      "country": "MY",
      "status": {
        "state": "read",
        "timestamp": "2026-12-01T03:15:40.47Z"
      },
      "user": {
        "msisdn": "+60123xxxx",
        "channelUserId": "<WHATSAPP_BSUID>"
      },
      "contentType": "Template",
      "content": "**MASKED**",
      "createdAt": "2026-12-01T03:14:20.26Z",
      "clientMessageId": null,
      "clientBatchId": null,
      "batchId": null,
      "step": 1,
      "price": {
        "pricingCategory": "marketing_lite_dynamic",
        "total": 1215,
        "currency": "IDR"
      }
    }
  ]
}
```

**Key Fields:**

- `country`: the destination country. Meta finds the country from the recipient's phone number and applies the matching country multiplier.
- `price`: the WhatsApp price object, which is omitted when the message has no pricing category and no reported price.
- `price.pricingCategory`: `"marketing_lite_dynamic"` for a template with a max price, and 8x8 returns this field for WhatsApp messages before delivery too.
- `price.total`: the price WhatsApp reports for the message, as a JSON number in the currency's base unit. 8x8 keeps the precision that WhatsApp reports and omits trailing zeros. It is present only for max price messages that are delivered or read, and never for a subaccount that hides pricing.
- `price.currency`: the three-letter ISO 4217 code of `total`, and it is always present with `total`.

For the full response, see the [Retrieve message details API reference](/connect/reference/get-chatapps-message-details).

### Error Handling

8x8 returns max price errors in two places: a request that 8x8 rejects returns an API error code in the response, and a message that Meta does not deliver returns a delivery error code in the delivery receipt. The WhatsApp code is in `providerErrorCode`.

| 8x8 Error Code | Meta Error Code | Where It Appears | Cause | How to Fix |
| --- | --- | --- | --- | --- |
| `3066` | None | Send response | `bidSpec.perMessageBidMultiplier` is not greater than `0`. | Send a multiplier above `0`. |
| `1055` | `131061` | Delivery receipt | The template has a max price, but max price is not enabled for the subaccount. | Contact your account manager to enable max price for the subaccount. |
| `1056` | None | Delivery receipt | The currency of the WhatsApp Business Account does not match the account currency. | Contact 8x8 support. |
| `1054` | `131062` | Delivery receipt | You sent a max price template to a BSUID recipient. | Send to the recipient's `msisdn`. |
| `1057` | `131065` | Delivery receipt | You sent a max price template to a country where max price is not supported. | Send a template without a max price to this country. |
| `1058` | None | Delivery receipt | The max price of the message is above the supported maximum. | Lower `bidAmount` or the multipliers. |
| `1059` | None | Delivery receipt | 8x8 does not know the currency of the WhatsApp Business Account yet. | Contact 8x8 support. |
| `1024` | `131049` | Delivery receipt | Meta chose not to deliver the message, and this code also appears when the max price is too low for Meta to deliver the message. | Raise the max price on a later send. Meta returns this code for other reasons too, so check the template and the recipient. |
| Not listed | `131066` | Delivery receipt | Available from March 2027. Meta did not deliver the message because of template quality or price. | Improve template quality or raise the max price, though changes do not guarantee delivery. |

<!-- UNCONFIRMED: 1055 cites Meta 131061 (wrong API routing), wording says not enabled. Confirm with engineering. -->

<!-- NEEDS SOURCE: the supported maximum bidAmount that triggers 8x8 error 1058. -->

<!-- NEEDS SOURCE: the 8x8 delivery error code, if any, that maps to Meta 131066. -->

<!-- NEEDS SOURCE: the fix 8x8 support applies for errors 1056 and 1059. PR 407 defines the codes but gives no resolution. -->

> 📘 **Error Code Reference**
>
> For the complete list of codes, see [Messaging Apps Delivery Error Codes](/connect/docs/delivery-error-codes#whatsapp-error-codes) and [API Error Codes](/connect/docs/api-error-codes).

### Common Unit Mistakes

Most max price problems come from units, so use this table to find the cause.

| Symptom | Likely Cause | Solution |
| --- | --- | --- |
| The max price is 100 times below the price you expect on a two-decimal currency account. Messages may not be delivered. | You multiplied by 1,000 instead of 100,000, for example by sending **`60`** for €0.06. | Multiply the price per message by 100,000 and send **`6000`**. |
| `bidAmount` is much larger than the price per message. | `bidAmount` is per 1,000 delivered messages, in the smallest unit. | Divide `bidAmount` by **1,000** for IDR, or by **100,000** for a two-decimal currency. |
| A price level in the reach estimate looks too large. | The levels and cost bounds are **per 1,000 deliveries**. | Divide `bidAmount` and the cost bounds by 1,000. |
| The delivered price does not match `bidAmount`. | The receipt price is **per message in the currency base unit**, while `bidAmount` is **per 1,000 messages in the smallest unit**. | Convert both to the same unit before you compare them. |
| The max price for a message is higher than `bidAmount` suggests. | The country multiplier and the per-message multiplier **multiply each other**. | Calculate `bidAmount / 1000 × country multiplier × per-message multiplier` before you send. |

## Integration Checklist

Complete these before you send max price templates in production.

- [ ] **Enable max price for your subaccount.** Contact your 8x8 account manager, because without it a template with a max price fails with error `1055`.
- [ ] **Confirm the unit for your currency.** Multiply the price per message by 1,000 for a zero-decimal currency such as IDR, or by 100,000 for a two-decimal currency.
- [ ] **Run a reach estimate before you set a price.** Run a reach estimate for each target country, and compare the levels with your standard rate.
- [ ] **Set the price on the template.** Set `bidAmount` to the highest price you accept, and use `perMessageBidMultiplier` below `1` to scale a message down.
- [ ] **Check the final product of the multipliers.** Calculate the max price for each country and each message multiplier before you send.
- [ ] **Send to phone numbers only.** Keep `msisdn` in every request for a max price template.
- [ ] **Move to delivery receipt version 9.** Version 9 carries `price` and `currency`. See the [Webhook Migration Guide](/connect/docs/webhook-migration-guide).
- [ ] **Store the price from the `delivered_to_recipient` and `read` receipts once for each `umid`.** Do not add the two receipts together.
- [ ] **Handle errors `1024`, `1054`, `1055`, `1057`, `1058`, and `3066`.** Retry or change the request, and do not let the send fail without a record.
- [ ] **Wait up to one hour after a price change.** Meta needs this time to apply a new max price.
- [ ] **Ramp up gradually.** Send a small volume with a new max price template before you send at scale.

## Related Resources

**API Reference:**

- [Get WhatsApp Max Pricing Reach Estimate](/connect/reference/get-reach-estimate) - Full request and response schema for the reach estimate.
- [Add WhatsApp template](/connect/reference/add-whatsapp-template) - Full template request, including `optimizationSpec`.
- [Get WhatsApp templates](/connect/reference/get-whatsapp-templates) - Template list, including the max price of each template.
- [Send message](/connect/reference/send-message) - Full send request, including `bidSpec`.
- [Send message batch](/connect/reference/send-message-many) - Batch send request, including `bidSpec`.
- [Retrieve message details](/connect/reference/get-chatapps-message-details) - Message details, including the `price` object.

**Webhooks:**

- [Delivery Receipts for Outbound Chat Apps](/connect/docs/delivery-receipts-for-outbound-chatapps#whatsapp-max-priced-template-delivered) - Receipt fields, including `price` and `currency`.
- [Webhook Migration Guide](/connect/docs/webhook-migration-guide) - Move to the current webhook format.

**Error Codes:**

- [Messaging Apps Delivery Error Codes](/connect/docs/delivery-error-codes#whatsapp-error-codes) - Delivery codes `1054` to `1059`.
- [API Error Codes](/connect/docs/api-error-codes) - API code `3066`.

**Conceptual Foundation:**

- [Concepts & Fundamentals](./concepts-fundamentals.md) - How message categories and conversations work.
- [Message Types & Templates](./message-types-templates.md) - Marketing templates and template rules.
- [WhatsApp over 8x8 API](./whatsapp-over-8x8-api.md) - Authentication, template creation, and template sends.
- [Business-Scoped User IDs](./whatsapp-business-scoped-user-ids.md) - Why max price templates need a phone number.
- [WhatsApp Business App Coexistence](./whatsapp-business-app-coexistence.md) - Max price also works on a number you use with the WhatsApp Business app.

**External:**

- [Meta: Set a max price for marketing messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/marketing-messages/pricing) - Meta's own reference.
- [Meta: WhatsApp pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) - Meta's current rate cards.

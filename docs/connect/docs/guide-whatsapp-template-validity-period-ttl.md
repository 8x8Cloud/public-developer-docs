# WhatsApp Template Validity Period (TTL)

## Configuring Validity Period for WhatsApp Templates

WhatsApp allows you to define a specific validity period or delivery window, also known **Time-To-Live (TTL)**, for **Authentication**, **Utility** and **Marketing** message templates. This determines how long WhatsApp will attempt to deliver the message to the recipient's device.

Setting an appropriate validity period is crucial for:

* **Time-sensitive messages:** Ensuring One-Time Passwords (OTPs), notifications or critical alerts aren't delivered after they become irrelevant.
* **Coordinating fallback strategies:** Triggering alternative channels (like SMS, email, or voice) only *after* the WhatsApp message validity period has expired, preventing duplicate messages.

You set the validity period when you create a template, in Connect or through the API. Neither can edit a template after it is created, so to change the validity period of an existing template you use WhatsApp Manager in Meta Business Suite.

---

> 👍
>
> Refer to [Messaging Apps fallback management guide](/connect/reference/chatapps-fallback-management) to ensure your message delivery orchestration align with the WhatsApp template validity period, preventing duplicated messages
>
>

### TTL Defaults, Ranges, and Compatibility

The ability to customize Time-To-Live (TTL), the specific ranges allowed, and the default behavior depend on the template type and potentially the API being used:

| Feature                | Authentication             | Utility                | Marketing                        |
| :--------------------- | :------------------------- | :--------------------- | :------------------------------- |
| **Default TTL**        | 10 minutes                 | 30 days                | 30 days                          |
| **Compatibility**      | Cloud API + On-Premise API | Cloud API only         | Marketing Messages (MM) Lite API |
| **Customizable Range** | 30 seconds to 15 minutes   | 30 seconds to 12 hours | 12 hours to 30 days              |

*Note: A custom TTL matters most for **Authentication** and **Utility** templates, where time-sensitive delivery and fallback orchestration depend on it.*

---

### Setting the Validity Period When You Create a Template

The validity period is optional. If you don't set one, WhatsApp applies the default for the template's category, listed in the table above.

#### In Connect

1. Open the WhatsApp templates page and click **Create new template**. See [Creating Templates](/connect/docs/whatsapp-templates-management#creating-templates).
2. Fill in the template as usual. The **Message validity period** setting is after **Footer**.
3. Turn on **Set a custom validity period**.
4. Enter a whole number and choose a unit. The form shows the range allowed for the category you picked.
5. Submit the template for approval.

To create a template like an existing one but with a different validity period, duplicate the template, change the period, and submit the copy for approval. A duplicate starts with the original template's validity period.

#### Through the API

Send `message_send_ttl_seconds` in the [Add WhatsApp template](/connect/reference/add-whatsapp-template) request. The value is in seconds and must be within the category's range. For Authentication and Utility templates, `-1` sets 30 days. If you omit the field, WhatsApp applies the default.

---

### Changing the Validity Period of an Existing Template

Connect and the API cannot edit a template after it is created. To change the validity period of an existing template, use WhatsApp Manager in Meta Business Suite.

#### Prerequisites

* Access to [Meta Business Suite](https://business.facebook.com/latest/settings/) with appropriate permissions for your WhatsApp Business Account.
* An existing, approved WhatsApp template created through 8x8 ([API](/connect/reference/add-whatsapp-template) or [Connect](/connect/docs/whatsapp-templates-management#creating-templates)).

#### Steps

1. Log in to [Meta Business Suite](https://business.facebook.com/latest/settings/).
2. Navigate to **WhatsApp accounts** from the left-hand menu and select the relevant WhatsApp account.

![image](../images/d884e58ee928e9d74b52b644d28a9109fc3e931a95335f57164c362e50948be7-image.png)
3. Click the **WhatsApp Manager** button, usually located on the right side of the screen.
4. In the WhatsApp Manager interface, select **Message templates** from the left-hand navigation panel.  

![image](../images/f0e373550e092bdeb1785dc472836f74438411e34d860687b9a041ba16e2ae13-image.png)
5. Locate the specific template you wish to configure. Click on the template name or an associated 'Edit' button.  

![image](../images/7a1fae0359ae0a3ed2a7de28018abba9139a1fa3c929cb819c1189db8fbe4c52-image.png)
6. On the template editing screen, scroll towards the bottom to find the **Message validity period**
7. Adjust the value in the input field to your desired TTL. You can typically specify the duration in seconds, minutes, hours, or days.  

![image](../images/c2d8279519f731a7d15266581c48ccfe57e5184dc1fc24487d9754c832f379ff-image.png)

>
> **Tip:** Consider the nature of your message. OTPs often require a short TTL (e.g., 5-15 minutes), while appointment reminders might allow for a longer TTL (e.g., several hours before you fall back to making a phone call).
>
>
>
8. After setting the desired validity period, ensure you save your changes by clicking **Submit**.

---

### Important Considerations

* **Manage Fallbacks & User Preferences:** For the best user experience and to manage expectations, consider allowing users to select their preferred communication channel (e.g., WhatsApp, SMS, Email) during signup or within profile settings. If you *do* implement automated fallback channels, ensure your logic triggers them **only after** the specified validity period has passed (and no delivery status webhook received) to avoid sending duplicate messages across channels.
* **Default TTL:** If not explicitly set, WhatsApp applies the default validity period listed in the table above.

By carefully configuring the TTL for your templates, you gain finer control over message delivery timelines and can better orchestrate multi-channel communication strategies.

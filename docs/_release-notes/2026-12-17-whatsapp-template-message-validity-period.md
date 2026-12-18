---
date: 2026-12-17
products: ["Connect"]
channel: "WhatsApp"
changeType: Added
title: "Set a WhatsApp template's message validity period in Connect"
---

You can now set a message validity period when you create a WhatsApp template in Connect. If WhatsApp cannot deliver a message within this period, it stops trying and drops the message. The setting is off by default, and the WhatsApp default applies. When you turn it on, the allowed range depends on the category: 30 seconds to 15 minutes for Authentication, 30 seconds to 12 hours for Utility, and 12 hours to 30 days for Marketing. Duplicating a template copies its validity period.

The [WhatsApp templates management](/connect/docs/whatsapp-templates-management#creating-templates) page and the [WhatsApp Template Validity Period (TTL)](/connect/docs/guide-whatsapp-template-validity-period-ttl) guide now describe the setting, along with the `message_send_ttl_seconds` API field.

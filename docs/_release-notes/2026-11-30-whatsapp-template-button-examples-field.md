---
date: 2026-11-30
products: ["Connect"]
channel: "WhatsApp"
changeType: Fixed
title: "Correct button field names in the WhatsApp template API reference"
---

The [Add WhatsApp template](/connect/reference/add-whatsapp-template) reference listed the button example field as `example`. The API reads `examples`, so a button sent with `example` loses its example value, and a template can be rejected for that. The [Get WhatsApp templates](/connect/reference/get-whatsapp-templates) reference now also shows the button fields the API actually returns.

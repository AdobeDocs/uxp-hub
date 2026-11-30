---
title: Transition APIs
description: "Desktop APIs that help UXP plugins and CEP extensions associate consolidated Connected Enterprise user IDs with previous IDs."
keywords:
  - Connected Enterprise
  - Transition API
  - userInfo.identity
  - legacyIds
  - UXP
  - CEP
contributors:
  - https://github.com/karan0207
---

# Transition APIs

Adobe is introducing desktop APIs that return a user's current ID together with the IDs that were consolidated into it, so your plugin can keep recognizing users across the transition.

<InlineAlert variant="info" slots="heading, text" />

#### Coming soon

Full API details for UXP plugins and CEP extensions will be published here when they are available. Until then, follow the steps in [User ID Changes](../user-id-changes/index.md#what-to-do-now).

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** the UXP v9.5.0 changelog announces userInfo.identity() with userId, legacyIds, and userinfochanged. Confirm the final contract before documenting it.

## API overview

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** what the API returns, how current and legacy IDs relate, and change notifications.

## UXP

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** API reference link, required manifest permission, and sample code.

## CEP and ExtendScript

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** API reference link and sample code.

## Availability

| Host application | UXP | CEP / ExtendScript |
| --- | --- | --- |
| Photoshop | To be announced | To be announced |
| InDesign | To be announced | To be announced |
| Premiere | To be announced | To be announced |
| Illustrator | To be announced | To be announced |
| After Effects | To be announced | To be announced |
| Media Encoder | To be announced | To be announced |

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** confirm the host list, minimum versions, and timeline per platform.

## Migration scenarios

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** worked examples for licensing, analytics, and account linking.

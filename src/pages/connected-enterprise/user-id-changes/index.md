---
title: User ID Changes
description: "Audit Adobe user IDs in UXP and CEP plugins before enterprise profile consolidation changes the IDs used for licenses and customer data."
keywords:
  - Connected Enterprise
  - User ID
  - userInfo
  - GUID
  - Licensing
  - Analytics
contributors:
  - https://github.com/karan0207
---

# User ID Changes

If your desktop plugin uses an Adobe user ID as a key, a participating enterprise customer's profile consolidation may cause the same person to appear under a different ID. Audit that dependency before changing your licensing or customer records.

## What can happen

One enterprise user may have had a profile in each organization they belonged to. Those profiles could have different IDs. When the profiles are consolidated, the user ID exposed to a plugin may become a new ID, while your service still has records stored under one or more previous IDs.

For example, a user with a license stored under an earlier ID may appear unlicensed after the transition, even though their purchase has not disappeared. A person previously represented by two profiles may also appear twice in historical analytics. **Do not ask that customer to buy the plugin again** just because your ID lookup fails.

Not every enterprise user transitions at the same time. An unchanged ID or a missing list of previous IDs does not establish whether a user has been or will be consolidated.

## Find identity-dependent features

Search both your plugin and any service it calls for places that store, compare, or transmit Adobe user IDs:

| Feature | What to check |
| --- | --- |
| Licensing and entitlements | Is access granted by comparing the current Adobe ID with an ID stored when the user purchased or activated the plugin? |
| Subscriptions and payment tracking | Is a payment or subscription record keyed only by that ID? |
| Account linking and per-user data | Does the ID link an Adobe profile to an account, settings, or content in your service? |
| Analytics | Could one person appear under multiple IDs before consolidation and a new ID afterward? |

## Identify the API you use

| Platform | Existing identifier source | What to verify |
| --- | --- | --- |
| UXP | [`require('uxp').userInfo.userId()`](../../uxp-api/reference-js/modules/uxp/user-information/user-info.md) | Access requires the `enableUserInfo` manifest permission. Note where you store the returned value. |
| InDesign DOM | [`app.userGuid` and `app.userAdobeId`](https://developer.adobe.com/indesign/uxp/dom/api/a/application/) | These are host-specific properties. Check which value your code actually stores; do not assume it matches a UXP or CEP ID. |
| CEP / ExtendScript | Your extension's host-specific identity source | Inventory its actual API and stored value. A confirmed cross-host transition API reference is not yet available here. |

Do not treat the [Express add-on `identity()` method](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info) as a desktop API. Express, UXP, and CEP have different SDKs and may expose different ID values.

## Prepare a safe migration

1. **Inventory stored IDs.** Record which API produced each ID and which organization or customer record it belongs to. Avoid assuming that values from different SDKs or host apps are interchangeable.
2. **Trace the dependency.** Identify every license, entitlement, account link, subscription, and report whose lookup depends on the ID.
3. **Preserve existing records.** Plan to associate a verified current ID with the appropriate historical record rather than replacing or deleting the old record during a failed lookup.
4. **Handle ambiguous matches.** If previous IDs point to different accounts or purchases, resolve the conflict through your established support and authorization process rather than combining records automatically.
5. **Use the documented transition API when supported.** Check [Transition APIs](../transition-apis/index.md) and its host availability before writing code that relies on historical IDs.

<InlineAlert variant="warning" slots="heading, text" />

#### An ID is not a migration flag

Do not infer whether a profile was consolidated from an unchanged ID or an empty list of previous IDs. A person may not yet be in the rollout, or historical IDs may not be available in their host. Test the behavior your plugin needs instead of guessing the customer's rollout status.

For a step-by-step readiness checklist and support guidance, see [Recommended Actions](../recommended-actions/index.md).

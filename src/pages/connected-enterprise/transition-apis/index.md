---
title: Transition APIs
description: "What is documented about Connected Enterprise identity APIs for UXP and CEP, what is not yet confirmed, and how to plan a safe migration."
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

Transition APIs are intended to help a desktop plugin recognize an enterprise user after their profiles have been consolidated. Before implementing one, check that its contract and availability are documented for the specific host application your plugin supports.

## What is documented today

The [UXP 9.5 changelog](../../uxp-api/changelog.md#uxp-v950) announces `userInfo.identity()`. It says the method exposes a hashed current `userId` and `legacyIds` and mentions `userinfochanged` notifications. It also says **legacy ID availability depends on host integration**.

The linked [UXP userInfo reference](../../uxp-api/reference-js/modules/uxp/user-information/user-info.md) currently documents `userId()` but does not yet describe the new method's signature, return behavior, permissions, or event subscription. The [host-version table](../../uxp-api/versions.md#applications-integrated-with-uxp) does not yet list a host with UXP 9.5. **An entry in the UXP changelog alone does not establish that the API is usable in your installed host.**

For CEP / ExtendScript, Adobe's [Connected Enterprise announcement](https://blog.developer.adobe.com/en/publish/2026/09/introducing-connected-enterprise-helping-enterprise-users-access-adobe-products-and-services-more-seamlessly) says a corresponding desktop API is planned. That announcement is not an API reference or a release notice.

<InlineAlert variant="warning" slots="heading, text" />

#### Check your host before adopting a new API

Do not copy Express add-on `identity()` code into a UXP or CEP plugin, or assume `identity()` is present in every host. Confirm the desktop API reference, required permissions, and your host's minimum supported version first. Do not remove an existing `userId()` integration based on Express's deprecation schedule; that schedule applies to the Express add-on SDK.

## How to plan the migration

Once your host's transition API is documented and available:

1. Read the current user ID and any previous IDs the documented API provides. Treat the current ID as the active lookup key, without assuming previous IDs will always be returned.
2. Look for an existing account or license under the current ID, then under verified previous IDs if the first lookup fails.
3. Before linking a match, confirm it belongs to the authenticated customer and organization. Do not automatically combine two records with conflicting owners, purchases, or entitlements.
4. Associate the historical record with the current ID without destroying the earlier mapping. Make repeated lookups and migration attempts safe to retry.
5. If your plugin caches an ID, account for identity changes during a session using the behavior specified in your platform's API reference. Until then, provide a support path for customers whose license or data is not recognized.

### Example: an existing license

An enterprise customer has a license under a previous profile ID. After consolidation, your plugin receives a different current ID and a lookup under that ID finds no license. If the supported desktop API returns the previous ID, verify the customer's purchase and organization, then associate the current ID with that **existing license**. Keep the historical record so retries and support investigations remain possible. If two previous IDs point to conflicting purchases or owners, ask for a human review rather than merging them automatically.

The same principle applies to account linking and analytics: preserve the historical association while you establish the current one. See [User ID Changes](../user-id-changes/index.md) for the audit to complete now, and [Marketplace and Licensing](../marketplace-and-licensing/index.md) for licensing considerations.

## Platform-specific next steps

| Platform | What to check before implementation |
| --- | --- |
| UXP | The [userInfo reference](../../uxp-api/reference-js/modules/uxp/user-information/user-info.md) for the finalized `identity()` contract, and the [host-version table](../../uxp-api/versions.md#applications-integrated-with-uxp) for the app version you support. |
| CEP / ExtendScript | Your host's published identity API reference and version requirements when Adobe releases the desktop transition API. Do not assume it returns the same ID values or uses the same syntax as UXP. |
| Adobe Express add-ons | Use the separate [Express Identify Users guide](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info); its SDK and deprecation schedule do not govern desktop plugins. |

This page deliberately avoids executable desktop samples until the UXP and CEP API references specify their final contracts and host availability. The migration sequence above is planning guidance, not a substitute for those platform-specific instructions.

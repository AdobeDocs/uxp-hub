---
title: User ID Changes
description: "Understand why Adobe User IDs change under Connected Enterprise and which plugin features can be affected."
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

When Connected Enterprise consolidates an enterprise user's profiles, the Adobe User ID your plugin receives for that user changes. If your plugin or its service stores User IDs, review how it uses them.

## Why User IDs change

An enterprise user who belongs to several organizations can have a separate profile in each, and each profile has its own User ID. Connected Enterprise consolidates these profiles into one profile with a new User ID.

After consolidation, existing User ID APIs return only the new User ID. Data you stored under a previous User ID no longer matches that user.

The change applies to the user, not to an application version. Once a user's profiles are consolidated, every Adobe application they use returns the new User ID, including older versions. In host versions that do not support [`identity()`](../transition-apis/index.md), your plugin cannot retrieve the user's previous User IDs until the customer updates the host application.

If a user's profiles are consolidated again later, the user is signed out and their User IDs change again.

Only enterprise users in participating organizations are affected, and they do not all transition at the same time. Personal account users are not expected to be affected.

## What can be affected

| Use case | Possible impact |
| --- | --- |
| Licensing and entitlements | A customer with a valid license may appear unlicensed. |
| Payment and subscription tracking | Payments or subscriptions recorded under a previous User ID no longer match. |
| Account linking | A linked account may no longer be found. |
| Analytics | A user who previously appeared as several users may now appear as one new user. |

## User ID APIs

After consolidation, the UXP API returns the new User ID. Values you stored from these APIs before consolidation may no longer match.

### UXP

| API | After consolidation |
| --- | --- |
| [`require('uxp').userInfo.userId()`](../../uxp-api/reference-js/modules/uxp/user-information/user-info.md#userid) | Returns the hashed new User ID. Deprecated; use `identity()`, which also returns previous User IDs. See [User ID Migration](../transition-apis/index.md). |
| InDesign DOM [`app.userGuid` and `app.userAdobeId`](https://developer.adobe.com/indesign/uxp/dom/api/a/application/) | Host-specific user values. Review any values you store from them. |

### CEP / ExtendScript

| Application | ExtendScript API | Affected |
| --- | --- | --- |
| InDesign | `app.userGUID` | Yes |
| Illustrator | `app.userGUID` | Yes |
| Premiere Pro | `app.userGUID` | Yes |
| After Effects | `app.ccUserGuid` | Yes |
| Photoshop | None | No. Does not expose the user GUID through ExtendScript. |
| Media Encoder | None | No. Does not expose the user GUID through ExtendScript. |
| Audition | None | No. Does not expose the user GUID through ExtendScript. |

The affected ExtendScript APIs return the new GUID. They do not return previous GUIDs, so there is currently no ExtendScript API to match a stored GUID with the new one. See the CEP / ExtendScript section of [User ID Migration](../transition-apis/index.md).

Values from different APIs are not interchangeable. UXP returns a hashed User ID, while ExtendScript returns the unhashed GUID.

## Next steps

- Follow [User ID Migration](../transition-apis/index.md) to associate previous User IDs with a user's current User ID.
- Follow [Recommended Actions](../recommended-actions/index.md) to prepare your plugin and support team.

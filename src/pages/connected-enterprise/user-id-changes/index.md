---
title: User ID Changes
description: "Why enterprise user IDs may change under Connected Enterprise, which plugin features depend on them, and which desktop APIs return them."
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

User ID changes are the main developer-facing impact of Connected Enterprise.

## Why user IDs change

Before Connected Enterprise, one enterprise user could have several profiles across different organizations, each with its own user ID. Desktop APIs return the ID of the profile the user signed in with, so the same person could appear to your plugin as several users.

When a user's profiles are consolidated, the user gets a single profile with a **new user ID**. From then on, user ID APIs return the new ID instead of one of the IDs your plugin saw before. Several historical IDs can map to that one new ID.

Consolidation happens gradually, so a user's ID can change at any point during the rollout.

## Features that may be affected

Review any feature that stores or compares user IDs, including:

- **Analytics:** one person previously counted as several users may now appear as one.
- **Licensing and entitlements:** a license tied to an old ID may no longer be recognized.
- **Subscription and payment tracking:** purchase records keyed by an old ID may no longer match.
- **Account linking:** a link between an Adobe user and an account in your service may break.
- **Per-user data:** settings or content stored on your servers by user ID may appear lost.

## Desktop APIs that return user IDs

| Platform | API | Reference |
| --- | --- | --- |
| UXP | `require('uxp').userInfo.userId()` | [userInfo](../../uxp-api/reference-js/modules/uxp/user-information/user-info.md) |
| InDesign (DOM) | `app.userGuid`, `app.userAdobeId` | [InDesign Application](https://developer.adobe.com/indesign/uxp/dom/api/a/application/) |
| CEP extensions | To be documented | Placeholder |

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** add the CEP / ExtendScript user ID API reference once confirmed.

<InlineAlert variant="warning" slots="heading, text" />

#### Don't infer consolidation status

Don't try to tell whether a user has been consolidated from the ID values you receive. An unchanged ID does not mean a user won't be consolidated later.

## What to do now

1. Find every place your plugin reads a user ID, on the client and on your servers.
2. List the features that depend on it, using the categories above.
3. Decide how your service will associate a new user ID with existing records once the [Transition APIs](../transition-apis/index.md) are available.
4. Prepare your support team for enterprise customers whose license or data is not recognized.

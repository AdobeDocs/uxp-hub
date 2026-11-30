---
title: Recommended Actions
description: "A checklist for desktop plugin developers preparing for Connected Enterprise, plus answers to common questions."
keywords:
  - Connected Enterprise
  - Checklist
  - User ID
  - Enterprise support
  - FAQ
contributors:
  - https://github.com/karan0207
---

# Recommended Actions

Use this checklist if your plugin serves enterprise customers.

## Checklist

1. **Review user ID usage.** Find every place your plugin or service reads an Adobe user ID. See [User ID Changes](../user-id-changes/index.md).
2. **Identify dependent features.** Analytics, licensing, entitlements, payment and subscription tracking, and account linking are the most common.
3. **Plan for the transition APIs.** Decide how you'll associate new user IDs with existing records. See [Transition APIs](../transition-apis/index.md).
4. **Publish an update.** Release a new plugin version once your plugin supports the transition.
5. **Prepare your support team.** Expect questions from enterprise customers during the rollout.

## Supporting enterprise customers

Enterprise users may contact you during or shortly after their organization's transition. Common reports:

| What the customer sees | What to check |
| --- | --- |
| The plugin doesn't work as expected | Whether a feature depends on the user ID that changed |
| A paid plugin doesn't recognize an existing license | Whether the license is tied to a previous user ID |
| A plugin no longer appears as installed in Creative Cloud Desktop | Point the customer to the Connected Enterprise help documentation |

Ask customers not to buy your plugin again before contacting you.

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** link to the HelpX Connected Enterprise troubleshooting article for users and admins.

## FAQ

#### Will every user's ID change?

No. Only enterprise users in participating organizations whose profiles are consolidated get a new user ID. Personal-account users are not expected to be affected.

#### Do organizations go away?

No. Organizations continue to exist and remain the basis for administration, ownership, publishing, and entitlements.

#### Can I tell whether a user has been consolidated?

No. Don't infer consolidation from the ID values you receive. Use the [Transition APIs](../transition-apis/index.md) to associate current and previous IDs.

#### Does this affect Adobe Express add-ons?

Yes, but Express add-ons have their own API. See [Identify Users](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info) in the Express add-on documentation.

---
title: Recommended Actions
description: "Steps for desktop plugin developers to prepare for Connected Enterprise and support enterprise customers during the rollout."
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

Most plugins need little or no change. If your plugin serves enterprise customers, take the following steps.

## Developer checklist

1. **Review User ID usage.** Check whether your plugin or its service uses Adobe User ID APIs, and which features depend on them, such as licensing, entitlements, analytics, payment tracking, and account linking. See [User ID Changes](../user-id-changes/index.md).
2. **Migrate to `identity()` before your users are consolidated.** Consolidation can happen for any enterprise user at any time during the rollout. Follow [User ID Migration](../transition-apis/index.md), including what to do when previous User IDs are not available.
3. **Remove remaining `userId()` calls.** `userId()` logs a deprecation warning on every call, so check the console while testing your plugin.
4. **Publish an updated version** of your plugin once support is implemented.
5. **Prepare your support team** for requests from enterprise customers, including customers who use older host versions.

## Help affected customers

| Customer report | Recommended response |
| --- | --- |
| A plugin does not work as expected | Ask the customer to reinstall the plugin. If the issue continues, check whether the affected feature depends on a User ID. |
| A plugin no longer appears as installed in Creative Cloud Desktop | Ask the customer to reinstall or reacquire the plugin from the Marketplace, or to update to Creative Cloud Desktop 6.11 when it is available. |
| An existing license or saved data is not recognized | Verify the purchase through your support process and associate it with the customer's current User ID. Ask the customer **not to purchase again**. If the customer uses a host version without `identity()`, ask them to update the host application. |
| A developer cannot find a project, Publisher Profile, or listing | Check the selected organization. See [Developer Experience](../developer-experience/index.md). |

For the enterprise user and administrator experience, see [Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html).

## Common questions

#### Whose User ID changes?

Only enterprise users whose profiles are consolidated. The rollout is gradual, and personal account users are not expected to be affected.

#### What happens to organizations and Publisher Profiles?

They remain separate. Check the selected organization when publishing or managing a listing.

#### Does userId() still work?

Yes. `userId()` is deprecated and logs a warning, but it continues to return the current User ID. No removal date has been announced.

#### Do CEP extensions need a new CEP version?

No. If a host application adds an ExtendScript API that returns previous GUIDs, it ships with the host application.

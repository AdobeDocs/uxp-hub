---
title: Recommended Actions
description: "A practical checklist for desktop plugin developers preparing identity-dependent features and customer support for Connected Enterprise."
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

You do not need to rewrite every desktop plugin for Connected Enterprise. Start by finding out whether your plugin identifies enterprise users or publishes through an enterprise organization.

## Developer checklist

1. **Find your identity dependencies.** Search your UXP or CEP plugin and its server for every use of an Adobe user ID. Identify the API that produced each stored value. See [User ID Changes](../user-id-changes/index.md).
2. **Assess the impact.** List the licenses, entitlements, analytics, subscriptions, payments, account links, and customer data that depend on those IDs. If your plugin never uses an Adobe user ID, it may not need an identity migration.
3. **Prepare a continuity path.** Preserve historical records and plan to associate them with a verified current ID. Have a support process for a customer whose license or data is not recognized. Do not equate IDs from different SDKs or merge unrelated accounts.
4. **Verify desktop API availability.** Read the [Transition APIs](../transition-apis/index.md) guidance and confirm the API contract and host version before implementing or promising migration code.
5. **Test and release.** When the API is supported in the host versions you target, test unchanged and consolidated enterprise profiles, missing historical IDs, conflicting matches, and repeated migration attempts. Publish a plugin update only after it preserves access in those cases.
6. **Prepare your team.** Brief support on the rollout, update your enterprise-customer instructions, and monitor identity-dependent failures and Marketplace metrics without treating every change as lost adoption.

## Triage a customer report

Only some users in participating enterprise organizations are affected, and they may transition at different times. Ask what changed for the customer before attributing every plugin problem to Connected Enterprise.

| Customer report | What to check and do next |
| --- | --- |
| A plugin feature stops working | Check whether it reads an Adobe user ID and whether the customer is in the phased enterprise rollout. Use [User ID Changes](../user-id-changes/index.md) to investigate and support the customer. |
| An existing paid license or subscription is not recognized | Check whether it is stored under a previous ID and verify the purchase through your normal support process. Ask the customer **not to buy again**. |
| A plugin previously installed through Creative Cloud desktop no longer appears installed | Check whether the plugin still runs or only its Marketplace installation state changed. See [Creative Cloud plugin installation help](https://helpx.adobe.com/creative-cloud/apps/integration-with-other-apps/manage-plugins/install-plugins-extensions-using-creative-cloud-desktop-app.html) for installation steps and [Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html) for the account transition. Escalate unresolved paid-entitlement issues rather than asking the customer to purchase again. |
| A developer cannot find a project, Publisher Profile, or listing | Check the selected organization and permissions. See [Developer Experience](../developer-experience/index.md). |

Do not promise that updating Creative Cloud desktop to a specific version resolves a missing-plugin report unless that version is confirmed as the remedy for this issue.

## Common questions

#### Does every enterprise user's ID change?

No. The rollout is gradual and affects users whose profiles are consolidated in participating enterprise organizations. Personal-account users are generally not expected to be affected.

#### Are organizations or Publisher Profiles merged?

No. Organizations, their permissions, and their Publisher Profiles remain separate. Verify the selected organization when publishing or managing a listing.

#### Can I determine whether a user has migrated by looking at their ID?

No. An unchanged ID or an empty list of previous IDs does not establish a user's consolidation status. The rollout and availability of historical IDs vary; use only the behavior documented for your host's [transition API](../transition-apis/index.md).

#### Does the Adobe Express `userId()` deprecation apply to desktop plugins?

No. That deprecation belongs to the Express add-on SDK. UXP and CEP / ExtendScript have separate APIs and release requirements.

#### Does this affect Adobe Express add-ons?

Yes. The [Express Identify Users guide](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info) explains the Express SDK and its migration separately from these desktop-plugin guides.

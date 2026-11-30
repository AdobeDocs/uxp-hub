---
title: Marketplace and Licensing
description: "Review Marketplace ratings, metrics, and plugin licensing assumptions as enterprise user profiles are consolidated."
keywords:
  - Connected Enterprise
  - Ratings and reviews
  - Marketplace metrics
  - Licensing
  - FastSpring
  - Subscriptions
contributors:
  - https://github.com/karan0207
---

# Marketplace and Licensing

Connected Enterprise does not change the organization that owns a plugin listing. It can, however, change how the same enterprise user appears in profile-based Marketplace activity or in a third-party licensing system.

## Ratings, reviews, and metrics

Existing ratings and reviews remain associated with their plugin listings. If the same enterprise user reviewed a plugin from several profiles, only their latest review is expected to remain after consolidation. Review counts could therefore change without a new review being submitted or removed by a developer.

Popularity metrics can also shift as duplicate profile-based activity is consolidated. Rankings or visibility may fluctuate during the rollout; a count changing does not by itself prove a change in real adoption. Compare trends across the transition rather than treating a single before-and-after number as a verdict.

## Licensing depends on how you identify the customer

| Licensing path | What to check |
| --- | --- |
| Marketplace purchase handled through FastSpring | Existing FastSpring-based licensing is expected to continue without disruption. Check your own purchase and support flows before making a broader promise about every license or subscription. |
| Gumroad or another third-party system | If your system uses an Adobe user ID to find a purchase, the new ID may not match the record stored under a previous ID. |
| Custom license server or entitlement service | Check whether Adobe IDs are the sole lookup key for licenses, subscriptions, organization access, or linked accounts. |

For identity-dependent licensing, see [User ID Changes](../user-id-changes/index.md) and plan a mapping from verified previous IDs to the current ID when your host's [transition API](../transition-apis/index.md) is supported. Preserve the existing purchase record and avoid merging two accounts with different owners or entitlements automatically.

<InlineAlert variant="info" slots="heading, text" />

#### A failed license lookup is not a new purchase

If an enterprise customer reports that a paid plugin no longer recognizes their license, ask them **not to purchase it again**. Check their purchase or subscription through your existing support process, and restore access if an ID change is the cause. See [Recommended Actions](../recommended-actions/index.md) for a support checklist.

For a plugin that no longer appears as installed in Creative Cloud desktop, see [Adobe's plugin installation help](https://helpx.adobe.com/creative-cloud/apps/integration-with-other-apps/manage-plugins/install-plugins-extensions-using-creative-cloud-desktop-app.html) and [Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html) for account context. Do not assume the listing, installation state, and license recognition are the same problem.

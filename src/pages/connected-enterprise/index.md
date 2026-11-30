---
title: Connected Enterprise for Desktop Plugins
description: "Prepare UXP plugins and CEP extensions for enterprise user ID changes while keeping organization-based publishing intact."
keywords:
  - Connected Enterprise
  - Enterprise users
  - User ID
  - UXP plugins
  - CEP extensions
  - Enterprise Mesh
contributors:
  - https://github.com/karan0207
---

<Superhero slots="heading, text" variant="centered" textColor="white" background="linear-gradient(135deg, #30186E 0%, #6432C8 100%)"/>

# Connected Enterprise

If your Creative Cloud desktop plugin identifies enterprise users, Connected Enterprise may change the user IDs it receives. This section helps UXP and CEP/ExtendScript developers assess the impact and prepare without disrupting customers.

<InlineAlert variant="info" slots="heading, text" />

#### At a glance

Connected Enterprise rolls out in phases. Not all enterprise customers transition at the same time or in the same way, and personal-account users are generally not affected. Organizations and their Publisher Profiles remain separate even when a user has one profile across them. Adobe Express add-ons use a different SDK; follow the [Express identity guide](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info) for those add-ons.

## What changes

Today, one enterprise user can have separate Adobe profiles in several organizations. Each profile may have a different user ID, so a plugin can see the same person as several users. Connected Enterprise uses an **Enterprise Mesh** to bring those profiles together across connected organizations. When a user's profiles are consolidated, the user ID available to the plugin may change.

The unified profile can simplify sign-in and provide access across connected organizations. **The organizations do not merge.** They still control administration, entitlements, publishing, and ownership. Developer workflows, including the choice of organization for a listing, remain organization-based.

For the customer and administrator experience, see [Adobe's Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html).

## Does your plugin need changes?

| If your plugin... | Start with... |
| --- | --- |
| Uses an Adobe user ID for licensing, entitlements, analytics, subscriptions, or account linking | [User ID Changes](user-id-changes/index.md) and [Recommended Actions](recommended-actions/index.md) |
| Is published or managed through an enterprise organization | [Developer Experience](developer-experience/index.md) and [Marketplace and Licensing](marketplace-and-licensing/index.md) |
| Does not use Adobe user IDs and serves only personal accounts | No identity migration is expected, but review the [scope and checklist](recommended-actions/index.md) if you also support enterprise customers |

## Guides in this section

- [User ID Changes](user-id-changes/index.md) explains the identity risk, the existing desktop user ID APIs, and how to audit your integration.
- [Transition APIs](transition-apis/index.md) separates announced UXP capabilities from confirmed host support and explains what to prepare before implementation details are available.
- [Developer Experience](developer-experience/index.md) covers organization context across Developer Console, publishing, and other desktop developer surfaces.
- [Marketplace and Licensing](marketplace-and-licensing/index.md) explains which Marketplace and third-party licensing assumptions deserve a second look.
- [Recommended Actions](recommended-actions/index.md) provides a practical checklist and customer-support triage.

## Where to learn more

- [Introducing Connected Enterprise](https://blog.developer.adobe.com/en/publish/2026/09/introducing-connected-enterprise-helping-enterprise-users-access-adobe-products-and-services-more-seamlessly) explains the initiative for developers. Its desktop API availability statement reflects the date it was published; check [Transition APIs](transition-apis/index.md) for the current documentation status.
- [Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html) covers the enterprise customer and administrator experience.
- [Identify Users](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info) is the separate migration guide for Adobe Express add-ons.

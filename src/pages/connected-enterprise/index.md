---
title: Connected Enterprise for Desktop Plugins
description: "How Connected Enterprise affects UXP plugins and CEP extensions used by enterprise customers, and what desktop plugin developers should do."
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

Understand how Connected Enterprise changes enterprise user identities, and what it means for the desktop plugins your customers rely on.

<InlineAlert variant="warning" slots="text" />

**Draft:** this section is a working draft for internal review. Remove every draft note before publishing.

## What is Connected Enterprise?

Today, a user in an enterprise customer's account hierarchy can belong to several organizations and have a separate Adobe profile in each. That can mean choosing a profile at sign-in, fragmented permissions and entitlements, and extra administrative work.

Connected Enterprise introduces an **Enterprise Mesh** that brings those profiles together across connected organizations. As users transition:

- Multiple profiles can be consolidated into a single profile.
- Users no longer need to choose between profiles when they sign in.
- Access and entitlements can be aggregated across connected organizations.

Organizations themselves are not being removed. They continue to be used for administration, ownership, publishing, and entitlement management.

## Who is affected?

Connected Enterprise affects **enterprise users in participating organizations**. Users with personal Adobe accounts are not expected to be affected.

For desktop plugin developers, the impact depends on what your plugin does:

| Most likely affected | Less likely affected |
| --- | --- |
| UXP plugins and CEP extensions that use Adobe user ID APIs | Plugins used mainly by personal-account users |
| Plugins sold or licensed to enterprise customers | Plugins that never read a user ID |
| Enterprise developers who build, manage, or publish plugins through Adobe developer surfaces | |

## What changes for developers

- **User IDs:** when an enterprise user's profiles are consolidated, the user ID your plugin sees may change. See [User ID Changes](user-id-changes/index.md).
- **Transition APIs:** new APIs will help you associate a consolidated user ID with the IDs that came before it. See [Transition APIs](transition-apis/index.md).
- **Developer experience:** sign-in and access across organizations become simpler, while publishing stays organization-based. See [Developer Experience](developer-experience/index.md).
- **Marketplace and licensing:** ratings, reviews, metrics, and licensing can be affected by consolidation. See [Marketplace and Licensing](marketplace-and-licensing/index.md).

## Rollout

Connected Enterprise rolls out gradually, starting in June 2026. Not every enterprise customer transitions at the same time, so you may support customers before, during, and after their transition at once.

<InlineAlert variant="warning" slots="text" />

**Draft review note:** internal overview says June; the Express Identify Users guide says July 2026. Align the start date.

## Start here

1. Check whether your plugin uses user ID APIs. See [User ID Changes](user-id-changes/index.md).
2. Follow the [Recommended Actions](recommended-actions/index.md) checklist.
3. Point enterprise customers and administrators to the Connected Enterprise help documentation for sign-in, organization, and plugin troubleshooting.

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** add the HelpX Connected Enterprise customer documentation link once confirmed.

## Related documentation

- **Adobe Express add-ons:** see [Identify Users](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/user-info) in the Express add-on documentation.
- **Background:** [Introducing Connected Enterprise](https://blog.developer.adobe.com/en/publish/2026/09/introducing-connected-enterprise-helping-enterprise-users-access-adobe-products-and-services-more-seamlessly) on the Adobe Developers Blog.

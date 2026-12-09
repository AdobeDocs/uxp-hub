---
title: Connected Enterprise for Desktop Plugins
description: "Learn how Connected Enterprise affects enterprise users of UXP plugins and CEP extensions, and how to prepare."
keywords:
  - Connected Enterprise
  - Enterprise Mesh
  - Enterprise users
  - User ID
  - UXP plugins
  - CEP extensions
contributors:
  - https://github.com/karan0207
---

<Superhero slots="heading, text" variant="centered" textColor="white" background="linear-gradient(135deg, #30186E 0%, #6432C8 100%)"/>

# Connected Enterprise

Connected Enterprise simplifies how enterprise users are represented across organizations. Learn how it affects your desktop plugins and what to do.

## What is Connected Enterprise?

Today, an enterprise user can belong to multiple organizations and have a separate profile in each. Connected Enterprise introduces an **Enterprise Mesh** that consolidates these profiles across connected organizations. As users transition:

- They no longer choose between profiles when signing in.
- Access and entitlements can be aggregated across connected organizations.
- Their Adobe User ID changes.

**Organizations are not going away.** They continue to be used for administration, ownership, publishing, and entitlement management.

## Who is affected

Connected Enterprise affects enterprise users in participating organizations. Personal account users are not expected to be affected.

| If your plugin... | Start with |
| --- | --- |
| Uses Adobe User IDs for licensing, entitlements, analytics, payment tracking, or account linking | [User ID Changes](user-id-changes/index.md) |
| Is a CEP extension that reads the user GUID through ExtendScript | [User ID Changes](user-id-changes/index.md) |
| Is developed or published through an enterprise organization | [Developer Experience](developer-experience/index.md) |
| Is sold on the Marketplace or uses a third-party licensing system | [Marketplace and Licensing](marketplace-and-licensing/index.md) |
| Does not use Adobe User IDs | Little or no impact is expected. |

## Rollout

Connected Enterprise rolls out gradually, and not all enterprise customers transition at the same time. During the rollout, you may receive support requests from enterprise customers whose profiles have been consolidated. See [Recommended Actions](recommended-actions/index.md) to prepare.

## Learn more

- [Introducing Connected Enterprise](https://blog.developer.adobe.com/en/publish/2026/09/introducing-connected-enterprise-helping-enterprise-users-access-adobe-products-and-services-more-seamlessly) on the Adobe Developers Blog.
- [Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html) for the enterprise user and administrator experience.

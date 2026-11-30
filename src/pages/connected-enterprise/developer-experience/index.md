---
title: Developer Experience
description: "Keep the correct organization context when developing and publishing desktop plugins through Adobe developer tools under Connected Enterprise."
keywords:
  - Connected Enterprise
  - Developer Console
  - Developer Distribution
  - Publisher Profile
  - Exchange
  - Organizations
contributors:
  - https://github.com/karan0207
---

# Developer Experience

Connected Enterprise can simplify access to Adobe developer experiences across the organizations you belong to. It does **not** make those organizations interchangeable when you develop or publish a plugin.

<InlineAlert variant="info" slots="text" />

**One sign-in experience is not one publishing organization.** Your developer role, Publisher Profile, plugin listings, and publishing permissions remain tied to their organizations. Check the selected organization whenever you create, update, or submit something.

## What stays organization-specific

- **Access and roles:** membership in one organization does not grant the same developer permissions in every other organization.
- **Publisher Profiles:** each belongs to an organization, not to the unified user profile.
- **Listings:** a listing remains owned and managed in its publishing organization.
- **Entitlements:** an enterprise user may receive access across connected organizations, while the organizations still control those entitlements.

## Work in the right organization

Before a developer creates a project or publishes a new plugin version:

1. Identify the organization that owns the existing project, listing, or Publisher Profile.
2. Verify that organization is selected in the Adobe developer experience you are using. Do not rely on the profile you used to sign in as proof of the publishing context.
3. Check that you have the required developer role or publishing permission in **that** organization.
4. If an asset appears missing, check your permitted organizations before creating a replacement or moving ownership.

## Developer surfaces

| Surface | Connected Enterprise consideration |
| --- | --- |
| Developer Console | Select the organization whose projects and integrations you intend to manage. Roles and access remain organization-specific. |
| Developer Distribution | Work in the organization that owns the Publisher Profile and listing before creating, changing, or submitting a listing. See the [Developer Distribution guides](https://developer.adobe.com/developer-distribution/creative-cloud/docs/guides/) for the publishing workflow. |
| Exchange and Creative Cloud Marketplace | Check the listing's owning organization when reviewing its visibility, ownership, or publication status. A unified user profile does not transfer a listing to another organization. |
| UXP Developer Tool | Changes to sign-in or organization selection should be followed from the tool's own release guidance. Do not infer a change to listing ownership from the account shown in the tool. |

Publisher and administrator procedures belong in Adobe's [Connected Enterprise help](https://helpx.adobe.com/business/enterprise/global-admin-console/get-started/connected-enterprise.html). This section focuses on decisions a desktop plugin developer makes while developing and publishing.

## The distinction from user ID migration

The [User ID Changes](../user-id-changes/index.md) guide concerns **enterprise customers using your plugin**. An organization switcher or publishing workflow concerns **where your developer assets live**. Treat these as separate questions even when the same person is both a developer and a customer.

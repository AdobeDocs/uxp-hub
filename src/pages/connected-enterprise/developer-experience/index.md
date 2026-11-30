---
title: Developer Experience
description: "How Connected Enterprise changes Developer Console, Developer Distribution, Exchange, and UDT for enterprise plugin developers, and what stays organization-based."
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

If you build or publish plugins as part of an enterprise organization, your own developer experience changes too.

<InlineAlert variant="info" slots="text" />

**Developer workflows remain organization-based.** Connected Enterprise simplifies how you sign in and move between organizations, but what you create and publish still belongs to an organization.

## What gets simpler

- **Sign-in:** you no longer choose between profiles for different organizations.
- **Access:** you can reach every organization you have permission for from one profile.
- **Visibility:** developer assets across your permitted organizations are easier to find in one place.

## What stays the same

- Organizations are unchanged.
- Publisher Profiles remain specific to each organization.
- Listings stay owned by the organization that created them.
- Publishing workflows remain organization-based.

## Changes by surface

### Developer Console

- Developer role access applies per organization.
- Use the organization switcher to choose which organization you are working in. Check the selected organization before creating or managing projects.

<InlineAlert variant="warning" slots="text" />

**Draft review note:** confirm org-switcher and org-selection behavior against the Desktop PRD.

### Developer Distribution

- Each organization keeps its own Publisher Profile.
- Listing ownership and management stay with the organization.
- Select the correct organization before you create, update, or submit a listing.
- FastSpring integrations are not affected.

<InlineAlert variant="warning" slots="text" />

**Draft review note:** confirm the FastSpring statement with Developer Distribution.

### Exchange

- Listing visibility and ownership continue without changes.
- Review and publication workflows are unchanged.

### UXP Developer Tool

<InlineAlert variant="warning" slots="text" />

**Draft placeholder:** describe any UDT sign-in or organization changes from the Desktop PRD.

## Before you publish

When you create, update, or publish a plugin, always confirm which organization is selected. Choosing the wrong organization can place a listing under a different Publisher Profile.

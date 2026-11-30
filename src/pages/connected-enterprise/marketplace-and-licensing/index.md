---
title: Marketplace and Licensing
description: "How Connected Enterprise affects plugin ratings, reviews, Marketplace metrics, and licensing for desktop plugins."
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

Profile consolidation also affects how users show up in the Creative Cloud Marketplace and in licensing systems.

## Ratings and reviews

- Existing ratings and reviews stay associated with your plugin.
- If one enterprise user rated or reviewed your plugin from several profiles, only the latest review is kept after consolidation.

## Marketplace metrics

- Popularity metrics may change as activity from duplicate profiles is consolidated.
- Rankings and visibility may fluctuate during the rollout and stabilize once consolidation completes.

These changes don't necessarily mean your plugin's adoption has changed. One person who was previously counted as several users is now counted once.

<InlineAlert variant="warning" slots="text" />

**Draft review note:** confirm the review-retention rule and metrics behavior with Marketplace.

## Licensing and subscriptions

### Marketplace purchases through FastSpring

Existing licensing through the Marketplace's FastSpring integration is expected to continue working without disruption.

### Third-party and custom licensing

If you license your plugin through another system, such as Gumroad or your own license server, and that system uses Adobe user IDs, a consolidated user may no longer match their license.

To prepare:

1. Identify where your licensing system stores or checks Adobe user IDs.
2. Plan to associate the new user ID with the license held by any of the user's previous IDs, using the [Transition APIs](../transition-apis/index.md) when they are available.
3. Give your support team a way to restore access manually during the rollout.
4. Tell customers not to buy your plugin again if their license isn't recognized; ask them to contact you instead.

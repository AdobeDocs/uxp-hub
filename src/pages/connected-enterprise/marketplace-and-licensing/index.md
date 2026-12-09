---
title: Marketplace and Licensing
description: "Understand how Connected Enterprise affects Marketplace ratings, reviews, metrics, and plugin licensing."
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

Connected Enterprise can change Marketplace ratings, reviews, and metrics, and can affect licensing systems that rely on Adobe User IDs.

## Ratings and reviews

Existing ratings and reviews remain associated with your plugin. If an enterprise user rated or reviewed your plugin from more than one profile, only their latest review is retained.

## Marketplace metrics

Activity from a user's multiple profiles is consolidated. Popularity metrics, rankings, and visibility may fluctuate during the rollout and will stabilize once consolidation completes. These changes do not necessarily indicate a change in your plugin's adoption.

## Licensing and subscriptions

| Licensing system | Impact |
| --- | --- |
| FastSpring | Existing FastSpring-based licensing is expected to continue without disruption. |
| Third-party systems, such as Gumroad | May be affected if purchases are linked to an Adobe User ID. |
| Custom licensing systems | May be affected if licenses or subscriptions are looked up by Adobe User ID. |

If your licensing system uses Adobe User IDs, follow [User ID Migration](../transition-apis/index.md) to associate licenses stored under previous User IDs with the current User ID.

If a customer's license is not recognized, verify the purchase through your support process and ask them **not to purchase again**.

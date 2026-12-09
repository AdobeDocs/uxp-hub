---
title: User ID Migration
description: "Associate previous Adobe User IDs with a user's current User ID after Connected Enterprise profile consolidation."
keywords:
  - Connected Enterprise
  - User ID migration
  - userInfo.identity
  - legacyIds
  - UXP
  - CEP
contributors:
  - https://github.com/karan0207
---

# User ID Migration

After Connected Enterprise consolidates a user's profiles, the user gets a new Adobe User ID. Use `identity()` to get that new User ID together with the user's previous User IDs, so you can find data you stored under a previous User ID and associate it with the current one.

## UXP

UXP v9.5 adds `identity()` and the `userinfochanged` event to the `userInfo` module. `userId()` is deprecated.

<InlineAlert variant="info" slots="text" />

These APIs are not yet documented in the UXP API reference. This page describes them until that reference is published.

Availability depends on the host application's UXP version and its identity integration. Confirm support in each host your plugin targets. To check which UXP version a host application includes, run the application and open it under **Connected Apps** in the [UXP Developer Tool (UDT)](../../guides/how-to/udt-deep-dive/index.md).

Migrate to `identity()` before your users are consolidated, so your plugin can match their records when the change happens.

### How to migrate

Read the user's identity in your plugin:

```js
const { userId, legacyIds } = require("uxp").userInfo.identity();

// userId is always the canonical user ID. Use it as your key going forward.

// legacyIds contains any previously-known IDs that have been consolidated into this identity.
// If your storage has a record filed under one of these IDs, it belongs to the same user.
```

Then, on your service:

1. Look up the user by `userId`. If you find a record, no migration is needed.
2. If not, look up each ID in `legacyIds`. A record filed under one of these IDs belongs to the same user, so associate it with `userId`.

Previous User IDs are hashed the same way as User IDs from `userId()`, so you can match them directly against IDs you already stored.

Make the migration safe to repeat.

### When previous User IDs are not available

An empty `legacyIds` means previous User IDs are unknown, not that the user has none. It can be empty when:

- The user's profiles have not been consolidated.
- The account has no previous profiles.
- The host has not supplied previous User IDs, for example when the user is offline and the host has no stored copy.

Read `identity()` again, or listen for `userinfochanged`, so the migration can complete once the host supplies previous User IDs.

### Older host applications

Consolidation applies to a user across all their Adobe applications, regardless of host version. In host versions without `identity()`, `userId()` returns the new User ID and there is no API to retrieve previous User IDs. Previous User IDs are available only after the customer updates to a host version that supports `identity()`.

### API details

| API | Description |
| --- | --- |
| `identity()` | Returns an object with `userId` (`string`), the current User ID, and `legacyIds` (`string[]`), the previous User IDs consolidated into it. |
| `userinfochanged` | Event dispatched on `userInfo` when the signed-in identity changes, including when previous User IDs become available. The event has `userId` and `legacyIds` properties with the same meaning as in `identity()`. It is not dispatched when the identity is unchanged. |
| `userId()` | Deprecated. Still returns the current User ID, and logs a deprecation warning on every call. No removal date has been announced. |

Listen for changes with `userInfo.addEventListener("userinfochanged", handler)` or by assigning `userInfo.onuserinfochanged`. Reads from `identity()` and `userId()` always reflect the current signed-in user.

Once populated, `legacyIds` stays the same until the user's profiles are consolidated again. A later consolidation signs the user out and replaces both values.

## CEP / ExtendScript

CEP extensions that read the user GUID through ExtendScript are affected separately from UXP. After consolidation, `app.userGUID` in InDesign, Illustrator, and Premiere Pro, and `app.ccUserGuid` in After Effects, return the new GUID. A GUID you stored before consolidation no longer matches. See [User ID Changes](../user-id-changes/index.md#user-id-apis) for the full list of applications.

There is currently no ExtendScript API that returns previous GUIDs. If a host application adds one, it ships with the host application, not with a new CEP version.

ExtendScript returns unhashed GUIDs, so do not compare them directly with hashed UXP User IDs.

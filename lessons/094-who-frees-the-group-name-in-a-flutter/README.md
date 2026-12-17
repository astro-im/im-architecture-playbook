# Who frees the group name in a Flutter FFI snapshot?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Who frees the group name in a Flutter FFI snapshot?](./assets/cover-16x9.jpg)

Reopen a chat app offline and the first screen shows a group ID. The name appears only after a new message arrives. The local database already held the name, but the original callback delivered just an ID, unread count and time. A subscription to future changes cannot reconstruct fields that it has never delivered. The first screen needs a query, and the binding needs to know how long the result will live.

**TL;DR** Treat the native page as a single allocation from the binding's perspective. Copy all required Dart values before calling the matching page deallocator.

## Make the page the ownership unit

AstroIM's native SDK exposes `im_sdk_list_conversation_snapshots_async` for reading the current user's local store. Each row can carry a name, conversation type, pinned status, unread count and an optional preview. One page supplies enough information to render the initial list without a network lookup for every group.

The native layer allocates the page so it survives asynchronous dispatch. In the callback, the Dart binding copies the IDs, names and other values it will use into Dart objects. Once copying is complete, it calls `im_sdk_free_conversation_snapshot_page` exactly once for that page. The rows and their nested strings share its lifetime. Holding a native string pointer until the next frame would outlive the allocation. A separately returned error buffer uses its own release function.

![Ownership of a native snapshot page and its nested strings](./assets/diagram-1.png)

## Three results deserve three checks

| Result | What the binding owns | Screen behavior |
| --- | --- | --- |
| Populated page | Copy values and release the page once | Render the snapshot, respecting newer changes |
| Open but empty store | Release the valid, zero-row page | Show the empty state |
| Failed or cancelled query | No page on this failure path. Release any independent error buffer | Handle the failure or cancellation |

One subtle case is a perfectly valid page that is no longer useful. The user might have switched accounts before it arrived. Discarding its contents for display still requires releasing the allocation. An update for the same account can also arrive before the initial snapshot. Check versions before allowing the older row to replace the newer one.

For a regression, seed a named group, recreate the client offline and issue the query without delivering any new message. Also destroy the client or switch accounts during an outstanding request. Local FFI verification covered the native boundary. A phone cold start remains a separate check that the correct name actually reaches the first screen.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

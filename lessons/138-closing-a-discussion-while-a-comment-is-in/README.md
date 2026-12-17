# Closing a discussion while a comment is in flight

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![Closing a discussion while a comment is in flight](./assets/cover-16x9.jpg)

A moderator closes a discussion just as a member taps Post on a slow connection. A different member leaves the channel, then tries to remove the same discussion from their bookmarks. These actions can all involve one post ID while changing three different things: the comments stored under the post, a pending notification and a relationship owned by a user.

## Let the database establish the order of writes

In AstroIM's P04 PostgreSQL acceptance case, the close operation gets the write position first and the comment waits. After closure commits, the waiting comment resumes and is rejected. Inspect both the comment rows and the counter. An unchanged count would be misleading if a stray comment row still existed. Checking whether the composer was open when the member pressed Post cannot establish the order in which the service committed the operations.

Now consider a comment successfully committed on another person's post. The write leaves an event waiting for delivery. It omits the comment body. By the time delivery runs, the post may have been deleted. The notification can be discarded in that case while the earlier comment commit stands. Handling the same event again should avoid a second visible side effect. Clicking an older notification also needs a fresh availability check before the client displays the target.

![Database ordering for close and comment, delayed notifications and bookmark cleanup](./assets/diagram-1.png)

## Let the former member clean up their own bookmark

A bookmark belongs to a user even when that user can no longer read its target. The cleanup operation covered by P13 marks the user's own bookmark relationship as deleted. It can do that without loading the post or returning any part of its body. Making successful cleanup depend on reading the target first would leave former members with an item they could never remove.

A test account can bookmark a post while authorized, lose channel access and then remove that bookmark. Inspect the relation, confirm that another member's bookmark survives and try reading the original post again. Cleanup should leave the original read denial intact. The same principle helps explain why opening an old notification is a different operation from dismissing a personal reference.

P04, P12 and P13 cover specific database concurrency, notification governance and bookmark cases. The content-write switch remained off in the documented state. The actual broker path, the text a client preserves after a rejected comment, and the page reached from a stale notification each require end-to-end evidence before describing the feature as available to users.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

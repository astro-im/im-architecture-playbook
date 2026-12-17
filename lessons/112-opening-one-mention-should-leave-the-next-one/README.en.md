# Opening one mention should leave the next one unread

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Opening one mention should leave the next one unread](./assets-en/cover-16x9.jpg)

Two messages in the same group mention you. The earlier one asks for a document review. The later one asks about the release date. You tap the review request, land on the right message, go back, and find both entries gone. Navigation worked. Something still marked more reminders as read than you selected.

## Use two mentions from the same group

Putting the mentions in different groups would let an implementation with a group-wide update pass the test. Query two unread items with `searchAtMe` and record their distinct message IDs, the group and their positions in the conversation. Tap the earlier item. The app should open the existing conversation at the review request, using the location supplied for that message. A successful jump is observable before any change to the mention list.

Once the target is located, send its message ID to `markAtMeRead`. Check the returned `markedCount` and `failedMessageIds`, then query the list again. The release-date question should remain unread. Opening a conversation may also report the conversation's own read position through its existing interface. Using that broader update to clear the mention list could make the release-date question disappear even if the single-item write was correct.

![Locating a message, marking the selected mention and preserving unread state after a failed mark](./assets-en/diagram-1.png)

## Make a successful jump and a failed write coincide

Arrange for the mark request to fail after the conversation opens. The user should still be able to read the review request in context. Back in the mentions list, that item should remain unread so the operation can be retried. Leaving the list without opening an item should send no mark request. For a repeated tap, use the server's returned count and failure list. Subtracting one locally on every attempt can eventually erase the count for a different message.

Loading errors need equally precise treatment. Fetch a page successfully, then fail the next page. Keep the earlier entries and provide a retry. Reserve the empty state for a successful query with no records. On a client bundled with an older library that lacks the required symbols, show the feature as unavailable.

The development record covers three typed interfaces and verifies exported symbols in five bundled libraries. That establishes that clients can wire up the calls in those builds. Verification still needs a signed-in browser and cross-client checks of navigation, the server's per-message result and the unread entry the user deliberately left behind.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

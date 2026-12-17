# One read position for a phone and a desktop

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![One read position for a phone and a desktop](./assets/cover-16x9.jpg)

A user reads to message 120 on a laptop. A phone wakes up and sends the read position it recorded earlier, at message 113. If the server accepts reports in arrival order, seven messages reappear as unread. A counter has a different failure mode. Both devices can clear the same badge, and a retried subtraction can change a count twice for one reading session.

Give the server a fact it can merge. For each user and conversation, store the highest message sequence that the user has marked read. A device reports a position in that conversation; the database keeps the greater of the stored and reported positions. Receiving 113 after 120 leaves the value at 120. Receiving 120 twice produces the same result.

## Put the merge where concurrent reports meet

The ordering needs to hold when two server workers process updates at the same time. A read followed by an unconditional write leaves room for an older value to win. With a unique key on the user and conversation, a database upsert can express the merge directly:

```sql
INSERT INTO user_conv_read_state (user_id, conv_id, read_seq)
VALUES ($1, $2, $3)
ON CONFLICT (user_id, conv_id) DO UPDATE
SET read_seq = GREATEST(user_conv_read_state.read_seq, EXCLUDED.read_seq)
RETURNING read_seq;
```

The return value matters. It gives the caller the accepted position, including when another device has already moved further. A newly signed-in device can retrieve that same position instead of reconstructing a badge from earlier increments and decrements.

## Send the right position to the right devices

The client can coalesce viewport changes over a short interval. The course example uses 500 milliseconds to one second and reports the highest position the user has actually reached. Downloading a background page is not evidence that the user saw it. After the stored position advances, the service sends a small read-sync event to that user's other online devices. Each applies the same monotonic merge locally.

![Read progress shared across devices in a conversation](./assets/diagram-1.png)

A sender's read receipt answers a different question: how far has the other participant read? In a direct conversation, their read position lets the sender mark outgoing messages up to that sequence as read. Keep the peer's position separate from the local user's account-wide progress.

## Test the badge policy separately

In the simple model where every sequence step represents one countable message, the unread badge is the nonnegative difference between the latest sequence and the read position. If a conversation includes hidden events, deleted records or messages that do not count toward a badge, apply that counting policy separately. For the concurrency test, deliver reports for 120, 113 and 120 in that order. Check the persisted position, the value displayed on the phone and the value a third device receives on first login. All three should settle at 120.

---

> Originally published by the **AstroIM** engineering team · [Read on DEV.to](https://dev.to/astroim/im-reliability-05-one-read-position-for-a-phone-and-a-desktop-45d8) · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

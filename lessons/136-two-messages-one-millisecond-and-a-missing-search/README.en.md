# Two messages, one millisecond and a missing search result

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Two messages, one millisecond and a missing search result](./assets-en/cover-16x9.jpg)

Put the word “schedule” into two text channels. Give both messages the same send time and, as happens to be possible, sequence number 7 in their respective conversations. Search across the channels with a page size of one. The first page looks fine. Asking for messages strictly older than its final timestamp skips the other message. Including the same timestamp leaves the server with no way to tell which one it has already returned.

## Make ties distinguishable in the ordering

A conversation sequence identifies a position inside one conversation. It can be a useful before_seq boundary for searching a single channel. In a search spanning channels, the sequence needs its conversation ID. AstroIM's cross-channel cursor encodes a tuple of send time, conversation ID and local sequence. Two messages from different conversations can share the first and last values while remaining distinguishable in the middle.

The service uses the tuple to establish a consistent page boundary. It returns an opaque next_cursor, and the client passes that value back unchanged on the subsequent request. The client need not reconstruct a timestamp from a formatted date or extract fields from the cursor. A result also carries its channel identity and sequence, so a click can open the message in the conversation where that position makes sense.

![Cross-channel search cursor ordered by send time, conversation and sequence](./assets-en/diagram-1.png)

## Re-evaluate what the reader can see

Before searching, the service determines which text channels are currently readable by the user and considers eligible messages that have neither been deleted nor withdrawn. If there are no readable text channels, an empty page is a valid result. An invalid cursor produces a parameter error, for which the client can offer to restart the search. Combining these into one empty state would send someone debugging channel access when their search position was simply unusable.

In the two-message fixture, pass the returned cursor into page two and confirm that the two channel-and-sequence pairs appear exactly once across the pages. Then start again and revoke access to one private channel between requests. Subsequent results must reflect the current permissions. Withdrawing a message can also change which hits are available on the next request.

The tuple defines ordering for the eligible records seen by each request. It does not freeze membership, content or permissions for the duration of a search. Testing continuous writes and tuning query performance are separate exercises from proving that two equal timestamps can straddle a page boundary correctly.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

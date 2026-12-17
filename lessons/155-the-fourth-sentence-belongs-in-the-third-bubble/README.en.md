# The fourth sentence belongs in the third bubble

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The fourth sentence belongs in the third bubble](./assets-en/cover-16x9.jpg)

A meeting assistant sends four short instructions. The screen shows three bubbles. A designer sees the expected bubble count and closes the ticket. The organizer, however, never sees the last instruction asking them to confirm the meeting place. A count can be correct whether the formatter merged the final two instructions or silently discarded one.

## Keep a copy of the cleaned reply

The output pipeline produces a cleaned full text and can also produce the segments that chat will display. Those outputs serve different readers. Another feature may consume a whole response while a conversation view uses multiple bubbles to pace an exchange. A period in a filename or a numbered list item gives very little information about whether the assistant intended a new bubble.

Chat mode recognizes an agreed separator. In the existing AstroIM test, four explicitly separated pieces produce at most three display segments. The fourth piece joins the third one. Summary mode keeps the result in a single segment. Both paths can remove Markdown bold markers while preserving the text they enclosed. A meeting time written in bold must survive as a time after formatting has been cleaned.

![How cleaned model output becomes chat bubbles or a single summary](./assets-en/diagram-1.png)

## Pick an ending you can search for

Give each of the four pieces a distinct detail. The first names the meeting, the second mentions the time, the third names the organizer and the fourth reads “Please confirm the location.” Inspect the cleaned text first, then the returned segment array. The third segment must still contain the request to confirm the location. Finally inspect what the client drew. If the array contains the request but the screen lacks it, look at rendering and updates. If the cleaned text already lost it, changing the bubble layout cannot bring it back.

Content cleanup needs similarly narrow assertions. One test distinguishes a specifically prohibited expression from a general piece of style guidance. A phrase mentioned in stylistic advice can be perfectly valid content. Removing it wherever it occurs would turn a writing preference into a destructive filter.

Try the same meeting details as a summary, with the time in bold. Expect one readable block and an intact time. A separate fixture could paste the literal chat separator as ordinary content and exercise whatever escaping policy the interface supports. The existing tests cover text transformations. Delivery acknowledgments and the delay between visible bubbles need observations farther along the message path.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

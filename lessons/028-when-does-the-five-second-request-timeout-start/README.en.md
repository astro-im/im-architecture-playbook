# When does the five-second request timeout start?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![When does the five-second request timeout start?](./assets-en/cover-16x9.jpg)

At time zero, a user taps Create and the app also queues a read-only query. The connection becomes writable three seconds later. Both operations have a configured five-second budget in this example. The creation can have two seconds left while the query still gets five seconds to await its response. To interpret a timeout in the JS SDK, you need the command's replay classification and the event that started its clock.

## Measure the wait before the first write

For a non-repeatable operation that expects a response, the send coordinator records a hard deadline when the intent is created. A queued operation can expire before its first write. When the scheduler finally selects it, it computes the remaining budget against the same deadline. Starting a fresh five seconds at that point would allow a creation to execute after its caller had already stopped waiting.

Move the writable event from three seconds to six and inspect the transport. An expired creation should produce zero writes and exactly one caller result. That second assertion alone would miss a dangerous ambiguity. A client could report queue timeout and still execute the operation when the connection wakes up.

![Queue deadlines and response windows along the send path](./assets-en/diagram-1.png)

## Start the response window at the documented boundary

For an ordinary repeatable query in this path, the write attempt begins its response window. The first three seconds remain visible as queue latency. They have a different meaning from the time spent waiting for a server reply. This behavior depends on the API's classification. Calling an operation repeatable changes what the coordinator may do after a connection loss as well as the clock it uses here.

The write path registers the correlation callback and timer before calling the transport. A reply can arrive immediately in a deterministic test transport. A synchronous write failure can also end the operation before the call returns. In either case the winner must remove the callback and stop its timer.

## Check the race with one controllable clock

Record enqueue, admission to the write path, the actual write and caller settlement. Hold the queue for three seconds, then deliver a reply near each request's own deadline. Repeat with an immediate reply, a synchronous write error and a connection close. Advance time again after each case. Compare completion counts and registry size as well as elapsed duration. That trace can distinguish “never sent” from “written and waiting” even when the UI shows identical timeout text.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

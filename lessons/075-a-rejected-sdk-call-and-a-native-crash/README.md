# A rejected SDK call and a native crash need different evidence

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A rejected SDK call and a native crash need different evidence](./assets/cover-16x9.jpg)

A chat SDK returns a permission error and the screen remains interactive. On another device, the application process exits during a send. Calling both incidents an SDK error discards the first question support needs answered. Did the call return a business result, did a language exception escape, or did the operating system observe a process crash?

![Assigning collection ownership, matching build symbols and correlating real request IDs](./assets/diagram-1.png)

## Let the layer handling the result record it

For an explicit protocol rejection, the adapter knows the original business code and the operation that completed. Record the terminal result once and preserve it for the caller. If the page wraps the error to display it, reuse the diagnostic identity so the wrapper cannot manufacture a second failed send. A network write timeout may leave the operation's outcome uncertain. Keep that uncertainty distinct from a known permission denial.

The proposed AstroIM design has five error categories covering client, system, protocol, protocol business and network errors. It also records where an event occurred, which component collected it and whether it was fatal. Those fields answer separate questions. Attach a cross-service request ID only when the SDK or protocol actually supplies it. A local correlation ID can still organize device events if it is labeled as local.

## Match a crash to the build that produced it

An uncaught Dart or JavaScript exception can supply a language stack. A native crash needs the platform event, the precise build identity and symbols for that build to turn addresses into meaningful frames. Without matching symbols, preserve the available evidence and leave the cause open. Keep the diagnostic payload limited to the version, anonymous identifiers and relevant execution context.

## Use a normal exit as a control

Exercise four cases on a test build. Return a known business rejection while the page stays usable. Trigger a controlled language exception. Close a session normally and check for a late callback. Then use the platform's supported native test event with matching build symbols. Check the adapter's terminal count, the user-visible result, event receipt by the reporting platform and the quality of the symbolicated stack as separate outcomes.

The normal close should leave crash counts unchanged. The business rejection should retain its original code. Native event delivery, symbol processing and collection from a real device remain acceptance work for this design. A locally recorded test event supplies only the first piece of that evidence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

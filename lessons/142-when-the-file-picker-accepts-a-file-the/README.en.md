# When the file picker accepts a file the server will reject

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![When the file picker accepts a file the server will reject](./assets-en/cover-16x9.jpg)

A user selects a PDF in a chat window they opened this morning. By lunchtime the application has removed PDF from its permitted formats. The picker still offers the file. Across the room, a colleague with a fresh connection sees a different list. Both screens make sense once you ask when each one received the configuration.

## Follow the attachment across the policy change

The application configuration returned after connection contains the allowed extensions. Client filtering ignores case. The upload service applies its current rules to the extension in the filename. If the configured list is empty, the server returns its actual built-in list. A useful test keeps yesterday's connection open while a second client reconnects after a rule change. Try the same file on each, including an uppercase extension, and record which layer makes the decision.

For files and images, successful selection starts an upload. Only after that upload succeeds can the client submit the chat message. A file message carries its name, type and size. The sender can use the two results to explain why progress reached 100 percent but no message appeared. Location sharing follows its own path. Acquire coordinates, show the location for confirmation, then send its coordinates and name. Denying permission or cancelling that confirmation should leave the conversation untouched.

![Media types and device download preferences](./assets-en/diagram-1.png)

## Observe the same message on two devices

The recipient's Web preferences live on that device. Set image loading to Never on one browser and keep a setting that loads visible images on the other. Both should show the conversation. The first should retain a placeholder until clicked. With file auto-download enabled, rendering the same message again should produce at most one automatic download. A failed attempt still needs a manual open action.

Voice autoplay has a narrower scope. Newly arriving voice notes in the current conversation are eligible. Scrolling up through an old exchange should stay quiet. Similarly, test the conversation media list with identically named files in two groups. Each list should contain only successful messages of the requested type from its own conversation. Check that a denied request is shown as a permission failure.

Both SDKs have unit coverage for extension filtering. Delivering a changed configuration over a live connection cycle and exercising download preferences in a signed-in browser remain integration checks. Testing those with two connections exposes differences a single fresh session would miss.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

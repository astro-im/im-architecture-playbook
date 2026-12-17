# What the Save button can promise at 100 percent

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![What the Save button can promise at 100 percent](./assets-en/cover-16x9.jpg)

Download an attachment, wait for the progress bar to fill, then press Cancel in the system's save dialog. At what point should the chat have displayed “Saved”? The user left without choosing a destination. Reporting success as soon as the network request completed would send them searching for a file they never put anywhere.

## The preview owns the network request

The attachment message already contains `file_url`. The direct-chat and group-chat previews can read the bytes from that URL without asking the messaging service for another download endpoint. Validate an empty address or a non-HTTP(S) scheme before transfer. An expired URL and a connection that stays stalled for 30 seconds should both lead to an intelligible failure. That timeout applies to the connection stall. The time a person spends choosing a filename is a different matter.

Tapping the button twice during the same download should join the in-flight operation. Closing the preview should cancel an unfinished download. After a failure, leave the user in control of retrying. A cancelled save dialog deserves its own outcome too. It should leave the preview available and avoid a misleading network-error message.

![Fetching an attachment and saving it to a chosen destination](./assets-en/diagram-1.png)

## Follow the bytes through the platform boundary

On mobile the app hands the bytes to the system save component and waits for its result. On desktop the picker returns a destination path. The app still has to open that path and finish writing the bytes. A plausible failure occurs when a user confirms a filename in a directory the application cannot write to. Checking the picker's return value alone would misclassify that case as success.

Use a small attachment with known contents and repeat the save three times. Cancel the picker, choose a destination where writing fails, then choose a writable directory and rename the file. Compare the visible feedback after each run. On the last run, open the file from the chosen directory and compare its contents with the fixture. A preview that still opens from the app's cache cannot answer that question.

AstroIM's current direct-chat and group-chat pages have the open and save flows wired in. The native save dialog still needs physical-device coverage. The most informative observation there is what the operating system reports after cancellation and after it has accepted the bytes at the user's chosen destination.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

# Testing configuration isolation between two apps on the same IM service

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Testing configuration isolation between two apps on the same IM service](./assets-en/cover-16x9.jpg)

App A allows phone and email sign-in. App B allows phone sign-in only. An administrator edits A, and B suddenly shows an email option. This is a small, reproducible version of a question teams ask about hosting a hundred tenant apps on one IM service. Which app supplied the settings the client just received?

## Follow one option from storage to the SDK

The application record in this design has a client_config field. In storage, the login section represents login_methods as an array. At the SDK boundary the same setting becomes a flat login_methods field. For the two selected methods, the delivered value is PHONE,EMAIL. Reading the settings back through the management form exercises only one of those representations. Opening a client for each app exercises the projection that users actually consume.

The server selects records inside the administrator's authorized app scope. Settings for sign-in, messaging and groups belong to the app. Settings that control the management service itself have a different audience. Build the client response from the fields that the client needs. A general-purpose dump of the stored record could carry internal settings into every SDK response.

![App-scoped identity and configuration delivery to a client](./assets-en/diagram-1.png)

## Make a blank field mean one thing

The form uses an empty protected field to mean “keep the stored value.” Suppose the administrator changes A's login options and never touches a masked field. Saving the empty display value over the original would damage another setting in the same application. Test a read, an unrelated edit and a readback, confirming that the protected setting still works without exposing its contents. A genuine request to clear such a field would need an unambiguous operation.

## Put a late response in the wrong tab

Give two test apps different values and use accounts with different access scopes. Start reading A, switch the active view to B, then release A's delayed response. Read B's settings on screen, make an identifiable edit and examine both stored records. Finally fetch the SDK configuration as A and as B. These observations distinguish stale rendering, a write sent to the wrong tenant and a cache shared under an incomplete key.

Two apps with deliberately different values can reveal an isolation defect at very low load. A claim about a hundred apps also needs a workload with a stated app count, read concurrency, configuration size and update frequency. Those measurements answer the capacity question while the two-app test keeps answering the ownership question.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

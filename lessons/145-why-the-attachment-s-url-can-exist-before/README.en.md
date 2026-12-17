# Why the attachment's URL can exist before the attachment does

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why the attachment's URL can exist before the attachment does](./assets-en/cover-16x9.jpg)

Disconnect a sender just after the file service returns upload instructions. Their client may already hold a perfectly plausible file URL. If it posts that URL in the conversation now, the recipient can get a message pointing at an object that nobody ever uploaded. The moment the sender learns an address and the moment that address becomes useful are different events.

## Three responses, two services and an object store

AstroIM's file module accepts `FILE/prepareUpload`. The client describes the intended use, filename and type. The service validates these inputs and picks the storage provider for the application. Its response can include an upload endpoint, an HTTP method, required form fields or headers and an expiry time. It can also contain the file reference that will eventually belong in a chat message.

Only the uploading client needs the temporary parameters. It uses them to send the bytes straight to object storage. The chat broker can continue handling signaling and message traffic without forwarding the entire attachment. Keep the upload instructions out of the conversation. After the storage write succeeds, submit the attachment reference and its business metadata to the chat service.

![Preparing a direct upload and submitting the resulting message](./assets-en/diagram-1.png)

## Let the failure determine the retry

Suppose the prepared parameters expire while the user waits for a connection. Prepare the upload again. Suppose instead the object write succeeds and the client loses the chat acknowledgement. Retain the confirmed reference and check whether the original message was committed. Starting the entire flow again could create another object. Blindly repeating only the final submission could create another visible bubble.

Test these outcomes with a small file of known contents. Interrupt the transfer before storage confirms success and check that the receiver sees no bubble. Restore connectivity, upload the same file, then interrupt the message response. Inspect the stored message and object before retrying. Finally, have the recipient open the attachment and compare its bytes. A sender's full progress bar gives no evidence about the recipient's read permission.

The file module documents the direct-upload protocol. Object retention, handling an uploaded file with no committed message, and the time allowed to recover it depend on deployment policy. A failed chat submission is a particularly useful case for verifying those choices because there may be a perfectly healthy object to account for.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

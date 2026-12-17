# Creating app B while an administrator is still editing app A

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Creating app B while an administrator is still editing app A](./assets-en/cover-16x9.jpg)

An administrator is reviewing users in app A and creates a new test app, B, in the same console. The dialog reports success. If the console quietly switched apps during creation, the next Save could land in B. If the header switched before the server accepted the change, it could label an edit to A as an edit to B. A safe interaction needs an observable result for each of those actions.

## Track three app identifiers

The application-management requirement distinguishes creating an app, establishing who can manage it and selecting the app for the current tab. After creation, the result should identify B and make it discoverable to the authorized administrator. The header should still identify A. Business requests from that tab should still target A. The server checks the caller's authority to create an app and the applicable app-count limit.

An explicit switch introduces its own success and failure cases. If switching to B fails, keep the administrator in A, explain the failed action and permit a retry there. When it succeeds, update the selection and send subsequent requests for B. A second tab that is still working in A needs to retain its own context.

![Creating an application while preserving the administrator's active editing context](./assets-en/diagram-1.png)

## Let an old response arrive after the switch

Start a read for A and hold the response. Switch the current tab to B, confirm the new selection and then release the response from A. Does an A user appear under B's header? Make an identifiable edit and read it back in both apps. One observation exposes stale rendering. The other reveals the destination of an actual write. Recording the app target when the request starts helps explain both outcomes.

Now repeat with two test administrators whose permissions differ. Each should see only the apps within their scope. Assign distinct sample values to A and B, have the authorized administrators edit concurrently and inspect each stored result. The values make an accidental cross-app edit visible even if both requests return success.

The requirement's browser tests use a simulated API to exercise creation, a failed switch, retry and success. The project also records database isolation checks and test-site acceptance separately. A mocked response can demonstrate what the header does when a switch fails. Confirming how two real accounts' writes are stored calls for its own account-level exercise and the corresponding evidence.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

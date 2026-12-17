# The old QR code still opens a page. Is the invitation valid?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The old QR code still opens a page. Is the invitation valid?](./assets/cover-16x9.jpg)

Suppose Mira saves a screenshot of a friend's invitation, and the friend later taps Regenerate. Mira scans the old image and sees an invitation page. That observation tells us the browser can navigate to the page. To find out whether rotation worked, we need to see what happens when Mira, signed in to her own account, submits the friend request.

## Give viewing and regeneration different meanings

Opening the friend invitation screen should reuse a still-valid short code. A user might leave the screen to answer a message and return while another person is preparing to scan. Generating a new code on every visit would invalidate the image during an ordinary interruption. Explicit regeneration has a different contract. It invalidates the previous friend code and issues a replacement.

The image can outlive that change indefinitely. When someone tries to use it, the service evaluates the referenced code's current state. A valid replacement still leads into the ordinary friend-request workflow, including the recipient's privacy settings. Sending someone the link gives them an invitation entry point without granting any administrative capability.

![Friend-code regeneration and the separate group-invitation landing flow](./assets/diagram-1.png)

## Preserve the group invitation through sign-in

A group code has its own lifecycle. A signed-out reader opens the group invitation page, signs in, and should return to the preview for the same group. An existing member can continue into the conversation. A prospective member of an approval-only group can submit one application using the original code. The page needs to explain an already processed request when the user returns or taps again.

Test the two flows independently. For the friend case, keep the first screenshot, leave and reopen the invitation screen, then explicitly regenerate. Have a second test account submit a request with each image and record the service result. A device check observed reuse on reopening, rejection with the old code and success with the replacement. Comparing the pixels of the two images would tell you much less.

For groups, the recorded checks covered code validity, reissuance after expiry and a browser landing for an existing member. They do not establish that groups use the same forced rotation policy as friend invitations. Scanning a physical group QR code with the phone's system camera and following the entire journey to the target page remained a separate acceptance test.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

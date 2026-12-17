# The customer renewed. Which license is the installation using?

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![The customer renewed. Which license is the installation using?](./assets/cover-16x9.jpg)

A customer renews a self-hosted messaging subscription on Monday. On Tuesday the installed software still reports expiry. The payment receipt can settle whether the order went through. It cannot tell support what license the running process has loaded. A delivery system becomes easier to operate when support can follow an order all the way to the state the customer sees.

## Reconstruct one renewal

Start with the order reference and the subscription it created or updated. The subscription has a term and line items describing the purchased rights. Find the associated license, what it grants and how it was activated. The release identifies the program delivered to the site. Keep references and timestamps for each record so a second notification about the same payment can be reconciled against the original order.

Consider two customers on the same release. One has received a replacement license and verified it locally. The other has a renewed subscription in the ordering system and the previous license on site. They may have identical binaries and different expiry dates. A delivery record that stores just a package name and a “complete” flag collapses two very different support cases into one.

![Tracing a subscription, delivered license and installed release through handover](./assets/diagram-1.png)

An online activation may leave a corresponding activation event. An offline handover needs a receipt identifying the delivered license version and the result of local verification. Record the installed release independently. This makes it possible to upgrade a binary while leaving the purchased features alone, or to extend a term while the existing release continues running.

## Check the path to the customer's gateway

A valid license also leaves open a different question. Can a client reach the right deployment? The connection design associates an invitation code with a set of entry endpoints. The client obtains navigation information, connects to a gateway and reaches the service through it. Inspect the initial navigation result and subsequent redirects. Either can point a client away from the intended gateway. Verify that path at the actual installation.

Two controlled changes make a good handover exercise. First keep the release fixed, renew a test subscription and compare the order, subscription end date and locally verified license. Note the first place where old information remains. Then keep the license fixed and change the endpoint associated with a test invitation. Resolve the invitation again and follow the next redirect. An operator can now distinguish a stale license from an unreachable service without interpreting a successful payment as proof that either path is healthy.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

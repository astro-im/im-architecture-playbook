# A recall error should survive a language switch

> **English** | [简体中文](./README.zh-CN.md) · [← Back to Course Index](../../README.md)

![A recall error should survive a language switch](./assets/cover-16x9.jpg)

A user tries to recall a group message after the allowed time has elapsed. Change the interface from Chinese to English and repeat the operation. The explanation on screen should change. The original message should remain visible in both languages, and neither version should invite the user to retry an expired operation. A client that searches the server's prose for a familiar phrase can lose that behavior as soon as someone translates the sentence.

**TL;DR** Map the complete business code and operation to a stable reason. Localize that reason, and test the recovery action in both languages.

## Classify the full response in context

AstroIM's group recall guide gives the machine code `3044040` for a recall outside the time window. Preserve the entire value, the operation and its module when mapping it to a typed reason. Reading a few digits as an HTTP status could turn a known business refusal into a misleading “missing resource” message.

For a compatibility test, make one fixture with that documented response and another with an explicitly synthetic, unknown code. For the known case, expect an expired-window reason, the original message and no retry action. For the unknown case, explain in the current language that the operation could not complete. Preserve the machine code in redacted diagnostics. An unfamiliar business response offers no basis for restarting the connection.

![From an operation and machine code to localized feedback](./assets/diagram-1.png)

## Drive both languages with the same fixture

Render each response with both language settings. Record the classified reason, user-visible explanation and available actions. Change the server's wording while keeping the machine identifier fixed and repeat. The important comparison is whether the same known refusal continues to leave the same message in place. Reviewing two translated strings without exercising the buttons would miss half of this contract.

## Test preference storage on its own

The Web preference change applies a selected language locally and, for a signed-in user, saves the preference to the service. If the save fails, the interface keeps the local choice and reports the failure. On a later login, apply a supported server value. A missing or unsupported preference leaves the local choice intact.

That Web change was merged. Browser acceptance with a real login was still outstanding in the record. The preference change also says nothing about which error-code mappings each SDK ships. To compare implementations, run the known and unknown fixtures through each named build and record its classification and recovery behavior.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.zh-CN.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.md)

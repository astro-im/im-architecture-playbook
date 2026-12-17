# A storage test that catches a bucket you can write to but cannot clean up

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![A storage test that catches a bucket you can write to but cannot clean up](./assets-en/cover-16x9.jpg)

An administrator saves a storage configuration and receives a success message. The next picture upload fails. The form has proved that the application can store configuration fields. Whether the file service can issue temporary credentials and use the bucket requires a different experiment.

## Test the configuration on the screen

Let an authorized administrator submit the current form values for a test. Reuse the credential issuance strategy that the file service uses for client uploads. This matters when an ordinary client has a narrower grant than the identity used to manage the storage account. A successful operation under broader permissions would give the administrator an answer about the wrong identity.

Secret fields need precise handling here. On the same saved channel, a blank input can mean “use the stored value.” Changing the selected channel removes that assumption. Treat the masking characters displayed by the form as presentation, so they can never become a replacement credential. The probe uses the submitted configuration without saving it. A failure should leave the administrator on the form with a reason and the choice of what to do next.

![Credential issuance, a test write and deletion of the same object](./assets-en/diagram-1.png)

## Make cleanup part of the result

Issue the temporary credentials, write a small object under a dedicated test prefix, then delete that same object. A failed issuance, a connection failure, a refused write and a refused delete have different implications. In particular, a bucket that accepts the write but rejects deletion must fail this probe. The remaining test object gives the operator something concrete to check under the test prefix.

Use a dedicated bucket for acceptance. Run a configuration that permits both operations, a write-only configuration, and one with incorrect provider settings. Compare the reported stage with the bucket contents and the saved configuration after each run. Keep request and response bodies out of logs. A successful result needs little more than the provider, bucket and expiry information.

The recorded unit suite passed nine of nine tests. Real buckets on Alibaba Cloud, Tencent Cloud, Huawei Cloud and MinIO still need the write, delete and failure cases. Even a passing probe answers only for the credential and object operations it exercises. Checking an end user's image message or a public download domain takes a separate read through that actual path.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

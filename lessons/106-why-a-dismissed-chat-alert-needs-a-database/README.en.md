# Why a dismissed chat alert needs a database row

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![Why a dismissed chat alert needs a database row](./assets-en/cover-16x9.jpg)

A phone receives a group message in the background. Its owner swipes the alert away. A delayed copy of the same message arrives and the phone buzzes again. Clearing the notification tray did exactly what the user asked. The bug is that the application used the tray as its memory of which messages it had announced.

## Choose which path can display an alert

A chat connection can survive a switch to the background. In the local-display build, Flutter listens for a live chat message from the bundled SDK through the native bridge. A general page-change signal would also fire for unrelated updates, including changes to contacts. Once the bridge identifies a live message, the client checks whether it is in the background, whether the current user sent the message, and whether the conversation is muted. An unknown display owner suppresses the local alert.

![How a live message qualifies for a local alert and claims its display slot](./assets-en/diagram-1.png)

For an eligible event, the client first inserts a claim under a SQLite unique constraint. The key includes the environment, application, account, conversation and message. Suppose two accounts on a shared phone both receive message 17 in conversation 4. Each account should get its own decision. Two callbacks for the same account and the same event compete for one row. Only the successful claimant asks the operating system to post the notification.

## A claim has a cost

Keep that row after dismissal. It should survive a restart too. There is a price for taking the claim before calling the system API. If the app crashes between those operations, a replay finds the row and the user can miss the alert. Notification permission can also prevent display. A count of inserted rows therefore measures successful claims. It takes a separate observation to count visible alerts.

A OnePlus 6T test covered duplicate simulated, already-decrypted arrivals and a tap back to the test conversation. To repeat the check, deliver the event twice, dismiss the alert and replay it once more. Switch accounts and repeat with the same conversation and message numbers. Record both the claim and what appeared in the tray. Native bridge fixtures also exercised encrypted and decoded input shapes. Real encrypted delivery and a locked iPhone still need end-to-end checks. If visible Apple push notifications are enabled later, assign the display owner before sending. A local SQLite row cannot recall a banner the operating system has already displayed.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

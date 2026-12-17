# The contact saved correctly. Why did the next screen close?

> [简体中文](./README.md) | **English** · [← Back to Course Index](../../README.en.md)

![The contact saved correctly. Why did the next screen close?](./assets-en/cover-16x9.jpg)

Edit a note on Alice's contact, tap Save, then go back and open Bob. A delayed response arrives and pops the current route. Alice's note may have saved perfectly, yet the app has just closed Bob's page. Checking Flutter's `mounted` flag is insufficient when tabs keep their widgets alive. The widget can still exist after the user has moved somewhere else.

**TL;DR** Let the account settle its submitted edit. Give each page visit a separate lifetime for a toast, a navigation action or a widget update.

## Give the save and the feedback different owners

Once the adapter submits the edit, leaving the route does not retract it. In the migrated AstroIM Flutter contact flows, the signed-in account owns the contact adapter. A result can settle the edit against Alice's record while that account is still current. The screen owns shorter-lived effects such as a success notification or popping its own route. Losing permission to show either effect should not discard a valid domain result.

An operation captures the context at the moment the user acts. The `PageOperation` tracks the originating route, visibility and tab versions, session generation and, where appropriate, target identity. At completion, the app can decide separately whether the result applies to account state, whether the originating view may update, and whether an immediate notification or navigation is still appropriate.

![Account-owned operations and the lifetime of page effects](./assets-en/diagram-1.png)

## Returning to Alice does not renew the old prompt

Delay the save response, leave the page and come back to the same contact. The route name and target may match once again. Its visibility version has advanced. A success toast from the earlier visit can now interrupt an entirely new edit. Repeat the experiment with another kept-alive tab and with the same route targeting Bob. Assert the original contact value, the foreground target, the navigation stack and the number of notifications independently.

Switching accounts is a stronger boundary. After the session generation changes, the old result must never enter the new account's state. Even within one account, a slow list query issued before a newer write can return afterwards. Compare versions before replacing the newer contact state.

These checks apply to the Flutter entry points that use this ownership model. Testing delayed completions in a live Dart process establishes no persistence guarantee after process death. Recovery after a restart needs an SDK and storage contract of its own.

---

> Originally published by the **AstroIM** engineering team · [简体中文版](./README.md) · [AstroIM Architecture & Docs](https://astro-talk.org/) · [Course Index](../../README.en.md)

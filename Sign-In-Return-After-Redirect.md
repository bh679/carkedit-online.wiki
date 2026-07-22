[Home](Home) > Sign-In Return After Redirect

# Sign-In Return After Redirect

On mobile, signing up or in with Google from the Create Room screen now returns the player to that same screen — signed in, with their typed name and birthday intact — instead of dumping them on the main menu.

| | |
|---|---|
| **Status** | Shipped |
| **Client version** | `1.12.0000` |
| **PR** | [bh679/carkedit-online#296](https://github.com/bh679/carkedit-online/pull/296) |
| **Merged** | 2026-07-22 |

---

## The bug

Mobile Google sign-in uses Firebase `signInWithRedirect` — a full page navigation to Google and back. The return trip reloads the app from scratch, wiping all in-memory state (current screen, lobby step, typed details). The boot chain had no "returning from auth redirect" branch, so it fell through to the main menu. Desktop was unaffected (popup sign-in, no reload).

## How it works

`js/managers/auth-return.js` persists a one-shot snapshot in `sessionStorage` under `carkedit-auth-return` (tab-local, mirroring [Online Rejoin On Reload](Online-Rejoin-On-Reload)):

1. **Save** — both Google entry points (`lobbyGoogleAuth` on the Create Room screen, `signInWithGoogle` in the login modal) save `{ screen, lobbyStep, lobbyDetails }` right before starting the sign-in.
2. **Restore** — on `DOMContentLoaded` the router consumes the snapshot (read + delete, one-shot) and routes to the saved screen with the typed details re-applied. The saved game session and `?join=` deep links keep priority.
3. **Sanitize** — the snapshot is untrusted storage content: the screen is whitelisted (`online-lobby`, `join-game`, `account`, `menu`; in-game screens need a live room and are recovered by session recovery instead), and detail fields are type-coerced.
4. **Cleanup** — on the desktop popup path the page never reloads, so the stale key is cleared once the popup resolves. A failed redirect still restores the screen and surfaces the sign-in error there.

Covered by 13 unit tests in `js/managers/auth-return.test.js` (injectable storage).

## Boot guard (related fix)

Testing surfaced a latent bug: `index.html` loads `js/router.js?v=<version>` while `game-manager.js` imports `../router.js`. The two URLs are treated as different modules, so router.js was evaluated **twice** — running the whole `DOMContentLoaded` boot chain twice (the second run stomped the restored screen back to the menu, and duplicated every boot side effect and console log). The boot handler is now guarded with `window.__carkeditBooted` so only the first listener boots.

## Related

- [Require Signup to Host](Require-Signup-to-Host)
- [Online Rejoin On Reload](Online-Rejoin-On-Reload)

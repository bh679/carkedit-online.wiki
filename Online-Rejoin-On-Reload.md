[Home](Home) > Online Rejoin On Reload

# Online Rejoin On Reload

If a player accidentally reloads (or closes and re-opens) their tab during an online game, they are returned to the same room at the same phase with their hand, seat, and turn intact — no need to rejoin via the URL or re-pick a name.

| | |
|---|---|
| **Status** | Shipped |
| **Client version** | `1.07.0000` |
| **Server version** | `0.02.0012` |
| **PR** | [bh679/carkedit-online#262](https://github.com/bh679/carkedit-online/pull/262) |
| **Merged** | 2026-05-26 |

---

## How it works

On every successful `createRoom` / `joinRoom`, the client persists the Colyseus reconnection token and identity (`{ name, birthMonth, birthDay, userId }`) to `sessionStorage` under the key `carkedit:online-session`. The save fires again whenever the SDK rotates the token mid-session.

On page load, `DOMContentLoaded` checks `sessionStorage`. If a saved session is present:

1. The menu screen renders with a "Rejoining your party…" overlay.
2. `startPreload()` (card JSON + image warmup) runs — **must complete before reconnect** so the recovered phase render has `state.decks` populated.
3. `client.reconnect(token)` re-uses the seat that the server has been holding open via `allowReconnection(120s)`.
4. On success, `resyncFromRoomState()` rebuilds local state from the room snapshot (phase, current turn, hand, scores, settings) and routes to the right phase screen.
5. On failure with a clearly-gone room (`disposed` / `not found`), the fallback `joinRoom` runs against the saved code. Any other failure clears the session and drops the user to the menu.

`sessionStorage` (not `localStorage`) keeps recovery scoped to the tab so closing the tab still ends the session.

## Why preload before reconnect

The card preloader is normally kicked off by `showScreen()` when entering the lobby. Recovery skips the lobby and jumps straight to a game phase, so without an explicit await `state.decks` is empty when `serverCardToLocal()` looks up the local card by id — the lookup falls into the no-match branch and returns a minimal card without `illustrationKey`. The phase render then has no image path and falls back to the CSS-only card pattern.

Awaiting `startPreload()` before `client.reconnect()` ensures the first paint after recovery uses the real illustration. The "Rejoining your party…" overlay already covers the wait.

## Code

| File | Role |
|---|---|
| [`js/managers/session-recovery.js`](https://github.com/bh679/carkedit-online/blob/main/js/managers/session-recovery.js) | `saveSession` / `loadSession` / `clearSession` against `sessionStorage`. |
| [`js/network/client.js`](https://github.com/bh679/carkedit-online/blob/main/js/network/client.js) | Saves session on every join, exports `attemptRecover()` which does `client.reconnect()` first and only falls through to `joinRoom` when the room is gone. |
| [`js/router.js`](https://github.com/bh679/carkedit-online/blob/main/js/router.js) | `DOMContentLoaded` chains `startPreload()` → `attemptRecover()` → `resyncFromRoomState()`. `startPreload()` now returns its memoised promise so it can be awaited. |
| [`js/screens/menu.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/menu.js) | Renders the "Rejoining your party…" overlay when `state.connectionStatus === 'reconnecting'`. |

## Failure modes

| Reconnect failure | Behaviour |
|---|---|
| Token-based reconnect succeeds | Resume in place — same seat, hand, phase. |
| Reconnect fails with `disposed` / `not found` | Fall back to `joinRoom` against the saved code. If the lookup 404s, clear session and show menu. |
| Reconnect fails for any other reason | Clear session and show menu. Falling through to `joinRoom` in this case would create a phantom duplicate seat because the server still holds the original for 120s. |
| 120s `allowReconnection` window elapses before reload completes | The seat is freed; reconnect fails with a gone-room error; fallback `joinRoom` runs as a fresh join. |

## Related

- [Deployment — Required API Version](Deployment-Required-API-Version)
- [Pitch Order](Pitch-Order)

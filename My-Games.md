[Home](Home) > My Games

# My Games

The Manage Account → My Games list shows only the signed-in account's own games.

## Overview

The **Manage Account** screen has a **My Games** section listing a player's finished games. It is scoped to the signed-in account: a brand-new account starts empty, and games never bleed across accounts that share a browser.

Previously the list was read from per-browser storage plus a global games feed, so a brand-new account could show games that were played earlier on the same device by someone else. It now reflects the account, not the browser.

## How It Works

- When you are signed in, My Games loads your own games from the server: `GET /api/carkedit/games/mine` returns only games whose host is you (`host_user_id`).
- A per-account local cache (`carkedit_game_history:<uid>`, with a separate `guest` bucket when signed out) gives an instant first paint and an offline fallback. Each account reads only its own bucket, so one browser's history never crosses accounts.
- Finishing a game records it under the active account. Online games are recorded server-side by the host's room; local games are sent with your token so they are attributed to your account.
- **My Games means games you hosted.** Games you only joined are not attributed, because the player list stores names, not account ids. Games created before host attribution existed do not appear.

## Screenshots

![A brand-new account's My Games section showing "No games yet."](images/my-games-new-account-2026-06.png)

![An existing account's My Games listing its own hosted game](images/my-games-existing-account-2026-06.png)

## Technical Notes

- **Endpoint:** `GET /api/carkedit/games/mine` (`carkedit-api/src/index.ts`), gated by `requireAuth()`. It filters `host_user_id = req.localUser.id` via a new optional `hostUserId` filter on `getRecentGames` / `buildConditions` (`src/db/database.ts`). The route is registered **before** `/games/:id` so `mine` is not captured as an id. No DB migration — the `host_user_id` column and index already exist.
- **Host identity is exact:** `host_user_id` is the host's local user id in both write paths — the online room host (server-verified, see [Require Signup to Host](Require-Signup-to-Host)) and authenticated `POST /games` — so the filter never over- or under-matches.
- **Client:** `js/managers/game-history.js` namespaces the cache per account, syncs from `/games/mine` using `getAuthToken()`, and falls back to the per-account cache when signed out or offline.
- **Distinct from the admin games view:** the global `GET /api/carkedit/games` list (QA-gated, used by the stats pages) is unchanged; My Games uses the new account-scoped endpoint instead.

Shipped in carkedit-online v1.08.0012 / carkedit-api v0.02.0020 ([carkedit-online#271](https://github.com/bh679/carkedit-online/pull/271), [carkedit-api#136](https://github.com/bh679/carkedit-api/pull/136)).

## Related

- [Require Signup to Host](Require-Signup-to-Host) — host accounts and the server-verified host identity My Games relies on.
- [Roles & Permissions](Roles-and-Permissions) — the `requireAuth` gate and the 4-tier role model.
- [Stats Page — Games Summary Panel](Stats-Page-Games-Summary-Panel) — the admin-side global games view (`/api/carkedit/games`), separate from per-account My Games.

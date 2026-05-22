[Home](Home) > [Features](Home) > Stats Page — Prod Preview

# Stats Page — Prod Preview

A toggle on the admin stats dashboard that flips data fetching from the current environment to **live production**, so admins on `dev.play.carkedit.com` or `staging.play.carkedit.com` can render the page against real prod numbers without touching the local test database.

## Overview

The dashboard at `/stats.html` and the See-All-Games sub-page at `/stats-games.html` each grow a single new button in the page header: **"Local data"**. Click it and the page re-fetches every stats panel from `https://play.carkedit.com/api/carkedit/*` instead of the same-origin API. A red banner appears at the top of the page so it is impossible to mistake prod numbers for local ones, and every mutation button (DEV toggles on games / surveys / packs / players, base-cost edits) becomes a greyed-out, non-clickable span until you flip back.

The toggle is hidden on `play.carkedit.com` itself — nothing to preview against itself there.

## How It Works

### Toggle flow

1. Sign in to the local environment as usual (dev or staging Firebase admin).
2. Click **"Local data"** in the page header.
3. A popup opens for **production** sign-in (a secondary Firebase app initialised against `play.carkedit.com`). Choose the same Google account.
4. The button becomes **"⚠ PROD DATA"** with the active highlight, a red banner appears at the top, and every panel re-fetches from prod.
5. Click the button again to return to local data — banner disappears, mutation buttons restored.

### Sharing a prod-preview link

State is persisted via `?source=prod` in the URL. The full toggle URL is shareable:

```
https://dev.play.carkedit.com/stats.html?source=prod
```

The recipient still needs to sign in to both local and prod with an admin Google account — the URL just preselects the source. The local admin gate runs first; the prod popup fires only after the local dashboard has rendered.

### Cross-environment auth

Each environment (dev / staging / prod) has its own Firebase project, so a token issued by dev's Firebase is rejected by prod's API. The toggle initialises a **secondary Firebase app** named `'prod'` with `getProdFirebaseConfig()` from [`js/firebase-config.js`](https://github.com/bh679/carkedit-online/blob/main/js/firebase-config.js). `authDomain` is pinned to `play.carkedit.com` so the OAuth popup goes through prod's same-origin `/__/auth/*` reverse-proxy — the same Safari-ITP workaround used by the primary Firebase init.

Two requirements for prod sign-in to succeed:

- You have an account in the **prod** Firebase project (`carkedit-5cc8e`)
- Your `users` row in prod's database has `is_admin = true` — checked by `requireAdmin()` on every stats endpoint

If either is missing the prod fetches return 401 and the UI silently fails to update. Switch back to "Local data" to recover.

## Read-only guarantee

All mutation endpoints stay same-origin, never reaching prod:

- `toggleGameDev`, `toggleSurveyDev`, `togglePackDev`, `togglePlayerGameDev`: early-return when `dataSource === 'prod'`. The DEV button itself is rendered as a `<span>` instead of `<button>` (no onclick).
- `openBaseCostModal`: early-return — the modal does not open at all.
- `patchDevFlag`: throws `Mutations disabled in prod preview mode` if invoked, but the early-returns above mean this is a belt-and-suspenders check.
- Even if a mutation slipped through, the browser would block the PATCH preflight because PATCH is not in the colyseus CORS Allow-Methods set scoped to GET-safe requests.

## Technical Notes

### Single switching point

A helper `apiBase()` returns `''` (same-origin) or `'https://play.carkedit.com'` based on `dataSource`. Every existing call site was updated from `${API_BASE}/api/carkedit/...` to `${apiBase()}/api/carkedit/...` — one helper to flip, no other call-site changes.

### No API change needed

Cross-origin GETs to `/api/carkedit/*` are already permitted by the colyseus framework's built-in CORS handler (`server.prependListener('request', ...)` in `@colyseus/core/build/router/index`). It reflects any `Origin` and answers OPTIONS preflight before our Express stack runs. The carkedit-api PR for this feature is just a documentation comment so future readers don't add a redundant Express CORS middleware.

The real security gate is `requireAdmin()` on each route — auth uses Bearer tokens (no cookies), so `Allow-Credentials: true` from colyseus's default doesn't grant anything without a valid Firebase ID token from this project.

### Boot ordering

`checkAdminAndBoot` in `js/dashboard.js` must verify the user is an admin in the **local** environment before the dashboard renders. If `?source=prod` is in the URL on first load, the toggle state is captured into `pendingDataSource` and only applied via `cycleDataSource()` at the end of `bootDashboard` — after the local admin check succeeds. This avoids a chicken-and-egg failure where the page tries to use a prod token that does not exist yet.

### Token lifetime

Firebase ID tokens last roughly one hour. The Firebase SDK auto-refreshes via `onAuthStateChanged`. If the prod session lapses silently, the auto-refresh loop will start returning 401 — the user can click the toggle off and on to re-prompt the popup.

## Related

- [Stats Page — Filter Chips](Stats-Page-Filter-Chips)
- [Stats Page — Users Section](Stats-Page-Users-Section)
- [Stats Page — See All Pages](Stats-Page-See-All-Pages)
- carkedit-online v1.06.0194 ships the toggle.
- carkedit-api v0.02.0008 ships the clarifying CORS comment (no behavior change).

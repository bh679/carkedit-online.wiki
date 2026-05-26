[Home](Home) > [Features](Home) > Stats Page — Game Detail

# Stats Page — Game Detail

Click-to-expand inline detail panel that reveals a 5-section breakdown of a game's settings, players, phases, issues, and debug info. Shared by the main stats dashboard (`/stats.html`) and the See-All-Games page (`/stats-games.html`).

## Overview

Each game row on either page is a clickable card. Clicking expands it inline (no navigation, no modal) to show:

| Section | Contents |
|---|---|
| **Settings & Versions** | API + client version, game mode, round count, room code, full settings grid (enable flags, hand size, etc.) |
| **Players** | One row per player with rank, score, and every card they played as a mini-card. Winning cards get a highlighted border. |
| **Phases** | One tab per phase (Die / Live / Bye / Eulogy), each showing how many cards were played, how many rounds, and the cards themselves. Phase state colour-coded (active / past / pending / disabled). |
| **Issues** | All issue reports filed for this game with their category, description, and an expandable error-log section. |
| **Debug** | Game ID, started/finished timestamps, duration, status, dev flag, room code, plus a **"Copy for Claude"** button that dumps a markdown snapshot to the clipboard for debugging. |

Click the card again to collapse. Clicking any mini-card opens a full-screen card preview with prev/next navigation.

## Where it appears

| Page | Inline expand | Notes |
|---|---|---|
| `/stats.html` | Yes (all 5 sections) | Original location. The dashboard tracks `expandedGameId` and caches `/api/carkedit/games/:id` responses. Live games re-fetch on each open; finished games cache for the session. |
| `/stats-games.html` | Yes (all 5 sections) | Added in v1.06.0202. Same caching pattern. |
| `/stats-surveys.html` | No | Survey responses have a separate detail surface. |

## How it works

### Shared component

The renderer lives at [`js/components/game-detail.js`](https://github.com/bh679/carkedit-online/blob/main/js/components/game-detail.js). It exports two functions:

- `init({ authFetch, apiBase })` — wires up the `window.gameDetail` namespace with `previewCard`, `closePreview`, `prevPreviewCard`, `nextPreviewCard`, `copyDebugData`. Both pages call this on boot.
- `renderGameDetail(gd, opts)` — pure function that takes a game-detail object plus `{ isMobile }` and returns the HTML for the 5-panel expanded view.

Both `dashboard.js` and `stats-games.js` track their own `expandedGameId` and `gameDetailCache` state, and each calls `renderGameDetail(...)` from their respective `renderGameCard` when a row is in the expanded state.

### Card data dependency

The Phases section renders mini-cards via the shared [`CardRegistry`](https://github.com/bh679/carkedit-online/blob/main/js/data/CardRegistry.js) singleton. The registry must be populated before mini-cards can resolve their text/image — otherwise they render as blank rectangles (this was the bug shipped with v1.06.0202 and fixed in v1.06.0203).

Both pages now call a `loadCardData()` function on boot that:

1. Fetches `js/data/cards/{die,live,bye}.json` (the static base-deck cards) and registers each card.
2. Calls `GET /api/carkedit/packs` to enumerate expansion packs, then `GET /api/carkedit/packs/:id` for each one, and registers their cards.

The dashboard's `loadCardData` also maintains a local `cardDataMap` + `packList` + `authorList` to drive its card-analytics and pack-filter UI. `stats-games.js` has a leaner version that only populates the registry — those bookkeeping structures aren't needed on the See-All page.

### Click-to-expand wiring

Each game row is a `.dashboard__card` with `onclick="window.dash.toggleGame('<id>')"` (or `window.statsGames.toggleGame` on the See-All page). `toggleGame`:

1. If the clicked game is already expanded → collapse.
2. Otherwise → set `expandedGameId`, fetch the detail (`GET /api/carkedit/games/:id`) if not cached or game is live, re-render the list.

The expanded detail panel injects directly below the row's `dashboard__card-row`, scoped inside the same `.dashboard__card` container.

## Shipped

- v1.06.0186 — original dashboard implementation as part of [PR #239](https://github.com/bh679/carkedit-online/pull/239) (game detail was dashboard-only)
- v1.06.0202 — extracted into `js/components/game-detail.js` and added to `/stats-games.html` via [PR #257](https://github.com/bh679/carkedit-online/pull/257)
- v1.06.0203 — hotfix [PR #259](https://github.com/bh679/carkedit-online/pull/259) populating the CardRegistry on `stats-games.js` so the Phase mini-cards render with text/images instead of blank rectangles

## Related

- [Stats Page — See All Pages](Stats-Page-See-All-Pages) — the page family that now hosts this detail panel
- [Stats Page — Filter Chips](Stats-Page-Filter-Chips) — filters that scope the game list before expansion
- [Stats Page — Prod Preview](Stats-Page-Prod-Preview) — toggle for fetching prod data on dev/staging, which also flows through `game-detail.js` when expanding a prod game

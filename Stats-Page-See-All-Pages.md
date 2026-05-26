[Home](Home) > [Features](Home) > Stats Page — See All Pages

# Stats Page — See All Pages

Dedicated full-page views for the Games and Survey Responses sections of the stats dashboard, reached via a new "See all" button beside the existing "Load more".

## Overview

The stats dashboard paginates Games and Survey Responses 5 rows at a time. With hundreds of games and surveys in the database, drilling into history through repeated "Load more" clicks gets tedious. A new **See all** button beside "Load more" (80:20 width split) opens a dedicated focused page where the list is paginated 100 rows at a time.

Each See All page:

- Shows the same filter bar as the dashboard section.
- Inherits the current dashboard filters via URL query parameters, so the view opens at the user's current scope.
- Updates the URL via `history.replaceState` when filters change — the page is shareable and refresh-stable.
- Has a "← Back to Stats" link in the page header.

## Layout in the dashboard

| List state | Bottom of the section |
|---|---|
| More rows available to load | "Load more (N of Total)" at ~80% + "See all" at ~20%, side-by-side |
| All rows already loaded | "See all" solo (full width) |
| Empty filter result | Just the "No X match filters" message — no buttons |

Both sections (Games and Survey Responses) behave identically.

## See All page URLs

- [`/stats-games.html`](https://play.carkedit.com/stats-games.html) — All Games
- [`/stats-surveys.html`](https://play.carkedit.com/stats-surveys.html) — All Survey Responses

Both pages live behind the same admin gate as the dashboard.

## URL parameters

### `stats-games.html`

| Param | Values | Effect |
|---|---|---|
| `dev` | `all`, `nodev`, `dev` | Dev flag filter |
| `status` | `all`, `finished`, `abandoned`, `live` | Game status filter |
| `dateRange` | `all`, `today`, `week`, `month` | Date range filter |
| `errorsOnly` | `1` | Only show games with `has_error` set |

### `stats-surveys.html`

| Param | Values | Effect |
|---|---|---|
| `dev` | `all`, `nodev`, `dev` | Dev flag filter |

## Implementation notes

- Pure client-side change — no api or DB changes. Both pages call the existing `GET /api/carkedit/games` and `GET /api/carkedit/surveys` endpoints with `limit=100&offset=…`.
- The Games See All page now supports the same click-to-expand inline detail panel as the dashboard — see [Stats Page — Game Detail](Stats-Page-Game-Detail) for the shared component that backs both views (v1.06.0202).
- Some rendering logic is still intentionally duplicated between `js/dashboard.js` and `js/stats-surveys.js` rather than shared. The game-detail rendering, in contrast, lives in `js/components/game-detail.js` and is consumed by both `dashboard.js` and `stats-games.js`.

## Shipped

- carkedit-online v1.06.0186 (squash-merged from [PR #239](https://github.com/bh679/carkedit-online/pull/239))

## Related

- [Stats Page — Games Summary Panel](Stats-Page-Games-Summary-Panel) — the KPI tiles + per-state row that sit above the games list on `stats-games.html`
- [Stats Page — Filter Chips](Stats-Page-Filter-Chips) — the dashboard filter chips that get carried through to the See All pages
- [Stats Page — Users Section](Stats-Page-Users-Section) — a sibling dashboard section that has its own See more affordance

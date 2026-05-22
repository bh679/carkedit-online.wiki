[Home](Home) > [Features](Home) > Stats Page — Games Summary Panel

# Stats Page — Games Summary Panel

A header panel on the All Games stats page (`stats-games.html`) showing 11 KPI tiles plus a per-state duration breakdown, both reflecting the active list filters.

## Overview

The All Games page previously showed only a filterable list of game rows. This release adds a stats panel above the filter bar with:

- **Top row — 11 KPI tiles** that summarise the currently filtered dataset.
- **Second row — 6 per-state duration tiles** showing how long games spend in each phase, with a click toggle between average and median.
- **Longest tile doubles as a sort control** for the list below.

All numbers update automatically when any filter changes — date range, errors-only, dev, status, or any of the hide-group/duration/players filters.

## Top KPI tiles

| # | Tile | Source field |
|---|---|---|
| 1 | Games Started | `totalGames` |
| 2 | Games Finished | `finishedGames` |
| 3 | Completion % | `finishedGames / totalGames` |
| 4 | Live Now | `liveGames` |
| 5 | Abandoned | `abandonedGames` |
| 6 | Total Players | `allPlayers` |
| 7 | Avg Players | `allPlayers / totalGames` |
| 8 | Avg Duration | `avgPlayTime` (formatted) |
| 9 | Longest / Shortest | `longestPlayTime` (or `shortestPlayTime` when sorting shortest-first). **Clickable.** |
| 10 | Errors | `errorGames` — count where `has_error = 1` |
| 11 | Issues | `issueGames` — count where ≥1 `issue_reports` row matches the game's `room_code` |

## Per-state duration tiles

A second row of smaller tiles for the 6 base game phases:

`Lobby · Die · Live · Bye · Eulogy · Finished`

Each shows the average (or median) seconds spent in that phase across all games in the current filter. The header above the row reads *"Avg time per state · click to switch to median"* — clicking anywhere in the row toggles the whole row between **avg** and **median**.

Durations are computed server-side from `game_events.phase` transitions:

1. Events are ordered by `(game_id, created_at)`.
2. Each transition's duration = next event's timestamp minus the current event's timestamp.
3. The final phase of a finished game is closed out using `games.finished_at`.
4. Live games (no `finished_at`) contribute durations for all phases except their final, currently-open phase.
5. Sub-phases (`living_setup`, `bye_submit`, `eulogy_speech`, …) roll up to the 6 base groups defined in `STATUS_GROUPS`.

## Longest tile sort cycle

Clicking the **Longest** tile cycles the list below through three sort modes:

| Click | Mode | Label | List order |
|---|---|---|---|
| 1 | `longest` | ↓ Longest *value* | Longest duration first |
| 2 | `shortest` | ↑ Shortest *value* | Shortest duration first |
| 3 | `recency` | Longest *value* | Default: most recently finished/started |

Sort is server-side (`orderBy=duration&orderDir=asc|desc`), so "longest first" reflects the entire filtered dataset, not just the loaded pages.

## URL parameters

| Param | Values | Effect |
|---|---|---|
| `sort` | `recency` (default), `longest`, `shortest` | List sort order |
| `stateMetric` | `avg` (default), `median` | Per-state row metric |

Existing list filter params (`dev`, `status`, `dateRange`, `errorsOnly`, `hideGroups`, …) all apply to the stats panel too.

## Technical notes

- Two new API endpoints (`carkedit-api` v0.02.0007):
  - `GET /api/carkedit/games/stats` now accepts the full game filter set (previously only `?since=`). Adds `errorGames`, `issueGames`, `shortestPlayTime` to the response.
  - `GET /api/carkedit/games/stats/by-state` — returns `{ states: [{state, count, avg_seconds, median_seconds, total_seconds}, …] }`.
- `GET /api/carkedit/games` adds `orderBy` (`recency` | `duration`) and `orderDir` (`asc` | `desc`) query params. Strictly whitelisted at the API to prevent SQL injection.
- Per-state duration walker is a pure function (`walkPhaseDurations` in `src/db/database.ts`), unit-tested independently of the DB.
- No new CSS — reuses the existing `.dashboard__stats` / `.dashboard__stat-breakdown` / `.dashboard__stat-sub` classes already in `css/dashboard.css`.

## Shipped

- carkedit-api v0.02.0007 — [PR #121](https://github.com/bh679/carkedit-api/pull/121)
- carkedit-online v1.06.0190 — [PR #246](https://github.com/bh679/carkedit-online/pull/246)

## Related

- [Stats Page — See All Pages](Stats-Page-See-All-Pages) — the page this panel lives on
- [Stats Page — Filter Chips](Stats-Page-Filter-Chips) — the filters that drive the stats numbers
- [Deployment — Required API Version](Deployment-Required-API-Version) — why the client deploy gates on API ≥ 0.02.0007

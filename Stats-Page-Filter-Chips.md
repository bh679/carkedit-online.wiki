[Home](Home) > [Features](Home) > Stats Page — Filter Chips

# Stats Page — Filter Chips

Multi-dimensional filter chips on the admin GAMES table, with live counts on every button so operators can see the breakdown of games at a glance.

## Overview

The existing four filter buttons above the GAMES table (Today, Errors, No Dev, All Status) now each show a count of games they currently represent. Below the filter row, three additional chip rows let you hide games by status group, game length, or player count — each chip carries its own count and clicking it greys/strikes-through to hide.

A new **Started** option joins the All Status cycle, filtering to games whose status has progressed past lobby.

## Screenshot

![Filter buttons with counts plus status / length / players chip rows. The lower panel shows hidden state.](images/stats-filter-chips-with-counts-2026-05.png)

## How It Works

### Counts on existing filter buttons

Today, Errors, No Dev, and All Status each show their count formatted as `Label · N`. The count reflects the button's current cycle value combined with all other active filters — its own dimension is excluded from "other filters" so the number tells you what you'd see right now, given your current selection.

### Status group chips

| Group | Raw status values matched |
|---|---|
| Lobby | `lobby`, empty-string status |
| Die | `die`, `die_phase` |
| Living | `live`, `living_setup`, `living_submit`, `living_reveal`, `living_convince`, `living_select`, `living_winner` |
| Bye | `bye`, `bye_setup`, `bye_submit`, `bye_reveal`, `bye_convince`, `bye_select`, `bye_winner` |
| Eulogy | `eulogy`, `eulogy_intro`, `eulogy_pick`, `eulogy_speech`, `eulogy_judge`, `eulogy_points` |
| Finished | `finished`, `winner`, `game_over` |
| Other | `abandoned` (legacy rows) |

Click a group chip to hide games that ended in that group. Click the trailing `›` chevron to expand the group and reveal one button per raw status with its own count. Hiding works at either level — a whole group or a single raw phase.

### Length chips

Games bucket by `duration_seconds`:

| Bucket | Range |
|---|---|
| `<5m` | under 5 minutes |
| `5–15m` | 5 to 15 minutes |
| `15–30m` | 15 to 30 minutes |
| `30m+` | 30 minutes or more |
| `unknown` | NULL duration (still live / never finalised) |

### Players chips

One chip per distinct `player_count` value in the result set. Counts of 7 or more collapse into a single `7+` bucket.

### Started filter

`Started` slots into the existing All Status cycle between `All Status` and `Finished`. Matches games where `status NOT IN ('lobby', '')` — anything that progressed past the lobby.

## Technical Notes

The client fetches counts in parallel with the games list from the new endpoint:

```
GET /api/carkedit/games/filter-counts
```

The endpoint accepts the same query parameters as `GET /api/carkedit/games` (`dateFrom`, `dev`, `status`, `hideGroups`, `hideRaw`, `hideDurationBuckets`, `hidePlayerCounts`) and returns a single object with per-dimension counts:

```json
{
  "total": 273,
  "date":     { "all": 335, "today": 1, "week": 8, "month": 53 },
  "errors":   { "off": 273, "on": 7 },
  "dev":      { "all": 335, "nodev": 273, "dev": 80 },
  "status":   { "all": 335, "started": 273, "finished": 239, "abandoned": 86, "live": 2 },
  "groups":   { "lobby": 62, "die": 4, "living": 14, "bye": 0, "eulogy": 0, "finished": 239, "other": 16 },
  "raw":      { "finished": 239, "lobby": 54, "abandoned": 16, "living_convince": 5, "...": "..." },
  "duration": { "under5": 8, "5to15": 9, "15to30": 23, "over30": 48, "unknown": 247 },
  "players":  { "1": 46, "2": 226, "3": 15, "4": 20, "5": 11, "6": 17 }
}
```

Each dimension's counts are computed with that dimension's filter excluded from the WHERE clause, so a button's count never collapses to zero just because the user clicked it.

Hide-list state (`hideGroups`, `hideRaw`, `hideDurationBuckets`, `hidePlayerCounts`) is session-only — it resets on page refresh.

## Related

- [Stats Page — Users Section](Stats-Page-Users-Section)
- carkedit-api v0.02.0006 ships the new `/filter-counts` endpoint and `getGameFilterCounts()` helper.
- carkedit-online v1.06.0186 ships the new chip UI and count display on existing filter buttons.

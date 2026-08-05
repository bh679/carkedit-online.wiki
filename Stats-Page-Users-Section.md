[Home](Home) > [Features](Home) > Stats Page — Users Section

# Stats Page — Users Section

Per-player demographics breakdown on the admin stats dashboard. Lists every distinct player name with games played, total play time, first and last game dates, and identity-verification signals.

## Overview

The Users section appears between **Survey Responses** and **Graphs** on `/stats.html`. Each row represents one normalised player name (case-insensitive, trimmed) aggregated across every game that name appears in. When a player name matches a registered user's display name, the row is enriched with that user's avatar, email, and birthday for visual verification.

## What Each Row Shows

| Column | Source | Notes |
|---|---|---|
| Name | `game_players.player_name` (normalised) | A ✓ badge appears when the name matches a `users.display_name` |
| Email | `users.email` (matched user only) | Helps confirm identity at a glance. **Admins only** — dropped for other viewers, see [Stats — PII Masking](Stats-PII-Masking) |
| Birthday chip | `users.birth_month` / `birth_day` | Shown as `MM/DD` for matched users; month/day only, no year stored |
| Warning chips | aggregation of `games.host_ip_hash` / `host_user_id` | `⚠ N IPs` / `⚠ N accts` when more than one distinct value is seen for the same name — could indicate two different people sharing a name |
| Games | `COUNT(DISTINCT game_id)` from `game_players` | |
| Play time | `SUM(games.duration_seconds)` | NULL durations count as 0 |
| First / Last | `MIN(finished_at)` / `MAX(finished_at)` | |

## Identity Capture

Past games join only by name and are inherently fuzzy. From the deploy of this feature forward, two stronger signals are captured on every game submission:

### Hashed host IP

The server reads `req.ip` (with `trust proxy = 1` so the Apache-forwarded client IP comes through) and stores a `HMAC-SHA256(req.ip, CARKEDIT_IP_HASH_SECRET)` hex digest in `games.host_ip_hash`. The raw IP is never persisted — equality comparisons still work for "same person?" detection while staying compliant with GDPR Art. 4(1).

### Host user_id

`POST /api/carkedit/games` is now wrapped in `optionalAuth()`. When the host is signed in, `req.localUser.id` is stored in `games.host_user_id`. For live (online) games, the host's local user id is captured at `onJoin` via `updateLiveGame()` and again at game completion via `completeLiveGame()`.

Both columns are nullable. Past games will keep `NULL` values and continue to match by name only.

## Schema

New columns added to `games` via additive `ALTER TABLE` migrations:

| Column | Type | Set when |
|---|---|---|
| `host_ip_hash` | `TEXT` | HTTP POST submissions only (Colyseus live-game writes from WebSocket don't have a reliable client IP) |
| `host_user_id` | `TEXT` | Host was signed in at game submission OR host joined a live game with a known userId |

Both columns are indexed: `idx_games_host_user_id`, `idx_games_host_ip_hash`.

## API

```
GET /api/carkedit/users/stats?dev=nodev|all|dev&limit=200
```

Requires QA or higher. Names, `email`, `avatar_url` and `name_key` are returned in full to Admins only — every other viewer gets masked names, null email/avatar, and an opaque `name_key` ([Stats — PII Masking](Stats-PII-Masking)). Returns:

```json
{
  "players": [
    {
      "name_key": "brennan",
      "display_name": "Brennan",
      "games_played": 37,
      "total_seconds": 29520,
      "first_game_at": "2026-03-12T...",
      "last_game_at": "2026-05-20T...",
      "distinct_host_ips": 1,
      "distinct_host_user_ids": 1,
      "matched_user_id": "usr_...",
      "email": "brennan@example.com",
      "avatar_url": "https://...",
      "birth_month": 3,
      "birth_day": 15,
      "matched_user_created_at": "2026-02-10T..."
    }
  ],
  "total_distinct": 98,
  "total_matched_users": 10
}
```

The default `dev` filter is `nodev`. The aggregation uses a window-functioned CTE (`ROW_NUMBER() OVER (PARTITION BY LOWER(TRIM(display_name)) …)`) so that duplicate user display names don't multiply the player rows on the LEFT JOIN.

## Drill-Down: Per-Player Games

Click any row to expand it inline and reveal up to 100 games that player participated in, ordered by most-recent first. Each game shows date, host, player count, duration, and status — plus a **DEV** toggle that marks just that game `is_dev=1` (the same flow as the toggle on the main Games panel, just reachable without leaving the Users view).

This is the safer alternative to a bulk "flag player as test" action: because two different real people can share a display name (the `⚠ N IPs` / `⚠ N accts` chips warn when this is suspected), per-game manual flagging avoids accidentally hiding real games belonging to someone who happens to share a name with a test account.

Expand state is single-row — opening one row collapses the previously expanded one. The expanded games are cached client-side per `name_key`, so re-opening the same player is instant.

### API

The expansion uses the existing games endpoint with a new optional filter:

```
GET /api/carkedit/games?playerName=<lowercased-trimmed-name>&dev=all&limit=100
```

Requires QA or higher. For masked viewers the `playerName` value is the opaque `name_key`, which the server resolves back to the real name before filtering. Reuses the standard `{ games, total }` response shape so the per-game DEV toggle reuses the existing `PATCH /api/carkedit/games/:id/dev` endpoint with no new wiring.

## Deployment Impact

New required environment variable on the API:

| Variable | Required | Description | Example |
|---|---|---|---|
| `CARKEDIT_IP_HASH_SECRET` | Yes (warns if missing) | Server-side salt for hashing host IPs. Rotate by deleting the column data and re-deploying. | random 32+ char string |

If the secret is missing, the server logs a warning and skips IP capture. Existing functionality is unaffected.

`app.set('trust proxy', 1)` is now set on the Express app to read the real client IP from the Apache `X-Forwarded-For` header.

## Caveats

- **Name-only matching is fuzzy.** Anonymous players with the same name collide. The `⚠ N IPs` and `⚠ N accts` chips are the visual cue that a row may represent multiple people.
- **Birthdate is a weak signal.** With no birth year stored, collision rate among 100 users is roughly 22%. Treat the chip as a UI hint, never as a hard de-dup.
- **No backfill.** Pre-deploy games are name-only forever.
- **Per-player identity is out of scope.** Only the host gets `host_user_id` and `host_ip_hash`. Other players in a game still match by name only.

## Related

- [Deployment — GitHub Token](Deployment-GitHub-Token)
- [Stats — PII Masking](Stats-PII-Masking) — which of these columns each role can actually see.

[Home](Home) > [Features](Home) > Stats — PII Masking

# Stats — PII Masking

Player and host names in the stats surfaces are visible to **Admins only**. Every other viewer — QA, brand owners, and Hosts looking at their own games — sees masked names (`A****`), enforced by the API rather than the browser.

## Overview

Names are user-supplied and identify real people, so the stats dashboards have always displayed them masked. Until carkedit-api v0.04.0008 that masking was **cosmetic**: the API returned real `host_name`, `player_name` and `winner_name` to any caller passing `requireQA()` or `requireBrandOwner()`, and four copies of a `maskName()` helper in the client blanked them at render time. Anyone with stats access could read the real names in devtools or with a single `curl`.

Masking now happens at the API response boundary, keyed on the server-verified role. The client renders exactly what it receives.

## What Each Viewer Sees

| Field | Admin | QA / brand owner / Host |
|---|---|---|
| `host_name`, `winner_name`, `player_name` | Real | Masked — first character + one `*` per remaining character |
| `UserGameStat.display_name` | Real | Masked |
| `UserGameStat.email` | Real | **Dropped** (`null`) |
| `UserGameStat.avatar_url` | Real | **Dropped** (`null`) |
| `UserGameStat.name_key` | The lowercased name | Opaque 16-char hash |
| `GameEventRow.actor_name` | Real | Masked |
| `GameEventRow.data_json` | Real | **Dropped** |
| Issue `players_json`, `game_state_json` | Real | **Dropped** |

Email and avatar are dropped rather than masked because a partial email is still an identifier, and a profile photo identifies a person as surely as a name does. The `data_json` and issue blobs are dropped because they are free-form payloads that embed names under keys the redactor does not control.

Aggregate endpoints (`/games/stats`, `/surveys/stats`, `/cards/stats`) carry no name fields and are untouched.

## How It Works

`carkedit-api/src/utils/pii.ts` exports one redactor per payload shape — `redactGameList`, `redactGameDetail`, `redactUserStats`, `redactSurveyResponses`, `redactGameEvents`, `redactIssueReports`, `redactBrandUsers`. Each takes `(payload, reveal)` and returns the payload untouched when `reveal` is true. All are pure and immutable: rows are copied, never mutated, so a redacted response can't write back into a cached row.

`reveal` comes from `canSeePii(req)` → `hasRole(req.localUser, 'Admin')`, using the role the auth middleware resolved from the database. It never reads a query parameter, header, or anything else the client controls.

Redaction is applied in the route handlers in `src/index.ts` rather than inside the aggregation functions in `db/database.ts`, because those functions are shared verbatim by the global (`/games`, `/users/stats`) and brand-scoped (`/brands/:id/…`) route families. One rule at the boundary covers both, and the query-layer unit tests keep asserting real data.

### The opaque `name_key`

`UserGameStat.name_key` is the lowercased, trimmed player name — it *is* the name, so returning it would leak everything the masking just hid. For non-Admins it becomes the first 16 hex characters of `SHA-256(name_key)`.

That key is also the client's row identity: expanding a row in the [Users section](Stats-Page-Users-Section) issues `GET /games?playerName=<name_key>`. So the games routes resolve an opaque key back to the real name before filtering, by re-hashing the distinct names from `listDistinctPlayerNameKeys()`. The expand works identically for masked and unmasked viewers; an unresolvable key yields zero games rather than silently widening to all of them.

## Escaping, Not Masking, on the Client

The old `maskName()` reduced a name to a first character plus asterisks, which incidentally sanitised it. Removing it without replacement would have left user-supplied names interpolated raw into template strings. Every former call site now escapes with `escapeHtml` from `js/utils/escape.js` instead.

Affected files: `js/utils/dashboard-format.js`, `js/stats-games.js`, `js/dashboard.js`, `js/components/game-detail.js`, `js/components/games-stats-viewer.js`. The Users and Survey viewers needed no change — they already escaped, so they simply started rendering masked values.

## Deployment Impact

No environment variables, dependencies, or migrations.

**Deploy the API before (or with) the client.** The client no longer masks anything, so a client-only deploy would show real names to every stats viewer until the API catches up.

## Caveats

- **QA sees masked names.** The rule is Admin-only, and QA sits below Admin in the hierarchy. QA staff triaging a bug see `H*****` in the game they are investigating.
- **Brand owners lose data they previously received** in their brand admin views: player emails, avatars, and real names. That is the intent, but it is a visible reduction for them.
- **Hosts see masked names in their own "My Games"**, matching what that view already rendered.

Shipped in carkedit-api v0.04.0008 / carkedit-online v1.12.0003 — [carkedit-api#149](https://github.com/bh679/carkedit-api/pull/149), [carkedit-online#299](https://github.com/bh679/carkedit-online/pull/299).

## Related

- [Roles & Permissions](Roles-and-Permissions) — the Player < Host < QA < Admin hierarchy this gate reads from.
- [Stats Page — Users Section](Stats-Page-Users-Section) — the per-player table whose `name_key`, email and avatar are redacted here.
- [Stats Page — Game Detail](Stats-Page-Game-Detail) — the expanded game view whose player names and card plays are masked.

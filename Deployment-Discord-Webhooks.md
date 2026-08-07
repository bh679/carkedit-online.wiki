[Home](Home) > Discord Webhooks

# Deployment — Discord Webhooks

Three distinct Discord notification flows. Two are driven by `carkedit-deploy`; one (the newest) is driven directly by `carkedit-api`:

- **Deploy-success notifications** *(carkedit-deploy)* — fire when `/api/admin/deploy/<target>` finishes a real deploy. The first success in a release window POSTs a new message; subsequent successes within the window (default 15 min) PATCH the same message to combine targets. The window is fresh per tier — see [Combined deploy notifications](#combined-deploy-notifications). Staging and dev render as team-facing embeds; **prod renders as a public player-facing announcement** — see [The public release announcement](#the-public-release-announcement-prod-only). Self-deploys (`target=deploy`) bypass the session and post a standalone embed to the dev channel.
- **PR-merge feed** *(carkedit-deploy)* — fires when a PR is merged to `main` in any of the three repos. Posts a debounced (~60s) Discord embed listing the merged PRs and an enrichment chart of recent commit activity.
- **App-event embeds** *(carkedit-api)* — fire when a non-dev online game starts (leaves lobby), a non-dev game finishes (online via Colyseus, or local via `POST /api/carkedit/games`), or a new user account is created. See [App-event embeds](#app-event-embeds-carkedit-api).

This page documents the full setup on each tier — the GitHub Action workflow in each repo, the Apache reverse-proxy rule, the bearer token, the GitHub Actions secret, the Discord webhook URL env vars, and how they persist across reboots.

> **Common gotcha.** The deploy service and the api service read **different** env files. `carkedit-deploy` reads `/home/bitnami/server/.env-carkedit-deploy`. `carkedit-api` reads `/home/bitnami/server/carkedit-api/.env`. A webhook URL set in the deploy env file is **not** visible to the api process. Each flow needs its own var.

## Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│  Source: PR merged to `main` in any of:                                    │
│    bh679/carkedit-online   bh679/carkedit-api   bh679/carkedit-deploy      │
│  Each repo has its own .github/workflows/notify-merge.yml that POSTs to:   │
│                                                                            │
│  https://play.carkedit.com/api/admin/notify/merge                          │
│    Authorization: Bearer <DEPLOY_TOKEN_MERGE_NOTIFY>                       │
│    Body: { repo, pr, title, author, url, mergedAt }                        │
│                       │                                                    │
│         Apache vhost ─┤  ProxyPass /api/admin/notify/ → 127.0.0.1:4501     │
│                       ▼                                                    │
│  carkedit-deploy (Express, prod box only — workflows target play.* only)   │
│   • Validates bearer against /home/bitnami/server/.deploy-token-merge-…    │
│   • Enqueues into MergeBatcher (in-memory, debounced ~60s)                 │
│                       │  (60s later, on flush)                             │
│                       ▼                                                    │
│  github-stats provider fetches /commits + /pulls for all 3 repos           │
│   (1-hour cache; uses GITHUB_TOKEN — see Deployment-GitHub-Token)          │
│                       │                                                    │
│                       ▼                                                    │
│  buildMergeBatchEmbed assembles the Discord embed payload                  │
│                       │                                                    │
│                       ▼                                                    │
│  POST to DISCORD_WEBHOOK_DEV → Discord #dev-updates channel                │
└────────────────────────────────────────────────────────────────────────────┘
```

The deploy-success flow is similar but per-tier: each box's carkedit-deploy posts to `DISCORD_WEBHOOK_LIVE` / `_STAGING` / `_DEV` depending on its own `ENV_TIER`.

### Combined deploy notifications

A typical CarkedIt release tags both `carkedit-api` (e.g. `v0.02.0006`) and `carkedit-online` (e.g. `v1.06.0187`) at roughly the same time. Each repo's `deploy-production.yml` triggers carkedit-deploy independently, so historically the Discord channel would receive **two separate "is live" embeds** — one for the API, one for the client.

To consolidate them, the deploy service maintains an in-memory **release session** per tier:

1. The first deploy success in a window POSTs a new Discord webhook message with `?wait=true`, so Discord returns the message id.
2. Each subsequent deploy success within the window (default 15 min from the first POST) **PATCHes the existing message** with a combined rendering covering every target seen so far.
3. After the window expires, the in-memory session resets — the next deploy POSTs a fresh message.

Rare single-target releases (only the client tagged, for example) just stay as a single-target message; the system detects the count at render time.

`target=deploy` (self-deploys of the deploy service itself) bypass the session and post a standalone "Dev deploy: deploy @ vX" embed to the dev channel. They should never roll into a public release message.

Tune via `DISCORD_SESSION_WINDOW_MS` (see the [env var table](#required-pieces)). To disable combining for debugging, set it to a tiny value (e.g. `100`).

### The public release announcement (prod only)

The LIVE channel is public, so the prod message is written for players rather than the team. It carries a **PLAY NOW** button and a short written story of what changed, with build versions demoted to small trailing subtext.

Three things make it structurally different from the staging and dev embeds:

- **It is not an embed.** Discord requires the `IS_COMPONENTS_V2` message flag (`1 << 15` = `32768`) for a message carrying components, and such a message may **not** also carry `embeds`, `content`, `files` or `poll`. The whole announcement is therefore built out of components — a Container holding text, a divider, a Section with the button, and the version subtext.
- **The request must set `?with_components=true`.** The CarkedIt webhooks are not application-owned (`application_id: null`), and Discord only accepts non-interactive components from such webhooks, only with that query param. A link button (style 5) fires no interaction, so it qualifies. This is verified behaviour, not an assumption — a probe returned Discord's stored copy with `flags: 32768` and the button intact.
- **The button is always grey.** Discord fixes button colour by style, and the four coloured styles (1–4) all require a `custom_id` and cannot carry a `url`. Branding comes from the container's purple accent (`#9842FF`, matching `--color-primary` in the client's `css/colors.css`) and the server's `:CarkedIt:` emoji in the headline.

The story is written by Claude from the commits between the previous `v*` tag and the one being deployed. See [The release story](#the-release-story-anthropic_api_key).

### The release story (`ANTHROPIC_API_KEY`)

On a prod tag deploy the service computes a changelog (`previous v* tag`..`this tag`) and asks the Anthropic Messages API (`claude-haiku-4-5`) for 2–3 player-facing sentences. Chore/CI/docs commits, squash-merge `(#123)` refs, and features duplicated across the api and client repos are stripped before the model sees them.

The chain always produces something, so a release is never silent:

1. **AI story** — when `ANTHROPIC_API_KEY` is set and the call succeeds.
2. **Templated summary** — commit subjects grouped into `**New:** … **Fixed:** …`. Used when the key is missing, or the API returns non-2xx / malformed output / times out (10s).
3. **Generic line** — when nothing player-visible shipped at all.

The call is regenerated on each PATCH so the second repo's commits reach the prose — at most a couple of calls per release, costing fractions of a cent. It cannot fail a deploy: every failure path logs at `warn` and falls through.

> **Privacy note.** Release commit subjects are sent to the Anthropic API. Keep that in mind if a subject would ever contain something sensitive.

## Required pieces

| Piece | Where it lives | Notes |
|---|---|---|
| `.github/workflows/notify-merge.yml` | In each of the 3 repos | Identical content across repos. Fires on `pull_request` `closed` events into `main`. |
| `DEPLOY_TOKEN_MERGE_NOTIFY` secret | Each repo's GitHub Actions secrets | Same value across all 3 repos. Used as the `Bearer` value in the workflow's POST. |
| `.deploy-token-merge-notify` | `/home/bitnami/server/` on the **prod** box | File the deploy service compares the bearer against. Must match `DEPLOY_TOKEN_MERGE_NOTIFY`. Mode `600`, owner `bitnami:bitnami`. |
| Apache `ProxyPass /api/admin/notify/` | Each tier's Apache vhost (only **prod** matters operationally) | Sibling rule to the existing `/api/admin/deploy/` ProxyPass. Without this, requests fall through to carkedit-api on `:4500` and get a `Cannot POST` 404. |
| `DISCORD_WEBHOOK_DEV` env var | Each box's `/home/bitnami/server/.env-carkedit-deploy` | The dev-channel webhook URL. Powers **both** dev-tier deploy successes AND the PR-merge feed (consolidated into one env var). |
| `DISCORD_WEBHOOK_LIVE` env var | Prod box's env file | Public production release announcement channel. Posts a Components V2 message, not an embed — see [The public release announcement](#the-public-release-announcement-prod-only). |
| `ANTHROPIC_API_KEY` env var | **Prod box's** env file | Writes the player-facing story in the release announcement. Optional in the sense that nothing breaks without it — the announcement falls back to a templated summary. See [The release story](#the-release-story-anthropic_api_key). |
| `DISCORD_WEBHOOK_STAGING` env var | Staging box's env file | Staging "ready for QA" channel. |
| `GITHUB_TOKEN` env var | Each box's env file | Powers the enrichment chart + Commits (3mo) + PRs merged fields. See [Deployment — GitHub Token](Deployment-GitHub-Token). |
| `DISCORD_SESSION_WINDOW_MS` env var (optional) | Each box's env file | How long a deploy-success message stays open for combining additional successes via PATCH. Default `900000` (15 min). See [Combined deploy notifications](#combined-deploy-notifications). |

## Hosts

| Tier | Host | SSH | Discord webhook env var(s) needed |
|---|---|---|---|
| Dev | `dev.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@dev.play.carkedit.com` | `DISCORD_WEBHOOK_DEV` only (no merge feed runs on this box) |
| Staging | `staging.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@staging.play.carkedit.com` | `DISCORD_WEBHOOK_STAGING` only |
| Live | `play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@play.carkedit.com` | `DISCORD_WEBHOOK_LIVE` **and** `DISCORD_WEBHOOK_DEV` (merge feed runs here, posts to #dev-updates). Also `ANTHROPIC_API_KEY` for the release story. |

## Initial setup

### 1. Apache ProxyPass for `/api/admin/notify/` (prod only)

The prod vhost must proxy the notify endpoint to the deploy service. Without this rule, the GitHub Action workflows will see HTTP 404 on every merge.

Find the vhost file with the existing `/api/admin/deploy/` ProxyPass:

```bash
sudo grep -rln "api/admin/deploy" /opt/bitnami/apache/conf/vhosts/
```

Edit that file and add alongside the existing deploy rules:

```apache
# Merge-notify endpoint — required for Discord #dev-updates posts.
ProxyPass        /api/admin/notify/  http://127.0.0.1:4501/api/admin/notify/
ProxyPassReverse /api/admin/notify/  http://127.0.0.1:4501/api/admin/notify/
```

Then validate + graceful reload (never `-k restart`):

```bash
sudo apachectl configtest && sudo apachectl -k graceful
```

Verify from anywhere:

```bash
curl -sS -o /dev/null -w "HTTP %{http_code}\n" \
  -X POST -H "Content-Type: application/json" -d '{}' \
  https://play.carkedit.com/api/admin/notify/merge
# Expected: HTTP 401 (auth rejection from carkedit-deploy — proves Apache reaches it)
# A 404 indicates the ProxyPass is missing or the service is down.
```

### 2. Bearer token (prod only)

Generate a 32-byte token, store it as a mode-600 file owned by `bitnami`, and capture its value for the GitHub Actions secret:

```bash
sudo -u bitnami bash -c 'openssl rand -hex 32 > /home/bitnami/server/.deploy-token-merge-notify'
sudo chmod 600 /home/bitnami/server/.deploy-token-merge-notify
sudo chown bitnami:bitnami /home/bitnami/server/.deploy-token-merge-notify
sudo cat /home/bitnami/server/.deploy-token-merge-notify   # copy this value
```

The file path is hardcoded in [carkedit-deploy/src/auth.ts](https://github.com/bh679/carkedit-deploy/blob/main/src/auth.ts) as `MERGE_NOTIFY_TOKEN_FILE`.

### 3. GitHub Actions secret (in all 3 repos)

Using the token value from step 2:

```bash
gh secret set DEPLOY_TOKEN_MERGE_NOTIFY --repo bh679/carkedit-deploy --body '<token>'
gh secret set DEPLOY_TOKEN_MERGE_NOTIFY --repo bh679/carkedit-api    --body '<token>'
gh secret set DEPLOY_TOKEN_MERGE_NOTIFY --repo bh679/carkedit-online --body '<token>'
```

The workflow reads this as `secrets.DEPLOY_TOKEN_MERGE_NOTIFY` and sends it in the `Authorization: Bearer <…>` header.

### 4. Discord webhook URLs

In Discord: **Server Settings → Integrations → Webhooks → New Webhook** for each channel concept. Currently three webhooks exist:

| Webhook label (in Discord) | Channel | Env var on prod | Env var on dev | Env var on staging |
|---|---|---|---|---|
| CarkedIt Online - Dev | `#dev-updates` | `DISCORD_WEBHOOK_DEV` | `DISCORD_WEBHOOK_DEV` | — |
| CarkedIt Online | (prod release channel) | `DISCORD_WEBHOOK_LIVE` | — | — |
| CarkedIt Online - Staging | (staging QA channel) | — | — | `DISCORD_WEBHOOK_STAGING` |

The merge feed and dev-tier deploys both use the same `DISCORD_WEBHOOK_DEV` URL — they share the #dev-updates channel.

### 5. Env file on each box

The env file lives at `/home/bitnami/server/.env-carkedit-deploy`, mode `600`, owned `bitnami:bitnami`. Each box only needs the env vars relevant to its tier (per the table in [Hosts](#hosts)).

Example for prod:

```bash
sudo -u bitnami tee /home/bitnami/server/.env-carkedit-deploy >/dev/null <<'EOF'
DISCORD_WEBHOOK_LIVE=https://discord.com/api/webhooks/.../...
DISCORD_WEBHOOK_DEV=https://discord.com/api/webhooks/.../...
GITHUB_TOKEN=ghp_...
ANTHROPIC_API_KEY=sk-ant-...
EOF
sudo chmod 600 /home/bitnami/server/.env-carkedit-deploy
```

Then make pm2 pick the values up and persist them:

```bash
set -a; source /home/bitnami/server/.env-carkedit-deploy; set +a
pm2 restart carkedit-deploy --update-env
pm2 save
```

`pm2 save` writes the current env into `~/.pm2/dump.pm2`, which `pm2 resurrect` reads on system boot. See the [Caveat in Deployment — GitHub Token](Deployment-GitHub-Token#caveat) — same persistence model applies.

## Verification

### 1. Boot log

```bash
pm2 logs carkedit-deploy --lines 50 --nostream | grep "discord webhooks configured" | tail -1
```

Expected fields per tier:

| Tier | `webhookLive` | `webhookStaging` | `webhookDev` | `ghTokenSet` |
|---|---|---|---|---|
| Dev | `false` | `false` | `true` | `true` |
| Staging | `false` | `true` | `false` | `true` |
| Live | `true` | `false` | `true` | `true` |

If any value is `false` where it should be `true`, the env file isn't being read by the running pm2 process. Check that `--update-env` was used.

### 2. End-to-end smoketest — direct curl

```bash
curl -sS -X POST \
  -H "Authorization: Bearer <token from step 2 above>" \
  -H "Content-Type: application/json" \
  -d '{"repo":"carkedit-deploy","pr":1,"title":"smoketest","author":"bh679","url":"https://github.com/bh679/carkedit-deploy/pull/1","mergedAt":"2026-05-21T00:00:00Z"}' \
  https://play.carkedit.com/api/admin/notify/merge
# Expected: HTTP 202 {"ok":true,"queued":1}
```

Then in `#dev-updates`, within ~60s, an embed for the synthetic test PR should appear.

### 3. End-to-end — real PR merge

Merge any tiny PR (e.g. a version-bump PR) into `main` on any of the three repos. Within ~60s the Dev Update embed should land in #dev-updates with the chart + Commits (3mo) + PRs merged fields.

## Failure modes

| Symptom | Likely cause |
|---|---|
| Notify-merge workflow runs go **red** with `merge notify HTTP 404 — Discord notification failed` | Apache `/api/admin/notify/` ProxyPass missing on prod. See [Apache step](#1-apache-proxypass-for-apiadminnotify-prod-only). |
| Notify-merge workflow runs go **red** with `HTTP 401 — missing_bearer_token` | `DEPLOY_TOKEN_MERGE_NOTIFY` secret not set in the repo. See [GitHub Actions secret step](#3-github-actions-secret-in-all-3-repos). |
| Notify-merge workflow runs go **red** with `HTTP 401 — invalid_token` | The repo's `DEPLOY_TOKEN_MERGE_NOTIFY` secret value doesn't match the contents of `/home/bitnami/server/.deploy-token-merge-notify` on prod. Re-sync. |
| Workflow runs green but no Discord post appears | `DISCORD_WEBHOOK_DEV` env var unset or empty on prod. Check the boot log shows `"webhookDev":true`. |
| Embed appears but lacks the chart + Commits (3mo) + PRs merged fields | `GITHUB_TOKEN` not set or lacks `repo` scope. See [Deployment — GitHub Token](Deployment-GitHub-Token). |
| Embed appears but the chart looks weeks out of date | The github-stats provider caches for 1 hour. Wait 1 hour, or `pm2 restart carkedit-deploy` to invalidate. |
| All three repos' workflows fail simultaneously | carkedit-deploy is down on prod, or Apache is down. Check `pm2 list` and `sudo apachectl status`. |
| Release announcement posts, but the "what changed" text reads like commit subjects (`**New:** …`) | `ANTHROPIC_API_KEY` unset on prod, or the API call failed. Grep the deploy log for `anthropic` — `no anthropic api key configured` means unset; `returned non-2xx` or `request failed` means the call failed and the fallback did its job. |
| Release announcement missing entirely, or the PLAY NOW button absent | Deploy log will carry `discord webhook returned non-2xx` with Discord's body. A `components` complaint means the request lost `?with_components=true` or the `IS_COMPONENTS_V2` flag — both are set by `postDiscordMessage`, so suspect a code regression. |
| Announcement headline shows a literal `:CarkedIt:` instead of the emoji | The emoji was written in shorthand rather than Discord's `<:name:id>` wire form. A unit test guards this; if it's live, the test was bypassed. |

## Hard-fail safety net

The `notify-merge.yml` workflow is configured to **`exit 1`** on any HTTP ≥ 400 from the notify endpoint (it does **not** swallow errors silently). This is intentional — the workflow's only purpose is the Discord post, so a silent 404 would just hide regressions of this entire setup. If you ever see a green run with no Discord post, that's a bug in this safety net.

## App-event embeds (carkedit-api)

The third flow lives in `carkedit-api`, not `carkedit-deploy`. It posts when real gameplay or signup activity happens — distinct signal from "the deploy pipeline did something". Code lives in [`carkedit-api/src/services/discord/webhook.ts`](https://github.com/bh679/carkedit-api/blob/main/src/services/discord/webhook.ts); call sites are `GameRoom.startGame()`, `GameRoom.persistGameResults()`, the `POST /api/carkedit/games` route, and the two insert paths in `db/users.ts`.

### Events

| Event | Embed title | Trigger | Filter |
|---|---|---|---|
| Online game start | `Game started` | Phase transitions from `lobby` to `die_phase` in a Colyseus room | Skipped when `state.devMode === true` |
| Online game finish | `Game finished` | `phase === "winner"` causes `persistGameResults()` to call `completeLiveGame()` | Skipped when `state.devMode === true` |
| Local game finish | `Game finished` | Client batch-saves a shared-device game via `POST /api/carkedit/games` | Skipped when `is_dev === true` in payload |
| New account | `New account` | First INSERT into `users` table (via `upsertUserFromFirebase` on first authed request, or via `createUser`) | None |

Posts are fire-and-forget — a 5-second abort timeout, a `try/catch` at every call site, and the underlying poster never throws. A Discord outage cannot block a game starting, completing, or a user signing in.

### Env var

| Var | Where it lives | Notes |
|---|---|---|
| `DISCORD_APP_WEBHOOK_URL` | Each box's `/home/bitnami/server/carkedit-api/.env` | One URL per box. Dev + staging share the **CarkedIt Online - DevAPP** webhook (`#dev-updates` channel). Prod uses its own production webhook. If unset, every notify short-circuits with a `no webhook url configured; skipping discord post` debug log — no errors, no thrown exceptions. |

The api service loads `.env` via `import "dotenv/config"` at process start, so changes need a `pm2 restart carkedit-api --update-env` to take effect.

### Per-tier setup

```bash
# On each box, append to the carkedit-api env file (mode 600, owner bitnami):
sudo -u bitnami bash -c 'cat >> /home/bitnami/server/carkedit-api/.env <<EOF

# --- Discord app webhook (game/account lifecycle) ---
DISCORD_APP_WEBHOOK_URL=https://discord.com/api/webhooks/<id>/<token>
EOF'
sudo chmod 600 /home/bitnami/server/carkedit-api/.env

# Apply without losing pm2 state:
pm2 restart carkedit-api --update-env
pm2 save
```

`pm2 save` persists into `~/.pm2/dump.pm2` so the env survives `pm2 resurrect` on reboot.

### Verification

1. **Boot log** — `pm2 logs carkedit-api --lines 50 --nostream | grep "dotenv"` should show `injecting env (5) from .env` (or however many vars are in the file) on the most recent restart.
2. **Synthetic notify** — fire a local-game-finish via curl:
   ```bash
   curl -sS -X POST https://<tier>.play.carkedit.com/api/carkedit/games \
     -H 'Content-Type: application/json' \
     -d '{"mode":"local","rounds":2,"players":[{"name":"webhook smoketest","score":1}],"hostName":"webhook smoketest","isDev":false}'
   ```
   If `DISCORD_APP_WEBHOOK_URL` is wired correctly, a `Game finished` embed lands in the configured channel within ~1 second.
3. **Real game** — start any online game with two players outside dev mode. A `Game started` embed should appear when the host clicks Start.

### Failure modes

| Symptom | Likely cause |
|---|---|
| Real games happening, no Discord posts | `DISCORD_APP_WEBHOOK_URL` not set on the api `.env` (or set on the **deploy** `.env` by mistake — different file). Check `pm2 logs carkedit-api` for `no webhook url configured; skipping discord post`. |
| Posts only for dev test games but not real ones | Inverted dev-mode filter — should not be possible from code, but worth checking `GameRoom.ts` if it ever happens. |
| `webhook returned non-2xx (status=401)` log line | Webhook URL was revoked in Discord. Regenerate the webhook, paste the new URL into the env file, `pm2 restart --update-env`. |
| `webhook returned non-2xx (status=429)` log line | Hitting Discord's rate limit (~30 req/60s/channel). Realistic load shouldn't trigger this; if it does, batching is the fix — not implemented yet. |
| `webhook post failed: AbortError` log line | Network timeout to discord.com (5s). Usually transient. |

### Why a separate webhook for prod

Production game/account activity is signal-rich for the team but doesn't belong in the public release announcement channel that `DISCORD_WEBHOOK_LIVE` posts to. The app webhook on prod points at a private engineering channel; the deploy-success webhook still points at the public release channel.

## Related

- [Deployment — GitHub Token](Deployment-GitHub-Token) — the same `GITHUB_TOKEN` powers the chart + stats enrichment on the merge embed.
- [carkedit-deploy README — Optional env vars](https://github.com/bh679/carkedit-deploy#optional-env-vars) — full env-var table for the deploy service.
- [carkedit-deploy/src/notifications/](https://github.com/bh679/carkedit-deploy/tree/main/src/notifications) — Discord embed builder, merge batcher, github-stats provider source.
- [carkedit-api/src/services/discord/webhook.ts](https://github.com/bh679/carkedit-api/blob/main/src/services/discord/webhook.ts) — App-event embed builder + poster.

[Home](Home) > Discord Webhooks

# Deployment — Discord Webhooks

The `carkedit-deploy` service drives two distinct Discord notification flows:

- **Deploy-success embeds** — fire when `/api/admin/deploy/<target>` finishes a real deploy. The first success in a release window POSTs a new embed; subsequent successes within the window (default 15 min) PATCH the same message to combine targets into a single "CarkedIt is live" embed with a row per target. The window is fresh per tier — see [Combined deploy notifications](#combined-deploy-notifications). Self-deploys (`target=deploy`) bypass the session and post a standalone embed to the dev channel.
- **PR-merge feed** — fires when a PR is merged to `main` in any of the three repos. Posts a debounced (~60s) Discord embed listing the merged PRs and an enrichment chart of recent commit activity.

This page documents the full setup on each tier — the GitHub Action workflow in each repo, the Apache reverse-proxy rule, the bearer token, the GitHub Actions secret, the Discord webhook URL env vars, and how they persist across reboots.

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
2. Each subsequent deploy success within the window (default 15 min from the first POST) **PATCHes the existing message** with a combined embed — title becomes `"CarkedIt is live"`, description lists each target with its version, and the fields show one row per target.
3. After the window expires, the in-memory session resets — the next deploy POSTs a fresh message.

Rare single-target releases (only the client tagged, for example) just stay as a single-target embed; the system detects the count at render time.

`target=deploy` (self-deploys of the deploy service itself) bypass the session and post a standalone "Dev deploy: deploy @ vX" embed to the dev channel. They should never roll into a public release message.

Tune via `DISCORD_SESSION_WINDOW_MS` (see the [env var table](#required-pieces)). To disable combining for debugging, set it to a tiny value (e.g. `100`).

## Required pieces

| Piece | Where it lives | Notes |
|---|---|---|
| `.github/workflows/notify-merge.yml` | In each of the 3 repos | Identical content across repos. Fires on `pull_request` `closed` events into `main`. |
| `DEPLOY_TOKEN_MERGE_NOTIFY` secret | Each repo's GitHub Actions secrets | Same value across all 3 repos. Used as the `Bearer` value in the workflow's POST. |
| `.deploy-token-merge-notify` | `/home/bitnami/server/` on the **prod** box | File the deploy service compares the bearer against. Must match `DEPLOY_TOKEN_MERGE_NOTIFY`. Mode `600`, owner `bitnami:bitnami`. |
| Apache `ProxyPass /api/admin/notify/` | Each tier's Apache vhost (only **prod** matters operationally) | Sibling rule to the existing `/api/admin/deploy/` ProxyPass. Without this, requests fall through to carkedit-api on `:4500` and get a `Cannot POST` 404. |
| `DISCORD_WEBHOOK_DEV` env var | Each box's `/home/bitnami/server/.env-carkedit-deploy` | The dev-channel webhook URL. Powers **both** dev-tier deploy successes AND the PR-merge feed (consolidated into one env var). |
| `DISCORD_WEBHOOK_LIVE` env var | Prod box's env file | Production release announcement channel. |
| `DISCORD_WEBHOOK_STAGING` env var | Staging box's env file | Staging "ready for QA" channel. |
| `GITHUB_TOKEN` env var | Each box's env file | Powers the enrichment chart + Commits (3mo) + PRs merged fields. See [Deployment — GitHub Token](Deployment-GitHub-Token). |
| `DISCORD_SESSION_WINDOW_MS` env var (optional) | Each box's env file | How long a deploy-success message stays open for combining additional successes via PATCH. Default `900000` (15 min). See [Combined deploy notifications](#combined-deploy-notifications). |

## Hosts

| Tier | Host | SSH | Discord webhook env var(s) needed |
|---|---|---|---|
| Dev | `dev.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@dev.play.carkedit.com` | `DISCORD_WEBHOOK_DEV` only (no merge feed runs on this box) |
| Staging | `staging.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@staging.play.carkedit.com` | `DISCORD_WEBHOOK_STAGING` only |
| Live | `play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@play.carkedit.com` | `DISCORD_WEBHOOK_LIVE` **and** `DISCORD_WEBHOOK_DEV` (merge feed runs here, posts to #dev-updates) |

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

## Hard-fail safety net

The `notify-merge.yml` workflow is configured to **`exit 1`** on any HTTP ≥ 400 from the notify endpoint (it does **not** swallow errors silently). This is intentional — the workflow's only purpose is the Discord post, so a silent 404 would just hide regressions of this entire setup. If you ever see a green run with no Discord post, that's a bug in this safety net.

## Related

- [Deployment — GitHub Token](Deployment-GitHub-Token) — the same `GITHUB_TOKEN` powers the chart + stats enrichment on the merge embed.
- [carkedit-deploy README — Optional env vars](https://github.com/bh679/carkedit-deploy#optional-env-vars) — full env-var table for the deploy service.
- [carkedit-deploy/src/notifications/](https://github.com/bh679/carkedit-deploy/tree/main/src/notifications) — Discord embed builder, merge batcher, github-stats provider source.

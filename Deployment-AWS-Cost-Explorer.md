[Home](Home) > AWS Cost Explorer

# Deployment — AWS Cost Explorer

The financial dashboard's **SERVER COSTS (AWS)** panel pulls live infrastructure spend from the AWS Cost Explorer API. This page documents the IAM credentials it needs and how they are configured on each tier.

## Overview

`carkedit-api` exposes `GET /api/carkedit/costs/aws`, role-gated by `requireQA()` (QA or Admin). On each call it:

1. Reads `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` from the environment. If either is missing it returns `{ "configured": false, "message": "AWS credentials not configured" }`, which renders the greyed-out "AWS credentials not configured" banner on `/financial-dashboard.html`.
2. Calls Cost Explorer `GetCostAndUsage` (monthly granularity, grouped by `SERVICE`) via `@aws-sdk/client-cost-explorer`.
3. Returns per-service and per-month cost totals to the dashboard.

The credentials are **account-global** — Cost Explorer returns the same data regardless of which box asks — so the **same** key is used on dev, staging, and prod.

## Prerequisites

- **Cost Explorer enabled** in the AWS account (Billing & Cost Management → Cost Explorer). First enablement can take ~24h to backfill history.
- An **IAM user** (e.g. `carkedit-cost-reader`) with a single permission, **`ce:GetCostAndUsage`**:
  ```json
  { "Version": "2012-10-17",
    "Statement": [ { "Effect": "Allow", "Action": ["ce:GetCostAndUsage"], "Resource": "*" } ] }
  ```
  Cost Explorer actions don't support resource-level scoping, so `Resource` must be `*`.
- The **`@aws-sdk/client-cost-explorer`** dependency (already in `carkedit-api/package.json`).

## Environment Variables

Set in each box's `/home/bitnami/server/carkedit-api/.env` (mode `600`, owner `bitnami:bitnami`):

| Variable | Required | Description | Example |
|---|---|---|---|
| `AWS_ACCESS_KEY_ID` | Yes | IAM access key ID for the cost-reader user | `AKIA…` (20 chars) |
| `AWS_SECRET_ACCESS_KEY` | Yes | Matching secret access key | (40 chars) |
| `AWS_COST_REGION` | No | Cost Explorer **API** region — leave `us-east-1`. This is the CE endpoint region, not where resources run; CE only answers on `us-east-1`. Defaults to `us-east-1` if unset. | `us-east-1` |

`carkedit-api` loads `.env` via `import "dotenv/config"` at process start, so changes need a `pm2 restart carkedit-api --update-env` to take effect.

## Hosts

The same credentials go on all three boxes.

| Tier | Host | SSH |
|---|---|---|
| Dev | `dev.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@dev.play.carkedit.com` |
| Staging | `staging.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@staging.play.carkedit.com` |
| Live | `play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@play.carkedit.com` |

## Deployment Procedure

On each box, append the three vars to the api env file, then restart and persist:

```bash
# 1. Back up first
cp -a /home/bitnami/server/carkedit-api/.env \
      /home/bitnami/server/carkedit-api/.env.bak.$(date +%Y%m%d-%H%M%S)

# 2. Append the credentials
cat >> /home/bitnami/server/carkedit-api/.env <<'ENV'

# --- AWS Cost Explorer (financial dashboard) ---
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_COST_REGION=us-east-1
ENV
chmod 600 /home/bitnami/server/carkedit-api/.env

# 3. Apply without losing pm2 state
pm2 restart carkedit-api --update-env
pm2 save
```

`pm2 save` writes the env into `~/.pm2/dump.pm2`, which `pm2 resurrect` reads on boot.

> **Keep the secret out of shell history / chat.** Rather than typing the values, `scp` a local `KEY=VALUE` file to the box, merge it into `.env` server-side, then `shred -u` the temp file. The values then travel only over the encrypted SSH channel and never appear in a terminal log.

### Persistence across deploys

`.env` is **gitignored**. The api deploy runs `git fetch` → `git reset --hard <sha>` → `npm ci` → `npm run build` → `pm2 reload carkedit-api` — none of which touch untracked files — so the credentials survive every deploy. No re-entry is needed after a release.

## Rollback Procedure

```bash
# Restore the most recent backup
cp -a "$(ls -1t /home/bitnami/server/carkedit-api/.env.bak.* | head -1)" \
      /home/bitnami/server/carkedit-api/.env
pm2 restart carkedit-api --update-env && pm2 save
```

To **revoke** access entirely, deactivate or delete the access key in IAM (or delete the `carkedit-cost-reader` user). The dashboard reverts to the "not configured" banner.

## Health Check

1. **Dashboard** — open `https://<tier>.play.carkedit.com/financial-dashboard.html` while logged in as **QA or Admin**. The "AWS credentials not configured" banner is gone and the SERVER COSTS (AWS) panel renders.
2. **Process** — `pm2 describe carkedit-api | grep status` shows `online`.
3. **Logs** — `pm2 logs carkedit-api --lines 50 --nostream` shows no `AWS cost fetch error` after a dashboard load.

## Known Caveats

- **Costs may read $0 / empty even when credentials work.** The endpoint filters to a cost-allocation tag: `Filter: { Tags: { Key: "CarkedIt", Values: [""], MatchOptions: ["EQUALS"] } }` (in `carkedit-api/src/index.ts`). For non-zero data the `CarkedIt` user-defined tag must be **activated** in Billing → Cost Allocation Tags **and** present on the resources. The `Values: [""]` empty-string match is suspect and likely needs revisiting. This is independent of credentials — a $0 panel still proves the keys work.
- **Cost Explorer charges $0.01 per API request** — one per dashboard fetch. Negligible but non-zero.
- `AWS_COST_REGION` is the **CE API** region, not your resource region. Keep it `us-east-1`.

## Failure Modes

| Symptom | Likely cause |
|---|---|
| "AWS credentials not configured" banner persists | `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` empty/missing in the api `.env`, or `pm2 restart` ran without `--update-env`. |
| Panel loads but every value is `$0` | Tag filter matched nothing — activate the `CarkedIt` cost-allocation tag and tag resources (see caveats). |
| `AWS cost fetch error` in `pm2 logs` with `AccessDenied` | IAM user lacks `ce:GetCostAndUsage`. |
| `AWS cost fetch error` with `UnrecognizedClient` / `InvalidClientTokenId` | Wrong or deactivated access key. |
| HTTP 401 on the request | Caller isn't logged in as QA/Admin — `requireQA()` rejects. Not a credentials problem. |

## Related

- [Deployment — GitHub Token](Deployment-GitHub-Token) — another per-box `.env` secret with the same persistence model.
- [Deployment — Discord Webhooks](Deployment-Discord-Webhooks) — per-tier env vars on `carkedit-api` / `carkedit-deploy`.
- [Roles & Permissions](Roles-and-Permissions) — the QA/Admin gate (`requireQA`) on the costs endpoint.

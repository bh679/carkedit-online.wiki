[Home](Home) > GitHub Token

# Deployment — GitHub Token

The `carkedit-deploy` service reads commits, tags, and `package.json` versions from `api.github.com` on every cache miss, and creates promotion tags on `dev` and `staging`. One of the three repos it reads — `bh679/carkedit-deploy` itself — is **private**, so the service needs a GitHub Personal Access Token (PAT) to authenticate. This page covers initial setup, rotation, and verification across the three boxes.

## Purpose

The `GITHUB_TOKEN` env var is consumed by four modules in the deploy service:

- `src/commits.ts` — powers the [Deploy Recent Commits](Deploy-Recent-Commits) timeline.
- `src/repo-versions.ts` — powers the `target` column of the [Deploy Versions Table](Deploy-Versions-Table).
- `src/github-stats.ts` — powers the per-repo stats embedded in Discord merge notifications.
- `src/tags.ts` — reads tag listings AND **creates new tag refs** for the [Deploy Promote Build](Deploy-Promote-Build) panel (the dev → staging and staging → prod buttons).

Without a valid token:

- All read modules degrade gracefully (other repos still render).
- The `carkedit-deploy` row/column shows an error or `—`.
- Anonymous GitHub rate limit (60 req/hr/IP) replaces the authenticated limit (5000 req/hr/token), which is easy to exhaust at the 5-minute cache TTL.
- **Promote-build buttons fail** with `github 401` / `github 403` per repo in the result list, since tag creation requires authenticated write access.

## Token type and scopes

| Option | Scope / permission | Notes |
|---|---|---|
| Fine-grained PAT (recommended) | Repository access: all 3 `bh679/carkedit-*` repos. Permissions: **Contents: Read and Write** | Write is required on all three repos so the Promote build panel can create `vs<version>` / `v<version>` tags. |
| Classic PAT (fallback) | `repo` scope (full) | Works but grants more access than needed. |

The token needs **Contents: Write** to create promotion tag refs from the Promote build panel. On environments that never run the promote-build flow (typically prod, since prod tags are created from staging), a read-only token still works for the existing reads — the panel will just surface a 403 per repo if anyone clicks the buttons. Set an expiry of 12 months or less and rotate before expiry.

## Where the token lives

On each of the three Lightsail boxes:

- `~/.bashrc` carries an `export GITHUB_TOKEN=...` line so future shells inherit it.
- pm2's saved dump (`~/.pm2/dump.pm2`, written by `pm2 save`) carries the value in the carkedit-deploy app's env, so `pm2 resurrect` on boot restores it.

The carkedit-deploy `ecosystem.config.cjs` does **not** reference `GITHUB_TOKEN` directly — it relies on `pm2 restart --update-env` to pull the value from the current shell. See [Caveat](#caveat) below.

## Hosts

| Tier | Host | SSH |
|---|---|---|
| Dev | `dev.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@dev.play.carkedit.com` |
| Staging | `staging.play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@staging.play.carkedit.com` |
| Live | `play.carkedit.com` | `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@play.carkedit.com` |

## Initial setup

Run on **each** of the three hosts. Replace `<TOKEN>` with the PAT value — do not paste it into chat or commit it to git.

```bash
# Idempotent: remove any prior GITHUB_TOKEN export, then append the new one
sed -i.bak '/^export GITHUB_TOKEN=/d' ~/.bashrc
rm -f ~/.bashrc.bak
echo "export GITHUB_TOKEN=<TOKEN>" >> ~/.bashrc

# Make the running pm2 process pick it up, then persist for next boot
export GITHUB_TOKEN=<TOKEN>
pm2 restart carkedit-deploy --update-env
pm2 save
```

## Rotation

Use this procedure when a token is approaching expiry, may have leaked, or has been revoked.

1. **Mint a new PAT** on GitHub with the scopes from [Token type and scopes](#token-type-and-scopes). Do **not** revoke the old one yet — keep both valid through verification.
2. **Apply on each host** with the [Initial setup](#initial-setup) snippet, using the new token value. The `sed -i` line ensures the old export is replaced rather than duplicated.
3. **Verify** with the checks in [Verification](#verification). Confirm `"ghTokenSet":true` and `errors: {}` on all three hosts before moving on.
4. **Revoke the old PAT** on GitHub once verification is green on dev, staging, and prod.

Tokens rotate **independently per host** — you can stage a rollout (dev first, wait a few minutes, then staging, then prod) if you want a canary.

## Verification

Run after setup or rotation. Each check should pass on every host.

### 1. pm2 startup log

```bash
pm2 logs carkedit-deploy --lines 300 --nostream | grep -o '"ghTokenSet":[^,}]*' | tail -1
```

Expected output: `"ghTokenSet":true`

### 2. `/commits` endpoint

```bash
curl -s http://127.0.0.1:4501/api/admin/deploy/commits | python3 -c \
  'import sys,json; d=json.load(sys.stdin); print("errors:", d.get("errors")); print("repos:", sorted({c["repo"] for c in d["commits"]}))'
```

Expected output:

```
errors: {}
repos: ['carkedit-api', 'carkedit-deploy', 'carkedit-online']
```

### 3. Deploy UI footer

Open the per-tier deploy dashboard:

- https://dev.play.carkedit.com/deploy
- https://staging.play.carkedit.com/deploy
- https://play.carkedit.com/deploy

The red `carkedit-deploy: api.github.com 404 for carkedit-deploy/commits` footer should be gone, and the timeline should include commits with the `deploy` repo chip.

## Failure modes

| Symptom | Likely cause |
|---|---|
| `"ghTokenSet":false` in the startup log | Token never reached the process — check `~/.bashrc` and that `pm2 restart --update-env` was used (not bare `pm2 restart`). |
| `carkedit-deploy: api.github.com 404` in the UI footer | Token missing, expired, or scoped to the wrong repo. |
| `carkedit-deploy: api.github.com 401` in the UI footer | Token is present but invalid (revoked, malformed, or wrong type). |
| `—` in the `deploy` column of the versions table | Same root cause as 404 above — `repo-versions.ts` uses the same token. |
| All three repos error simultaneously with `403` | Rate-limit exhaustion — the token may have been used heavily elsewhere, or the cache TTL has been lowered. |

## Caveat

`~/.bashrc` + `pm2 save` is durable across `pm2 resurrect` on boot, but **not** across a full `pm2 delete carkedit-deploy && pm2 start ecosystem.config.cjs` cycle — the new process starts with only the env keys listed in `ecosystem.config.cjs`, which does not currently include `GITHUB_TOKEN`.

If you need belt-and-braces durability, add this to the `env` block in `carkedit-deploy/ecosystem.config.cjs`:

```js
GITHUB_TOKEN: process.env.GITHUB_TOKEN,
```

With that line in place, `pm2 start ecosystem.config.cjs` inherits the value from the current shell — which `~/.bashrc` already provides.

## Related

- [Deploy Versions Table](Deploy-Versions-Table) — uses the same token for the `target` column.
- [Deploy Recent Commits](Deploy-Recent-Commits) — uses the same token for the timeline.
- [carkedit-deploy README — env vars](https://github.com/bh679/carkedit-deploy#optional-env-vars) — full list of optional env vars on the deploy service.

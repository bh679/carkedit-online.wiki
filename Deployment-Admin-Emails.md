[Home](Home) > Admin Email Allowlist

# Deployment — Admin Email Allowlist

`ADMIN_EMAILS` is an env-var allowlist of email addresses that `carkedit-api` auto-grants the **Admin** role on their next *verified* sign-in, so a freshly-provisioned or rebuilt environment re-grants the owner instead of stranding them as a `Host`.

## Overview

Each authenticated request passes through `upsertUserFromFirebase` (in `carkedit-api/src/db/users.ts`), which resolves the signed-in user. After resolving the row, `applyAdminAllowlist` runs:

1. It reads `ADMIN_EMAILS` (via `carkedit-api/src/auth/admin-emails.ts`) — a comma / whitespace / newline separated list, normalised to lowercase.
2. If the request's email is **verified** (`email_verified === true` in the Firebase token) **and** is on the list **and** the row is not already `Admin`, it promotes the row to `Admin` (dual-writing `is_admin`).
3. Otherwise it leaves the row unchanged.

This solves the "my admin role reset" case after an environment rebuild: a new/empty database re-grants the owner automatically on their first verified sign-in. It complements the one-time bootstrap endpoint `POST /api/carkedit/admin/bootstrap`, which promotes the caller only while **no** admin exists yet.

**Security model:**

- **Verified-only.** Promotion requires `email_verified` (Google sign-ins are always verified; email/password accounts must verify their email — a password reset also verifies it). An unverified email/password signup using an allowlisted address can never self-promote.
- **Additive only.** The allowlist never demotes anyone and never touches non-allowlisted users. To remove an admin, demote them in the admin panel **and** remove them from `ADMIN_EMAILS` (otherwise they are re-granted on next sign-in).
- **Exact match.** Matching is case-insensitive but exact — `owner+tag@example.com` is **not** `owner@example.com` (plus-addresses are distinct identities).

## Environment Variables

Set in each box's `/home/bitnami/server/carkedit-api/.env` (mode `600`, owner `bitnami:bitnami`):

| Variable | Required | Description | Example |
|---|---|---|---|
| `ADMIN_EMAILS` | No | Comma-separated emails auto-granted `Admin` on verified sign-in. Unset/empty disables the feature (no one is auto-promoted). | `owner@example.com, ops@example.com` |

`carkedit-api` loads `.env` via `import "dotenv/config"` at process start, so changes need a `pm2 restart carkedit-api --update-env` to take effect.

## Hosts

Unlike account-global secrets, `ADMIN_EMAILS` is **per-environment** — set only the addresses that should be admin on that tier. Each tier has its **own Firebase project and database**, so a person's identity and admin row are separate per tier.

| Tier | Host | Firebase project | `ADMIN_EMAILS` |
|---|---|---|---|
| Dev | `dev.play.carkedit.com` | `carkeditdev` | `brennan@brennanhatton.com` |
| Staging | `staging.play.carkedit.com` | `carkedit-staging` | Opt-in (unset by default) |
| Live | `play.carkedit.com` | `carkedit-5cc8e` | Opt-in (unset by default) |

SSH: `ssh -i ~/.ssh/lightsail-carkedit.pem bitnami@<tier>.play.carkedit.com`

## Deployment Procedure

On the target box, append the var to the api env file, then restart and persist:

```bash
# 1. Back up first
cp -a /home/bitnami/server/carkedit-api/.env \
      /home/bitnami/server/carkedit-api/.env.bak.$(date +%Y%m%d-%H%M%S)

# 2. Append the allowlist
cat >> /home/bitnami/server/carkedit-api/.env <<'ENV'

# --- Admin allowlist (auto-grant Admin on verified sign-in) ---
ADMIN_EMAILS=owner@example.com
ENV
chmod 600 /home/bitnami/server/carkedit-api/.env

# 3. Apply without losing pm2 state
pm2 restart carkedit-api --update-env
pm2 save
```

### Persistence across deploys

`.env` is **gitignored**. The api deploy runs `git fetch` → `git reset --hard <sha>` → `npm ci` → `npm run build` → `pm2 reload carkedit-api` — none of which touch untracked files — so `ADMIN_EMAILS` survives every deploy. No re-entry is needed after a release.

## Rollback Procedure

```bash
# Restore the most recent backup
cp -a "$(ls -1t /home/bitnami/server/carkedit-api/.env.bak.* | head -1)" \
      /home/bitnami/server/carkedit-api/.env
pm2 restart carkedit-api --update-env && pm2 save
```

To **disable** auto-grant entirely, blank out or remove the `ADMIN_EMAILS` line and restart. Existing admins keep their role (the allowlist never demotes) — remove them in the admin panel separately if needed.

## Health Check

1. **Process** — `pm2 describe carkedit-api | grep status` shows `online`.
2. **Behaviour** — sign in (Google, so the email is verified) with an allowlisted address on a row that is currently `Host`; the role becomes `Admin`. Read-only DB check on the box:
   ```bash
   cd /home/bitnami/server/carkedit-api && node <<'NODE'
   const db = require('better-sqlite3')('data/games.db', { readonly: true });
   console.log(db.prepare("SELECT email, role, is_admin FROM users WHERE lower(email)='owner@example.com'").all());
   NODE
   ```

## Failure Modes

| Symptom | Likely cause |
|---|---|
| Allowlisted user stays `Host` after signing in | They signed in with an **unverified** email/password account — by design, only `email_verified` identities are promoted. Use Google (always verified) or verify the email (a password reset verifies it). |
| Allowlisted user stays `Host` (verified) | `ADMIN_EMAILS` empty/missing in the api `.env`, or `pm2 restart` ran without `--update-env`. The address must match **exactly** (plus-addresses differ). |
| A demoted admin keeps coming back as `Admin` | Their email is still in `ADMIN_EMAILS`; remove it as well as demoting them. |

## Related

- [Roles & Permissions](Roles-and-Permissions) — the `Player < Host < QA < Admin` hierarchy and role gates.
- [Require Signup to Host](Require-Signup-to-Host) — the lobby account flow that surfaced this.
- [Deployment — AWS Cost Explorer](Deployment-AWS-Cost-Explorer) — another per-box `.env` setting with the same persistence model.

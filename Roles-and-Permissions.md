[Home](Home) > Roles & Permissions

# Roles & Permissions

Four-tier role-based access control: **Player < Host < QA < Admin**. Higher tiers inherit every permission of the tiers below.

## Permission matrix

| Permission | Admin | QA | Host | Player |
|---|:-:|:-:|:-:|:-:|
| User-role management (`PATCH /users/:id/role`) | ✓ | | | |
| Toggle pack `official` flag | ✓ | | | |
| Set pack `base_cost_usd` | ✓ | | | |
| API server restart, secret-key health check | ✓ | | | |
| List all users (`GET /users`) | ✓ | | | |
| Deployment (trigger via `carkedit-deploy` token) | ✓ | ✓ | | |
| Image generation (FLUX / Leonardo) | ✓ | ✓ | | |
| Image-gen cost dashboards (`/costs/*`) | ✓ | ✓ | | |
| Stats dashboards, game history, surveys, dev tools | ✓ | ✓ | | |
| Real player/host names + emails in stats ([PII Masking](Stats-PII-Masking)) | ✓ | | | |
| Toggle pack `is_dev` flag | ✓ | ✓ | | |
| Create / edit own extension packs | ✓ | ✓ | ✓ | |
| Host a game session | ✓ | ✓ | ✓ | |
| Play games, join rooms, browse public packs | ✓ | ✓ | ✓ | ✓ |

## Who's what

- **Player** — anyone not signed in. No Firebase token, no DB row. Can play games, join rooms, browse the public pack marketplace.
- **Host** — default for any signed-up user. Can create extension packs and host game sessions. Doesn't see the admin dashboard.
- **QA** — manually promoted by an Admin via the user-management page. Adds image-gen access, cost dashboards, stats, dev tools, and the ability to trigger a deployment. Cannot manage other users' roles.
- **Admin** — full access. Can promote/demote other users and toggle pack-level flags. Admins cannot demote themselves (server-side guard prevents locking everyone out — promote another admin first).

## How to promote a user

1. Sign in to https://play.carkedit.com/admin-users.html as an Admin.
2. Find the user in the table and pick their target role from the dropdown.
3. The change is live immediately — the user's next request sees the new role.

The legacy "Make Admin / Remove Admin" toggle endpoint (`PATCH /users/:id/admin`) still works for now; it dual-writes the role (`Admin` ↔ `Host`). It will be removed once the `is_admin` column is dropped — see the [out-of-scope follow-ups in the original RFC](https://github.com/bh679/carkedit-api/pull/123).

## Deploy tokens

The `carkedit-deploy` service uses a separate bearer-token auth (the `.deploy-token-*` files on the prod box), independent of Firebase. **Treat deploy-token issuance as a QA-tier privilege** — only hand the token to users you would promote to QA or Admin. See [Deployment — Discord Webhooks](Deployment-Discord-Webhooks) for the token list and rotation procedure.

## Implementation

- **Schema:** `users.role` column on the SQLite users table; backfilled at boot from `is_admin`. `is_admin` is retained one release cycle for rollback safety (dual-write).
- **Middleware:** `requireRole(min)` factory in `carkedit-api/src/middleware/auth.ts`, with `requireAdmin`/`requireQA`/`requireHost` convenience exports.
- **Source of truth:** `carkedit-api/src/auth/roles.ts` — role enum + rank table + `hasRole()` helper.
- **Frontend:** `js/components/admin-header.js` filters nav links by `opts.role` (callers pass `currentUser.role`; default `Admin` for back-compat with pages that haven't been updated yet).
- **Host gate:** the "Host a game session" row is enforced at room creation by `GameRoom.onCreate` (`carkedit-api/src/rooms/hostAuth.ts`), which verifies the Firebase token and requires `hasRole(user, 'Host')`. Joining a room stays open to Players. See [Require Signup to Host](Require-Signup-to-Host).

Shipped in carkedit-api v0.02.0008 / carkedit-online v1.06.0192.

## Related

- [Require Signup to Host](Require-Signup-to-Host) — enforcement of the Host-tier "host a game session" permission at room creation.
- [Deployment — Discord Webhooks](Deployment-Discord-Webhooks) — deploy bearer-token setup, now flagged as QA-tier privilege.
- [Deployment — Required API Version](Deployment-Required-API-Version) — how the client gates itself to a minimum API version.
- [Stats — PII Masking](Stats-PII-Masking) — the Admin-only gate on real player names, emails and avatars in the stats surfaces.

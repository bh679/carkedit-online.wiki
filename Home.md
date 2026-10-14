# carkedit-online Wiki

Client-side documentation for [carkedit-online](https://github.com/bh679/carkedit-online) — the CarkedIt online card game web app.

Backend / API docs live in the [carkedit-api wiki](https://github.com/bh679/carkedit-api/wiki). Cross-cutting architecture docs live in the [CarkedIt orchestrator wiki](https://github.com/bh679/CarkedIt/wiki).

---

## Features

- [Eulogy Wildcards](Eulogy-Wildcards) — BYE Wildcard Eulogy cards now survive card normalisation (`special: 'wildcard'`) and are checked via a shared `isWildcard()` helper, so pass-the-phone games deal exactly the configured number and Phase 4 lists every holder (v1.14.0011)
- [Single Player](Single-Player) — solo mode: pick your favourite of two cards, twice, then the two favourites face off, for each of DIE, LIVE and BYE; ends with a Your Story summary of the three picks. Shareable `/?solo=1` link anyone can play from, plus a copy-link button on the summary; the menu button is admin-only while trialled; **Done** on the eulogy screen gets a Claude-written life story you can **Share** as an image or to socials (v1.16.0005)
- [Admin — Brand Requests](Admin-Brand-Requests) — the `/admin-brands` partner-brand review screen, now showing which Champion plan (Basic / Pro / Ultimate) each brand signed up on in a new Plan column between Name and Owner; tier names read from the shared `js/config/plans.js` catalog, and brands with no recognised plan render a muted `—` (v1.14.0001)
- [Sign-In Return After Redirect](Sign-In-Return-After-Redirect) — mobile Google sign-in (full-page `signInWithRedirect`) now returns the player to the screen they signed in from — e.g. Create Room with their typed name/birthday intact — via a one-shot sanitized `sessionStorage` snapshot; also guards the boot chain against router.js double-evaluation (v1.12.0000)
- [Forgot Password](Forgot-Password) — a "Forgot password?" link on both email sign-in forms (login modal + inline lobby form, Sign In mode only) that sends a Firebase password-reset email and shows an in-place "Reset email sent — check your inbox" confirmation; empty/invalid email and rate-limit errors reuse the existing error UI. Client-only via `sendPasswordReset()` + a new `loginNotice` state field (v1.09.0002)
- [Game Modes](Game-Modes) — a new game defaults to **1 round** ("Normal", the silent default in the lobby); the 2-round game is renamed "Classic". Mode is derived from settings (rounds / ultra-quick / optional-card-play), the server seeds `rounds = 1` for online rooms, and the settings summary hides the default while chipping any non-default mode (v1.09.0000 / carkedit-api v0.03.0000)
- [My Games](My-Games) — the Manage Account → My Games list is scoped to the signed-in account: a new account starts empty and games never bleed across accounts sharing a browser. Loads your own games from `GET /api/carkedit/games/mine` (filtered by `host_user_id`), with a per-account local cache fallback (v1.08.0012 / carkedit-api v0.02.0020)
- [How to Play](How-to-Play) — standalone `/how-to-play` page linked from the menu; two tabs — Set Up a Game (3 steps with gold *Free Account Required* / green *No Account Required* badges + a video-call tip) and How It Works (the goal, three decks, four phases) — plus a "Start a Game" button that deep-links to the create-room screen via `?host=1` (v1.08.0011)
- [Require Signup to Host](Require-Signup-to-Host) — hosting an online game requires a free account (Firebase sign-in, Host role), enforced server-side in `GameRoom.onCreate`; joining stays guest-free. Two-step lobby with an in-page Google / Email account flow and a profile button in the header; new accounts start nameless (v1.08.0009 / carkedit-api v0.02.0019)
- [Online Rejoin On Reload](Online-Rejoin-On-Reload) — accidental tab reloads during an online game restore the player into their seat, hand, and turn via Colyseus `reconnect` + `sessionStorage` token persistence, with card preload awaited so illustrations render on first paint (v1.07.0000 / carkedit-api v0.02.0012)
- [Pitch Order](Pitch-Order) — pitching now starts with the player immediately after The Living Dead and wraps clockwise past the LD, both in multiplayer and offline scaffold (v1.06.0202 / carkedit-api v0.02.0011)
- [Touch Swipe Navigation](Touch-Swipe-Navigation) — swipe and drag gestures for card lists and full-screen previews (v1.06.0084)
- [Deploy Versions Table](Deploy-Versions-Table) — at-a-glance Live × Staging × Dev × {api, client, deploy} matrix at the top of `/deploy.html` showing target vs deployed version with ✓/⚠/✗ icons (v1.06.0179 / carkedit-deploy v0.01.0013)
- [Deploy Recent Commits](Deploy-Recent-Commits) — single chronological timeline of recent commits across all three repos with tag chips and Live/Staging/Dev badges, shown below the versions table on `/deploy.html` (carkedit-deploy v0.04.0000)
- [Deploy Promote Build](Deploy-Promote-Build) — two env-aware buttons on `/deploy.html` that create `vs<version>` / `v<version>` tags on all 3 repos to promote a build from dev → staging → production (carkedit-deploy v0.15.0002)
- [Deploy Concurrent Deploys](Deploy-Concurrent-Deploys) — server-side FIFO queue inside `carkedit-deploy` so the Promote burst's three simultaneous deploys land on the first click instead of two getting HTTP 409 (carkedit-deploy v0.18.0000)
- [Deploy Auto-Poll](Deploy-Auto-Poll) — dev-tier background poller that watches the currently-deployed non-main branch for new commits and self-deploys when the upstream HEAD drifts, closing the gap when the GitHub Actions webhook misfires (carkedit-deploy v0.20.0001)
- [Stats Page — Users Section](Stats-Page-Users-Section) — per-player demographics table on the stats dashboard with games played, total time, first/last game dates, and identity verification via hashed host IP and host user_id (v1.06.0184 / carkedit-api v0.02.0006)
- [Stats Page — Filter Chips](Stats-Page-Filter-Chips) — counts on every filter button plus status / length / players chip rows with click-to-hide and a `Started` cycle option (v1.06.0186 / carkedit-api v0.02.0006)
- [Stats Page — See All Pages](Stats-Page-See-All-Pages) — "See all" button beside Load more on Games + Survey Responses, opening dedicated full-page views at `/stats-games.html` and `/stats-surveys.html` with filter pass-through via URL (v1.06.0186)
- [Stats Page — Prod Preview](Stats-Page-Prod-Preview) — UI toggle on `/stats.html` and `/stats-games.html` that flips data fetching from local to live production data, with a red banner, `?source=prod` URL persistence, and mutation buttons disabled while previewing prod (v1.06.0194)
- [Stats — PII Masking](Stats-PII-Masking) — real player/host names, emails and avatars are Admin-only; everyone else gets server-masked values, enforced by the API rather than the browser (v1.12.0003 / carkedit-api v0.04.0008)
- [Stats Page — Game Detail](Stats-Page-Game-Detail) — click-to-expand inline panel revealing settings, players, phases, issues, and debug info for a game. Shared `js/components/game-detail.js` powers both `/stats.html` and `/stats-games.html` (v1.06.0202, hotfix v1.06.0203)

---

## Operations

- [Deployment — GitHub Token](Deployment-GitHub-Token) — what powers the private-repo reads on the deploy dashboard, plus the rotation procedure for dev / staging / prod.
- [Deployment — Discord Webhooks](Deployment-Discord-Webhooks) — full setup for the deploy-success embeds and the PR-merge feed: Apache proxy rule, bearer token, GitHub Actions secret, env vars per tier, persistence model, and failure-mode table.
- [Deployment — AWS Cost Explorer](Deployment-AWS-Cost-Explorer) — IAM credentials (`ce:GetCostAndUsage`) that power the financial dashboard's SERVER COSTS panel, set in each tier's `carkedit-api` `.env`, with apply / rollback procedure and the `CarkedIt` tag-filter caveat.
- [Deployment — Required API Version](Deployment-Required-API-Version) — auto-stamped `requiredApiVersion` in `package.json` + chained client → api deploy when the live api is older than required (v1.06.0188 / carkedit-deploy v0.15.0001)
- [Deployment — Anthropic API Key](Deployment-Anthropic-API-Key) — `ANTHROPIC_API_KEY` (+ optional `STORY_MODEL`) in each tier's `carkedit-api` `.env`, powering the single-player life story (carkedit-api v0.04.0016)
- [Deployment — Admin Email Allowlist](Deployment-Admin-Emails) — `ADMIN_EMAILS` env var that auto-grants Admin to verified allowlisted emails on sign-in, so a rebuilt environment re-grants the owner; per-box `.env`, verified-only, additive (carkedit-api v0.03.0001)
- [Roles & Permissions](Roles-and-Permissions) — 4-tier RBAC (Admin / QA / Host / Player), permission matrix, promotion flow, deploy-token policy (v1.06.0192 / carkedit-api v0.02.0008)

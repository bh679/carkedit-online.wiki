[Home](Home) > [Features](Features) > Deploy Promote Build

# Deploy Promote Build

A two-button panel on the dev deploy dashboard that promotes a build straight to production: **Reset to main**, then **Tag for production (v…)**. The staging tier was retired in November 2026 (carkedit-deploy v0.21.0005), so dev → production is the only promotion path.

Live URL: [dev.play.carkedit.com/deploy.html](https://dev.play.carkedit.com/deploy.html) (admin sign-in required)

## How It Works

Each of the three carkedit repos (`carkedit-api`, `carkedit-online`, `carkedit-deploy`) versions independently — the version lives in each repo's `package.json` on `main`. A production release is a `v<version>` git tag on each repo at `main` HEAD; pushing that tag fires the repo's `deploy-production.yml`.

| Button | Available on | Action |
|---|---|---|
| **Reset to main** | every env, when the env is not at its canonical ref | Deploys api, client and deploy back to the env's canonical ref — the `main` branch on dev, the latest `v*` tag on prod. Shows **"Already at main"** (disabled) when there's nothing to reset. |
| **Tag for production (v…)** | dev only, **and only when dev is at `main`** | Asks for confirmation, then creates `v<version>` tags on all 3 repos at `main` HEAD. Production deploys immediately. |

Both buttons render on every environment. Buttons that don't apply are greyed out with a tooltip explaining why.

### Shipping to production

1. On the dev deploy dashboard, click **Reset to main** if dev is running a feature branch, and wait for it to finish.
2. Click **Tag for production (v…)**.
3. Confirm the dialog: _"Ship main HEAD to PRODUCTION now?"_. Cancel sends nothing.

There is no staging or QA stop in between, which is why the button asks for confirmation.

### Why the button waits for dev to be at main

The server always tags each repo's `main` HEAD (it reads `package.json` from `main` — see [Click flow](#click-flow) step 3). If the dev server is running a feature branch, what you've been testing isn't what you'd ship. So the UI refuses to tag until **api, client and deploy are all deployed at `main`** on dev — the same check that powers the Reset button. The tooltip names the offending repos, e.g. _"Reset dev to main first — api not at main"_. Reset deploys api → client → deploy in order (see [Deploy Concurrent Deploys](Deploy-Concurrent-Deploys)); the tag button lights up when it finishes.

### Tag naming

The version in each tag comes from that repo's own `package.json` at the tagged commit. The three repos usually carry different versions in one batch — e.g. `v0.05.0005`, `v1.18.0010` and `v0.21.0005` from a single click.

Old `vs<version>` tags from the retired staging tier still exist in git. Nothing creates or deploys them any more: the production service rejects them (`tag_tier_mismatch`) and the Versions table ignores them.

### Click flow

1. The button POSTs to `/api/admin/deploy/tag?kind=v`, authenticated with the deploy bearer token.
2. The server checks it is running on the dev tier — 403 `env_mismatch` otherwise. Any `kind` other than `v` (including the old `vs`) is 400 `invalid_kind`. The server is the trust boundary; the disabled button is UX only.
3. For each repo in parallel, the server reads `main` HEAD SHA + `package.json` version and creates `refs/tags/v<version>` via `https://api.github.com/repos/bh679/<repo>/git/refs`.
4. The panel lists per-repo results (`✓ api: v0.05.0005`, `✗ online: github 422: Reference already exists`, …) and refreshes the Tags panel and Versions table.

Partial success is normal — if one repo's tag already exists, the other two still succeed and the failure is shown inline.

The three tag pushes each trigger a deploy workflow that POSTs to `carkedit-deploy` on prod; a FIFO queue serves them in order — see [Deploy Concurrent Deploys](Deploy-Concurrent-Deploys).

## Cross-repo dependency enforcement

Tags carry no version-dependency information. The client → api dependency travels in `package.json` via `requiredApiVersion` (see [Deployment — Required API Version](Deployment-Required-API-Version)). When a client `v<version>` tag deploys to prod, the deploy service reads `requiredApiVersion` and chains an api deploy of `v<requiredApiVersion>` first if needed.

## Screenshots

![Dev deploy dashboard, November 2026 — Live and Dev rows only, with Reset to main and Tag for production](images/deploy-dashboard-dev-no-staging-2026-11.jpg)

## Environment-tier matrix

| Env | Reset to main | Tag for production (v…) |
|---|---|---|
| dev | resets to the `main` branch | enabled **only when dev is at main**, after a confirm dialog |
| prod | resets to the latest `v*` tag | disabled — "Only available on the dev server" |

## Technical Notes

- **Endpoint:** `POST /api/admin/deploy/tag?kind=v` — auth required. Response: `{ ok, prefix, results: [{ repo, tag, sha, ok, error? }] }`. 200 full success, 207 partial, 403 `env_mismatch` off dev, 400 `invalid_kind` for anything but `v`.
- **GitHub permission:** the dev box's `GITHUB_TOKEN` needs **Contents: Write** to create tag refs. See [Deployment — GitHub Token](Deployment-GitHub-Token).
- **Cache invalidation:** a successful tag creation resets the in-memory Tags cache so the new tag shows on the next `/tags` poll.
- **History:** until November 2026 there was a staging tier — dev tagged `vs<version>` to deploy `staging.play.carkedit.com`, and staging tagged `v<version>` for production. carkedit-deploy v0.21.0004 let dev tag production directly; v0.21.0005 removed staging entirely (`ENV_TIER=staging` now refuses to boot).

## Related

- [Deploy Versions Table](Deploy-Versions-Table) — the version each env is supposed to run.
- [Deployment — Required API Version](Deployment-Required-API-Version) — the cross-repo dependency contract the tags flow through.
- [Deployment — GitHub Token](Deployment-GitHub-Token) — the token that powers tag creation.

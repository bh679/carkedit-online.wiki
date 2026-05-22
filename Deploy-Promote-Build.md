[Home](Home) > [Features](Features) > Deploy Promote Build

# Deploy Promote Build

A two-button panel on the deploy admin page that creates the `vs<version>` / `v<version>` tags used to promote a build from dev to staging, then staging to production. Each button is enabled only on the source environment for that promotion step.

Live URL: [play.carkedit.com/deploy.html](https://play.carkedit.com/deploy.html) (admin sign-in required)

## How It Works

Each of the three carkedit repos (`carkedit-api`, `carkedit-online`, `carkedit-deploy`) versions independently — the version lives in each repo's `package.json` on `main`. Promotion to staging or production is gated by a git tag on each repo at the commit being promoted.

The panel exposes two buttons:

| Button | Available on | Action |
|---|---|---|
| **Tag for staging (vs…)** | dev only | Creates `vs<version>` tags on all 3 repos at `main` HEAD |
| **Tag for production (v…)** | staging only | Creates `v<version>` tags on all 3 repos at `main` HEAD |

Both buttons render on every environment. The one that doesn't apply is greyed out with a tooltip naming the required source env, so the workflow is visible everywhere without being clickable in the wrong place.

### Tag naming

The version embedded in each tag comes from that repo's own `package.json` `version` field at the commit being tagged, not from the deploy admin UI. The version is the repo's responsibility; the tag is the promotion marker. Tag prefixes:

- `vs<version>` — consumed by staging deploys (e.g. `vs1.06.0181`).
- `v<version>` — consumed by production deploys (e.g. `v0.02.0005`).

The three repos can carry different versions in a single batch — the api might tag `vs0.02.0006`, the client `vs1.06.0188`, and the deploy service `vs0.15.0002` all in one click.

### Click flow

1. The button POSTs to `/api/admin/deploy/tag?kind=vs|v`, authenticated with the same bearer token the deploy endpoints use.
2. The server checks `ENV_TIER` matches the requested tag kind (vs requires dev, v requires staging) — 403 `env_mismatch` otherwise. The server is the trust boundary; the disabled button is UX only.
3. For each of the 3 repos in parallel, the server reads `main` HEAD SHA + `package.json` version and POSTs to `https://api.github.com/repos/bh679/<repo>/git/refs` to create `refs/tags/<prefix><version>` at that SHA.
4. The panel renders a per-repo result list (`✓ api: vs0.02.0006`, `✗ online: github 422: Reference already exists`, etc.) and refreshes the existing Tags panel + Versions table.

Partial success is normal — if one repo's tag already exists, the other two still create successfully and the failure is shown inline rather than rolling back.

The three tag pushes each trigger a deploy workflow that POSTs to `carkedit-deploy`. From v0.18.0000 those three near-simultaneous POSTs are served by a single FIFO queue inside `carkedit-deploy` rather than the first-wins / two-fail behaviour the old 409 rejection produced — see [Deploy Concurrent Deploys](Deploy-Concurrent-Deploys).

## Cross-repo dependency enforcement

Tags created by this panel do **not** carry version-dependency information. The dependency between client and api versions is tracked in `package.json` via the `requiredApiVersion` field (see [Deployment — Required API Version](Deployment-Required-API-Version)). When a `vs<version>` client tag is later deployed to staging, the deploy service reads `requiredApiVersion` from that client tag's commit and chains an api deploy first if needed.

So this panel only writes git refs — the version-coupling contract travels with `package.json`.

## Screenshots

![Promote build panel on dev — only "Tag for staging" enabled](images/deploy-promote-build-dev-2026-05.png)

![Promote build panel on staging — only "Tag for production" enabled](images/deploy-promote-build-staging-2026-05.png)

![Promote build panel on prod — both buttons greyed out](images/deploy-promote-build-prod-2026-05.png)

## Environment-tier matrix

| Source env | Tag for staging (vs…) | Tag for production (v…) |
|---|---|---|
| dev | enabled | disabled — "Only available on the staging server" |
| staging | disabled — "Only available on the dev server" | enabled |
| prod | disabled — "Only available on the dev server" | disabled — "Only available on the staging server" |

## Technical Notes

- **Endpoint:** `POST /api/admin/deploy/tag?kind=vs|v` — auth required (deploy bearer token). Response shape: `{ ok, prefix, results: [{ repo, tag, sha, ok, error? }] }`. Returns 200 on full success, 207 on partial success, 403 `env_mismatch` on tier mismatch, 400 `invalid_kind` on missing/bad query.
- **GitHub permission:** the `carkedit-deploy` `GITHUB_TOKEN` now needs **Contents: Write** to create tag refs. See [Deployment — GitHub Token](Deployment-GitHub-Token) for the rotation procedure.
- **Self-protection:** server-side `ENV_TIER` enforcement prevents a misconfigured client (or a DevTools-defeated disabled button) from creating the wrong tag kind.
- **Cache invalidation:** on any successful tag creation, the in-memory Tags cache is reset so the new tag appears on the next `/tags` poll.

## Related

- [Deploy Versions Table](Deploy-Versions-Table) — shows the version each env is supposed to run, including the indicator that the new tag will drive on the next deploy.
- [Deployment — Required API Version](Deployment-Required-API-Version) — the cross-repo dependency contract that the tags created here flow through at deploy time.
- [Deployment — GitHub Token](Deployment-GitHub-Token) — the token that powers tag creation; now requires write permission.

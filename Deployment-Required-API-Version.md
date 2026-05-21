[Home](Home) > [Deployment](Deployment) > Required API Version

# Deployment — Required API Version

The `requiredApiVersion` field in `carkedit-online/package.json` declares which carkedit-api version a given client commit was integrated and tested against. The deploy service reads this field on every client deploy; if the live api is older than required, it auto-deploys a matching api ref before the client. This makes the client → api version dependency explicit and enforced.

Shipped in [carkedit-deploy#62](https://github.com/bh679/carkedit-deploy/pull/62) (consumer side) and [carkedit-online#243](https://github.com/bh679/carkedit-online/pull/243) (stamping side). Implements the cross-repo gating contract from `~/Projects/Claude Templates/rules/versioning.md` § Cross-Repo Version Gating.

## The contract

```json
// carkedit-online/package.json
{
  "name": "carkedit-online",
  "version": "1.06.0187",
  "requiredApiVersion": "0.02.0005"   // ← declared per client commit
}
```

- `requiredApiVersion` is **the lowest carkedit-api version the client will accept**.
- The field is auto-stamped on every client commit (see [Auto-stamping](#auto-stamping) below).
- Missing field on older client tags → deploy service treats it as "no requirement" (historic deploys keep working).

## How auto-stamping works

| Component | Path | Purpose |
|---|---|---|
| `.githooks/pre-commit` | `carkedit-online/.githooks/pre-commit` | Runs the stamp script before every commit, then `git add package.json` so the stamp lands in the commit |
| `scripts/stamp-required-api-version.js` | Locates sibling `carkedit-api/package.json` via `git rev-parse --git-common-dir` (worktree-safe). Falls back to `raw.githubusercontent.com/bh679/carkedit-api/main/package.json` when the sibling is missing. Idempotent — no-op when the value is unchanged. |
| `scripts/install-githooks.js` | npm `prepare` hook — sets `core.hooksPath=.githooks` on first `npm install`. Skips when `process.env.CI` is set. |
| `npm run stamp-api-version` | Manual invocation for ad-hoc stamping. |

The hook never blocks a commit on lookup failure — if both the sibling and upstream fetch fail, the commit proceeds with whatever value was already in `package.json`.

The same mechanism now also runs in `carkedit-deploy` (shipped in [carkedit-deploy#65](https://github.com/bh679/carkedit-deploy/pull/65)) — the deploy service's own `requiredApiVersion` field stays in lockstep with `carkedit-api` via an identical pre-commit hook and stamp script, so it doesn't drift either.

## How deploy enforcement works

When `POST /api/admin/deploy/api/client` is called:

1. The deploy service reads `requiredApiVersion` from the client's checked-out `package.json`.
2. It reads the api's `package.json` version from disk (the currently-deployed api).
3. If `apiDeployed < requiredApiVersion` and `?force=true` is not set:
   - The service resolves an api ref:
     - **dev** → branch `main` (dev follows main)
     - **staging / prod** → tag `v<requiredApiVersion>` exactly (don't fast-forward past the tested version)
   - It runs `runDeploy({target: 'api', ref})` first.
   - On success, it runs `runDeploy({target: 'client', ref, prerequisite: <api-job>})`.
4. The chained job appears in `/status` polling first as `target=api`, then as `target=client` with `prerequisite` populated.
5. The chained-deploy lock (`chainedDeployInFlight`) rejects racing POSTs across the brief gap between legs.

If the api leg fails or is skipped due to an unrecoverable state, the client leg is **not** run; the service records a synthetic client `failed` job with `error.step = "prerequisite_api_deploy"`.

## Override

| Query param | Effect |
|---|---|
| `?force=true` | Skips the prerequisite check entirely. Deploys the client without ensuring the api is on a satisfying ref. Use only for emergency recoveries where the operator has manually verified the api state. The flag is logged in the deploy actor record. |

## UI indicator

In the versions table at `/deploy.html`, the api cell of each row paints `⚠` (yellow) instead of `✗` (red) when **that row's** client `requiredApiVersion` exceeds the api row's deployed version. Hover for the tooltip:

> Deployed: 0.02.0001 (main @ abc1234) — client requires API ≥ 0.02.0005

This signals that a `Deploy client` click on that env will auto-deploy the api first.

## How It Works (end-to-end)

1. **Developer** commits a client change. The pre-commit hook stamps `requiredApiVersion` from the sibling carkedit-api checkout.
2. **CI** pushes the commit to main. The deploy service on each env picks up `requiredApiVersion` from the client's `package.json` after the next deploy.
3. **Operator** clicks `Deploy client` on the deploy dashboard.
4. **Deploy service** runs the chain: api first (if behind), client second.
5. **Status panel** shows the api leg with `(prerequisite for client)` label, then the client leg with `(api X ran first as prerequisite)`.

## Prerequisites

- The carkedit-api repo must tag every minor bump (per [Versioning Standard](https://github.com/bh679/claude-templates/blob/main/standards/versioning.md)) so the staging/prod tag-based path can find `v<requiredApiVersion>`.
- `npm install` must have run at least once in the client repo since [carkedit-online#243](https://github.com/bh679/carkedit-online/pull/243) merged, so the pre-commit hook is wired up.

## Failure modes

| Failure | Symptom | Mitigation |
|---|---|---|
| Tag `v<requiredApiVersion>` doesn't exist | `git rev-parse` fails during the api leg → chain finalises as `failed` with `error.step = "git-rev-parse"` | Ensure the api repo tagged the matching version. Or `?force=true`. |
| Sibling carkedit-api missing + offline | Stamp script logs a warning, doesn't update `requiredApiVersion`. Commit proceeds with previous value. | Restore the sibling repo. Optionally re-stamp with `npm run stamp-api-version`. |
| Pre-commit hook not installed | Commits land without re-stamping. New commits keep the old `requiredApiVersion`. | Run `npm install` once — the `prepare` script wires up `core.hooksPath`. |
| Api main is below required version | Dev-tier prerequisite api deploy succeeds but doesn't satisfy the requirement (api package.json still < required). | Push api code to main first. The next chain attempt will re-check and proceed. |

## Verification

```bash
# Read the field
jq .requiredApiVersion ~/Projects/CarkedIt/carkedit-online/package.json

# Read what the deploy service reports
curl -s https://dev.play.carkedit.com/api/admin/deploy/versions | jq .versions.client.requiredApiVersion

# Re-stamp manually (idempotent — no-op when already correct)
cd ~/Projects/CarkedIt/carkedit-online && npm run stamp-api-version
```

## Related

- [Deploy Versions Table](Deploy-Versions-Table) — the table that surfaces the ⚠ indicator
- [Deploy Recent Commits](Deploy-Recent-Commits) — sibling deploy panel
- [Deployment — GitHub Token](Deployment-GitHub-Token) — token used by the deploy service to read the api repo's tags
- [carkedit-deploy README](https://github.com/bh679/carkedit-deploy#readme) — endpoint reference
- [carkedit-deploy#62](https://github.com/bh679/carkedit-deploy/pull/62) — consumer-side PR
- [carkedit-online#243](https://github.com/bh679/carkedit-online/pull/243) — stamping-side PR (carkedit-online)
- [carkedit-deploy#65](https://github.com/bh679/carkedit-deploy/pull/65) — stamping-side PR (carkedit-deploy)

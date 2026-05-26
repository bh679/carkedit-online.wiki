[Home](Home) > [Features](Home#features) > Deploy Auto-Poll

# Deploy Auto-Poll

Dev-tier background poller inside `carkedit-deploy` that watches the currently-deployed branch for new commits and self-deploys when one lands. Closes the gap where the [`deploy.yml` GitHub Action](Deployment-GitHub-Token) fails to fire on a feature-branch push (workflow file missing on the branch, runner outage, etc.) — the dev box stays in sync with whatever branch it's tracking without a webhook ever being required.

Available from `carkedit-deploy v0.20.0001` on **dev only**. Staging and prod are tag-driven and the poller is intentionally disabled there.

## How It Works

Every `AUTO_POLL_INTERVAL_MS` (default 30 s, minimum 10 s), the poller reads `branch-state.json` and, for each of `api` and `client`, checks whether the slot needs updating:

```
read branch-state.json
for target in [api, client]:
    entry = state[target]
    if entry is null:                  skip   # nothing deployed yet
    if entry.ref.kind != 'branch':     skip   # tag deploy, intentional
    if entry.ref.value == 'main':      skip   # handled by deploy.yml webhook
    head = GET api.github.com/repos/bh679/<repo>/branches/<entry.ref.value>
    if head.sha == entry.sha:          skip   # no drift
    enqueueDeploy({ target, ref, actor: { kind: 'system', subject: 'auto-poll:…' } })
    drainQueue()
```

The dev box only polls the branch it is **currently deployed from**. It never switches branches on its own — `branch-state.json` is the source of truth, and that file is only updated by an actual completed deploy (via webhook, the [deploy UI](Deploy-Recent-Commits), or a previous poll). If a teammate pushes to a different branch, the dev box ignores it.

### Skip rules

| Condition | Reason |
|---|---|
| Slot is `null` | No deploy has ever landed for this target — nothing to follow. |
| `ref.kind === 'tag'` | Tag deploys are intentional snapshots (Promote Build), not continuously-updating refs. |
| `ref.value === 'main'` | `main` is already covered by each repo's `deploy.yml` workflow — polling would just race the webhook. |
| Same `sha` upstream | No drift — nothing to do. |

### Dedup with the webhook

The poller reuses the existing [Concurrent Deploys](Deploy-Concurrent-Deploys) queue. A push that fires both the GitHub Action webhook **and** a poll for the same target+ref deduplicates inside `enqueueDeploy` — both callers receive the same `jobId` and exactly one deploy runs.

### Error handling

- **Network/timeout failures**: caught at the fetch boundary; logged once per (target, branch, status) tag with a 10-minute cooldown so the operator log doesn't fill up if GitHub is having a bad day. Loop continues.
- **404 (deleted branch)**: caught and treated as "skip silently this tick" — the poller doesn't try to deploy a ref that doesn't exist. A manual deploy of a different ref clears the dead slot.
- **403 / 429 (rate-limit)**: same path as fetch failures — warn-with-cooldown and continue.
- **`triggerDeploy` throw**: caught per-target; the loop still attempts the other targets in the same tick.

The poller is wrapped in belt-and-braces try/catch at every layer — it must **never** crash the carkedit-deploy process.

### Actor identity

Deploys triggered by the poller record a `'system'` actor:

```json
{ "kind": "system", "subject": "auto-poll:api:dev/some-feature" }
```

Operators can filter `/api/admin/deploy/status` history by `actor.kind === 'system'` to distinguish poller-driven deploys from webhook/UI deploys.

## Configuration

| Env var | Default | Effect |
|---|---|---|
| `ENV_TIER` | `dev` | Poller only starts when this equals `dev`. |
| `GITHUB_TOKEN` | _unset_ | **Required** for the poller to start. Anonymous GitHub API allows 60 req/hr; polling 2 branches at 30 s would burn that in ~15 min. With a token, the quota is 5000 req/hr — well above 240 req/hr peak. If unset, the poller logs one warn at boot and silently does nothing. |
| `AUTO_POLL_INTERVAL_MS` | `30000` (30 s) | Tick interval. Clamped to a minimum of 10 s. |

No pm2 ecosystem changes — defaults flow through env on `pm2 reload`.

## Operator notes

### Quickly disabling polling

Set `AUTO_POLL_INTERVAL_MS=99999999` in the pm2 env and reload — the timer still ticks (after ~28 hours) but effectively never fires. To stop polling entirely, unset `GITHUB_TOKEN` and reload, or stop the `carkedit-deploy` pm2 app.

### Confirming the poller is running

```
pm2 logs carkedit-deploy | grep poller
# expect at boot:
# {"msg":"poller: starting dev-tier branch poll loop","intervalMs":30000,"targets":["api","client"]}
```

### Watching for a poll-triggered deploy

```
curl -s https://dev.play.carkedit.com/api/admin/deploy/status \
  | jq '.history[] | select(.actor.kind == "system")'
```

## Related

- [Deploy Concurrent Deploys](Deploy-Concurrent-Deploys) — the FIFO queue the poller enqueues into.
- [Deploy Recent Commits](Deploy-Recent-Commits) — the UI panel where poll-triggered deploys appear in the timeline.
- [Deployment — GitHub Token](Deployment-GitHub-Token) — the same token the poller relies on for rate-limit headroom.

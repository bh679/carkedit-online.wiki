[Home](Home) > [Features](Home#features) > Deploy Concurrent Deploys

# Deploy Concurrent Deploys

Server-side FIFO queue inside `carkedit-deploy` that accepts every deploy request immediately and runs them one-at-a-time in arrival order. Replaces the previous HTTP 409 `deploy_in_flight` rejection, so the [Promote Build](Deploy-Promote-Build) panel — which fires three simultaneous workflows — succeeds on the first click for all three repos.

Available from `carkedit-deploy v0.18.0000` on dev and prod (staging was retired in November 2026).

## How It Works

When a deploy request arrives at `POST /api/admin/deploy/api/:target`:

1. The server checks dedup against the in-flight `current` job and every queued item. Same `target + ref` → returns 200 with the existing `jobId` (no double-enqueue).
2. If the queue has fewer than `QUEUE_CAP` (16) pending items, the request is appended and returns 202 with `{ jobId, queuePosition, queueLength, enqueuedAt }`. Position 0 means "running next" — N>0 means N deploys ahead.
3. If the queue is full, the server returns 503 `queue_full` and the workflow can back off and retry. In practice this never fires; a typical Promote burst is 3 simultaneous deploys.

A single drain loop pops the head of the queue, promotes it to `current` (phase `starting`) under the state lock, then awaits the runner. When the runner finishes, the loop pops the next item. The pm2-reload step still serialises self-deploys; the queue layer just makes sure no request is rejected for arriving while one is in flight.

### State files

The queue is persisted to disk so it survives self-deploy SIGTERMs (a deploy of `carkedit-deploy` reloads the process via pm2, killing it mid-run):

| File | Purpose |
|---|---|
| `~/server/deploy-status.json` | Current job + finished history (last 50) |
| `~/server/branch-state.json` | Last-deployed ref per target (api / client / deploy) |
| `~/server/deploy-queue.json` | **NEW.** Pending requests, FIFO. Default empty shape: `{ "schemaVersion": "1.0", "items": [] }` |

All three are written atomically (temp file + rename), mode `0o660`, owned by `bitnami`. The queue file is created lazily on first enqueue — no migration is needed on existing servers.

### Boot recovery

After a process restart, `bootVerify()` finalises any in-flight self-deploy that the previous incarnation didn't get to write `success` for, then `drainQueue()` kicks once and resumes processing the persisted queue file. A pending Promote that hit the webhook seconds before pm2 reloaded `carkedit-deploy` doesn't get lost.

### Stale-job safety net

If `current.startedAt` exceeds 15 minutes and phase is still `starting`/`running`, the drainer finalises it as `failed` with `error.step = 'stale-timeout'` and continues. This protects against a runner that hangs without ever writing a terminal phase.

## Endpoints

### POST /api/admin/deploy/api/:target

Same URL as before; richer response shape.

**202 — enqueued**
```json
{
  "jobId": "2026-05-22T15-00-00-abcd",
  "target": "client",
  "ref": { "kind": "tag", "value": "v1.06.0187" },
  "envTier": "prod",
  "enqueuedAt": "2026-05-22T15:00:00.123Z",
  "queuePosition": 1,
  "queueLength": 2
}
```

**200 — duplicate** (same `target + ref` already running or queued)
```json
{
  "existing": true,
  "jobId": "<existing-job-id>",
  "queuePosition": 0
}
```

**503 — queue full**
```json
{ "error": "queue_full", "queueLength": 16, "queueCap": 16 }
```

### GET /api/admin/deploy/status

The existing response now also includes the queue snapshot:

```json
{
  "schemaVersion": "1.0",
  "current": { ... },
  "history": [ ... ],
  "queue": [
    { "jobId": "...", "target": "deploy", "ref": {...}, "enqueuedAt": "...", "actor": {...} }
  ]
}
```

### GET /api/admin/deploy/versions

The existing `current` block now also exposes `queueLength: number`, which the deploy dashboard uses to surface "N queued" alongside the active deploy.

## Screenshots

Dashboard during a Promote-build burst — one deploy active, two queued:

![Current Status panel showing "(2 queued)" suffix while api deploy runs](images/deploy-concurrent-deploys-2026-05.png)

## Technical Notes

- **FIFO across all targets.** Queue ordering is global — api, client, and deploy share one line. The pm2-reload step makes parallel deploys risky regardless of target, so the queue protects all three.
- **Per-target mutex** (`withTargetMutex` in `src/routes/deploy.ts`) is kept as belt-and-suspenders. With FIFO drain it's now redundant but cheap.
- **Chained client deploys** (see [Deployment — Required API Version](Deployment-Required-API-Version)) still occupy one queue slot. The plan is captured at enqueue time onto the QueuedDeploy; the drainer's `createRunJob` closure runs both legs back-to-back.
- **Dedup key** is `(target, ref.kind, ref.value)`. Same target + same ref-string = same job. Dedup ignores nested `chainedApi.ref` inside queued items, so a standalone api deploy can still be queued even if it's the prereq of a queued client deploy — it will short-circuit via the unchanged-SHA check inside the runner.
- **Queue cap = 16, stale timeout = 15 min.** Both are constants in `src/state.ts` and require a deploy to change.

## Related

- [Deploy Promote Build](Deploy-Promote-Build) — the feature whose 1/3 success rate the queue fixes.
- [Deployment — Required API Version](Deployment-Required-API-Version) — chained client → api deploys, now serialised through the queue.

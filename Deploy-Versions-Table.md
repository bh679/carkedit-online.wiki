[Home](Home) > [Features](Features) > Deploy Versions Table

# Deploy Versions Table

The deploy admin page (`/deploy.html`) shows a 3×3 matrix at the top: rows are environments (Live, Staging, Dev), columns are repos (api, client, deploy). Each cell shows the **target** version each env is supposed to be running and a status icon comparing it against the **deployed** version.

Live URL: [play.carkedit.com/deploy.html](https://play.carkedit.com/deploy.html) (admin sign-in required)

## How It Works

The table renders inside the `carkedit-deploy` UI fragment that the host page mounts. On load, the fragment fires three parallel cross-origin GET requests:

```
Live row    →  GET https://play.carkedit.com/api/admin/deploy/versions
Staging row →  GET https://staging.play.carkedit.com/api/admin/deploy/versions
Dev row     →  GET https://dev.play.carkedit.com/api/admin/deploy/versions
```

Each `/versions` response is public, CORS-enabled (`Access-Control-Allow-Origin: *`), and carries the deployed and target version for all three repos on that environment in one response.

### Cell rendering

Each cell shows:
- **`#` link** — clicks through to the matching ref on GitHub. For Live/Staging (tag-based targets) this opens `https://github.com/bh679/<repo>/tree/v<version>`; for Dev (main-branch target) it opens `https://github.com/bh679/<repo>/commits/main`. Opens in a new tab.
- **Cell text** — the **target** version (what the env is supposed to be running)
- **Icon** — `✓` green when deployed equals target, `⚠` yellow when a deploy is currently running for that target *or* the api row is below the client's `requiredApiVersion`, `✗` red on mismatch otherwise
- **Hover/focus tooltip** — the **deployed** version (and ref + SHA when known), plus `client requires API ≥ x.y.z` on the api column when the client row's `requiredApiVersion` exceeds the api deployed version

### requiredApiVersion cross-row indicator

When the client repo's `package.json` declares a `requiredApiVersion` ahead of the api row's deployed version, the api cell paints `⚠` (yellow) instead of `✗`, with the explanatory tooltip. This signals that a `Deploy client` click on that env will auto-deploy the api first (see [Deployment — Required API Version](Deployment-Required-API-Version)).

### Per-environment PM2 health dot

Each row also carries a coloured circle to the left of the env label, indicating PM2 process health on that environment's server. The dot rolls up the worst-case state of two PM2 apps:

| Colour | Meaning |
|---|---|
| Green | Both `carkedit-deploy` and `carkedit-api` are `online` |
| Yellow | One or more is in a transitional state (`launching` / `restarting` / `stopping`) — pulses |
| Red | One or more is `stopped` / `errored` / missing from `pm2 jlist` |
| Grey | Row is unreachable, or the env's deploy service predates the PM2 field |

Hovering (or keyboard-focusing) the dot shows a tooltip listing each app's state:

```
carkedit-deploy: online
carkedit-api: online
```

The data comes from `pm2 jlist` running on the same box as the deploy service, cached for 3 seconds in-memory.

### Target version source

The target version differs per environment:

| Env | Target source |
|---|---|
| Dev | `main` branch `package.json` version (`raw.githubusercontent.com/bh679/<repo>/main/package.json`) |
| Staging | Latest tag on the repo (`api.github.com/repos/bh679/<repo>/tags`) |
| Live (prod) | Latest tag on the repo |

The deploy server fetches and caches these for 5 minutes (override via `REPO_VERSION_CACHE_TTL_MS`).

### Failure modes

- If an env's deploy server is unreachable, that row shows `—` in all cells with tooltip `Unreachable: <reason>`.
- If a `package.json` is missing or unreadable on disk, that single cell shows `—` and the response carries an `error` field for that slot — the rest of the response still returns 200.
- If GitHub fetch fails, the cached prior value is returned with `stale: true`.

## Technical Notes

### Endpoint

`GET /api/admin/deploy/versions` on each env's `carkedit-deploy` service. Public, no auth, CORS-enabled. Returns:

```json
{
  "envTier": "dev",
  "fetchedAt": "2026-05-15T01:57:00Z",
  "current": { "target": "api", "phase": "running" },
  "versions": {
    "api":    { "deployed": { "version": "0.02.0003", "deployedAt": "...", "ref": {...} },
                "target":   { "version": "0.02.0003", "kind": "main",  "fetchedAt": "..." } },
    "client": { "deployed": {...}, "target": {...}, "requiredApiVersion": "0.02.0005" },
    "deploy": { "deployed": {...}, "target": {...} }
  },
  "pm2": {
    "apps": { "carkedit-deploy": "online", "carkedit-api": "online" },
    "overall": "green",
    "fetchedAt": "2026-05-15T01:57:00Z"
  }
}
```

The `versions.client.requiredApiVersion` field is `null` for client commits that pre-date the auto-stamping mechanism, and a string like `"0.02.0005"` for newer commits. See [Deployment — Required API Version](Deployment-Required-API-Version) for the contract.

### Required env var on each box

`GITHUB_TOKEN` is required because the `deploy` column reads `bh679/carkedit-deploy`, which is private. Without it, the `deploy` column's `target` cell is `—`. The token also raises the GitHub rate limit from 60/hr to 5000/hr per box.

See [Deployment — GitHub Token](Deployment-GitHub-Token) for setup, rotation, and verification across dev / staging / prod.

### Hostname overrides for non-prod testing

The host page can override the env hostnames before the fragment loads:

```html
<script>
  window.__cdEnvHosts = {
    prod:    'http://localhost:4520',
    staging: 'http://localhost:4520',
    dev:     'http://localhost:4520',
  };
</script>
```

Useful for local development against a single carkedit-deploy instance.

## Related

- [Deploy Recent Commits](Deploy-Recent-Commits) — the commit timeline panel shown directly below this table
- [Deployment — Required API Version](Deployment-Required-API-Version) — the cross-repo contract that drives the new ⚠ indicator
- [carkedit-deploy README](https://github.com/bh679/carkedit-deploy#readme) — full endpoint reference
- [PR #7](https://github.com/bh679/carkedit-deploy/pull/7) — initial implementation
- [PR #15](https://github.com/bh679/carkedit-deploy/pull/15) — per-row PM2 health dot
- [PR #62](https://github.com/bh679/carkedit-deploy/pull/62) — `requiredApiVersion` field + chained client → api deploy

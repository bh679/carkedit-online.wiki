[Home](Home) > [Features](Home#features) > Deploy Recent Commits

# Deploy Recent Commits

Single chronological timeline of recent commits across the three CarkedIt repos, shown on the deploy admin page (`/deploy.html`) below the [Deploy Versions Table](Deploy-Versions-Table). Each row tracks one commit (or a group of coordinated commits across repos) and is decorated with the tag at that commit plus Live / Staging / Dev badges marking which environments currently have it deployed.

Live URL: [play.carkedit.com/deploy.html](https://play.carkedit.com/deploy.html) (admin sign-in required).

## How It Works

The panel renders inside the `carkedit-deploy` UI fragment that the host page mounts. On load — and on every press of "Refresh status" — the fragment fires:

```
GET /api/admin/deploy/commits   (local, same-origin)
GET https://play.carkedit.com/api/admin/deploy/versions          ┐
GET https://staging.play.carkedit.com/api/admin/deploy/versions  ├ already fetched for the versions table
GET https://dev.play.carkedit.com/api/admin/deploy/versions      ┘
```

The `/commits` response returns the last 10 commits merged chronologically across `carkedit-api`, `carkedit-online`, and `carkedit-deploy`, annotated with any tags pointing at each commit. The fragment then cross-references the three `/versions` responses to attach environment badges.

### Row anatomy

```
[LIVE] [STAGING] [DEV]   [api] [online]   [dev/foo] [PR]   v0.02.0005   feat: shared change   Brennan   42m ago   [Deploy]
```

- **Environment badges** — green LIVE, yellow STAGING, blue DEV. Shown only when the env's deployed SHA matches a commit on the timeline. Multiple envs on the same commit (typical: Live and Staging on the same tag) all render.
- **Repo chips** — clickable. Each chip links to that repo's commit page on GitHub. A grouped row (see below) shows one chip per repo in the group.
- **Branch chip** — blue, monospace. Shown when the row's commit is the HEAD of an open branch. Clicking opens the branch on GitHub.
- **PR / MERGED tag** — green `PR` chip when a branch has an open PR; purple `MERGED` chip when a PR has been merged. The MERGED chip persists forever (matched by the PR's `merge_commit_sha` against the commit SHA), so it survives branch deletion. Clicking opens the PR on GitHub.
- **Tag chips** — yellow, monospace. Shown when a tag points at the commit (`vX.YY.ZZZZ` convention).
- **Subject** — first line of the commit message; truncated with ellipsis on overflow. Hover shows the full subject (and, for grouped rows, all source subjects).
- **Author** — commit author name.
- **Relative date** — "just now" / "Nm ago" / "Nh ago" / "Nd ago" / `YYYY-MM-DD`. Anchored to the commit timestamp; for grouped rows, the newest timestamp in the group.
- **Deploy button** — far right, when the row carries a branch chip and the current env tier allows branch deploys.

### Merge-commit row collapse

When a feature branch is merged via PR but the branch isn't deleted, the orphan branch HEAD and the merge commit on `main` previously appeared as two unrelated rows. They now collapse into a single row: the merge commit row, with the branch chip and **MERGED** tag attached.

- **Match condition:** the branch's PR is `merged` AND the branch's HEAD SHA equals the PR's `merge_commit_sha`.
- **If the branch HEAD has diverged** from the merge commit (someone pushed after the PR merged), both rows still appear — the new commits are genuine post-merge work.
- **If the branch is deleted** post-merge, the merge commit row stands alone with only the **MERGED** tag (no branch chip).

### Coordinated-commit grouping

Two commits collapse onto the same row when they:

- come from **different** repos,
- share a **normalized subject** (PR-number suffix ` (#NNN)` stripped, trimmed, lowercased), and
- have timestamps within **300 seconds (5 min)** of each other.

The motivating case is paired PRs that land the same change across `carkedit-api` + `carkedit-online` (e.g. `ci: notify Discord on PR merge to main (#116)` + `(#234)`). Solo commits render as a one-row group unchanged.

### Live-badge match

For each env's `/versions` response:

- Precise match: each repo's `versions.{api,client,deploy}.deployed.ref.sha` is matched against `commits[].sha`. On match, that env's badge attaches to the row.
- Fallback for older / non-self-deploying environments: when `deployed.ref.sha` is null, the env's `deployed.version` is prefixed with `v` and matched against the commit's annotated `tags`.

A grouped row gets the **union** of env badges across all SHAs in the group.

## Technical Notes

### Endpoint

`GET /api/admin/deploy/commits` on the local `carkedit-deploy` service. Public, no auth, CORS-enabled (`Access-Control-Allow-Origin: *`). Returns:

```json
{
  "fetchedAt": "2026-05-15T...",
  "commits": [
    {
      "repo": "carkedit-api",
      "sha": "abc1234567890...",
      "shortSha": "abc1234",
      "subject": "feat: ...",
      "author": "Brennan Hatton",
      "date": "2026-05-14T22:00:00Z",
      "url": "https://github.com/bh679/carkedit-api/commit/abc1234567890...",
      "tags": ["v0.02.0005"]
    }
  ],
  "errors": { "carkedit-deploy": "rate limited" }
}
```

Per cache miss: 6 GitHub API calls in parallel — `GET /repos/bh679/<repo>/commits?per_page=15` and `GET /repos/bh679/<repo>/tags?per_page=30` for each of the three repos. Merged chronologically, top 10 kept, tags annotated by SHA match. 5-second per-call timeout.

### `/pulls` companion endpoint

`GET /api/admin/deploy/pulls` returns open + recently-merged PRs across the three repos. The fragment fans it in on the same cycle as `/commits` and `/branches`, and the data drives the PR / MERGED tag rendering and the merge-commit row collapse described above.

```json
{
  "fetchedAt": "2026-05-20T...",
  "pulls": [
    {
      "repo": "carkedit-deploy",
      "number": 47,
      "headRef": "dev/recent-activity-all-branches",
      "state": "merged",
      "mergeCommitSha": "59d8d72...",
      "mergedAt": "2026-05-20T04:12:21Z",
      "htmlUrl": "https://github.com/bh679/carkedit-deploy/pull/47"
    }
  ],
  "errors": {}
}
```

Per cache miss: `GET /repos/bh679/<repo>/pulls?state=open&base=main` + 1–2 pages of `state=closed` per repo (200 most recent closed PRs). Closed PRs that weren't merged are dropped — only `state: 'open'` or `state: 'merged'` is surfaced. Pagination cap overridable via `PULLS_CLOSED_MAX_PAGES` (default `2`).

### Cache TTL

In-memory, 5-minute default. Override via `REPO_VERSION_CACHE_TTL_MS` on the deploy service (same knob used by the versions table AND by `/pulls`). Concurrent callers coalesce into a single in-flight fetch.

### Required env var on each box

`GITHUB_TOKEN` is required because `carkedit-deploy` is a private repo. Without a token, the timeline still renders for the other two repos and a red error row is appended:

```
carkedit-deploy: api.github.com 404 for carkedit-deploy/commits
```

The same token powers the `deploy` column of the [Deploy Versions Table](Deploy-Versions-Table) — one token covers both panels.

See [Deployment — GitHub Token](Deployment-GitHub-Token) for setup, rotation, and verification across dev / staging / prod.

### Failure modes

- One repo's `/commits` fetch fails → that repo is excluded from the timeline; the failure is reported in `errors[<repo>]` and rendered as a red italic error row at the bottom of the list.
- One repo's `/tags` fetch fails → that repo's commits render without tag annotations (silent — tags are decorative, not required for env-badge SHA matching).
- An env's `/versions` cross-origin fetch fails → env badges from that tier are omitted; other tiers' badges still attach.

## Related

- [Deploy Versions Table](Deploy-Versions-Table) — the 3×3 versions matrix shown directly above this timeline
- [carkedit-deploy README](https://github.com/bh679/carkedit-deploy#readme) — full endpoint reference
- [PR #13](https://github.com/bh679/carkedit-deploy/pull/13) — initial implementation
- [PR #47](https://github.com/bh679/carkedit-deploy/pull/47) — show all open branches in Recent activity
- [PR #49](https://github.com/bh679/carkedit-deploy/pull/49) — PR / MERGED tags + merge-commit row collapse

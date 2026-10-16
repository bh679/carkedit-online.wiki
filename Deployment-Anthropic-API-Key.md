[Home](Home) > Deployment — Anthropic API Key

# Deployment — Anthropic API Key

How to give each tier's `carkedit-api` the Anthropic key that powers the single-player life story.

## Purpose

`POST /api/carkedit/solo/story` (carkedit-api v0.04.0016+) sends a solo player's three picks and eulogy to Claude Sonnet and returns a short story — see [Single Player](Single-Player). It reads two env vars:

| Var | Required | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Key from [console.anthropic.com](https://console.anthropic.com/settings/keys). Without it the route returns `503` and the game shows *Life stories are switched off right now.* — nothing else breaks. |
| `STORY_MODEL` | No | Overrides the model id (default `claude-sonnet-5-5`). |

## Cost controls

The route is public (solo needs no account), so it is capped in code: 5 requests per 15 minutes per IP (`storyLimiter`), input length caps, `max_tokens: 600`, and a 20 s timeout. Thinking is turned off for the default `claude-sonnet-5-5` (`thinking: {type: "between_tools"}`) so the token budget goes to the story; a `STORY_MODEL` override keeps that model's own thinking default, so give it enough `max_tokens` headroom.

**Local development:** the key lives in the main checkout's gitignored `carkedit-api/.env`. API worktrees load `.env` from their own directory, so symlink it in (`ln -s ~/Projects/CarkedIt/carkedit-api/.env <worktree>/.env`); without it the route answers 503 and the client shows *Life stories are switched off right now.* Consider a monthly spend limit on the Anthropic workspace as a backstop.

## Where it lives

Each box's `/home/bitnami/server/carkedit-api/.env` (mode `600`, owned `bitnami:bitnami`) — the **api** env file, not the deploy service's `.env-carkedit-deploy`. The api loads it via `dotenv` at start, so a restart is needed.

## Apply

On each of dev, staging and prod:

```bash
sudo -u bitnami bash -c 'cat >> /home/bitnami/server/carkedit-api/.env <<EOF
ANTHROPIC_API_KEY=<key>
EOF'
sudo chmod 600 /home/bitnami/server/carkedit-api/.env
pm2 restart carkedit-api --update-env
```

Use a separate key per tier if you want spend split by environment.

## Verify

```bash
curl -s -X POST https://<host>/api/carkedit/solo/story \
  -H 'Content-Type: application/json' \
  -d '{"picks":{"live":{"title":"Pirate"},"die":{"title":"Coconut"},"bye":{"title":"Heaven"}},"eulogy":"Legend"}'
```

- `200 {"story": "..."}` — working.
- `503 Story generation unavailable` — key not loaded; check the file and restart with `--update-env`.
- `502` — key rejected or Anthropic unreachable; `pm2 logs carkedit-api | grep life-story` shows the upstream status (the key is never logged).
- `429` — limiter hit; wait 15 minutes.

## Rollback

Remove the `ANTHROPIC_API_KEY` line and `pm2 restart carkedit-api --update-env`. The game falls back to the friendly "switched off" message.

## Related

- [Single Player](Single-Player)
- [Deployment — Discord Webhooks](Deployment-Discord-Webhooks) (same api `.env` pattern)

[Home](Home) > Eulogy Wildcards

# Eulogy Wildcards

How BYE-deck **Wildcard Eulogy** cards are recognised in the client, and the fix that made local games deal and track exactly the configured number of them.

| | |
|---|---|
| **Status** | Shipped |
| **Client version** | `1.14.0011` |
| **PRs** | [bh679/carkedit-online#312](https://github.com/bh679/carkedit-online/pull/312) |
| **Merged** | 2026-10-08 |

---

## Overview

The BYE deck (`js/data/cards/bye.json`) contains two **Wildcard Eulogy** cards (ids 67 and 68) marked `"special": "Wildcard"`. A player who still holds one at the end of Phase 3 gets a turn in the Phase 4 Eulogy bonus round. The lobby settings `wildcardCount`, `forceWildcards` and `playableWildcards` control how many are in play and whether they can be pitched.

## The `special` enum

Every card is built through `buildCard()` in `js/data/card.js`, which normalises the raw `special` / `card_special` marker into one canonical value:

| Raw value (JSON / server) | Canonical `card.special` |
|---|---|
| `?` | `mystery` |
| `Split` | `split` |
| `Wildcard` | `wildcard` |
| anything else / missing | `null` |

Use the exported helper rather than comparing strings:

```js
import { isWildcard } from './data/card.js';
if (isWildcard(card)) { /* track it for Phase 4 */ }
```

Renderers (`js/components/card.js`, `js/data/cardRender.js`) only branch on `mystery` and `split`, so a wildcard renders as a standard BYE card.

## Where wildcards are detected

- `js/managers/game-manager.js` — `startPhase3` removes the deck's wildcards and re-adds exactly `wildcardCount` copies (real `Card` instances), unless `forceWildcards` is `everyone`.
- `js/managers/phase23-manager.js` — records each dealt wildcard in `state.wildcardCards[playerName]`, blocks pitching one when `playableWildcards` is off, and moves ownership to The Living Dead when a wildcard wins a pitch.
- `js/managers/phase4-manager.js` — reads `state.wildcardCards` to decide who gets an Eulogy turn.
- `js/managers/solo-manager.js` — excludes wildcards from single-player pairs.

## The bug that was fixed

Before `1.14.0011`, `normaliseSpecial()` did not know the `Wildcard` value and returned `null`, so every `card.special === 'Wildcard'` check missed real cards. In pass-the-phone games the two deck wildcards were dealt as ordinary, untracked cards on top of the synthetic copies, and with `wildcardCount = 0` nobody was ever detected in Phase 4. Online games carried the same loss through `js/network/client.js`, which passes the server's `special` field into `buildCard()`. Covered by `js/data/card.test.js`.

## Related
- [Single Player](Single-Player)
- [How to Play](How-to-Play)

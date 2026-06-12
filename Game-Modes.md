[Home](Home) > Game Modes

# Game Modes

The lobby offers preset **game modes** that bundle a few settings together. A new game defaults to **Normal** — a single round — with longer and large-group presets available alongside it.

| | |
|---|---|
| **Status** | Shipped |
| **Client version** | `1.09.0000` |
| **Server version** | `0.03.0000` |
| **PRs** | [bh679/carkedit-api#137](https://github.com/bh679/carkedit-api/pull/137) · [bh679/carkedit-online#272](https://github.com/bh679/carkedit-online/pull/272) |
| **Merged** | 2026-06-12 |

---

## The presets

A mode is **derived from settings**, not stored as a label — the lobby highlights whichever mode matches the current `rounds`, `ultraQuickMode`, and `optionalCardPlay` values.

| Mode | Rounds | Ultra-quick | Optional card play | Shown |
|---|---|---|---|---|
| **Normal** (default) | 1 | off | off | always |
| **Classic** | 2 | off | off | always |
| **Big Group** | 1 | off | on | 7+ players |
| **Ultra Quick** | 1 | on | off | via the Ultra Quick Mode toggle |
| **Huge Group** | 1 | on | on | 10+ players |

## The default

A brand-new game starts in **Normal** — **1 round**. Previously the default was 2 rounds (then labelled "Normal"); that name now belongs to the 1-round default, and the longer two-round game is **Classic**.

The default applies to both local ("Shared Device") games and newly created online rooms — the Colyseus server seeds `rounds = 1`, which the client adopts when a room is created.

## Settings summary

The collapsed lobby settings summary stays quiet for the default and only labels deviations:

- **Normal** (the default) shows **no mode chip**.
- Any other mode — Classic, Big Group, Ultra Quick, Huge Group — shows a chip with its name.
- A custom round count still shows a `Rounds N` chip.

## Screenshots

![Lobby Game Modes with Normal selected by default and Classic as the second option](images/game-modes-lobby-2026-06.png)

## Implementation

- **Mode buttons** render in three places — [`js/router.js`](https://github.com/bh679/carkedit-online/blob/main/js/router.js), [`js/screens/lobby.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/lobby.js), and [`js/screens/online-lobby.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/online-lobby.js). Labels are display-only; the internal `setGameMode('quick' | 'normal' | …)` ids are unchanged.
- **Client defaults** live in [`js/state.js`](https://github.com/bh679/carkedit-online/blob/main/js/state.js) (`gameSettings.rounds`, `totalRounds`), with reset and settings-summary baselines in `router.js` and `online-lobby.js`.
- **Server default** is [`src/schema/GameState.ts`](https://github.com/bh679/carkedit-api/blob/main/src/schema/GameState.ts) — `rounds = 1`. This value is authoritative for online rooms; on `createRoom` the client overwrites its local default with the server's.

## Related

- [How to Play](How-to-Play)
- [Pitch Order](Pitch-Order)
- [Require Signup to Host](Require-Signup-to-Host)

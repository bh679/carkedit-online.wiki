[Home](Home) > Pitch Order

# Pitch Order

In Phase 2 (Live) and Phase 3 (Bye), after all non-LD players have placed and revealed a card, pitching begins with the player **immediately after** The Living Dead (clockwise/seat order) and continues clockwise, wrapping past the LD until every non-LD player has pitched once.

| | |
|---|---|
| **Status** | Shipped |
| **Client version** | `1.06.0202` |
| **Server version** | `0.02.0011` |
| **PRs** | [bh679/carkedit-api#128](https://github.com/bh679/carkedit-api/pull/128) · [bh679/carkedit-online#258](https://github.com/bh679/carkedit-online/pull/258) |
| **Merged** | 2026-05-24 |

---

## The rule

For `turnOrder = [p1, p2, p3, p4]`:

| LD | Pitch order |
|----|-------------|
| p1 | p2, p3, p4  |
| p2 | p3, p4, p1  |
| p3 | p4, p1, p2  |
| p4 | p1, p2, p3  |

The first pitcher is always the player immediately clockwise from the LD; the LD is the only player skipped.

## Before the fix

Both the multiplayer server (`carkedit-api`) and the offline-scaffold client (`carkedit-online`) walked `turnOrder` starting at index 0 and never wrapped. So with LD = p2, pitching went **p1 → p3 → p4** instead of **p3 → p4 → p1**.

## After the fix

- **Server** ([`src/phases/LivingPhase.ts`](https://github.com/bh679/carkedit-api/blob/main/src/phases/LivingPhase.ts)) — `getFirstNonLivingDead` and `getNextConvincer` walk `turnOrder` modulo `n` starting at `(ldIndex + 1)`. `convincingTurn` sent to clients is now correct.
- **Client** ([`js/utils/turn-order.js`](https://github.com/bh679/carkedit-online/blob/main/js/utils/turn-order.js)) — new `getPitchOrder(players, livingDeadIndex)` helper returns the deterministic rotated sequence. Consumed by [`phase23-manager.js`](https://github.com/bh679/carkedit-online/blob/main/js/managers/phase23-manager.js) (termination) and [`phase2-3.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/phase2-3.js) (pitcher name lookup).
- **Bye phase** uses the same code path — fix applies symmetrically.
- **Late joiners** (players who joined mid-game without a submitted card) are still skipped exactly as before.

## Tests

- Server: [`src/phases/LivingPhase.test.ts`](https://github.com/bh679/carkedit-api/blob/main/src/phases/LivingPhase.test.ts) — 7 tests covering both helpers across all 4 LD positions, including the wrap case (LD = last in `turnOrder`).
- Client: [`js/utils/turn-order.test.js`](https://github.com/bh679/carkedit-online/blob/main/js/utils/turn-order.test.js) — 6 tests covering `getPitchOrder` for all 4 LD positions plus edge cases.

## Game rules doc

The pitch-order rule is now documented in [`gamerules.md`](https://github.com/bh679/carkedit-online/blob/main/gamerules.md) (Phase 2 step 3).

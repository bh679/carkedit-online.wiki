[Home](Home) > Single Player

# Single Player

A solo mode where one person picks their favourite of two cards, three rounds per deck, with no server, no other players and no points. It lets a visitor experience the three decks in under a minute.

| | |
|---|---|
| **Status** | Shipped (admin-only menu entry while trialled) |
| **Client version** | `1.15.0001` |
| **Server version** | none required — client-only |
| **PRs** | [bh679/carkedit-online#311](https://github.com/bh679/carkedit-online/pull/311) · [#313](https://github.com/bh679/carkedit-online/pull/313) (share link) |
| **Merged** | 2026-10-08 |

---

## How It Works

The game walks through the decks in the normal order: **DIE → LIVE → BYE**. Each deck has three rounds.

1. **Round 1 of 3** — two random cards flip face-up. Tap your favourite.
2. **Round 2 of 3** — two new cards. Tap your favourite.
3. **Final** — your two favourites face off. The winner is your pick for that deck.

After the BYE final, the **Your Story** screen shows the three picks labelled *Your death*, *Your life* and *Your afterlife*, with **Play Again** (fresh shuffle) and **Menu**.

Progress dots under the cards show which deck you are on, coloured yellow, green and blue to match the decks.

### Where to find it

- **Share link** — open `/?solo=1` (for example `https://play.carkedit.com/?solo=1`) and a solo game starts immediately. Anyone with the link can play; no sign-in needed. The parameter stays in the address bar, so a reload starts a fresh game.
- **Share Single Player** on the Your Story screen copies that link and flashes "Link copied". If the browser blocks the clipboard, the link is shown as selectable text instead.
- **Menu** from a solo game removes `?solo=1` from the address bar.
- The **Single Player** button on the main menu renders only for signed-in **Admins** (`authUser.is_admin`) while the mode is being trialled.
- If a link carries both `?join=CODE` and `?solo=1`, the join code wins.

### Card pool

- Cards come from the client's static deck JSON, shuffled once per game. No card repeats within a game.
- DIE split ("would you rather") and mystery ("?") cards stay in and render as in multiplayer.
- BYE **Wildcard Eulogy** cards are excluded: they are prompts for the eulogy round, not afterlives.

## Screenshots

![DIE round 1 of 3: two death cards side by side with the prompt "Which death would you rather?"](images/single-player-round-1-2026-10.jpg)

![DIE final: the two favourites face off under "Your two favourites. Which one wins?"](images/single-player-final-2026-10.jpg)

![Your Story summary showing the chosen death, life and afterlife cards with Play Again and Menu buttons](images/single-player-summary-2026-10.jpg)

## Technical Notes

- **State machine** — [`js/managers/solo-manager.js`](https://github.com/bh679/carkedit-online/blob/main/js/managers/solo-manager.js): pure, immutable transitions. `createSolo(decks)` deals the first pair; `pickCard(solo, index, decks)` advances round → final → next deck → `done`. `dealPair` skips used card ids and throws if a deck runs out. Unit-tested in `solo-manager.test.js`.
- **Screen** — [`js/screens/solo.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/solo.js) renders loading, round and summary views from `state.solo`; styles in `css/screens/solo.css`.
- **Router hooks** — `soloStart()` reuses the lobby's `startPreload()` and `shuffle()`, then shows the `solo` screen; `soloPick(i)` applies the transition. Both are on `window.game`.
- **Flip reveal** — reuses `.card-flip` from `css/components/card-flip.css`. The clickable wrapper is a `div[role=button]`, not a `<button>`: Chromium flattens 3D transforms inside buttons, which left the card back showing.
- **Share link** — `buildSoloUrl()` and `stripSoloParam()` in `solo-manager.js`; the `?solo` boot branch in `js/router.js` sits after session recovery and `?join` and before `?host`.
- **State** — a single `solo` slice in `js/state.js`; `gameMode` stays `'local'` and the multiplayer `players` array is untouched.

## Related

- [How to Play](How-to-Play)
- [Game Modes](Game-Modes)
- [Roles & Permissions](Roles-and-Permissions)

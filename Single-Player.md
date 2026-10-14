[Home](Home) > Single Player

# Single Player

A solo mode where one person picks their favourite of four cards, three rounds per deck, answers any `?` card they pick, writes their own eulogy, and gets a short life story written by Claude Sonnet. No other players and no points.

| | |
|---|---|
| **Status** | Shipped (admin-only menu entry while trialled) |
| **Client version** | `1.16.0002` |
| **Server version** | `0.04.0016` (life story endpoint; the game itself is client-only) |
| **PRs** | [bh679/carkedit-online#311](https://github.com/bh679/carkedit-online/pull/311) · [#313](https://github.com/bh679/carkedit-online/pull/313) (share link) · [#314](https://github.com/bh679/carkedit-online/pull/314) (4 cards, preview, ? answers, story screens, eulogy) · [#315](https://github.com/bh679/carkedit-online/pull/315) (answer card never cropped) · [#316](https://github.com/bh679/carkedit-online/pull/316) (max one split and one ? per hand) · [#317](https://github.com/bh679/carkedit-online/pull/317) + [bh679/carkedit-api#154](https://github.com/bh679/carkedit-api/pull/154) (Done → life story) |
| **Merged** | 2026-10-08 · 2026-10-09 · 2026-10-14 |

---

## How It Works

The game walks through the decks in the normal order: **DIE → LIVE → BYE**. Each deck has three rounds.

1. **Round 1 of 3** — four random cards flip face-up in a 2x2 grid. Tap one to preview it full-screen (the same inspect overlay as the multiplayer hand: swipe or use ‹ › to browse, tap outside to close) and press **Pick this card** to confirm.
2. **Round 2 of 3** — four new cards, same preview-then-confirm.
3. **Final** — your two favourites face off. **This one wins** is your pick for that deck.

### Answering a `?` card

Picking a DIE mystery card (for example *Pick the Best Way to Die*) pauses on an answer screen: the card, its question, and a text box. **Continue** stores your answer; **Skip** moves on without one. A card you have answered is not asked again if it wins the final. The answer appears in quotes under the card on the story screens.

### Story screens

After each deck's final, a story screen shows the picks so far in **life → death → afterlife** order:

- After DIE and LIVE — *Your story so far.* with a **Continue** button. Taps on the board are ignored until you continue.
- After BYE — *This is how you carked it.* with all three cards, a **Write your eulogy** button and the **Share Single Player** link.

### Write your own eulogy

The eulogy screen shows the three picks small across the top and a text box that fills most of the screen. **Done** sends the picks and your words off to be turned into a life story (below). **Play Again** (fresh shuffle) and **Menu** sit at the bottom.

### Your life story

**Done** opens the *Your Life Story* screen: the three picks small on top, *Writing your life story…* while it waits, then a 150–250 word story in the second person ("You…") that runs from your life through your death to your afterlife, weaving in every card, any `?` answers and your eulogy. An empty eulogy is fine — the story is built from the cards alone.

- **Copy story** copies the picks, your eulogy and the story as plain text (falls back to inline text if the clipboard is blocked).
- On failure the screen shows a friendly message with **Try again** (same eulogy) and **Edit eulogy** (back to the eulogy screen with your text kept). Too many requests shows *That's a lot of lives…*; a server without an API key shows *Life stories are switched off right now.*
- **Play Again**, **Menu** and **Share Single Player** are on this screen too.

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
- A dealt hand of four holds **at most one split and at most one `?` card**. Extra ones are passed over (not used up) and turn up in a later hand. The final face-off is your own two picks, so it can still hold two of the same kind.
- BYE **Wildcard Eulogy** cards are excluded: they are prompts for the eulogy round, not afterlives.

## Screenshots

![DIE round 1 of 3: four death cards in a 2x2 grid under the prompt "Which death would you rather?"](images/single-player-round-four-2026-10.jpg)

![Full-screen preview of a tapped card with the Pick this card button and previous/next arrows](images/single-player-inspect-2026-10.jpg)

![Answer screen for the mystery card "Pick a Common Way to Die" with a text box and Continue and Skip buttons](images/single-player-answer-2026-10.jpg)

![Story so far after the DIE deck: the chosen death card with a Continue button](images/single-player-story-mid-2026-10.jpg)

![Final story screen showing the chosen life, death and afterlife cards with a Write your eulogy button](images/single-player-summary-2026-10.jpg)

![Eulogy screen: the three picks small across the top, a large text box, and the action buttons](images/single-player-eulogy-2026-10.jpg)

![Life story screen: the three picks small on top, a three-paragraph story, and Copy story, Play Again, Menu and Share buttons](images/single-player-life-story-2026-10.jpg)

## Technical Notes

- **State machine** — [`js/managers/solo-manager.js`](https://github.com/bh679/carkedit-online/blob/main/js/managers/solo-manager.js): pure, immutable transitions. `createSolo(decks)` deals the first four (`CHOICE_SIZE`); `inspectCard` / `stepInspect` / `dismissInspect` drive the preview (`inspectIndex`); `pickCard(solo, index, decks)` confirms and advances round → final → next deck → `done`. A final pick sets `stage: 'story'`; `continueStory` returns to `'round'` and `openEulogy` moves to `'eulogy'`. Picking a mystery card sets `pendingAnswer`, cleared by `answerCard(solo, text)` (answers live in `answers` keyed by card id). `SUMMARY_ORDER` (live, die, bye) is the display order; `SOLO_DECKS` stays the play order. `buildEulogyText` produces the picks + eulogy text. Life story: `buildStoryRequest` builds the API body, `startStory(solo, eulogy, requestId)` sets `stage: 'lifestory'` with `lifeStory.status: 'loading'`, and `finishStory` / `failStory` settle it only if `requestId` still matches and the stage is still `lifestory` (late replies are dropped); `buildStoryText` is the copy text. `dealPair` skips used card ids, caps specials per hand with `MAX_PER_HAND` (`split: 1`, `mystery: 1`) — capped cards stay unused and only top up a hand when nothing else is left — and throws if a deck runs out. Unit-tested in `solo-manager.test.js`.
- **Screen** — [`js/screens/solo.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/solo.js) renders loading, round (with the reused `renderInspectOverlay` from `js/components/hand.js`), answer, story, eulogy and life-story views from `state.solo`; styles in `css/screens/solo.css`.
- **Router hooks** — `soloStart()` reuses the lobby's `startPreload()` and `shuffle()`, then shows the `solo` screen; `soloInspect`, `soloStepInspect`, `soloDismissInspect`, `soloPick`, `soloAnswer`, `soloSkipAnswer`, `soloContinue`, `soloOpenEulogy`, `soloDone`, `soloRetryStory` and `soloBackToEulogy` apply the pure transitions through `updateSolo`. `copySoloLink` and `copySoloStory` share one `copyToClipboard` helper. All are on `window.game`.
- **Card sizing** — the answer-step card sits in its own `container-type: size` wrapper and is `min(100%, calc(100cqh * 5/7))` wide, so it fits whichever of width or height runs out first and is never cropped (same rule as the 2x2 round grid).
- **Flip reveal** — reuses `.card-flip` from `css/components/card-flip.css`. The clickable wrapper is a `div[role=button]`, not a `<button>`: Chromium flattens 3D transforms inside buttons, which left the card back showing.
- **Share link** — `buildSoloUrl()` and `stripSoloParam()` in `solo-manager.js`; the `?solo` boot branch in `js/router.js` sits after session recovery and `?join` and before `?host`.
- **Life story API** — `soloDone` POSTs to [`/api/carkedit/solo/story`](https://github.com/bh679/carkedit-api/wiki/API-Endpoints) (carkedit-api), which calls Claude Sonnet. Public, 5 requests per 15 min per IP; needs `ANTHROPIC_API_KEY` on the box — see [Deployment — Anthropic API Key](Deployment-Anthropic-API-Key).
- **State** — a single `solo` slice in `js/state.js`; `gameMode` stays `'local'` and the multiplayer `players` array is untouched.

## Related

- [How to Play](How-to-Play)
- [Game Modes](Game-Modes)
- [Roles & Permissions](Roles-and-Permissions)
- [Deployment — Anthropic API Key](Deployment-Anthropic-API-Key)

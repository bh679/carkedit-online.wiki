[Home](Home) > Single Player

# Single Player

A solo mode where one person answers two questions per deck — what they would rather, then what is more likely — answers the question (or reads the tip) on any card they pick that has one, chooses a side on any split card, writes their own eulogy, and gets a short life story written by Claude Sonnet. No other players and no points.

| | |
|---|---|
| **Status** | Shipped (admin-only menu entry while trialled) |
| **Client version** | `1.18.0009` |
| **Server version** | `0.05.0002` (life story endpoint; the game itself is client-only) |
| **PRs** | [bh679/carkedit-online#311](https://github.com/bh679/carkedit-online/pull/311) · [#313](https://github.com/bh679/carkedit-online/pull/313) (share link) · [#314](https://github.com/bh679/carkedit-online/pull/314) (4 cards, preview, ? answers, story screens, eulogy) · [#315](https://github.com/bh679/carkedit-online/pull/315) (answer card never cropped) · [#316](https://github.com/bh679/carkedit-online/pull/316) (max one split and one ? per hand) · [#317](https://github.com/bh679/carkedit-online/pull/317) + [bh679/carkedit-api#154](https://github.com/bh679/carkedit-api/pull/154) (Done → life story) · [#319](https://github.com/bh679/carkedit-online/pull/319) (share as image / socials) · [#322](https://github.com/bh679/carkedit-online/pull/322) (eulogy card under the story) + [bh679/carkedit-api#156](https://github.com/bh679/carkedit-api/pull/156) (story capped at 2 paragraphs / 6 sentences) · [#323](https://github.com/bh679/carkedit-online/pull/323) + [bh679/carkedit-api#157](https://github.com/bh679/carkedit-api/pull/157) (would rather → more likely; fix empty stories) · [#326](https://github.com/bh679/carkedit-online/pull/326) (each question shown full-screen first) · [#325](https://github.com/bh679/carkedit-online/pull/325) ("How I'd rather" corner ribbon) · [#329](https://github.com/bh679/carkedit-online/pull/329) (scrollable life story; Share / Play with friends / Play Again) · [#330](https://github.com/bh679/carkedit-online/pull/330) + [bh679/carkedit-api#159](https://github.com/bh679/carkedit-api/pull/159) (split cards break apart into a choice) · [#331](https://github.com/bh679/carkedit-online/pull/331) (card questions and tips) |
| **Merged** | 2026-10-08 · 2026-10-09 · 2026-10-14 · 2026-10-16 (×4) · 2026-11-14 |

---

## How It Works

The game walks through the decks in the normal order: **DIE → LIVE → BYE**. Each deck asks two questions.

1. **Would you rather (1 of 2)** — four random cards flip face-up in a 2x2 grid. Tap one to preview it full-screen (the same inspect overlay as the multiplayer hand: swipe or use ‹ › to browse, tap outside to close) and press **I'd rather this** to confirm.
2. **More likely (2 of 2)** — your would-rather card comes back in a random slot alongside three new cards, marked with a diagonal **HOW I'D RATHER** ribbon across its top-right corner. **Most likely this** is your final pick for that deck.

| Deck | Would you rather | More likely |
|---|---|---|
| DIE | How would you rather die? | How are you more likely to die? |
| LIVE | How would you rather live before you cark it? | How are you more likely to live? |
| BYE | What would you rather happen after you die? | What's more likely to happen after you die? |

Both answers are kept: the more-likely card is what happened, and the would-rather card goes into the story screens and the life story.

### Question intro

Every question opens on its own: the question fills the screen, big, bold and centred, with *Tap to skip* at the bottom. After about 2 seconds it shrinks and glides up to its usual place, the header and progress dots fade in, and the four cards flip in.

- **Tap anywhere** (or press any key) to skip straight to the cards. The skip tap never opens a card.
- Each of the six questions gets its own intro, including the more-likely question and the first question of the next deck after **Continue**.
- Opening and closing a card preview does not replay it.
- With **Reduce Motion** on, the question holds in the centre and then the cards appear, with no glide.

### Answering a card's question or tip

Many LIVE and BYE cards end with a 💬 line: a question (*What's your book about?*) or a tip (*Don't forget to tell your family!*). DIE mystery `?` cards ask their title (*Pick the Best Way to Die*). Picking any of these pauses on its own screen. The card isn't shown, only its line, in large bold text:

| Card line | Screen | Buttons |
|---|---|---|
| Contains `?` (and every `?` mystery card) | *Your answer* — the question above a text box | **Continue** stores your answer; **Skip** moves on without one |
| No `?` | *Something to think about* — the tip with a speech-bubble icon | **Continue** |

- Each card is asked at most once a game, so picking your would-rather card again as more likely asks nothing.
- *Reincarnation*'s multiplayer *Bonus Mini-Game* line is reworded for solo as *What would you like to be reincarnated as?* Any other *Bonus Mini-Game* line is skipped (`SOLO_PROMPT_OVERRIDES` and `soloPromptFor` in `js/managers/solo-manager.js`).
- Answers appear in quotes under the card on the story screens and go into the life story.

### Choosing a side on a split card

Picking a DIE split ("would you rather") card pauses on a choice screen: the card cracks along its diagonal and the two halves drift apart. Tap the half you'd take. Like `?` answers, a choice made for your would-rather card is kept and not asked again if you pick the same card as more likely. The chosen option appears under the card on the story screens, and a would-rather split card reads *You'd rather: <card> — <option>*. The life story is told both options and which one you chose.

### Story screens

After each deck's more-likely pick, a story screen shows the picks so far in **life → death → afterlife** order. When your would-rather card was different, it is listed under the card as *You'd rather: …*.

- After DIE and LIVE — *Your story so far.* with a **Continue** button. Taps on the board are ignored until you continue.
- After BYE — *This is how you carked it.* with all three cards, a **Write your eulogy** button and the **Share Single Player** link.

### Write your own eulogy

The eulogy screen shows the three picks small across the top and a text box that fills most of the screen. **Done** sends the picks and your words off to be turned into a life story (below). **Play Again** (fresh shuffle) and **Menu** sit at the bottom.

### Your life story

**Done** opens the *Your Life Story* screen: the three picks small on top, *Writing your life story…* while it waits, then a short story in the second person ("You…") that runs from your life through your death to your afterlife, weaving in every card, any answers to card questions and your eulogy. Where your would-rather and more-likely cards differ, the story plays on the gap between what you hoped for and what happened. The story is at most **2 paragraphs or 6 sentences, whichever is shorter** — the prompt asks for it and the server trims anything longer. It sits as plain text under a *Your life story* heading; your own eulogy is shown below it in a raised card under *Your eulogy* (italic). The eulogy card also shows while the story loads or if it fails, and is left out if you wrote no eulogy. An empty eulogy is fine — the story is built from the cards alone.

The screen scrolls, so a long story never cuts off the eulogy or the buttons. It always ends with three buttons, in every state (loading, story, error):

- **Share** — once the story is written, turns it into an image you can share (see below). While the story is loading or after a failure it copies the `/?solo=1` link instead.
- **Play with friends** — back to the main menu (the homepage), removing `?solo=1`.
- **Play Again** — a fresh single player game.
- On failure the screen shows a friendly message with **Try again** (same eulogy) and **Edit eulogy** (back to the eulogy screen with your text kept). Too many requests shows *That's a lot of lives…*; a server without an API key shows *Life stories are switched off right now.*

### Share your story

**Share** draws a 1080×1350 (4:5) image: the CarkedIt skull and wordmark, *How I carked it*, your three cards (illustration if it loads, otherwise a deck-coloured tile with the card title), the story sized to fit, and a *Write yours → <host>/?solo=1* footer. The share panel shows a preview and offers:

- **Share image** — the OS share sheet with the PNG attached (Instagram, Messages, etc.). Only shown where the browser can share files (`navigator.canShare({ files })`, mostly mobile).
- **Download image** — saves `carkedit-life-story.png`.
- **Post to** X, Facebook, WhatsApp or Reddit — share-intent links with text and the `/?solo=1` link (web intents can't carry an image).
- Close with ✕, Escape or a tap outside.

Progress dots under the cards show which deck you are on, coloured yellow, green and blue to match the decks.

### Where to find it

- **Share link** — open `/?solo=1` (for example `https://play.carkedit.com/?solo=1`) and a solo game starts immediately. Anyone with the link can play; no sign-in needed. The parameter stays in the address bar, so a reload starts a fresh game.
- **Share Single Player** on the Your Story screen copies that link and flashes "Link copied". If the browser blocks the clipboard, the link is shown as selectable text instead.
- **Menu** (eulogy screen) or **Play with friends** (life story screen) removes `?solo=1` from the address bar.
- The **Single Player** button on the main menu renders only for signed-in **Admins** (`authUser.is_admin`) while the mode is being trialled.
- If a link carries both `?join=CODE` and `?solo=1`, the join code wins.

### Card pool

- Cards come from the client's static deck JSON, shuffled once per game. No card repeats within a game.
- DIE split ("would you rather") and mystery ("?") cards stay in and render as in multiplayer; picking one adds a choice or answer step.
- A dealt hand of four holds **at most one split and at most one `?` card**. Extra ones are passed over (not used up) and turn up in a later hand. The more-likely hand counts your would-rather card toward these caps, so it never adds a second `?` (or split) next to one you already picked.
- BYE **Wildcard Eulogy** cards are excluded: they are prompts for the eulogy round, not afterlives.

## Screenshots

![Question intro: "How would you rather die?" big and bold in the middle of an otherwise empty screen](images/single-player-question-intro-2026-10.jpg)

![DIE would you rather (1 of 2): four death cards in a 2x2 grid under "How would you rather die?"](images/single-player-would-rather-2026-10.jpg)

![DIE more likely (2 of 2): the would-rather card Died in a Plane Crash back among three new cards under "How are you more likely to die?"](images/single-player-more-likely-2026-10.jpg)

![DIE more likely on a phone: the carried-over card Died Falling Off a Cliff with a dark HOW I'D RATHER ribbon across its top-right corner](images/single-player-rather-ribbon-2026-10.jpg)

![Final story screen: life, death and afterlife picks, each with a You'd rather line underneath](images/single-player-summary-rather-2026-10.jpg)

![Life story playing off the gap: "You swore you'd spend your life jumping out of planes…" with the eulogy card below](images/single-player-life-story-rather-2026-10.jpg)

![Full-screen preview of a tapped card with the Pick this card button and previous/next arrows](images/single-player-inspect-2026-10.jpg)

![Answer screen for Paint Your Own Coffin: "Which fun photos of your life could you use as inspiration?" in large text above a text box, with Continue and Skip](images/single-player-card-question-2026-11.jpg)

![Tip screen for Become an Organ Donor: a speech-bubble icon and "Don't forget to tell your family!" in large text, with a single Continue button](images/single-player-card-tip-2026-11.jpg)

![Choice screen for the split card "Listening to Your Favourite Music or Watching Your Favourite Movie", broken into two halves along the diagonal](images/single-player-split-choice-2026-11.jpg)

![Story so far after the DIE deck: the chosen death card with a Continue button](images/single-player-story-mid-2026-10.jpg)

![Final story screen showing the chosen life, death and afterlife cards with a Write your eulogy button](images/single-player-summary-2026-10.jpg)

![Eulogy screen: the three picks small across the top, a large text box, and the action buttons](images/single-player-eulogy-2026-10.jpg)

![Life story screen: the three picks small on top and a three-paragraph story](images/single-player-life-story-2026-10.jpg)

![End of the life story screen on a phone: eulogy card, then Share, Play with friends and Play Again buttons](images/single-player-story-ctas-2026-11.jpg)

![Generated share image: logo, How I carked it, three deck-coloured card tiles and the story](images/single-player-share-image-2026-10.jpg)

![Share panel on a phone: image preview, Download image, and X, Facebook, WhatsApp, Reddit buttons](images/single-player-share-panel-2026-10.jpg)

## Technical Notes

- **State machine** — [`js/managers/solo-manager.js`](https://github.com/bh679/carkedit-online/blob/main/js/managers/solo-manager.js): pure, immutable transitions. `createSolo(decks)` deals the first four (`CHOICE_SIZE`); `inspectCard` / `stepInspect` / `dismissInspect` drive the preview (`inspectIndex`); `pickCard(solo, index, decks, rng)` confirms and advances would rather → more likely → next deck → `done` (`ROUNDS_PER_DECK = 2`). Round 1 stores the card in `rathers[deck]` and deals `dealLikely()` — three fresh cards plus the rather card at an `rng` slot; round 2 stores `picks[deck]` and sets `stage: 'story'`. `ratherFor(solo, deck)` returns the rather card only when it differs from the pick; `continueStory` returns to `'round'` and `openEulogy` moves to `'eulogy'`. Picking a mystery card sets `pendingAnswer`, cleared by `answerCard(solo, text)` (answers live in `answers` keyed by card id). Picking a split card (`isSplitChoice`) with no stored choice sets `pendingChoice`, cleared by `chooseOption(solo, 0|1)` (choices live in `choices` keyed by card id); `choiceFor` returns `{ chosen, other }` and `cardLabel` gives `title — option`. `buildStoryRequest` adds `choice` to any split card, and the API prompt adds `They chose: X (over Y)`. `SUMMARY_ORDER` (live, die, bye) is the display order; `SOLO_DECKS` stays the play order. `buildEulogyText` produces the picks + eulogy text. Life story: `buildStoryRequest` builds the API body (each pick carries `rather`), `startStory(solo, eulogy, requestId)` sets `stage: 'lifestory'` with `lifeStory.status: 'loading'`, and `finishStory` / `failStory` settle it only if `requestId` still matches and the stage is still `lifestory` (late replies are dropped); `dealPair(deck, usedIds, { size, holding })` skips used card ids, counts `holding` cards toward the caps, caps specials per hand with `MAX_PER_HAND` (`split: 1`, `mystery: 1`) — capped cards stay unused and only top up a hand when nothing else is left — and throws if a deck runs out. Unit-tested in `solo-manager.test.js`.
- **Screen** — [`js/screens/solo.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/solo.js) renders loading, round (with the reused `renderInspectOverlay` from `js/components/hand.js`), answer, story, eulogy and life-story views from `state.solo`; styles in `css/screens/solo.css`.
- **Router hooks** — `soloStart()` reuses the lobby's `startPreload()` and `shuffle()`, then shows the `solo` screen; `soloInspect`, `soloStepInspect`, `soloDismissInspect`, `soloPick`, `soloAnswer`, `soloSkipAnswer`, `soloContinue`, `soloOpenEulogy`, `soloDone`, `soloRetryStory` and `soloBackToEulogy` apply the pure transitions through `updateSolo`. `copySoloLink` uses the `copyToClipboard` helper. All are on `window.game`.
- **Card sizing** — the answer-step card sits in its own `container-type: size` wrapper and is `min(100%, calc(100cqh * 5/7))` wide, so it fits whichever of width or height runs out first and is never cropped (same rule as the 2x2 round grid).
- **Question intro** — `createSolo`, the would-rather → more-likely deal, and the deal into the next deck set `intro: true`; `endIntro(solo)` clears it, and `inspectCard` is a no-op while it is set. While `intro` is on, `renderRound` adds `.screen--solo-intro` and `data-solo-intro` and leaves out `data-solo-reveal`, so the cards wait face-down. [`js/screens/solo-intro.js`](https://github.com/bh679/carkedit-online/blob/main/js/screens/solo-intro.js) measures the in-flow prompt, sets `--intro-dy` to centre it, holds `INTRO_HOLD_MS` (2200), then adds `.solo__prompt--settling` (font-size and transform transition over `INTRO_MOVE_MS`, 600) and calls `onDone`. The skip is a capture-phase `click`/`keydown` listener — click rather than pointerdown so the re-render can't hand the same tap to a card. `syncSoloIntro()` in `js/router.js` cancels any running intro on every render and starts one (in `requestAnimationFrame`) when the new screen is a question still in its intro; `onDone` is `updateSolo(endIntro)`. Note `requestAnimationFrame` doesn't run in a hidden tab, so the intro waits until the page is visible.
- **Flip reveal** — reuses `.card-flip` from `css/components/card-flip.css`. The clickable wrapper is a `div[role=button]`, not a `<button>`: Chromium flattens 3D transforms inside buttons, which left the card back showing.
- **No re-flip on re-render** — each flip card carries `data-flip-key="solo:<deck>:<round>:<cardId>"`. `showScreen` (`js/router.js`) records which keyed cards are face-up before replacing the screen and restores them face-up before first paint, so inspecting, browsing ‹ › or closing the overlay doesn't replay the flip; a new round's cards (including the carried "rather" card) still flip. The phase 1 die card (`die:<id>`) and pitched card (`pitch:<id>`) use the same mechanism (v1.18.0000).
- **"How I'd rather" ribbon** — in round 2, `renderRound` compares each card's `cardId()` with `cardId(solo.rathers[deck])`; the match gets `.solo__choice--rather` and a `.solo__rather-clip` > `.solo__rather-ribbon` inside its `.card-flip` (a sibling of `.card-flip__inner`, so the 3D flip doesn't hide it), plus *(your 'rather' pick)* in its `aria-label`. The clip is `overflow: hidden` with the card's radius and `container-type: inline-size`, so the band's position and font (`clamp(5px, 4cqw, 11px)`) scale with the card. The band is dark with a deck-coloured top/bottom border (a solid deck colour vanished on gold DIE cards). It stays at opacity 0 until the card has `.card-flip--revealed`, then fades in after the flip; cards restored face-up on re-render show it instantly. The full-screen preview does not show it. Tested in `js/screens/solo.test.js` (v1.18.0003).
- **Share link** — `buildSoloUrl()` and `stripSoloParam()` in `solo-manager.js`; the `?solo` boot branch in `js/router.js` sits after session recovery and `?join` and before `?host`.
- **Life story length** — carkedit-api `src/services/life-story.ts`: `STORY_MAX_PARAGRAPHS = 2`, `STORY_MAX_SENTENCES = 6` go into the system prompt, and `clampStory()` trims the model's reply to both limits before returning it (`STORY_MAX_TOKENS` 600). Sonnet 5.5 thinks by default and thinking counts toward `max_tokens`, so `thinkingFor()` sends `thinking: {type: "between_tools"}` (thinking off) for Sonnet 5.5 — at 350 tokens with thinking on, replies often came back with no text (*Couldn't write your story right now*). The optional `rather` card on each pick is listed in the prompt as *What they would rather*.
- **Eulogy card** — `renderStoryBody(story, eulogy)` in `js/screens/solo.js` renders `.solo__story-section` (plain) then `.solo__eulogy-panel` (card); paragraphs via the shared `toParagraphs()` helper. `renderStoryCtas(story)` adds the `.solo__ctas` stack after it — `.solo__story-share` → `soloShareStory()` when ready, else `.solo__share-btn` → `copySoloLink()`; then `soloMenu()` and `soloStart()`. `.solo__lifestory-screen` has `overflow-y: auto; min-height: 0` because `body` and `#app` are `overflow: hidden`. Tested in `js/screens/solo.test.js`.
- **Life story API** — `soloDone` POSTs to [`/api/carkedit/solo/story`](https://github.com/bh679/carkedit-api/wiki/API-Endpoints) (carkedit-api), which calls Claude Sonnet. Public, 5 requests per 15 min per IP; needs `ANTHROPIC_API_KEY` on the box — see [Deployment — Anthropic API Key](Deployment-Anthropic-API-Key).
- **Share image** — [`js/utils/story-image.js`](https://github.com/bh679/carkedit-online/blob/main/js/utils/story-image.js): pure layout (`wrapLines`, `fitStory` shrinks 40→22px then truncates with an ellipsis, `layoutShareImage`, `footerText`, all unit-tested with a fake `measure`) plus Canvas 2D `renderStoryImage` (images load with a 4s timeout and fall back to tiles; logo is `assets/CarkedIt-skull.webp` because `assets/CarkedIt.webp` is a broken committed symlink). The overlay is [`js/components/story-share-panel.js`](https://github.com/bh679/carkedit-online/blob/main/js/components/story-share-panel.js) (reuses `share-panel__*` styles); router handlers `soloShareStory`, `soloShareImage`, `soloDownloadImage`, `closeStoryShare`. The image is built on the Share tap and *Share image* is a second tap so `navigator.share` runs in a fresh user gesture (iOS).
- **State** — a single `solo` slice in `js/state.js`; `gameMode` stays `'local'` and the multiplayer `players` array is untouched.

## Related

- [How to Play](How-to-Play)
- [Game Modes](Game-Modes)
- [Roles & Permissions](Roles-and-Permissions)
- [Deployment — Anthropic API Key](Deployment-Anthropic-API-Key)

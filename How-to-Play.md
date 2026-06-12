[Home](Home) > How to Play

# How to Play

A standalone page that explains how to set up an online game and how the game is played, reachable from the main menu.

## Overview

New players — especially friends opening a shared invite link — had no in-app explanation of the game. The rules previously lived only in `gamerules.md`, a developer document. The **How to Play** page (`/how-to-play`) fills that gap with a single, brand-styled page linked from the menu, between **Join Game** and **Expansions**. It has two tabs: **Set Up a Game** and **How It Works**.

## How It Works

### Set Up a Game

Three steps cover hosting and inviting:

1. **Host a Game** — carries a gold *Free Account Required* badge. Start Game → Online → Create Private Room.
2. **Share the Link** — tap the room code to copy the invite link and send it to friends.
3. **Join & Start** — carries a green *No Account Required* badge. Friends open the link; the host taps Start Game.

A highlighted callout recommends playing together on a video call (Zoom, Google Meet, FaceTime). The **Start a Game →** button deep-links straight to the lobby's "Your Details / Create a Room" screen, and the two account badges match the lobby copy from [Require Signup to Host](Require-Signup-to-Host).

### How It Works (rules)

Summarises the game: the goal (most points wins, crowned the Legendary Death Doula), the three decks (Die / Live / Bye, shown with their card-back images and deck colours), the four phases (Die!, Live!, Bye!, Eulogy Wildcard), winning, and the short-game variant.

### Tabs and deep-linking

The two tabs are a client-side segmented control with `#setup` / `#play` hash deep-links, so the selected tab survives a refresh and can be linked directly.

## Screenshots

![Set Up a Game tab — three steps with the Free Account Required and No Account Required badges, plus the video-call tip](images/how-to-play-setup-2026-06.png)

![How It Works tab — the goal, the three decks, the four phases, and winning](images/how-to-play-how-it-works-2026-06.png)

## Technical Notes

- **Standalone page, not an SPA screen.** `how-to-play.html` loads `js/how-to-play/app.js` and `css/screens/how-to-play.css`, mirroring `expansions.html`. The clean URL `/how-to-play` resolves via `.htaccess` on staging and `express.static({ extensions: ['html'] })` in production.
- **Pure render functions.** `app.js` exports `render`, `renderSetupPanel`, `renderPlayPanel`, `normaliseTab`, `isTabActive`, and the content data; the DOM bootstrap is guarded (`typeof document !== 'undefined'`) so the module imports cleanly under `node --test`. Tests live in `js/how-to-play/app.test.js`.
- **Deep-link.** `js/router.js` init handles `?host=1` → `setState({ lobbyStep: 'details' })` + `showScreen('online-lobby')`, mirroring the existing `?join=<code>` handling and `window.game.openOnlineLobby()`.
- **Menu link.** `js/screens/menu.js` adds the How to Play link between Join Game and Expansions.
- **Colours.** Only `var(--color-*)` tokens — deck colours for the decks, gold for the required badge, green for the no-account badge.

Shipped in carkedit-online v1.08.0011 ([carkedit-online#270](https://github.com/bh679/carkedit-online/pull/270)).

## Related

- [Require Signup to Host](Require-Signup-to-Host) — the account model the badges reflect, and the screen the "Start a Game" button deep-links into.
- [Online Rejoin On Reload](Online-Rejoin-On-Reload) — reconnecting to an online game after a reload.

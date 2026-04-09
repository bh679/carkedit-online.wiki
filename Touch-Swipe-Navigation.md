[Home](Home) > Touch Swipe Navigation

# Touch Swipe Navigation

Natural swipe and drag gestures across every horizontal card list and full-screen card preview in the CarkedIt client.

| | |
|---|---|
| **Status** | Shipped |
| **Client version** | `1.06.0084` |
| **PR** | [bh679/carkedit-online#116](https://github.com/bh679/carkedit-online/pull/116) |
| **Merged** | 2026-04-09 |

---

## What it does

### On any horizontal card strip

- **Touch flick** (mobile) → native scroll, lands on a card boundary on release.
- **Click + drag** (desktop) → strip pans 1:1 with the cursor, then snaps to the nearest card boundary on release.
- **Arrow buttons** still work as before (`scrollBy({ behavior: 'smooth' })`).
- **Static click** on a card still opens the pack/preview as before.

### On any full-screen card preview overlay

- **Swipe left** → next card.
- **Swipe right** → previous card.
- **Tap arrow buttons** still works.
- **Tap dark backdrop** still dismisses.

### On every card image

- **Native image-drag** disabled — clicking on an illustration pans the strip instead of starting a browser drag-ghost.
- **Right-click → Save Image** disabled — context menu is suppressed inside any `.card`.
- **iOS long-press callout** disabled.

---

## Surfaces covered

| Surface | Strip drag | Overlay swipe |
|---|---|---|
| Lobby pack preview strip | yes | yes |
| Marketplace browse rows (Newest / Official / Most Used / Most Saved) | yes | n/a |
| Marketplace pack detail Die / Live / Bye sections | yes | yes |
| Edit pack (card designer) Die / Live / Bye sections | yes | n/a |
| Dashboard card analytics strip | yes | yes |
| Dashboard game-detail player cards / phases / per-phase strips | yes | n/a |
| Dashboard pack-stats table wrapper | yes | n/a |
| In-game player list chips | yes | n/a |
| Hand inspect overlay (phase 1) | n/a (fan layout) | yes |
| Judging card inspect overlay (phase 2/3) | n/a | yes |
| Living Dead profile card view | n/a | n/a (close-only, no prev/next) |

---

## How it works (one DRY shared primitive)

Three lightweight pieces of code give every existing and future surface this behaviour without changing any call site:

1. **`css/components/card-list.css`** — adds `scroll-snap-type: x proximity` to `.card-list__scroll` and `scroll-snap-align: start` to `.card-list__item`. Proximity (not mandatory) keeps arrow-button smooth scrolls smooth.

2. **`js/components/swipe-overlay.js`** (new) installs two document-level pointer-event delegates, idempotently guarded by a `window.__swipeOverlayInit` sentinel:
   - **Overlay swipe**: a horizontal swipe ≥40 px / ≤60 px vertical / ≤600 ms inside any `.hand__inspect-overlay` synthesizes a click on its `.hand__nav-btn--prev` or `.hand__nav-btn--next` button.
   - **Drag-to-scroll**: on non-touch pointers (mouse/pen), pointerdown finds the nearest horizontally-scrollable ancestor via `getComputedStyle().overflowX === 'auto' | 'scroll'` + `scrollWidth > clientWidth`, then pans `scrollLeft` 1:1 with the cursor. Temporarily sets `scroll-snap-type: none` and `scroll-behavior: auto` inline during drag, restores both on release. A 5 px threshold disambiguates drag from click; a one-shot capture-phase click swallower kills the trailing click after a real drag.

3. **Anti-drag CSS + attribute hardening** — `.card__img`, `.card-back__image`, and `.ld-profile__card-img` get `pointer-events: none` (events route to the parent `.card` / `.card-list__item`) plus `user-drag: none` + `user-select: none` + `touch-callout: none`. Every card `<img>` also gets `draggable="false"`. A capture-phase `contextmenu` listener inside the swipe-overlay module calls `preventDefault()` for any right-click on a card.

The module is imported as a side effect from both `js/components/card-list.js` and `js/components/hand.js`, so any page that renders a card list **or** a hand inspect overlay loads the delegate automatically. Idempotent install means double imports are safe.

---

## Why it's done this way

- **Zero call-site edits.** Every overlay renderer (`hand.js`, `phase2-3.js`, `dashboard.js`, `router.js`, `card-preview-overlay.js`, `living-dead-profile.js`) and every list renderer (`dashboard.js`, `pack-selector.js`, `marketplace/app.js`, `card-designer/app.js`, the hand-rolled marketplace browse rows) inherits the new behaviour through shared CSS classes and the document-level delegates.
- **Future-proof.** New scroll containers added later automatically pick up drag-to-scroll if they have `overflow-x: auto`. New inspect overlays automatically pick up swipe if they use the `.hand__inspect-overlay` class with the standard nav-button children.
- **Mobile and desktop both feel native.** Touch pointers explicitly bail out of the drag-to-scroll delegate so native scroll + the new CSS scroll-snap drive mobile UX. Desktop mouse drives drag-to-scroll. Both end with the same scroll-snap-on-rest feel.
- **Image drag fix is structural, not a workaround.** `pointer-events: none` on `.card__img` is the root fix — the image can never receive events at all, so the parent `.card` always wins hit-testing. `draggable="false"` is the belt-and-braces backup for browsers that bypass pointer-events for image drag.

---

## Files touched

```
 css/components/card-list.css         |   5 +
 css/components/card.css              |  25 ++++
 dashboard.html                       |   4 +-
 index.html                           |   4 +-
 js/components/card-list.js           |   4 +
 js/components/card.js                |   4 +-
 js/components/cardBack.js            |   1 +
 js/components/hand.js                |   5 +
 js/components/living-dead-profile.js |   2 +-
 js/components/swipe-overlay.js       | 228 +++++++ (new file)
 js/dashboard.js                      |   6 +-
 package.json                         |   2 +-
 12 files changed, 279 insertions(+), 11 deletions(-)
```

---

## Tunable thresholds

All in `js/components/swipe-overlay.js`:

| Constant | Value | Meaning |
|---|---|---|
| `MIN_DX` | 40 px | Minimum horizontal travel before a swipe gesture counts inside an overlay |
| `MAX_DY` | 60 px | Maximum vertical deviation — bigger and the swipe is rejected as a vertical gesture |
| `MAX_DURATION` | 600 ms | Maximum gesture duration — slower than this and the swipe is rejected |
| `DRAG_THRESHOLD` | 5 px | Minimum pointer movement before a drag-to-scroll is considered "active" (swallows trailing click) |

---

## Rollback

Each part is a separate commit on the merged feature branch. Revert any one in isolation:

```bash
git revert <merge-commit>             # whole feature
# or, individually on the rebased branch:
git revert 300bb47                    # image drag + contextmenu suppression
git revert 5c7a738                    # drag-to-scroll for horizontal strips
git revert 19b8eb2                    # scroll-snap + overlay swipe
```

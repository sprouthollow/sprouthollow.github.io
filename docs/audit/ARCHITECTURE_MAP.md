# Sprout Hollow: Architecture Map

_Audit of commit `0b74769` (main, 2026-11-24). This is the build that is live at https://sprouthollow.github.io/. I read the code without changing it._

## 1. Technology stack
| Layer | Implementation | Evidence |
|---|---|---|
| Language | Vanilla JavaScript (ES2020) with no framework, no build step and no bundler | `index.html` loads 5 classic `<script>` tags |
| Rendering | HTML strings assigned to `innerHTML` for the UI and boards; inline SVG for art; `<image>` inside SVG for the painted backgrounds | `js/core.js:121` `render()`; `js/scenes.js:125` `painted()` |
| Styling | One CSS file (387 lines) with CSS custom properties, `light-dark()`, container queries (`cqw`/`cqh`) and `color-mix()` | `css/style.css` |
| Audio | Web Audio API, all sound generated in code (oscillators plus a convolver reverb). There are no audio files | `js/core.js:33-80` |
| Persistence | `localStorage` | `js/core.js:22-26`, `js/features.js:442` |
| Offline / install | PWA: `manifest.webmanifest` and a service worker (`sw.js`) | `sw.js` (9 lines) |
| Hosting | GitHub Pages, from the root of the `main` branch of the `sprouthollow/sprouthollow.github.io` repository | repository settings |
| External runtime dependencies | Google Fonts (Fredoka, Nunito, Patrick Hand) and qrcodejs 1.0.0 from cdnjs | `index.html:15`, `index.html:69` |

## 2. Files in the repository
```
/
├── index.html              4.7 KB   markup shell: header, tabs, board containers, modal, script tags
├── manifest.webmanifest    0.4 KB   PWA manifest (name, icons, standalone display)
├── sw.js                   1.3 KB   service worker, cache 'sprout-hollow-v15'
├── icon.svg / icon-192.png / icon-512.png   app icons
├── css/style.css          38.8 KB   all styles; nine "layers" appended over time (see TECHNICAL_DEBT.md)
├── js/
│   ├── entitlements.js     1.3 KB   read-only purchase-entitlement client (ENDPOINT = null)
│   ├── scenes.js          27.4 KB   painted scenes, SVG fallback scenes, companion art
│   ├── features.js       109.0 KB   every system added after v1 (630 very long lines)
│   └── core.js            27.2 KB   original game: state, crops, weather, woods map, mole, audio, render loop
├── art/                    1.2 MB   5 painted WebP backgrounds (1600×686)
└── docs/
    ├── ASSESSMENT.md, MONETIZATION.md     earlier planning docs
    └── audit/                             this audit
```
Nothing else exists. There are no tests, no package.json, no lint configuration and no CI in the repository. The browser tests I used during development live only in my temporary workspace and were never committed.

## 3. Script load order and module contract
`index.html` loads the scripts in this order:
1. `qrcodejs` (CDN). Defines `window.QRCode`.
2. `js/entitlements.js`. Defines `window.SHEnt`.
3. `js/scenes.js`. Defines `window.SHScenes`, with `set`, `creature`, `art` and `list`.
4. `js/features.js`. Defines `window.SHX`, the extension object with `tabs`, `init`, `side`, `after`, `emit`, `explore`, `mapGen`, `growMul`, `paused` and `walk`.
5. `js/core.js`. Owns the game state `S`, then publishes `window.SH` (`js/core.js:224`) and calls `SHX.init()`.

**The contract:** `core.js` calls into `features.js` only through `X()` (that is, `window.SHX`), at these points:

| Hook | Where in core.js | Purpose |
|---|---|---|
| `X().tabs.includes(tab)` | `render()` | Decides whether the board area shows features content (the `#ext` container) |
| `X().side(tab, html)` | `render()` | Lets features.js rewrite the side panel HTML |
| `X().after(tab)` | after `render()` | Runs after each render: sheets, scenes, walking layer, level-up check, egg and festival checks |
| `X().emit('harvest' \| 'plant' \| 'order' \| 'day' \| 'mole', arg)` | the related actions | Counters, quests and visual effects |
| `X().explore(e, t, i)` | `explore()` | New Whisperwood tile types (materials, secrets, companions) |
| `X().mapGen(m)` | `blankMap()` | Adds those tile types when a map is generated |
| `X().growMul(p)` | the tick | Growth multipliers from seasons and companions |
| `X().paused()` | the tick | Pause support |

`features.js` reaches back into core only through `window.SH` (the state getter `S`, `save`, `render`, `toast`, `modal`, `close`, `sfx`, `CROPS`, `ICON`, `lvl`, `newDay`, `cropSVG`, `price` and `AU`).

## 4. Rendering architecture
- **Main loop:** `setInterval(1000ms)` at `js/core.js:216` grows crops, advances time and calls `render()` once a second (unless the game is paused or the modal is in mole mode).
- **render()** (`js/core.js:121`) rebuilds `#field`, `#map` and `#tools` with `innerHTML` on every call, and only rebuilds `#side` when its HTML string has changed (a fix from 2026-11-23). I measured one render at 0.4–0.9 ms on desktop Chrome. That's cheap, but the full DOM swap also discards focus and hover states every second.
- **The world view** is the `.scene` SVG behind the board. `SHScenes.set(name)` swaps in a cached SVG string per scene (`js/scenes.js:132`). The painted scenes are an `<image>` plus glow circles, fireflies, light rays and a vignette.
- **Walk mode** (`js/features.js:476-530`) appends a `<g id="walk">` to the scene SVG with hotspots, the farmer and companions. Movement uses CSS transitions on SVG transforms, and the camera pans by tweening the SVG `viewBox` with `requestAnimationFrame`. There is no collision, no pathfinding and no depth sorting.
- **Effects** (confetti, coin flights, particle bursts) are temporary DOM nodes with CSS keyframes (`js/features.js:462-474`).
- **Scene ambience** is CSS animations (`.ffly`, `.flick`, `.sway`, `.bfly`, `.spin`, `.smoke`, `.rays`).

## 5. Game state
- **The single state object `S`** (`js/core.js:24`) holds coins, gems, xp, day, weather (wx), energy, map position, plots[16], basket, rare seeds, orders, the Whisperwood map, tool and seed choice, tab, combo, quest stats (`st`), claimed quests and friends.
- **The extension namespace `S.x`** (`js/features.js:126` `defaults()`) holds everything added later: tutorial, daily systems, materials, items, decor, cottage, NPC hearts, companions, secrets, questlines, daily quests, achievements, collections, counters `c`, player, fish, creek, story, meadow, mail, egg, promise, festival, gifts, bonds, home style, flowers, butterflies and lastLvl.
- **Migration:** `migrate()` (`js/features.js:129`) fills in missing keys, maps old companion ids (`OLD_COMP`) and carries over v2 counters. Save version is `S.x.v = 3`.
- **Temporary state that isn't saved:** fishing `F`, butterflies `BF`, the walk camera `CAM`, `WALK.on`, the sheet selection `SHEET`, `PAUSED` and the modal queue `MQ`.

## 6. Saving and loading
| Item | Detail |
|---|---|
| Main save key | `localStorage['sprout-hollow-v2']`, the whole `S` as JSON. Measured at 2.4 KB on a mid-game save |
| When it saves | Every tick (once a second) and after every action |
| Backup | `localStorage['sprout-hollow-backup']`, at most once a day (`js/features.js:442`) |
| Audio settings | `localStorage['sh-audio']` |
| Export and import | A Base64 JSON save code in Journal → Save, which checks that the data includes `plots` |
| Session token | `localStorage['sh-session']`, read by `entitlements.js` and never set (there is no backend) |
| Cloud saves | None |
| Risks | The key name says v2 while the content is v3. Saving every second wears on storage and keeps a race window open if two tabs are running. There is no checksum. |

## 7. Assets
- `art/*.webp`: 5 painted backgrounds referenced by `ART` (`js/scenes.js:123`). They are cached for offline use through `sw.js`.
- **Everything else is code-drawn SVG:** crops (`core.js:89-106`), map icons (`core.js:107`), NPC portraits (`features.js:154`), companions (`scenes.js:139-148`), decor (`features.js:163`), fish, flowers, butterflies, chapter art and the fallback scenes.
- There are no sprite sheets, no animation frames, no fonts stored locally and no audio files.

## 8. Audio
- **Music:** a 3/4 waltz in F built from chords `CH` and melody `MEL` (`core.js:49-63`), driven by `setInterval(420ms)`. It plays through a shared master gain, music and effects gain buses, and a generated impulse-response reverb.
- **Sound effects:** 11 procedural effects in `SFX` (`core.js:65`).
- Audio starts on the first `pointerdown`, suspends when the page is hidden or the game is paused, and the on/off settings are saved.

## 9. Hosting and deployment
- GitHub Pages serves `main` at the root. Each deploy takes about 40–60 seconds through the `pages-build-deployment` workflow.
- **Service worker** (`sw.js`):
  - App code (`.html`, `.js`, `.css`) is fetched network-first with `cache:'no-cache'`, so updates arrive on the next launch.
  - Other files are cache-first.
  - Any change to the cached file list requires bumping the cache name.
- The Claude GitHub App is installed on the `sprouthollow` organization, so I can push directly.

## 10. Dependencies and limitations
| Dependency or constraint | Risk |
|---|---|
| Google Fonts over the network | It falls back to system fonts when offline. The fonts aren't cached by `sw.js` because they live on a different origin |
| qrcodejs from cdnjs | Fetched through the service worker; without the network the QR code falls back to a text link |
| DOM and SVG rendering | Fine for menus and fixed boards. It doesn't scale to hundreds of moving or sorted sprites, tilemaps, or isometric depth (see RECOMMENDED_TECH_STACK.md) |
| `localStorage` | About 5 MB per origin, synchronous, can be evicted by iOS Safari under storage pressure or for sites not used in 7 days, and doesn't sync between devices |
| No modules or types | All state is mutated globally, nothing is checked at compile time, and refactors carry high regression risk |

## 11. What I could not access
- **Real-device iOS Safari and Android Chrome.** I tested the layout in headless Chrome with mobile emulation only.
- **The Sakura Springs project**, which your brief mentions as a visual reference. It isn't in this repository, so I didn't audit it. Your notes say it lives at `naekitakadoportfolio.github.io/sakura-springs`. I'd need that repository attached, or confirmation of which visual elements to keep.
- **The Figma source file** for the paintings (`AI Image Maker (free)`, file key `J2EKKmY7uv3iLSTLdt4elA`). The images exist in Figma, but the repository stores only the 1600 px WebP exports.

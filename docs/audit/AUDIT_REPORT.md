# Sprout Hollow: Full Audit Report

_Commit `0b74769`, live at https://sprouthollow.github.io/. Audited 2026-12-01. I read the code and played it without changing it._
Supporting documents: [ARCHITECTURE_MAP](ARCHITECTURE_MAP.md) · [GAMEPLAY_FEATURE_MATRIX](GAMEPLAY_FEATURE_MATRIX.md) · [ASSET_INVENTORY](ASSET_INVENTORY.md) · [TECHNICAL_DEBT](TECHNICAL_DEBT.md) · [DEVELOPMENT_ROADMAP](DEVELOPMENT_ROADMAP.md) · [RECOMMENDED_TECH_STACK](RECOMMENDED_TECH_STACK.md)

## Summary
Sprout Hollow is a charming, stable browser game with a lot of features: farming, 3 exploration regions, fishing, a meadow, crafting, a cottage, 5 villagers, 7 companions, a 4-chapter story, festivals and sharing. But almost every system is **one tap followed by a short wait**, and most of them share a few resources while rewarding the player in similar ways. The playtester's feedback ("it gets boring after a while") points to **depth and purpose**, not missing content. Players get stuck because:
1. There's no reason to choose one thing over another. All crops earn the same XP per minute.
2. Progression stops. Nothing unlocks after level 4 (apart from the meadow at level 6).
3. Rewards pile up with nothing meaningful to spend them on.
4. The world is a backdrop, not a place. Villagers aren't in it and farming doesn't happen in it.
5. Exploration is random rather than discovered.

The architecture can support one more round of polish, but **not** the Township- or Luma-style plans (buildings, production chains, NPC schedules, districts). I recommend **extending, not rewriting**: move the game logic into modules and replace only the world view with Phaser 4, keeping the existing panels.

---
## Part 1: Project architecture (full detail in ARCHITECTURE_MAP.md)
1. **Stack:** vanilla JavaScript, with HTML strings plus SVG for the UI and art, CSS, and Web Audio. No framework and no build step.
2. **Files:** 5 JavaScript files (`core.js` 27 KB, `features.js` 109 KB, `scenes.js` 27 KB, `entitlements.js` and `sw.js`), one CSS file of 39 KB, 5 WebP paintings (1.2 MB), icons and 2 older docs.
3. **Entry point:** `index.html` loads `entitlements.js`, then `scenes.js`, then `features.js`, then `core.js`. `core.js` publishes `window.SH` and calls `SHX.init()`.
4. **State:** one object `S`, plus the extension namespace `S.x` (`features.js:126`).
5. **Saving:** `localStorage['sprout-hollow-v2']`, written every second. A daily backup goes to `sprout-hollow-backup`. Save codes can be exported and imported.
6. **Persistence:** on the device only; no cloud.
7. **Assets:** 5 paintings in `art/`; everything else is drawn in code.
8. **Audio:** generated in code (one waltz plus 11 sound effects); no audio files.
9. **Hosting:** GitHub Pages, from the `main` branch root. A service worker (cache v15) fetches code network-first and assets cache-first.
10. **Dependencies:** Google Fonts and qrcodejs (cdnjs). The main limits are the DOM rendering model, `localStorage`, and the code not being split into modules.

**Measured** in headless Chrome with a phone viewport:
- `render()` takes 0.4–0.9 ms.
- About 315 DOM elements.
- About 3 MB of JavaScript memory.
- A 2.4 KB save.
- The farm board is rebuilt once a second, every second.

---
## Part 2: Gameplay audit
The matrix of what works, what's partial, what's decorative and what's missing for every feature is in **GAMEPLAY_FEATURE_MATRIX.md**. The main points:
- **Works:** farming, Whisperwood, the mole, fishing, the meadow, crafting, cottage decorating, villager hearts and gifts, companions (pet, feed, skins, bonds), story chapters 1–4, daily quests, festivals, achievements, collections, music and sound, pause, share and install, postcards, visit links, gift codes, walking with hotspots.
- **Partial:** crop choice (every crop earns the same), dialogue depth (6 lines per villager), walking (cosmetic movement), inventory (spread across 7 panels), companion perks (Fluffkin's doesn't work), coin sinks, levels 5 and up (they unlock nothing).
- **Decorative or not functional:** the Market (everything says "Coming soon"), and the painted farm, which doesn't show the actual crops.
- **Missing:** building placement, production chains, farm expansion, villagers in the world, schedules, puzzles, choices that matter, region music, cloud saves.

---
## Part 3: Visuals and interaction
| Area | Assessment |
|---|---|
| Art direction | **Strong.** The 5 painted backgrounds are cohesive and look like a premium storybook. They're the best thing in the game |
| Characters | **Weak point.** The tiny code-drawn farmer and the face-only villager portraits look out of place against the paintings. Companions are cute but small |
| Environment | Beautiful but static. You look at the paintings rather than play in them. The only life is glows, fireflies and walk hotspots |
| UI and UX | Tidy journal style. But 9 tabs, 3 region buttons, side cards and panels make for a **dashboard feel**, which is what the brief wants to avoid. Too much text |
| Navigation | Learnable, but too many places to check. New players don't know where the fun is |
| Visual feedback | Good after v4: bursts, coin flights, confetti, speech bubbles |
| Animation | Gentle CSS animations. No character animation beyond a leg bob. No harvest or growth animations in the world |
| Interaction depth | **Shallow.** Almost every action is a single tap with an immediate result |
| Mobile | No page scrolling, the board fills the space, tap targets are 32 px or more (I measured zero below 32 px), fonts are 13 px or larger. Verified only in emulation; not tested on a real device |
| Accessibility | Buttons are labelled (zero without labels), and reduced-motion is respected. Gaps: modals don't trap focus, colour is the only signal for some states, and there's no alternative to the fishing timing |

**Where it feels static or repetitive:**
- The board replaces the world on farming tabs.
- Daily quests reuse the same 7 verbs.
- The same 6 villager lines repeat.
- The same music plays everywhere.
- Whisperwood is random tapping.
- Butterflies can always be caught.
- Fishing is one reaction timing.

---
## Part 4: Retention analysis
### A first-time player (minutes 0–10)
- Before the first tap on the farm there's the welcome and naming screen, 7 text tutorial cards and the story intro: **9 screens to read**. A 15-year-old will likely skim them.
- The first harvest takes 20 seconds, and the first level-up comes after about 8 turnips. That's good.
- Then the story sends you to walk in Whisperwood and relight lanterns, which needs Glow mushrooms the player doesn't have yet. **This is the first point of confusion.**

### After about 30 minutes
- Level 4 is reached, all crops are unlocked, and **the last farming unlock is gone.**
- In-game time has passed about 15 days, so two seasons and two festivals have gone by. Seasons feel unimportant.
- Coins have built up into the hundreds with only 5 furniture items to buy. Your own save had 1,014 coins at level 4 on day 69.
- Whisperwood has been reset several times. Nothing on it is permanent, so there's nothing left to explore.
- Villager dialogue repeats. Daily quests can't be redone until tomorrow.
- **What's left is tapping plots, which a teenager will rightly find boring.**

### Why the playtester gets bored and lazy
| Cause | Evidence | Effect |
|---|---|---|
| No decisions | Every crop earns the same XP per minute (384); orders always pay 1.6×; tapping a plot ignores the selected tool | The brain gets nothing to solve |
| Rewards with nothing to spend them on | Coins pile up; gems have 3 uses | Rewards stop motivating |
| Progression stops | Unlocks only at levels 2, 3, 4 and 6 | No visible next goal |
| Little skill or mastery | The mole and fishing timing are the only tests of skill | Nothing to get better at |
| No long-term project | Nothing is built that grows over days | Nothing to come back for |
| The world isn't playable | Villagers aren't in the world; farming isn't in the world | No sense of being there |
| Pacing that's too fast and too shallow | 2-minute days, 14-minute seasons | Time loses meaning; the story ends quickly |
| Mostly solo | No friends present or visiting live | Teenagers stay for friends |

### Fixes in order of impact (each maps to a roadmap phase)
1. **A long-term building goal** (Township's core): restore and expand the village, with buildings that unlock production. *Phases 3 and 4.*
2. **Real choices:**
   - crops with different trade-offs
   - orders with different rewards
   - dialogue choices
   - which building to unlock first

   *Phases 3 and 4.*
3. **Exploration that unlocks things:** hand-designed areas, companion abilities that open paths, puzzles, shortcuts. *Phase 5.*
4. **Something unlocked at every level,** with a visible "next unlock" preview. *Phases 1 and 3.*
5. **Coin and gem spending tied to goals** (land, buildings, upgrades), not just decor. *Phase 3.*
6. **A playable world:** the farm and villagers in the world, short daily routines. *Phases 2 and 4.*
7. **Real-world calendar events and asynchronous social play** (visit friends, gifts, community goals). *Phase 6.*
8. **Onboarding cut from 9 text screens to 3 hands-on steps,** with text that appears just in time. *Phase 1.*

---
## Part 5: Readiness for expansion
| Capability | Ready? | Notes |
|---|---|---|
| Walkable interactive environments | Partly | SVG walk mode exists; no collision, paths or entities |
| Player avatar and movement | Partly | Moves between points; 2-frame bob; no directions |
| Isometric or 2.5D rendering | No | Needs a canvas engine with depth sorting |
| Farming and gathering | Yes (on the board) | Must move into the world |
| Building placement and upgrades | No | Needs a grid, placement UI and save schema |
| Production chains | No | Needs timers that keep going while the app is closed, and queues |
| NPC schedules and relationships | Relationships yes, schedules no | Needs world entities and time-of-day |
| Magical companions | Yes, as data; no abilities in the world | |
| Exploration and puzzles | No | Whisperwood is a random grid |
| Multiple districts | Partly | 4 scenes exist as painted backdrops |
| Quests and achievements | Yes | Data-driven; extendable |
| Persistent world progression | Partly | `localStorage` only; the schema needs formalizing |
| Future multiplayer | No | Needs a backend and cloud saves |

**Verdict:** keep the game logic and UI; **move the world layer to Phaser 4** (see RECOMMENDED_TECH_STACK.md).

---
## Part 6: Assets
See ASSET_INVENTORY.md. Real files: 5 paintings and 3 icons. Everything else is drawn in code, with no sprite sheets and no audio files. The biggest missing art: the player, villagers and companions in the painted style, transparent props and buildings, and a farm tileset.

## Part 7: Roadmap
See DEVELOPMENT_ROADMAP.md, which has 6 phases, each with features, dependencies, files, modules, risks, testing and complexity.

## Open questions before Phase 1
1. **Sakura Springs:** which visual elements should Sprout Hollow keep from it? I haven't audited that project; it isn't in this repository. Please share its repository, or say which elements you mean (the animal sprite style? the UI frame? the colour palette?).
2. **Camera style:** Luma-style 2.5D top-down (recommended for the painted art), or Township-style isometric?
3. **Art production:** keep generating paintings in Figma (credits), commission an illustrator for characters and sprites, or both?
4. **Time model:** in-game days tied to real time, or a fixed length per day (for example 24 minutes)?
5. **Build step:** is adding Vite and TypeScript acceptable, or should we stay with no build step?

_No game code was changed during this audit._

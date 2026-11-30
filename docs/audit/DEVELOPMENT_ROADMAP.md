# Sprout Hollow: Development Roadmap

Each phase ships on its own, keeps existing saves working, and is tested on phone and desktop before the next phase starts.
Complexity: **S** is about 1–2 working sessions, **M** about 3–5, **L** about 6–10, **XL** more than 10.

---
## Phase 1: Stabilize the existing game (complexity M)
**Goal:** a safe base to build on, with no new gameplay.

**Features and fixes**
- Commit the Playwright test suite, plus a GitHub Action that must pass before Pages deploys.
- Split `js/features.js` into ES modules (data, systems, views, world) without changing behavior.
- A documented save schema, a renamed save key with migration, a checksum, and throttled saves (about every 5 seconds and on the page being hidden).
- One time model. Proposal: real-world days drive daily content, and in-game time follows real time (a day lasts while you play, or a 24-minute day). Seasons run by real week.
- Fix misleading perks: Fluffkin's sales perk, and one shared perk system.
- Store fonts and the QR library locally, and generate the service worker's cache list automatically.
- Remove leftover pixel and mascot code.

**Dependencies:** none. **Files:** everything in `js/`, `css/style.css`, `sw.js`, `index.html`.
**New modules:** `src/state/*`, `src/systems/*`, `tests/*`.
**Risks:** regressions while splitting the code. The tests are the mitigation.
**Testing:** the current suites (smoke, painted scenes, scroll, v4) at four viewport sizes; old v2 and v3 saves load unchanged.

---
## Phase 2: Interactive world foundation (complexity L)
**Goal:** the world becomes the game, not a backdrop.

**Features**
- Phaser 4 canvas replaces the SVG stage. The DOM panels stay as an overlay.
- The village district as a tilemap, with the painting as background art, plus a collision layer and walkable paths.
- Player avatar with 4-direction walking, tap or click to move with pathfinding, and a virtual joystick or WASD.
- Companions follow and play idle animations; depth sorting for 2.5D.
- Interaction prompts ("Tap to water", "Talk").

**Dependencies:** Phase 1 modules. **Files:** `index.html`, the new `src/world/*`, `css/style.css` (stage).
**New assets:** tileset, player sprite sheet, companion sprite sheets, transparent prop sprites (see ASSET_INVENTORY.md P1).
**Risks:** mobile performance, and art production time. Mitigate with a texture atlas and a 30 fps option.
**Testing:** frame rate on a mid-range Android phone and an iPhone; walking and collision tests; save loads place the player correctly.

---
## Phase 3: Farming, inventory and building (complexity L)
**Features**
- Farm plots in the world, tilled and planted where you stand; farm expansion by purchasing land.
- One unified inventory with stack limits and a bag upgrade.
- **Building placement**: a grid, move and rotate, upgrade levels.
  - Buildings: barn, coop, greenhouse, workshop, decor.
  - Fences, paths and flower beds placed freely.
- Fruit trees (multi-day growth) and composting.
- Crop balance: different XP and coin rates per crop; crops that sell best in certain seasons; recipes that need specific crops.

**Dependencies:** Phase 2 world and grid. **Files:** `src/systems/farming.js`, `economy.js`, new `building.js`, `inventory.js`, `src/ui/panels/*`.
**Risks:** economy balance. Model it in a spreadsheet first.
**Testing:** placement edge cases (overlap, outside the grid), migrating the 16-plot saves into the world, balance simulations.

---
## Phase 4: NPCs, production and quests (complexity XL)
**Features**
- Villagers who walk the village on daily schedules (shop hours, home, square).
- Branching dialogue, each villager's own questline, and **choices that matter** (who you help first, gift reactions).
- Production chains, Township-style: wheat to mill to flour to bakery to pie. Timed production with queues, and buildings that unlock new recipes.
- Village orders board with delivery deadlines that are generous and never punishing.
- Weekly challenges and community goals (a village project bar).

**Dependencies:** Phase 3 buildings and inventory. **Files:** new `npcs.js`, `production.js`, `dialogue/` data, `quests.js`.
**Risks:** amount of writing, and production timers feeling grindy. Keep the first chains short and generous.
**Testing:** schedules across save and reload, production timers while the app is closed, dialogue branches.

---
## Phase 5: Exploration and companions (complexity L)
**Features**
- Whisperwood, Crystal Creek and Moonpetal Meadow become walkable districts with hand-designed layouts, replacing the random 5×5 grid.
- Simple environmental puzzles (light the lanterns in order, redirect a stream, follow the butterfly), plus keys and shortcuts.
- Companions with field abilities: Lumi lights dark paths, Pippin digs up buried items, Mossbun calms bees, Emberkin melts frost. Their abilities **open places you couldn't reach before**.
- Better fishing (a tension minigame) and a bug-catching net.

**Dependencies:** Phases 2 and 4. **Risks:** level-design effort. **Testing:** puzzle solvability, companion gating, progress saving mid-puzzle.

---
## Phase 6: Village expansion and long-term progression (complexity XL)
**Features**
- Districts unlocked by restoring them: a harbour, a market town, mountain hot springs. Each brings new buildings, NPCs and crops.
- A village reputation level separate from the player level, with a real unlock every level.
- Seasonal festivals on real-world dates, with limited-time cosmetics.
- Optional cloud save and sign-in (Supabase or Cloudflare), syncing across devices.
- Asynchronous social features: visiting friends' farms, gifts, a seasonal leaderboard. Then the Market, using server-checked purchases (see `docs/MONETIZATION.md`).

**Dependencies:** all earlier phases, and a backend choice. **Risks:** live-ops workload and payment compliance.
**Testing:** sync conflicts, offline then online, purchase flow in the payment provider's test mode.

---
## How the phases depend on each other
1 → 2 → 3 → 4 → 5 → 6. Phases 4 and 5 can overlap once Phase 3's inventory is done.

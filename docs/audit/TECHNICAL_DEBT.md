# Sprout Hollow: Technical Debt

Ordered by risk to future development. References are `file:line` at commit `0b74769`.

## High
1. **`js/features.js` is one 109 KB file with 630 lines, many of them over 2,000 characters.** It holds data, state, views, event handlers, story, walking, fishing, meadow, social and onboarding all in one closure. Finding anything is hard, and any edit risks unrelated systems. I added it in layers through Python string patches, so the structure is accidental.
2. **No automated tests in the repository.** I checked every release with headless-Chrome scripts that live only in my temporary workspace. Nothing is committed, so the next developer, or a later session of mine, starts with no safety net.
3. **The UI is fully rebuilt once a second.** The tick calls `render()`, which reassigns `innerHTML` for the board and tools. It's cheap (under 1 ms), but it resets focus and hover, makes animations restart, and forced workarounds: caching `ext._h`, `side._h` and scroll restoring.
4. **Two clocks.** In-game days are 120 seconds each (`core.js:220`), while daily rewards, mail, the egg and the meadow follow the real date. Pacing is hard to balance, and seasons and festivals pass in minutes.
5. **Shared global state with no schema.** `S` and `S.x` are mutated from about 60 places. The save version is 3 but the key is still `sprout-hollow-v2`. Migrations are scattered across `migrate()` and some handlers.

## Medium
6. **One big click dispatcher.** `features.js:379` has one `if/else` chain with about 60 actions, keyed on `data-x`, and core.js has its own dispatcher keyed on other `data-*` attributes. Adding an action means editing a giant function.
7. **CSS added in layers.** `style.css` has nine appended sections that override each other ("App shell", "Stage layout", "Real-size layout", "v4"…), plus many media queries for the same selectors. Fixes now depend on the order of rules.
8. **The painted scenes and hotspots are coupled by hand-typed coordinates** (`HOT` at `features.js:478`, `GLOW` at `scenes.js:124`). Replacing a painting means re-measuring every hotspot.
9. **Saving every second.** `save()` runs on every tick, a synchronous `localStorage` write. With two tabs open, the most recent write wins.
10. **The service worker cache list is maintained by hand** (`sw.js:2`). Forgetting to bump the cache name, or to add a new file, ships stale code or assets.
11. **Perks that don't do what they say.** Fluffkin's "Sales pay a little more" is never applied. Crop prices use `S.friends`, the Whisperwood friend-tile count (`core.js:152`). The other perks are scattered across `growMul`, `pickMat`, `rollFish` and the flower-sale handler, with no shared perk system.
12. **Abandoned code.** `js/pixel.js` has been deleted, but CSS rules for `.pixelated`, `.ni` image rendering, and `cr0`–`cr2` critter ids from the original mascots remain. In `core.js`, `CRIT` still defines the original SVG mascots, which are replaced at runtime.

## Low
13. **Network dependencies with no local copy:** Google Fonts and qrcodejs.
14. **Accessibility gaps:**
    - The walk mode and fishing timing have no alternative for screen readers.
    - Toasts use `role=status`, but modals don't trap focus.
    - Colour is the only signal for some states, such as locked versus available buttons.
15. **Gift codes are only checked on the device.** That's acceptable for free items, but must never be used for anything paid.
16. **Browser-specific CSS:** `light-dark()` and `color-mix()` need Safari 17.5+ and Chrome 123+. Older iPhones will show fallback colours.

## Suggested debt fixes before expansion (part of Phase 1)
- Split `features.js` into modules by domain: `data/`, `systems/`, `views/`, `world/`. Use native ES modules, so there's still no build step.
- Commit the browser test suite (Playwright) and add a GitHub Action that runs it before Pages deploys.
- Replace the once-a-second full render with small updates driven by changes to the state.
- Pick one time model: real-time daily anchors plus play sessions, or longer in-game days.
- Write down the save schema; rename the key with a migration and a checksum.

# Sprout Hollow: Recommended Tech Stack

## The question
Should Sprout Hollow keep its vanilla DOM/SVG architecture, extend it, or move to a game engine? The goal is a Township- and Luma Island-style cozy life sim, with:
- walkable districts
- building placement and upgrades
- production chains
- NPC schedules
- companions and exploration

## What the current architecture is good and bad at
| Need | DOM + SVG today | Verdict |
|---|---|---|
| Menus, panels, journals, dialogs, shops | Excellent: accessible, crisp text, cheap | **Keep** |
| A static board (16 plots, 25 map tiles) | Fine | Fine |
| A walkable world with 1 player and 2 companions | Works through SVG transforms and a `viewBox` camera | At its limit |
| Dozens to hundreds of sprites: NPCs walking, animals, crops in the world, buildings | Each one is a DOM node, with no batching and no depth sorting | **Not suitable** |
| Tilemaps, isometric or 2.5D depth sorting, collision, pathfinding | Would all have to be written from scratch | **Not suitable** |
| Sprite-sheet animation, particles, cameras, input on a canvas | Partly hand-built | An engine does this out of the box |

## The candidates
| | **Phaser 4** | **Three.js** | **PixiJS 8** | **Godot 4 (web export)** | **Excalibur** |
|---|---|---|---|---|---|
| Type | Full 2D game framework | 3D rendering library | 2D renderer only | Full engine plus editor | 2D TypeScript engine |
| Fit for a 2D or 2.5D cozy sim | **Excellent**: scenes, tilemaps (including isometric, via Tiled), cameras, input, tweens, physics, sprite sheets, audio | Overkill; you'd build all the 2D game systems yourself | Good renderer, but you'd add scenes, input, tilemaps and audio yourself | Excellent tools, but heavier web builds (tens of MB, slower first load) and a rewrite in GDScript | Decent, but a smaller community |
| Size | About 345 KB gzipped for the full build | About 150 KB plus everything you add | About 100–200 KB plus extras | 10–40 MB WebAssembly | About 200 KB |
| GitHub Pages and PWA | Yes, static files | Yes | Yes | Possible, but needs special headers for threads, which GitHub Pages can't set | Yes |
| Mobile web performance | Good: Phaser 4's new WebGL renderer focuses on mobile | Good, but 3D costs more battery | Very good | Fair, with larger memory use | Good |
| Learning curve | Moderate, with a huge example library | Steep for game logic | Moderate | Moderate, but it's a new tool and language | Moderate |
| Reuse of current code | High: the game logic and data stay plain JavaScript; the DOM panels can stay as an overlay | Medium | High | **Low** (full rewrite) | Medium |

Phaser 4.0 was released as stable in April 2026, with 4.x releases since. It rebuilt the WebGL renderer while keeping the Phaser 3 API.

## Recommendation: extend, don't rewrite. Move the world to Phaser 4 and keep the game logic and UI.
1. **Keep the DOM/CSS layer** for everything that isn't the world: header, tabs, side panels, journal, dialogs, shops, the market. It's accessible, it's already done, and it works well.
2. **Pull the game logic out into plain ES modules.** That covers state, economy, crops, quests, NPCs, companions and saves. They mustn't touch the DOM, so both the panels and Phaser can read them. This is most of Phase 1.
3. **Replace the painted SVG stage with one Phaser 4 canvas** in the same spot (`.main>section`). Phaser draws:
   - the districts as tilemaps (I'd recommend the Tiled editor, which is free)
   - the painted art as background layers, with transparent sprites for buildings, crops, props, NPCs and companions
   - y-sorted 2.5D depth (for the Luma Island look), or a true isometric grid if you prefer Township's look
4. **Keep the service worker and GitHub Pages.** Load Phaser as a local file in `/vendor`, so the game still works offline.
5. **Optional: TypeScript.** Use Vite only if you're happy to add a build step. Plain JavaScript modules with JSDoc comments also work, and keep the "no build" simplicity.

**Why not Three.js?** The art direction is painted 2D. 3D adds cost without adding charm.
**Why not Godot?** Its web exports are large, and GitHub Pages can't set the headers Godot needs. It also means rewriting everything. It would be a better choice only for a native PC or console version later.
**Why not stay DOM-only?** NPC schedules, many sprites, building placement and districts would each need custom engine work that Phaser already provides and has tested.

## Multiplayer later
Nothing in the current stack blocks it. Real multiplayer (visiting friends live, trading, co-op events) needs a backend:
- **Supabase:** Postgres plus sign-in plus realtime channels.
- **Cloudflare Workers + Durable Objects:** a lighter-weight alternative.
- **Colyseus:** an authoritative game server, for real-time co-op.

Start with **asynchronous** features (visiting snapshots, gifts, leaderboards). They're cheap and fit cozy play. Moving saves to the cloud (Phase 6) is the prerequisite for all of it.

## Proposed folder structure after Phase 2
```
/index.html
/vendor/phaser.min.js
/src/
  state/      store.js, schema.js, migrate.js, save.js
  data/       crops.js, npcs.js, companions.js, recipes.js, quests.js, regions/
  systems/    farming.js, economy.js, production.js, quests.js, npcs.js, companions.js, time.js
  world/      boot.js, scenes/VillageScene.js, scenes/WhisperwoodScene.js, ...
  ui/         panels/, dialogs/, hud.js
  audio/      music.js, sfx.js
/assets/      art/, sprites/, tilemaps/, audio/
/tests/       Playwright browser tests
/docs/
```

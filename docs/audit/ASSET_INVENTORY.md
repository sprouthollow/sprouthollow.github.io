# Sprout Hollow: Asset Inventory

I verified each file by listing the repository at commit `0b74769`. I counted something as an asset only if the file exists, or if code actually draws it.

## 1. Image files in the repository
| File | Size | Dimensions | Used by | Notes |
|---|---|---|---|---|
| `art/village.webp` | 248 KB | 1600×686 | `scenes.js:123` (farm, village, share, home tabs) | Painted, generated in Figma |
| `art/forest.webp` | 271 KB | 1600×686 | Whisperwood, Quests | Painted |
| `art/creek.webp` | 282 KB | 1600×686 | Crystal Creek | Painted |
| `art/meadow.webp` | 228 KB | 1600×686 | Moonpetal Meadow | Painted |
| `art/home.webp` | 201 KB | 1600×686 | Cottage board (`features.js` `cottageView`) | Painted |
| `icon.svg` | 0.7 KB | vector | favicon, manifest | Code-drawn turnip |
| `icon-192.png` | 7 KB | 192×192 | manifest, apple-touch-icon | Rendered from icon.svg |
| `icon-512.png` | 19 KB | 512×512 | manifest (maskable) | Rendered from icon.svg |

The Figma originals are larger (1792×768 PNG) and still in the Figma file *AI Image Maker (free)*, outside this repository. Figma's download links expired 7 days after the images were created (around 2026-12-01). The originals stay in the Figma file itself.

## 2. Art drawn in code (no files)
| Category | Count | Location | Quality |
|---|---|---|---|
| Crops (4 growth stages each) | 7 crops | `core.js:89-106` | Simple flat SVG with faces |
| Whisperwood tile icons | 9 | `core.js:107` | Simple flat SVG |
| Board critters (follow your companions) | up to 3 | `features.js:pixelWorld` | Companion SVGs |
| Player farmer | 1 rig, 2-frame walk (leg bob) | `features.js:153` `farmerSVG` | Tiny chibi, about 36 px tall in scenes |
| NPC portraits | 5 | `features.js:154` `npcSVG` | Round faces only; no bodies, no expressions |
| Companions | 7 plus 3 skins | `scenes.js:139-148` | Round, blushing and shaded. The best-looking code-drawn art |
| Decor items | 20 | `features.js:163` `decorSVG` | Small icons (60×50 viewBox) |
| Materials | 8 | `features.js` `matIcon` | Tiny icons |
| Fish, flowers, butterflies | 6, 5, 5 | `features.js:294`, v4 section | Simple flat SVG |
| Secret-place and chapter cards | 8, 4 | `secretSVG`, `chapterArt` | Placeholder gradients with stars |
| Fallback SVG scenes | 4 | `scenes.js:16-120` | Used only if the paintings fail to load |
| Navigation icons | 8 | `css/style.css` (data-URI SVG) | 16×16 blocky icons left over from the pixel-art version; they don't match the painted style |
| Effects | confetti, sparks, coins, rings, fireflies | CSS and DOM | |

## 3. Audio
| Asset | Exists as a file? | Notes |
|---|---|---|
| Background music | No, generated in code | One waltz loop (`core.js:49-63`) |
| Sound effects (11) | No, generated in code | plant, water, harvest, gold, coin, step, bonk, fanfare, friend, tap, no |
| Ambient sound (birds, water, wind) | **Missing** | |
| A music track per region | **Missing** | |

## 4. Fonts
Fredoka, Nunito and Patrick Hand come from Google Fonts. They aren't stored locally, so they're missing offline and the game falls back to system fonts.

## 5. Missing assets, by priority
| Priority | Asset | Why |
|---|---|---|
| P1 | Painted or illustrated player character, with front, back and side views and 4–6 walk frames | The farmer is the weakest art next to the paintings |
| P1 | NPC full-body art plus 3–4 expression portraits each | Relationships need faces that show emotion |
| P1 | Companion art in the painted style (a sprite sheet with idle and happy frames) | Your signature feature; it should match the backgrounds |
| P1 | A farm-plot layer in the painted farm (soil tiles, crop sprites at each stage) | So farming happens in the world, not on a separate board |
| P2 | Buildings and placeables (barn, coop, greenhouse, workshop, fences, paths) as separate transparent sprites | Needed for building placement (Township-style) |
| P2 | Transparent props: lanterns (lit and unlit), mushrooms, crystals, hive | Hotspots currently draw icons over the painting |
| P2 | Nav and UI icon set in the painted or ink style | The current icons don't match |
| P2 | Region music (4) and ambient loops | Players get tired of a single loop |
| P3 | Season variants of each background (or paint-over overlays) | Seasons are currently a colour filter only |
| P3 | Store and marketing art: key art, logo, screenshots | Needed before selling |

## 6. Higher-resolution replacements
- The 5 backgrounds are 1600 px wide. That's fine for phones, and slightly soft on 1440p desktops when the camera zooms during walking. If detail matters on large screens, keep the 1792 px originals or redo them at 2048 px or wider.
- All code-drawn small art (crops, decor, fish, materials) looks fine on screen, but won't stretch to the bigger, more detailed world Township-style play needs.

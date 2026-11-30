# Sprout Hollow: Gameplay Feature Matrix

Status key: **Works** (fully functional) · **Partial** (works, but is shallow or has gaps) · **Decorative** (visual only, no game effect) · **Missing**.
References are `file:line` at commit `0b74769`.

## Farm (`core.js:3-11, 121-146`; `features.js:378`)
| Aspect | Status | Notes |
|---|---|---|
| Plant, water, harvest on 16 plots | Works | One tap each. The tool buttons (Plant, Water, Harvest) mostly don't matter, because tapping a plot does whatever makes sense |
| 5 crops plus 2 rare seeds, 4 growth stages | Works | Unlocks stop at level 4 (sunflower) |
| Watering doubles growth; rain waters automatically | Works | Watering lasts 30 ticks. Water all makes the Water button redundant |
| Golden crops (8%, or 25% on rainbow days), harvest combos | Works | Combo needs a harvest every 2.5 s; the bonus is small |
| Seasons and companions changing growth (`growMul`) | Works | Not shown in the UI, so players can't see the effect |
| Crop choice | **Partial** | Every crop earns the **same XP per minute (384 when all 16 plots are watered)** and nearly the same coins per minute (672–1152). There's no real decision |
| Farm expansion, fruit trees, composting, sprinklers you can place | Missing | The grid is fixed at 4×4 forever. The gem-shop sprinkler is a one-day effect, not an object |
| Crops in the painted world | Decorative | The painted farm shows no plots; plots exist only on the board |

## Whisperwood map (`core.js:23, 155-200`; `features.js:189-212`)
| Aspect | Status | Notes |
|---|---|---|
| 5×5 fog map with energy (10 per day, refilled by Rest) | Works | Rest ends the in-game day (2 minutes). Energy is effectively unlimited, so it adds no tension |
| Tile results: coins, gems, rare seeds, chests, friend, mole, materials, secret, companion | Works | Results are random with no clues, so finding things involves no skill |
| Grumpy Mole tap fight | Works | The only skill test: 12 taps in 6 seconds |
| 8 secret places with journal art | Works | Discovered at random; there's nothing to solve |
| Map changes every 5 in-game days (10 minutes) | Works | There's no permanent layout to learn and no shortcuts |
| Puzzles, keys, gated areas | Missing | |

## Crystal Creek fishing (`features.js:291-323`)
| Aspect | Status | Notes |
|---|---|---|
| Cast, wait 1.8–5 s, react within 1.5 s | Works | A single reaction timing; no fight or tension mechanic |
| 6 fish with season, weather and rarity rules | Works | |
| 3 crystals and 3 lilies a day | Works | |

## Moonpetal Meadow (`features.js:546-556`)
| Aspect | Status | Notes |
|---|---|---|
| 8 daily flower patches, 5 flower types | Works | Pick a flower by tapping it |
| Butterflies: up to 3 at a time, one new every 5 s, 5 types | Works | Tapping catches them every time; no challenge |
| Unlock (story chapter 2 or level 6) | Works | |

## Walking world (`features.js:476-530`)
| Aspect | Status | Notes |
|---|---|---|
| Tap to walk, companions following, a camera that pans, edge arrows | Works | Movement is cosmetic. Only the hotspots do anything |
| 22 hotspots across 4 scenes | Works | Each is one tap with a toast message or a modal, mostly once a day |
| Collision, paths, walking between scenes | **Partial** | The scene-change hotspots switch tabs instantly. Nothing blocks walking (only a y-limit) |
| NPCs present in the world | Missing | Villagers exist only as cards in the Village tab |

## Quests and story
| System | Status | Notes |
|---|---|---|
| 7 one-off quests (`core.js:13`) | Works | They never refresh |
| 3 daily quests from a pool of 7 types (`features.js:215`) | Works | They repeat the same verbs: harvest, explore, talk, pet, craft, order, fish |
| 4 NPC questlines (`features.js:83`) | Works | Linear checklists; no choices |
| Main story: 4 chapters (`features.js:450`) | Works | Text intros only. It ends after chapter 4 with "to be continued" |
| Village orders (3 a day) | Works | They always pay 1.6× the market price, and nothing else changes |
| Hidden quests, weekly challenges | Missing | |

## Characters and relationships (`features.js:22-33, 261-264, 439`)
| Aspect | Status | Notes |
|---|---|---|
| 5 NPCs with portraits, role, favorite gift and hearts (0–10) | Works | |
| Dialogue | **Partial** | 2 lines per friendship tier × 3 tiers, so 6 lines per NPC. They repeat within minutes |
| Gifts at heart milestones, promises, daily letters | Works | |
| NPC schedules, events, preferences that affect the world | Missing | |

## Companions (`features.js:34-42, 284-290, 470-475`)
| Aspect | Status | Notes |
|---|---|---|
| 7 companions with rarity, personality, favorite food and perk | Partial | 6 of 7 perks work: Pippin and Emberkin speed up growth (`growMul`); Mossbun, Mushling and Lumi add to the material pools (`pickMat`); Lumi also improves Lantern Fish odds; Bumble adds 5 coins to flower sales. **Fluffkin's "Sales pay a little more" is not implemented.** `price()` (`core.js:152`) uses `S.friends`, the count of Whisperwood friend tiles, instead |
| Pet and feed once a day, affection, 3 free skins, bond moments | Works | |
| Following you in walk mode, reactions, moods | Works | Moods are text only |
| Abilities you can use, companion quests, evolution | Missing | |

## Crafting, inventory and economy
| Aspect | Status | Notes |
|---|---|---|
| 12 recipes using 8 materials and crops (`features.js:61`) | Works | |
| Inventory | **Partial** | Split across the basket, rare seeds, materials, items, decor, fish bag and flowers, in different panels with no single bag view |
| Coin sinks | **Partial** | Seeds (5–50), furniture (50–120 each, 5 items) and nothing else. Your own save had **1,014 coins at level 4** with nothing to buy |
| Gems | Works | They come from chests, quests and secrets. 3 things to spend them on |
| Market (`features.js:118, 324`) | Decorative | Every item says "Coming soon". The entitlement client is a placeholder |

## Progression
| Aspect | Status | Notes |
|---|---|---|
| Levels: `1+floor(sqrt(xp/30))` | Works | Level 2 needs 30 XP, level 4 needs 270, level 6 needs 750, level 8 needs 1,470 |
| Rewards for levelling | **Partial** | Unlocks happen only at levels 2, 3 and 4 (crops) and 6 (meadow). Levels 5 and 7+ unlock nothing |
| 11 achievements, 4 collections with rewards | Works | |
| Seasons (7 days each = 14 minutes) and festivals (on day 4 of each season) | Works | Short cycles: a "season" passes in a quarter of an hour, so it doesn't feel special |

## Home and customization
| Aspect | Status | Notes |
|---|---|---|
| A painted cottage with 5 decoration spots, 20 decor items | Works | Each item has a fixed spot; you can't move it freely |
| Farmer name, farm name, hat, outfit, wall and floor styles | Works | The wall style only tints the painting |
| Exterior and farm decoration | Missing | |

## Music, sound and feedback
| Aspect | Status | Notes |
|---|---|---|
| Generated waltz plus 11 sound effects, toggles, suspended while paused or hidden | Works | One 48-step loop. The same tune plays everywhere and gets repetitive within minutes |
| Confetti, bursts, floating text, coin flights, level-up screen | Works | |

## Share and install (`core.js:147`; `features.js:573-592`)
| Aspect | Status | Notes |
|---|---|---|
| QR code, copy link, PWA install, offline play | Works | The QR code needs cdnjs the first time |
| Postcard image, visit link, gift codes | Works | Gift codes are checked only on the device, so the same code can be redeemed on several devices (harmless for free seeds) |

## Navigation, controls, onboarding
| Aspect | Status | Notes |
|---|---|---|
| 9 tabs with icons, side panels shown one at a time, no-scroll stage | Works | 9 top-level tabs plus 3 region buttons is a lot for a new player |
| Touch, mouse, keyboard (P to pause, Esc) | Works | No keyboard control for walking or the board grid beyond focusing elements |
| Welcome screen, 7-step tutorial, story start, Explore-tab hint | Works | The tutorial is text cards, not hands-on |
| Pause | Works | |

## Dependencies between systems
- **The story** depends on: materials (`mush`), the walking hotspots, creek counters, fish, the meadow, crafting (`lantern`), NPC hearts and the village-square hotspot.
- **Daily quests** depend on: `bumpDaily()` being called from harvest, explore, talk, pet, craft, order and fish.
- **Festivals** depend on the season-day maths (`seasonDay()`) and counter snapshots stored in `S.x.fest.base`.
- **Egg hatching** depends on the real clock (`Date.now()`).
- **Daily resets** depend on the device's local date (`today()`). Everything else depends on in-game days, which are 120 seconds each. The game therefore runs **two clocks at once**, which confuses its pacing.

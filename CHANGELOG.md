# Changelog

All notable changes to the unofficial Marrow port of Farmer's Delight are recorded here.

## 2027-01-01 v0.0.6

### Highlights

- Crops, mushroom colonies, organic compost and rich soil catch up on growth when their area loads again, if the server also runs the optional [Pulse Activity](https://github.com/FloorIsGround/marrow-pulse) mod. Without it nothing changes. Thanks @FloorIsGround. ([#25](https://github.com/MarrowMC/farmersdelight/pull/25))

**Full Changelog**: https://github.com/MarrowMC/farmersdelight/compare/v0.0.5...v0.0.6

## 2026-12-28 v0.0.5

Bug fix update for standalone vanilla Minecraft `26.4.1`. Built and verified against Marrow `v0.3.20` (`SDK_SCHEMA_HASH=0x8EB14795D22B66C3`, `sdk: "^0.3.9"`).

### Highlights

- Rice and Sandy Shrubs can be planted on grass again, and Mushroom Colonies on mud and moss. ([#16](https://github.com/MarrowMC/farmersdelight/pull/16))
- Pipes and hoppers of other mods can put food on Stoves and take it off. ([#19](https://github.com/MarrowMC/farmersdelight/pull/19))
- Meals you take out of a Cooking Pot count in your crafting statistics. ([#22](https://github.com/MarrowMC/farmersdelight/pull/22))
- Added a Rusyn translation. ([#22](https://github.com/MarrowMC/farmersdelight/pull/22))

**Full Changelog**: https://github.com/MarrowMC/farmersdelight/compare/v0.0.4...v0.0.5

## 2026-12-27 v0.0.4

Addon support and compatibility update for standalone vanilla Minecraft `26.4.1`. Built and verified against Marrow `v0.3.18` (`3462ed65`, `SDK_SCHEMA_HASH=0x9EF6883C411F7AA9`, `sdk: "^0.3.9"`).

### Highlights

- Blocks in the heat tags heat Cooking Pots and Skillets, including blocks that other mods or data packs add. ([#9](https://github.com/MarrowMC/farmersdelight/pull/9))
- Other mods can add Cooking Pot and Cutting Board recipes and their own knives with data files. ([#8](https://github.com/MarrowMC/farmersdelight/pull/8))
- Other mods can react when a player cuts something on a Cutting Board. ([#6](https://github.com/MarrowMC/farmersdelight/pull/6))

### Compatibility & Packaging

#### Bug fixes

- Bone meal works on crops of other mods again; `BEV_BONEMEAL_CHECK` is now vetoed only for `farmersdelight:` blocks. ([#11](https://github.com/MarrowMC/farmersdelight/pull/11))
- The mod links on Windows again by scanning matching addon recipes in a single pass instead of a count-only pass that triggered an unresolved `__udivti3` symbol ([anomalyco/blood#9582](https://github.com/anomalyco/blood/issues/9582)). ([#12](https://github.com/MarrowMC/farmersdelight/pull/12))
- Declared block state namespaces in `marrow.blood` so `marrow pack` succeeds on Marrow `v0.3.13+`. ([#7](https://github.com/MarrowMC/farmersdelight/pull/7))

Thanks to [@G9Pedro](https://github.com/G9Pedro) for all of the contributions in this release!

**Full Changelog**: https://github.com/MarrowMC/farmersdelight/compare/v0.0.3...v0.0.4

## 2026-12-26 v0.0.3

Mod Menu metadata and icon update for standalone vanilla Minecraft `26.4.1`. Built and verified against Marrow `v0.3.9` (`40b25370`, `SDK_SCHEMA_HASH=0x4300B5E946B6B30F`, `sdk: "^0.3.8"`).

### Highlights

- **Mod Menu Icon & Metadata**: Farmer's Delight now displays a crisp `64x64` Cooking Pot icon along with full `MCAT` catalog metadata (homepage, issues, upstream and port credits, Upstream/Modrinth/CurseForge links, and namespace) inside Mod Menu. ([#5](https://github.com/MarrowMC/farmersdelight/pull/5))

### Packaging & Compatibility

#### Improvements

- Added `assets/farmersdelight/icon.png` (`64x64` RGBA, 4x nearest-neighbor upscale of the MIT upstream `assets/farmersdelight/textures/item/cooking_pot.png`) and documented it in `THIRD_PARTY_NOTICES.md`. ([#5](https://github.com/MarrowMC/farmersdelight/pull/5))
- Added `icon`, `homepage`, `issues`, `contributors`, `links` (`Upstream`, `modmenu.modrinth`, `modmenu.curseforge`), `namespaces: ["farmersdelight"]`, and `has_config_screen: false` (no in-game config screen; configuration stays file-backed via `on_config_reload`) to `marrow.blood`, keeping `include_c_tags: true` and `sdk: "^0.3.8"`. ([#5](https://github.com/MarrowMC/farmersdelight/pull/5))
- Added `tests/e2e/05_modmenu_coload.json` to verify Mod Menu co-load rendering on live Minecraft `26.4.1`. ([#5](https://github.com/MarrowMC/farmersdelight/pull/5))

**Full Changelog**: https://github.com/MarrowMC/farmersdelight/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

Item-conservation and packaging update for standalone vanilla Minecraft `26.4.1`. Built and verified against Marrow `v0.3.9` (`40b25370`, `SDK_SCHEMA_HASH=0x4300B5E946B6B30F`, `sdk: "^0.3.8"`).

### Highlights

- **Exact Item Conservation in Containers**: You no longer lose items when closing a Cooking Pot, Cabinet, or Basket or moving stacks while holding an opaque (`META_ID_INVALID`) item or when a host inventory write is rejected. ([#2](https://github.com/MarrowMC/farmersdelight/pull/2))
- **Item Components Preserved Across World Reloads**: Enchanted, damaged, and renamed items stored in Cabinets, Baskets, Cooking Pots, Stoves, Skillets, Cutting Boards, or queued drops now keep their exact `MCP1` component data across world save and reload when the host rotates session `meta_id`s. ([#3](https://github.com/MarrowMC/farmersdelight/pull/3))
- **Automatic Common Tag Bundling**: `marrow.blood` now declares `include_c_tags: true`, so `marrow fuse` includes required `c:*` tags automatically without passing `--include-c-tags`. ([#3](https://github.com/MarrowMC/farmersdelight/pull/3))

### Kitchen, Crafting & Automation

#### Bug fixes

- Preserved non-empty inventory stacks carrying `META_ID_INVALID` (`0xFFFF_FFFF`) as occupied, locked slots instead of treating them as empty across container clicks, Cooking Pot recipe fill, Stove/Skillet/Cutting Board inserts, Basket suction, `PortBus` I/O, and custom crafting. ([#2](https://github.com/MarrowMC/farmersdelight/pull/2))
- Replaced unchecked player-inventory diff flushing with write-checked commits so rejected `WorldWrite.set_player_slot` calls abort single-slot clicks, keep unwritten counts on quick-moves and double-click gathers, restore or drop on mid-swap hotbar failures, and refund or drop carried stacks safely on screen close. ([#2](https://github.com/MarrowMC/farmersdelight/pull/2))
- Learned non-64 `max_stack` values from `WorldRead.player_item_details` for uncataloged unpatched (`meta_id == 0`) items (bounded at 4,096 entries). ([#2](https://github.com/MarrowMC/farmersdelight/pull/2))
- Persisted failed `WorldWrite.drop_item` calls per world in a checksummed `FDDP` v1 blob (coalesced up to 4,096 entries) so queued drops flush once on reload and never leak into a different world. ([#2](https://github.com/MarrowMC/farmersdelight/pull/2))
- Embedded canonical `MCP1` component patches in `FDSV` v2 and `FDDP` v2 saves (while still reading v1 saves), re-interned them under deterministic Blood-range `meta_id`s on `on_world_load`, remapped stored workstation slots, placed Skillet metadata, and queued drops, and deferred host writes/drops when `WorldWrite.component_intern` is temporarily rejected until retry succeeds. ([#3](https://github.com/MarrowMC/farmersdelight/pull/3))

### Packaging & Compatibility

#### Improvements

- Added `include_c_tags: true` to `marrow.blood` for the mod's `c:*` tag references and bumped `sdk` to `^0.3.8` for Marrow `v0.3.9` compatibility (`SDK_SCHEMA_HASH=0x4300B5E946B6B30F`). ([#3](https://github.com/MarrowMC/farmersdelight/pull/3))

**Full Changelog**: https://github.com/MarrowMC/farmersdelight/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

Initial unofficial, clean-room Blood port of Farmer's Delight `1.3.4` (`dd8b9b0bfe`, MIT) for standalone vanilla Minecraft `26.4.1`. Requires Marrow `v0.3.8+` (post-`v0.3.7` `main` `aa2a399d+`, `SDK_SCHEMA_HASH=0xB19BF5A8C4EF8AD2`).

### Highlights

- **Full Cozy Kitchen & 3D Items**: Cook up to 6 items at once on the Stove, slice 105 recipes on the Cutting Board, simmer 28 meals in the Cooking Pot with its Recipe Book, and sizzle food in a placed or handheld Skillet with a left-click mid-air flip. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- **Portable Cooking Pots & Custom Crafting**: Break a filled Cooking Pot to carry its servings with a blue fill bar and an embedded meal-icon tooltip, then serve bowls in any crafting grid or Crafter alongside water-bucket-keeping Wheat Dough and config-gated crop crates. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- **Farming, Feasts & 68 Canvas Signs**: Grow all 7 cultivated crops and 8 wild crops on Rich Soil and Organic Compost, share 4 pies and 6 multi-serving feasts, and place or edit all 68 standing, wall, and hanging Canvas Signs with native `26.4.1` textures and default white ink on dark dyes. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- **Nourishment, Comfort & AppleSkin Compatibility**: Gain Nourishment (eat even at full hunger, gilded hunger bar) and Comfort (frosted health bar) with pixel-aligned HUD overlays at `1280x720` and `3440x1440`, plus food-effect tooltips that stack cleanly with AppleSkin. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))

### Kitchen, Crafting & Automation

#### Improvements

- Added the Stove (6-slot cooking, smoke particles, shovel/water-bucket extinguish, flint-and-steel/fire-charge relight, tool wear, and `stove_burn` step-on damage). ([`bf6e181`](https://github.com/MarrowMC/farmersdelight/commit/bf6e181), [#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added the Cooking Pot with a native `kit_vanilla` 9-slice GUI, toggleable Recipe Book (4 tabs, search, cookable filter, atomic fill), `support=none|handle|tray` over campfires, `steam` particles, XP orbs, comparator output, and portable `MCP1` meal preservation with a `marrow:bar` serving bar and embedded `CookingPotTooltip`. ([`bf6e181`](https://github.com/MarrowMC/farmersdelight/commit/bf6e181), [#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added the Skillet as both a placed workstation (stacked 3D items, campfire tray support) and a handheld pan near heat sources (flat first-person cooking model, 3D ingredient, left-click flip, `+1.0` knockback, strong/weak hit sounds). ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added the Cutting Board with 105 recipes, Fortune bonus, flat / upright 3D block / carved-tool rendering, item particles, tool wear, `use_cutting_board` advancement, and Dispenser automation. ([`bf6e181`](https://github.com/MarrowMC/farmersdelight/commit/bf6e181), [#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added 11 Cabinets and 2 Baskets with 27-slot GUIs, comparator output, 6-face dynamic `.PortIo` hopper/dropper access (also wired on Cooking Pot, Cutting Board, and Skillet), and atomic directional Basket item suction. ([`bf6e181`](https://github.com/MarrowMC/farmersdelight/commit/bf6e181), [#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added `marrow:custom_crafting` recipes for `wheat_dough_from_water` (returns the full water bucket), `food_serving`, and the 3 config-gated vanilla crop crates (`carrot_crate`, `potato_crate`, `beetroot_crate`), plus 166 vanilla recipes and 304 compiled `MRC2` recipes. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))

### Farming, Building & World

#### Improvements

- Added `organic_compost`, `rich_soil`, and `rich_soil_farmland` with hoe-tilling, hydration, mushroom-to-colony conversion, and random-tick crop boosts. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added all 7 cultivated crops (including always-waterlogged `rice` with `rice_panicles` and climbing `tomatoes_on_rope` with right-click harvesting), 8 wild crops (including 2-block submerged `wild_rice` worldgen and 6 suspicious-stew effects), and 2 shearable mushroom colonies. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added 4 pies (including placeable vanilla `pumpkin_pie`, knife slicing, and direct eating) and 6 feasts with `servings` blockstates, per-state `MSH2` shapes, `sparkle` particles on Gleaming Salad, and comparator output. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added `safety_net` (zero fall damage and bounce), `straw_bale` and `rice_bale` (0.2x fall damage, flammability, and campfire signal smoke), `rope` (extend, sneak-reel, bell sound), `rope_fence`, `rope_fence_gate`, pairing `tatami`, and 2-block `full_tatami_mat`. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Converted all 68 Canvas Signs and Hanging Canvas Signs to Minecraft `26.4.1` `32x32` block textures and `24x26` / `16x16` editor GUI textures with `StandingAndWallBlockItem` / `HangingSignItem` placement and default white text on the 7 dark dye backgrounds. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added 5 village compost-pile structures (`pool_additions.json`), 5 village farm crop processor lists (`processor_additions.json`), and 8 `villager_trade` entries (4 Farmer, 4 Wandering Trader). ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))

### Items, Combat, Effects & UI

#### Improvements

- Registered 185 items with 80 foods and drinks (`Consumable`, `use_remainder`, `craft_remainder`), 38 compostables, 24 fuels, 4 villager foods, `milk_bottle` / `hot_cocoa` / `melon_juice` / `melon_popsicle` effects, `dog_food` and `horse_feed` pet feeding, and config-gated stackable vanilla soups (16) plus buffed Rabbit Stew (`14` nutrition, `21.0` saturation). ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added 5 repairable knives (`#farmersdelight:mineable/knife`, pumpkin carving, vanilla cake and candle-cake slicing), the `Backstabbing` I-III enchantment, throwable `rotten_tomato` projectiles (with dispenser support), and all 37 global loot modifiers (14 chest tables, 12 block, 11 entity). ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))
- Added `Nourishment` (`EFF_FLAG_ALLOW_ALWAYS_EAT`) and `Comfort` status effects with clean-room `9x9` pixel-aligned `HOOK_HUD_PHASE` overlays, `HOOK_ITEM_TOOLTIP` lines (food effects, pet foods, placeable hints, vanilla soups), 20 sound events (14 MIT `.ogg` files), 45 localizations, and all 23 upstream config options. ([#1](https://github.com/MarrowMC/farmersdelight/pull/1))

**Full Changelog**: https://github.com/MarrowMC/farmersdelight/commits/v0.0.1

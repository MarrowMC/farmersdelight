# Farmer's Delight Parity Manifest (`PARITY.md`)

- **Upstream:** `https://github.com/vectorwing/FarmersDelight` (`1.21` branch, `v1.3.4`, commit `dd8b9b0bfec916a2da88a6d64e3a37f4a02c3259`, MIT)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (`f2ab81b0`, `SDK_SCHEMA_HASH=0x04393F27529464E3`)
- **Port status:** `BLOCKED_ON_CORE` (no `v0.0.1` tag until every `blocked:*` row reaches `done`).
- **Note on upstream `26.1` branch:** Checked `22fe987639` (2026-05-03); it is an incomplete WIP with `(ERRORS)` commits at `1.3.0`. Pinned `1.21` `v1.3.4` (`2026-08-29`) is the latest complete, released upstream version.

## Summary Counts

| Surface | Upstream Count | Ported / Registered | Status |
|---|---:|---:|---|
| 1. Blocks | 132 (64 + 68 signs) | 132 in `MCNT` + `MSH2` + `MBSP` | Partial (`blocked:FD-GAP-01,02,09,10,16`) |
| 2. Items | 185 (184 tab + 1 hidden) | 185 in `MCNT` + `FdCatalog` | Partial (`blocked:FD-GAP-03,04,06,07,08,15`) |
| 3. Creative tabs | 1 | 1 (`farmersdelight:farmersdelight`, icon `stove`) | `done` |
| 4. Recipes (vanilla serializers) | 169 | 169 (`26.4.1` JSON) | `done` (3 crate conditions `blocked:FD-GAP-13`) |
| 4. Recipes (custom) | 135 (28 cook + 105 cut + 2 special) | 135 (`recipes_data.blood` + `MRC2` + `marrow_recipe/`) | 133 `done`, 2 special `blocked:FD-GAP-13` |
| 5. Tags (`fd` / `c` / `minecraft`) | 39 / 72 / 47 | 39 / 100 (+28 vanilla `c:*`) / 56 (`26.4.1`) | `done` (`damage_type`/`villager_trade` optional pending `FD-GAP-12`) |
| 5. Loot tables | 98 block + 14 chest | 132 block (+34 wall signs) + 14 chest | Partial (15 state-gated `blocked:FD-GAP-01`) |
| 5. Loot modifiers | 37 | 5 mod-block in `on_block_break` (4 pies + `sandy_shrub`) | 32 vanilla `blocked:FD-GAP-05` |
| 5. Advancements | 21 main + 197 recipe | 21 main + 169 recipe (+28 in `marrow_advancement/`) | Partial (`blocked:FD-GAP-01,04,08,12`) |
| 5. Enchantments | 1 (`backstabbing`) | 1 (`MCNT` + `26.4.1` JSON + `on_combat_damage`) | `blocked:FD-GAP-07` (damage writeback) |
| 5. Damage types | 1 (`stove_burn`) | 1 (`MCNT` + `26.4.1` JSON) | `blocked:FD-GAP-12` |
| 5. Worldgen features | 9 placed (10 configured) | 8 in `worldgen.blood` (`HOOK_CHUNK_GEN`) | `wild_rice` `blocked:FD-GAP-01,02` |
| 5. Village structures & farm rules | 5 `.nbt` + 5 processor lists | 5 `.nbt` copied | `blocked:FD-GAP-12` |
| 5. Villager & wanderer trades | 8 (4 farmer + 4 wanderer) | 8 (`26.4.1` `villager_trade/` JSON) | `blocked:FD-GAP-12` |
| 6. Entities | 1 (`rotten_tomato`) | 1 in `MCNT` | `blocked:FD-GAP-08` |
| 6. Status effects | 2 (`nourishment`, `comfort`) | 2 in `MCNT` + pure tick rules + HUD overlays | `blocked:FD-GAP-04` |
| 6. Fluids | 0 | 0 | `done` (N/A) |
| 6. Particles | 3 (`star`, `steam`, `sparkle`) | 3 in `MCNT` + JSON + 17 PNGs | `blocked:FD-GAP-11` |
| 7. GUIs, HUDs & tooltips | 3 container + 2 sign + 2 HUD + tooltips | 3 container + Recipe Book + 2 HUD | Sign edit `blocked:FD-GAP-09`, vanilla tooltips `blocked:FD-GAP-15` |
| 8. Keybinds | 0 custom (reuses `keyAttack` for skillet flip) | 0 | Skillet flip `blocked:FD-GAP-03` |
| 9. Commands | 0 | 0 | `done` (N/A) |
| 10. Config options | 23 (20 common + 3 client) | 23 in `config.blood` | `done` (runtime wiring of blocked features awaits gaps) |
| 11. Networking | 2 upstream + container sync | `FdC2s` (4) + `FdS2c` (2) | `done` (particles/flip await `FD-GAP-03,11`) |
| 12. Visuals & rendering | 132 bs, 182 bm, 187 im, 5 BER, 1 BEWLR | 132 bs, 182 bm, 186 im, 185 `items/*.json` | 3D item BER/BEWLR `blocked:FD-GAP-10`, signs `FD-GAP-09` |
| 13. Audio | 20 events, 14 `.ogg` | 20 `SoundDef` + `sounds.json` + 14 `.ogg` | SP `done`; dedicated-server `blocked:FD-GAP-16` |
| 14. Localization | 45 lang files (`en_us` 479 keys) | 45 lang files (`en_us` 480 keys, 0 em dashes) | `done` (`rice` item key prefix `blocked:FD-GAP-03`) |
| 15. Cross-mod interop | `PortBus`, `JEI`, hoppers, comparators, dispensers, pistons | `PortBus` + `MRC2` (304 recipes) | Comparator/piston `FD-GAP-02`, dispenser `FD-GAP-14` |
| 16. Security & conservation | Anti-dupe, `NetC2s`, `FDSV`, `MCP1` | Tested (11/11 `marrow test`) | Atomic `ItemEntity` take `FD-GAP-16` |

## 1. Blocks (132)

| Group | IDs (count) | Properties & Shape | Status | Notes |
|---|---|---|---|---|
| Stove | `stove` (1) | `facing`, `lit` (light 13), full cube | `blocked:FD-GAP-02,10,11,12,16` | 6-slot cooking, lit-on-place, shovel/water extinguish, flint/fire-charge relight, crackle sound, blocked-above eject `done`. Needs `stepOn` burn + `stove_burn` damage type, 3D food render, flame/smoke particles, tool wear. |
| Cooking Pot | `cooking_pot` (1) | `facing`, `support` (none/handle/tray), `waterlogged`, `2,0,2..14,10,14` | `blocked:FD-GAP-01,02,11` | 9-slot GUI, Recipe Book, heat + conductor check, 28 recipes, remainders, auto-serve, direct bowl serve, XP, `MCP1` portable meal on break/place, boil/soup sounds, `PortBus` `done`. Needs `MBSP` `support`, waterlogging, comparator, `steam`/`bubble_pop`, `lantern` sound. |
| Skillet | `skillet` (1) | `facing`, `support` (bool), `waterlogged`, `1,0,1..15,4,15` | `blocked:FD-GAP-01,02,10,11` | Stack cooking, Fire Aspect scaling (120/90/60t), waterlogged eject, add/sizzle sounds, `meta_id` preserved on break `done`. Needs `MBSP` `support`, waterlogging, 3D stacked item render, `steam` particles. |
| Cutting Board | `cutting_board` (1) | `facing`, `waterlogged`, `1,0,1..15,1,15` | `blocked:FD-GAP-02,10,11,14,16` | Place/carve/remove, all 105 recipes, Fortune bonus, per-recipe sound `done`. Needs 3D item/carved-tool render, item-crumb particles, dispenser hook, tool wear, waterlogging. |
| Baskets | `wooden_basket`, `bamboo_basket` (2) | 6-way `facing`, `enabled`, `waterlogged`, 6-facing hollow `MSH2` | `blocked:FD-GAP-01,02,16` | 27-slot GUI, redstone disable, directional `ItemEntity` suction, `PortBus` `done`. Needs `MBSP` `enabled`, waterlogging, comparator, atomic `take_item_entity`, wood/bamboo sound. |
| Cabinets | `oak`, `spruce`, `birch`, `jungle`, `acacia`, `dark_oak`, `mangrove`, `cherry`, `bamboo`, `crimson`, `warped` `_cabinet` (11) | `facing`, `open`, full cube | `blocked:FD-GAP-02` | 27-slot GUI, `open` blockstate sync, open/close sounds, `PortBus` `done`. Needs comparator output and wood/cherry/bamboo/nether `BlockSoundSet`. |
| Crop Crates & Bag | `carrot_crate`, `potato_crate`, `beetroot_crate`, `cabbage_crate`, `tomato_crate`, `onion_crate`, `rice_bag` (7) | full cube | `blocked:FD-GAP-02` | Registered, models, recipes, loot, tags `done`. Needs `BlockSoundSet` (wood/wool) & flammability. |
| Bales | `straw_bale` (`Pillar`), `rice_bale` (6-way `facing`) (2) | `axis` / `facing`, full cube | `blocked:FD-GAP-02,16` | Registered, oriented `done`. Needs `0.2x` `fallOn` damage, `CampfireBlock` signal smoke, grass sound, flammability. |
| Rope | `rope` (1) | `north,east,south,west,tied_to_bell,waterlogged`, no collision | `blocked:FD-GAP-01,02,16` | `#minecraft:climbable`, downward extension, sneak-empty-hand reeling (incl. `min_y` 1.3.3 fix) `done`. Needs `MBSP` connections, waterlogging, `BellBlock.attemptToRing`. |
| Safety Net | `safety_net` (1) | `waterlogged`, `0,7,0..16,9,16` | `blocked:FD-GAP-02` | Shape & bounce formula `done`. Needs `fallOn` 0-damage + `0.6`/`0.8` bounce & waterlogging. |
| Rope Fence & Gate | `rope_fence` (`Fence`), `rope_fence_gate` (`FenceGate`) (2) | vanilla fence/gate bases | `blocked:FD-GAP-02,16` | Registered with `BLOCK_BASE_FLAG_NO_DEFAULT_TAGS`. Needs `FenceBlock` isolation from vanilla fences & custom gate open/close sounds. |
| Rug & Tatami | `canvas_rug`, `tatami`, `full_tatami_mat`, `half_tatami_mat` (4) | `paired`, `part`, `1px`/`2px` shapes | `blocked:FD-GAP-01,02,16` | Registered + shapes `done`. Needs `MBSP` `paired`/`part` (2-block mat), `PushReaction.DESTROY`, `canSurvive`, `canvas_rug` hide break progress. |
| Canvas Signs | 17 colors x (`canvas_sign`, `canvas_wall_sign`, `hanging_canvas_sign`, `wall_hanging_canvas_sign`) (68) | standing/wall/hanging | `blocked:FD-GAP-09` | All 68 blocks, 34 items, 68 loot tables, 34 entity textures, 17 GUI textures registered. Needs sign `BlockBase`s + renderers + edit screens + dark-bg white text. |
| Compost & Rich Soil | `organic_compost`, `rich_soil`, `rich_soil_farmland` (3) | `composting 0..7`, `moisture 0..7`, `15px` farmland | `blocked:FD-GAP-01,02,11,16` | Hoe-tilling `rich_soil` -> `rich_soil_farmland`, `26.4.1` `supports_crops`/`grows_crops`/`cannot_replace_below_tree_trunk` tags, pure tick math `done`. Needs `MBSP`, `randomTick`, `apply_bonemeal`, comparator, `SecondaryPoiSensor`, boost particles. |
| Mushroom Colonies | `brown_mushroom_colony` (light 1), `red_mushroom_colony` (2) | `age 0..3`, no collision | `blocked:FD-GAP-01,02` | Needs `MBSP` `age`, `randomTick`, `BonemealableBlock`, shears harvest. |
| Pies | `apple_pie`, `sweet_berry_cheesecake`, `chocolate_pie`, `pumpkin_pie` (4) | `facing`, `bites 0..3`, `2,0,2..14,4,14` | `blocked:FD-GAP-01,02,04,06` | Knife slicing + knife-break `PastrySlicingModifier` `done`. Needs `MBSP` `bites` + rotated shapes, `FoodData` write for bare-hand eating, `getCloneItemStack` & vanilla `pumpkin_pie` placement, comparator. |
| Feasts | `roast_chicken_block`, `stuffed_pumpkin_block`, `honey_glazed_ham_block`, `shepherds_pie_block`, `gleaming_salad_block`, `rice_roll_medley_block` (6) | `facing`, `servings 0..4` (`0..8` medley), tray `MSH2` | `blocked:FD-GAP-01,02,11` | Serving with bowl (or hand for medley), leftover clear, anti-dupe partial-break `done`. Needs `MBSP` `servings` + per-serving shapes, `gleaming_salad` light `servings*3` + `sparkle`, `PushReaction.DESTROY`, comparator. |
| Wild Crops | `sandy_shrub`, `wild_{cabbages,onions,tomatoes,carrots,potatoes,beetroots,rice}` (8) | `half` + `waterlogged` on `wild_rice`, no collision | `blocked:FD-GAP-01,02` | Registered, cutout models, worldgen (7/8), `sandy_shrub` knife straw drop `done`. Needs `OffsetType.XZ`, `canSurvive`, `wild_rice` `half` + waterlogging. |
| Cultivated Crops | `cabbages`, `onions`, `budding_tomatoes`, `tomatoes`, `tomatoes_on_rope`, `rice`, `rice_panicles` (7) | `age 0..7`/`0..3`, `ropelogged`, `supporting`, `waterlogged` | `blocked:FD-GAP-01,02` | Seed planting on farmland, rope permanence on break `done`. Needs `MBSP`, `randomTick`, `BonemealableBlock`, `rice` waterlogging, `canSurvive`, `getCloneItemStack`. |

## 2. Items (185)

| Group | Count | Status | Notes |
|---|---:|---|---|
| Block items (non-sign, incl. `cooking_pot`, `skillet`, `rope`, `rice`, `wild_rice`, 3 pies, 6 feasts) | 57 | `blocked:FD-GAP-03,10,15` | All registered with exact stack sizes; `skillet` has 250 dur / 8.0 dmg / -3.1 spd / 14 ench. Needs handheld skillet cooking/flip/render, `cooking_pot` serving bar + tooltip, `rice` item desc prefix & water placement, `wild_rice` `DoubleHighBlockItem`, `Placeable` tooltips, fuels/compostables. |
| Canvas sign & hanging sign items | 34 | `blocked:FD-GAP-09` | Stack 16, flat item models `done`. Needs `StandingAndWallBlockItem` / `HangingSignItem`. |
| Knives (`flint`, `iron`, `diamond`, `netherite`, `golden`) | 5 | `blocked:FD-GAP-03,05,06,07,16` | Exact durability, damage, speed, enchantability, `netherite` fireproof, pumpkin carving, cutting board, pie slicing `done`. Needs `#farmersdelight:mineable/knife` tool tag, `Repairable`, `-0.1` knockback, `Backstabbing` writeback, vanilla cake slicing, scavenging/straw loot modifiers, tool wear. |
| Materials & seeds (`straw`, `canvas`, `tree_bark`, `rice_panicle`, `cabbage_seeds`, `tomato_seeds`) | 6 | `blocked:FD-GAP-03` | Planting `cabbage_seeds`/`tomato_seeds` `done`. Needs `Compostable`, `CookingFuel`, `id_hash`-linked `ItemNameBlockItem` for `placed_block` advancements & villager planting. |
| Throwable (`rotten_tomato`) | 1 | `blocked:FD-GAP-03,08` | Stack 16 registered. Needs `ThrowableItemProjectile` + `ThrownItemRenderer` + `DispenseBehavior` + `Compostable`. |
| Foods, drinks, sweets, meals & `dog_food` | 80 | `blocked:FD-GAP-03,04,06,15` | All 80 registered with exact nutrition, saturation modifier, and max stack (and full `FoodSpec` in `ids.blood`). Needs `Consumable` (eat duration, drink anim, `alwaysEdible`, effects), `UseRemainder`/`craftRemainder`, `finishUsingItem` (`milk_bottle`, `hot_cocoa`, `melon_juice`, `melon_popsicle`), `dog_food` wolf feeding, `Compostable`, `VillagerFood`, vanilla tooltips. |
| `horse_feed` | 1 | `blocked:FD-GAP-06,11,15` | Stack 16 registered. Needs vanilla-entity `interactOn` (full heal + Speed II + Jump Boost 5m), `star` particles, tooltip. |
| Hidden debug item (`debug_pumpkin_pie`) | 1 | `blocked:FD-GAP-03,15` | Registered with `CREATIVE_TAB_HIDDEN` and `en_us` key. Needs `id_hash`-linked `BlockItem` + tooltip. |
| **Total** (`57 + 34 + 5 + 6 + 1 + 80 + 1 + 1`) | **185** | | Exact `TBL_ITEM` count = `185` (`184` in tab + `1` hidden). |

## 3. Recipes, Data, Config, Audio, and Interop

- **Vanilla-serializer recipes (169):** `54` `crafting_shaped`, `86` `crafting_shapeless`, `10` `smelting`, `9` `smoking`, `7` `campfire_cooking`, `2` `blasting`, `1` `smithing_transform`. All migrated to `26.4.1` string/array ingredients with `cookingtime`.
- **Custom recipes (135):** `28` `farmersdelight:cooking` (including `neoforge:compound` and `neoforge:difference` expansions + exact 6x6 bipartite matcher), `105` `farmersdelight:cutting` (`72` `cutting/` + `33` `salvaging/`, all 6 tool kinds, Fortune-scaled `ChanceOut`), `1` `farmersdelight:dough` (`blocked:FD-GAP-13`), `1` `farmersdelight:food_serving` (`blocked:FD-GAP-13`).
- **Campfire cooking (16):** `9` vanilla `26.4.1` + `7` Farmer's Delight compiled into `FdRecipeBook.campfire` for Stove and Skillet.
- **Compostables (38) & Fuels (24):** All exact values stored in `FdCatalog` (excluding `crimson_cabinet` and `warped_cabinet` from fuels); awaiting `FD-GAP-03` `MITX` binding to `DataComponents.{COMPOSTABLE,COOKING_FUEL}`.
- **Villager trades (8):** Farmer L1 (`onion` 26, `tomato` 26 -> 1 emerald, 16 uses, 2 XP), Farmer L2 (`cabbage` 16, `rice` 20 -> 1 emerald, 16 uses, 5 XP), Wandering Trader common (`cabbage_seeds`, `tomato_seeds`, `rice`, `onion` for 1 emerald; note upstream `VillagerEvents.java` passed `maxTrades=1, xp=12` while our `26.4.1` JSON uses `max_uses=12, xp=1` matching vanilla wandering trader convention). Awaiting `FD-GAP-12`.
- **Config (23):** All 20 common + 3 client options from `Configuration.java` in `config.blood` with exact defaults and `[0.0, 1.0]` clamping.
- **Audio (20 events, 14 `.ogg`):** All 20 registered in `TBL_SOUND` and `assets/farmersdelight/sounds.json`; all 14 MIT `.ogg` files included and audited in `THIRD_PARTY_NOTICES.md`.
- **Excluded third-party integrations:** CraftTweaker, EMI, Create, Create Addition, Origins, Sable, Serene Seasons, Tinkers' Construct (not present on standalone Marrow).

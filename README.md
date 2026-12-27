# Farmer's Delight (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Farmer's Delight](https://github.com/vectorwing/FarmersDelight) (`v1.3.4`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

![Farmer's Delight kitchen showcase on standalone Minecraft 26.4.1](./docs/cover.webp)

> Not made by, endorsed by, or affiliated with vectorwing or the upstream Farmer's Delight contributors. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.

## Status

**`v0.0.4` (pre-release).** Targets standalone vanilla Minecraft `26.4.1` on Marrow `v0.3.9+` (`40b25370+`, `SDK_SCHEMA_HASH=0x4300B5E946B6B30F`, `sdk: "^0.3.9"`). See `PARITY.md` for the full feature manifest and live verification receipts.

## Features

- **Content (`MCNT` + `MSH2` + `MBSP` + `MBLB` + `MBLX` + `MITX` + `MENB` + `MRC2`):** 132 blocks (64 + 68 canvas signs), 185 items (184 in the `Farmer's Delight` creative tab with `stove` icon, 1 hidden `debug_pumpkin_pie`), 20 sound events (14 MIT `.ogg` files), 2 status effects (`nourishment`, `comfort`), 3 particles (`steam`, `star`, `sparkle`), 1 thrown-item entity (`rotten_tomato`), 1 enchantment (`backstabbing`), 1 damage type (`stove_burn`), 45 localizations, and 304 compiled `MRC2` recipes.
- **Kitchen & 3D rendering:**
  - **Stove:** 6-slot campfire cooking with in-world 3D items, smoke particles, shovel/water-bucket extinguish, flint-and-steel/fire-charge relight, tool wear, and `stove_burn` step-on damage.
  - **Cooking Pot:** Native 9-slice GUI with toggleable Recipe Book (4 tabs, search, cookable filter, atomic fill), `support=none|handle|tray`, `steam` particles, XP orbs, comparator output, dynamic sided `.PortIo` hopper access, and portable meal preservation via `MCP1` (`marrow:bar` blue serving bar + embedded `CookingPotTooltip` with 16x16 meal icon).
  - **Skillet:** Placed cooking with stacked 3D items, campfire tray support, and `.PortIo`, plus handheld cooking near heat sources with first-person flat pan model, 3D ingredient, and left-click mid-air flip. Melee weapon with `+1.0` knockback and strong/weak hit sounds.
  - **Cutting Board:** 105 cutting recipes with Fortune bonus, flat / upright 3D block / carved-tool rendering, item particles, tool wear, `use_cutting_board` advancement, `.PortIo`, and Dispenser automation.
  - **Cabinets (11) & Baskets (2):** 27-slot GUIs, open/close blockstate, comparator output, 6-face `.PortIo` hopper access, and atomic directional Basket item suction (redstone-toggleable `enabled`).
- **Farming, soils, feasts & building:**
  - `organic_compost` -> `rich_soil` -> `rich_soil_farmland` (hoe-tilling, hydration, mushroom-to-colony conversion, random-tick crop boost), all 7 cultivated crops (including waterlogged `rice` + `rice_panicles` and climbing `tomatoes_on_rope`), 8 wild crops (including 2-block submerged `wild_rice` worldgen and 6 suspicious-stew effects), and 2 shearable mushroom colonies.
  - 4 pies (including placeable vanilla `pumpkin_pie`, knife slicing, and direct eating) and 6 feasts with `servings` blockstates, per-state `MSH2` shapes, and comparator output.
  - `safety_net` (0 fall damage + bounce), `straw_bale` and `rice_bale` (0.2x fall damage, flammability, campfire signal smoke), `rope` (extend, sneak-reel, bell sound), `rope_fence` / `rope_fence_gate`, `tatami` pairing, and 2-block `full_tatami_mat`.
  - 68 canvas signs and hanging canvas signs (standing, wall, ceiling hanging, and wall hanging) with Minecraft `26.4.1` `32x32` block textures, `24x26` / `16x16` sign-editor GUI textures, and default white text on the 7 dark dye backgrounds.
- **Items, crafting, combat, loot & world:**
  - 80 foods/drinks with `Consumable`, `use_remainder`/`craft_remainder`, 38 compostables, 24 fuels, 4 villager foods, `milk_bottle` / `hot_cocoa` / `melon_juice` / `melon_popsicle` effects, `dog_food` and `horse_feed` pet feeding, and config-gated stackable vanilla soups (16) + buffed Rabbit Stew (`14` nutrition, `21.0` saturation).
  - Custom crafting (`marrow:custom_crafting`): `wheat_dough_from_water` (keeps full water bucket), `food_serving` (serves from a filled Cooking Pot), and 3 config-gated vanilla crop crates.
  - 5 knives (`#farmersdelight:mineable/knife`, repairable, pumpkin carving, vanilla cake/candle-cake slicing, `Backstabbing` I-III), throwable `rotten_tomato`, and all 37 global loot modifiers (14 chest tables, 12 block, 11 entity).
  - Pixel-aligned `Nourishment` (gilded hunger bar, allows eating when full) and `Comfort` (frosted health bar) `HOOK_HUD_PHASE` overlays, plus `HOOK_ITEM_TOOLTIP` lines (verified co-loaded with AppleSkin).
  - 5 village compost-pile structures (`pool_additions.json`), 5 village farm crop processor lists (`processor_additions.json`), 8 `villager_trade` entries, and all 23 upstream config options.

## For other mods

Farmer's Delight emits `farmersdelight:cut` with `Core.service_emit` when a player cuts something on a cutting board. Set `has_services: true`, call `Core.service_subscribe(marrow.service_hash("farmersdelight:cut"), true)` in `on_init`, and read the payload in `on_service_call`. It is 28 bytes, little-endian: dimension, x, y, z (`i32`), player (`u32`), and the hash of the item that was cut (`u64`).

## Recipes and knives from other mods

Another mod needs only data files. Items in `#c:tools/knife` or `#farmersdelight:tools/knives` work as knives. Recipes in `data/<ns>/marrow_recipe/` (or `recipe/`) are added when the world loads. Item tags are read again on `/reload`. Client and server need the same mods.

A Cooking Pot recipe takes 1 to 6 ingredients and one result. Leave out `container` if the food needs none:

```json
{
  "type": "farmersdelight:cooking",
  "ingredients": ["#c:drinks/milk", "#c:crops/carrot"],
  "container": { "id": "minecraft:bowl" },
  "cookingtime": 400,
  "experience": 1.0,
  "recipe_book_tab": "meals",
  "result": { "id": "mymod:carrot_soup", "count": 1 }
}
```

A Cutting Board recipe takes one ingredient, a tool and 1 to 4 results:

```json
{
  "type": "farmersdelight:cutting",
  "ingredients": ["#c:foods/bread"],
  "tool": "#c:tools/knife",
  "result": [
    { "item": { "id": "mymod:bread_slice", "count": 4 } },
    { "item": { "id": "mymod:crumbs" }, "chance": 0.5 }
  ]
}
```

A recipe that cannot be used is skipped with a warning in the log.

## Heat from other mods

The Cooking Pot and the Skillet also follow these block tags, so another mod or a data pack can add its own stove:

- `#farmersdelight:heat_sources` gives heat. A block with a `lit` property does so only while it is lit.
- `#farmersdelight:heat_conductors` passes on heat from the block below it.
- `#farmersdelight:tray_heat_sources` puts a tray under the pot or skillet. Add the block to `heat_sources` as well.

## Development

```powershell
marrow check . --strict-wiring
marrow test .
marrow fuse --compile . -o farmersdelight.clot --mc 26.4.1 --release
```

## License & Attribution

- Original Farmer's Delight assets and design: Copyright (c) vectorwing, MIT License (`LICENSE-UPSTREAM`).
- Clean-room Blood port for Marrow: MIT License (`LICENSE`).
- Vanilla-derived GUI PNGs were excluded and rebuilt with native `kit_vanilla` 9-slice bevels and clean-room pixel icons. See `THIRD_PARTY_NOTICES.md`.

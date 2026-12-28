# Third-Party Notices: farmersdelight

This repository is an **unofficial, clean-room Marrow port** of **Farmer's Delight**
(`vectorwing/FarmersDelight`). It is not made by, endorsed by, or affiliated with
vectorwing or the upstream Farmer's Delight contributors.

All `.blood` source code in this repository is original clean-room code authored
for Marrow under the MIT License (`LICENSE`). The verbatim upstream MIT License
is preserved in `LICENSE-UPSTREAM`.

## Upstream Pinned Reference

- **Repository:** `https://github.com/vectorwing/FarmersDelight`
- **Branch:** `1.21` (latest complete release branch; upstream `26.1` was an incomplete WIP with compile errors as of 2026-05-03)
- **Version:** `1.3.4` (Minecraft `1.21.1`, `mod_id = farmersdelight`)
- **Commit SHA:** `dd8b9b0bfec916a2da88a6d64e3a37f4a02c3259` (`2026-08-29`)
- **License:** MIT License (`Copyright (c) 2020 vectorwing`)
- **License file git blob SHA:** `3bd0b0b06942d1e3069b31a5e5de6a1c8b765ea9`

## Audit Results and Exclusions

A recursive scan of the pinned upstream tree found no separate `LICENSE.ASSETS`,
no bundled fonts, and no `sounds/_credits.txt` or non-permissive asset notices.
Two Java source files carry third-party headers (`RecipeUtils.java`, Copyright
2014-2015 mezz; `StructureUpdater.java`, Copyright 2021 malte0811 under "Blu's
License of Common Sense"). Neither file is copied because zero upstream Java
source files are included in this repository.

### Sound Assets (`assets/farmersdelight/sounds/`)

All 14 `.ogg` files were committed directly by Lucas Barcellos (vectorwing) to
the MIT-licensed upstream repository with no separate license or attribution
file:

- `block/cooking_pot/boil_soup{1,2,3}.ogg`
- `block/cooking_pot/boil_water{1,2}.ogg` (Vorbis tag `DATE=2015-07-30T14:18`, no author/license tag)
- `block/cutting_board/knife{1,2}.ogg` (`knife2.ogg` has Vorbis tag `DATE=2015-07-30T14:18`, no author/license tag)
- `block/skillet/add_food{1,2}.ogg`
- `block/skillet/attack_{strong,weak}.ogg`
- `block/skillet/sizzle{1,2,3}.ogg`

### Excluded Upstream Files

- All `src/main/java/**/*.java` NeoForge source files (including `StructureUpdater.java` and `RecipeUtils.java`).
- Vanilla-derived GUI texture sheets (replaced by clean-room Marrow `kit_vanilla` / `marrow.Ui` 9-slice bevels and procedural pixel icons):
  - `assets/farmersdelight/textures/gui/cooking_pot.png`
  - `assets/farmersdelight/textures/gui/fd_icons.png`
  - `assets/farmersdelight/textures/gui/emi/simplified.png`
  - `assets/farmersdelight/textures/gui/jei/{cooking_pot,cutting_board,decomposition}.png`
  - `assets/farmersdelight/textures/gui/sprites/recipe_book/cooking_pot_*.png` (4 files)
- `assets/emi/**` (EMI-specific defaults).
- `assets/farmersdelight/models/item/skillet_cooking.json` (`builtin/entity` model; `overrides` removed from `models/item/skillet.json`).
- Loader-only and third-party mod integration data: `data/neoforge/**`, `data/farmersdelight/neoforge/**`, `data/farmersdelight/loot_modifiers/**`, `data/farmersdelight/create/**`, `data/farmersdelight/recipe/integration/**`, `data/farmersdelight/scripts/**`, `data/farmersdelight/weapon_attributes/**`, `data/{create,createaddition,origins,sable,sereneseasons,tconstruct}/**`.
- `META-INF/**`, `farmersdelight.mixins.json`, Gradle wrapper/build files, and `.cache/**`.

### Included and Migrated Upstream Assets/Data

- Blockstates (132), block models (182, `render_type` stripped for `26.4.1`), item models (186), generated `26.4.1` `items/*.json` (185).
- Block, item, entity sign, mob effect, particle, and hanging-sign canvas textures (420 files including 2 `.mcmeta`).
- Mod Menu catalog icon `assets/farmersdelight/icon.png` (`64x64` RGBA PNG), generated as an exact 4x nearest-neighbor upscale of the MIT-licensed upstream `assets/farmersdelight/textures/item/cooking_pot.png` (`16x16`).
- Particle definitions (3), `sounds.json` (20 events), 14 `.ogg` sound files.
- 46 valid upstream localization JSON files (`en_us.json` plus 45 community translations merged into the MIT repo, including `ry_ua.json` from upstream `1.21` commit `a961cef3` / `72ad685f` by `mykhailolyzhechko`; 24 `U+2014` characters normalized to `-`, and `item.farmersdelight.debug_pumpkin_pie` added to `en_us.json`).
- Recipes (169 vanilla-serializer recipes migrated to `26.4.1`, 135 custom recipes stored under `data/farmersdelight/marrow_recipe/`), tags (`farmersdelight`, `c`, `minecraft` migrated to `26.4.1`), loot tables (132 block including 34 wall-sign tables, 14 chest), advancements (21 main, 169 recipe, plus 28 custom-recipe unlock advancements under `marrow_advancement/`), `backstabbing` enchantment, `stove_burn` damage type, 8 `26.4.1` `villager_trade` entries, and 5 village compost pile `.nbt` structures.

## Upstream Credits

Thank you to **vectorwing** (Lucas Barcellos) and all upstream Farmer's Delight
contributors credited in `neoforge.mods.toml`: Chloe Dawn, Grimmauld, CDAGaming,
TelepathicGrunt, XFactHD, GizmoThemoonPig, ConductiveFoam, simibubi, MerchantPug,
Jozufozu, bagel, Silk, SkySom, Eutro, RaymondBlaze, and the community translators.

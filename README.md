# Farmer's Delight (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Farmer's Delight](https://github.com/vectorwing/FarmersDelight) (`v1.3.4`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with vectorwing or the upstream Farmer's Delight contributors. See `LICENSE`, `LICENSE-UPSTREAM`, and `THIRD_PARTY_NOTICES.md`.

## Status

**In progress (`BLOCKED_ON_CORE`).** No `v0.0.1` release is tagged yet. See `PARITY.md` for the complete feature-by-feature manifest and the exact Marrow core primitives (`FD-GAP-01` through `FD-GAP-16`) still required for 100% parity.

### Working Now

- **Content pack (`MCNT` + `MSH2` + `MBSP` + `MBLB` + `MRC2`):** All 132 blocks, 185 items (184 in the `Farmer's Delight` creative tab with `stove` icon, 1 hidden debug item), 20 sound events (14 MIT `.ogg` files), 2 effects, 3 particles, 1 entity, 1 enchantment (`backstabbing`), 1 damage type (`stove_burn`), 45 localizations, and 304 compiled `MRC2` recipes for JEI.
- **Assets & data (`26.4.1`):** 132 blockstates, 182 block models, 186 item models, 185 client item definitions, 420 textures (vanilla-derived GUI sheets excluded and rebuilt with native `kit_vanilla` 9-slice bevels), 169 vanilla-serializer recipes, 135 custom recipes, `farmersdelight`/`c`/`minecraft` tags, 146 loot tables, 190 active advancements, 8 `villager_trade` files, and 5 village compost pile structures.
- **Workstations & GUIs:**
  - **Stove:** 6-slot campfire cooking, lit-on-place, shovel/water-bucket extinguish, flint-and-steel/fire-charge relight, cooling when unlit, blocked-above ejection, crackle audio.
  - **Cooking Pot:** Native 9-slot Minecraft-style GUI with heat/conductor detection, custom pot-shaped meal slot, ladle & empty-bowl hint, toggleable 4-tab Recipe Book (search, cookable filter, pagination, atomic click-to-fill), all 28 recipes (exact bipartite matching), ingredient remainders, auto-serving, direct bowl serving, XP, portable `MCP1` stored-meal break/place, boiling audio, and `PortBus` endpoints.
  - **Skillet (block):** Stack cooking over heat with Fire Aspect scaling (120/90/60 ticks), waterlogged ejection, add/sizzle audio, and `meta_id` preservation on break.
  - **Cutting Board:** Place/carve/remove and all 105 cutting and salvaging recipes with Fortune-scaled bonus outputs and per-recipe audio.
  - **Cabinets (11) & Baskets (2):** 27-slot native GUI, cabinet `open`/`close` blockstate and sounds, basket 6-facing hollow collision shapes and directional item-entity collection, and `PortBus` endpoints.
- **World interactions & persistence:** Rich Soil hoe-tilling, knife pumpkin carving, seed/onion planting on farmland, rope downward extension and sneak-empty-hand reeling, pie knife slicing, feast serving (including 8-serving Rice Roll Medley), deterministic `HOOK_CHUNK_GEN` wild crop patches, checksummed `FDSV` v1 world saves (zero persisted UI state), all 23 config options, and bounded server-authoritative `NetC2s`/`NetS2c` codecs.

## Build and Test

```powershell
marrow test . --sdk <marrow-sdk-dir> --db <temp-db>
marrow fuse --compile . -o farmersdelight.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db> --include-c-tags
```

## License

- Clean-room Blood source code: MIT (`LICENSE`, Copyright (c) 2026 MarrowMC contributors).
- Upstream Farmer's Delight assets and data: MIT (`LICENSE-UPSTREAM`, Copyright (c) 2020 vectorwing). See `THIRD_PARTY_NOTICES.md` for pinned SHA and exclusions.

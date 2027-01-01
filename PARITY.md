# Farmer's Delight Parity Manifest (`PARITY.md`)

- **Upstream:** `https://github.com/vectorwing/FarmersDelight` (`1.21` branch, `v1.3.4`, commit `dd8b9b0bfec916a2da88a6d64e3a37f4a02c3259`, MIT)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow `0.3.9` (`40b25370`, `SDK_SCHEMA_HASH=0x4300B5E946B6B30F`, `sdk: "^0.3.8"`)
- **Port status:** `SHIPPED` (`v0.0.6`, `0` pending, `0` blocked).
- **Note on upstream `26.1` branch:** Checked `22fe987639` (2026-05-03); it is an incomplete WIP with `(ERRORS)` commits at `1.3.0`. Pinned `1.21` `v1.3.4` (`2026-08-29`) is the latest complete, released upstream version.

## Summary Counts

| Surface | Upstream Count | Ported / Registered | Status |
|---|---:|---:|---|
| 1. Blocks (non-sign) | 64 | 64 (`MCNT` + `MSH2` + `MBSP` + `MBLX` + `BlockSound`) | `done` |
| 1. Blocks (canvas signs) | 68 (17 x 4) | 68 (`BlockBase` signs + `32x32` block PNGs + `24x26`/`16x16` GUI PNGs + default white text on 7 dark dyes) | `done` |
| 2. Items | 185 (184 tab + 1 hidden) | 185 (`MCNT` + `MITX` + `FdCatalog` + `StandingAndWallBlockItem`/`HangingSignItem`) | `done` |
| 3. Creative tabs | 1 | 1 (`farmersdelight:farmersdelight`, icon `stove`) | `done` |
| 4. Recipes (vanilla serializers) | 166 + 3 gated crates | 166 vanilla + 3 `marrow:custom_crafting` crates | `done` |
| 4. Recipes (custom) | 135 (28 cook + 105 cut + 2 special) | 133 (`recipes_data.blood` + `MRC2`) + 2 `marrow:custom_crafting` | `done` |
| 5. Tags (`fd` / `c` / `minecraft`) | 39 / 72 / 47 | 45 (+6 `MBLX` support tags) / 100 / 56 (`26.4.1`, required `damage_type` & `villager_trade`) | `done` |
| 5. Loot tables | 98 block + 14 chest | 132 block (+34 wall signs) + 14 chest (`26.4.1` `match_block`) | `done` |
| 5. Loot modifiers | 37 | 37 in `on_loot_modify` (14 chest + 12 block + 11 entity) | `done` |
| 5. Advancements | 21 main + 197 recipe | 21 main (incl. `eat_nourishing_food` + `use_cutting_board`) + 169 recipe (+28 cooking in `marrow_advancement/`) | `done` |
| 5. Enchantments | 1 (`backstabbing`) | 1 (`MCNT` + `26.4.1` JSON + `on_combat_damage` `set_damage_out`) | `done` |
| 5. Damage types | 1 (`stove_burn`) | 1 (`MCNT` + `26.4.1` JSON + `BEV_STEP_ON`) | `done` |
| 5. Worldgen features | 9 placed (10 configured) | 9 in `worldgen.blood` (incl. 2-block submerged `wild_rice`) | `done` |
| 5. Village structures & farm rules | 5 `.nbt` + 5 processor lists | 5 `.nbt` + `pool_additions.json` + `processor_additions.json` | `done` |
| 5. Villager & wanderer trades | 8 (4 farmer + 4 wanderer) | 8 (`26.4.1` `villager_trade/` JSON) | `done` |
| 6. Entities | 1 (`rotten_tomato`) | 1 (`MENB` `ENT_BASE_THROWN_ITEM` + `spawn_projectile` + auto-dispenser) | `done` |
| 6. Status effects | 2 (`nourishment`, `comfort`) | 2 (`TBL_EFFECT` + `EFF_FLAG_ALLOW_ALWAYS_EAT` + `on_effect_tick`) | `done` |
| 6. Fluids | 0 | 0 | `done` (N/A) |
| 6. Particles | 3 (`star`, `steam`, `sparkle`) | 3 (`TBL_PARTICLE` + `spawn_particle` + `ItemParticleOption`) | `done` |
| 7. GUIs, HUDs & tooltips | 3 container + 2 sign + 2 HUD + tooltips | 3 container + Recipe Book + `SignEditScreen` + `HangingSignEditScreen` + 2 `HOOK_HUD_PHASE` + `HOOK_ITEM_TOOLTIP` + `CookingPotTooltip` + `marrow:bar` | `done` |
| 8. Keybinds | 0 custom (reuses attack for skillet flip) | 0 (LMB edge dispatches `.FlipSkillet`) | `done` |
| 9. Commands | 0 | 0 | `done` (N/A) |
| 10. Config options | 23 (20 common + 3 client) | 23 in `config.blood` (incl. stackable soups, rabbit stew buff, crop crates) | `done` |
| 11. Networking | 2 upstream + container sync | `FdC2s` (4) + `FdS2c` (2) | `done` |
| 12. Visuals & rendering | 5 BER + 1 BEWLR + models | `Gpu.world_item_draw` (Stove, Cutting Board, Skillet, held Skillet + flip) + `skillet_cooking` + `26.4.1` signs | `done` |
| 13. Audio | 20 events, 14 `.ogg` | 20 `SoundDef` + `sounds.json` + 14 `.ogg` (verified via `--audio-wav`) | `done` |
| 14. Localization | 46 lang files | 46 lang files (45 from `v1.3.4` + `ry_ua.json` from `1.21` `a961cef3`; 0 em dashes; `rice` uses `MITX_FLAG_USE_ITEM_DESC_PREFIX`) | `done` |
| 15. Cross-mod interop | `PortBus`, `JEI`, hoppers, comparators, dispensers, AppleSkin | Dynamic `.PortIo` (6-face), `MRC2` (304), `BLK_HAS_COMPARATOR`, `BEV_DISPENSE`, AppleSkin co-load | `done` |

## Verification Receipts (`snap-aa2a399d`)

| Gate | Result |
|---|---|
| `marrow check . --strict-wiring` | Pass (`1` package, `12` edges, `0` cycles, `0` violations) |
| `marrow test .` | Pass (`17/17`, `0` failed, `0` refused) |
| `marrow fuse --compile --release --include-c-tags` | Pass (`0` warnings, `mcnt=365`, `mtag=716`, `mrcp2=304`, `mmdl=432`, `mloc2=14036`) |
| `tests/e2e/01_kitchen_live_slice.json` (`1280x720`, `guiScale: 2`, `relaunch=true`) | Pass (`224/224`, `0` traps, `0` ghost screens) |
| `tests/e2e/02_full_parity.json` (`1280x720`, `guiScale: 2`) | Pass (`596/596`, `0` `strict_logs` violations) |
| `tests/e2e/03_appleskin_coload.json` (`1280x720`, `guiScale: 2`) | Pass (`51/51`) |
| `tests/e2e/04_ultrawide_3440.json` (`3440x1440`, `guiScale: 3`) | Pass (`48/48`) |
| Demo capture + silent `--audio-wav` (`farmersdelight-demo.webm`) | Pass (`971/971`, `288` frames, `24.0s`, VP9 + Opus, `mean_volume: -38.2 dB`, `max_volume: -6.6 dB`) |

## Intentional Notes & Minor Differences

- **Wandering Trader trades:** Upstream `VillagerEvents.java` calls `itemForEmeraldTrade(item, 1, 12)` (`maxTrades=1, xp=12`); `villager_trade/wandering_trader/common/*.json` uses `max_uses: 12, xp: 1` matching vanilla wandering trader seed offers.
- **Excluded third-party integrations:** CraftTweaker, EMI, Create, Create Addition, Origins, Sable, Serene Seasons, and Tinkers' Construct data are excluded (standalone Marrow ecosystem).
- **Clean-room GUI assets:** 10 vanilla-derived GUI PNGs (`cooking_pot.png`, `fd_icons.png`, `jei/*`, `emi/*`, `sprites/recipe_book/*`) were excluded and rebuilt with native `kit_vanilla` 9-slice bevels and clean-room `9x9` pixel-aligned HUD icons.
- **Minor `26.4.1` vanilla-interop notes (P2):**
  - **Rope bell ringing:** Right-clicking a rope plays `minecraft:block.bell.use` at an attached `minecraft:bell` up to 24 blocks above; it does not yet swing the bell block entity or alert villagers because Marrow has no `BellBlock.attemptToRing` opcode yet.
  - **Rope fence connection:** `rope_fence` uses `BLOCK_BASE_FLAG_NO_DEFAULT_TAGS` and intentionally omits `#minecraft:wooden_fences` to match upstream `RopeFenceBlock` (which extends `CrossCollisionBlock` and connects only to `rope_fence`, `rope_fence_gate`, and sturdy faces, never wooden fences; upstream `3ee3e460` likewise adds only `#minecraft:fences` and `#minecraft:fence_gates` item tags). Because Marrow's `BLOCK_BASE_FENCE` (`MarrowFenceBlock`) inherits vanilla `FenceBlock` connectivity without a self-only flag, `rope_fence` still connects to `nether_brick_fence` through `#minecraft:fences`.
  - **Farmer villager POI:** Vanilla `SecondaryPoiSensor` does not yet scan `rich_soil_farmland` as a secondary POI (no Marrow SDK registration API in `v0.3.22`). (Dedicated-server S2C sync for `item_set_default_components` is resolved in Marrow host via `MBS1_ITEM_DEFAULTS_SET` in `Mc264WorldOps.onAfterServerComponentsReload`.)
- **Cooking Pot craft statistics:** Taking served meals from the Cooking Pot output slot (pickup, half-pickup, merge, drop, and full or partial shift-click) awards `STAT_ITEM_CRAFTED` for the exact committed count taken, matching upstream `1.21` commit `44d06e4d`.
- **`Comfort` effect:** Deprecated in upstream `1.3.4` (meals grant `Nourishment`), kept registered with full `on_effect_tick` healing and `HUD_PHASE_POST_HEALTH` overlay.

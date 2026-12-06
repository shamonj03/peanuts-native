<!-- PEANUTS: new profile, provisional -->
# FINAL FANTASY II (Pixel Remaster) (`01006B7014156000`)

Title and program id `01006B7014156000`, version `v131072` (the `build`, `package` and `shader_versions` keys of `game.tsv`). The display version is unknown: the dump ships no control data, so the version row of `game.tsv` carries `?` for it. SDK 14.3.0 (NintendoSDK_NVN). Modules `main`, `subsdk0` and `sdk`. Engine strings **Unity 2019.3.15f1 / 2020.3.37f1**, Unity IL2CPP, FMOD; rendering with **NVN**.

## Status

**Provisional, not playtested.** `game.tsv` is the file `scripts/build_ipa_from_nsp.py` wrote from the game's survey with `dm/games/profile_guess.py`, and the seven shader tables are the files `shader_split.py` wrote; the install copied all eight byte for byte, and no device run of this profile is recorded. `check-profiles.sh` passes with the profile in place (186 titles checked, exit 0).

## Builds

| Module | Build ID |
|---|---|
| `main` | `9216e824e876feb6ba3563b553a7b828` |
| `subsdk0` | `c781dd63daf0ddcdb9975da50a198f93` |
| `sdk` | `2aef2cffb104ee7c9e212fd2f4c731e9` |

The tables carry one build row, `v131072`, split from the update dump `data/dump/updates/131072`; the base dump is v0 and has no build row.

## Shaders

- `shader_split.py` reported `shaders: 1733 (compute 56, geometry 1, pixel 840, vertex 836); sources data 1722, main 11; compute shader answers 56 rows; variation pairs 836` while looking for archives among 969 RomFS files, with no `[RED]` line. The split record counts 925 UnityFS containers totalling 0.50 GB; the split package on disk is 6,328,984 bytes.
- `shader_map.tsv` has 1,733 shader rows over two header comments and a column header, naming 20 RomFS files; `shader_facts.tsv` has 56 rows, the compute shaders' thread group and shared memory; `shader_pairs.tsv` has 836 vertex/pixel pairs. `pso_pairs.tsv`, `pso_manifest.tsv` and `bf_want.tsv` are headers only, and the conflicts table is empty.
- No prewarm seed is recorded, so a first start makes its pipelines on the frame path ([Pipelines made on the frame path](../../../docs/reference/rendering.md#pipelines-made-on-the-frame-path-on-the-vulkan-replay)).

## Memory

The keys are the generated survey's, unchanged. `game.tsv` records: the NPDM declares 16 MB of system resource (virtual address memory) and `main` sets a heap: a 5 GB block with a large alias region; the heap check sizes the heap region from the heap the game asks for.

| Setting | Value |
|---|---|
| `mem_reserve` | `0x140000000` |
| `mem_alias` | `0x118000000` |
| `mem_stack` | `0x10000000` |
| `app_pool` | `0xCD500000` |
| `sys_resource` | `0x1000000` (16 MB, from the NPDM) |

## Open

- No playtest has been run; first-launch and session checks are outstanding.
- `romfs_marker` is the generated `Data/StreamingAssets/aa/Switch/ff6_battle_effect_assets_all.bundle`, unchanged; it has not been checked for uniqueness within this title.
- `pso_manifest.tsv` is a header only: no prewarm seed recorded.

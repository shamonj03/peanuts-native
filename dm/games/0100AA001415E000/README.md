<!-- PEANUTS: new profile, provisional -->
# FINAL FANTASY VI Pixel Remaster (`0100AA001415E000`)

Base game 1.0.0 (`v0`), SDK 14.3.0. **Unity** (IL2CPP) with FMOD, rendering with **NVN**, 64-bit (`check-arch` printed `RESULT: ARCH64 programs=1`). The survey found Unity 2019.3.15f1 and 2020.3.37f1 strings in `main`. Modules `main`, `subsdk0` (NintendoSDK_movie) and `sdk`. The closest profile is [Chained Echoes](../0100C510166F0000/README.md) (Unity 2020.3.36f1, SDK 14.3.0, the same three modules). The other five FINAL FANTASY Pixel Remaster games have the same engine, SDK and module set; each has its own profile.

## Status

**Provisional.** The profile is the survey's: `scripts/build_ipa_from_nsp.py` with `dm/games/profile_guess.py` wrote `game.tsv` and `shader_split.py` wrote the shader tables beside it. Nothing in it was checked by hand. It has been played on an AYN Thor by its owner. Skipping a cutscene crashes the game; no log has been read and the cause is not known. It is not in any list of supported games.

## Builds

| Module | Build ID |
|---|---|
| `main` | `8ac5e5b2df9c3d248eb664131b37b759` |
| `subsdk0` | `c781dd63daf0ddcdb9975da50a198f93` |
| `sdk` | `2aef2cffb104ee7c9e212fd2f4c731e9` |

The display version is the base game's: 1.0.0, `v0`. Only the base game is packed: the profile's `build`, `package` and `shader_versions` rows all say `v0`. The dump has no update and no DLC. The RomFS has 2525 files, 1.29 GB.

## Shaders

- `shader_split.py` found 3,753 programs: 56 compute, 1 geometry, 1,850 pixel, 1,846 vertex, and printed no `[RED]` line.
- By source: 3,742 in `data` (UnityFS bundles under `Data/`, `shader_groups /Data/=data`) and 11 in `main`, from its 11 GLSLC compiler output magics.
- `shader_pairs.tsv` has 1,846 variation pairs.

## Memory

The keys below are the generated survey's, changed by hand in `game.tsv` to the layout of [FINAL FANTASY](../01000EA014150000/README.md#memory) before the first long session. Not yet checked by a run on this game.

| Setting | Value | Survey value |
|---|---|---|
| `mem_reserve` | `0x440000000` | `0x140000000` |
| `mem_alias` | `0x400000000` | `0x118000000` |
| `mem_stack` | `0x28000000` | `0x10000000` |
| `app_pool` | `0xCD500000` | same |
| `sys_resource` | `0x1000000` (read from the NPDM: 16 MB of system resource) | same |

With the survey values, FINAL FANTASY and FINAL FANTASY II crashed at area loads within 5 minutes: the game's allocator was given NULL for a block when the 4.375 GB alias region ran out, and wrote a block header at NULL + block size - 0x20. With the alias region raised, FINAL FANTASY then aborted in `nn::os::detail::StackGuardManager::MapAtRandomAddress`, when a new 8 MB thread stack found no room in the 256 MB stack region. This game's 1.0.0 `main` has the same allocator function at `main+0x81aecc` (one site; 1984 of 2048 bytes identical to FINAL FANTASY 1.2.0's around its crash pc), and its `sdk` module is byte-identical to FINAL FANTASY's, so the same two limits apply. The layout rule is `mem_reserve = 0x10000000 + mem_alias + mem_stack + 0x8000000`.

## Found on this game

- The survey names no Unity 2018 player, so the stream-buffer start hang that [Pokémon Mystery Dungeon: Rescue Team DX](../01003D200BAA2000/README.md) has is not expected here. That is a reading of the survey, not a measurement.

## Open

- The crash when a cutscene is skipped: which cutscene, how often, and on which driver are not known.
- Everything else past a first start is untested: a new game, saves, battles, movies, sound, docked mode, and the system driver against Turnip.
- The memory keys and `romfs_marker` are guesses until a long run confirms them.
- No update or DLC build row, because the dump has none.

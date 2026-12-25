<div align="center">

# AstroRecomp

**Experimental Astro Bot PC port exploration**

![Status](https://img.shields.io/badge/status-experimental-orange) ![Build](https://img.shields.io/badge/PC%20build-unverified-lightgrey)

</div>

## Overview

AstroRecomp is an experimental project exploring an Astro Bot PC port. The repository contains an inventoried game-file dataset, a Windows executable, and documentation. The latest screenshot shows the game at its title screen; gameplay and stability are not yet verified.

## Preview

Startup captures from the Windows run on December 24, 2026:

| PlayStation Studios startup | Sony Interactive Entertainment title card | Team Asobi startup |
| --- | --- | --- |
| ![PlayStation Studios startup](https://github.com/user-attachments/assets/e65d027a-5616-4774-8b02-400c9c9956a4) | ![Sony Interactive Entertainment title card](https://github.com/user-attachments/assets/950ccb05-12f9-4e13-a84e-783d9024ca39) | ![Team Asobi startup](https://github.com/user-attachments/assets/a46b8d35-dca6-4df3-9cfc-d569ac8675ac) |

**Astro Bot title screen**

![Astro Bot title screen with Press Any Button prompt](https://github.com/user-attachments/assets/9ab36809-f073-47db-8f8c-df99a0412fde)

The captures show startup and the title screen. They do not demonstrate gameplay or establish stability.

## Repository contents

| Path | Contents |
| --- | --- |
| `files/` | Game files and associated data |
| `files/app0/` | Game data and platform-related files |
| `.gitattributes` | Git LFS rules for oversized files |

Some files are stored using Git LFS. The full dataset is approximately **160.55 GB** before checkout overhead. Downloading it requires substantial disk space and may consume the repository owner's LFS bandwidth allowance.

## Windows display settings

Choose one preset in Command Prompt before launching `app.exe`. Run the executable from that same Command Prompt session so it inherits the settings. These `set` values apply only to that session.

### 720p

```cmd
set "APS5_TEXTURE_CACHE_MIB=0"
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_OUTPUT_RESOLUTION=1280x720"
set "ANYPS5_WINDOW_SIZE=1280x720"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1080p

```cmd
set "APS5_TEXTURE_CACHE_MIB=0"
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_OUTPUT_RESOLUTION=1920x1080"
set "ANYPS5_WINDOW_SIZE=1920x1080"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1440p

```cmd
set "APS5_TEXTURE_CACHE_MIB=0"
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_OUTPUT_RESOLUTION=2560x1440"
set "ANYPS5_WINDOW_SIZE=2560x1440"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

The two memory overrides are included exactly as supplied for testing. `APS5_TEXTURE_CACHE_MIB=0` sets the sampled-texture and storage-image cache budgets to 0 MiB; it does not select AnyPS5's automatic budgets. The current [AnyPS5 memory documentation](https://anyps5.gg/docs/usage) recommends leaving this variable unset unless testing a measured budget. The current docs do not describe `APS5_HOST_IMPORT_MIB`, so treat that override as build-specific. If you are troubleshooting allocation failures, compare a run with both memory override lines removed.

## Starting at a specific level

The [AnyPS5 run guide](https://anyps5.gg/docs/guide/run) starts the converted game from its game folder. Astro Bot has a built-in `-lvl <level-file>` argument; use the **Launch value** from the list below (the XML's `<File>` field), not its display name. Example from Command Prompt in the folder containing `app.exe`, `app0`, and `libs`:

```cmd
.\app.exe -lvl underwater_aerial_garden
```

Keep any display preset environment commands in the same Command Prompt session before this launch command. The direct selector comes from Astro Bot's level metadata and the [AnyPS5 Astro Bot bring-up discussion](https://github.com/boykopovar/AnyPS5/discussions/357), not from a general AnyPS5 setting. That discussion demonstrated the selector on Linux and said Windows argument forwarding was not verified there. If this Windows build ignores `-lvl`, launch `app.exe` normally and continue through the title screen and in-game map; do not assume the selected scene loaded.

The list below reproduces every category and level entry in `app0\data\prein\product_levels.xml` (125 entries). Meta entries include UI, logos, and credits; XML entries are not all standalone playable stages.

### Meta

| Level name | Launch value (`-lvl`) |
| --- | --- |
| Title | `title_controller_ship` |
| Intro | `intro_next` |
| World Map | `worldmap` |
| Robot Builder | `robot_builder_next` |
| Interactive Credits | `interactive_credit_00` |
| Non Interactive Credits | `non_interactive_credit` |
| Ending Boss After Credit | `ending_boss_after_credit` |
| Pause Menu (In Game) | `ui_pause_next` |
| Pause Menu (Hub) | `ui_pause_hub` |
| Pause Menu (Simple) | `ui_pause_simple` |
| Pause Menu (Cinematics) | `ui_pause_cinematics` |
| PS Logo | `ps_logo` |
| Team Logo | `team_logo` |
| Collectible Viewer | `collectible_viewer` |
| VIP Bots | `bot_character_data` |
| Astro Skin | `astro_skin_data` |
| Controller Skin | `controller_skin_data` |
| Photo Mode UI | `ui_photo_mode` |
| Blueprint UI | `ui_blueprint` |
| Camera Reset UI | `ui_camera_reset` |

### Hub

| Level name | Launch value (`-lvl`) |
| --- | --- |
| Crashsite | `hub_crashsite` |
| Diorama 1 - Gatcha | `hub_crashsite_diorama` |
| Diorama 2 - Controller Ship Skin | `diorama_controller_skin` |
| Diorama 3 - Astro Skin | `diorama_astro_skin` |
| Diorama 4 - Zoo | `diorama_zoo` |

### Main Levels

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G1 - Aerial Garden | `underwater_aerial_garden` |
| G1 - Snowy Canyon | `bumper_enemy_snowy_canyon` |
| G1 - Sky Aztec | `spring_punch_sky_aztec` |
| G1 - Construction | `booster_construction` |
| G2 - Pirate Island | `big_hand_pirate_island` |
| G2 - Clock Tower | `mini_astro_clock_tower` |
| G2 - Mana Tree | `path_maker_mana_tree` |
| G2 - Monster Cave | `spring_punch_monster_cave` |
| G3 - Casino | `timestop_casino` |
| G3 - Dirty Bath | `sponge_dirty_bath` |
| G3 - Gulliver | `gulliver_island` |
| G3 - Hourglass | `rocket_hourglass` |
| G4 - Treasure Cave | `pot_treasure_cave` |
| G4 - Giants Garden | `mini_giants_garden` |
| G4 - Atlantis | `penguin_atlantis` |
| G4 - Horror Time | `time_stopper_ghost_world` |
| G5 - Big Tornado | `booster_magic_lamp` |
| G5 - Day and Night | `rotating_level_day_and_night` |
| G5 - Iceberg | `ice_iceberg` |
| G5 - Space Station | `rocket_space_station` |
| G5 - Lava Ship | `small_pot_lava` |
| G6 - Final Shooting | `final_shooting` |
| G6 - Final Stage | `final_stage` |

### Secret Levels

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G1 - Natural Cave | `spin_drill_natural_cave` |
| G1 - Weather Station | `jack_in_the_box` |
| G2 - Light Pickup | `picup_light` |
| G2 - Voxel World | `voxel_world` |
| G3 - Volcano | `volcano_mountain` |
| G3 - Graveyard | `light_gadget_graveyard` |
| G4 - Ninja Castle | `shuriken_ninja_castle` |
| G4 - Rocket Pull Chain | `mini_rocket_chain` |
| G5 - Hoover Beach | `hoover_beach` |
| G5 - Path Maker Mix | `bonus_path_maker_mix` |
| FINAL - Party Land | `cymbal_party_land` |

### Mini Levels

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G1 - Fragile Battle 1 | `fragile_battle_1` |
| G1 - Voxel Challenge 1 | `voxel_challenge_1` |
| G1 - Armadillo Challenge 1 | `armadillo_challenge_1` |
| G2 - Fragile Battle 2 | `fragile_battle_2` |
| G2 - Voxel Challenge 2 | `voxel_challenge_2` |
| G3 - Fragile Battle 3 | `fragile_battle_3` |
| G3 - Voxel Challenge 3 | `voxel_challenge_3` |
| G3 - Armadillo Challenge 2 | `armadillo_challenge_2` |
| G4 - Fragile Battle 4 | `fragile_battle_4` |
| G4 - Voxel Challenge 4 | `voxel_challenge_4` |
| G5 - Fragile Battle 5 | `fragile_battle_5` |
| G5 - Voxel Challenge 5 | `voxel_challenge_5` |
| G5 - Genie Challenge | `miniboss_challenge_genie` |

### Symbol Levels

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G2 - Triangle Palace | `symbol_triangle` |
| G2 - Triangle Challenge 1 | `symbol_challenge_triangle1` |
| G2 - Triangle Challenge 2 | `symbol_challenge_triangle2` |
| G2 - Triangle Challenge 3 | `symbol_challenge_triangle3` |
| G2 - Triangle Challenge 4 | `symbol_challenge_triangle4` |
| G3 - Circle Palace | `symbol_circle` |
| G3 - Circle Challenge 1 | `symbol_challenge_circle1` |
| G3 - Circle Challenge 2 | `symbol_challenge_circle2` |
| G3 - Circle Challenge 3 | `symbol_challenge_circle3` |
| G3 - Circle Challenge 4 | `symbol_challenge_circle4` |
| G4 - Square Palace | `symbol_square` |
| G4 - Square Challenge 1 | `symbol_challenge_square1` |
| G4 - Square Challenge 2 | `symbol_challenge_square2` |
| G4 - Square Challenge 3 | `symbol_challenge_square3` |
| G4 - Square Challenge 4 | `symbol_challenge_square4` |
| G5 - Cross Palace | `symbol_cross` |
| G5 - Cross Challenge 1 | `symbol_challenge_cross1` |
| G5 - Cross Challenge 2 | `symbol_challenge_cross2` |
| G5 - Cross Challenge 3 | `symbol_challenge_cross3` |
| G5 - Cross Challenge 4 | `symbol_challenge_cross4` |
| Hub - Final Symbol Challenge | `symbol_challenge_all` |

### Boss

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G1 - Gorilla | `enemy_gorilla` |
| G2 - Octopus | `enemy_taco` |
| G3 - Snake | `enemy_snake` |
| G4 - Chameleon | `enemy_chameleon` |
| G5 - Bird | `enemy_bird` |
| G6 - Alien | `enemy_final` |

### Hero

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G1 - Ape Escape | `hero_ape_escape` |
| G2 - Kratos | `hero_kratos` |
| G3 - Drake | `hero_drake` |
| G4 - Loco Roco | `hero_locoroco` |
| G5 - Aloy | `hero_aloy` |

### PS5 Builder

| Level name | Launch value (`-lvl`) |
| --- | --- |
| G1 - Memory | `ps5_builder_memory` |
| G2 - SSD | `ps5_builder_ssd` |
| G3 - GPU | `ps5_builder_gpu` |
| G4 - Cooling | `ps5_builder_cooling` |
| G5 - Plate | `ps5_builder_plate` |

### DLC1

| Level name | Launch value (`-lvl`) |
| --- | --- |
| Speed Run Booster | `speedrun_booster` |
| Speed Run Path Maker Ice | `speedrun_pathmaker_ice` |
| Speed Run Spring Punch | `speedrun_springpunch` |
| Speed Run Inflator | `speedrun_inflator` |
| Speed Run Big Hand | `speedrun_bighand` |

### DLC2

| Level name | Launch value (`-lvl`) |
| --- | --- |
| Christmas | `dlc_christmas` |

### DLC3

| Level name | Launch value (`-lvl`) |
| --- | --- |
| Hard - TimeStop | `hard_timestop` |
| Hard - Booster | `hard_booster` |
| Hard - Rocket | `hard_rocket` |
| Hard - Cymbals | `hard_cymbals` |
| Hard - Pot | `hard_pot` |

### DLC4

| Level name | Launch value (`-lvl`) |
| --- | --- |
| Hard - SpringPunch | `hard_spring_punch` |
| Hard - PathMaker | `hard_path_maker` |
| Hard - Bighand | `hard_bighand` |
| Hard - Inflator | `hard_inflator` |
| Hard - MegaMix | `hard_mega_mix` |

## PC build status

| Area | Status |
| --- | --- |
| Startup | Reaches the title screen in the December 24 capture |
| Gameplay and stability | Unverified |
| Setup instructions | Display settings above; complete launch procedure unverified |
| Game-file integrity | Passed for the verified dataset commit |

The included `files/anyps5-report.json` was generated on December 21, 2026. It records an abort at the first-draw stage, zero frames presented, and a stop reason reporting that the paging file was too small. The later screenshots show further startup progress, but do not establish that the game is playable.

## Downloading the files on Windows

Git LFS files are not included in GitHub ZIP downloads by default. Install [Git](https://git-scm.com/download/win) and [Git LFS](https://git-lfs.com/), then open PowerShell or Git Bash in the folder where you want the repository and run:

```powershell
git lfs install
git clone https://github.com/notcristi14/AstroRecomp.git
cd AstroRecomp
git lfs pull
git lfs ls-files
```

The repository's LFS dataset is about **160.55 GB**, so make sure you have enough free disk space and a reliable connection. `git lfs ls-files` lists the files tracked with LFS. If `git lfs pull` reports a missing object, that object is not available from the repository's LFS storage.

## Controller mappings

AnyPS5 uses SDL-recognized controllers with a standard PlayStation button layout. For Xbox-layout controllers, the default mapping is:

| Xbox controller | PlayStation input |
| --- | --- |
| A | Cross |
| B | Circle |
| X | Square |
| Y | Triangle |
| LB / RB | L1 / R1 |
| LT / RT | Analog L2 / R2 |
| Start | Options |
| D-pad | D-pad directions |
| Left / right stick click | L3 / R3 |

PlayStation controllers recognized by SDL use the standard PlayStation layout. Sticks and analog triggers pass through. The DualSense touchpad click and up to two finger positions are forwarded; on other controllers, View/Back presses the touchpad at its center. Up to four controllers can be connected, assigned to players in discovery order, and connected or disconnected while the game is running.

These are AnyPS5 input-layer mappings; they do not confirm that every Astro Bot control has been tested. If the controller is detected incorrectly or the game reports no controller, see the [AnyPS5 input mapping guide](https://anyps5.gg/docs/input-mapping).

### Default keyboard and mouse bindings

These AnyPS5 defaults apply unless `anyps5-input.ini` or a per-game profile overrides them:

| Action | Default input |
| --- | --- |
| Cross / Circle / Triangle / Square | Enter or Space / C / I / Left mouse button |
| L1 / R1 / L2 / R2 | Q / E or either Alt / R or mouse X1 / Right mouse button |
| L3 / R3 / Options | Either Shift / either Ctrl / Escape |
| D-pad | Arrow keys; wheel up/down also sends Up/Down |
| Left stick | A/D/W/S for left/right/up/down |
| Right stick | F/H/T/G for left/right/up/down |
| Touch left / right | Backspace / Tab |
| Shake | X |
| Toggle mouse-to-stick | Middle mouse button or F7 |
| Fullscreen / borderless | F11 / F2 |
| Performance overlay / screenshot / controller status | F10 / F12 / F9 |
| Host volume down / up / mute | F5 / F6 / F8 |
| Reload input mapping | F1 |

Create `anyps5-input.ini` beside the generated executable to change keyboard and mouse bindings; actions not listed in that file keep their defaults. See the [AnyPS5 input mapping documentation](https://anyps5.gg/docs/input-mapping) for syntax, remapping, and controller-detection troubleshooting. These are AnyPS5 defaults, not confirmation that each Astro Bot control has been tested.

## Intel CPU

AnyPS5 needs an x86-64 CPU with AVX2, FMA, F16C, BMI1, BMI2, LZCNT and MOVBE. Most recent Intel Core processors support these extensions; the converted game checks for them when it starts.

For Intel, convert/relink the game with AMD-specific instruction conversion enabled: in the [AnyPS5 web converter](https://anyps5.gg/docs/guide/convert), select **Convert AMD-specific instructions for Intel CPUs**. With the command-line relinker, add `--to-intel`, for example:

```cmd
.\relinker.exe --windows --to-intel path\to\input.elf path\to\app.exe
```

This option must be used during conversion; it is not a launch-time setting for an already-built `app.exe`. It rewrites supported AMD-only instructions in the executable and bundled modules. Some games generate AMD-only code while running, which this option cannot rewrite and which still requires an AMD CPU, so Intel support is not guaranteed for every title. Follow the [AnyPS5 CPU requirements](https://anyps5.gg/docs/guide/requirements) and use a decrypted dump of a game you own.

## Integrity verification

- Source files checked **167,318**
- Source size **160,554,146,373 bytes**
- Final result **0 mismatches**
- Verified game-file commit `c7692caed0467182bd873bee929a83d05b13a06e`

Regular files were compared against Git blob hashes. LFS files were compared against their SHA-256 pointers and sizes. GitHub's `main` branch matched the verified commit at the time of the check.

## Contributing

Use GitHub Issues for documentation corrections and reproducible findings. Include relevant build and system details when reporting a problem. Avoid attaching game files to issues.

## Rights and attribution

Astro Bot and its assets belong to their respective rights holders. This independent project is not affiliated with or endorsed by Sony or Team Asobi. Public visibility does not grant rights to redistribute the game assets.

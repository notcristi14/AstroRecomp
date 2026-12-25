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
set "APS5_OUTPUT_RESOLUTION=1280x720"
set "ANYPS5_WINDOW_SIZE=1280x720"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1080p

```cmd
set "APS5_OUTPUT_RESOLUTION=1920x1080"
set "ANYPS5_WINDOW_SIZE=1920x1080"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1440p

```cmd
set "APS5_OUTPUT_RESOLUTION=2560x1440"
set "ANYPS5_WINDOW_SIZE=2560x1440"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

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

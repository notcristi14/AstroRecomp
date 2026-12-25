<div align="center">

# AstroRecomp

**Experimental Astro Bot PC port exploration**

![Status](https://img.shields.io/badge/status-experimental-orange) ![Build](https://img.shields.io/badge/PC%20build-unverified-lightgrey)

</div>

## Overview

AstroRecomp is an experimental project exploring an Astro Bot PC port. The repository currently contains an inventoried game-file dump and documentation. No working PC port or tested launch procedure has been established.

## Preview

Startup captures from the current Windows run:

| PlayStation Studios startup | Sony Interactive Entertainment title card |
| --- | --- |
| ![PlayStation Studios startup screen](screenshots/playstation-studios-startup.png) | ![Sony Interactive Entertainment title card](screenshots/sony-interactive-entertainment-title-card.png) |

| Team Asobi startup | Astro Bot title screen |
| --- | --- |
| ![Team Asobi startup screen](screenshots/team-asobi-startup.png) | ![Astro Bot title screen](screenshots/astro-bot-title-screen.png) |

These screenshots document startup screens only. They do not demonstrate a playable build or verify compatibility, performance, or a complete launch path.

## Repository contents

| Path | Contents |
| --- | --- |
| `files/` | Uploaded game files and associated data |
| `files/app0/` | Game data and platform-related files |
| `.gitattributes` | Git LFS rules for oversized files |
| `screenshots/` | User-provided startup screenshots |

Some files are stored using Git LFS. The full dataset is approximately **160.55 GB** before checkout overhead. Downloading it requires substantial disk space and may consume the repository owner's LFS bandwidth allowance.

## PC build status

| Area | Status |
| --- | --- |
| PC build | Unverified |
| Setup instructions | Awaiting a tested build |
| Game-file upload | Complete |
| Integrity check | Passed |

The presence of an `app.exe` file does not establish that it is a working PC port. No release or verified launch instructions are currently published.

## Windows display presets

These presets set AnyPS5's output-resolution class, window size, presentation mode, frame-rate limit, and memory-related values supplied in the preset files. In Command Prompt, run one preset in the same window before starting the application.

The [AnyPS5 usage documentation](https://github.com/boykopovar/AnyPS5/blob/main/docs/user/USAGE.md#display-resolution-and-window-size) documents `APS5_OUTPUT_RESOLUTION`, `ANYPS5_WINDOW_SIZE`, `ANYPS5_PRESENT_MODE`, and `ANYPS5_FPS_LIMIT`. `ANYPS5_WINDOW_SIZE` sets the window dimensions but does not change the app's render resolution. All three `APS5_OUTPUT_RESOLUTION` values below report the 1080p class because their width is below 3840 and height is below 2160. Use the game's own display settings to choose its render resolution when available. `fifo` selects vertical sync, and `30` caps presentation at 30 FPS.

The AnyPS5 [developer environment reference](https://github.com/boykopovar/AnyPS5/blob/main/docs/dev/ENVIRONMENT.md) documents both memory variables. It says `APS5_TEXTURE_CACHE_MIB=0` selects automatic budgets for the sampled-texture and storage-image caches, and `APS5_HOST_IMPORT_MIB=0` selects an automatic pinned host-import budget. The import budget is based on physical memory and capped by available host-heap capacity; `0` is also its documented default. The user guide's [texture cache section](https://github.com/boykopovar/AnyPS5/blob/main/docs/user/USAGE.md#texture-cache-budget) describes a value of `n` as fixing both budgets at `n` MiB but does not state the developer reference's special `0` behavior, so the two pages are inconsistent about that value.

### 720p

```bat
set "ANYPS5_HOST_REPORT=1"
set "APS5_PROFILE_DRAW=1"
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_OUTPUT_RESOLUTION=1280x720"
set "ANYPS5_WINDOW_SIZE=1280x720"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1080p

```bat
set "ANYPS5_HOST_REPORT=1"
set "APS5_PROFILE_DRAW=1"
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_OUTPUT_RESOLUTION=1920x1080"
set "ANYPS5_WINDOW_SIZE=1920x1080"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1440p

```bat
set "ANYPS5_HOST_REPORT=1"
set "APS5_PROFILE_DRAW=1"
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_OUTPUT_RESOLUTION=2560x1440"
set "ANYPS5_WINDOW_SIZE=2560x1440"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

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

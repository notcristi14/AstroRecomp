<div align="center">

# AstroRecomp

**Experimental Astro Bot PC port exploration**

![Status](https://img.shields.io/badge/status-experimental-orange) ![Build](https://img.shields.io/badge/PC%20build-unverified-lightgrey)

</div>

## Overview

AstroRecomp is an experimental project exploring an Astro Bot PC port. The repository currently contains an inventoried game-file dump and documentation. An experimental Windows launch command is documented below; stable gameplay, performance, and compatibility remain unverified.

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
| Setup instructions | Experimental launch command documented |
| Game-file upload | Complete |
| Integrity check | Passed |

The presence of an `app.exe` file and startup captures does not establish a stable playable PC port. No release or verified complete playthrough is currently published.

## Windows display presets

Use one preset in the same Command Prompt window before launching the application. The presets leave `APS5_TEXTURE_CACHE_MIB` unset so the caches use their automatic budgets. The AnyPS5 developer reference also documents `0` as automatic, while the user guide recommends leaving this variable unset unless measurements support a fixed budget. `APS5_HOST_IMPORT_MIB=0` selects the documented automatic pinned-import budget. `APS5_HEAP_MIRROR_MIB=3000` caps retained heap mirrors in every tier; it is not scaled by window size and does not guarantee that every GPU allocation will fit. The presets clear other mirror and profiling overrides.

The [AnyPS5 usage documentation](https://github.com/boykopovar/AnyPS5/blob/main/docs/user/USAGE.md#display-resolution-and-window-size) says `ANYPS5_WINDOW_SIZE` sets the host window size and does not change the app's render resolution. `APS5_OUTPUT_RESOLUTION` makes the app report a 1080p or 2160p output class. All four values below report the 1080p class, so the labels describe requested window dimensions and do not guarantee an internal render resolution. Use the game's own display settings to choose its render resolution when available.

The [AnyPS5 developer environment reference](https://github.com/boykopovar/AnyPS5/blob/main/docs/dev/ENVIRONMENT.md) documents automatic budgeting for the texture caches and pinned host imports. `fifo` enables vertical sync. The 30 FPS cap is kept for every preset; lowering the window size does not promise a higher game frame rate.

In Command Prompt, first change to the directory containing `app.exe`, then paste one preset:

### 360p window

```bat
set "ANYPS5_HOST_REPORT=1"
set "ANYPS5_LOG_FILE=run.log"
set "APS5_NO_LEASE_MIRROR="
set "APS5_TEXTURE_CACHE_MIB="
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3000"
set "APS5_PROFILE_DRAW="
set "APS5_OUTPUT_RESOLUTION=640x360"
set "ANYPS5_WINDOW_SIZE=640x360"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 720p window

```bat
set "ANYPS5_HOST_REPORT=1"
set "ANYPS5_LOG_FILE=run.log"
set "APS5_NO_LEASE_MIRROR="
set "APS5_TEXTURE_CACHE_MIB="
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3000"
set "APS5_PROFILE_DRAW="
set "APS5_OUTPUT_RESOLUTION=1280x720"
set "ANYPS5_WINDOW_SIZE=1280x720"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1080p window

```bat
set "ANYPS5_HOST_REPORT=1"
set "ANYPS5_LOG_FILE=run.log"
set "APS5_NO_LEASE_MIRROR="
set "APS5_TEXTURE_CACHE_MIB="
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3000"
set "APS5_PROFILE_DRAW="
set "APS5_OUTPUT_RESOLUTION=1920x1080"
set "ANYPS5_WINDOW_SIZE=1920x1080"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

### 1440p window

```bat
set "ANYPS5_HOST_REPORT=1"
set "ANYPS5_LOG_FILE=run.log"
set "APS5_NO_LEASE_MIRROR="
set "APS5_TEXTURE_CACHE_MIB="
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3000"
set "APS5_PROFILE_DRAW="
set "APS5_OUTPUT_RESOLUTION=2560x1440"
set "ANYPS5_WINDOW_SIZE=2560x1440"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

Then start the first Astro Bot level with:

```bat
.\app.exe -lvl hub_crashsite
```

AnyPS5 appends output and errors to `run.log`. Delete that file before a run if you want a fresh log.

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

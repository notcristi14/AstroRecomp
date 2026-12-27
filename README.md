<div align="center">

# AstroRecomp

**Experimental Astro Bot PC port exploration**

![Status](https://img.shields.io/badge/status-experimental-orange) ![Build](https://img.shields.io/badge/PC%20build-unverified-lightgrey)

</div>

## Overview

AstroRecomp is an experimental project exploring an Astro Bot PC port. The repository currently contains an inventoried game-file dump and documentation. Stable gameplay, performance, and compatibility remain unverified.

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
| Setup instructions | Display presets documented |
| Game-file upload | Complete |
| Integrity check | Passed |

The presence of an `app.exe` file and startup captures does not establish a stable playable PC port. No release or verified complete playthrough is currently published.

## Windows display presets

Use one preset in the same Command Prompt window before launching the application. The supplied run reached the 3,000 MiB heap-mirror limit, so these presets raise that ceiling modestly to 3,328 MiB and cap the sampled and storage texture caches at 2,048 MiB to limit cache pressure. All four use the same memory limits because changing the host window size does not reduce the game heap demand. These are cautious trial settings, not a verified stability fix; an older runtime can still run out of device memory.

The [AnyPS5 usage documentation](https://github.com/boykopovar/AnyPS5/blob/main/docs/user/USAGE.md#display-resolution-and-window-size) says `ANYPS5_WINDOW_SIZE` changes the host window, not the app’s render resolution. `APS5_OUTPUT_RESOLUTION` reports only the 1080p or 2160p output class: values below 2560x1440 report 1080p, while 2560x1440 or higher reports 2160p. The 360p, 720p and 1080p labels therefore describe window sizes and do not force those exact in-game render resolutions. The 1440p-sized window preset stays in the 1080p class to avoid requesting the 2160p class. Use the game’s own display settings if it offers a render-resolution option.

The [AnyPS5 developer environment reference](https://github.com/boykopovar/AnyPS5/blob/main/docs/dev/ENVIRONMENT.md) documents `APS5_TEXTURE_CACHE_MIB` as the sampled and storage texture-cache budget and `APS5_HOST_IMPORT_MIB=0` as the automatic host-import budget. `fifo` enables vertical sync. The 30 FPS cap applies to every preset; a smaller window does not guarantee more frames per second.

In Command Prompt, first change to the directory containing `app.exe`, then paste one preset:

### 360p window

```bat
set "ANYPS5_HOST_REPORT=1"
set "ANYPS5_LOG_FILE=run.log"
set "APS5_NO_LEASE_MIRROR="
set "APS5_TEXTURE_CACHE_MIB=2048"
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3328"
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
set "APS5_TEXTURE_CACHE_MIB=2048"
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3328"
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
set "APS5_TEXTURE_CACHE_MIB=2048"
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3328"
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
set "APS5_TEXTURE_CACHE_MIB=2048"
set "APS5_ADDRESS_COPY_MAX_MIB="
set "APS5_HOST_IMPORT_MIB=0"
set "APS5_HEAP_MIRROR_MIB=3328"
set "APS5_PROFILE_DRAW="
set "APS5_OUTPUT_RESOLUTION=1920x1080"
set "ANYPS5_WINDOW_SIZE=2560x1440"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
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

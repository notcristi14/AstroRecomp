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

In Command Prompt, set these values before launching `app.exe`. Start the executable from the same Command Prompt session so it inherits the settings:

```cmd
set "APS5_OUTPUT_RESOLUTION=1920x1080"
set "ANYPS5_WINDOW_SIZE=1920x1080"
set "ANYPS5_PRESENT_MODE=fifo"
set "ANYPS5_FPS_LIMIT=30"
```

These `set` values apply only to that Command Prompt session.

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

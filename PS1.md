# PlayStation (PS1) — short guide

![PS1](Assets/ps1.png)

Sony's first console (1994). CD-based, brought 3D gaming mainstream. This short guide covers what you actually need: versions, RetroArch setup, and files.

## At a glance

| | |
| :--- | :--- |
| **Released** | Japan Dec 3, 1994 · NA Sep 9, 1995 · EU Sep 29, 1995 |
| **Media** | CD-ROM (720k variable CLV), Memory Card |
| **System software** | BIOS chip (no updatable OS) — one file per region/revision |
| **Best RetroArch core** | Beetle PSX (accuracy) / Beetle PSX HW (enhanced graphics) |
| **Standalone pick** | DuckStation |
| **Disc format to use** | CHD (single file, lossless) |

## OS / BIOS versions

The PS1 has no updatable operating system — its "OS version" is the BIOS revision burned into each hardware revision. For emulation you only need **one regional BIOS dump from a console you own** (512 KB). The commonly recommended family is SCPH‑550x v3.0:

| File | Console | Region | BIOS |
| :--- | :--- | :--- | :--- |
| `scph5500.bin` | SCPH‑5500 | Japan (NTSC‑J) | 3.0 |
| `scph5501.bin` | SCPH‑5501 | North America (NTSC‑U/C) | 3.0 |
| `scph5502.bin` | SCPH‑5502 | Europe (PAL) | 3.0 |

MD5 (verify your dump): `scph5500` `8dd7d5296a650fac7319bce665a6a53c` · `scph5501` `490f666e1afb15b7362b406ed1cea246` · `scph5502` `32736f17079d0b2b7024407c39bd3050`

Older/other revisions exist (SCPH‑1000 v1.0, SCPH‑1001/1002 launch, SCPH‑700x v4.0/4.1, SCPH‑750x, PSone SCPH‑101 v4.5) — useful only for testing specific games against specific hardware.

> BIOS files are copyrighted. Dump the BIOS from your own console; do not download dumps.

## RetroArch setup

### Files you need

1. **RetroArch** itself — https://www.retroarch.com/
2. **One or more cores** (download in‑app: *Main Menu → Online Updater → Core Downloader*): `Beetle PSX`, `Beetle PSX HW`, and/or `SwanStation`
3. **Your BIOS dump** — one matching `scph550x.bin` in RetroArch's `system/` folder
4. **Game files you own, as CHD** (convert `.bin/.cue` with `chdman` — see Links)
5. Optional: memory‑card saves (`.mcr` / `.srm` RetroArch creates automatically)

### Core pros / cons

| Core | Pros | Cons |
| :--- | :--- | :--- |
| **Beetle PSX** | Highest accuracy (Mednafen lineage); best for preservation/testing | Slower; options are technical; no upscaling |
| **Beetle PSX HW** | Same accuracy base + hardware‑rendered enhancements (higher res, PGXP) | Needs a stronger GPU; some games glitch with enhancements on |
| **SwanStation** (DuckStation core) | Fast, easy settings, great enhancements | Slightly less accurate than Beetle; fewer deep options |

Rule of thumb: **Beetle PSX HW for looks, Beetle PSX for accuracy, SwanStation for “just works.”** Standalone DuckStation stays the easiest everyday option overall.

### Steps

1. Install RetroArch, open **Online Updater → Core Downloader**, install `Beetle PSX HW` (start here).
2. Put your dumped BIOS in the `system/` folder (RetroArch → *Settings → Directory → System/BIOS* shows the path).
3. Convert discs to CHD, import with *Load Content* / playlist scan.
4. Load a game → *Quick Menu → Options*: set BIOS per region, PGXP/upscaling to taste.
5. Save states and memory cards live in RetroArch's `saves/` and `states/` folders — back those up, they're your saves.

## Softmods (real hardware, brief)

No CFW in the modern sense. The common paths are **Unirom/FreePSXBoot** (boot backups/imports from a memory‑card exploit or disc swap) and ODEs (**xStation**, PSIO) replacing the CD drive. Details are hardware‑specific; preservation of your own discs is the goal.

## Links

- RetroArch — https://www.retroarch.com/ · Libretro docs — https://docs.libretro.com/
- Core downloads — https://buildbot.libretro.com/ (or in‑app Core Downloader)
- DuckStation — https://www.duckstation.org/ · Mednafen — https://mednafen.github.io/ · PCSX‑Redux — https://github.com/grumpycoders/pcsx-redux
- CHD (`chdman`) — https://docs.mamedev.org/tools/chdman.html
- BIOS identification reference (DuckStation source) — https://github.com/stenzek/duckstation/blob/master/src/core/bios.cpp
- All‑in‑one file lists — GitHub Release `all-in-one-v1` on this repo

---

*Short guide. The full pre‑simplification guide remains in this repo's git history.*

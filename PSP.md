# PlayStation Portable (PSP) — short guide

![PSP](Assets/psp.png)

Sony's first handheld (2004, 80M+ sold). UMD discs, Memory Stick storage. Short version: versions, RetroArch setup, and files.

## At a glance

| | |
| :--- | :--- |
| **Released** | Japan Dec 12, 2004 · NA Mar 24, 2005 · EU Sep 1, 2005 |
| **Media** | UMD, Memory Stick PRO Duo |
| **System software** | Updatable firmware — final official **6.61** |
| **Best RetroArch core** | PPSSPP |
| **Standalone pick** | PPSSPP standalone (best settings/compatibility) |
| **Game formats** | ISO / CSO (disc images you own), PBP (PSN dumps) |

## OS / firmware versions

Unlike PS1/PS2, PSP firmware *is* updatable. Notable official versions:

| Firmware | Note |
| :--- | :--- |
| 1.00 | Japanese launch |
| 1.50 | Early homebrew‑significant release |
| 2.00 | Web browser added |
| 3.00 | PS1 support added |
| 5.00 | Built‑in PlayStation Store access |
| 6.20 / 6.35 | Later generations |
| 6.60 | Widely used late release |
| **6.61** | **Final official release** — the version CFW targets |

Custom firmware families: **ARK‑4** (modern CFW environment), **PRO‑C**, **ME/LME**, **Infinity** (permanent CFW installer). CFW is for real PSP hardware only — PPSSPP needs none of it.

## RetroArch setup

### Files you need

1. **RetroArch** — https://www.retroarch.com/
2. **PPSSPP core** (in‑app: *Online Updater → Core Downloader → Sony‑PlayStation Portable → PPSSPP*)
3. **No BIOS dump required** — PPSSPP emulates the PSP firmware (HLE). (Optional real PSP firmware files/fonts can be used, but not required.)
4. **Game images you own** — `.iso` / `.cso` in `ISO/`, or `.pbp` eboot files
5. Save data — RetroArch/PPSSPP `saves/` (back up; PSP saves live there)

### Core pros / cons

| Core | Pros | Cons |
| :--- | :--- | :--- |
| **PPSSPP (RetroArch)** | Best PSP core by far: compatibility, upscaling, texture filtering, fast‑forward; no BIOS needed | RetroArch wrapper exposes fewer PPSSPP options than standalone; some games want per‑game settings |
| **PPSSPP standalone** | Full settings, cheats, per‑game configs, easiest on desktop/mobile | Separate app outside your RetroArch library |

Rule of thumb: **standalone PPSSPP for best results, RetroArch PPSSPP core for one unified library.**

### Steps

1. Install RetroArch → Core Downloader → **PPSSPP**.
2. Copy your game ISOs/CSOs to RetroArch's `roms/` (or scan a folder as PSP content).
3. Load with the PPSSPP core; set rendering resolution (2×–4× native) and texture filtering in *Quick Menu → Options*.
4. Map the PSP's second analog nub functions in core options if your pad has a right stick.
5. Back up `saves/` regularly — PSP memory sticks die; emulator saves shouldn't.

## Custom firmware (real hardware, brief)

On PSP‑1000/2000/3000 hardware, **ARK‑4** on firmware 6.61 is the common modern path (temporary or permanent via Infinity/cIPL on supported models). PSP Go (N1000) and Street (E1000) have their own limits — check your exact model first (PSDevWiki SKU list in Links). Keep a clean Memory Stick backup before modding.

## Which PSP to buy (short)

- **PSP‑2000 (Slim & Lite)** — lighter, brighter screen, video‑out; the sweet spot for CFW.
- **PSP‑3000 (Brite)** — best screen (scanline issue on early units aside), last mainline model.
- **PSP‑1000** — chunky, best for homebrew nostalgia; heavier, duller screen.
- **PSP Go (N1000)** — tiny/slidable, internal 16 GB, but M2 sticks are pricey.
- **PSP Street (E1000)** — budget model, no Wi‑Fi; skip unless cheap.

## Links

- PPSSPP — https://www.ppsspp.org/ · downloads — https://www.ppsspp.org/download/ · docs — https://www.ppsspp.org/docs/
- RetroArch — https://www.retroarch.com/ · cores — https://buildbot.libretro.com/
- PSP models/firmware — PSDevWiki https://www.psdevwiki.com/psp/ · SKU list https://www.psdevwiki.com/psp/SKU_Models
- All‑in‑one file lists — GitHub Release `all-in-one-v1` on this repo

---

*Short guide. The full pre‑simplification guide remains in this repo's git history.*

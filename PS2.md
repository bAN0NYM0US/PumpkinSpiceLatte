# PlayStation 2 (PS2) — short guide

![PS2](Assets/ps2.png)

The best‑selling console of all time (160M+). DVD‑based, backward compatible with PS1. Short version: versions, RetroArch setup, and files.

## At a glance

| | |
| :--- | :--- |
| **Released** | Japan Mar 4, 2000 · NA Oct 26, 2000 · EU Nov 24, 2000 |
| **Media** | DVD‑ROM/CD‑ROM, HDD (Fat models), Memory Card (8 MB) |
| **System software** | BIOS chip per hardware revision (no updatable OS) |
| **Best RetroArch core** | PCSX2 (the only real option in RetroArch) |
| **Standalone pick** | PCSX2 standalone (most settings/games) |
| **Game format to use** | ISO or CHD of discs you own |

## OS / BIOS versions

Like PS1, the PS2's "OS version" is its BIOS revision, tied to the hardware model. You need **one BIOS dump from a console you own** for PCSX2 (RetroArch PCSX2 core included). BIOS families by hardware generation:

| Hardware generation | Models (examples) | BIOS family |
| :--- | :--- | :--- |
| Launch Fat | SCPH‑10000 / 15000 (JP), 30000–39000 | Early v1.x–v2.x BIOS |
| Mid Fat | SCPH‑50000 series | Later v2.x BIOS, i.LINK removed on some |
| Slim | SCPH‑700xx / 7700x / 7900x | v2.2+ BIOS |
| Final Slim | SCPH‑9000x | Last BIOS revision, built‑in PSU/Ethernet |

Exact BIOS filename/MD5 depends on region and model — PCSX2's BIOS manager lists recognized dumps once placed in its BIOS folder. **Dump from your own console; do not download BIOS files.**

## RetroArch setup

### Files you need

1. **RetroArch** — https://www.retroarch.com/
2. **PCSX2 core** (in‑app: *Online Updater → Core Downloader → Sony‑PlayStation 2 → PCSX2*)
3. **Your PS2 BIOS dump** in RetroArch's `system/` folder
4. **Game images you own** — ISO (or CHD/ZISO where supported)
5. Memory‑card files (RetroArch/PCSX2 create them; back up `saves/`)

### Core pros / cons

| Core | Pros | Cons |
| :--- | :--- | :--- |
| **PCSX2 (RetroArch)** | Only PS2 core in RetroArch; huge game compatibility; upscaling/widescreen patches | Heavy: wants a modern CPU/GPU; RetroArch exposes fewer per‑game fixes than standalone PCSX2; BIOS still required |

There is no second PS2 RetroArch core to compare — for maximum compatibility/settings, use **standalone PCSX2**; use the RetroArch core if you want PS2 inside your unified RetroArch library.

### Steps

1. Install RetroArch → Core Downloader → **PCSX2**.
2. Dump your BIOS from your own PS2 and put it in RetroArch's `system/` folder.
3. Add game ISOs; load with the PCSX2 core.
4. *Quick Menu → Options*: renderer (hardware for upscaling), internal resolution (start at 2×–3× native), widescreen patches per game.
5. Expect to tweak per‑game settings — PS2 emulation is the most demanding of the three RetroArch systems here.

## Softmods (real hardware, brief)

**FreeMcBoot (FMCB)** on a Memory Card boots homebrew from USB/HDD; **FunTuna/Fortuna** variants cover Slims; **FreeHDBoot (FHDB)** boots from the internal HDD on Fat models. Game loading: **Open PS2 Loader (OPL)** from internal SATA HDD/SSD, SMB shares, or MX4SIO SD. Install these on memory cards you own hardware for — always keep a virgin bootable card backup.

## Links

- RetroArch — https://www.retroarch.com/ · PCSX2 — https://pcsx2.net/
- Core downloads — https://buildbot.libretro.com/ (or in‑app Core Downloader)
- OPL / FMCB community documentation — via ConsoleMods wiki (https://consolemods.org/)
- All‑in‑one file lists — GitHub Release `all-in-one-v1` on this repo

---

*Short guide. The full pre‑simplification guide remains in this repo's git history.*

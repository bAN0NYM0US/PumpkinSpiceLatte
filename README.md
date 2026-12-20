![PSL Banner](Assets/banner.png)

# PumpkinSpiceLatte

> **P**lay**S**tation **L**egacy — Guides, tools, emulation, softmods, and preservation notes for PS1, PS2, PS3, PSP, and PS Vita.

[![PlayStation](https://img.shields.io/badge/PlayStation-Legacy%20Era-003791?style=flat-square&logo=playstation&logoColor=white)](https://www.playstation.com/)
[![Consoles](https://img.shields.io/badge/Systems-PS1%20%7C%20PS2%20%7C%20PS3%20%7C%20PSP%20%7C%20Vita-1F1F1F?style=flat-square)](#%EF%B8%8F-platform-coverage)
[![Emulation](https://img.shields.io/badge/Emulation-%26%20Real%20Hardware-D2691E?style=flat-square)](#%EF%B8%8F-emulation--preservation-stack)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@frozennorthproductions)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/nW6XkHmd3W)
[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue.svg?style=flat-square)](http://unlicense.org/)

[Project page](https://bAN0NYM0US.github.io/PumpkinSpiceLatte/) · [Wiki](https://github.com/bAN0NYM0US/PumpkinSpiceLatte/wiki)

---

## Table of Contents

- [Overview](#-overview)
- [Platform Coverage](#️-platform-coverage)
  - [PlayStation 1](PS1.md)
  - [PlayStation 2](PS2.md)
  - [PlayStation 3](PS3.md)
  - [PlayStation Portable](PSP.md)
  - [PlayStation Vita](PSV.md)
- [Roadmap](#-roadmap)
- [Legal & Disclaimer](#️-legal--disclaimer)

---

## Overview

**PumpkinSpiceLatte** (**PSL**) is a centralized knowledge base and toolkit for keeping classic PlayStation hardware and libraries alive. Whether running original consoles on modern displays, loading backups from SD/SSD storage, or configuring cycle-accurate emulators on modern computers, this repository organizes setup guides, file formats, homebrew utilities, and best practices across five PlayStation generations.

---

## Short guides & all-in-one release

Each console has a **short guide** in this repo — release date, OS/BIOS firmware versions, RetroArch setup with the exact files you need and core pros/cons (PS1/PS2/PSP), plus full custom‑firmware install guides for PS3 and PS Vita and which hardware revisions to buy:

- [PS1 short guide](PS1.md) · [PS2 short guide](PS2.md) · [PS3 short guide + CFW guide](PS3.md) · [PSP short guide](PSP.md) · [PS Vita short guide + CFW guide](PSV.md)
- Wiki quick reference: https://github.com/bAN0NYM0US/PumpkinSpiceLatte/wiki
- **All‑in‑one release:** [`all-in-one-v1`](https://github.com/bAN0NYM0US/PumpkinSpiceLatte/releases/tag/all-in-one-v1) — per‑console file checklists for emulators + custom firmware (RetroArch cores, BIOS/firmware you dump/download from your own hardware or Sony, CFW tools) with links to every official tool repo. BIOS and Sony firmware files are **not** bundled (copyrighted) — each checklist tells you exactly what to dump/download and where.

---

## Platform Coverage

| Console | Release Era | Storage / Media | Primary Focus Areas |
| :--- | :--- | :--- | :--- |
| **PS1** | 1994 | CD-ROM / Memory Card | ODEs (xStation), MemCard PRO, CRT & scaler setup, CHD compression |
| **PS2** | 2000 | DVD / CD / HDD | FreeMcBoot (FMCB), OPL, MX4SIO, internal HDD/SSD, GSM video modes |
| **PS3** | 2006 | Blu-ray / SATA | CFW vs. HEN, webMAN MOD, fan curves, thermal maintenance, ISO management |
| **PSP** | 2004 | UMD / Memory Stick | ARK-4 / PRO CFW, Memory Stick Pro Duo microSD adapters, UMD dumping |
| **PS Vita** | 2011 | Vita Card / Proprietary | HENkaku / Ensō, SD2Vita, Adrenaline (native PSP/PS1), PKGj / VitaShell |

---

### PlayStation 1 (PSX / PSone)
- **Optical Drive Emulators & Flashcarts:** xStation, PSIO, and Unirom / FreePSXBoot softmod workflows.
- **Memory & Saves:** MemCard PRO / PicoMemcard virtual memory cards with per-game ID switching.
- **Disc Formats:** Converting multi-track `.bin/.cue` dumps into single-file `.chd` archives without audio loss.

### PlayStation 2 (PS2)
- **Softmods & Booting:** FreeMcBoot (FMCB), FunTuna / Fortuna (for Slim models), and FreeHDBoot (FHDB).
- **Game Loading:** Open PS2 Loader (OPL) over internal SATA HDD/SSD, SMB network shares, or MX4SIO SD adapters.
- **Display & Output:** Component cables, RGB SCART, OSSC/RetroTINK profiles, and GSM resolution forcing.

### PlayStation 3 (PS3)
- **Firmware Paths:** Full Custom Firmware (CFW — Evilnat) for compatible Fat/early Slim models vs. PS3HEN for late Slim and Super Slim consoles.
- **System Management:** webMAN MOD, multiMAN, IRISMAN, custom fan curves, and NEC/TOKIN / thermal paste maintenance notes.
- **PS1 & PS2 Backward Compatibility:** Hardware EE+GS (`CECHA`/`CECHB`), partial hardware (`CECHC`/`CECHE`), and `ps2_netemu` software config files.

### PlayStation Portable (PSP)
- **Custom Firmware:** Permanent cIPL / Infinity setups with ARK-4 or PRO-C2 across PSP-1000, 2000, and 3000 models.
- **Storage:** Memory Stick PRO Duo microSD adapters replacing proprietary media.
- **Workflows:** UMD dumping and managed ISO/CSO/CHD libraries.

### PlayStation Vita (PSV)
- **Homebrew:** HENkaku / Ensō custom firmware, VitaShell, and PKGj.
- **Storage:** SD2Vita microSD conversion in place of proprietary memory cards.
- **Backward Compatibility:** Adrenaline for native PSP/PS1 emulation on-device.

---

## Roadmap

The per-console guides (`PS1.md`, `PS2.md`, `PS3.md`, `PSP.md`, `PSV.md`) are the living documents — history, hardware, BIOS/firmware explained, emulator comparisons, disc formats, and preservation notes are expanded there first, with the [wiki](https://github.com/bAN0NYM0US/PumpkinSpiceLatte/wiki) as the quick reference and summary of each guide.

---

## Legal & Disclaimer

PumpkinSpiceLatte documents preservation of media you own — dumping, verifying, and organizing your own legally-owned discs and cards, and configuring the hardware and emulators to use them. It is an independent documentation project and is not affiliated with Sony Interactive Entertainment; PlayStation is a trademark of Sony. Respect applicable law in your jurisdiction.


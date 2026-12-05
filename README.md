# PumpkinSpiceLatte
PSL - PlayStationLegacy // PumpkinSpiceLatte
![PSL Banner](https://i.imgur.com/yBGsQrn.png)
# ☕ PumpkinSpiceLatte

> **P**lay**S**tation **L**egacy — Guides, tools, emulation, softmods, and preservation notes for PS1, PS2, PS3, PSP, and PS Vita.

[![PlayStation](https://img.shields.io/badge/PlayStation-Legacy%20Era-003791?style=flat-square&logo=playstation&logoColor=white)](https://www.playstation.com/)
[![Consoles](https://img.shields.io/badge/Systems-PS1%20%7C%20PS2%20%7C%20PS3%20%7C%20PSP%20%7C%20Vita-1F1F1F?style=flat-square)](#%EF%B8%8F-platform-coverage)
[![Emulation](https://img.shields.io/badge/Emulation-%26%20Real%20Hardware-D2691E?style=flat-square)](#%EF%B8%8F-emulation--preservation-stack)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@YOUR_CHANNEL)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/YOUR_INVITE_CODE)
[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue.svg?style=flat-square)](http://unlicense.org/)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Platform Coverage](#️-platform-coverage)
  - [PlayStation 1 (PSX / PSone)](#playstation-1-psx--psone)
  - [PlayStation 2 (PS2)](#playstation-2-ps2)
  - [PlayStation 3 (PS3)](#playstation-3-ps3)
  - [PlayStation Portable (PSP)](#playstation-portable-psp)
  - [PlayStation Vita (PS Vita / PSTV)](#playstation-vita-ps-vita--pstv)
- [Emulation & Preservation Stack](#️-emulation--preservation-stack)
- [Hardware Mods & Video Output](#-hardware-mods--video-output)
- [Save Management & Networking](#-save-management--networking)
- [Repository Structure](#-repository-structure)
- [Roadmap](#-roadmap)
- [Legal & Disclaimer](#️-legal--disclaimer)

---

## ✨ Overview

**PumpkinSpiceLatte** (**PSL**) is a centralized knowledge base and toolkit for keeping classic PlayStation hardware and libraries alive. Whether running original consoles on modern displays, loading backups from SD/SSD storage, or configuring cycle-accurate emulators on modern computers, this repository organizes setup guides, file formats, homebrew utilities, and best practices across five PlayStation generations.

---

## 🕹️ Platform Coverage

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
- **Custom Firmware:** Permanent cIPL / Infinity setups with ARK-4 or PRO-C2 across PSP-1000, 2000, 3

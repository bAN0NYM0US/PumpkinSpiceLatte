# PlayStation 3 (PS3) — short guide + custom firmware

![PS3](Assets/ps3.png)

Cell/RSX console (2006), Blu‑ray, HD gaming. Emulation = RPCS3; real hardware = CFW or HEN depending on model. This short guide covers versions, which hardware to buy, and how to install custom firmware.

## At a glance

| | |
| :--- | :--- |
| **Released** | Japan Nov 11, 2006 · NA Nov 17, 2006 · EU Mar 23, 2007 |
| **Media** | Blu‑ray, 2.5″ SATA HDD |
| **System software** | Updatable firmware (PUP file) — late line 4.8x–4.9x+ |
| **Emulator** | RPCS3 standalone (RetroArch RPCS3 core exists but standalone is primary) |
| **Real hardware mod** | CFW (Evilnat) on compatible models · PS3HEN on late models |

## OS / firmware versions

PS3 system software is a single updatable PUP. Milestones: 1.00 launch · 2.00 major update · 3.00 interface update · 3.55 (historically important for early CFW) · 4.00 · 4.82 (important late‑generation base) · 4.84–4.88 · 4.89 · 4.90 · 4.91 · 4.92 · 4.93. Firmware *types*: **OFW** (official), **CFW** (modified, e.g. Evilnat/Rebug/Ferrox — adds homebrew, Cobra payloads, debug/menu access), **HFW** (hybrid firmware enabling HEN on non‑CFW models), **DEX** (debug). Verify any PUP against Sony's official update documentation / the CFW project's published hashes before installing — never install a firmware meant for another model class (brick risk).

## Which PS3 to buy (model numbers matter)

Find the model on the label (back/bottom: `CECH…` + date code). The prefix letter/series decides everything:

| Model | Design | PS2 games? | CFW? | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **CECHA / CECHB** | Fat (launch) | **Full hardware BC** (EE+GS chip) | Yes | The collector's pick for PS2 BC — but ageing: NEC/TOKIN YLOD, needs refurb/maintenance (delid, capacitors, fresh thermal paste) |
| **CECHC / CECHE** | Fat | Partial (software `ps2_netemu` configs) | Yes | BC is incomplete; still Fat‑era maintenance |
| CECHG–Q | Later Fat | No | Yes | No BC advantage; prefer Slims instead |
| **CECH‑20xx / 21xx** | Slim (2009) | No (PS1 only) | Yes | **Best all‑rounder** overall |
| **CECH‑25xx** | Slim | No | **Yes** (all 25xx) | **Sweet spot:** CFW‑capable, later/cheaper motherboard than 20xx |
| CECH‑30xx | Slim (final) | No | **No — HEN only** | Last Slims lost CFW |
| CECH‑40xx / 42xx / 43xx | Super Slim (2012) | No | **No — HEN only** | Sliding disc lid; smallest/lightest |

**Most desired, in order:** (1) CECH‑25xx Slim for a reliable CFW machine, (2) CECHA/CECHB Fat *only if* you'll maintain/refurbish it and want real PS2 hardware BC, (3) any Slim/Super Slim if HEN is enough. Avoid “BC” marketing on CECHC/E unless the price reflects partial compatibility. All PS3s play PS1 discs; PS2 BC is Fat‑only, and only CECHA/B are full hardware.

## Emulation (RPCS3) — files you need

1. **RPCS3** — https://rpcs3.net/ (check the compatibility list wiki for your games)
2. **Official PS3 firmware PUP** you download yourself from Sony's support page (RPCS3 installs it in‑emulator) — firmware files you dump/download from Sony, never bundled here
3. **Game dumps you own** — folder dumps (`.elf`/SFB structure) or ISO, plus PKG/RAP for digital titles you own
4. A strong modern multi-core CPU (RPCS3 is CPU-hungry); check the Quickstart hardware notes

RetroArch's RPCS3 core exists (https://docs.libretro.com/library/rpcs3/) for unified libraries, but standalone RPCS3 is the primary, best‑supported path.

## Installing custom firmware (real hardware)

> Check your model first (table above). **Never flash CFW on CECH‑30xx or Super Slims** — those are HEN‑only. Back up saves/photos first; updating firmware is not perfectly reversible.

### Tools everyone uses

- **Evilnat CFW** — the current standard CFW (CEX/PEX, Cobra) — https://github.com/Evilnat-CFW
- **webMAN MOD** — system plugin: fan control, game launching, FTP/netISO — https://github.com/aldostools/webMAN-MOD
- **multiMAN / IRISMAN** — backup managers/game launchers (via webMAN MOD wiki links)
- **Apollo Save Tool** — save manager
- **PS3HEN + HFW** — for HEN‑only models (see ConsoleMods PS3 guide, Links)

### CFW path (CECHA/B/C/E, CECHG–Q, Slim 20xx/21xx/25xx)

1. Confirm model + current firmware (XMB → Settings → System Settings → System Information).
2. Download the **matching** Evilnat CFW PUP from the official project above and verify its published hash.
3. USB stick (FAT32) → `PS3/UPDATE/PS3UPDAT.PUP` in the root.
4. On the PS3: **Settings → System Update → Update via Storage Media** → install. Console reboots into CFW.
5. Install **webMAN MOD** `.pkg` from official releases (XMB → Package Manager → Install), enable its services, set your fan curve.
6. Optional: Apollo Save Tool and multiMAN/IRISMAN `.pkg`s the same way. Keep a USB backup of saves.

### HEN path (CECH‑30xx, Super Slim 40xx/42xx/43xx)

1. Install the current **HFW** (hybrid firmware) PUP via USB exactly as in step 3–4 above (download HFW from the official PS3HEN/ConsoleMods‑linked source; verify hash).
2. Connect to the internet, open the PS3 browser and run the PS3HEN exploit (official site linked from the ConsoleMods PS3:HEN guide).
3. HEN enables per‑boot — re‑run the exploit after each cold boot (or use the browser bookmark it installs).
4. Install webMAN MOD etc. as above. Do **not** attempt CFW PUPs on these models.

## Links

- RPCS3 — https://rpcs3.net/ · Quickstart — https://rpcs3.net/quickstart · Wiki — https://wiki.rpcs3.net/
- Evilnat CFW — https://github.com/Evilnat-CFW · webMAN MOD — https://github.com/aldostools/webMAN-MOD
- PS3 Dev Wiki (models/firmware/PUP) — https://www.psdevwiki.com/ps3/ · SKU models — https://www.psdevwiki.com/ps3/SKU_Models
- ConsoleMods PS3 guides (CFW/HEN walkthroughs) — https://consolemods.org/wiki/PS3
- Sony official firmware — https://www.playstation.com/support/hardware/ps3/system-software/
- All‑in‑one file lists — GitHub Release `all-in-one-v1` on this repo

---

*Short guide. The full pre‑simplification guide remains in this repo's git history. Review draft — CFW instructions to be simplified further after review.*

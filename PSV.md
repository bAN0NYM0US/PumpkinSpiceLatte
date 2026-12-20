# PlayStation Vita (PSV) — short guide + custom firmware

![PSV](Assets/psv.png)

Sony's second handheld (2011). OLED/LCD models, proprietary cartridges + memory cards. Emulation = Vita3K; real hardware = HENkaku/Enso. Short guide: versions, which model to buy, and how to install custom firmware.

## At a glance

| | |
| :--- | :--- |
| **Released** | Japan Dec 17, 2011 · NA/EU Feb 22, 2012 |
| **Media** | Vita game cards, proprietary memory card (or SD2Vita microSD) |
| **System software** | Updatable — final official **3.74** |
| **Emulator** | Vita3K standalone |
| **Real hardware mod** | HENkaku (≤3.60 direct) · h‑encore² (3.65–3.74) · Ensō (permanent, 3.60/3.65 path) |

## OS / firmware versions

| Firmware | Note |
| :--- | :--- |
| 1.00–1.03 | Launch era |
| 3.18 | Widely encountered homebrew‑era firmware |
| **3.60** | **HENkaku sweet spot** — browser‑exploit install; Ensō permanent version targets 3.60/3.65 |
| **3.65** | Ensō permanent install supported; h‑encore² starts here |
| 3.68 | Later revision (h‑encore² path) |
| 3.73 | Late official |
| **3.74** | **Final official release** (still hackable via h‑encore²) |

Check yours: **Settings → System → System Information**. Any Vita/PSTV up to 3.74 is hackable — the path differs by firmware, below.

## Which Vita to buy (model numbers matter)

Model is printed as `PCH‑…` on the back/label:

| Model | Display | Storage | Charging | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **PCH‑1000** | **OLED** (better blacks/colours) | Proprietary card required | Proprietary cable | **Desired for the screen.** 3G variant is PCH‑1100 (same OLED + 3G/GPS) |
| **PCH‑2000** | LCD (Slim) | **1 GB internal** + card slot | Micro‑USB | Slimmer/lighter, longer battery, cheaper — desired for everyday carry; needs SD2Vita for real storage |
| **PlayStation TV (VTE‑1000)** | TV out up to 1080i | No internal | AC adapter | Cheap way into the library on a TV; no touchscreen/rear pad |

**Most desired:** PCH‑1000 if you care about the OLED and will use SD2Vita (proprietary cards are expensive and small); PCH‑2000 if you want light/cheap/USB charging and don't mind LCD. Either is fully hackable — firmware version (≤3.74) matters more than model for CFW. All models: 512 MB RAM, 960×544.

## Emulation (Vita3K) — files you need

1. **Vita3K** — https://vita3k.org/ (Quickstart: https://vita3k.org/quickstart · Compatibility: https://vita3k.org/compatibility.html)
2. **PS Vita firmware** — Vita3K's installer downloads/installs the official firmware package for you (Titanium/3.60‑era packages are the usual pick; follow the Quickstart)
3. **Game dumps you own** (Vita3K‑compatible formats per its docs) + **Vita3K‑specific jar/fixes** per title from the compatibility list
4. A reasonably modern CPU/GPU — Vita3K is still experimental; check the compat list before assuming a game runs

There is no RetroArch Vita core worth using for Vita games — Vita3K standalone is the path. (RetroArch *on a hacked Vita* is for PS1/PSP/retro systems via Adrenaline/cores — see below.)

## Installing custom firmware (real hardware)

### Tools everyone uses

- **HENkaku** — https://henkaku.xyz/ (3.60 browser exploit)
- **h‑encore²** — https://github.com/TheOfficialFloW/h-encore-2 (3.65–3.74, temporary per boot)
- **Ensō** — https://enso.henkaku.xyz/ · https://github.com/TheOfficialFloW/enso (permanent install for the 3.60/3.65 path)
- **VitaShell** — file manager + `.vpk` installer — https://github.com/TheOfficialFloW/VitaShell
- **SD2Vita** plugin — microSD as `ux0:` (replaces proprietary cards)
- **PKGj** — storefront homebrew — https://github.com/blastrock/pkgj/releases (use only with content you own/have rights to)
- **NoNpDrm** plugin — https://github.com/TheOfficialFloW/NoNpDrm · **Adrenaline** — native PSP/PS1 on‑device

### Path A — firmware 3.60 (simplest, permanent‑ready)

1. Connect to Wi‑Fi. Open the Vita browser → **henkaku.xyz** → *Install* (the Vita reboots; **HENkaku** bubble appears).
2. Open it once — **molecularShell/VitaShell** installs. Keep this browser page bookmarked; HENkaku re‑activates per boot from it.
3. Optional permanent: install **Ensō** (enso.henkaku.xyz) with HENkaku active → permanent modified boot. (Ensō targets 3.60/3.65.)
4. Install **VitaShell** official release `.vpk` (link above): copy to Vita via USB/FTP, open in molecularShell, tap the `.vpk` → *Install*.
5. Optional storage upgrade: **SD2Vita** — format microSD, copy the plugin + `storage_config.txt` per the plugin guide, reboot into the bigger `ux0:`.
6. Optional: **Adrenaline** for PSP/PS1 ISO/PBP playback; **PKGj**/NoNpDrm per their guides, only for content you have rights to.

### Path B — firmware 3.65–3.74 (h‑encore²)

1. Follow **h‑encore²** (link above): it installs via the browser/demo‑save method for 3.65–3.74 and gives a temporary HENkaku environment per boot (re‑run its bubble to re‑activate after restart).
2. Install **VitaShell** `.vpk` as in A4.
3. For permanent Ensō on 3.65: use **update365** (https://github.com/TheOfficialFloW/update365) from the h‑encore² environment to reach the Ensō‑capable 3.65 path, then Ensō as in A3. (On 3.68+ the temporary route is the normal one — permanent means updating/downgrading to the 3.65 path via update365.)
4. SD2Vita / Adrenaline / PKGj as in A5–A6.

> Never update past 3.74 (there is nothing past it — Sony's final is 3.74, but don't take system updates blindly on a hacked unit if a newer one ever appears). Back up `ux0:` (saves + VitaShell folder) before SD2Vita moves storage.

## Links

- HENkaku — https://henkaku.xyz/ · Ensō — https://enso.henkaku.xyz/ · h‑encore² — https://github.com/TheOfficialFloW/h-encore-2
- VitaShell — https://github.com/TheOfficialFloW/VitaShell/releases · update365 — https://github.com/TheOfficialFloW/update365
- PKGj — https://github.com/blastrock/pkgj/releases · NoNpDrm — https://github.com/TheOfficialFloW/NoNpDrm
- Vita3K — https://vita3k.org/ · Quickstart — https://vita3k.org/quickstart · Compatibility — https://vita3k.org/compatibility.html
- PS Vita Dev Wiki (models/firmware) — https://www.psdevwiki.com/vita/ · SKUs — https://www.psdevwiki.com/vita/SKU_Models
- Sony official firmware — https://www.playstation.com/en-ca/support/hardware/psvita/system-software/
- All‑in‑one file lists — GitHub Release `all-in-one-v1` on this repo

---

*Short guide. The full pre‑simplification guide remains in this repo's git history. Review draft — CFW instructions to be simplified further after review.*

<div align="center">

# CS:GO Legacy Skin Changer

**Bring modular Valorant 3D weapon skins, animated kill banners, CS:GO skins, gloves, agents, 82 CS2 charms, and CS2 audio to CS:GO Legacy 1.38.8.1.**

[![Platform](https://img.shields.io/badge/platform-Windows%20x86-0078D6?logo=windows)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases)
[![Game](https://img.shields.io/badge/CS%3AGO-1.38.8.1%20(legacy)-F7A31C)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](https://github.com/quynhtien1977/csgo-legacy-assistant)
[![Release](https://img.shields.io/github/v/release/quynhtien1977/csgo-legacy-assistant)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/quynhtien1977/csgo-legacy-assistant/total)](https://github.com/quynhtien1977/csgo-legacy-assistant/releases)

[Tiếng Việt](README.vi.md) · [Downloads](https://github.com/quynhtien1977/csgo-legacy-assistant/releases) · [Changelog](CHANGELOG.md) · [Full Showcase](SHOWCASE.md)

<img src="images/kill-banners.png" alt="Kill banner styles across the Valorant bundles" width="820">

</div>

> [!WARNING]
> Designed strictly for **CS:GO Legacy 1.38.8.1 offline matches or private servers launched with `-insecure`**.
> Never inject into VAC-secured servers. Using third-party DLL mods on official servers violates Valve's Terms of Service and can result in a permanent account ban. You use this tool at your own risk.

## Contents

- [Choose an edition](#choose-an-edition)
- [Features](#features)
- [In-game showcase](#in-game-showcase)
- [Install and play](#install-and-play)
- [In-game controls](#in-game-controls)
- [Troubleshooting](#troubleshooting)

---

## Choose an edition

| Edition / Package | What is included | Formats |
| --- | --- | --- |
| **CS:GO + Valorant AIO** | Complete **CS:GO Skin Changer** (weapons, knives, gloves, agents), **all 8 Valorant 3D skin packs**, **82 CS2 3D charms**, and **CS2 audio** for knives, grenades, and C4. | `Setup.exe` & portable `.zip` |
| **CS:GO Skin Changer** | CS:GO weapon & knife skins, gloves, agents, and preview icons. Uses original CS:GO audio on a clean install. | Portable `.zip` |
| **CS2 Audio Addon** *(optional)* | Adds CS2 3D audio for 21 knives, grenades, and C4 to **CS:GO Skin Changer**. | Addon `.zip` |
| **CS2 Charms Addon** *(optional)* | Adds all **82 CS2 3D charms** and inventory preview icons to **CS:GO Skin Changer**. | Addon `.zip` |
| **Valorant AIO** | Standalone Valorant experience: **all 8 modular Valorant packs** with 3D viewmodels, chromas, VFX, sound sets, kill banners, and finishers. | Portable `.zip` |
| **Valorant Single-Skin** | Single-skin export per Valorant pack: **Standalone** (includes loader + DLL) or **Addon** (drops into any Valorant-capable folder). | Standalone / Addon `.zip` |

> [!TIP]
> **Plug-and-play `mods/<skin_id>/` discovery:** **CS:GO + Valorant AIO**, **Valorant AIO**, and **Valorant Standalone** scan every folder inside `mods/` at launch. Extract any extra Valorant **Addon** into the same folder as `loader.exe` to use all packs together right away.

---

## Features

### 1. Valorant 3D Skin Packs (`mods/<skin_id>/`)

All eight bundles run in parallel during a match so each gun keeps its own model, audio set, kill banner, and finisher:

| Weapon Slot | Included Valorant Packs | Highlights |
| --- | --- | --- |
| **AK-47** | **Champions 2021 Vandal**, **Gaia's Vengeance Vandal**, **Champions 2023 Vandal** | Native Source MDL viewmodels, color-matched muzzle flash, 4 chroma variants on Gaia, full sound sets & finishers |
| **AWP** | **Prelude to Chaos Operator**, **Ion Operator** | Spinning energy core & Ion orb VFX, crisp bolt/inspect timing, custom muzzle flash & animated kill banners |
| **M4A1-S / M4A4** | **Champions 2024 Phantom** | Supports both **M4A1-S** and **M4A4** rigs, rotating turbine core VFX, stage evolution banner (`K1`–`K6`) |
| **Desert Eagle** | **Singularity Sheriff** | Rotating void singularity core VFX, 4 chroma variants (synced banner/muzzle colors), 6-tier kill audio & finisher |
| **Knife** | **Onimaru Kunitsuna** | Custom katana 3D viewmodel, inspect & draw sound pack, custom slash/stab audio |

- **Per-round randomization & defaults:** Enable **Random** per weapon slot or toggle **Random All** (cycle-through shuffle-bag without back-to-back repeats) with a configurable **CS:GO Default %** chance (25% default).
- **Sound & anti-overlap engine:** Choose **Shot Only** or **Full Skin** (`fire`, `reload`, `draw`, `inspect`, bolt). Switching weapons cancels stale inspect/reload foley cleanly while keeping shot tails and kill sounds intact.
- **On-disk Kill Banners & Finishers:** 6-tier animated HUD streaks with headshot overlays and round-end finishers (set per weapon or auto-matched to your final kill).

### 2. CS:GO Skin Changer *(AIO & CS:GO Skin Changer)*

<img src="images/menu-weapons_gun.jpg" alt="CS:GO Skin Changer weapon tab with live preview icons" width="760">

- **34 weapons (1,147 skins) & 19 knives (35 finishes):** Filtered strictly to authentic skins supported by CS:GO Legacy 1.38.8.1, applied seamlessly via `FrameStageNotify` (works offline and in LAN `-insecure` sessions).
- **Live previews, custom IDs & knife sync:** Browse preview icons directly in the overlay (`P`), search or enter any custom Paint Kit ID, automatically remap viewmodel sequences so custom knives inspect/stab cleanly, and show matching knife killfeed icons.
- **Gloves & Agents (CT / T):** Renders custom `CEconWearable` gloves built around CS:GO's `Bip01*` skeleton so both CS:GO and Valorant 3D weapons fit without clipping, pairs CT/T Agents with matching first-person sleeves, and supports per-round randomization across weapons, knives, gloves, and agents.

### 3. 82 CS2 3D Charms & CS2 Audio *(built into AIO · optional Addons for CS:GO Skin Changer)*

- **Full 82/82 CS2 Charms (`charms/`):** All 5 Valve collections (*Missing Link*, *Small Arms*, *Missing Link Community*, *Dr. Boom*, *Major Trophy / Sticker Slab*), loaded on-demand with Panorama inventory icons.
- **240 Hz pendulum physics & live map lighting:** 2-joint spherical pendulum reacts to movement, mouse look, recoil, weapon draws, and inspects without 64-tick jitter, shaded with real-time 6-directional map lighting (`IDirect3DDevice9`) and mipmapped anisotropic filtering.
- **5 CS2 anchor zones per weapon:** Mount charms at **Muzzle**, **Front / Slide**, **Mid Body**, **Scope / Rail**, or **Rear Stock** on all 34 guns (auto-shifts on USP-S / M4A1-S when the silencer is detached), with collection filters, fine X/Y/scale offsets, and per-round randomization.
- **3D Stereo CS2 Audio (`sounds/cs2_knives/`):** Clip-synced CS2 sounds for **21 knives** and **6 grenade types** (HE, Flashbang, Smoke, Molotov, Incendiary, Decoy) plus 3D `IEngineSoundServer003` world events (HE deep bass explosions, Smoke bloom & fade `SmokeGrenade.Clear`, distinct Molotov vs Incendiary fire, player burn sizzle, grenade metal bounces, C4 draw/pickup/10s site countdowns & layered explosion).

---

## In-game showcase

Recorded offline using **CS:GO + Valorant AIO**. Every Valorant model and banner applies equally to **Valorant AIO**, while weapon/glove/agent captures also apply to **CS:GO Skin Changer** (with optional addons for CS2 charms & audio).

| Loader (`all_skins`) | Weapon & Skin Menu (`P`) |
| --- | --- |
| <img src="images/allskin_loader_injected.png" alt="Compact launcher injected into CS:GO" width="410"> | <img src="images/menu-valorant-chroma_variants.jpg" alt="Valorant skin and chroma selector in overlay menu" width="410"> |

| Gaia Vandal · Chroma Swatch & Inspect | Ion Operator · 3D Core & VFX |
| --- | --- |
| <img src="images/gaia-vandal.gif" alt="Inspecting Gaia Vandal and switching chromas" width="410"> | <img src="images/capture-ion-operator.jpg" alt="Ion Operator 3D model and blue orb core" width="410"> |

| Agent Sleeves Synced to Gloves | 240 Hz CS2 Charms on Weapons |
| --- | --- |
| <img src="images/menu-agents.jpg" alt="CT and T Agent selection menu" width="410"> | <img src="images/change-charm-cs2.gif" alt="Selecting a CS2 charm and previewing on a weapon" width="410"> |

[**Open the Full Gallery (`SHOWCASE.md`)**](SHOWCASE.md) — view all 8 Valorant 3D models, all 6 `K1`–`K6` kill banner sequences, knife/glove/agent GIFs, and every menu screen.

---

## Install and play

1. Download the latest build from **[Releases](https://github.com/quynhtien1977/csgo-legacy-assistant/releases/latest)**:
   - Run **`CSGO-Valorant-SkinChanger-AIO-Setup-<ver>.exe`** (installs per-user into `%LOCALAPPDATA%`, no admin prompt, preserves `config.json` across upgrades, includes Start Menu shortcuts & uninstaller), **OR** extract any **`.zip`** into its own empty folder.
   - Keep `loader.exe`, `module.dll`, and the supplied resource folders (`mods/`, `charms/`, `sounds/`, `skins/`) side by side in the same directory.
2. Launch **CS:GO Legacy 1.38.8.1** with **`-insecure`** and load an offline match or private LAN server.
3. Run **`loader.exe`** → click **INJECT** (run as Administrator if Windows blocks injection).
4. Press **`P`** inside the game to open the configuration menu. Changes apply immediately; click **Lưu cấu hình** to save to `config.json`.

### Installing Optional Addons

Extract any addon `.zip` directly into the folder that already contains `loader.exe` (restart/re-inject if the game already had the module loaded):

- **`CSGO-SkinChanger-CS2-Audio-Addon-v<ver>.zip`** → adds `sounds/cs2_knives/` to **CS:GO Skin Changer** (toggle on/off anytime with **Âm thanh dao / bom / C4 CS2** in the `P` menu).
- **`CSGO-SkinChanger-CS2-Charms-Addon-v<ver>.zip`** → adds `charms/` and inventory preview icons to **CS:GO Skin Changer** (opens the **Charm CS2** tab in menu `P`).
- **`Valorant-<Skin>-Addon-v<ver>.zip`** → adds `mods/<skin_id>/` to **CS:GO + Valorant AIO**, **Valorant AIO**, or **Valorant Standalone**.

---

## In-game controls

| Key | Action |
| --- | --- |
| `P` | Open / close the in-game menu (`Esc` also closes) |
| `F6` | Toggle Valorant mod weapon sounds, kill sounds & finishers |
| `F7` | Preview Kill Banner HUD (`K1` → `K6`) for the held weapon |
| `F8` | Toggle CS:GO Skin Changer (in AIO & CS:GO Skin Changer) |
| `F9` | Save overlay screenshot as JPEG into `csgo/screenshots/` |
| `END` | Safely unload `module.dll` from CS:GO |

---

## Troubleshooting

| Issue | Solution |
| --- | --- |
| **INJECT fails** | Run `loader.exe` as **Administrator**, verify CS:GO is 32-bit Legacy `1.38.8.1` launched with `-insecure`, and check Windows Defender / AV exclusions. |
| **Missing Valorant skins / charms / icons** | Confirm `mods/`, `charms/`, `sounds/cs2_knives/`, or `skins/icons/` sit right next to `loader.exe` and `module.dll` (not nested one folder deeper). |
| **Crash or unexpected behavior** | Click **Xem log** in `loader.exe` to open `module_log.txt` (next to `module.dll`) and check the last initialization lines. |
| **Upgrading from an older release** | Close CS:GO completely before running the new `loader.exe` / `module.dll` so shared memory (`CSGO_Assistant_Config_v14`) initializes cleanly; `config.json` settings migrate automatically. |

# CS:GO Legacy Skin Changer

[Tiếng Việt](README.vi.md) · [Downloads](https://github.com/quynhtien1977/csgo-legacy-assistant/releases) · [Changelog](CHANGELOG.md) · [Full showcase](SHOWCASE.md)

Customize weapons, knives, gloves, and agents in **CS:GO Legacy 1.38.8.1**. Choose classic CS:GO skins, Valorant weapon packs with animated kill banners, or both.

Use with CS:GO Legacy offline or on a private server started with `-insecure`.

## Choose an edition

| Edition | What you get |
| --- | --- |
| **CS:GO + Valorant AIO** | CS:GO skins and all eight Valorant packs. Includes 82 CS2 charms and CS2 sounds for knives, grenades, and C4. Available as Setup or a portable ZIP. |
| **CS:GO Skin Changer** | CS:GO gun and knife skins, gloves, agents, and preview icons. Uses original CS:GO audio on a fresh install. **CS2 Audio** and **CS2 Charms** are separate, optional ZIPs. |
| **Valorant AIO** | All eight Valorant packs with 3D models, available chromas, sound effects, kill banners, and finishers where supported. |
| **Valorant Standalone / Addon** | A Standalone runs with just one included skin. An Addon adds that skin to an existing Valorant-capable edition. |

Valorant packs load from `mods/<skin_id>/`. Choose skins by weapon and use per-round randomization if you want to cycle through them. Models, chromas, and effects vary by pack.

## In-game showcase

Recorded in an offline match using **CS:GO + Valorant AIO**.

| Gaia Vandal chromas | Ion Operator |
| --- | --- |
| <img src="images/gaia-vandal.gif" alt="Inspecting Gaia Vandal and switching chromas" width="410"> | <img src="images/capture-ion-operator.jpg" alt="Ion Operator model and its blue core" width="410"> |

| Valorant skin selector | Champions 2024 kill banner |
| --- | --- |
| <img src="images/menu-valorant-chroma_variants.jpg" alt="Valorant skin menu with chroma swatches" width="410"> | <img src="images/capture-champions-2024-banner.jpg" alt="Champions 2024 kill banner in a match" width="410"> |

| Agents and sleeves | CS2 charm |
| --- | --- |
| <img src="images/menu-agents.jpg" alt="Agent options for CT and T" width="410"> | <img src="images/change-charm-cs2.gif" alt="Selecting and viewing a CS2 charm" width="410"> |

[See all eight skins, six kill-banner sequences, and more CS:GO clips](SHOWCASE.md).

## Install and play

1. Use the Setup for your edition, or extract its portable ZIP to an empty folder. Leave `loader.exe` and `module.dll` beside the folders supplied in the package.
2. Start CS:GO Legacy 1.38.8.1 with `-insecure` and load an offline match.
3. Open `loader.exe` and select **INJECT**. Press **P** in game to open the menu. Use **Lưu cấu hình** to save your settings.

### Optional downloads

Extract an Addon into the folder containing `loader.exe`. Restart the mod if it was already running.

- **CS2 Audio Addon** adds `sounds/cs2_knives/` to CS:GO Skin Changer. In the menu, use **Âm thanh dao / bom / C4 CS2** to switch between CS2 and original CS:GO sounds.
- **CS2 Charms Addon** adds `charms/` and its preview icons. Select a charm in the **Charm CS2** tab.
- **Valorant skin Addon** adds `mods/<skin_id>/` to CS:GO + Valorant AIO, Valorant AIO, or a Valorant Standalone.

To test the base package on its own, extract it to an empty folder. Extracting over an existing install preserves any addons already there.

### In-game controls

| Key | Action |
| --- | --- |
| `P` | Open or close the menu |
| `F6` | Toggle Valorant mod sounds and kill sounds in Valorant-capable editions |
| `F7` | Preview the kill banner for the selected weapon |
| `F8` | Toggle the CS:GO Skin Changer in supported editions |
| `F9` | Save a menu screenshot to `csgo/screenshots/` |
| `End` | Unload the mod |

If an asset does not appear, check that its folder is at the same level as `loader.exe`. For a startup error, use **Xem log** in the launcher to open `module_log.txt`.

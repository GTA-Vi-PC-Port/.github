<div align="center">

# Grand Theft Auto VI — PC Port

### LeonidaPC · an unofficial Windows port

**The full Leonida experience on PC: native mouse and keyboard, unlocked frame rate, ultrawide support and mods. No Rockstar launcher, no online.**

![Status](https://img.shields.io/badge/status-beta-f2a900?style=flat-square)
![Version](https://img.shields.io/badge/version-0.9.0-beta-1c1c1c?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-DX12%20%C2%B7%20Vulkan-4a8c5a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)
![Downloads](https://img.shields.io/github/downloads/gta-vi-pc-port/LeonidaPC/total?style=flat-square)

<p align="center">
  <img width="739" height="415" alt="image" src="https://github.com/user-attachments/assets/1f1986bb-5041-4c7b-bca1-2bbbb365a349" />
  <br>
  <sub><i>Vice City, 60+ FPS, ultrawide 3440×1440 — build 0.9.0-beta</i></sub>
</p>

<p align="center">
<a href="https://github.com/gta-vi-pc-port/LeonidaPC/releases/latest">
  <img src="https://img.shields.io/badge/Download%20build-black?style=for-the-badge&logo=github" width="300" alt="Download" style="max-width:100%;">
</a>
</p>

</div>

---

> [!IMPORTANT]
> **This is an unofficial fan port.** It is not affiliated with Rockstar Games, Take-Two Interactive or Valve. It contains no game assets, bypasses no DRM and is not intended for GTA Online. You need a legally purchased copy of the game.
>
> **Single-player only.** Multiplayer, GTA Online and any networked modes are not supported and never will be.

> [!WARNING]
> **Status: beta.** The port works, but it is not perfect. Back up your saves before your first launch. See [Known Limitations](#known-limitations) for the current list.

---

## Table of Contents

- [What This Is](#what-this-is)
- [Requirements](#requirements)
- [Installation](#installation)
- [Features](#features)
- [Controls](#controls)
- [Graphics Settings](#graphics-settings)
- [Known Limitations](#known-limitations)
- [Performance](#performance)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [How to Help](#how-to-help)
- [Changelog](#changelog)

---

## What This Is

GTA VI launched as a console exclusive — and it is staying there. This project is an independent compatibility layer that runs the game on Windows with native input, flexible graphics settings and mod support. No streaming, no console emulation: just the renderer and input moved onto PC architecture.

The project grew out of a modding community tired of waiting for an official port. We don't promise "better than PS5" — we promise **playable, honest and open**: all code on GitHub, every limitation documented, every build checksummed.

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2+ |
| CPU | 6 cores / 12 threads (Ryzen 5 3600 / i5-10400) | 8+ cores (Ryzen 7 5800X3D / i7-12700K) |
| GPU | 8 GB VRAM, DX12 (RTX 3060 / RX 6600) | 12+ GB VRAM (RTX 4070 / RX 7800 XT) |
| RAM | 16 GB | 32 GB |
| Storage | ~150 GB SSD | NVMe SSD |
| Other | Legally purchased copy of GTA VI (console) + access to assets | — |

> [!NOTE]
> The port **does not include** game files. It runs on top of your legal copy. Asset extraction instructions are in the [wiki](../../wiki).

## Installation

1. Download the latest build from the [Releases](../../releases) page.  
2. Verify the SHA256 against `checksums.txt` in the release.  
3. Extract to a separate folder (not `Program Files`).  
4. Run `LeonidaPC.exe` as administrator.  
5. Point it at your game data folder on first launch.  
6. Play. Settings are saved to `%APPDATA%\LeonidaPC\`.

> [!TIP]
> Upgrading from a previous version? Don't delete the `config/` folder — that's where your graphics presets and keybinds live.

## Features

| Feature | Hotkey | What it does |
|---|---|---|
| Settings menu | `Insert` | Overlay for graphics, input and diagnostics |
| FPS unlock | `F1` | Removes the frame cap (30/60/120/∞) |
| Ultrawide fix | `F2` | Correct 21:9 / 32:9 proportions, no stretching |
| DLSS / FSR / XeSS | `F3` | Upscaling, switchable on the fly |
| Graphics presets | `F4` | Low / Medium / High / Ultra / Custom |
| Free camera | `F10` | Detach from the character (for screenshots) |
| Hide HUD | `F11` | Clean frame for photo mode |
| FOV | slider | `60`–`120°` |
| Mouse sensitivity | slider | `0.1`–`10.0`, separate for ADS |
| Key rebinding | — | Full rebind, gamepad included |
| Mod manager | — | Load `.pak` mods, control load order |
| Logs and diagnostics | `F12` | Export a report for issues |

<sub>Tags — **`experimental`**: may be unstable · **`save`**: writes to saves · **`comfort`**: accessibility, changes nothing in balance. All `experimental` options ship off by default.</sub>

## Controls

`Insert` — menu · `End` — reset settings · `F1`–`F12` — functions above, all rebindable · arrow keys and `Enter` — navigate without a mouse

> [!TIP]
> **"Comfort" preset:** FOV `95°`, sensitivity `2.4`, DLSS Quality, `120 FPS` cap, ultrawide fix on. Removes the stretching and the "soggy" mouse feel while keeping the original mission timing and physics intact.

> [!WARNING]
> **Do not enable `Unlock All` or `Skip Mission` on a first playthrough.** They break story progression and can invalidate a save for future patches. Use a separate profile for experiments.

## Graphics Settings

| Setting | Range | Default |
|---|---|---|
| Resolution | any, including ultrawide | native |
| FPS cap | 30 / 60 / 120 / 144 / ∞ | 120 |
| Upscaling | Off / DLSS / FSR / XeSS | DLSS Quality |
| Shadows | Low–Ultra | High |
| Reflections | Low–Ultra | High |
| Draw distance | 50–150% | 100% |
| Motion blur | 0–100% | 30% |
| Vsync | On / Off | Off |

## Known Limitations

| Issue | Status | Workaround |
|---|---|---|
| Shadows flicker on AMD with FSR | known | Use FSR 3.1 or disable shadow ray tracing |
| HDR only works in windowed mode | known | Borderless + HDR in Windows settings |
| Longer loads on HDD | by design | SSD/NVMe is required for a comfortable experience |
| Some cutscenes stretched at 32:9 | known | Enable "Cinematic Fix" in the menu |
| Mods conflict on wrong load order | by design | Read `mods/README.md` |

## Performance

Reference numbers (1080p, High, DLSS Quality):

| GPU | Average FPS | 1% low |
|---|---|---|
| RTX 3060 | ~55 | ~42 |
| RTX 4070 | ~85 | ~68 |
| RX 7800 XT | ~80 | ~63 |

> [!NOTE]
> Numbers are averaged across the community. Your mileage will vary with CPU, drivers and game version. Post your own benchmarks in [Discussions](../../discussions) — we update the table.

## FAQ

<details>
<summary>Is this legal?</summary>
The port contains no game assets and bypasses no protection. You use your own legal copy. That said, distributing modified game files may violate Rockstar's EULA — make your own call and take your own risk.
</details>

<details>
<summary>Will there be multiplayer / GTA Online?</summary>
No. Not now, not ever. The port is strictly for the single-player campaign.
</details>

<details>
<summary>Does it work on Steam Deck / Linux?</summary>
No. Windows only. Proton changes memory layout and the DX12 layer, and this build does not handle that.
</details>

<details>
<summary>Will anti-cheat ban me?</summary>
There is no anti-cheat in single-player. We never connect to Rockstar servers. Your account is not affected.
</details>

<details>
<summary>Windows Defender flags the exe.</summary>
The port injects into the game process and hooks the renderer — heuristics don't like that. Every release ships with a SHA256 and full source. Add an exclusion if you trust it — or don't. That's a reasonable call.
</details>

<details>
<summary>The port stopped working after a game update.</summary>
Patches move memory offsets. Check [Releases](../../releases) for a build matching your game version. If there isn't one, watch the issue tracker.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| "Process not found" | The game must be running with a save loaded. Launch the game first, then the port. |
| Black screen on startup | Disable HDR or launch in windowed mode. |
| Mouse feels "soggy" | Set sensitivity to `2.4` and disable "Enhance pointer precision" in Windows. |
| Crash when loading a mod | Check load order and the `.pak` version. Logs are in `%APPDATA%\LeonidaPC\logs\`. |

## How to Help

- **Bug reports:** [Issues](../../issues) — include your exact game version, port build, GPU/driver and reproduction steps.  
- **Benchmarks:** [Discussions](../../discussions) — the table is maintained by the community.  
- **Code:** PRs welcome. See `CONTRIBUTING.md`.  
- **Translations:** README and UI via `locales/`.

## Changelog

**0.9.0-beta** — 2026-11-20 — first public beta. Native input, FPS unlock, DLSS/FSR/XeSS, ultrawide fix, mod manager. All `experimental` options ship off by default.

---

<div align="center">

**Built by the community, for the community.**

<sub>Unofficial fan project. Not affiliated with Rockstar Games, Take-Two Interactive or Valve. Grand Theft Auto VI and all related names and assets belong to their respective owners. Modifying a running game carries some risk of crashes and save corruption — back up first, use at your own risk. MIT licensed.</sub>

</div>

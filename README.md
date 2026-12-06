<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="MINI ISAAC — TI-83 Premium CE roguelike" src="docs/assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Release](https://img.shields.io/github/v/release/wk0t/ti-isaac-ce?style=flat-square&labelColor=0d1117&color=ef4444)](https://github.com/wk0t/ti-isaac-ce/releases/latest)
[![Target](https://img.shields.io/badge/target-TI--83%20Premium%20CE-0d1117?style=flat-square&labelColor=0d1117&color=f59e0b)](https://github.com/wk0t/ti-isaac-ce/releases/latest)
[![Arch](https://img.shields.io/badge/arch-eZ80%20%C2%B7%20C%2FCEdev-0d1117?style=flat-square&labelColor=0d1117&color=38bdf8)](#build-from-source)
[![Sprites](https://img.shields.io/badge/sprites-82%20original%20PNG-0d1117?style=flat-square&labelColor=0d1117&color=a78bfa)](#original-pixel-art-showcase)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e)](LICENSE)

<p>
  <a href="#original-pixel-art-showcase">Sprites</a> &nbsp;&middot;&nbsp;
  <a href="#features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#install">Install</a> &nbsp;&middot;&nbsp;
  <a href="#controls">Controls</a> &nbsp;&middot;&nbsp;
  <a href="#build-from-source">Build</a> &nbsp;&middot;&nbsp;
  <a href="#saves--version-upgrades">Saves</a> &nbsp;&middot;&nbsp;
  <a href="#release-history">Changelog</a>
</p>

</div>

---

Action roguelike inspired by *The Binding of Isaac*, written in **C** for the **TI-83 Premium CE** (`eZ80`) with the **CEdev** toolchain. Unofficial fan-game: all engine code and all **82 pixel-art sprites** (`16×16`) are original.

## Original Pixel-Art Showcase

*Rendered directly from `src/gfx/*.png` (generated from `tools/sprites_art.py`):*

| Playable Characters | Bosses &amp; Enemies | v1.1 Obstacles | Sample Passive Items |
| :---: | :---: | :---: | :---: |
| <img src="src/gfx/isaac_0.png" width="32" alt="Isaac"/> <img src="src/gfx/magda_0.png" width="32" alt="Magda"/> <img src="src/gfx/caine_0.png" width="32" alt="Cain"/> <img src="src/gfx/lazare_0.png" width="32" alt="Lazarus"/> | <img src="src/gfx/monstro_0.png" width="36" alt="Monstro"/> <img src="src/gfx/maman_0.png" width="36" alt="Mom"/> <img src="src/gfx/gaper_0.png" width="32" alt="Gaper"/> <img src="src/gfx/gaper_c.png" width="32" alt="Champion Gaper"/> <img src="src/gfx/fly_0.png" width="28" alt="Fly"/> <img src="src/gfx/horf.png" width="32" alt="Horf"/> | <img src="src/gfx/rock.png" width="30" alt="Rock"/> <img src="src/gfx/rock2.png" width="30" alt="Cracked Rock"/> <img src="src/gfx/pit.png" width="30" alt="Pit"/> <img src="src/gfx/block.png" width="30" alt="Block"/> <img src="src/gfx/poop.png" width="30" alt="Poop"/> <img src="src/gfx/cactus.png" width="30" alt="Cactus"/> <img src="src/gfx/bones.png" width="30" alt="Bones"/> <img src="src/gfx/spike.png" width="30" alt="Spike"/> | <img src="src/gfx/it_blood.png" width="28" alt="Blood"/> <img src="src/gfx/it_homing.png" width="28" alt="Homing"/> <img src="src/gfx/it_poison.png" width="28" alt="Poison"/> <img src="src/gfx/it_demon.png" width="28" alt="Demon"/> <img src="src/gfx/it_mush.png" width="28" alt="Mushroom"/> <img src="src/gfx/it_compass.png" width="28" alt="Compass"/> |
| <sub>Isaac &middot; Magda &middot; Cain &middot; Lazarus</sub> | <sub>Monstro &middot; Mom &middot; Gaper &middot; Champ &middot; Fly &middot; Horf</sub> | <sub>Tears cross pits/spikes; bombs clear rocks, poop, fire, cactus &amp; bones</sub> | <sub>24 total passive items + pickups &amp; HUD</sub> |

## Features

| System | Details |
| :--- | :--- |
| **Procedural Dungeons** | Random floors, **12 room patterns**, floor-specific obstacle pools, secret rooms, shops (coins), and treasure rooms (keys) |
| **Combat &amp; Bosses** | **Monstro**, **Mom**, varied enemies (Gaper, Fly, Horf, Pooter), and tougher recolored **champions** with guaranteed drops |
| **Characters** | 4 playable unlockable characters: **Isaac**, **Magda**, **Cain**, and **Lazarus** (revives once per floor) |
| **Items &amp; Deals** | **24 passive items** (damage, range, piercing tears, homing, poison...), rechargeable active **TELE** item, and **Devil Deals** on early floors |
| **Modifiers &amp; Pickups** | Floor curses (darkness, haste), silver coins (`5`), soul hearts, bombs, keys |
| **Obstacles (v1.1)** | Cracked rock, pit, masonry block, poop (1/8 coin chance), cactus (contact damage), bone pile, spikes, fire |
| **Persistence (v1.2)** | **3 save slots** (`ISAACSV1..3` appvars), archived to flash on every save — resume runs across resets &amp; upgrades |
| **Diagnostics** | Built-in self-test triggered with `[Y=]` (`f(x)`) on the title screen |

## Install

1. Download **`ISAAC.8xp`** from the [**latest release**](https://github.com/wk0t/ti-isaac-ce/releases/latest).
2. Transfer `ISAAC.8xp` to your TI-83 Premium CE using **TI-Connect CE** or **TiLP** (OS 5.x; overwrite the old file to upgrade).
3. Launch **`prgmISAAC`** (via your ASM launcher / `prgm` menu).

## Controls

| Key | Action |
| :--- | :--- |
| **D-Pad** | Move |
| **`2` / `4` / `6` / `8`** | Shoot in the corresponding direction (down / left / right / up) |
| **`[MODE]`** | Toggle floor map, then stats page (`HP`, `DMG`, `SPD`, `RATE`, items) |
| **`[ENTER]`** | Resume the run from the map / stats screen |
| **`[Y=]` (`Yequ`)** | Run built-in self-test *(title screen only)* |

## Build from Source

Requires the [**CEdev**](https://github.com/CE-Programming/toolchain) toolchain (`convimg` + `make`) and Python 3 (for sprite generation from `tools/sprites_art.py`):

```bash
cd tools && python -X utf8 make_gfx.py
cd ../src/gfx && convimg.exe
cd ../.. && make   # outputs bin/ISAAC.8xp
```

### Source Layout

```text
src/
  main.c         Entrypoint, menus, loop
  gen.c / .h     Procedural floor & room pattern generator
  play.c / .h    Gameplay, combat, items, collisions
  save.c / .h    Flash-archived AppVar persistence (ISAACSV1..3)
  rng.c / .h     Deterministic PRNG
  selftest.c     Built-in title-screen diagnostic runner
  palette.h      256-color palette definition
  types.h        Core data structures
  gfx/           82 generated 16x16 PNG sprites & convimg config
tools/
  sprites_art.py Original pixel-art definitions
  make_gfx.py    Exports PNG sprites from sprites_art.py
```

## Saves & Version Upgrades

> [!TIP]
> Since **v1.2**, `ISAACSV1`, `ISAACSV2`, and `ISAACSV3` AppVars are **archived to flash on every save** (room transition, teleport, floor change, quit) with tolerant size reading and an append-only version byte. Your runs survive RAM resets and upgrades (`v1.0 → v1.1 → v1.2+`). **Do not delete `ISAACSV1..3` manually** — that is the only thing that erases a save.

## Release History

- [**v1.2**](https://github.com/wk0t/ti-isaac-ce/releases/tag/v1.2) — Flash-archived saves on every save point, tolerant AppVar sizing, append-only version byte (`v1.0`/`v1.1` saves compatible).
- [**v1.1**](https://github.com/wk0t/ti-isaac-ce/releases/tag/v1.1) — 6 new obstacles, 12 room patterns, floor-specific pools, reworked rock/spike/fire sprites.
- [**v1.0**](https://github.com/wk0t/ti-isaac-ce/releases/tag/v1.0) — Initial release: 4 characters, 24 passive items, TELE active item, bosses, champions, curses, 2-page map/stats, self-test.

## License

[MIT](LICENSE). Unofficial fan project, not affiliated with Nicalis or Edmund McMillen.

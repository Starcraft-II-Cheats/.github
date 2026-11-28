<!-- ===== README Design Studio theme header (crimson) ===== -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/aec6d3539c3f12e0fca533aa.gif" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/1fe4595c1f150cf5a35bfe45.gif" />
    <img alt="StarCraft II Hero Banner" src="https://designreadme.top/assets/1fe4595c1f150cf5a35bfe45.gif" width="100%" />
  </picture>
</p>

<div align="center">

# StarCraft II Cheats

**Unit ESP · Resource Overlay · Build Order Helper · Map Overlay · Timer Tracker**

<p>
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fad87f69f8735231e06e9547.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/ab3759163b363af50e448b5d.png" />
      <img alt="Download StarCraft II Cheats" src="https://designreadme.top/assets/ab3759163b363af50e448b5d.png" width="202" height="59" />
    </picture>
  </a>
</p>

</div>

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Introduction

**StarCraft II Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Unit ESP, Resource Overlay, Build Order Helper, Map Overlay and Timer Tracker in a single process, with a module list that can be trimmed per session.

StarCraft II is a real-time strategy game with asymmetric factions, fast build orders and competitive multiplayer. Players balance economy, tech and army.

The overlay is designed around the actual decision points in StarCraft II. Build orders and timings require practice. Army control is demanding. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Unit ESP can hide the rest; a player preparing for Campaign can load a profile that keeps Resource Overlay, Build Order Helper and Map Overlay on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module--hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting--diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the StarCraft II window.
4. Launch StarCraft II and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Campaign or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 × 1080 | 2560 × 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\StarCraft-II\profiles`.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Unit ESP

**Summary:** Unit outlines with health, stance and order hints.

Unit ESP draws friendly and enemy units with colour-coded outlines, health bars and stance hints. The module can filter by unit type and highlight units that are out of formation or low on health. It is designed for large battles where individual units are easy to lose in the visual noise.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 300 metres; the drawing range |
| `unit_filter` | all, infantry, cavalry or siege; the tracked types |
| `show_stance` | on or off; adds a stance hint |

**Scenarios**
- Finding a low-health unit during a battle on The Map.
- Checking enemy cavalry before a flank on The Map.

**Limits**
- Only shows units the client is already aware of; it does not reveal units outside the local session.

**Pairs with:** Map Overlay, Stats Panel  
**Default hotkey:** `F1`

### 2. Resource Overlay

**Summary:** Income, supply and stockpile estimates in one panel.

Resource Overlay summarises income, supply and stockpiles in a compact panel. The module can show the time to the next upgrade or unit and highlight resource bottlenecks. It is intended to support build-order decisions without replacing the game's own economy screen.

| Parameter | What it changes |
|---|---|
| `resource_filter` | gold, food, wood or supply; the tracked resources |
| `show_income` | on or off; adds an income estimate |
| `alert_threshold` | 0 to 1000; highlights low stockpiles |

**Scenarios**
- Checking supply before a push on Main Base.
- Planning the next upgrade on Main Base.

**Limits**
- Estimates are based on the local client's visible economy and may lag after a drop.

**Pairs with:** Build Order Helper, Timer Tracker  
**Default hotkey:** `F2`

### 3. Build Order Helper

**Summary:** Timings, supply and tech notes for the opening.

Build Order Helper stores opening build orders with timings, supply counts and tech milestones. The panel highlights the next step and warns when a timing is missed. It is a practice and planning aid: every action remains manual.

| Parameter | What it changes |
|---|---|
| `build_slots` | 1 to 10; the number of saved build orders |
| `show_timings` | on or off; adds target timings |
| `alert_lead` | 0 to 30 seconds; how early the next step is highlighted |

**Scenarios**
- Practising a fast expansion on Natural Expansion.
- Checking a tech timing before a push on Natural Expansion.

**Limits**
- Build orders are user-authored and may not fit every matchup or patch.

**Pairs with:** Resource Overlay, Timer Tracker  
**Default hotkey:** `F3`

### 4. Map Overlay

**Summary:** Terrain, chokepoints and vision in a live map.

Map Overlay draws a live map with terrain, chokepoints and vision coverage. The map can be zoomed and filtered to show only the current theatre, and it highlights gaps in vision. It is intended to support map control and scouting decisions.

| Parameter | What it changes |
|---|---|
| `zoom` | 1.0 to 3.0; scales the map |
| `show_vision` | on or off; draws vision coverage |
| `marker_limit` | 1 to 30; the number of manual markers |

**Scenarios**
- Checking a chokepoint before a push on Resource Nodes.
- Finding a gap in vision around Resource Nodes.

**Limits**
- Vision data is limited to the local client's view; it does not reveal hidden enemy units.

**Pairs with:** Unit ESP, Timer Tracker  
**Default hotkey:** `F4`

### 5. Timer Tracker

**Summary:** Upgrade, spawn and objective timers in one panel.

Timer Tracker records upgrade, spawn and objective timers and displays the remaining time in a compact panel. Timers can be grouped by category and highlighted when they are about to expire. The module is designed to support timing pushes and defences.

| Parameter | What it changes |
|---|---|
| `tracked_slots` | upgrades, spawns or objectives; the categories shown |
| `alert_threshold` | 0 to 30 seconds; highlights timers about to expire |
| `panel_position` | top, bottom or side; where the panel sits |

**Scenarios**
- Timing a push after an upgrade on Watchtowers.
- Checking an objective spawn before a fight on Watchtowers.

**Limits**
- Timers are estimates based on observed events and may differ on custom settings.

**Pairs with:** Resource Overlay, Map Overlay  
**Default hotkey:** `F5`

### 6. Stats Panel

**Summary:** Army value, losses and efficiency in a compact panel.

Stats Panel collects army value, losses and efficiency into a compact panel. The module can compare the current engagement with a previous one and highlight the largest gap. It is intended for post-fight analysis and for quick checks during a match.

| Parameter | What it changes |
|---|---|
| `stat_filter` | army, losses, economy or efficiency; the tracked categories |
| `compare_fight` | on or off; compares with a previous fight |
| `panel_position` | top, side or bottom; where the panel sits |

**Scenarios**
- Checking army value before a fight on Enemy Base.
- Reviewing losses after a failed push on Enemy Base.

**Limits**
- Stats are derived from the local client and may differ from the official match summary.

**Pairs with:** Unit ESP, Resource Overlay  
**Default hotkey:** `F6`

### 7. Hotkey Panel

**Summary:** Control groups, camera and build hotkeys in one reference.

Hotkey Panel displays the current control groups, camera bindings and build hotkeys in a compact reference. The panel can be filtered by category and pinned to the edge of the screen. It is intended to reduce the time spent opening the settings menu during a match.

| Parameter | What it changes |
|---|---|
| `category_filter` | groups, camera or build; the bindings shown |
| `panel_position` | top, side or bottom; where the panel sits |
| `opacity` | 10 to 100 percent; panel transparency |

**Scenarios**
- Checking a control group before a flank on The Map.
- Reviewing camera bindings before a new match on The Map.

**Limits**
- The panel only displays bindings; it does not change the game's controls.

**Pairs with:** Build Order Helper, Config Panel  
**Default hotkey:** `F7`

### 8. Config Panel

**Summary:** Profiles, hotkeys and per-faction settings in one menu.

The config panel stores named profiles, lets you rebind hotkeys, adjust panel opacity and export or import settings as JSON. Profiles can be tied to a faction or matchup so the overlay switches automatically when you change sides. This keeps the interface consistent across a long campaign.

| Parameter | What it changes |
|---|---|
| `profile_slots` | 1 to 20; the number of saved profiles |
| `opacity` | 10 to 100 percent; overlay transparency |
| `panic_key` | any key; instantly hides every module |

**Scenarios**
- Switching from a campaign profile to a multiplayer profile on Main Base.
- Exporting a working config to a teammate before a match.

**Limits**
- Profiles are stored locally; they are not synced to a cloud account.

**Pairs with:** Unit ESP, Map Overlay  
**Default hotkey:** `INSERT`

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Unit ESP | World | `F1` | Unit outlines with health, stance and order hints. |
| Resource Overlay | Reference | `F2` | Income, supply and stockpile estimates in one panel. |
| Build Order Helper | Reference | `F3` | Timings, supply and tech notes for the opening. |
| Map Overlay | World | `F4` | Terrain, chokepoints and vision in a live map. |
| Timer Tracker | Reference | `F5` | Upgrade, spawn and objective timers in one panel. |
| Stats Panel | Reference | `F6` | Army value, losses and efficiency in a compact panel. |
| Hotkey Panel | System | `F7` | Control groups, camera and build hotkeys in one reference. |
| Config Panel | System | `INSERT` | Profiles, hotkeys and per-faction settings in one menu. |

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\StarCraft-II` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main StarCraft II modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Campaign** | story. Modules: Unit ESP, Resource Overlay, Build Order Helper. |
| **Versus** | ranked. Modules: Unit ESP, Resource Overlay, Build Order Helper, Map Overlay. |
| **Co-op** | commanders. Modules: Unit ESP, Resource Overlay, Build Order Helper, Map Overlay, Timer Tracker. |
| **Arcade** | custom maps. Modules: Unit ESP, Resource Overlay, Build Order Helper. |

Map coverage includes The Map, Main Base, Natural Expansion, Resource Nodes, Watchtowers and Enemy Base. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

StarCraft II is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Terran** | Unit ESP, Resource Overlay | Keeps Unit ESP and Resource Overlay visible for the role's core decisions. |
| **Zerg** | Resource Overlay, Build Order Helper | Keeps Resource Overlay and Build Order Helper visible for the role's core decisions. |
| **Protoss** | Build Order Helper, Map Overlay | Keeps Build Order Helper and Map Overlay visible for the role's core decisions. |

### Terminology used in this document

- **supply** — the unit cap
- **mineral** — a resource
- **vespene** — a gas resource
- **build order** — a starting plan
- **expansion** — a new base
- **unit** — a military piece
- **tech tree** — the upgrade path
- **APM** — actions per minute

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\StarCraft-II\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is StarCraft II Cheats?**

It is a Windows desktop overlay that adds optional information panels to StarCraft II. The panel includes Unit ESP, Resource Overlay, Build Order Helper, Map Overlay and Timer Tracker, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user's AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is `END` by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\StarCraft-II\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Changelog

- **v3.3 Stable** — refreshed module templates for StarCraft II, added per-mode profiles and aligned the radar editor with the current map list.
- **v3.3 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with unit esp, resource overlay and build order helper.

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## SEO Keywords

StarCraft II Cheats, cheats for StarCraft II, StarCraft II scripts, StarCraft II cheat panel, StarCraft II ESP, StarCraft II radar, StarCraft II overlay, StarCraft II Windows tool, StarCraft II admin panel, StarCraft II hotkey panel, StarCraft II config, StarCraft II tracker, SC2 Cheats, SC2 ESP, SC2 radar, StarCraft II Campaign, StarCraft II The Map, StarCraft II 2026

<!-- Section Divider -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7b133a8111ec0a2144a0b69f.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/161afd215413a1d3b4941073.png" />
    <img alt="Section Divider" src="https://designreadme.top/assets/161afd215413a1d3b4941073.png" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of StarCraft II, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.

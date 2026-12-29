<p align="center"><sub><a href="#tabs">Tabs</a> — <a href="#spec">Spec</a> — <a href="#run">Running it</a> — <a href="#words">Keywords</a></sub></p>

<h1>Satisfactory Menu Cheatz</h1>

[![Download Satisfactory Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Ratios, throughput and blueprints — the maths the game makes you do by hand.**

A utility menu for Satisfactory: production ratios, throughput calculators, blueprint overlays and resource mapping, drawn beside the game window with a tab per system.

<a id="spec"></a>
## Spec

| | |
|---|---|
| Build | utility menu for a sandbox game |
| Target | Satisfactory on Windows 10 / 11, 64-bit |
| Architecture | External menu — game process not modified |
| Executable | `Menu.exe` |
| Config | plain text in `config/` |
| Tabs | four, eight options each |
| Edition | 2026 |
| Status | Concept build |

Sandbox and factory games are arithmetic with graphics. A line that is one machine short runs at 87% and nobody notices for six hours. The menu computes ratios against the recipes in the build and shows the gap, so the fix is visible before the rebuild.

<a id="tabs"></a>
## Menu tabs

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Prediction for fast lateral movement, per weapon class
- Humanized micro-movement instead of a hard snap
- Instant disable key that overrides every tab at once
- Per-weapon aim profiles switched with a hotkey
- Hitbox priority — head, chest, nearest visible part
- Visibility check so the assist never engages through geometry
- Aim trace readout showing the last engagement inside the menu
- Maximum engagement distance in metres with a slider

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Distance markers in metres with a configurable cap
- Vehicle and emplacement markers by type
- Item rarity colours you define yourself
- Draw distance slider instead of one fixed range
- Grenade and utility markers with a fuse readout
- Skeleton distance scaling for long-range readability
- Name labels with team and enemy colour separation
- Off-screen direction arrows for threats behind you

</details>

<details>
<summary><b>⚙️ Production maths</b> — 8 options</summary>

- Overflow and backup warnings
- Per-factory profile slots
- Recipe ratio calculator per machine tier
- Throughput and bottleneck highlighting
- Fluid and gas ratio helpers
- Power draw and generation balance
- Module and beacon effect maths
- Belt and pipe saturation estimate

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Menu scale, opacity and theme controls
- Clean exit with no background process left behind
- Plain-text config files you can diff and back up
- Log viewer with severity filtering
- Panel repositioned per monitor and remembered
- Menu FPS counter with a toggle
- Font size and language hints for non-English Windows
- Config export and import as a single file

</details>

## What changed in 2026

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

<a id="run"></a>
## Running it

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Satisfactory and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

Extract outside Program Files, launch `Menu.exe` as Administrator, start the game, press the menu key, enable one tab at a time. Save the profile once it feels right — that is what makes the next session instant.

## Files

```text
satisfactory-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Needs

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## If it misbehaves

- **Menu does not open** → run as Administrator, check antivirus exclusions.
- **Overlay invisible** → start the menu before the game window exists.
- **Frames drop** → lower vision draw distance, disable skeletons.
- **Keys dead** → keep the game focused, check the hotkey editor for conflicts.
- **Settings lost** → the folder is read-only; move it somewhere you own.

<a id="words"></a>
## Keywords

satisfactory menu cheatz, satisfactory menu cheats, satisfactory cheat menu, satisfactory mod menu, satisfactory menu, satisfactory cheats, satisfactory hacks, satisfactory cheat panel, satisfactory cheat download, satisfactory menu download 2026, satisfactory cheats 2026, satisfactory ratio calculator, satisfactory ratio calculator download, satisfactory throughput helper, satisfactory throughput helper download, satisfactory blueprint overlay

satisfactory blueprint overlay download, satisfactory node esp, satisfactory node esp download, satisfactory map overlay, satisfactory map overlay download, satisfactory inventory helper, satisfactory inventory helper download, satisfactory trainer, satisfactory trainer download, satisfactory mod menu download, satisfactory cheat panel download, satisfactory external tool, satisfactory external tool download, satisfactory resource esp, satisfactory resource esp download, satisfactory cheat features

satisfactory menu tabs, satisfactory cheat overlay, satisfactory external overlay, satisfactory cheat config, satisfactory cheat profile, satisfactory menu settings, satisfactory cheat guide, satisfactory cheat setup, satisfactory cheat tutorial, satisfactory cheat not working, satisfactory cheat update, satisfactory cheat reddit, satisfactory cheat github, satisfactory cheat working, satisfactory menu cheatz download, satisfactory best cheats

satisfactory cheat pc, satisfactory cheat windows 10, satisfactory cheat windows 11, satisfactory cheat system requirements

[![Download Satisfactory Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<sub>Satisfactory Menu Cheatz · 2026</sub>

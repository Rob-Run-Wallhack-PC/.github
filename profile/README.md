<p align="center"><a href="#features">Features</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#use">Why Use It</a> · <a href="#install">Install</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">🎯 Rob Run Wallhack PC</h1>

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Rob_Run_Wallhack_PC-blue?style=for-the-badge" alt="Download Rob Run Wallhack PC" height="52"></a></p>

<p align="center"><b>Player positions through geometry — boxes, health and distance in studs.</b></p>
<p align="center"><sub>Rob Run · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

A wallhack build for Rob Run on Windows: player boxes, health, distance in studs and an explicit visibility state, with draw distance and marker count capped by default so the screen stays readable.

> **What this is:** Rob Run Wallhack PC — an external build for **Rob Run** on Windows, configured through plain text beside the executable, with every module as an independent toggle and nothing written outside its own folder.

| | |
|---|---|
| Product | Rob Run Wallhack PC |
| Type | External tool for Roblox |
| Game | Rob Run |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="features"></a>
## ✨ Key Features

Four tab groups, eight options each.

<details>
<summary><b>👁️ Player ESP</b> — 8 options</summary>

- Draw distance slider instead of one fixed range
- Per-element toggles — every marker is its own switch
- Box thickness, fill opacity and distance fade controls
- Name labels with team and enemy colour separation
- Last-known-position ghosts that fade after a few seconds
- Snaplines drawn from screen centre
- Minimal mode — two colours, boxes only, one hotkey
- Distance markers in studs with a configurable cap

</details>

<details>
<summary><b>🎨 Readability</b> — 8 options</summary>

- Marker scale locked to screen space
- Per-map colour overrides
- Height indicator for targets on a different floor
- Box thickness matched to engagement distance
- Distance fade so far markers stop competing
- Colour palette presets for colourblind players
- Occluded markers drawn differently from visible ones
- Label decluttering when two targets overlap

</details>

<details>
<summary><b>🗺️ Map intel</b> — 8 options</summary>

- Objective and pickup markers
- Distance banding so near threats read first
- Loot highlighting with per-category filters
- Minimal mode — boxes only, one hotkey
- Off-screen direction arrows
- Target grouping so a squad reads as one cluster
- Streamproof rendering
- Height readout for vertical maps

</details>

<details>
<summary><b>🎛️ Panel</b> — 8 options</summary>

- No account, no key, no subscription screen
- Clean exit with no background process
- Panel scale, opacity and theme controls
- Portable folder layout — move it, back it up, delete it
- Panic key that resets every tab to default
- Config export and import as a single file
- Hotkey editor with conflict detection
- Applied-module log so you can see what was active

</details>

---

<a id="overview"></a>
## 📖 Overview

The design premise is that a wallhack should answer one question per glance: where is the threat. Everything in the default layout serves that — boxes instead of filled models, distance in studs instead of an arbitrary unit, and a visibility state so an occluded target reads differently from a visible one.

The overlay is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is written into the Roblox client and no game file is replaced — which is why removal is a directory delete.

**Status:** concept build. Roblox updates its client frequently, so behaviour follows the current build rather than a fixed version, and a value a patch changes has to be re-checked in the config.

---

<a id="choose"></a>
## 🏆 Why Choose Rob Run Wallhack PC?

- ✅ **Every module is a toggle** — nothing is bundled into an opaque preset.
- ✅ **Plain-text config** — read it, diff it, back it up in an editor.
- ✅ **Saved profiles** — the layout is restored, not rebuilt.
- ✅ **Panic key** — one press resets every module.
- ✅ **No account, no key** — nothing to log into.
- ✅ **Clean removal** — one folder, no registry, no service.

| | Rob Run Wallhack PC | Generic script dump |
|---|---|---|
| Configurable values | Yes, in plain text | Hardcoded |
| Profiles | Yes | No |
| Panic key | Yes | Rarely |
| Removal | Delete the folder | Manual |

---

<a id="use"></a>
## 🎯 Why Use It?

- **You set it up once.** Save the profile and every later session restores the same layout.
- **You change playstyle.** A hotkey swaps profiles without a menu walk.
- **You tune by feel.** Every value is a real unit — pixels, milliseconds, studs — not an abstract slider.
- **You share a PC.** Profiles are per user, so two setups coexist in one folder.
- **Something breaks.** The panic key resets everything, and the config is one text edit from a known-good state.

---

<a id="install"></a>
## 📥 How to Install

```text
1. Use the Download button at the top of this page
2. Extract outside Program Files
3. Right-click Loader.exe -> Run as Administrator
4. Launch Roblox and join Rob Run
5. Press the menu key, enable one module, save the profile
```

- Not into Program Files — the loader writes to its own `config/`.
- Antivirus exclusions if the loader is flagged.
- Keep a default profile as an untouched baseline.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Loader does not open | Run as Administrator; add the folder to antivirus exclusions |
| Overlay not visible | Start the loader before Roblox |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after an update | A patch shifted values; check for a refreshed build |
| Game stutters with the panel open | Lower the overlay refresh rate |

---

<a id="faq"></a>
## ❓ FAQ

**Is this an aimbot?**
No. Nothing here moves your crosshair. It draws information and leaves every shot to you.

**Does it draw through walls?**
Yes — that is what a wallhack means. Each marker carries a visibility state so an occluded target looks different from a visible one.

**Does the overlay cost frames?**
It is a thin render pass. Draw distance and skeleton rendering are the two settings that cost the most.

**Why studs instead of metres?**
Roblox reports distance in studs, so the overlay uses the same unit as the game.

**Can I hide the overlay from a capture?**
Yes, there is a streamproof rendering option.

**How do I remove it?**
Delete the folder. Nothing is registered system-wide.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

rob-run-wallhack, rob-run-esp, rob-run-wallhack-pc, rob-run-esp-2026, rob-run-box-esp, rob-run-skeleton-esp, rob-run-player-esp, rob-run-radar

rob-run-wallhack-config, rob-run-esp-distance, rob-run-esp-guide, rob-run-wallhack-setup, rob-run-wallhack-not-working, rob-run-see-through-walls, best-rob-run-wallhack, rob-run-esp-download

---

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Rob_Run_Wallhack_PC-blue?style=for-the-badge" alt="Download Rob Run Wallhack PC" height="52"></a></p>

<p align="center"><sub>Rob Run Wallhack PC · 2026 edition</sub></p>

# Two Horizons

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-success.svg?logo=github)](https://halilogia.github.io/TwoHorizonsWallpaper/)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](package.json)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Three.js](https://img.shields.io/badge/Three.js-0.170-black?logo=three.js)](package.json)
[![esbuild](https://img.shields.io/badge/esbuild-0.24-FFCF00?logo=esbuild&logoColor=black)](package.json)

**A Wallpaper Engine web wallpaper built with Three.js featuring a ray-traced Schwarzschild black hole over two distinct 3D worlds.** Includes real gravitational light bending, a Keplerian accretion disk with Doppler beaming, and lensed background stars.

![Two Horizons - Aurum](preview.jpg)

---

## ✨ Worlds

Each world is its own standalone HTML page and Wallpaper Engine project:

- **Aurum (`index.html`)** — Amber black hole and accretion disk over wind-swept wheat, a lit farmhouse (with a dog on the porch), a pickup truck, a mirror-like horizon, shooting stars, and rising embers.
- **Viola (`viola.html`)** — Thin pale accretion disk and lensing arc over a lavender field stretching to the horizon with golden fireflies, a lone astronaut, out-of-focus foreground petals, and a bright distant haze.

![Two Horizons - Viola](preview-viola.jpg)

### Rendering & Performance

Each page is a single 3D world where the black hole is fixed in the sky and the camera moves with pointer input so grass, house, astronaut, and sky parallax naturally. The default configuration runs 240-step geodesic tracing at up to `1280 × 720` internal pixels and 60 FPS, capping physical render pixels independently of display size and DPR to keep HiDPI/4K GPU load bounded. Post-processing buffers recover at reduced resolution after a WebGL context reset.

---

## 🛠️ Tech Stack

- **3D & Shaders**: Three.js (`^0.170.0`), custom GLSL shaders (geodesic sky/black hole, wheat, flowers, embers, fireflies, post-processing bloom/tone-mapping/grain)
- **Bundler**: esbuild (`^0.24.0`, bundles `.glb` models as data URLs into standalone `file://`-compatible IIFEs)
- **Tooling**: Node.js dev server (`tools/serve.mjs`), PowerShell Wallpaper Engine deployer, Blender Copilot MCP scripts

---

## 🚀 Installation & Quick Start

### Install in Wallpaper Engine

```powershell
powershell -File tools/deploy-we.ps1
```

This installs both *Two Horizons - Aurum* and *Two Horizons - Viola* into Wallpaper Engine (click **Refresh** in Wallpaper Engine if they do not appear immediately).

To update an already-running wallpaper and restart Wallpaper Engine with the chosen world active:

```powershell
powershell -File tools/deploy-we.ps1 -Open aurum   # or: -Open viola
```

Alternatively, copy `project.json`, `index.html` (or `viola.html`), `dist/<page>-page.js`, and `preview.jpg` manually into `Steam\steamapps\common\wallpaper_engine\projects\myprojects\<name>`. `dist/` is committed so no build step is required.

### Open in Browser

Both `index.html` and `viola.html` work directly via `file://`, or launch a fullscreen Chrome window with:

```bat
interactive.bat
interactive.bat viola
```

---

## 🎮 Wallpaper Engine Options & Controls

- **Properties**: Quality (`Low` / `Medium` / `High`), FPS limit, Glow, Animation speed, Mouse parallax, Stars, Light rays, HUD, Mouse control (`Follow cursor` / `Drag` / `Off`).
- **Follow cursor** *(Wallpaper Engine default)*: Camera pans, drifts, and rises gently with cursor movement without requiring clicks.
- **Drag** *(browser default)*: Drag sideways to orbit, drag up to climb (Aurum: `ALT 1.9 m → 32 m`, lens `107 → 23 mm`); double-click resets.
- **Lens & Climb**: Mouse wheel or right-edge ruler (`23 – 107 mm`), plus `ArrowUp` / `ArrowDown` to climb.
- **HUD**: Displays title, telemetry (`ALT`, `HORIZON`, time, FPS, render scale), and lens ruler.

---

## 💻 Development & Verification

```bash
npm install
npm run build      # src/ -> dist/aurum-page.js + dist/viola-page.js
npm run serve      # http://127.0.0.1:8123 (index.html?q=medium&fps=30, viola.html)
```

- **Capture Frame**: `window.__capture()` returns a JPEG of the current frame.
- **Performance Comparison**: Save a previous bundle as `dist/perf-baseline.js` and open `/tools/performance-comparison.html?alt=2.75` (or `?alt=24`, add `&pacing=1` for live FPS pacing).
- **Interaction & Render Smoke Checks**: Open `/tools/interaction-regression.html?q=high` and `/tools/render-smoke.html?recovery=1` (supports `?view=close`, `?scene=viola`).
- **Headless Screenshots**: `tools/shot.sh out.png "t=30&alt=8" viola` (supports `q`, `t`, `alt`, `yaw`, `lens`, `cx`/`cy`, `hud=0`, `freeze=1`).

---

## 📂 Project Structure

```text
TwoHorizonsWallpaper/
├── index.html              # Aurum world entrypoint
├── viola.html              # Viola world entrypoint
├── project.json            # Wallpaper Engine project definition (Aurum)
├── interactive.bat         # Fullscreen Chrome launcher
├── src/
│   ├── app.js              # Shared engine, camera rig, post-processing & loop
│   ├── shaders.js          # GLSL shaders (black hole rays, foliage, particles, grade)
│   ├── aurum.js            # Aurum world configuration & scene setup
│   ├── viola.js            # Viola world configuration & scene setup
│   ├── aurum-page.js       # Aurum bundle entry
│   ├── viola-page.js       # Viola bundle entry
│   └── hud.js              # Title, telemetry & lens ruler HUD
├── assets/models/          # house.glb & truck.glb (embedded at build time)
├── dist/                   # Prebuilt standalone IIFE bundles
└── tools/                  # Dev server, deploy script, Blender scripts & regression pages
```

---

## 🙏 Inspiration & Reference

- **Original Concept & Visual Reference:** Inspired by **Bee ([@thtbee_](https://x.com/thtbee_))**'s *Two Black Hole Horizons* Three.js showcase ([X post](https://x.com/thtbee_/status/2113301369826464147)).

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.

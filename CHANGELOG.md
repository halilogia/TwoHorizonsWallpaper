# Changelog — Two Horizons

Format: Keep a Changelog · SemVer. Wallpaper Engine projects install by file copy, so bundles are rebuilt and committed per release.

## [1.0.0] — 2026-10-29

### Added
- `index.html` (Aurum) and `viola.html` (Viola) as fully independent worlds with separate bundles.
- `tools/deploy-we.ps1`: installs *Two Horizons - Aurum* and *Two Horizons - Viola*, restarts Wallpaper Engine so the new build actually loads.
- Lens ruler on the right edge (23–107 mm) and mouse wheel control, working on the desktop.
- `window.__capture()` JPEG frame grab used to produce `preview.jpg`; `__bench` synchronized CPU/GPU timing helper.
- Regression harnesses: `render-smoke.html`, `interaction-regression.html`, `performance-comparison.html`.

### Changed
- HUD is a pointer-transparent overlay; only the ruler takes input.
- Follow-cursor is the default mouse mode, because the host swallows clicks on the desktop.
- Physical render pixels are capped independently of display size and DPR.

### Fixed
- Intermittent black screen: NaN guard on interpolated grass blade width before fractional powers; bloom no longer amplifies NaN across the frame.
- Camera rig realigned to reference frames 020–028: framing, farmstead anchoring, yaw clamp, leanback pitch.
- Grass wedge frustum and ground boundaries in the wide-angle view.
- Post-processing buffers recreate at reduced resolution after a WebGL context reset.

### Removed
- Windmill from the Aurum scene (not present in the reference); model retained in `assets/`.

## [0.9.0] — 2026-09

### Added
- Schwarzschild geodesic tracing (240 steps at up to 1280×720 internal), Keplerian disk with Doppler beaming.
- Aurum scene: wheat, farmhouse, pickup, dog, embers, smoke.
- Viola scene: lavender field, fireflies, astronaut, petals.

## [0.8.0] — 2026-08

### Added
- Blender-authored `house.glb` and `truck.glb` via Blender Copilot's MCP bridge; embedded into the bundle as data URLs.
- Rim-lit silhouette shading for models; materials named `glass` glow.

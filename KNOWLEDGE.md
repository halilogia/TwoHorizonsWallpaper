# Knowledge — Two Horizons

Hard-won facts. Read before touching the renderer.

## Rendering

- **NaN is contagious.** A tiny negative value at an interpolated grass-blade edge raised to a fractional power produced NaN pixels; bloom then smeared them across the entire frame. Always clamp before `pow()`.
- **Render scale must be capped separately from DPR.** On 4K/HiDPI displays the canvas is enormous; geometry shader cost scales with pixels, so the internal budget is fixed by preset, not by display.
- **Context loss is normal on the desktop.** Wallpaper Engine pauses, GPUs reset. Buffers must be recreated at reduced resolution, and the world must survive several seconds of no frames without a time jump.
- **Frame limiter keeps leftover time.** Dropping fractional remainders silently rendered below the requested FPS.
- **`__bench` is not a pure GPU timestamp**; it includes CPU submission plus GPU completion. Compare like with like.

## Camera

- The black hole is a fixed world object; only the camera moves. That is what makes parallax between wheat, buildings and the disk correct.
- Altitude and focal length are coupled: climbing dollies the camera back and shortens the lens (Aurum 1.9 m → 32 m with 107 → 23 mm). Decoupling them breaks the reference framing.
- Yaw is clamped (±0.25 rad) — past that, the ground plane and field edges become visible geometry.

## Wallpaper Engine

- A plain file copy is **not** an update: WE ignores `openWallpaper` for an already running wallpaper. `deploy-we.ps1` restarts the app.
- Pointer *movement* is delivered to desktop wallpapers; *clicks* usually go to Explorer's desktop icons. Never make the default interaction click-dependent.
- The wheel works on the desktop and is the cheapest reliable input.
- Property definitions live in `project.json`; sliders must stay within the ranges the renderer actually accepts.
- `dist/` is committed so users never build. Cache-busting matters because WE caches aggressively.

## Assets

- `.glb` files are inlined as data URLs at build time — the installed wallpaper has no filesystem access.
- Materials named `glass` glow (windows, lamps). Everything else is a rim-lit silhouette; no textures.
- The dog and astronaut are primitive-built in code, not modelled.

## Workflow

- Reference frames in `reference_frames/` are the arbiter for framing changes; the `screenshots/` folder holds captures of the current build.
- `dist/perf-baseline.js` + `performance-comparison.html` is the only accepted way to claim a perf win.
- Verify with `render-smoke.html` before shipping; a black frame is the most common regression and it is silent.

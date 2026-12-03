# Roadmap — Two Horizons

Current release: **1.0.0** — two worlds (Aurum, Viola), stable 60 FPS on the default preset.

## Shipped

- [x] Schwarzschild geodesic black hole with Doppler-beamed accretion disk and lensed star field
- [x] Aurum: wheat field, farmhouse and pickup (Blender `.glb`), dog, embers, smoke, mirror horizon
- [x] Viola: lavender field, fireflies, astronaut, out-of-focus petals, far-ground haze
- [x] Split into two independent pages and two Wallpaper Engine projects
- [x] Camera rig measured against reference frames (ALT ↔ focal length coupling, dolly-back)
- [x] Quality presets, FPS limiter, pixel budget cap, WebGL context-loss recovery
- [x] HUD: title, telemetry, lens ruler; pointer-transparent overlay
- [x] `deploy-we.ps1` installs both wallpapers and restarts Wallpaper Engine

## Next

- [ ] **P1 — Frame-time headroom.** Profile the bloom chain on integrated GPUs; move the grade pass to half resolution where it is visually free.
- [ ] **P1 — Recovery confidence.** Extend `render-smoke.html` to repeated context losses and assert a non-black frame after each.
- [ ] **P2 — Quality autoscale.** Sample the first 120 frames and step the internal resolution down once if the frame budget is missed.
- [ ] **P2 — Audio-reactive hook.** Optional low-cost band analysis for ember/star intensity; off by default.
- [ ] **P3 — Third world.** Only after the camera rig is extracted into a reusable module; no page may duplicate rig math.
- [ ] **P3 — Property tour.** Ship a short in-HUD hint on first run explaining Follow cursor vs Drag.

## Explicitly deferred

- Post-processing DOF: the disc/petal bokeh is authored in-shader, a real DOF pass costs more than it returns.
- Multi-world fading inside one page: `startApp` supports it, but no shipped page uses it.
- Windmill model: present in `assets/` but removed from the scene — the reference has none.

## Definition of done for a change

1. `npm run build` clean, both bundles produce output.
2. `render-smoke.html` passes at `q=low` and `q=high` for the touched world.
3. No new per-frame allocation in the render loop; no unguarded fractional powers in GLSL.
4. `dist/` committed and cache-buster bumped where the host caches aggressively.

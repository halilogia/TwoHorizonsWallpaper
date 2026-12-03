# Architecture — Two Horizons

A Wallpaper Engine **web** wallpaper: two independent pages, one shared three.js engine.
No framework, no runtime dependencies beyond `three`; `esbuild` produces one self-contained IIFE per page.

## Layers

```
index.html  → dist/aurum-page.js  → src/aurum-page.js → src/aurum.js ─┐
viola.html  → dist/viola-page.js  → src/viola-page.js → src/viola.js ─┤
                                                                       ├→ src/app.js  (engine)
                                                                       ├→ src/shaders.js (GLSL)
                                                                       └→ src/hud.js  (overlay)
```

| File | Responsibility |
| --- | --- |
| `src/shaders.js` | Sky + Schwarzschild geodesic tracing, accretion disk, wheat, ground, flowers, fireflies, embers, grade |
| `src/app.js` | Camera rig, render loop, post-processing (bloom, tone map, grain), quality presets, Wallpaper Engine properties, context-loss recovery |
| `src/aurum.js` | Aurum world: config + `create(U)` — wheat, farmhouse, truck, dog, embers, smoke |
| `src/viola.js` | Viola world: config + `create(U)` — lavender field, fireflies, astronaut, petals |
| `src/*-page.js` | Three-line entry points. Separate bundles so Viola never ships the Aurum `.glb` data URLs |
| `src/hud.js` | Title, telemetry, lens ruler, optional scene menu. Pointer-transparent except the ruler |

## Key decisions

- **One world per page.** Bundles share `app.js` but are built separately; a page pays only for its own models and scene code.
- **Fixed black hole, moving camera.** The hole is world-space geometry, so parallax between grass, house/astronaut and disk is physically consistent.
- **Bounded pixel budget.** Internal render resolution is capped independently of display size and DPR; quality presets lower ray steps, density and bloom. Context reset recreates buffers at reduced scale.
- **Assets inlined.** `.glb` models are loaded with esbuild's `dataurl` loader, so the installed wallpaper needs no file access at run time.
- **Host-agnostic input.** Wallpaper Engine delivers pointer motion but usually swallows clicks, so *Follow cursor* is the default; drag and wheel are additive.
- **`dist/` is committed.** Users install by copying files, never by building.

## Build & verification

```
npm run build   # esbuild, chrome90 target, minified IIFE → dist/
npm run serve   # http://127.0.0.1:8123
```

Regression harnesses in `tools/` (render smoke, interaction sweep, A/B performance) run in a browser against the local server. CI (`.github/workflows/ci.yml`) gates the build and greps for leaked credentials.

## Constraints

- Modules stay under ~200 lines of documentation value; split by responsibility rather than growing a file.
- No speculative abstraction: a world is a config object plus `create(U)`.
- GLSL guards against NaN at interpolation edges (grass blade width, fractional powers) — NaN spreads through bloom across the whole frame.

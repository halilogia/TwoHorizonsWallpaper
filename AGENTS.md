# AGENTS.md — Two Horizons

Instructions for any agent (Claude, Codex, OpenCode, Antigravity) working in this repository.

## What this is

A Wallpaper Engine **web** wallpaper: two three.js pages, each a single self-contained IIFE in `dist/`.
`dist/` is committed. Users install by copying files — never make a change that requires them to build.

## Read before editing

| Task | Read first |
| --- | --- |
| Anything visual | `DESIGN.md`, then `reference_frames/` |
| Camera / framing | `src/app.js` rig section, `KNOWLEDGE.md` § Camera |
| Shader change | `src/shaders.js`, `KNOWLEDGE.md` § Rendering |
| Install / host behaviour | `KNOWLEDGE.md` § Wallpaper Engine |
| Release | `CHANGELOG.md`, `TASKS.md` |

## Hard rules

1. **Never break the two-page split.** Aurum must not pay for Viola's code, and neither bundle may import the other world.
2. **Guard GLSL before fractional powers.** A single NaN spreads through bloom over the whole frame. Clamp interpolated values.
3. **No click-dependent default interaction.** Wallpaper Engine swallows clicks on the desktop. Pointer motion and the wheel are the reliable inputs.
4. **No new per-frame allocation** in the render loop. Reuse vectors and buffers.
5. **Bump the cache-buster** in the page HTML when a shipped bundle changes; the host caches hard.
6. **Rebuild and commit `dist/`** with any `src/` change. A source-only commit is an incomplete change.
7. **Stay under ~200 lines of real logic per module.** Split by responsibility.
8. **No speculative abstraction.** A world is a config object plus `create(U)`.
9. **Do not invent reference framing.** `reference_frames/` and the reference video decide; measurements go in the commit message.
10. **No secrets in the repo.** CI greps for key prefixes and fails the build.

## Verification before you claim done

```bash
npm ci
npm run build                      # both bundles must emit
npm run serve                      # http://127.0.0.1:8123
```

Then open, with the server running:

- `/tools/render-smoke.html?recovery=1` — black-frame and context-loss check
- `/tools/render-smoke.html?scene=viola` — Viola shaders
- `/tools/interaction-regression.html?q=high` — zoom sweep both directions + drag/release

A performance claim requires `dist/perf-baseline.js` plus `/tools/performance-comparison.html`; no eyeballed numbers.

## Style

- Vanilla ES modules, no framework. Prefer plain functions and small objects over classes.
- Comments explain *why* (a measured constraint, a driver quirk), never *what*.
- Commit messages: `fix(aurum): …`, `feat(viola): …`, `perf(app): …` — scope is the module or world.
- Keep docs lean. New fact → replace an outdated line, don't append.

## Hafıza
- Oturum başında .agents/memory/MEMORY.md indeksini oku.

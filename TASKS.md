# Tasks — Two Horizons

Living checklist. One item = one verifiable change. Move finished work to `CHANGELOG.md`.

## Now

- [ ] Confirm both wallpapers install cleanly from a fresh clone (`tools/deploy-we.ps1`), including `preview.jpg` and `dist/*.js`.
- [ ] Re-capture `preview.jpg` and `preview-viola.jpg` from the current build; verify `__capture()` output matches the shipped framing.
- [ ] Run `render-smoke.html?recovery=1` at `q=low` and `q=high` for Aurum and `?scene=viola`; record any black frame.

## Next

- [ ] Profile the bloom chain on an integrated GPU; document the cost split in `KNOWLEDGE.md`.
- [ ] Extend smoke test to three consecutive context losses with a brightness assertion after each.
- [ ] Add a one-time HUD hint on first run explaining Follow cursor vs Drag.
- [ ] Decide whether `window.__capture()` stays in the shipped bundle or moves behind `diagnostics=1`.

## Housekeeping

- [ ] Remove `assets/models/windmill.glb` or document why it is kept (currently unused by any scene).
- [ ] Check `dist/` size budget: Aurum ≈ 777 KB, Viola ≈ 573 KB. Flag any growth above ~10% per release.
- [ ] Keep every `src/*.js` module under ~200 lines of real logic; split by responsibility, not by convenience.

## Blocked / unsure

- [ ] Quality autoscale on first 120 frames — needs a frame-time source that is trustworthy on the desktop host. `__bench` includes submission time, so it is not sufficient.
- [ ] Audio-reactive embers — depends on whether Wallpaper Engine exposes audio levels reliably in web wallpapers.

## Done this cycle

- [x] Split Aurum and Viola into independent pages and bundles.
- [x] NaN guard on grass blade width; black-screen regression removed.
- [x] Camera rig realigned to reference frames 020–028.
- [x] Install/update script that restarts Wallpaper Engine.

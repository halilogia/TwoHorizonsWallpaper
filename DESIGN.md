---
name: Two Horizons
version: 1.0.0
theme:
  mode: dark
  palette:
    canvas: "#050302"
    surface: "#0B0806"
    borderSubtle: "#2A2018"
    primaryAccent: "#F0A65A"
    textMain: "#FFF4E6"
    textMuted: "#9C8B7A"
    success: "#6FAE7A"
    danger: "#C0503A"
  viola:
    canvas: "#030208"
    primaryAccent: "#B9A6E8"
    textMain: "#F3EFFF"
typography:
  family:
    display: "'Cormorant Garamond', 'Iowan Old Style', 'Palatino Linotype', Georgia, serif"
    ui: "'JetBrains Mono', 'Cascadia Mono', Consolas, monospace"
  sizes:
    micro: 8px
    label: 9.5px
    body: 11px
    title: 34px
  numbers: tabular-nums
spacing:
  unit: 4px
  scale: [0, 4, 8, 12, 16, 24, 32, 40, 64]
radii:
  sm: 4px
  md: 8px
  lg: 12px
---

# Design Specification — TwoHorizonsWallpaper

The wallpaper *is* the interface. Everything drawn in DOM is a quiet annotation on top of a cinematic frame:
a title, a handful of telemetry figures, and a lens ruler. If an element does not help you read the world,
it does not exist.

## 1. Visual Atmosphere & Philosophy

**Cinematic still, not a dashboard.** The composition is a horizon: sky and disk above, land below, camera
low and steady. UI occupies the four corners and the right edge only, leaving the centre untouched.

**Two temperaments, one grammar.** Aurum is amber and warm — wheat, lamplight, embers, a black hole the colour
of a harvest sun. Viola is cool and pale — lavender, fireflies, a thin white disk. Same type, same spacing,
same restraint; only hue and subject change.

**Light is the only decoration.** No cards, no shadows stacking, no gradients used as styling. Glow belongs to
the render, never to a panel. Text sits directly on the frame with a soft dark shadow for legibility.

**Restraint reads as craft.** Hairline rules, generous negative space, uppercase micro-labels at wide tracking
against a serif title. The eye should find the title first, the horizon second, the numbers only if it looks.

**Motion is slow.** Drift, wind, embers, fireflies. Interface elements fade and lift over ~200 ms; nothing pops,
nothing bounces.

## 2. Component Guidelines

### Overlay root
Full-bleed, `pointer-events: none`, hidden until the first frame. Corner brackets at 22 px inset, 12 × 12,
1 px `borderSubtle` on two sides only. Brackets frame the image; they never enclose a control.

### Title block (top left, 40 / 38)
- Kicker: `TWO HORIZONS`, 9 px, tracking `.34em`, `textMuted`, 55% opacity.
- Title: serif 34 px, weight 400, `textMain`, line-height 1.15.
- Tagline: 9.5 px mono, tracking `.1em`, max width 190 px, 55% opacity. One sentence, never two.

### Telemetry (bottom left, 40 / 36)
Two rows of `LABEL value` pairs in mono 9.5 px, `white-space: pre`. Labels are `textMuted` at 50%;
values are `textMain`. Numbers use tabular figures so digits never jitter as values change.
`ALT`, `HORIZON` (`Rₛ` suffix at 0.75 em), `T`, `FPS`. No units spelled out.

### Lens ruler (right edge, 30 px wide zone, 40% height)
1 px vertical hairline fading at both ends, 8 px tick labels, a 9 px round thumb with a faint amber bloom.
The thumb is the only element that is interactive and the only element allowed a glow. It is the single place
where `primaryAccent` appears in the UI.

### Buttons / scene chips (only if a page ships 2+ worlds)
Mono 9 px uppercase, no fill, 1 px `borderSubtle`, radius `sm`. Hover = border lifts to `textMuted`.
Active = 1 px `primaryAccent` border, no fill. Never a solid accent button.

### States
Hover and focus change border and opacity only — no scale, no colour floods.
`danger` and `success` exist for diagnostics overlays (`diagnostics=1`) and are never used decoratively.

## 3. Do's & Don'ts

**Do**
- Compose for 16:9 first, then check 21:9 and 4:3; anchors live in percentages, insets are fixed px.
- Keep contrast at least 4.5:1 against the darkest area behind the text; re-check on both worlds.
- Let the centre of the frame stay empty.
- Use one accent per world and keep it out of body text.
- Verify a change against a real screenshot before calling it done.

**Don't**
- Don't add panels, cards, blurs, or drop shadows to hold text.
- Don't put UI in the centre, and never over the black hole's shadow.
- Don't animate layout properties; animate opacity and transform only.
- Don't introduce a new font, a new accent hue, or a second border weight.
- Don't let telemetry grow beyond two rows — if it needs three, it belongs in a diagnostic overlay.
- Don't ship a default interaction that requires a click; the host eats them.

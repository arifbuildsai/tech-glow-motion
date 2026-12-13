# HyperFrames composition contract (quick extract)

Full docs live in the `hyperframes-core` skill — load it if anything here is
unclear. This file lists only the rules that bit us in practice.

## Shape

Standalone single-file `index.html`: root `<div id="root"
data-composition-id="main" data-width="1920" data-height="1080"
data-duration="<N>">` directly in `<body>`, NO `<template>` wrapper.
Root CSS: `position:relative; width:100%; height:100%; overflow:hidden`.

One paused timeline: `const tl = gsap.timeline({paused:true}); …
window.__timelines["main"] = tl;` Render length = root `data-duration`.

## Lint rules that WILL bite

- Never tween a `.clip` with `autoAlpha`/`visibility`/opacity — animate its
  child wrapper instead (template uses `#sN-inner`).
- Never set a CSS `transform` on an element you also tween with GSAP — use
  `gsap.fromTo` so the tween owns both ends.
- Every `<audio>` needs an `id`; no `crossorigin` attribute on media.
- Named `font-family` needs an in-file `@font-face` pointing at a local file
  (ship `assets/fonts/space-grotesk.ttf` + `inter.ttf`).
- No `Math.random`, no `repeat: -1`, no clocks, no network at render time.
  For particle fields, precompute positions with a fixed seed list.
- Text below 28px is texture: mark it `data-layout-ignore`.
- Intentional off-canvas art (glow orbs): `data-layout-allow-overflow`.
- `.cap` is a flex container — flex items are per-element, so bare text plus
  `<b>` inside `.cap` loses the whitespace between them. Always wrap the
  caption phrase in one `<span>`.

## Beats ↔ timeline ↔ clips

- Scene: `<section id="sN" class="clip" data-start="X" data-duration="D">`
  with an inner `#sN-inner` wrapper that gets all entrance/exit tweens.
- Captions: separate `.clip` sections with `data-track-index="9"`, one per
  phrase, content `static` (framework shows/hides them; no tween needed).
- Timeline times are absolute video seconds — entrance tweens of scene N
  start at scene N's `data-start`.

## Validation loop

1. `npx hyperframes check` → must be 0 errors, 0 warnings.
2. `npx hyperframes snapshot --at <midpoints> --out .hyperframes/artifacts/frames`
   → eyeball the contact sheet (captions, overlaps, wire targets).
3. Fix, re-check, then `npx hyperframes render --output out/<slug>.mp4`.

# Tech Glow Style — the fixed look

This is the one and only style this skill produces. Source: AI Style Atlas #06
"Tech Glow Explainer" (Futurepedia). Do not deviate.

## Look

The polished AI / tech YouTube motion-graphics look:

- Base: deep navy-to-indigo `#0A0F2C` with darker vignette `#05071A`.
- Accent palette (fixed): electric blue `#3B6CFF`, cyan `#26C9D5`,
  magenta `#E14EFF`, warm ink text `#EAF0FF`, dim text `#8FA0C9`.
- Gradient headline type: `linear-gradient(92deg, #6EA8FF, #26C9D5, #E14EFF)`
  clipped to text (Space Grotesk 700, tight tracking, −0.03em).
- Cards: `rgba(12,18,48,0.88)` fill, 1px neon border in the accent color,
  outer glow `0 0 26px <accent 28%>`, inset glow, 18px radius.
- Bloom everywhere bright: blurred duplicates / box-shadow glows.
- Faint perspective grid floor rising from the bottom, masked upward.
- 2–3 huge blurred glow orbs drifting slowly; small glowing particles.
- Diagram grammar: icon-tile cards wired into node diagrams; light pulses
  race along the connectors; headline rises; numbers count.

## Motion vocabulary (the only verbs allowed)

- Cards/nodes pop in with `back.out(2.2–2.4)` overshoot from scale 0.6.
- Supporting text fades up 24–46px with `power3.out`, 0.3–0.5s.
- Light pulses: SVG circles tweened `attr: {cx, cy}` along straight connectors,
  ~0.4s each, staggered 0.3s for 2–3 pulses on the same wire.
- Highlight states: transition card border/boxShadow to the accent color.
- Error/emphasis: red `#FF3B5C` strike line scaling X from 0 (`power3.in`),
  ✕ badge scaling with `back.out(3)`, 4-frame jitter (`x: 8` yoyo repeat 3-4).
- Typing: sequential `tl.set(textContent.slice(0, i))` at ~0.055s/char.
- Whole-video ambience: orbs drift ±60–80px over full duration; slow camera
  push `scale 1.0 → 1.045` on `#root`, `transformOrigin 50% 46%`.
- Scene exits: child wrapper fades/scales (`opacity 0`, optional `scale 0.94`,
  `power2.in`, 0.3s) starting ~0.25s before the next scene's data-start.

## How it explains (structure of the argument)

One continuous dark stage. Diagram beats flow left-to-right as a pipeline:
source cards → transformation steps → destination node, with pulses carrying
meaning along wires. A question/input enters from the left, travels the
pipeline, and the answer emerges right. End on a big gradient payoff line +
one small check-chip. Captions carry the narration phrasing at bottom center.

## Type sizes (1920x1080)

- Hero headline 96–130px; giant title (RAG-style acronym) up to 300px.
- Node titles 38–40px (Space Grotesk 700).
- Node labels 24–26px uppercase, 0.18em tracking, cyan or magenta.
- Body/mini text 21–30px. Captions 40px, weight 600.
- Anything below 28px is texture — mark it `data-layout-ignore`.

## Checks that matter for this style

- Glows must never wash out text (contrast check must pass).
- Pulse dots must travel ON the wire path (cx/cy endpoints match the path).
- Grid lines converge toward one vanishing feel; grid stays below content.
- One style per video — no mixing in other atlas looks.

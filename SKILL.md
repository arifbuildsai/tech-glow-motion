---
name: Tech Glow Motion
description: >
  Make a short animated explainer video in the fixed Tech Glow style (navy
  space, electric blue/cyan/magenta neon cards, light pulses, gradient Space
  Grotesk type) on any topic the user gives. Voiceover is the user's: upload
  their own audio, or generate TTS with their own ElevenLabs API key and
  voice of their choice. Pipeline: topic → script → user's VO + word
  timings → HyperFrames composition synced to the words → check → snapshot
  review → MP4 render. The visual style is fixed and must not be changed or
  swapped; do not offer a style choice. Use whenever the user asks for an
  explainer video, a tech glow video, "make a video about X", or mentions
  this skill.
---

# Tech Glow Explainer

Produce one animated explainer MP4 (1920x1080) on the user's topic, always
in the Tech Glow style defined in `references/tech-glow-style.md`. The style
is fixed: never offer a style menu, never mix in another look. If the user
asks for a different style, explain this skill is locked to Tech Glow and
build anyway unless they insist.

## Duration — anything the user wants

Duration is a free parameter, not a fixed value. If the user doesn't state
one, ask once (or infer it from context) — typical ranges:

- **~15s** — social short / repo demo (one or two ideas).
- **30–60s** — the sweet spot (default when nothing else fits).
- **2–5 min** — full explainer. Use the multi-chapter pattern below; do not
  cram 5 minutes of script into one continuous build.

Sizing the script: ~2.3 words per second of speech (so 70 words ≈ 30s,
140 ≈ 60s, ~450 ≈ 3.5 min). For long videos, split the script into
**chapters** — groups of 6–10 beats, each with its own mini-arc
(setup → diagram → payoff) — and keep every scene's text density the same
as the short format.

Long-video pattern (60s+):

- Reuse the same background stage for the whole video (never restart it).
- Add a chapter kicker (e.g. "02 · RETRIEVER") at the top-left of each
  chapter's first scene; it exits with that scene.
- Between chapters, do a soft transition: the current scene's children exit
  (`opacity 0, power2.in`), the next chapter's title beats in — no hard cuts.
- Re-anchor the diagram grammar every chapter: input enters left, travels
  right, answer/payoff lands. Familiar rhythm, new content.
- For very long videos (>90s) consider a subtle progress marker (thin
  gradient bar across the bottom, growing with the timeline — deterministic,
  driven by the same timeline).

## Pipeline (do all steps, in order)

1. **Topic & script.** Write a VO script sized to the target duration
   (~2.3 words per second; see "Duration" above). Short, declarative
   sentences. Show the script to the user before any audio work if the topic
   or angle is ambiguous; otherwise proceed.
2. **Voiceover (the user's voice).** Ask once which route they want:
   - **Upload their own audio** (any voice, any TTS service, any language):
     receive the file, save it as `assets/vo.mp3` (convert if needed). Then
     get word timings by transcribing it (see `references/vo-timing.md`).
   - **Generate TTS with their own credentials**: use THEIR ElevenLabs API
     key and THEIR chosen voice_id — never a built-in voice, never a voice
     shipped with this skill, and never a key stored in the skill. Ask for
     the key and voice once per machine. Use the `with-timestamps` endpoint
     so word timings come free (see `references/vo-timing.md`).
   In both cases the deliverables are the same: `assets/vo.mp3` (or wav/m4a)
   plus `words.json` (word, start, end in seconds). If the VO length exceeds
   the target duration, shorten the script and regenerate — never speed the
   audio up.
3. **Composition.** Build ONE standalone HyperFrames `index.html`
   (contract in `references/composition-contract.md`; style rules in
   `references/tech-glow-style.md`). Non-negotiables:
   - Root: `data-composition-id="main"`, `data-width="1920"`,
     `data-height="1080"`, `data-duration="<target>"`.
   - One paused GSAP timeline at `window.__timelines["main"]`.
   - `<audio id="vo" src="assets/vo.mp3" data-start="0" data-duration="<vo length>">`.
   - Scenes are `.clip` sections timed to the VO beats; animate their CHILDREN
     only (never `autoAlpha`/`visibility`/opacity tweens on a `.clip`).
   - Captions on `data-track-index="9"`, one phrase per VO clause, each phrase
     wrapped in a single `<span>` inside `.cap` (flex containers collapse the
     whitespace between text and `<b>` — the span is mandatory).
   - Transforms via `gsap.fromTo`, never CSS transform + tween on the same
     property. No `Math.random`, no `repeat: -1`, no network at render time.
   - Local fonts only, with `@font-face` (Space Grotesk + Inter ship with the
     skill's template — copy `assets/fonts/` into the project).
4. **Check.** Run `npx hyperframes check`; fix every error and warning
   (use `data-layout-ignore` for texture text, `data-layout-allow-overflow`
   for intentional glow-bleed).
5. **Review.** `npx hyperframes snapshot --at <scene midpoints>` and eyeball
   the contact sheet. Verify: captions have spaces and sit inside safe area,
   connectors point at the right nodes, text is readable, no overlapping
   cards mid-motion.
6. **Render.** After the user approves (or if they already asked for the
   final video), `npx hyperframes render --output out/<slug>.mp4`.
   Report the path and file size.

## Template

`assets/index-template.html` is the working composition built and verified
end-to-end. Copy it into the new project, copy `assets/fonts/` and the VO
audio into `assets/`, then edit the template's scene DOM and timeline beats
to the new script. The template already passes lint: keep its structure
(bg, six scene slots, captions track) and change content + timings, not
architecture.

## Beat timing rules

- Scene boundaries snap to word starts in `words.json` (a new scene begins
  at the start time of the sentence's first word).
- Every caption starts at its first word's start and ends at its last word's end.
- Key verbs/nouns (whatever carries the scene's action) trigger the matching
  motion: cards pop with `back.out`, pulses travel on connector SVG paths via
  `attr: {cx, cy}` tweens, typing effects use sequential `tl.set(...textContent)`.
- Leave ~0.5s of hold after the last word before `data-duration` ends.
- Length is not a limit on the timeline: it is one paused GSAP timeline from
  0 to `data-duration` regardless of video length. All duration values
  (ambient drift, camera push) scale with the video's length, not to fixed
  constants — e.g. camera push `scale 1.0 → 1.06` over the FULL duration.

## What not to do

- Do not change palette, fonts, card chrome, or motion vocabulary (that is
  the style; breaking them makes it no longer Tech Glow).
- Do not pick or offer styles, mood boards, or "which look do you want".
- Do not assume a fixed duration (15s, 30s, 60s) — always size to what the
  user asked for, or ask once if they didn't say.
- Do not use any voice, API key or account that belongs to this skill or its
  author. The user's key and voice are the only TTS route; their own audio
  file is the other. Never ask them to use a specific persona voice.
- Do not add music unless the user asks; the VO is the only required audio.
- Do not render before the check passes and frames are reviewed.

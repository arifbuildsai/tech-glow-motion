# tech-glow-motion

**Tech Glow Motion — AI/tech motion-graphics explainer videos: dark navy space, neon-bordered cards wired into node diagrams, light pulses racing along the connectors, gradient Space Grotesk type. Made end-to-end by your AI agent, at any length.**

![Tech Glow Motion demo](demo/rag-explainer.gif)

*15-second demo — "How RAG stops AI from making things up" — built by the skill end-to-end: word-synced narration, captions, node-diagram beats. The full 1080p MP4 is in [`demo/rag-explainer.mp4`](demo/rag-explainer.mp4).*

Give an agent a topic and a length. It writes the script sized to that duration, produces (or receives) your voiceover with word-level timings, builds the animation as a word-synced HyperFrames composition, checks it, reviews the frames, and delivers a finished 1080p MP4 — from a 15-second short to a multi-chapter 5-minute explainer.

## Voiceover — your voice, always

The timing is word-anchored, and the voice is yours. Two ways:

- **Upload your own audio** — any voice, any TTS service, any language. Hand the agent the file; it transcribes it with word timestamps and syncs every visual to your take. The picture never asks you to match it.
- **Generate it with your own ElevenLabs account** — the agent uses *your* API key and *your* chosen voice. No voice is baked into this skill.

Either way the deliverables are the same: one audio file plus a word-timing list, and the animation clock is the audio clock.

## What this is

- **The look is fixed**: deep navy-to-indigo space with drifting electric glows and a perspective grid, dark cards with thin neon borders, gradient headline type, bloom on everything bright. One style, one video — no style picking, no mood boards.
- **The length is yours**: 15s social short, 30–60s standard explainer, or a multi-chapter 2–5 minute deep dive with chapter kickers, soft transitions and the same diagram rhythm re-anchored each chapter.
- **The grammar is node diagrams**: source cards → transformation steps → destination node, with light pulses carrying meaning along straight connectors. An input enters left, travels the pipeline, the answer emerges right, and the payoff line lands last.
- **The pipeline is agent-native**: HyperFrames (HTML rendered to video) with one paused GSAP timeline; every scene is timed to the words; every render is deterministic.

## How it works in one paragraph

The skill copies a verified composition template into your project, rebuilds the scene blocks around your script (a handful of beats for a short; chapters with kickers and soft transitions for long-form), and beats every entrance, pulse and caption against `words.json` — the word-level timestamps of your narration. `npx hyperframes check` enforces the render contract (deterministic, seek-safe, zero lint), snapshots are reviewed frame by frame, then `npx hyperframes render` pipes it to a 1920x1080 MP4 with the audio muxed in.

## Install

Copy or clone this repo into your skills directory:

```
~/.config/opencode/skills/tech-glow-motion        # OpenCode, global
# or
<project>/.opencode/skills/tech-glow-motion       # OpenCode, project
# or
~/.claude/skills/tech-glow-motion                 # Claude Code
```

The agent picks it up automatically and loads it whenever you ask for a tech glow explainer.

> **If that looks difficult** — the easy way is to just copy this GitHub repo link, paste it into your AI agent, and say: *"Please install this skill for me from this repo."* It will clone it to the right place and wire everything up for you.

## Requirements

- A working [HyperFrames](https://hyperframes.dev) install (`npx hyperframes check` must run).
- For TTS route: your own ElevenLabs API key (or bring your own audio — no key needed; local Whisper transcription is supported).

## Repo layout

```
tech-glow-motion/
├── SKILL.md                          the method: pipeline, timing rules, guardrails
├── README.md                         this file
├── LICENSE                           MIT
├── references/
│   ├── tech-glow-style.md            the fixed style: palette, motion vocabulary, type sizes
│   ├── vo-timing.md                  the two voiceover routes and how word timings are built
│   └── composition-contract.md       the HyperFrames rules that bit in practice
├── assets/
│   ├── index-template.html           the verified composition template (copy + retime)
│   └── fonts/                        Space Grotesk + Inter (local, @font-face ready)
└── demo/
    ├── rag-explainer.gif            15s animated demo (the README header)
    └── rag-explainer.mp4            full 1080p demo rendered with this skill
```

## Licence

MIT. See [LICENSE](LICENSE).

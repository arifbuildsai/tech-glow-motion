# Voiceover — the user's voice, with word timings

The video is word-synced, so whatever audio the user provides must end up as
`assets/vo.<ext>` plus a `words.json` of word timings. Two routes:

## Route A — the user uploads their own audio

Accept any format (mp3, wav, m4a, ogg). Copy/convert it to `assets/vo.mp3`
(ffmpeg: `ffmpeg -i in.ext -ar 44100 -ac 2 assets/vo.mp3`).

The upload has no timings, so transcribe it:

- ElevenLabs speech-to-text (if the user has a key):
  `POST https://api.elevenlabs.io/v1/speech-to-text` — multipart `file`
  upload, header `xi-api-key`. Returns word-level segments/timestamps.
- Local Whisper (no key needed): `whisper assets/vo.mp3 --model small
  --word_timestamps True --output_format json` (or whisper.cpp /
  faster-whisper — whatever is installed). Use the word-level timestamps.

Build `words.json` from the transcript: `{ "word": "...", "start": 0.0,
"end": 0.24 }`, one object per word, in order, seconds.

Caveat: automatic transcription can mis-time fast speech or music-backed
audio. Sanity-check a few words against audio length (last word's end ≈
audio duration) before building beats.

## Route B — TTS with the user's own credentials

- Ask the user for their ElevenLabs API key and their chosen voice_id (they
  can list their voices with `GET /v1/voices` using their key). Never a
  voice shipped with this skill; never this skill's own key.
- Endpoint with word timings built in:

  `POST https://api.elevenlabs.io/v1/text-to-speech/<voice_id>/with-timestamps`

  Headers: `xi-api-key: <user key>`, `Content-Type: application/json`.
  Body: `{ "text": "<script text>", "model_id": "eleven_v4" }` (use the
  newest model the user's account supports; ask them if unsure).
- Response JSON: `audio_base64` (mp3 bytes) + `alignment` with parallel
  arrays `characters`, `character_start_times_seconds`,
  `character_end_times_seconds`.
- Save `assets/vo.mp3` (decode base64) and build `words.json` the same way:
  accumulate non-whitespace characters into words; a word's start = its
  first character's start time, end = its last character's end time.
- PowerShell gotcha: `Get-Content -Raw` returns a PSObject with metadata —
  cast to `[string]` before putting the script text into the JSON body, or
  the API rejects `text` as not a string.
- If the user prefers another TTS provider (OpenAI, Google, local Kokoro,
  Piper...), generate the audio with their credentials/tooling, save the
  file, and get `words.json` via the Route A transcription step.

## Duration rule

Final video duration = max(target, VO length + 1s hold). If the VO exceeds
the target, either cut words from the script and regenerate (Route B), or —
if the user is attached to their recording (Route A) — extend the video's
`data-duration` to fit the audio and redistribute holds. Never stretch,
pitch-shift or speed up the audio. If the VO is shorter than the target,
extend holds and let the final payoff scene breathe.

For long videos (60s+), a single uninterrupted TTS generation is fine if the
provider supports it; otherwise generate chapter by chapter (one file per
chapter, each with its own `words.json`), concatenate the audio
(`ffmpeg concat`), and rebase the later chapters' word times by the running
offset before building beats.

## Using the timings

- Scene boundaries: snap to the start time of the sentence's first word.
- Caption windows: first word start → last word end of the phrase.
- Motion triggers: a beat begins when its keyword is spoken.
- Keep per-word offsets from `words.json` verbatim (2–3 decimals).

## Credentials hygiene

- The user's API key goes into the shell call only (env var or header), never
  into any file inside the skill or the project, never into logs.
- Never ask for the key twice in one session; reuse it silently afterwards.

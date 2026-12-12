---
videomd: 1
name: igexport-dc4ssw1jf-d
description: 'A lone man stands still while a colossal horned armoured giant lands, draws a glowing blade and swings at him; he never flinches. Made with (inferred): AI-generated video 96% (to confirm), static hold 4%'
source:
  file: igexport-Dc4sSw1jF-D.mp4
  sha256: 5f6a9d4664ff9aa1dc0234c8724a6675d36dc3609b0565cef64b86a3b458814a
  duration: 15.7
  size: 720x960
  fps: 30.0
  aspect: '3:4'
shots: 5
lang: en
made_mix:
  ai_video: 0.9575
  static_hold: 0.0425
confidence: 0.53
readers:
- tools
- agent
open_questions: 7
generator:
  name: rea-video
  version: 0.1.0
---

# igexport-Dc4sSw1jF-D.mp4

**Verdict** (inferred): Mixed production: live action or AI, to confirm 96% + static hold 4%; audio: music 141.6BPM (to confirm, leaning stock library music)
**What it says**: A lone man stands still while a colossal horned armoured giant lands, draws a glowing blade and swings at him; he never flinches.
**Narrative**: #01 grab attention → #02 the weapon comes… → #03 the strike → #04 deliver the conclusion → #05 cut to black
**Made with** (inferred, by duration): AI-generated video 96% (to confirm), static hold 4%
**Remake**: 4 AI video shots → 4 generation units, 4 Wan 2.2 calls; still-image move / static frame 1 shot → rebuilt locally

## Next steps

- Remake: Capsule Cinema does the generation, assembly and checks. `rea-video remake <this dir>` hands over to it, does what can be done automatically and keeps the original elsewhere; `remake/status.md` says per shot what is left. Add incoming clips to `remake/mine.json` and run it again
- AI shots: prompts are in the generation units of `video/remake.md`; for automatic generation use Capsule Cinema: `scripts/remake_reference.py prepare <this dir>`, then `run <jobs.json> --dry-run` (paid: ask the user first)

## Open questions

- Shot #1 (0.0–4.2s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image read…
- Shot #2 (4.2–8.9s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image read…
- Shot #3 (8.9–13.2s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image rea…
- Shot #4 (13.2–15.0s): AI or live action, to confirm: only a sharpness rhythm, no duplicate frames (re-encodes leave it too) and no AIGC label, needs an image re…
- Shot #5 (15.0–15.7s): static hold at only 47% confidence, runner-up code / template render
- No AI listened to the soundtrack (the review covered the picture only): real voice versus TTS is inferred from the waveform; the effects were found on the separ…
- music source to confirm: most likely stock library music (60%); how to check is under “Sound”

## Map

Read this page first; for detail, open only the file you need. Each line is `path | ~tokens | what is in it · when to read it`; paths are relative to this directory.

```videomd-map
video/timeline.md | 507 | Timeline: one line per shot · what a stretch says, which shots need review, how a shot was made
video/content.md | 175 | Content and structure · what it says, the narrative line, structure, the script
video/cast.md | 49 | Cast, scenes and props · reference images for characters, first-frame prompts
video/sound.md | 367 | Sound · voice, music, sound effects, beats and sources
video/rhythm.md | 254 | Rhythm and key frames · when cuts and transitions happen, shot lengths, the change curve, key frames of each shot
video/remake.md | 3019 | Remake plan · generation units, shoots, code builds, real material to collect, acting and emotion
video/shots/*.md | 564 | Per-shot detail, tokens per file on average · checking one shot: what is seen, the inference and its basis, prompts, frames
breakdown.json | 20962 | Full raw data · for programs; a model rarely needs it
shots/ | - | contact sheet, first and last frame of each shot · checking by eye
storyboard.jpg | - | storyboard of the whole video · the whole video at a glance
stems/ | - | voice, music and effects stems · listening, remaking the sound
frames/ | - | picture scenes: full-size frames, the drawn layer cut out and sampled, measurements · remaking rendered pictures
audio.png | - | waveform and beat chart · seeing the rhythm
```

## How to read

- One shot per line: `#<n> start-end (s) | key value | …`. A key ending in `~` is the tools' inference; keys without it are visible on screen or measured directly.
- `story` job in the story and the point · `seen` what is on screen · `act` acting (emotion, strength, face) · `camera` camera move · `overlay` overlays · `made~` how it was made (inferred) · `material~` where the material came from (inferred) · `remake` remake route · `flag` needs a second look
- Full detail for a shot is in `video/shots/<n>.md` (e.g. `video/shots/07.md`).
- What is “seen” can be checked against the frames; what is “inferred” is the tools' and image readers' judgement, with the basis in each shot file. When they disagree, trust the frames.

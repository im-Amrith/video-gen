# Titan reel: rea-video breakdown of the Instagram reference

Reference: `gemini-refs/armor/igexport-Dc4sSw1jF-D.mp4` (15.7 s, 720x960, 30 fps).
Made with [rea-video](https://github.com/JuneYaooo/rea-video) (Apache-2.0) on 2026-12-12, no paid vision model:
the pixel analysis guessed "3D render", then Claude reviewed every shot by eye (`review_answers.json`) and merged it.

| File | What |
|---|---|
| `report.md` | Full breakdown (part one) and remake plan for Wan 2.2 (part two) |
| `VIDEO.md` | Compact version for an AI to read |
| `storyboard.jpg`, `audio.png` | One frame per shot; waveform, beats and sound effects |
| `intent.yaml` | Our swaps (knight, titan, flooded flat, spear) and rewritten actions, input for `rea-video plan` |
| `draft_on_original_timeline.mp4` | Your Kaggle clips cut to the original shot lengths (4.2 / 4.7 / 4.3 / 1.8 s + black), 30 fps |
| `compare_original_vs_draft.mp4` | Original and draft side by side, with the original's audio (private check only, never post it) |

## What it found
- 4 shots of ~4 s + 0.7 s black; hard cuts on orchestral hits; music only (~142 BPM measured), 2 sound effects.
- Shots 1-3: AI video (smeared silhouettes, boiling textures, floaty motion). Shot 4: the face strongly resembles a
  real well-known actor, so it is either an AI likeness or a film clip. Either way we don't copy it: our knight is original.
- Story: land → draw → strike → calm face. The payoff is the reaction, not the impact.

## Draft status
Shot 1 slot uses our spray-wall clip as a stand-in (real shot 1, the titan rising, wasn't uploaded). Shot 4 slot uses
the visor clip; swap in the re-rendered shot 5 (with helmet) once it's done. In the shot 1 slot the knight turns to
the camera after ~2.5 s: re-roll that clip or start it earlier.

## Re-run it yourself
```bash
pip install "git+https://github.com/JuneYaooo/rea-video#egg=rea-video[ocr]"
rea-video --lang en decompose reel.mp4 -o out/reel --lang en
rea-video --lang en review out/reel        # then fill review_answers.json (Claude can do this) and:
rea-video --lang en apply-review out/reel --by me
rea-video --lang en plan out/reel --model wan-2.2 --generate all --strategy frames
```

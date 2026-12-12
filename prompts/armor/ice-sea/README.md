# Ice sea knight: rebuild after the first 5 s, cut like the reference

Reference: `gemini-refs/armor/igexport-Dc5zCC7IoCI.mp4` (14.0 s, 960x720, 24 fps, music only, ~99 BPM measured).
Your version: `D:\comp\Videoclips\armor\1-sea\_export\ARMOR_sea_edit_1080x1920.mp4` (first 5 s keep, rest replace).

## What the breakdown showed (rea-video, 2026-12-12)
The old remix pack (`igexport-Dc5zCC7IoCI_remix.md`) called the reference "one continuous take". **It isn't.** It's one
slow 4.4 s opener followed by **9 hard cuts in 9.7 s**, getting faster, with lightning flashes as white-frame
transitions. That's why a single long Gemini clip after 5 s feels nothing like it: the reference changes the picture
every 0.5-1.7 s.

| # | Time (s) | Length | Reference shot | Our ice version |
|---|---|---|---|---|
| 1 | 0.00-4.38 | 4.4 | Low push over a black sea, lightning strikes a tiny far figure | **keep your Gemini 0-5 s** (trim to 4.4) |
| 2 | 4.38-5.88 | 1.5 | Whirlpool opens around the knight, sword planted, lightning above | G1: spiral of cracking ice opens around him |
| 3 | 5.88-6.38 | 0.5 | Inside the vortex wall, water racing past | G2 first half: the spinning wall of the ice crater |
| 4 | 6.38-7.79 | 1.4 | Vortex wall, the sword blade slides into frame | G2 second half: his blade enters frame against the ice wall |
| 5 | 7.79-8.38 | 0.6 | High angle: knight in churning foam | G3 first part: high angle, knight among spinning ice plates |
| 6 | 8.38-9.25 | 0.9 | Lightning hits him, frame burns to white | G3 end: lightning strike, white flash |
| 7 | 9.25-9.92 | 0.7 | Low close-up of the horned helm | G4: horned helm close-up, snow streaming |
| 8 | 9.92-10.54 | 0.6 | Sword driven into the water, lightning sparks | G5: blade driven into the ice, light crawls along the cracks |
| 9 | 10.54-12.21 | 1.7 | Top-down POV past the hilt and shoulder into the spinning tunnel | G6 first part: looking down past the hilt into a spinning ice tunnel |
| 10 | 12.21-14.04 | 1.8 | Falling in, the frame fills with white mist | G6 end: dive into the light, white-out |

## Keep it consistent with your first 5 s
Grab a frame of the knight from your Gemini clip (around 4 s) and give it to Nano Banana (or ChatGPT) as a reference for
**every** start frame below: "same knight, same armour and helm as in the reference image". Use the same weapon as in
your first 5 s (written as "his sword" here: change the word if yours is a hammer).

**Style line (start of every image prompt):** Photorealistic black-and-white film still, true monochrome, crushed
blacks, silver highlights, heavy 35 mm grain, halation, night storm over a frozen sea, lightning the only light,
blowing snow. Vertical 9:16. No text.

## Generations (6 short clips, 8 s each; the edit uses 0.5-3.5 s of each)
Each: make the start frame first, then generate with that image (Frames to Video / image-to-video).

**G1 · ice spiral opens** (feeds shot 2, 1.5 s)
- Start frame: *Medium-wide front view, the horned knight stands in the centre on a frozen sea, both hands resting on
  the pommel of his sword planted point-down in the ice, lightning forking in the black sky above him.*
- Motion: *The ice around his feet splits into a perfect spiral of glowing white cracks racing outward; ice plates
  tilt and sink into a widening crater of black water and churning slush around him. He doesn't move. Lightning
  flickers above. Locked camera, slight shake.*

**G2 · the crater wall** (feeds shots 3-4, 1.9 s)
- Start frame: *Close shot inside a spinning crater of broken ice: a curved wall of grinding ice slabs and spray
  sweeps across the frame, lit by a lightning flash from above.*
- Motion: *The wall of ice slabs rotates fast across the frame, slush and spray flying; after 2 seconds the steel blade
  of a sword slides into frame from the right edge, ice crystals sparkling on it. Camera rotates with the spin.*

**G3 · high angle and the strike** (feeds shots 5-6, 1.5 s)
- Start frame: *High angle looking down at the small knight standing in the middle of a dark crater of spinning ice
  plates and slush.*
- Motion: *Ice plates spin around him. At 2 seconds a blinding lightning bolt strikes him directly and the whole frame
  burns to white.* (Use the last 0.9 s for the white flash.)

**G4 · the helm** (feeds shot 7, 0.7 s)
- Start frame: *Low-angle close-up of the closed horned great-helm, frost on the steel, snow streaming past, lightning
  behind.*
- Motion: *Snow streams past fast; a lightning flash glints across the helm; the head turns very slightly down. Locked.*

**G5 · blade into the ice** (feeds shot 8, 0.6 s)
- Start frame: *Close shot of his sword plunged diagonally into cracked ice, gauntlets on the grip at the top of frame.*
- Motion: *He drives the blade deeper; white light and sparks crawl out along the cracks from the blade; ice chips jump.*

**G6 · down the tunnel and white-out** (feeds shots 9-10, 3.5 s)
- Start frame: *Top-down view from just above his shoulder and cloak, looking straight down past the cross-guard of
  his sword into a spinning tunnel of ice and slush, a white light deep at the bottom.*
- Motion: *The tunnel spins faster and the camera drops into it, cloak edge flapping at the frame; the light at the
  bottom grows until white mist fills the whole frame.*

## Edit (matches the reference timing)
- Hard cuts at the exact times in the table. Use 2-3 frames of pure white on the lightning cuts (before shots 3, 7 and
  8) as flash transitions.
- 24 or 30 fps, one black-and-white grade, film grain over everything so Gemini and new clips match.
- Music: dark cinematic, ~100 BPM; put the hits on 4.4 s (first cut), 8.4 s (the strike) and 9.9 s (blade into ice).
  Don't reuse the reference's track.
- Put the clips in `gemini-clips/ice-sea/` (`g1.mp4` ... `g6.mp4` and your `first5.mp4`) and Claude cuts them onto
  this timeline with a side-by-side check against the reference.

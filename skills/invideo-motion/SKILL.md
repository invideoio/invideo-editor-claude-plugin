---
name: invideo-motion
description: "Use for animation in invideo's Motion studio: kinetic type, animated titles, lower thirds, logo reveals, intros and outros, animated infographics; keyframes, easing, timing, text animation, checking frames by eye, MP4 export, cutting it into a video; or script it all with the SDK, from code to video."
---

# Motion operations

Read the invideo skill first; it has the call for every step.

What the studio can do: `references/capabilities.md`. Specific presets, styles and templates live in the invideo store and change often; look them up there and in the catalog rather than relying on a list. Before telling the person invideo can't do something, check the capabilities list, the catalog and get_sdk_definitions. The studios cover what a pro editor, designer or motion artist expects, and anything the catalog lacks can usually be built in code with run_script. Say it can't be done only after checking, and then offer the closest way.

A motion is boards of compositions, each with its own size, frame rate and length. Inside are layers animated by keys. A layer's short id (T4) is its own for good. A change lands all or none, as one undo step.

## Code to video

Make and change a motion in code by default. Look up the API with `get_sdk_definitions` and the key targets and eases with `motion_catalog`, as they are at the time; write the change as a script and send it with `run_script`: check, then apply, as one change. `edit_motion` is for a quick one-off.

Code wins on exact timing, one easing language on every layer, and work you can run again:

- Fades, rises, slides, pops and wipes written from each layer's live values; a group staggered in one gesture; loops that cycle or ping-pong.
- One lower third or title script serves every video, with a different name, role or line each run.
- One loop makes the 16:9, 9:16 and 1:1 cuts of a title, each laid out for its frame.

## Set up

- Size it for where it plays: 1920×1080 horizontal, 1080×1920 vertical. Going into an edit: match that timeline's size and frame rate; read them, never assume.
- Times are seconds. A key's time is the layer's own; when a layer plays is set in its parent's time, not keyed.
- Position is where the anchor lands. Set the anchor where it should pivot before you scale or rotate.
- Rig with nulls: layers that follow a null move with it, as parenting in After Effects. Precomp a finished part to reuse it whole.

## Keyframes and easing

- Key position, scale, rotation, anchor, opacity, color or any other property. Size is not keyed: scale it.
- A key's ease shapes the move to the next key, up to a custom bezier curve.
- Ease out on entrances, ease in on exits, exits shorter. Functional moves take 0.1 to 0.4 s; only the hero move is slow. Linear only for crawls and tickers.
- Overlap: parts of one group start a few frames apart, as one gesture. Every move lands and rests; nothing drifts under words being read. Motion blur helps fast moves.

## Text animation

- Presets reveal by character, word or line. One language for the piece, not a preset on every line.
- Animate in, hold, animate out; reading happens in the hold. Hold each line long enough to read twice. Reveal order is reading order.
- Emphasis by contrast: style the one word, or move only it. Mattes reveal text from behind an edge; text runs on a path; outlines let you animate letterforms.
- Kinetic type and lyric videos: [text animation](../invideo/references/types/text-animation.md).

## Logos, titles and infographics

- Logo reveal: build the final frame first, the exact static logo, then the way in from what the mark is made of: shapes morph or assemble, a matte wipes it in. Hold the lock-up to read; land it on the sound's hit.
- Lower thirds: the name big, the role smaller; in a beat after the shot settles, eased out, gone faster, the same place every time.
- Infographics: one point at a time. Bars grow from their base edge, each value held with its label.
- Intros, outros, stingers, loops and overlays: [intros, logos and overlays](../invideo/references/types/intro-logo.md).

## Look before you export

Render one frame, or a filmstrip across the composition. Look at the first and last frames, each key and each hold: every word legible, nothing clipped, the busiest moment clear.

## Export, and into an edit

- Export the composition as an MP4, or one frame as a PNG. An MP4 answers at once; follow it until it completes, then read its file.
- Into a video: add the exported MP4 to the edit's timeline and place it in Edit (the invideo-timeline skill). The MP4 carries its background: right for intros, title cards and stingers. A title over footage can also be built on the timeline itself.
- Stills: the invideo-design skill.

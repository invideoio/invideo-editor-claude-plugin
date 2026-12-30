---
name: invideo-design
description: "Use for stills in invideo's Design studio: YouTube thumbnails, posters, social posts, banners and static ads; layout and type, brand fonts, colors and logo, sizes per platform, checking the frame by eye, export to PNG, SVG, print PDF or a slideshow; or script it all with the SDK, from code to video."
---

# Design operations

Read the invideo skill first; it has the call for every step.

What the studio can do: `references/capabilities.md`. Specific presets, styles and templates live in the invideo store and change often; look them up there and in the catalog rather than relying on a list. Before telling the person invideo can't do something, check the capabilities list, the catalog and get_sdk_definitions. The studios cover what a pro editor, designer or motion artist expects, and anything the catalog lacks can usually be built in code with run_script. Say it can't be done only after checking, and then offer the closest way.

A design is boards of frames: each frame is one finished still at its own size, and a board can hold several side by side, like a thumbnail, its square cut and the poster. A layer's short id (F2, T4) is its own for good. A change lands all or none, as one undo step.

## Code to video

Make and change a design in code by default. Look up the API with `get_sdk_definitions` and the layer kinds, effects and fonts with `design_catalog`, as they are at the time; write the change as a script and send it with `run_script`: check, then apply, as one change. `edit_design` is for a quick one-off.

Code wins on exact layout, brand rules everywhere, and work you can run again:

- Lay out grids, rows and cards to the pixel from each layer's real size.
- One loop makes a frame for every platform size, each laid out for its shape.
- A set of thumbnail variants from one template, each with its own headline, photo or color, side by side to compare.
- Define brand colors and text styles once and apply them to every layer; a later change follows everywhere.
- Export to every format, including layered Photoshop, Illustrator and InDesign files for another app.

## Start

- One frame per placement, sized for where it plays, each recomposed: never squeeze one layout into another shape.
- The person has a Photoshop, Illustrator, InDesign, Figma, SVG or Lottie file: import it and work on its layers. InDesign .indd needs saving as IDML first.

| Where it plays | Frame |
|---|---|
| YouTube thumbnail | 1280×720 |
| Feed post | 1080×1350 (4:5) or 1080×1080 |
| Story, Reel or Short cover | 1080×1920; keep words out of the top and bottom, where the app draws |
| Banner, slide, display ad | 1920×1080, or the placement's own size |
| Print | The trim's proportion; export at print size with bleed |

Safe zones per ad placement: [ad platform specs](../invideo/references/ad-platform-specs.md).

## Brand

- Fonts are found by name only, with no categories: search the family or a word in it like serif or mono. The person's own font file: upload it and use it. Look to confirm it drew.
- Logo: the clean file, SVG best (it comes in as editable vectors). Never redraw it; recolor only to the brand's own versions, with the exact recolor that keeps its shading.

## Layout and type

- One idea and one focal point. Decide what is seen first, second and third; size, contrast and space set that order.
- Thumbnails: one subject, big and close; three or four words at most that don't repeat the title. It must read at stamp size.
- Two families at most, on a clear size scale. Tighten tracking on big display type. Break lines on sense. Align to a few edges with generous margins.
- Words over a photo need a calm area, a gradient scrim or a soft shadow. Check them over the busiest part.
- Use an effect where it serves the idea, not as decoration.

## Look before you export

Render the frame after each change and judge it at the size it is seen: the thumbnail at stamp size, the poster across a room. Read every word and number letter by letter. Nothing touches the trim by accident or sits under a platform's buttons.

## Export

| The need | Export |
|---|---|
| Web, social, thumbnails | PNG or JPEG, at 2x for sharp screens |
| A logo or sticker | PNG with a transparent background |
| Vector | SVG: images embedded, effects and masks left out |
| Print | PDF in CMYK with bleed and crop marks |
| Every frame as one file | A PDF, a zip, or an MP4 slideshow |

An export answers at once; follow it until it completes, then give the export card's link. The design's link is for editing it.

A still into a video: export it, add it to the edit and place it there. Stills from a video: [export and share](../invideo/references/export-share.md). Animated pieces: the invideo-motion skill.

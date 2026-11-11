# Motion Workbench · Illustrated Guide

After the film is delivered, keep editing it in the browser: move shots, change speed, replace text, adjust colors, add motion, add sound, then export with one click.
This page walks through each feature by interface area. For the integration contract and production guidelines, see [references/workbench.md](../references/workbench.md);
for technical details, see [workbench/README.md](README.md).

## How to open it

At the end of delivery, the skill automatically runs the command below and opens the browser; you can also run it manually at any time:

```bash
node workbench/scripts/open.mjs <film project directory>     # dependencies are installed automatically on first run
```

- The address is always `http://localhost:5198/`; opening it with `?import=project` splits the film into multiple tracks according to the film manifest.
- Reopening the same version of the film keeps your previous changes; it re-imports only when the film code changes (the manifest content hash differs), pushing the old changes onto the undo stack so ⌘Z can bring them back.
- All changes are saved automatically in the browser (localStorage) and survive closing the page. To stop the server: `kill $(cat workbench/.dev.pid)`.

## Interface overview

![Workbench overview](docs/overview.png)

Five areas, left to right and top to bottom:

| Area | Location | Purpose |
|---|---|---|
| Top bar | Top | Project name, undo / redo, export film, export / import JSON, reset demo |
| Asset library | Left column | Film units, project media, 150 demo motion cards, sound and BGM; click to preview, drag onto the timeline |
| Preview | Center | Remotion Player live preview + transport controls |
| Properties panel | Right column | Selected clip's copy / font size / color, timing and speed, layer |
| Timeline | Bottom | Multi-track editing: move, trim, split, duplicate, speed change, stacking order |

All three dividers can be dragged to resize the left and right columns and the timeline height; the sizes are remembered.

## Top bar

![Top bar](docs/topbar.png)

- **Project name**: click to edit directly; the exported MP4 / JSON file names use it.
- **Undo / redo** (⌘Z / ⇧⌘Z): one step per editing gesture; continuous input on the same control within 0.8 seconds is merged into one step.
- **Export film**: hands the current project to the dev server for rendering with Remotion; the button shows progress as a percentage and, when done, becomes “✓ Exported · Show file”. Click it to reveal the MP4 in Finder (output lands in `workbench/exports/`). The exported duration ends exactly at the last clip's end.
- **Export JSON / Import**: the project is a single JSON file you can archive, send to someone, or paste into Remotion Studio's Props panel.
- **Reset demo**: switches back to the built-in demo project (undoable).

## Asset library

Three tabs; every entry follows **click = preview in the center, drag to the timeline = add clip**.

### Media

![Media tab](docs/library-media.png)

- **Import film**: re-splits and imports according to the film project's `src/workbench.ts` manifest (one undo step).
- **Film units (add another copy)**: each kind of shot, title card, caption bar, and transition in the film is a card, labeled with its duration and “tunable”. To repeat the same title card elsewhere, just drag another copy onto the timeline.
- **Media files (project public/)**: images and videos bundled with the film project, grouped into collapsible folders by directory.

### Motion library

![Motion library tab](docs/library-cards.png)

- The “Workbench” group holds 4 native parameterized cards: generic text, Ink Press title card, narration caption bar, and warm-white flash transition; copy, color, and font size are all adjustable.
- Below, all **150 demo motion cards** are listed by gallery category (openers and branding, typography, data charts…). Thumbnails are poster frames and **loop only on hover**, so the screen doesn't flash everywhere.
- Labels show the card's duration; cards marked “tunable” have Content & style sections in the properties panel. Once on the timeline, demo cards can be trimmed, speed-changed, frozen, and layer-transformed.

### Sound

The Sound tab provides a Freesound search entry, project audio, and BGM options.

- **Project audio**: sounds in the film project's `public/`; the “Used ×N” on the right is how many times the original film uses each one.
- **Freesound**: click the entry to find sounds, then have the agent download them into this film following the [sourcing workflow](../references/sfx-sourcing.md); they appear under Project audio after reopening the workbench.
- **BGM options**: the 5 music tracks kept in the repository's `assets/audio/bgm/`.
- Once an audio clip is on the timeline, it can be trimmed at the in-point, speed-changed (playbackRate), and volume-adjusted without going silent.

## Preview and transport

![Preview area](docs/preview.png)

- The center is a Remotion Player whose image matches the final render frame for frame (verified at the pixel level); changes in the properties panel or clip drags update the preview immediately.
- Transport bar: ⏮ go to start, ▶ / ⏸ play (Space), timecode (seconds.frames / total), loop toggle, frame size and frame rate.
- Clicking the image itself also plays / pauses; ← / → step one frame, or 10 frames with Shift held.
- Clicking any asset library entry switches to **asset preview** mode, looping that card on its own; click “Back to project” to return to the timeline preview:

![Asset preview](docs/card-preview.png)

## Properties panel

![Properties panel](docs/inspector.png)

With a clip selected on the timeline, the right column has three sections:

- **Content & style**: generated automatically from the schema declared by the card — text, multiline text, sliders, colors, dropdowns, toggles. Shots from the film expose their context-level parameters here (wordmark, eyebrow, annotations, font size, ink color, amber accent, paper background…); motion timing (entrance duration, easing, camera path) is deliberately not exposed, to prevent damaging the look.
- **Timing & speed**: start, duration (seconds), speed slider with 0.5× / 1× / 1.5× / 2× shortcuts, in-point, “↺ Original duration”. If the card's frame rate differs from the project's, a notice appears here.
- **Layer**: opacity, scale, offset X / Y.

The “Delete clip” button at the bottom is equivalent to the Delete key.

## Timeline

![Timeline](docs/timeline.png)

- **Toolbar**: ✂ Split (S, cuts the selected clip at the playhead), Duplicate (⌘D, places the copy after the original clip), Delete (Delete), + Track (adds on the top layer), Fit (zooms to show everything), zoom slider.
- **Track headers**: drag the handle on the left up or down to reorder tracks (upper tracks cover lower ones); 👁 hides / shows the whole track; × deletes the track. When a film is imported, the track order matches the original z-order: transitions > captions > overlays > shots > music > SFX.
- **Clips**: drag the body to move it (it snaps to other clips' start and end points), drag up or down to another track, or drag the handles on either side to trim (left handle sets the in-point, right handle sets the out-point); badges on the clip show duration, speed multiplier, in-point in seconds, and opacity.
- **Ruler**: click or drag the ruler to move the playhead; the red line is the current playhead.
- Clips may overlap on the same track (layering is expressed with multiple tracks).

## Shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| ← / → | Step one frame; hold Shift for 10 frames |
| S | Split the selected clip at the playhead |
| ⌘D | Duplicate the selected clip |
| Delete / Backspace | Delete the selected clip |
| ⌘Z / ⇧⌘Z | Undo / redo |

## A typical edit

1. After delivery, the workbench opens automatically with the film already split across the timeline.
2. Click `S1 墨线开场` (“S1 Ink line open”) on the timeline, change “Wordmark” to the new brand name and drag “Wordmark size” higher in the right column; the preview updates immediately.
3. If a caption feels too early, just drag the caption clip a little later; to slow a shot down, drag the speed slider to 0.8×.
4. From the Motion library, drag a `数据晨光开场` (“Data Dawn Opening”) card onto the top track as an opener, then drag a whoosh from Sound and align it to the card's start.
5. Click “Export film”, wait for the progress to finish, then click “Show file” to get the MP4.

## Advanced

- To make your own film editable property by property, expose context parameters as props + schema in the shot components and write a `src/workbench.ts` manifest; see [references/workbench.md](../references/workbench.md) §2–§3.
- To verify the split is lossless: `cd workbench && npm run parity`, which compares the import against the original film frame by frame.
- Remotion Studio view: `cd workbench && npm run studio`; each card is a composition, and the Props panel shares the workbench schema.

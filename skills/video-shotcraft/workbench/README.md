# ShotCraft Workbench · Motion Workbench

> For the user-facing illustrated guide (each area and feature, with screenshots), see [GUIDE.md](GUIDE.md); this document is the technical reference.

A CapCut-style post-production desk for the final film: multi-track timeline + asset library (film units / 150 shot card demos / sound library / backgrounds) +
schema-driven properties panel + live Remotion preview + one-click export. After the skill delivers a film,
`scripts/open.mjs` opens it automatically, so users can move shots, edit copy, swap sounds, change speed, and export
without going back into the code to edit tsx.
Ported from [video-talkcraft/workbench](https://github.com/Vincentwei1021/video-talkcraft);
the data model and UI share the same origin, with card sources and film integration adapted for this repository.

Methodology and the film integration contract are in [`references/workbench.md`](../references/workbench.md).

```bash
# After delivery (from the skill root): link the film project → generate the index → start the dev server → open the browser and import automatically
node workbench/scripts/open.mjs <film project directory>

# Standalone use (no film project):
cd workbench && npm install && npm run dev      # http://localhost:5198
```

## What it does

- **Four asset library tabs**: Media (film units + images and videos in the project's public/) · Motion library (the 150 demos in demos/, collapsed by the gallery's
  10 categories; cards with local sample footage loop their previews, cards without samples show a poster frame and play only on hover) · Sound (project audio + Freesound search entry + 5 BGM tracks) · Background (Paper / Pure white / Ink black / Paper with center glow). **Click = preview in the center; drag onto the timeline = add**
- **Timeline**: multiple tracks (upper tracks cover lower ones; drag track headers to reorder), dragging, trimming at both ends, cross-track moves, snapping, split (S),
  duplicate (⌘D), zoom/fit; the dividers around the three panes and the timeline can all be dragged
- **Properties panel (schema-driven)**: for film units and native workbench cards, copy / color / font size / position are individually adjustable;
  generic clip properties: start / duration (freeze-frame extension) / speed 0.25×–4× / in-point / opacity / scale / offset
- **Film import (split into tracks)**: one click splits the film by the project's `src/workbench.ts` manifest into a multi-track project of shots / transitions / captions / overlays / music /
  SFX, with placement frame-identical to the original `<Sequence>`s (provable with `npm run parity`)
- **Saving**: auto-saves to localStorage (800 ms debounce), export/import project JSON, undo/redo
- **Legacy project compatibility**: the 66 shots retired in 2026-10 remain as frozen implementations in `demos/_legacy/`; old saves / JSON still preview and export with their original
  `cardId`, timing, speed, and properties. Legacy cards do not reappear in the asset library or in Studio's standalone composition list.
- **Interface language**: English by default; the dropdown at the top right switches between English / `中文` (“Chinese”) / Русский (the choice is stored in
  localStorage `shotcraft-workbench-locale`). Language only affects presentation; it does not rewrite the project JSON or track names. Interface chrome uses the string table in `src/i18n.ts`;
  card names / schema field names / categories / track names / shot labels in the manifest are written in their original form and translated at display time through the zh→en / zh→ru
  dictionaries in the same file (any of Chinese, English, or Russian can be translated to the others); unknown entries display as-is; demo card English names and one-liners come directly from gallery data via gen-index
  (`nameEn` / `summaryEn`), and Russian comes from `i18n/ru/*.json` (a flat “Chinese source → Russian” map that generates `DEMO_TEXT_RU`, including names and categories for `_legacy/` compatibility cards);
  theme preset names are written as “Chinese · English” and the half matching the language is used, with Russian looking up the Chinese half in the dictionary. New interface copy must be written in all three languages;
  changing the Chinese labels / one-liners of native cards or template manifests requires updating both dictionaries; adding or rewriting a demo requires updating `i18n/ru/*.json` at the same time
- **Export film**: top bar “Export film” → starts the Remotion CLI inside the dev server to render the current project as MP4 → `exports/`
- **Remotion Studio**: `npm run studio` (a Zod schema is generated for each card; `ProjImported` / `ProjOriginal` side by side)
- **Lossless verification**: `npm run parity` — exit code 0 = identical / 1 = differences / 2 = cannot compare (python3 + Pillow missing); it never reports a false pass

## Connecting a film project

```bash
node scripts/open.mjs <film project directory>   # dir = the level containing package.json; source lives in src/ or remotion/src/
node scripts/open.mjs                           # reuse the last linked project (restart or reuse the dev server only)
node scripts/open.mjs <dir> --no-open           # do not open the browser
```

What it does: `ln -sfn <project>/src proj`, links each item under `<project>/public/*` into `public/`, runs `gen-index`,
starts vite (5198), and opens `http://localhost:5198/?import=project` (if the save does not match this version of the film, it imports automatically from the manifest and
pushes the old save onto the undo stack; if it does match, your changes are kept). Everything is a machine-local symlink and is not committed to the repo.

Passing a project directory restarts the dev server (the `@proj` alias is fixed at vite startup), but only the one started by this script
(`.dev.pid` plus process command-line verification, so a reused pid is never killed by mistake); if the port is held by a manual `npm run dev`, it errors out —
stop that server or pass `--port`.

The project must provide a `src/workbench.ts` manifest to support split import (see references/workbench.md §2; example:
`template/src/workbench.ts`); it can still be opened without a manifest, but the Media tab will have no import button.

## Shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| S | Split the selected clip at the playhead |
| Delete / Backspace | Delete the selected clip |
| ⌘D | Duplicate the selected clip |
| ⌘Z / ⇧⌘Z | Undo / redo |
| ← / → (+Shift) | Step 1 frame (10 frames) |

## Architecture

```
src/
  types.ts                Data model: Project → Track → Clip (time unit = frames)
  store.ts                zustand state (undo stack / autosave / ?import=project auto-import)
  i18n.ts                 Interface language (en default / zh / ru): chrome string table + content-label zh→en / zh→ru dictionaries + bilingual theme-name splitting
  projectImport.ts        Manifest → multi-track project (shots/transitions/captions/overlays/music/SFX greedy packing)
  dnd.ts                  Asset library → timeline drag protocol
  preview/Composition.tsx clip → <Sequence> + TimeRemap(Freeze) / native media channel / durationProp injection
  preview/PreviewPanel.tsx Player + transport + click-to-preview assets
  timeline/               Ruler / tracks / clip drag-trimming / drop target
  panels/                 Four asset library tabs / schema properties panel
  remotion/               Remotion CLI entry (shared by Studio + render export + parity)
  cards/
    types.ts              CardDef / PropField (schema field types)
    manifest.ts           Film project manifest type WorkbenchManifest
    registry.ts           Registry: native cards + media cards + background cards + film unit cards + demo cards
    demoCards.ts          Full demos/ integration (demo-index.ts + demoMeta.ts generated by gen-index)
    projectCards.ts       Manifest units → film unit cards (same cardId / same component share one card)
    inkpress/             Parameterized native cards: title card / narration caption bar / warm-white flash transition (sourced from template components)
    text-basic.tsx        Generic text card
scripts/
  gen-index.mjs           Static index + media manifest + repo-level links (runs automatically on prepare / predev / prebuild / prestudio)
  open.mjs                One-click open after delivery (link project → gen → dev server → browser)
  parity.mjs              Frame-by-frame comparison of ProjImported vs ProjOriginal
proj-stub/                Fallback implementation when no film project is linked
demosrc -> ../demos       demo source (relative symlink, committed)
public/                   All generated by scripts as machine-local links (not committed)
remotion.config.ts        CLI bundling config (@proj/@demos aliases + jpeg/angle/concurrency 4, same settings as template)
vite.config.ts            Vite + export render API (POST /api/export → Remotion CLI)
```

## Known limits

- Clips may overlap on the same track (layering is expressed with multiple tracks); speed change is a constant-rate remap (no speed curves)
- The card library is timed at 30fps and film units at the film's fps; dragging a card onto a non-30fps project converts its duration + applies inverse speed (media cards only convert duration), keeping playback speed unchanged; demos timed in seconds (spring) will drift in rhythm, and the panel shows a notice
- Demo cards have an empty schema: they can be trimmed / speed-changed / frozen / layer-transformed, but copy and colors cannot be edited — to make them tunable, first lift CONFIG into props
- Export runs through the dev server (available while `npm run dev` is running). Remotion's static server refuses to serve symlinks, so before export
  `public/` is dereferenced and synced to `.render-public/` automatically; the same applies to manual CLI rendering:
  `npx remotion render src/remotion/index.ts Main out.mp4 --props=<{"project":…,"renderExact":true}> --public-dir=.render-public`
- Project source is bundled into the workbench through symlinks, and `react`/`remotion` resolve to the workbench's node_modules
  (remotion 4.0.484 / React 19; `@remotion/motion-blur`, `@remotion/three`, `three`, `@react-three/fiber`, and `@remotion/google-fonts` are installed)

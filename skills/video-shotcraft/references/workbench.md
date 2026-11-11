# Motion workbench: visual fine-tuning after final film delivery

`workbench/` is a JianYing-style browser workbench (multi-track timeline + asset library + properties
panel + Remotion live preview + one-click export), ported from the `workbench/` of the sibling project
video-talkcraft. After the skill renders the final film, **open it proactively** so that the user,
without going back into the code to edit tsx, can: move a shot, lengthen a hold, change a title
card's copy, swap a sound effect, apply a speed change to one section, then export an MP4 directly.

**When to trigger**: in any mode, after delivering the final film, first run the command below to open
the workbench and tell the user the address, then say the 1-2-3 of "delivery wrap-up" (see `SKILL.md`).
Do not wait for the user to ask.

```bash
# Run in the skill root; <final-film project directory> = the level containing package.json / remotion.config.ts
node workbench/scripts/open.mjs <final-film project directory>
# → link project src/ and public/ → generate index → start dev server (5198) → open browser and auto-import the final film
```

On first run it auto-runs `npm install` (one-time, about 1 minute). The dev server stays resident in the
background; stop it with `kill $(cat workbench/.dev.pid)`. The two skills use staggered workbench ports
(talkcraft 5199 / shotcraft 5198), so both can run at the same time.

## 1. Three levels of editability: what can be changed, what the code must provide

The workbench splits the film into clips (Project → Track → Clip), and each clip has three editable
surfaces:

| Level | What the user can change | What the motion code must provide |
|---|---|---|
| **Time and layer** (all clips have it) | Start / duration (beyond the original length the last frame freezes) / speed change 0.25×–4× / in-point / opacity / scale / offset / move to another track / hide the whole layer | The component is a pure function of `useCurrentFrame()`, every tween is clamped, no `Date.now`/`Math.random` — already guaranteed by rule 9 of this skill. **Existing demos (150 of 152 auto-wired, see §4) and all final-film shots need no changes** to go on the timeline |
| **Content and style** (properties panel) | Copy / color / font size / position / toggles / enums, adjusted visually item by item | The component exposes context-level parameters as **props with defaults** and provides a `schema` (field list, see §3). A demo's top-level `CONFIG` constant is not adjustable unless changed — only time/layer editing works |
| **Import as tracks** (split the final film into multiple tracks in one click) | Each shot / transition / caption / sound effect becomes its own segment, moved, deleted, or copied individually | The final-film project provides a `src/workbench.ts` manifest (§2); the timeline is **the same source** as Main.tsx, so rendering after import without changing anything reproduces the original film |

This maps one-to-one to talkcraft's approach: talkcraft copies all 79 template cards one by one into
`gen/*.tsx` (CONFIG → props + schema, keeping the "rhythm critical parameters" FIXED), whereas final
films link into the project via the `@kbsrc` symlink and are split by the `SHOTS`/`SFX_CUES`/`WIPE_TIMES`
tables; per-shot parameterization comes from hand-writing a `kscene-sNN` card for each shot. The
difference on the shotcraft side: all 150 demo components are **wired in as-is** (no per-card
parameterized copies, avoiding two copies to maintain), and per-shot editability of a final film is
declared by the **`schema` in the manifest** — so whether "a future film can be edited property by
property" depends on whether shot components were written per §3 at production time, not on retrofitting
the workbench afterwards.

## 2. Final-film project integration manifest `src/workbench.ts`

Export a `WORKBENCH` constant with this structure (the TypeScript types live in
`workbench/src/cards/manifest.ts`; the project file doesn't need to import them, structural compatibility
is enough):

```ts
export const WORKBENCH = {
  name: 'Ink Press · AIFL promo',
  fps: 30, width: 1920, height: 1080,
  total: AIFL_TOTAL,                 // total frames of the final film
  background: '#f2eee6',             // background color of Main's outermost AbsoluteFill
  revision: undefined,               // optional version number; if omitted, the manifest content hash decides "is this the same version of the final film"
  shots: [                           // shots: from/duration correspond one-to-one with <Sequence> (absolute frames)
    { id: 'morning', label: 'S1 ink-line opening', from: 0, duration: 220, component: SceneOpen },
    { id: 'card1', label: 'Title card 1', from: 220, duration: 55,
      component: TitleCardUnit,                     // component that takes props
      props: { text: 'All your team’s research, *one* place to go.' },  // actual value in the final film
      schema: [{ type: 'textarea', key: 'text', label: 'Copy', default: '' }],
      durationProp: 'duration',                     // inject the clip duration into this prop (the tail fade follows it)
      cardId: 'title-card', cardName: 'Title card' },     // all four title cards share one card
    …
  ],
  transitions: [...],                // transition layer (flash white / light bar), same structure as above
  captions: [...],                   // captions / narration bars
  overlays: [...],                   // overlays present throughout the film (grid / vignette)
  sfx: SFX.map(s => ({ from: s.from, duration: 90, src: `audio/${s.src}`, volume: s.volume })),
  bgm: [{ from: 0, duration: TOTAL, src: 'audio/bgm.mp3', volume: 0.34 }],
  order: ['transitions', 'captions', 'overlays'],   // overlay z-order (top→bottom), this is the default
  original: AiflMain,                // original composition, for parity comparison
};
```

**How far the example is parameterized**: the template's six scenes + title card + narration bar all
export `*_DEFAULTS` (copy / font size / palette) and read them as props with defaults; the manifest
schema references the same object directly — what you change in the properties panel is what's on
screen; easing / timing / camera keys are not exposed. The demo's scene constants (`CONFIG` / top-level
`const`) can be wired in by lifting them into `DEFAULTS + Partial<typeof DEFAULTS>` following this
pattern.

**Same-source principle**: every table in the manifest is `import`ed from Main.tsx (`SHOTS` /
`CAPTIONS` / `SFX` / the title card copy table); don't hand-copy a second version. Example:
`template/src/workbench.ts` + `template/src/aifl/Main.tsx` (`AIFL_SHOTS` / `TITLE_CARDS` / `CAPTIONS` /
`SFX` / `FLASH_CUTS` / `sfxDuration` are all `export`ed; render and manifest use the same data).

**Version criterion**: when opening with `?import=project`, re-import only if the saved `source` differs
from `manifestKey(manifest)`. key = name + total frames + `revision`; when `revision` is not set, the
manifest content hash is used (timeline / label / props / grouping topology of unit→card / component
displayName / sound effect table) — changing a shot position, copy, or sound effect, or swapping a
component, counts as a new version; the old save is pushed onto the undo stack and can be recovered
with ⌘Z.

**Grouping rule**: units sharing the same `cardId` (or the same `component` reference) share one
"final-film unit card", which appears once in the asset library and can be dragged onto the timeline
again; `label` is the display name on the timeline (Chinese or English both fine: the workbench
defaults to an English UI, and at display time translates Chinese labels into the current UI language
(English / Russian) using the dictionary in `workbench/src/i18n.ts`, showing them as-is if not found).
Card id is `proj:<kind>:<cardId|first unit id>`; when an explicit `cardId` collides with another
group's first unit id (or unit ids repeat), the later group gets a `~2` suffix and a console warning —
give the unit a different id or write an explicit `cardId`, don't rely on the suffix.

**Asset paths**: `sfx[].src` etc. are always relative to the project's `public/` (the workbench links
the project's `public/*` into its own `public/`). The `*word*` notation in caption/title card copy is
Ink Press title cards' emphasis-word DSL (`parseWords`); other projects can define their own DSL, as
long as props are strings/numbers/booleans they can go into the properties panel.

## 3. How to write shots when making a new film (so it is "editable in the future")

When implementing each shot in pipeline stage 5:

1. **Context-level parameters → props (with defaults)**: copy, color, font size, position, toggles, data
   (for multiple entries use a line-by-line text DSL). **Keep rhythm critical parameters as constants**
   (pop-in duration, stagger interval, easing curve, camera path) — they determine the motion quality,
   and exposing them makes them easy to break. This matches talkcraft's "FIXED / open" split.
2. **Actually use `duration`/`dur`-style props** (compute the exit fade from it), and declare
   `durationProp` in the manifest so that when a clip is lengthened the fade moves with it instead of
   staying at the original duration.
3. **Write the timeline once**: `SHOTS` in `timeline.ts`/`Main.tsx` is the single source of truth; SFX
   pin frames, the caption table, and transition points are all derived from it and `export`ed;
   `workbench.ts` only imports + adds component/schema.
4. **Pure, deterministic**: don't read `useVideoConfig().durationInFrames` to make absolute-time
   assumptions (the motion-lab family's `useT()` normalization is the exception and is handled correctly
   by the workbench: lengthening a clip = slowing the animation).
5. Run `npm run parity` (§5) once before delivery to confirm the split is lossless.
6. **Live preview must keep up**: the Player is a real-time compositor; unlike rendering, it doesn't wait
   for each frame to finish rasterizing before capturing. Procedural gradients / `backdrop-filter`
   covering a giant surface (thousands of px across) inside a 3D layer like PageCam that changes `zoom`
   every frame will flicker in and out entirely when Chrome's rasterizer can't keep up — the Ink Press
   template's S3 metal desktop used to flicker wildly in preview for this reason, while every other shot
   in the film had zero anomalies (measured by per-frame brightness pulses with CDP screencast). For this
   kind of purely decorative repaint content, branch on `getRemotionEnvironment().isRendering`: render
   with the original effect, preview with a solid color / lighter stand-in, keeping geometry and timing
   unchanged (`METAL_PREVIEW` in `SceneFlyIn.tsx` is the example). parity only compares render output, so
   it still holds.

schema field types: `text` / `textarea` / `number` (min/max/step/unit) / `slider` / `color` /
`select` (options) / `boolean`, defined in `workbench/src/cards/types.ts`.

## 4. The motion library (demos/) inside the workbench

`scripts/gen-index.mjs` scans `demos/<category>/<card>/<component>.tsx`; anything exporting
`<component>: React.FC` (with no required props) is wired in as a card (150 of 152 tsx files wired in:
`ClipCardLooping` needs real mp4 assets and `page-waterfall-wall/VerticalTicker` is a helper component,
both skipped). The Chinese name/category/one-liner come from the gallery's `library.json` +
`translations.js`; previews use `gallery/media/<style>.mp4` (fetch with `gallery/fetch-media.sh` first,
otherwise the Player loops in real time). Duration resolution chain: demo's exported
`*_DURATION|*_DUR` → the shot card md's "Duration:" `NNNf` → the file's `const *DUR*` → default 150f;
the source is recorded in `DEMO_MODULES[].durationSource`, and the clip can be trimmed at any time once
on the timeline. All demos have an empty schema (time/layer editable, properties not editable) — to tune
properties individually, lift CONFIG into props per §3 and add `export const schema`… currently not read
automatically; that's a future extension point.

The workbench ships 4 built-in parameterized native cards: generic text, Ink Press title card, narration
caption bar, warm-white flash transition (`workbench/src/cards/inkpress/`, sourced from template
components, motion identical per character, copy/color/font size open).

## 5. Export, Studio, and lossless verification

- **Export final film**: "Export final film" in the top bar → starts the Remotion CLI inside the dev
  server to render the current project (`workbench/exports/`). Before rendering, `public/` is
  dereferenced and synced to `.render-public/` (Remotion's static server refuses to serve symlinks).
  `remotion.config.ts` matches the template: jpeg frames, ANGLE GL, concurrency 4.
- **Remotion Studio**: `cd workbench && npm run studio` — `Main` (pastes the project JSON),
  `ProjImported` (the just-imported final film), `ProjOriginal` (the original composition) + one
  composition per card (schema auto-converted to Zod, tune in the official Inspector).
- **Lossless verification**: `npm run parity -- --frames 150,240,470,1000` renders the same frames from
  `ProjImported` and `ProjOriginal` as PNGs and compares them pixel by pixel (requires python3 +
  Pillow); fewer than 0.1% differing pixels counts as a match. Exit code 0 = match / 1 = differences /
  2 = inconclusive (missing Pillow, comparison not run) — it never fakes a green. Run it once after
  changing the manifest or the timeline in Main.tsx.

## 6. Known limits

- Clips may overlap on the same track (use multiple tracks for layering); speed change is a uniform
  remap (no speed curves).
- The card library (demo / native cards) is authored at 30fps (`CARD_FPS`), while final-film unit cards
  use the final film manifest's fps (`CardDef.sourceFps`); when the project fps differs, dragging a card
  onto the timeline converts the duration via `clipDefaultsFor` and applies an inverse speed change, so
  playback speed stays the same; media cards (video / audio / image, `timing: "realtime"`) only convert
  duration, no speed change. Freeze does not change `useVideoConfig().fps`; if a card times things in
  seconds via `spring({fps})` etc., the rhythm shifts in non-30fps projects — the properties panel warns
  about this, and final-film units are unaffected (fps matches the project). Timecode / segment seconds /
  preview headroom are all computed at the project fps.
- `open.mjs` only restarts a dev server it started itself (`.dev.pid` + process command-line check); if
  the port is held by a manually started server it exits with an error, because the `@proj` alias is
  fixed at vite startup and a refresh won't switch projects.
- Audio clips are trimmed to the final film's total length on import (in the original film,
  `<Sequence>`s beyond the composition tail are already cut).
- The grayscale textures demo cards need (`textures/live/*.png`): if the project has its own
  `public/textures`, the project's wins; otherwise the workbench falls back to linking `demos/_textures`;
  when a project texture and a demo texture share a name but differ in image, the demo preview gets
  "re-skinned".
- The project's `src/` is bundled into the workbench via symlink, and `react`/`remotion` resolve to the
  workbench's node_modules (remotion 4.0.484 / React 19); if the project uses packages other than
  `@remotion/three`, `three`, `@remotion/motion-blur`, `@remotion/google-fonts`, install the same
  versions in `workbench/` first.
- Division of labor with the JianYing export (`jianying-export.md`): JianYing (CapCut CN) is for users
  who want to keep editing in an external editor; the workbench is for users who want to change a few
  things in a local browser and get the film out, and it can edit parameterized properties inside a shot
  (JianYing can only change speed for a whole segment).

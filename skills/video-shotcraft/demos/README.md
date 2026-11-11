# demos/ — Reference implementation source for shot cards

Most shot cards point to this directory from their “reference implementation” section; always read the card first, then use the exact path it gives to locate the right
demo file — never assume the directory structure from the card name alone. The components here are tuned Remotion implementations —
**read the exact source before using a card** (SKILL.md principle 5).

`_legacy/` keeps retired shot cards only for old workbench projects; it is not part of the current shot library and must not be used to choose cards for new films.
It is excluded from the asset library, the gallery, and the demo smoke-render scan; see [`_legacy/README.md`](_legacy/README.md) for compatibility notes.

Usage: copy the .tsx you need into your Remotion project (30fps / 1920×1080), register it as a Composition, and it's ready to run. Every component does `export const <Stem>: React.FC` and also exports
`<UPPER_SNAKE>_DURATION` (frame count at 30fps); use it directly when registering:

```tsx
import { BlurSlide, BLUR_SLIDE_DURATION } from './blur-slide/BlurSlide';
<Composition id="BlurSlide" component={BlurSlide}
  durationInFrames={BLUR_SLIDE_DURATION} fps={30} width={1920} height={1080} />
```

All animation is a pure function of the frame (no true randomness / no Date), rendered deterministically frame by frame. In 2026-10 the whole library went through two rounds of revision comparison;
for each shot the author picked one version to ship — original / first pass (texture polish) / second pass (film-grade redesign) — and 66 shots were removed
(decision log in `shot-polish/decisions.json`). A brand replacement followed: any logo / brand name appearing on screen is now
video-shotcraft, and suitable copy was replaced with its taglines — to use these for your own product, swap the pieces in `Brand.tsx` for your mark and copy.

Shared dependencies (when copying a demo, bring along the ones it uses and update the import paths):

- `_fixtures/Brand.tsx` — video-shotcraft brand pieces: the `镜刻` (“Frame Chisel”) mark `<ShotcraftMark>` (can be drawn in segments), wordmark
  `<ShotcraftWordmark>`, brand colors `BRAND`, and tagline library `PITCH` (spec in `assets/brand/BRAND.md`). Depends only on react.
- `_fixtures/Look.tsx` — the second-pass visual system: 8 palettes `LOOKS` (dark: midnight / aurora / ember / graphite / lime;
  light: paper / porcelain / sand), type scale `TYPE` and `type()`, stage `<Stage>` with key light / rim light / horizon light band / vignette / grain,
  perspective grid floor `<GridFloor>`, deterministic floating dust `<Dust>`, single light sweep `<Sheen>`,
  per-character / word / line reveal `<TextReveal>`, `stagger` / `springAt` / `glow`. All second-pass demos import it; depends on `./Polish`.
- `_fixtures/Polish.tsx` — texture utility kit: Bezier easing `EASE` / `ramp` / `mix` / `velocity`, velocity-based directional blur
  `SpeedBlur`, `softShadow` / `hairline` / `surface` material helpers, `Grain` / `Vignette` / `Backdrop`. Depends only on remotion + react.
- `_fixtures/Fixtures.tsx` — fake UI scene components (FakeDashboard / Card / TitleBlock / G palette); the sidebar / top bar carry the
  video-shotcraft mark and name (depends on `./Brand`). About twenty demos from the first-pass / original releases use it.
- `_fixtures/Motion.tsx` — `DesignStage` on 480×270 design coordinates + E easing table / seg / lerp / rand / useT.
  Used by the Motion-family demos from the original / first-pass releases (fracture, bezier-source-converge-merge, radial-wave, and a dozen or so more).
- `_fixtures/PageCam2D.tsx` — 2.5D page camera (same coordinate math as template's PageCam, self-contained).
  Used by spotlight-hero-card / type-and-filter / row-embed / list-stack-press / outro-group-photo-launch.
- `_textures/` — real page screenshots and `live-layout.json`. Demos that use `staticFile('textures/live/xxx.png')`
  (both crash-zoom-punch variants / depth-layer-moves / shot-transitions hard-brake whip pan / speed-ramp-freeze freeze annotation /
  spotlight-hero-card / type-and-filter / deck-deal-flyin / row-embed / list-stack-press /
  document-typewriter-reveal / page-waterfall-wall / outro-group-photo-launch) require copying the same-named files under `_textures/`
  into your project's `public/textures/live/`. The screenshots represent “existing product pages” (aesthetic principle Q1); the site name in the page header has been changed to the
  video-shotcraft mark + wordmark (the weekly report page is titled Shotcraft Weekly), and the rest of the page content is untouched.

A few demos use `@remotion/motion-blur` (CameraMotionBlur), which requires
`npm i @remotion/motion-blur`. The list (4 files / 4 cards):

- `camera/space-camera-moves/DroneDiveLanding.tsx`
- `opening/crane-rise-reveal/CraneRiseReveal.tsx`
- `opening/fracture/Fracture.tsx`
- `opening/magician-card-flourish/MagicianCardFlourish.tsx`

All other fast motion uses a directional blur computed from the measured velocity (`SpeedBlur` or a local implementation) — CameraMotionBlur's multi-sampling
is expensive and tints the whole frame gray/yellow on near-static frames.

Fonts: only the system font stack is used (SF / Helvetica Neue / Iowan Old Style / Avenir Next Condensed / Futura and other macOS built-ins),
with no dependency on `@remotion/google-fonts`. A few demos hard-code glyph widths / glyph-center coordinates measured on the local SF Pro (such as letter-drop-physics,
letterform-zoom, beat-step-list-theme-cycle, pill-chip-slot-cycle-handled); when changing the font or size, re-measure following the comments.
The variable-weight animation (font-weight-pump) relies on the system variable font and falls back to stepped weights when it is unavailable.

## Real video footage (ClipCard, assets/lib/ClipCard.tsx)

All 152 shot cards in the library originally assumed their subject was a DOM/SVG construct or a page screenshot; none could
carry real mp4 footage directly. `assets/lib/ClipCard` adds that form: it wraps a video in a
rounded “card”, letting camera-move skeletons tuned for rectangular card elements (spotlight-hero-card /
magician-card-flourish / neon-frame-orbit-drop / quad-split-parallel-scenes)
drive real footage unchanged. Copy `assets/lib/ClipCard.tsx` into your project to use it.

```tsx
import { ClipCard } from './assets/lib/ClipCard';

// Put footage at public/clips/demo.mp4; when the footage is shorter than the shot, pass loopDurationInFrames to enable
// crossfade looping (OffthreadVideo has no loop prop and freezes when it ends)
<ClipCard src="clips/demo.mp4" size={560} caption="AI generated"
  loopDurationInFrames={60} durationInFrames={120} />
```

| Parameter | Default | Description |
|------|------|------|
| `src` | required | Video path under public/ (resolved by staticFile) |
| `caption` / `captionSize` | none / 17 | Mono subline below the card; for small cards / distant camera setups, raise captionSize to ≥32px (Q11) |
| `size` / `radius` | 560 / 20 | Card edge length (for square footage) / corner radius |
| `muted` | true | When `false`, loops crossfade complementary audio instead of stacking two full-volume tracks |
| `startFrom` | 0 | Frame of the video to start from (trim) |
| `loopDurationInFrames` | none | Playable length of the video (composition frames) → enables looping |
| `loopCrossfadeInFrames` | 8 | Number of overlapping crossfade frames between loop layers |
| `durationInFrames` | Composition duration | Duration that encloses the shot — **always pass it**; otherwise a short shot inside a long project generates an invisible layer |

Known pitfalls:
- When `durationInFrames` is omitted, layer count is computed from the total Composition duration (the short-shot-in-long-project problem).
- When `startFrom` ≥ playable length, or step < crossfade, playback automatically falls back to a single layer (no looping).
- Looping footage should be 30fps and square (camera skeletons are calibrated for square cards).

Reference demo: `demos/ui-entrance/clipcard-looping/ClipCardLooping.tsx`
(three regression scenarios: muted=false looping, startFrom>0 + looping, short Sequence in a long Composition).

## Testing and verification

1. **Type checking** (`pr-checks.yml` verify job): every `find demos -name '*.tsx'` result
   goes through `tsc --noEmit --strict`. New demos must pass strict compilation.
2. **Render smoke test** (`assets/scripts/smoke-render-demos.py`): scans every demo with a duration
   export (`_DURATION` / `_DUR`), auto-generates `template/src/smoke-root.tsx`
   registering all of them, renders the first frame of each with `remotion still`, and asserts the output is non-empty and the process doesn't crash —
   catching demos that “compile but don't run” (invalid composition id, missing runtime import,
   missing texture). Run the full set locally:

   ```bash
   # Requires template dependencies + motion-blur (installed temporarily in CI)
   cd template && npm ci && npm i --no-save "@remotion/motion-blur@$(node -p "require('./package.json').dependencies.remotion")"
   cd .. && python3 assets/scripts/smoke-render-demos.py        # full set
   python3 assets/scripts/smoke-render-demos.py --subset BlurSlide,GlitchCycle  # subset
   python3 assets/scripts/smoke-render-demos.py --list          # list renderable demos
   ```

   When `--subset` points to a demo that doesn't exist / isn't found, the script exits with code 1 (an explicit error).
   Demos that need real mp4 footage (such as ClipCardLooping using `public/clips/`) are skipped
   and reported in the output without blocking the full run.

# template/ — Final film template Ink Press: paper-ink morning-reading product promo (36.2s)

An accepted, complete promo project serving as a template for "extremely close reproduction": swap in
screenshot assets from another web/desktop product and adapt shot by shot following this document
to get a final film of the same quality.

- Specs: 1920×1080 @ 30fps, 1085 frames (36.2s), SFX-only (no-BGM version)
- Style: paper-ink amber (paper base `#f2eee6`, ink text, large serif headings, amber accent color)
- Run it: `npm install && npx remotion studio src/index.ts` (preview)
  / `npx remotion render src/index.ts AiflPromo out/promo.mp4` (render)
- Acceptance still: `npx remotion still src/index.ts AiflPromo out/qa/f150.png --frame=150`

## 1. Film structure (AIFL_SHOTS in src/aifl/Main.tsx)

Energy skeleton: brand opening (low) → three feature segments alternating with title-card breathing beats (mid-high/low) →
closing assembly pushing to the film's peak. At the two wordmark moments (opening, closing), hold a full 1s after settling.

| # | Frame range | Duration | Scene file | Content | Corresponding shot card |
|---|--------|------|----------|------|-----------|
| 1 | 0–220 | 7.3s | live/SceneOpen.tsx | Ink-line drawing + wordmark stamp opening → dashboard wide shot → spotlight hero card (hover + light beam sweep + settle) | brand-ink-open / spotlight-hero-card (see aesthetic rules Q2 for the HD rasterization technique) |
| 2 | 220–275 | 1.8s | PaperTitleCard.tsx | Title card 1 "All your team's research, one place to go." | paper-title-card |
| 3 | 275–465 | 6.3s | live/SceneFlyIn.tsx | Card-deck close-up orbit → cards dealt flying into grid → scroll → search typing → filter → click push-in | deck-deal-flyin / type-and-filter |
| 4 | 465–565 | 3.3s | live/SceneDetail.tsx | Detail page macro close-up, row elements embedding one by one | row-embed |
| 5 | 565–620 | 1.8s | PaperTitleCard.tsx | Title card 2 "Paper Radar…" (with a DigitRoll number sub-label) | paper-title-card |
| 6 | 620–725 | 3.5s | live/ScenePapers.tsx | Paper radar list stacking/pressing in + counter settling | list-stack-press |
| 7 | 725–775 | 1.7s | PaperTitleCard.tsx | Title card 3 "Every project, linked to your weekly report." | paper-title-card |
| 8 | 775–885 | 3.7s | live/SceneWbr.tsx | Weekly report page "writing itself" typewriter reveal + past weekly reports popping into the sidebar one by one | document-typewriter-reveal |
| 9 | 885–940 | 1.8s | PaperTitleCard.tsx | Title card 4 "The whole team, on the same page." | paper-title-card |
| 10 | 940–1085 | 4.8s | live/SceneOutroLive.tsx | Defocus → element group-photo assembly → letterpress wordmark slamming down (riser→impact→sparkle) → 1s hold | outro-group-photo-launch |

Overlays (all managed declaratively in Main.tsx, and all `export`ed — the `src/workbench.ts` manifest
imports from here, and the motion workbench uses it to split the final film into multiple tracks; see ../references/workbench.md):
- **TITLE_CARDS**: copy table for the four title cards (`*word*` = amber italic emphasis word, parsed by `parseWords`),
  card2 has a sub-label + rolling numbers
- **CAPTIONS**: 6 full-width bottom commentary captions (absolute frame-number table), laid over the feature segments; not added on title-card/outro segments
- **FLASH_CUTS / FlashCut**: 4 warm-white flash transitions, `from = cut point − 5`, straddling the seam with 5f on each side
- **SFX pin-to-frame table**: 30+ entries of `{from, src, volume}`, each commented with the corresponding on-screen action;
  long keyboard samples are truncated per context with Sequence duration (`sfxDuration`: 24f/44f)

## 2. Shared foundation components

| File | Purpose | Key points |
|------|------|--------|
| live/Scene*.tsx · PaperTitleCard · Caption | Each scene exports `*_DEFAULTS` (copy / font size / palette) and reads them via props with defaults; the `src/workbench.ts` schema references the same objects directly, so the workbench property panel edits exactly these. Easing / durations / camera keys are not exposed | When changing products, edit DEFAULTS first rather than scattered literals; color values are the sRGB render values of the original oklch tokens (ink #13110f · amber #955905 · gray ink #65635f · deep amber #ae6700) |
| live/PageCam.tsx | 2.5D page camera — the foundation of every "real page" shot | Full-page screenshot + interpolated camera moves over keyframes `{frame,cx,cy,zoom,rotX/Y/Z,persp}`; children are positioned in page CSS px (same coordinate system as layout.json); **3D mode uses CSS `zoom` for layout-level magnification** (transform scale downsamples first and then upscales, blurring text — see aesthetic rules Q2 for the root fix); optional dof top gradient blur band |
| PaperTitleCard.tsx | Title-card breathing beat | Serif large text enters word by word; accent words in amber; can carry a DigitRoll number sub-label |
| FlashCut.tsx | Warm-white flash transition | Covers only the 10f on both sides of a hard cut; never used as decorative lighting |
| Caption.tsx | Full-width bottom commentary | Small monospace text + letter spacing, with a light push on entrance and exit |
| DigitRoll.tsx | Odometer-style number roll | Rolls digit by digit and settles |
| live-layout.json | Page element coordinate table | Each element `{x,y,w,h}` (full-page CSS px coordinate system) + pageH per page; the scene code imports it to determine fly-in targets / mask positions |

## 3. Asset list (public/)

- `textures/live/*.png` — full-page 2x screenshots (projects-full / detail-full / papers-full /
  wbr-full), element slices (card1–10, paper1–5, float-*, nav), empty board
  (projects-empty), HD close-up card (card4-hires, captured separately at 4x)
- `audio/*.mp3` — the 11 SFX used in this film (legacy fixed dependencies; sources and unverified items are listed in `public/audio/ATTRIBUTION.md`)

> Note: the screenshot assets in this template come from an internal research management tool (the data is fictional demo data).
> Before distributing the final film externally, be sure to replace the whole set with the target product's own screenshots.

## 4. Replacing the product reproduction guide (the shortest quality-preserving path)

1. **Capture assets** (see ../references/pipeline.md stage 4 for the specific capture method; the template route only borrows
   the capture method and does not execute free creation's stages 0–3):
   copy `../assets/scripts/capture-template.mjs` into the target product project, change BASE_URL
   and the selectors, and produce the trio — full-page 2x screenshots, transparent-background element slices, and layout.json.
   Name the assets to match this template (projects-full/detail-full/…) so they can directly overwrite public/.
2. **Swap the layout coordinates**: replace `src/aifl/live-layout.json` with the new layout.json.
   All fly-in targets / mask positions / floating element positions in the scene code read from it; change the coordinates and the animation follows.
3. **Adapt shot by shot** (in the order of the table in section 1):
   - For each shot, **first read the corresponding shot card in full + the scene source**, understand what the parameters mean, then change them;
   - Must change: PageCam keys (redefine cx/cy/zoom for the new page composition),
     element slice filenames, card count/slot loop, copy;
   - Do not touch: easing curves, duration ratios, hold frame budgets, SFX pin-to-frame structure —
     these are where the quality comes from; changing them means redoing all the tuning.
4. **Copy**: the `TITLE_CARDS` table (title cards, `*word*` marks emphasis), the CAPTIONS table, outro brand name/tagline.
   If the shot structure changes, update `src/workbench.ts` accordingly (add a line `scene(...)` for a new shot; title cards follow `title(...)`),
   then run `cd ../workbench && npm run parity` to confirm the split is lossless.
5. **Re-source the sound effects**: for a new product, source from Freesound following `../references/sfx-sourcing.md`, download into
   this project's `public/audio/sfx/` and keep the provenance/attribution list. Keep the SFX action semantics and pin-to-frame structure,
   update `src`, duration and gain, and re-align to the new files' peaks. The legacy audio is kept so the template can be previewed and regression-tested as-is;
   if the user explicitly asks to reproduce the original sound, honor that request and verify the original license.
6. **Acceptance**: after each shot is changed, self-check with `npx remotion still` stills (at least
   mid-entrance / action peak / after settling, three frames per shot); after all changes, render the full film + review ffmpeg-extracted frames;
   finally go through the checklist against ../references/aesthetic-rules.md.
7. **Timing changes**: when adding/removing shots, shift the from values of AIFL_SHOTS globally (it is the single source of truth),
   and the absolute frame-number tables of CAPTIONS/SFX/FlashCut shift with it — it is best to finalize the new timeline before touching
   the SFX table (every picture change re-lays the whole pin-to-frame table).

## 5. Quality checklist (hard requirements when reproducing)

- Text must stay sharp under 3D/magnification: 2x full-page textures + PageCam layout-level zoom +
  separate 4x captures of close-up elements; all three are required
- Always breathe after settling: wordmark hold ≥30f, bulk motion endings ≥15f of stillness
- One animation technique plays the lead only once per film
- Fly-in elements must land in the page's real slots (layout.json coordinates); no floating in mid-air
- SFX use cinematic vocabulary (whoosh/impact/riser/sparkle/transition);
  game UI timbres are forbidden; the ending always uses the riser→impact→sparkle phrasing
- If the reproduced film adds BGM, always deliver two versions at final render: with-BGM + no-BGM (SFX kept);
  wrap the BGM `<Audio>` in the `bgm` inputProp and render the no-BGM version from the same timeline:
  `--props=props-nobgm.json` (contents `{"bgm":false}`; on Windows, inline JSON
  has its quotes stripped by the shell, so use a file)
- Deterministic rendering: no Math.random/Date.now; all pseudo-randomness uses fixed seeds

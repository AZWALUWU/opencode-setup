# pipeline — eight-phase production pipeline

Eight phases; directional questions never enter the expensive per-shot phase.
Empirical details come from retrospectives on several delivered promos (for a template film, see `template/`).

## Contents

- Phase 0: Product understanding and execution constraints
- Phase 1: Visual direction and styleframe
- Phase 2: Feature-to-shot mapping
- Phase 3: Storyboard and production sign-off
- Phase 4: Final asset capture
- Phase 5: Per-shot implementation
- Phase 6: Sound design
- Phase 7: Independent final review and delivery

This file is the complete pipeline for **autonomous free creation**: the Agent makes the
Phase 0–3 judgments on its own from the project content and records them, without waiting
for user confirmation at each phase, then moves continuously into Phases 4–7. Any purpose,
audience, feature, aspect ratio, audio or data requirements the user has already given are
hard constraints.

Using the Ink Press template directly does not enter this pipeline; follow the original
replacement workflow in `template/TEMPLATE.md`. Where the template doc references Phase 4,
it borrows only the asset capture method from it.

**When guided co-creation enters this file from `guided-free-creation.md`, do not rerun
from the top.** That workflow has already completed and confirmed Phases 0–3; continue
directly from Phase 4 final asset capture, without re-asking or redesigning.

Two execution principles (absorbed from real-world retrospectives):

1. **The final design spec and the storyboard together constitute production sign-off.**
   The storyboard table lives in the design spec
   (`| # | time | shot | key motion |`, four columns); confirming sign-off does not reopen
   already-confirmed business or creative questions, only resolves the open items
   implementation needs.
2. **Acceptance runs throughout, not as the last phase.** Every shot task ends with a
   visual check of a still frame from `npx remotion still` (outputs archived by version in
   `out/qa/`), and after each round of feedback edits the whole film is re-rendered.
   Phase 7 merely upgrades this continuous practice into a formal self-check report
   against aesthetic-rules.md.

Also note the flexible ordering: a styleframe can start with HTML and a few safe
pre-check assets; what matters is that **before per-shot implementation begins, the final
assets must be captured according to the finalized storyboard**—if an asset-direction
error only surfaces in the per-shot phase, the cost is scrapping the whole set of scenes.

---

## Phase 0: Product understanding and execution constraints

Before writing video code or capturing final assets, inspect the project read-only:
positioning, main features, page states, visual tokens, startup method and data risk.
From the project evidence and the user's existing description, produce a product brief and
a requirements-to-execution decision table, making explicit the actual impact on this film
of purpose, audience, core selling points, must-show features, duration/aspect
ratio/language, audio and data policy.

In autonomous free creation, the Agent makes dynamic judgments on the open items and
writes them into the design spec, without pausing for user confirmation. If the user
specified a BGM, analyze its rhythm first per `references/music-beat-sync.md`; if not, the
Agent selects one in Phase 6 based on the product and release context. Public demo data may
be used once its public nature is confirmed; customer, personal, internal, secret, live or
other sensitive data must first be fabricated, anonymized or frozen.

**Output**: product brief; requirements-to-execution decision table; explicit data and audio constraints.

---

## Phase 1: Visual direction and styleframe

**Goal**: lock the film's palette, typography, light feel and camera-move character with
the cheapest possible artifact, so that all directional arguments happen before the first
line of Remotion code is written.

**Steps**:

1. Generate up to 3 text directions based on the current project. Each direction carries a
   set of **motion personality tokens** (for the derivation method see the
   "brand → motion parameters" table below), but do not make Ink Press a fixed option.
2. The Agent picks the most suitable direction based on the product's visuals, purpose and
   audience, and writes the choice and trade-offs into the design spec; it does not pause
   for the user to choose.
3. For the chosen direction, **do not render video and do not write Remotion code**; write
   a pure HTML/CSS styleframe page containing 2–3 static 1920×1080 key frames.
4. Screenshot with Playwright/Puppeteer to verify typography, palette, materials,
   composition, light feel and information density; easing and camera-move speed are still
   judged from tokens, Gallery clips or short motion tests. If a strict brand guideline or
   a clear reference film already exists, you may skip the styleframe after recording the
   reason.
5. If the user supplied a reference film: download it, pull frames with ffmpeg
   (`select=eq(n,…)` for ~100 frames, `tile=4x5` to build contact sheets), do a motion
   breakdown of each animation/transition/effect, and write a three-column
   "technique | reference implementation | trade-off" table into the design spec—**adapt
   selectively, never force-apply**. The same goes for image references: it describes the
   feel of "a certain kind of shot", not a style mandate for the whole film.

**Brand → motion parameter derivation**. Don't pick easing/durations by feel; first place
the brand on two axes, then start from the nearest preset:

- **Energy axis**: low (steady/premium/institutional) ↔ high (sports/startup/entertainment)—
  determines duration, overshoot, squash amount;
- **Tone axis**: serious (finance/healthcare/enterprise) ↔ lively (consumer/social/kids)—
  determines path curvature and how many secondary actions. The product's visuals are
  themselves evidence (sharp geometry → engineered feel; rounded corners + bright colors →
  soft and lively); brand words the user says override visual inference.

| Preset (category) | Main duration @30fps | Entrance easing | Overshoot | squash |
|---|---|---|---|---|
| Professional trust (fintech/enterprise/B2B) | ~21f | bezier(0,0,0.2,1) | 1.0, no bounce | 0 |
| Refined premium (luxury/fashion) | ~48f | bezier(0.4,0,0.6,1) | ≤1.02 | 0 |
| Energetic bold (sports/games/startup) | ~18f | bezier(0.16,1,0.3,1) | 1.12 | 0.25 |
| Playful cheerful (consumer/social) | ~27f | bezier(0.34,1.56,0.64,1) | 1.08 | 0.18 |
| Calm caring (health/education) | ~42f | ease-in-out symmetric | 1.0 | ≤0.04 |
| Approachable friendly (small business/community) | ~26f | bezier(0.25,0.46,0.45,0.94) | 1.04 | 0.08 |

Usage: pick a preset → fine-tune along the two axes → write the tokens into the design
spec. Two self-checks: ① describe the final film's motion in three words—do they match
the brand words; ② the same token set must govern entrance/transition/hold rhythm at
once—one brand, one motion voice; mixing two sets reads as a patchwork. Note that when a
preset value conflicts with a hard precedent in the library, the precedent wins: where a
landing should bounce, y1 must be >1; "professional trust doesn't bounce" refers to
fade/slide-type moves with no landing metaphor.

**Output**: styleframe for the chosen direction; palette/typography/light tokens + motion
personality tokens; (when there is a reference film) the motion breakdown table.

**Common pitfalls**:

- Using rendered video for style proposals: too expensive, and the psychological cost of
  changing direction is high too. Static frames are enough to set the tone.
- Applying a reference-driven style move globally in one cut: stylized camera angles are
  decided per shot (information-dense list/stacked shots read better straight-on).

---

## Phase 2: Feature-to-shot mapping

**Goal**: choose a suitable motion grammar for each must-show feature, without writing the
full storyboard ahead of time in this phase.

**Steps**:

1. **First list the product features, mapping each to a shot.** Missing a core feature
   means rework; one animation technique (fly-in/stack/page-flip) gets to be the
   protagonist only once in the whole film—homogeneity is a rework signal.
2. Scan the frontmatter of every card in `references/shots/`, and based on purpose,
   energy, suggested duration, constraints and required page state, pick a primary and a
   backup card for each feature; the Agent decides autonomously and records the rationale.
3. Read the selected cards in full and locate the exact demo source code per "reference
   implementation". If no card fits, you may write a new one, but must state the scope and
   validation risk in the design spec.

**Output**: feature-to-shot mapping table; selected card names, variants, demo source and
reference clip locations.

---

## Phase 3: Storyboard and production sign-off

**Goal**: arrange the finalized features and shot mapping into a complete shot sequence
with an energy curve, and turn it into a frame-level implementation plan. In autonomous
free creation the Agent signs off on its own, without pausing for confirmation.

**Steps**:

1. First check `references/sequences/` for applicable sequence templates; if one exists,
   allocate slots and frame budgets per its fill-in workflow, then arrange the mapped shots
   as low-energy opening → alternating feature segments and breathing beats → high-energy
   close.
2. **When a BGM is already specified**: first produce a music structure table (full-energy
   downbeats/breakdown bar numbers, see music-beat-sync.md §2), anchor every shot boundary
   to a bar number, and give the strongest hits to the film's 2–3 big slams; the breakdown
   section is naturally a brand breathing beat.
3. Write the full storyboard table: shot order, duration, feature information, specific page
   state, shot card and variant, main action, asset source, captions, transitions and SFX.
   Each shot conveys only one primary motion.
4. When laying out the timeline **reserve hold/rest frame budgets**: brand wordmark landing
   hold ≥1s (30f), 0.5s of stillness after a batch of motions closes, opening subject
   action ≥3s. Rhythm rework is one-directional—too fast always means rework, slowing down
   has never been rejected.
5. After checking that the storyboard is consistent with the product brief, requirement
   decisions, visual direction and shot mapping, the Agent signs off on its own and
   translates the storyboard into a frame-level timeline in the implementation plan:
   `| shot | from | duration | content |` (for beat-synced films, express all from/to with
   `beatF(n)`), and assign each shot its source file and acceptance frame numbers.

**Output**: design spec (with style tokens + motion breakdown + storyboard table);
frame-level timeline.

**Common pitfalls**:

- Arranging shots by feel without checking the feature list: missed core features and
  homogenized animation techniques, either one means rework.
- Greedy opening: keep opening messages few and focused—one protagonist, one complete
  action arc.
- A duration budget without breathing beats: motion packed into every frame; adding holds
  per shot later means shifting frames across the whole timeline.

---

## Phase 4: Final asset capture

**Prerequisites**: the final design spec and storyboard have been signed off. In guided
co-creation, user confirmation is the sign-off; in autonomous free creation, the Agent
completes a consistency check and records it as sign-off. The few safe screenshots taken
earlier for styleframes may only validate direction and must not directly replace final
assets.

**Goal**: obtain, strictly per the final storyboard, the real page assets every shot
needs, including full-page textures, element cutouts and coordinate tables, laying the
foundation for 2.5D camera moves and page-space animation.

**Steps**:

1. Start the product's local dev server (for desktop products, use a window screenshot
   tool, also producing the same three-piece set).
2. Copy `assets/scripts/capture-template.mjs` into the project, change BASE_URL and the
   selectors, and run once to produce the three-piece set:
   - **Full-page 2x screenshot**: viewport 1920×1080, `deviceScaleFactor: 2`; before
     capturing wait for `document.fonts.ready` + 600ms settle, and for live-syncing pages
     wait an extra 1.5–2s.
   - **per-element cutout**: screenshot each element by semantic selector; use a
     transparent background for floating elements, and for shots needing "card flying into
     an empty board" also capture an empty backplate.
   - **layout.json**: record each element's `{x,y,w,h}` bbox in the full-page coordinate
     system and each page's `pageH`, for direct use by flight targets, mask positions and
     entrance regions.
3. Support incremental re-capture by page/element. Freeze, fabricate or anonymize live data
   sources per the Phase 0 data policy before final capture.

**Output**: `public/textures/` full-page images, element cutouts and empty backplates;
`layout.json`; a re-runnable capture script.

**Common pitfalls**:

- Doing full capture before the storyboard is signed off: page states and asset scope
  aren't settled yet, causing duplicate capture.
- Hand-building HTML to replicate existing pages: replication defaults to real screenshots;
  hand-built UI is only for non-replication scenarios.
- Live data sources not locked down, or capturing only full pages without recording layout
  coordinates.

---

## Phase 5: Per-shot implementation

**Prerequisites**: a runnable Remotion project (30fps, 1920×1080, `src/index.ts`
registering the Composition; a new project can be initialized with
`npx create-video@latest` and then have the `assets/lib/` components copied in; on the
template route, start directly from `template/`).

**Goal**: implement shot by shot along the frame-level timeline, proving quality as each
shot completes—acceptance starts in this phase, not at the end.

**Steps**:

1. **Resolve first, then read three times, for every shot** (hard rule, not skippable): use
   `gallery/api/library.json` to validate the card name and `style-key` → read the full
   recipe card → locate and read the full exact demo TSX per the card's "reference
   implementation" → copy the corresponding `assets/lib/` component into the project. Also
   save the Gallery reference clip path for that style, for implementation comparison and
   final review. Styles marked "reference only, custom implementation required" are not
   recommended by default; implement only after the user explicitly names them, and flag
   the risk; styles marked "missing preview" must not be claimed to be reproduced from a
   motion clip. The demo code is the tuned truth of the parameters (easing, timing ratios,
   mask-off timing, workarounds for known pitfalls are all in there)—adaptive changes for
   the target product are allowed, but the parameters flagged in the recipe card's "known
   pitfalls/critical parameters" must not be downgraded; the quality bar only goes up.
   Writing new code from the card name and your own understanding = throwing away all
   accumulated tuning; the measured feel is a notch worse.
2. **PageCam is the foundation of every "real page" shot**: full-page texture + keyframed
   2.5D camera + page-space overlay, with children positioned in page CSS px and sharing a
   coordinate system with layout.json.
3. **Still-frame acceptance (highest-frequency action)**: write 2 acceptance frame numbers
   into the plan for each shot; on completion run
   `npx remotion still src/index.ts <Comp> out/qa/<name>.png --frame=<N>` and visually
   inspect composition/artifacts/text sharpness yourself before calling it done. Archive
   still outputs by iteration version in `out/qa/`, so user frame feedback maps directly.
4. **Render the whole film after every round of edits**:
   `npx remotion render src/index.ts <Comp> out/promo.mp4`, then use
   `ffmpeg -i out/promo.mp4 -vf "select=eq(n,…)"` to pull key frames from the final film
   for review. The actual shape is "still the frames of whichever shot you changed, then
   re-render the whole film"—the cost is acceptable and seam surprises are eliminated.
5. Keep small tools for pixel-level self-checks: crop and zoom to check text sharpness,
   pixel-diff two frames, measure element bboxes against the composition.
6. **Iron rule of deterministic rendering**: no `Date.now()` / `Math.random()` /
   argument-less `new Date()`. All pseudo-randomness uses a fixed seed
   (mulberry32/hash functions, seed derived from the index), guaranteeing frame-by-frame
   reproducibility and zero jitter between renders.
7. Self-check as you go against `references/aesthetic-rules.md` (don't wait for Phase 7):
   landings that should bounce need easing y1 >1; crop light effects inside rounded corners;
   if text is blurry under 3D, check the rasterization path first (CSS `zoom` for
   layout-level scaling, not transform scale) rather than adjusting DoF.
8. For vague user feedback ("the first title"), confirm which object is meant before acting;
   if you change the wrong thing, immediately revert the whole commit and start over—don't
   patch the wrong version; keep each change in its own commit for clean rollback.
9. **Leave good interfaces for the post-delivery motion workbench**
   (`references/workbench.md` §2–3): write the timeline only once (`SHOTS` is the single
   source of truth; the caption table / SFX pin frames / transition points are derived from
   it and `export`ed); make the shot's context-level parameters (copy / color / font size /
   position) props with defaults, and keep rhythm critical parameters as constants; in
   `src/workbench.ts`, import these tables and add `component` / `props` / `schema` to each
   unit. The template route already ships this (`template/src/workbench.ts`); for free
   creation, write it after the timeline is finalized, and before delivery run
   `cd workbench && npm run parity` to prove the decomposition is lossless.

**Output**: per-shot commits; `out/qa/` still archive; a full-film render mp4 per round;
`src/workbench.ts` manifest.

**Phase output**: full-film rendered video (one per iteration) + key stills. Autonomous
free creation does not pause for confirmation on this output; user feedback, when offered,
goes into the next round. Users may give feedback by "posting frames captured from the final
film"; both sides review from frames.

**Common pitfalls**:

- Leaving first review to the user: before delivery you must pull frames and watch the film
  yourself; problems like "the shot angle is bad, and there's a little jitter" should not
  be discovered by the user.
- Skipping demo code and writing directly: the parameters were tuned through several rounds
  of real adjudication; a newly written version will almost certainly step back into known
  pitfalls.
- Product promos get no handheld shake by default; camera noise only when documentary feel
  is explicitly desired.
- Decorative glints/bloom sprayed everywhere: batch element entrances rely on the motion
  itself. A single high-quality light effect is fine; spraying them everywhere is cheap.
- Text blurring under 3D push-in: the root cause is texture source resolution/rasterization
  path; check the asset chain first (2x texture + CSS zoom + separate 4x capture of key
  elements), don't touch the camera and depth of field first.
- Fly-in animations ending in mid-air: elements must land in the real slot of the page
  layout (embed, settle, join the scroll flow); hovering above the page without landing
  looks fake.

---

## Phase 6: Sound design

**Goal**: BGM sets the film's energy skeleton, SFX are pinned to motion keyframes beat by
beat, and the timbre fits the "product promo" genre rather than UI event semantics.

**Prerequisites (the most expensive ordering lesson)**: **start only after the picture
timeline is locked.** Every time the picture moves, the whole pin-frame table must be
re-aligned. If the picture does change again, the closing action always includes
"re-align all SFX frame numbers"; audio-picture misalignment is a must-check item.

**Steps** (details and precedents in `references/sound-design.md`):

1. Read `references/sound-design.md` and `references/sfx-sourcing.md`, and search Freesound
   for SFX based on the actions, materials, durations and timbres in the storyboard. New
   projects do not pick sounds from templates or shared local libraries. Default to CC0;
   CC BY is allowed when attribution is acceptable; relevance and source match come first,
   download counts/rating counts are auxiliary only.
2. Download with `assets/scripts/sfx-source.py get` into the project's
   `public/audio/sfx/`, verify the license on the detail page, and save
   `audio-manifest.json` and `FREESOUND-CREDITS.md`. The script downloads MP3 previews—do
   not treat them as original lossless audio; when original quality is required, obtain it
   through the process the asset page supports and re-measure.
3. **BGM**: if specified, use the earlier rhythm analysis; if not, choose in line with the
   product direction, optionally from `assets/audio/bgm/`. Candidates must be auditioned
   under the final film, with volume leaving room for SFX/voiceover based on actual
   measurement. BGM is controlled independently by the `bgm` inputProp; deliver two versions
   from the same timeline—with BGM / without BGM (SFX retained).
4. Judge timbre by genre and actual sound source: camera-move whoosh, landing impact,
   build-up riser, light-effect sparkle, and transitions; clicks/toggles/cracks need
   foley. Synthetic feedback beeps only with a clear narrative reason.
5. **Central SFX table + relative pin frames**: `{ from, src, volume }[]`, with a per-entry
   comment naming the action, `from` using `SHOTS.x.from + offset` or `beatF(n)`, never bare
   absolute frame numbers; subtract source peaks and output-track offset per sound-design
   §4.6. Remotion uses fixed files inside the project.
6. The analysis records made at download time determine playback windows, gain and
   candidate peaks. For >5s action samples give `durationInFrames` explicitly; lay ambience
   by section; keep natural reverb tails on impacts. After processing, re-analyze and update
   file hashes and modification records; a 10ms energy peak is not LUFS/true peak, nor does
   it automatically equal a semantic landing point.
7. Prevent machine-gun feel in rapid sequences: alternate different samples, decrease
   volume, tie intervals to animation acceleration, collapse dense sections into a swoosh.
   In strong-drum films, only give SFX to actions unique to the picture; save accents for
   the few peaks in the storyboard.
8. Audition in the context of the final film and check peaks: confirm foley is audible, not
   clipping, and not covering necessary voice. Metadata and measurements cannot pass for
   audition conclusions; record honestly when a candidate hasn't been auditioned yet.
9. If the storyboard uses the closing three-beat pattern, use Freesound's
   riser→impact→sparkle against the actual actions; do not copy template source names/frame
   numbers. If a download fails, do not silently substitute from the old library; retry only
   the failed items based on the result.

**Output**: film with sound; SFX relative pin-frame table; in-project fixed audio, source
license list, credits file and analysis records. CC BY asset credits are provided with
delivery and go into the description or the film's credits at publication.

**Phase output**: full-film render with sound. Autonomous free creation continues into final
review without pausing for confirmation.

**Common pitfalls**:

- Pinning sound precisely before the picture is locked, then later changes miss the SFX
  re-check.
- Choosing a mismatched source based only on download counts, or mistaking synthetic beeps
  for real UI foley.
- Long samples without a playback window, or copying gain while ignoring the source's own
  peaks.
- Treating an MP3 preview as original lossless audio, keeping only search tags as the
  license, or leaving CC BY credit only inside the project.
- Referencing remote URLs directly in the render timeline, so network changes make the film
  unreproducible.

---

## Phase 7: Acceptance

**Goal**: upgrade the still/full-film self-checks that ran throughout into one formal
full-film pass, and also verify that the final film faithfully executes the product brief,
requirements-to-execution decision table, visual direction, shot mapping and storyboard
confirmed or recorded under the current mode; produce a report item by item against the
final review and aesthetic criteria, then do the final render and deliver.

**Steps**:

1. Render the latest full film and pull all key frames with ffmpeg (for each shot at least:
   mid-entrance, action peak, three frames after landing). For films with BGM, render both
   versions here—with BGM and without BGM (SFX retained). The no-BGM version is rendered
   from the same timeline via the `bgm` inputProp reserved in Phase 6: write a
   `props-nobgm.json` (contents `{"bgm":false}`) then
   `npx remotion render … --props=props-nobgm.json` (reliable cross-platform; on
   macOS/Linux you can also inline `--props='{"bgm":false}'`, but Windows shells strip the
   double quotes from inline JSON, so you must use a file). Don't create a separate
   project, don't strip the track afterward with ffmpeg. Name them distinctly (e.g.
   `promo.mp4` / `promo-nobgm.mp4`).
2. **Independent final review (mandatory)**: dispatch a clean-context subagent for
   third-party review. Do not give it the production process's justifications, edit history,
   or hints that it "should pass"; provide only: the latest final film (both versions for
   films with BGM, for A8 verification), the extracted key frames, creation mode, product
   brief, requirements-to-execution decision table, confirmed or recorded visual
   direction/tokens, styleframes or the reason for skipping, feature-to-shot mapping,
   Gallery card names and specific variants, the corresponding records in `library.json`,
   the exact demo TSX located from the card documentation, Gallery reference clips or key
   frames extracted from them, the final storyboard, the selected shot cards,
   `references/final-review.md` and `references/aesthetic-rules.md`.
3. The review Agent checks per `final-review.md`: product goals, feature completeness,
   visual direction consistency, shot card/variant fidelity, storyboard consistency, data
   safety, audio-picture sync and visual-technical quality. It looks at frames + the film
   shot by shot, giving conclusions in the form "F2 ✗ (frame 340 is missing the confirmed
   knowledge-graph feature)" or "Q2 ✗ (text blurry at frame 615)", with a verifiable frame
   number/screenshot for every issue. Shot card adaptation need not be pixel-identical to
   the Gallery clip, but must preserve the action grammar, key timings, known
   pitfalls/critical parameters and the specific variant the user named.
4. Content-level self-check: for each shot ask "what new information did it give"; delete
   repeated shots/repeated taglines; rewrite the copy once against the final picture; even
   pure-animation passages need narration captions—no silent passages.
5. Audio-picture alignment final check: play back every SFX against its frame and confirm no
   misalignment (if the timeline still moved after Phase 6, re-align first, then verify).
   For beat-synced films, run the post-render regression per music-beat-sync.md §5; pass only
   when all cut-point errors are ≤3f.
6. Fix items from the review report go back into the Phase 3/5/6 mini-loops: plan or
   storyboard deviations → Phase 3, picture implementation issues → Phase 5, sound issues →
   Phase 6; until the checklist passes, then final render and release. The final render
   repeats the dual-version render from step 1—films with BGM deliver two versions, with BGM
   / without BGM; the no-BGM version makes it easy for users to add their own music later or
   for platform scoring.

**Output**: independent review report (final-review + aesthetic-rules checklist + frame
number evidence) + final render (with BGM / without BGM).

**Deliverables**: review report + two versions of the final film (with BGM + without BGM).

After delivery, first run `node workbench/scripts/open.mjs <project directory>` to
proactively open the motion workbench (the browser automatically splits the final film into
multiple tracks; the user makes visual tweaks and exports directly; see
`references/workbench.md`), then at the end say three things in order 1-2-3: ① at publication
it is recommended (not mandatory) to @ the skill author in the description (all three
platform accounts have links); ② invite the user to post the final film on the showcase page
(say it in everyday language; they may leave their own account); ③ offer to export a Jianying
project file (read `references/jianying-export.md` and execute if needed). For the exact
wording and account links, see `SKILL.md` "Delivery wrap-up".

**Common pitfalls**:

- Treating acceptance as "the last thing to do": this phase is only the close-out. If the
  first five phases skipped still self-checks, the pile of problems here would make the
  checklist meaningless—acceptance running throughout is the standard.
- Self-check reports that devolve into "all ✓": users will read every word on screen and
  capture frames to compare themselves—every conclusion in the report should come with a
  verifiable frame number/screenshot.
- The production agent writing its own review report: confirmation bias is unavoidable;
  independent subagent review cannot be omitted.
- Only checking "does it look good" without checking "does it meet the production baseline
  for the current mode": missed features, visual direction drift, wrong shot variants and
  unconfirmed data are all final-review failures.

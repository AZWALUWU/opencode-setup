# final-review — independent final review of the final film

An independent review agent uses this checklist to verify "whether the final film meets the production baseline of the current creation mode", and checks visual technical quality together with
`aesthetic-rules.md`. The review agent must be in a clean context and must not take part in
production; do not give it production-process rationale, defenses, change history or expected conclusions.

## Review inputs

- The latest final-film MP4 and key frames for each shot;
- Creation mode: direct template use, autonomous free creation, or co-creation;
- Product video brief and the features that must be shown;
- Requirements-to-execution decision table;
- Visual direction confirmed by the user in co-creation, or recorded by the agent in autonomous free creation, brand tokens,
  styleframe (or the reason for skipping) and banned styles; in template mode, the original template structure and the actual replacement record;
- Feature-to-shot mapping;
- Gallery card names and specific variants specified by the user or recorded by the agent in the design spec;
- The corresponding card and `style-key` record in `gallery/api/library.json`;
- The exact demo TSX source located from the card documentation;
- The corresponding Gallery reference sample, or key frames/contact sheet extracted from the reference sample;
- The final storyboard, subtitles, page states and SFX plan;
- The selected `references/shots/*.md`;
- `aesthetic-rules.md`;
- The data compliance policy.

When an input is missing, mark it "cannot verify"; do not guess the production baseline yourself. When the index, card documentation, demo source and Gallery reference sample conflict with each other, report the source of the conflict explicitly; do not pick one as the truth yourself.

## Checklist

### P — Product goals

- P1: Are the product positioning, target users and core selling points clear?
- P2: Does the final film focus attention on the feature priorities confirmed or recorded for the current mode?
- P3: Are there feature claims that don't exist in the project, are unconfirmed, or are easily misleading?
- P4: Can each execution choice in the requirements-to-execution decision table be traced in the storyboard, copy, page states, audio and assets? Fixed "audience/use → style" stereotype mappings must not replace project evidence.

### F — Feature completeness

- F1: Does every "feature that must be shown" have at least one clearly identifiable shot?
- F2: Does each shot provide new information; are there duplicate features or duplicate taglines?
- F3: Do the page states let the viewer understand the feature, rather than being merely decorative motion?

### V — Visual direction

- V1: Do typography, palette, materials, corner radius, lighting and information density match the confirmed or recorded visual direction?
- V2: Do motion speed, overshoot, holds and the energy curve match the confirmed or recorded motion personality?
- V3: Does it deviate from the production baseline, drifting into Ink Press, cyber-neon or other unrelated styles?
- V4: Are banned colors, effects or brand characteristics used?

### S — Shot cards and Gallery variants

- S1: Do the shot cards in the feature mapping actually appear in the corresponding shots?
- S2: When the user names `card name · style name`, do the `style-key`, exact demo TSX and Gallery
  reference sample point to the same variant, and does the final film use that variant?
- S3: Against the exact demo TSX and Gallery reference sample, are the recipe card/demo's motion
  grammar, key timings, easing relationships and mask timing preserved?
- S4: Are the card's annotated "known pitfalls/critical parameters" violated?
- S5: Are the adapted product screenshots, coordinates and brand tokens natural?
- S6: Have styles marked "reference only, requires custom implementation" been explicitly named by the user, and is their implementation risk noted in the report; do styles marked "missing preview" avoid claiming to match the moving sample?

A pixel-level match with the Gallery sample is not required. What's checked is whether the motion grammar and key parameters are faithful, while adjusting screenshots, coordinates, copy, brand visuals and necessary composition for the target product is allowed.

### B — Storyboard consistency

- B1: Do shot order, duration and feature information match the confirmed or recorded final storyboard?
- B2: Are the main action, page state, asset sources, subtitles, transitions and SFX consistent?
- B3: Does the brand wordmark hold for at least 1 second, and does batch motion rest for at least 0.5 seconds at the end?
- B4: After the final storyboard was approved, were key shots removed, replaced or added without justification?

### D — Data and asset safety

- D1: Is the real-data, fabricated-data or redaction policy followed?
- D2: Are customer, personal, secret, internal address or other sensitive information exposed?
- D3: When showing real product pages, are real screenshots used rather than low-quality hand-built reproductions?
- D4: Do screenshot states, fonts, images and dynamic data load completely?
- D5: Does public demo data have verifiable public provenance; has customer, personal, internal, secret, live
  or other sensitive data been fabricated, redacted or frozen?

### A — Audio and rhythm

- A1: Does the BGM match the confirmed or recorded audio direction, and does its volume leave room for SFX and optional voiceover?
- A2: Are SFX pinned to the actual action key frames; is there any obvious drift?
- A3: Is the cut-point error in strong-beat music within 3 frames?
- A4: Do the ending energy peak and the riser→impact→sparkle phrasing hold (if the storyboard uses them, select material per the actual action)?
- A5: Do all long samples (especially action samples >5s) explicitly set `durationInFrames`; does any SFX keep ringing after the action ends?
- A6: Is every SFX actually audible in the **rendered output** (not the preview — the preview clamps volume to 1.0); for material recorded quietly (peak <-12dB), even 1.0 may be buried under the BGM — has the material been swapped / pre-normalized / given enough gain >1, and is max_volume not clipping after rendering?
- A7: Are UI-type sounds the real object texture appropriate to the film genre; if synthetic tone/bleep/notification appears,
  is there a "system prompt" narrative reason (sound-design §3.3).
- A8: For a film with BGM, have two versions been delivered — with BGM / without BGM (SFX kept) —
  and do both come from the same timeline (the no-BGM picture and SFX are frame-identical to the with-BGM version);
- A9: For beat-locked/SFX-dense films, have the output track offset and source peak
  latency been measured on the final film and compensated (sound-design §4.6); does the compensation constant come with a measurement record (the four render-pipeline elements,
  probe, method, date); are source analysis values and output offset accounted separately (SOURCE_BEAT0
  uncontaminated); does the post-render re-measurement error table show no systematic same-direction offset (music-beat-sync §5b).
- A10: Do newly produced/replaced SFX come from Freesound (unless the user specified a source); does every file actually used
  have an asset page, author, exact license URL/version, preview or source-file marker, hash and analysis record;
  does CC BY carry attribution usable for publication, and are unknown/BY-NC licenses excluded; are records updated after processing;
  does Remotion read files saved with the project, without passing measurement or popularity off as audition conclusions.

### Q — Visual technical quality

Fully execute `aesthetic-rules.md`. At minimum check text sharpness, composition, rounded-corner masking, 3D texture
clarity, element placement, camera shake, transition seams, cheap-looking light effects, readable duration and deterministic rendering.

## Report format

Use an ID for every conclusion, and attach frame numbers or screenshots to problems:

```text
P1 ✓ Product positioning and core selling points are clear.
F2 ✗ Frame 340: the confirmed knowledge-graph feature does not appear in the final film.
V3 ✗ Frame 420: the large-area amber paper material deviates from the confirmed deep-blue tech direction.
S2 ✗ Frame 515: the user chose whip-pan, but the implementation is a flash-cut.
Q2 ✗ Frame 615: body text is blurry after the 3D push-in, see key frame f615.png.
```

Finally, list must-fix items, suggested improvements and unverifiable items by severity. Do not replace
item-by-item checking with an evidence-free "overall it's good", and do not mark everything as passing just to make the report look good.

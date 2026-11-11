# Aesthetic rules (case-based)

Source: distilled cases from rework across several promo film productions (final-film templates in `template/`).

**How to use**:
- Each entry = rule (one actionable sentence) + case (the user's own words / rework history) + self-check question; all three are mandatory.
- At stage 7 acceptance in pipeline.md, **go through every entry**, output a self-check report in the format `ID ✓` or `ID ✗(location)` (location = shot name/frame number).
- Rules may be deliberately violated (when the style requires it), but every violation must be written into the project's notes (which rule, and why).
- ID scheme: R (rhythm) / Q (texture · camera · composition) / S (sound) / C (copy) / P (process). IDs are never renumbered after release; new entries are only appended.

## Contents

- Rhythm (R)
- Texture, camera and composition (Q)
- Sound (S)
- Copy (C)
- Process (P)

---

## Rhythm (R)

### R1. Breathe after key information lands; the brand wordmark holds for a full second
Rule: Elements that carry information (title card/numbers/full grid) hold still ≥1s after landing before the cut; breathing pauses go first to brand memory points (the moment the wordmark lands), not to ordinary content cards.
Case: User: "hold for one second after the first title types out", "not the first title card — I mean the AI field lab animation that appears at the opening and the ending; extend the hold by 1 second after it appears". Paused on the wrong object first, reverted and redone; settled on a full 1s hold on the wordmark at both the opening and the ending.
Self-check: Does every "frame you want the viewer to remember" have a complete still moment? Is the pause given to the brand/key information, or casually handed to an ordinary element?

### R2. The sense of speed comes from acceleration, not constant fast motion; group movement gets a physical metaphor and a 0.5s pause at the end
Rule: Fly-ins/scrolls always use non-linear easing + uneven staggering; constant-velocity motion reads as cheap PowerPoint; large batches of similar elements entering use a hard accelerating beat ("faster and faster"), ideally tied to a physical metaphor (e.g. dealing a deck of cards), and after the board fills, hold still 0.5s before the next beat.
Case: User: "as the cards keep stacking down, it should get faster and faster, the scroll speed too, and pause 0.5 seconds at the end", "the final speed still isn't fast enough… the cards automatically fly to their positions in order, settling faster and faster". First made it accelerating scroll + 0.5s pause, then changed to deal-style hard acceleration — the abstract flood failed to converge over five rounds; the card-dealing metaphor passed in one.
Self-check: Is any element moving in a constant-velocity straight line? Does batch entrance get faster and faster, and is there a still breath at the end?

### R3. Slower is better than faster: default the first cut one notch slower, main action arc ≥3s, interaction demos at real human speed
Rule: The opening main action (focus→hover→settle, one complete arc) is at least 3 seconds; simulated real interaction (typing, filtering, clicking) runs at the speed a person actually operates, so the viewer can follow along; budget hold/rest frames when laying out the timeline — the first version is almost always too fast.
Case: Six independent rounds of feedback across the film all pointed to "slow down/hold longer"; not once was there reverse feedback of "too slow". User: "the first shot is still too fast, slow it to 3 seconds", "typing into the search box and then filtering the cards is too fast, slow it down". The opening was slowed repeatedly to a 3s macro opening, and the interaction section became an unhurried type-and-filter.
Self-check: Watch each shot as if for the first time: what did I fail to see? Can I follow the interaction section myself, step by step?

### R4. Beat-locked timing constrains big hits, not large-scale motion: full-frame beat impacts ≤3 per film, default to moving only the element layer
Rule: In a strong-beat BGM film, "cut on the beat" does not mean "hit the frame on every beat" — impacts applied to the full frame/camera layer (full-frame scale pump/screen shake/flash frame/negative frame) are managed like a big slam: ≤3 per film, pinned to the strongest-hit list in music-beat-sync §2b, with ≥16 beats between adjacent ones; motion at other beats affects only the hero element layer; beat-pump bursts run ≤4 beats at a time and ≤1 per film. The kick hit table is a candidate pool, not a trigger. **The counting unit is one use of a technique/set-piece, not its internal sub-events**: one application of a card (paparazzi triple flash, trailer-bumper triple cut) counts as one slot; the burst structure annotated on the card and the per-film cap still apply, and are not recounted frame by frame because of this rule.
Case: User feedback (2026-08-22): "if you add music the shots shake with the beat, which hurts the viewing experience" — root cause was executing music-beat-sync's kick→impact mapping as a per-beat full-frame pump: a strong-drum track has a kick on nearly every beat, so being "hit" every beat on top of the camera layer adds up to frame vibration at beat frequency. Same family as Q3: Q3 bans noise-like shake (handheld), this rule bans beat-like shake.
Self-check: Take any 8 consecutive beats in a high-energy section and step through frame by frame: is the full-frame scale/position pulsing every beat? Count the impacts applied to the full frame/camera layer across the film: more than 3? Does each one match the strongest-hit list?

---

## Texture · Camera · Composition (Q)

### Q1. Reproducing an existing page requires real screenshots; hand-built UI is limited to non-reproduction scenes and must meet quality/expressiveness bars; data follows the risk policy
Rule: Any shot showing an existing product page starts with a headless browser screenshot of the real page (full-page texture + element-level cutouts + coordinate json); never hand-build a simulated texture to reproduce it. Non-reproduction scenes (abstract opening/brand section/standalone display components that don't exist on the page) may use hand-built UI, but quality (publication-grade, by the Q10 standard) and clarity of expression (the viewer understands at a glance what it is) are hard gates; if they can't be met, fall back to screenshots. Public demo data may only be kept after explicit confirmation in the product brief; customer, personal, internal, secret, live or other sensitive content must first be fabricated, redacted or frozen. The same policy applies to hand-built assets.
Case: User: "what I want is to use the real page, then add animation", "don't use real data, make a fake one, don't mention customer names". Switched to rebuilding with the real dashboard page; the hand-built texture reproduction done that afternoon was scrapped entirely. Amendment (2026-07-13 user ruling): "it doesn't all have to come from real page screenshots — you can hand-build UI components, just guarantee quality and clarity of expression" — the case constraint narrowed to "don't hand-build reproductions of existing pages".
Self-check: For each piece of UI asset: is it reproducing an existing page? If so it must come from a screenshot; would the hand-built piece's texture and expressiveness pass a Q10-level review? Does the source data follow the confirmed data policy and contain no unauthorized customer, personal, internal or secret information?

### Q2. UI textures under 3D perspective are rasterized at native size then downsampled; if text is blurry, check the texture resolution chain first
Rule: UI textures in 3D scenes are rasterized at 2–4× the display size natively and downsampled in 3D (zoom via layout-level CSS zoom, not transform scale); if text is blurry, check the rasterization path first, don't touch the camera/DoF first.
Case: The user pressed for three rounds: "the card is clearly getting blurry", "still not sharp enough… blocky pixels", "the text sharpness in the first shot still isn't solved". Adjusting DoF treated the symptom with no effect; switching to native-size rasterization gave true 4x sharpness; finally CSS zoom was rolled out to all 3D page layers to fix it at the root.
Self-check: Take frame grabs of zoom/perspective shots and look at text edges: any pixel blocks? Is the texture source resolution ≥ 2× the display size?

Technique detail (the former hires-rasterize-3d-text technique card is distilled here; reference implementation template/src/aifl/live/PageCam.tsx):
- **Root cause**: Chromium rasterizes 3D composited layers at a 1920 layout width and then upscales on the GPU — content is downsampled then upscaled, which always blurs, regardless of camera/DoF parameters.
- **Solution**: Drive the zoom amount with the CSS `zoom` property (layout-level scaling) rather than `transform: scale(zoom)`, so Chromium rasterizes at the enlarged device size and downsamples from a high-res source. Coordinates must be converted with `Tx = 960/zoom − cx` to keep framing consistent with flat mode (full derivation in PageCam.tsx:100-114); missing the conversion throws off the focal point.
- **Supporting setup**: full page at 2x (deviceScaleFactor: 2), hero elements captured separately at 4x element-level; 6f cross-fade during push-in covers the low-res page texture (too long a fade shows two misaligned layers).
- **Diagnostic order**: blurry text → check the texture source resolution chain first (screenshot scale → rasterization path → scaling method), and only consider the camera last. DoF is atmosphere only, never a sharpness solution (empirically ineffective). Verify by cropping and enlarging frame grabs to inspect glyph edges; the naked eye can't spot it in a thumbnail.

### Q3. Keep the camera steady: product promos default to no handheld shake
Rule: Bright-scene UI promos must not use handheld shake; camera noise is only used at a tiny value in dark atmospheric films that explicitly pursue a documentary feel, and rendered frames must be self-checked for unintended jitter.
Case: User: "the camera angle is bad, and there's some small jitter, no idea why". Removed handheld shake and recomposed; zero complaints about jitter afterwards; another dark atmospheric film kept shake=0.02 without complaint — that's where the boundary was drawn (inferred boundary).
Self-check: Go shot by shot through rendered frames: is there any camera shake that isn't narratively intended?

### Q4. Highlight/light-sweep effects: better none than too many; no bulk application, at most once per shot and only for the hero, and always clipped to the rounded bounds
Rule: glint/bloom-sweep effects are not applied in bulk — batch element entrances rely on motion itself, not on each item glowing; any light effect kept must be clipped by the carrier element's border-radius/overflow; light spilling past rounded corners is a hallmark of cheapness. The technique itself isn't banned: single-point sheen/bloom on the hero, done well, is fine — after building it, look at the rendered frame and ask "does this look good" before shipping.
Case: The user rejected it twice: "no need for every card to flash", "remove the bloom sweep effect when cards appear, it doesn't look good". Accordingly removed per-card glint, pulled the bloom sweep, and clipped the chip highlight sweep inside the rounded bounds. Clarification (2026-07-13 user): the rejection was "the implemented version doesn't look good", and "doesn't mean this technique/effect type is unworkable" — the bulk ban and rounded clipping stand, but bloom/sweep techniques may be retried with a higher implementation standard.
Self-check: Count glint/sweep occurrences across the film: more than "once for the hero element"? Is each light effect clipped by rounded corners? For each light effect kept, have I watched it at normal speed and found it good-looking?

### Q5. Openings get one hero only: a single subject + a complete action arc beats a group dance
Rule: An opening's information should be sparse and focused — one hero element, one complete arc (spotlight→push in→hover→rim light→settle); multiple elements dancing together can't carry the first impression.
Case: User: "for the first shot, just focus on one card and make it feel more premium". The opening was torn down six times in one night; once the single-card structure was fixed, it never changed again through the final film.
Self-check: How many things does the opening shot want the viewer to look at? Is the hero's action arc complete (setup–development–resolution)?

### Q6. Camera placement serves legibility: head-on for information-dense shots, side-on level for text close-ups, stylized tilt validated shot by shot
Rule: Stylized camera placement is decided per shot — narrative/emotional shots may tilt, information-dense shots (lists/stacks) stay head-on; card close-ups containing text use a side-on, level camera, avoiding steep low/high angles that break text legibility; never apply one camera style globally as a blanket rule.
Case: A film-wide tilt treatment was rejected: "it's not done well… the change to the content list page (the paper list in the template film) isn't good either, roll it back", and the list page was immediately reverted to head-on; user: "focus on a card… shoot it from the left, not from below" — changed to a left-side hero camera.
Self-check: For every tilted shot: what's the reason for the tilt? Is the text in frame still legible at this angle?

### Q7. The four-piece object close-up: side tilt angle + perceived height + orbit + contrasting dark material background
Rule: Object/asset close-ups need full environmental staging — a tilted side camera, a stack tall enough to read volume, the camera orbiting the subject, a dark material background contrasting with the main scene (e.g. brushed metal), then a pull-back that transitions back to the main scene.
Case: User: "the camera should shoot at a tilt from the side, the stacked items should have some height, and the camera should rotate around the stack. The whole scene should be a dark metallic background. Then pull the camera back while the dashboard background appears". Went from a first-pass pile close-up orbit to final: dark brushed metal background + taller stack + orbiting camera.
Self-check: Does the close-up subject have volume and environmental contrast? Is the camera static, or does it orbit/pull back?

### Q8. Make the ending a "launch-event group photo": every element in the film flies in from four directions to surround the wordmark, energy pushed to the film's peak
Rule: Multi-feature products close with a "family photo" structure — one representative element from every feature shown flies in from different directions and freezes; the scale matches the film's energy peak (crane move + stage lighting + particles); the first-pass ending is almost always too conservative, so default to one notch bigger.
Case: User: "core elements from each page fly in from different directions… forming something like a group photo", "add more effects, animation, camera moves… like a product launch". Went from group-photo assembly to launch-event level — crane move, stage lighting, gold dust.
Self-check: Is the ending the highest-energy point of the film? Does the group photo have a representative element for every feature shown?

### Q9. Fly-in animations must end in real slots in the page layout; elements must not float above the page
Rule: After flying in, elements must "embed" into the page (settle into real grid cells, extend the scroll flow); floating on top without landing looks fake.
Case: User: "the research questions list should fly in from the air and embed into the dashboard", "don't let the 10 project cards float on top; keep scrolling down and have them line up below, no overlap". Accordingly rows fly in and embed into the layout, and the grid was changed to extend with scrolling (nearly a full-file rewrite).
Self-check: After each fly-in element settles, does it have real coordinates in the page layout? Is any element permanently floating above the page?

### Q10. Mock content in document shots must be publication-grade: native typography, text filling the space, full layout in frame
Rule: Viewers read every word on screen — mocks for document/report shots must use the product's native typography filled with realistic-density fake content, with layout elements like the sidebar/comment column fully in frame; a "texture + slogan" level fake document gets the whole shot reworked.
Case: User: "the weekly report text should match the current typography and style, content is just mock, text filling the space, and show the left sidebar and right comment column completely" (that shot is the weekly report page in the template film). The first-pass "texture + slogan" fake document had the whole shot redone; the final version is a full native-typography mock with both columns fully in frame.
Self-check: Pause on any frame of a document shot: does the content read as real? Is the layout (sidebar/comments/header) complete?

### Q11. Text meant to be read has a minimum effective glyph height: subtitles ≥5% of frame height, supporting text ≥3%; measured in final pixels, not fontSize
Rule: Calibrate 1080p final-film legibility for playback on phones/embedded small windows — shot-narration subtitles **effective glyph height ≥56px (≥5.2% of frame height, 60px tier recommended)**, supporting text like secondary lines/stats/URLs ≥32px (≥3%); effective glyph height = fontSize × all ancestor scales × perspective compression (estimate `cos(rotY)` for 3D shots); acceptance measures actual pixels on rendered frames, not the fontSize in code. Text has only two states: **"texture"** (decorative small text in screenshot cutouts, must be visibly blurred/dimmed so viewers don't read it) or **"to be read"** (meets the size bar + enough contrast, with scrim/shadow against light backgrounds). There is no middle state of "reflowed but still unreadable" — text that can't be read is better deleted. The closing URL/call to action is the last line in the film that should be small.
Case: User (2026-07-25): "there are several shots where you can see the accompanying text is very small… the text in those shots is too small now, you simply can't see it". Reviewed the gallery intro film: S1/S2/S4 subtitles 38–40px (about 3.5% of frame height), S6 secondary line 30px, closing URL 25px, all below the line; S2's panel subtitle "reflowed for legibility" got only 19px — reflowed but not up to standard is the middle-state counterexample; after raising six places to the 60/40/34px tiers the rework passed.
Self-check: Take one frame from every shot with subtitles and shrink it to 480px wide (simulating a phone window): is every line still readable? Measure the actual pixel height of "to be read" text frame by frame: subtitles ≥56px, supporting ≥32px? Is any block of text in the middle state of "meant to be read but unreadable"?

---

## Sound (S)

### S1. Score and SFX are chosen by "film genre", not by "event": strong-beat electronic bed + cinematic SFX vocabulary; game sound-pack timbres are banned (timbres banned, not actions)
Rule: Product promo SFX vocabulary = whoosh (camera move)/impact (landing)/riser (build-up)/sparkle (light effects)/transition (scene changes); game sound-pack timbres are banned; BGM is a strong-drum, strong-rhythm electronic bed (tech-house type); candidate tracks must be auditioned inside the final film — a track on its own can't reveal its character.
Case: User: "this score and the SFX sound too much like a game. Find me the kind with strong drums and strong rhythm, and SFX that are typical for product promo videos". Replaced the entire previously introduced Kenney CC0 game sound set with Mixkit tech-house + whoosh/impact/riser/sparkle; the BGM went through three drafts in 34 minutes before being finalized.

**What's banned is timbre, not action** (easy to misread, be clear on this): this rule rejects game sound-pack **textures** like "synth pluck/bloop, cartoon boing, game-over arpeggio", not "no sound on clicks". If there's a real click/switch/shatter on screen, it should get its foley — that's S4's requirement. Test question: does this sound resemble **the sound that object makes in the real world** (shutter, mechanical switch, glass, paper), or **a feedback prompt from a game engine**? Use the former, discard the latter.
- The template film itself uses `click-camera.mp3` at the film's highest SFX loudness, 0.6 — a real shutter sound, not a UI prompt tone.
- Freesound UI search results must be checked one by one too: real switch foley and synthetic confirmation/tone/bleep/
  notification often mix together; the latter is used only when the film deliberately depicts a system prompt, see sound-design §3.3.
- Real glass, paper and other material sounds are foley; select them per the picture's needs.


Self-check: Close your eyes and listen to the soundtrack alone: does it sound like a product launch trailer, or a mobile game? Was the BGM chosen after auditioning it in the final film? For each UI-type sound: real object texture, or game feedback prompt?

### S2. SFX are pinned frame by frame and managed beat by beat; rapid-fire SFX use dual-sample alternation + descending volume steps + accelerating intervals, not repetition at one loudness
Rule: SFX are managed centrally in a declarative table of "frame number + sound source + volume", each entry annotated with the on-screen action it matches — never lay out SFX by feel; to prevent the machine-gun feel when similar elements fire in succession, use three tricks — alternate two samples, step the volume down along the sequence (e.g. 0.40→0.25 over six steps), and let intervals accelerate with the animation curve; when it gets so dense it blurs into one, fade the sound out into a swoosh (empirically this repo has no playbackRate pitch shift; preventing machine-gun feel doesn't rely on pitch shifting).
Case: User: "the weeks in the weekly report's left sidebar could use a different sound as each one appears, matching each week's appearance" (that's the weekly report page in the template film). First established the beat-pinned SFX frame-number table structure (kept through the final film), then did dual-sample pluck alternation with intervals accelerating 8→3f, and finally made the per-week pop six-hit volume a descending 0.40→0.25 ladder.
Self-check: Is every SFX pinned to a specific frame number with the matching action annotated? Does a rapid-fire section sound like "a rhythm you can count" or mechanical repetition?

### S3. Sound is done after the picture is locked; when the timeline moves, the whole SFX table is re-pinned
Rule: BGM/SFX are laid in after the picture structure is essentially locked; any change to shot duration/order must end with "re-align every SFX frame number in the table" as a fixed closing step — audio-picture drift is a must-check before delivery.
Case: User: "after these changes, readjust the SFX positions to match the new timeline". Accordingly re-pinned the whole SFX table to the new timeline (total length 1085f); the lesson chain: the first SFX pass was pinned after 11 hours when the picture changed drastically, forcing a full re-pin; of three re-pins, two were pure collateral cost from picture rework.
Self-check: Did any shot duration/order change this round? If so, has every entry in the SFX table been re-aligned?

### S4. Foley beats decorative sound: on-screen actions get the real sound of that action, and audio is trimmed to exactly the action's length
Rule: Whatever action happens on screen gets its matching sound (a typing shot gets keyboard sound, items dropping in one by one get one pop each); a generic swoosh can't cover a distinctive on-screen action; long samples are trimmed to the picture section (Sequence truncation), with duration exactly equal to the action.
Case: User: "when the weekly report page content appears, you can add a typing sound" (that's the weekly report page in the template film). Accordingly the document page reveal got a typewriter sound, with keyboard.mp3 trimmed into two uses of 24f/44f by context.

Operational points (sound-design §4.1): determine the playback window and gain from actual measurements of the newly downloaded file.
**Action samples >5s explicitly set `durationInFrames`**; ambience is laid to shot length; impact reverb keeps its natural tail.
**Quiet source material with peak <-12dB**: `volume` is a multiplicative factor, and 1.0 may still be buried under the BGM;
prefer swapping the material or preprocessing; when necessary give >1 gain and verify peaks on the rendered output, then re-measure and update the source record after processing.


Self-check: Does every distinctive on-screen action (typing/clicking/landing) have its own foley? Does any SFX keep ringing after the action ends? Is every SFX actually audible in the final film (is the volume on quiet material enough)?

### S5. Audio-picture alignment adds two offsets: the output track offset is measured per render pipeline and subtracted uniformly; source peak latency is measured per file
Rule: The entire audio track of the rendered final film lags the video by a fixed amount; the root cause is the output encoding/muxing chain (AAC encoder priming, typically 2048 samples at 48kHz ≈1.28f@30fps; Remotion tracks remotion-dev/remotion#7099), not the behavior of `<Audio>`/`Sequence.from` — measure and record it per render pipeline (Remotion version + codec + sample rate + container) (extract the audio track from the rendered film and run normalized cross-correlation against 2–3 sharp SFX source files; only a consistent residual counts as an accurate measurement), and subtract the compensation uniformly in the render-layer from formula rather than editing frame numbers one by one; the source's own peak latency (peak not at the file head) is measured per file. Unified formula `from = target peak frame − peak latency − output offset`; method and boundaries (truncated SFX windows are not lengthened, and the first 2f of a film can't be fully compensated) in sound-design §4.6.
Case: AiflPromo measured a click latency of 2032 samples and impact of 2066 samples (≈1.27–1.29f), matching the AAC priming fingerprint; the render's elst declared no trimming of the priming padding. The promo-ink era measured 4f (≈133ms, far beyond priming magnitude, root cause unverified) — constants cannot be carried across pipelines. Without compensation the two add up and the heaviest hit lands 0.27s late, clearly reading as out of sync; in a beat-locked film a 2–3 frame error is enough to make a justified beat-locked motion read as random jitter (one of the causes behind the 2026-08-22 user feedback).
Self-check: Has this pipeline's output track offset been measured (where are the Remotion version/codec/sample rate/container recorded with the value)? Is the compensation subtracted uniformly in the from formula, or scattered across individual frame numbers? For sources with an obvious attack peak, has the peak latency been measured?

---

## Copy (C)

### C1. Rewrite the copy against the final shots after the picture is locked; pure-animation sections get narration too
Rule: First-draft copy is only placeholder — after the picture is final, rewrite it shot by shot against the final film; pure-animation shots get a short narration caption, leaving no "mute passages" (except the brand closing shot, which stays clean).
Case: User: "rewrite the copy based on my complete video content now — I feel the current copy doesn't match the picture well, and also, could you add some narration to the animated parts?". Accordingly rewrote the title copy and added caption narration to the live-action shots.
Self-check: Go line by line: does each line of copy match the picture it sits on? Is there any animated passage over 3 seconds with no narration?

### C2. Taglines state "team + product feature name + concrete benefit"; abstract metaphor words are always made concrete
Rule: Taglines must be concrete and carry the product feature name (Paper Radar/weekly report), avoiding abstract metaphor words (generic slogans like board/place); add a lead-in title card before an important feature appears.
Case: The user edited the draft word by word: "'All your research, one board' → 'All team's research, one place to go'… change the 'The morning reading' line to 'Paper Radar, tailored for your morning reading'"; "before the final document page is shown, there should be a text frame" (that's the weekly report page in the template film). Accordingly three lines were replaced word by word, and a document-page lead-in title card was added.
Self-check: Does every tagline contain a concrete feature name/benefit word? Is any sentence held up only by metaphor?

### C3. Annotation text in 3D shots lives in the same 3D space: page-space, same perspective, oblique capture, large type + highlighter highlight
Rule: When adding in-frame annotations to a subject in a 3D scene, the text must enter the same 3D space (page coordinate system, same camera perspective, translateZ hover + drop shadow); flat overlay text detaches from the scene; style with large serif type + marker highlight on keywords.
Case: User: "put the text on the left, make it bigger and more eye-catching, with a highlight, and the text's viewpoint should also be 3D floating and shot at an angle" (redone after the first flat title card was rejected). Changed to put the hero-hover annotation into 3D — page coordinate system, oblique view, marker highlight.
Self-check: For every block of text in a 3D shot: does it move with the scene camera, or is it stuck to the screen glass?

---

## Process (P)

### P1. Before delivery, render frames yourself and check each one; don't hand the first check to the user
Rule: After each round of changes, first render key-frame screenshots and check them one by one (composition/jitter/text sharpness/artifacts), using pixel-level tools (crop-zoom/two-frame diff) to prove it when needed, before handing to the user.
Case: The user's first viewing of the film was a challenge: "did you check the quality with screenshots yourself? the camera angle is bad, and there's some small jitter, no idea why". After that the pipeline grew crop/diff/measure self-check scripts and per-version still archives in out/qa/, and both sides moved to frame-based review.
Self-check: Before handing out this version, which frames have I looked at myself? Is there screenshot evidence for the key shots?

### P2. Break reference material into a technique list frame by frame first, then judge fit shot by shot; never apply globally
Rule: With a reference film, extract frames first and make a motion breakdown (a list of how each animation/transition/effect is implemented) into the spec, taking or leaving items per project fit; an image reference describes the feel of "a certain kind of shot", not a style mandate for the whole film — judge applicability shot by shot before implementing, self-check after changes, then ship.
Case: User: "extract as many frames as possible from the original video… reproduce them and then adapt them to our project; don't force the ones that don't fit" — after the reference film's motion breakdown went into the spec, it passed continuously; counterexample: three reference images were applied globally as a uniform tilted camera, rejected with "it's not done well… roll it back", then redone shot by shot.
Self-check: Does every technique from the reference material have an explicit "adopt/drop" decision? Have I mistaken one reference image for a style mandate for the whole film?

### P3. For vague references, confirm the object first; when you change the wrong thing, revert the whole commit cleanly, don't patch the wrong version
Rule: With vague feedback like "the first title", confirm what's meant before acting; if you hit the wrong object, revert the whole commit immediately and start over; keep each change in its own commit so it can be rolled back cleanly.
Case: User: "not the first title card — I mean the AI field lab animation that appears at the opening and the ending". Misunderstood first and held card1; cleanly reverted within 8 minutes, then redid it on the correct object and passed.
Self-check: Am I sure what this feedback refers to? Can the current commit granularity be rolled back with one command if something goes wrong?

### P4. List features and map each to a shot first; one animation technique is the lead only once per film; duplicate shots/information are always cut
Rule: Before shooting, list product features (dashboard/detail/paper/weekly report/brand) and map each to a shot; missing a core feature means rework; one technique (fly-in/stacking/page-flip) is the lead only once per film; edit self-check filters by "what new information does this shot give", the same material/information appears only once per film, and duplicates are cut.
Case: User: "the other animations are somewhat homogeneous. The site's characteristics aren't fully shown", "pretty good, but isn't there a weekly report section?" (that's the weekly report page in the template film) — accordingly added feature shots; "the second-to-last shot is a duplicate project-card shot, you can remove it" — accordingly removed the duplicate overview shot and de-duplicated the closing tagline.
Self-check: Does every item on the feature list have a matching shot? Are two shots using the same technique as the lead, or telling the same thing?

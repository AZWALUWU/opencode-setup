# guided-free-creation — guided co-creation flow

Guided co-creation is for users who want to take part in the key business and creative
decisions of a product short film. It hands the product brief, requirement decisions,
visual direction, shot mapping and final storyboard to the user for confirmation, and
leaves video engineering details to the Agent. Autonomous free creation does not read this
file, nor use the per-phase confirmation gates here.

## Contents

- Product brief and safe asset pre-check
- Requirements-to-execution decision table
- Visual direction and styleframe
- Feature-to-shot mapping
- Gallery shot name resolution
- Storyboard confirmation and production sign-off

## 1. Product brief

First inspect the project read-only: do not write video code, do not modify the business
project, do not capture or export sensitive content. Check the tech stack, entry points,
startup commands, page routes, main components, interaction states, APIs, page copy, CSS
visual tokens, external dependencies and data risk, and judge which features can be
expressed clearly through real page states.

Output a product brief table that the Agent fills in first. Every row must give a judgment
or recommendation first, then state the basis; do not dump all fields on the user to fill
in as-is.

```text
Current phase: product understanding

| Item | Agent's judgment or recommendation | Basis |
|---|---|---|
| Project positioning |  |  |
| Target users |  |  |
| Video purpose |  |  |
| Core selling points |  |  |
| Must-show features |  |  |
| Available pages/states |  |  |
| First-screen proposition |  |  |
| Desired duration/aspect ratio/language |  |  |
| Music/voiceover |  |  |
| Data compliance policy |  |  |
| Visual cues |  |  |

Needs confirmation:
1. List only items that cannot be determined from the project or the user's existing description.
2. For items that can be recommended but still need the user's decision, write "recommended option + basis" first, then ask here.
```

Filling rules:

- Anything determinable from the README, source, routes, page states, copy or computed
  styles: fill in the judgment and evidence directly, don't ask again;
- Anything not fully determinable but reasonably recommendable from the project: fill in a
  dynamic recommendation, the basis, and the options needing the user's decision;
- Anything completely undeterminable: state "cannot be determined from the current
  materials" and put it only in the questions below;
- Ask only 1–3 questions per round, the ones that most affect the video result; do not show
  a "confidence" field;
- Recommendations must come from the currently uploaded project or page, never from fixed
  answers.

After the user confirms the brief, first run a **temporary safe asset pre-check** per the
data policy: capture only the few page screenshots or tokens needed to build styleframes; no
full cutouts, bulk export or final asset ingestion. Public demo data may be kept only after
the brief explicitly confirms it; customer, personal, internal, secret, live or other
sensitive data must first be replaced, anonymized or frozen. Do not re-ask for information
already explicitly provided.

## 2. Requirements-to-execution decision table

Write the confirmed user requirements, project evidence and the Agent's execution choices
into a single traceable table. It is not a fixed "audience → style" rule table: every row
must state the basis drawn from the current project and user materials, and the Agent is
allowed to propose recommendations that differ from common formulas.

```text
Current phase: requirements to production decisions

| Confirmed requirement | Project/user basis | Affected execution scope | Agent recommendation | Items needing confirmation |
|---|---|---|---|---|
| Video purpose |  | Narrative structure, information density, CTA |  |  |
| Target audience and context |  | Scenes, language, pacing, feature priority |  |  |
| Core selling points and must-show features |  | Page states, shots, copy |  |  |
| Duration/aspect ratio/language |  | Shot count, caption density, composition |  |  |
| Music/voiceover |  | Rhythm, pauses, SFX headroom |  |  |
| Data compliance policy |  | Capture, mock, masking, final review |  |  |
| Visual direction |  | Tokens, materials, transition tone |  |  |
```

The table records only items that have a real impact on the current video. Undetermined
items stay in "Items needing confirmation", with only 1–3 asked per round in total;
confirmed items must not be asked again. Later visual direction, shot mapping, storyboard,
asset capture, sound design and final review must all trace back to this table and be kept
in the design spec.

## 3. Visual direction

Extract typography, palette, corner radii, information density, light feel and motion
personality from the pages, source or computed styles. Visual direction is confirmed in two
rounds:

1. First give up to 3 text directions generated from the current project. Each direction
   states: name, one-line visual proposition, 3–5 keywords, typography/color/materials,
   camera movement character, why it fits, and trade-offs. List Ink Press as a candidate
   only when the product genuinely suits a paper, editorial or narrative feel; don't add it
   just because it's in the repo.
2. The user picks 1–2 shortlisted directions, or explicitly authorizes the Agent to choose.
   For the shortlist, build a real HTML/CSS styleframe comparison page: each direction shows
   2–3 static 1920×1080 key frames (e.g. brand opening, core feature, brand close), using
   real page assets from the current product or already-extracted visual tokens; no Remotion
   code, no full video render.
3. Screenshot the styleframe comparison with Playwright/Puppeteer, showing the shortlisted
   directions side by side for typography, palette, materials, composition, light feel and
   information density. Only after the user confirms the final direction may you proceed to
   feature-to-shot mapping.

Styleframes confirm the static visual language; they cannot alone prove easing, camera-move
speed or rhythm—those still need motion tokens and Gallery reference clips. If a motion
difference can't be judged from text and clips, run a short motion test. If the user has
already provided strict brand guidelines, a clear reference film, directly chosen Ink Press,
or explicitly authorized the Agent to choose and skip visual confirmation, you may skip the
styleframe comparison after recording the reason.

## 4. Feature-to-shot mapping

First list the product features, then scan the purpose, energy, suggested duration and
constraints in each card's frontmatter under `references/shots/`. For each must-show
feature, recommend a primary and a backup shot:

| Feature | Primary shot | Backup shot | What the picture should express | Required page state |
|---|---|---|---|---|

The user may accept, replace, delete or authorize the Agent to choose. Once the mapping is
settled, you must read the selected cards in full and locate the exact demo source code per
their "reference implementation"; if no shot fits you may write a new one, but must state
the new scope and validation risk. Styles marked in the Gallery as "reference only, custom
implementation required" are not recommended by default; custom implementation is allowed
only after the user explicitly names one, with the risk written into the design spec.

This mapping table is not the full storyboard; do not start production right after the user
confirms the mapping. It only decides "which shot grammar each product feature uses". You
must then go to Section 5 and expand shot order, duration, page state, specific actions,
assets, captions, transitions and sound.

## 5. Gallery shot name resolution

The Gallery (https://vincentwei1021.github.io/video-shotcraft/) is only the interface where
users browse and pick motion clips; shot definitions and implementation source are already
in this repo. Users don't need to describe the animation—they just copy and provide the shot
name.

On receiving a shot name, proceed in this order:

1. Read `gallery/api/library.json`, validate `card-name` against its `cards[].name` and
   `style-key` against that card's `styles[].key`; don't substitute fuzzy guessing for index
   validation;
2. Use the index's `source` to locate and fully read `references/shots/*.md`;
3. Per the card's "reference implementation" explicit path, resolve the specific style to
   the exact demo TSX; if the doc only gives the demo directory, read the directory's files
   and determine the matching file from export names, comments and style semantics;
4. Resolve `styles[].media.url` in the index to the reference clip (if there's no mp4 under
   local `gallery/media/`, first run `gallery/fetch-media.sh` to pull it from the release,
   or use the corresponding link on the online Gallery), and record in the design spec: card
   name, style-key, card documentation, exact demo TSX, reference clip;
5. If the card needs shared components, read and copy the corresponding files from
   `assets/lib/`;
6. Keep the tuned easing, timing ratios, mask timing and "known pitfalls/critical
   parameters" from the demo;
7. Replace only the target product's screenshots, layout coordinates, copy, brand tokens and
   necessary composition parameters.

The Gallery may yield two forms of copy-paste:

```text
spotlight-hero-card
shot-transitions · whip-pan
```

- Card name only: use the card's default variant; if multiple variants of the same card
  differ noticeably, the Agent first recommends a specific variant based on the adjacent
  shots and product character, explains why, and lets the user confirm if necessary.
- `card name · style name`: prefer the specific variant the user named, read the
  corresponding implementation, don't swap it on your own.
- Name doesn't exist: report that it can't be matched, and give the closest real card name
  in the repo; don't invent one from the name.
- Index marks it "reference only, custom implementation required": don't recommend
  proactively; after the user explicitly names it, clearly state that the style has no
  reusable complete implementation, build it from the recipe parameters and reference clip,
  and write the implementation risk into the design spec.
- Index marks it "missing preview": you may read the exact source and use it for production,
  but must not claim to have checked it against a motion clip.

It is strictly forbidden to write a new approximate animation based only on the meaning of a
card name. The card file provides semantics; the demo source is the parameter truth. After
the user selects multiple shots, map them to product features, then continue to generate the
full storyboard.

## 6. Storyboard confirmation

Combine the confirmed features and shots into a storyboard containing at least:

```text
| # | Time/frame | Feature information | Shot card | Main action | Asset source | Captions/SFX |
```

Check that each shot conveys only one primary motion, the brand wordmark holds for at least
1 second, a batch of motions closes with at least 0.5 seconds of stillness, and there are no
repeated taglines or the same motion type repeatedly playing protagonist. After the user
confirms the storyboard and the final design spec, the two together constitute **production
sign-off**: do not reopen previously confirmed business or creative questions, only resolve
open items implementation needs. At this point do the final full asset capture (full-page 2x
screenshots, element cutouts, layout.json), convert the approved storyboard into a frame-level
timeline, then proceed to `pipeline.md` Phase 4 final asset capture, Phase 5 per-shot
implementation, Phase 6 sound design and Phase 7 final review.

Save the user-confirmed product brief, requirements-to-execution decision table, visual
direction/tokens, styleframes or skip reason, feature-to-shot mapping, Gallery card names and
specific variants, final storyboard and data compliance policy as a stable design spec (or
provide them in full at the final-review handoff), to serve as the review baseline for
`final-review.md`. Do not let the independent review Agent rely on scattered chat history to
guess what the user confirmed.

## Defaults and skip rules

When the user authorizes the Agent to decide everything, it must still derive dynamically
from the product content: generate direction from visual tokens, choose shots from core
features and page states, recommend duration/aspect ratio/language from release channel,
feature count and reading density, and recommend music from brand energy and rhythm. Only
when neither the project nor the user description offers any relevant clue, use 30–38
seconds and 1920×1080 as the fallback. Data policy follows project risk: public demo data may
be kept; customer, personal or internal data is replaced with fabricated/anonymized content.
Before the first full-film render, the storyboard must still be submitted for the record,
unless the user explicitly asks not to see intermediate artifacts.

## Per-round reply format

```text
Current phase:
Confirmed:
Needs confirmation this round:
Delivered after confirmation:
```

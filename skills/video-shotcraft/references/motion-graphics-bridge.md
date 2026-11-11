# Working with Barty-Bart/motion-graphics: wiring explainer / b-roll into the workbench

The three skills `explainer-default`, `explainer-engaging`, and `motion-broll` come from
[Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics) (MIT) and are already
installed under `~/.config/opencode/skills/`. They are not Remotion skills: each produces an **HTML
`seek(t)` page**, then uses Playwright to screenshot frame by frame + ffmpeg to encode an MP4. So they
can't be auto-scanned into native cards by the workbench the way shot cards in `demos/` are. There are
two ways to wire them in; pick one based on the need:

| Approach | What you get | Cost |
|---|---|---|
| **Media card** (recommended, faithful) | The skill's rendered final film / segments / transparent b-roll go straight onto the workbench timeline, where they can be trimmed, speed-changed, opacity-adjusted, overlaid, and paired with SFX | In-shot properties aren't adjustable; only whole-segment editing |
| **Native port** (port on demand) | Rewrite a piece of motion grammar as `demos/<category>/<card>/<component>.tsx`, entering the motion library with per-item parameter tuning | Equivalent to reimplementing; a lot of work, and "similar" doesn't mean "the same" |

Try the media card first; only do a native port when the user explicitly wants to "change this shot's
copy/parameters in the panel".

## 1. Output contract of the three skills

| Skill | Output | Render command |
|---|---|---|
| `explainer-default` | 45–90s product demo, self-contained HTML + `buildAudio` | `node render.mjs page.html out.mp4 60 4 8` (the skill's SKILL.md ships render.mjs at the end) |
| `explainer-engaging` | 10–30s one continuous take, `seek(t)` loop | same as above |
| `motion-broll` | Word-by-word beat-synced b-roll clips; `bg:null` outputs a transparent panel | `NODE_PATH=./motion/node_modules node <skill>/engine/render.js dist/NN.html out/NN.mov 30000/1001` |

- Page contract: `window.VIDEO = {w,h,duration}`, `window.seek(t)` (a pure function of time), optional
  `window.buildAudio(ctx)`. Before rendering, self-check with stills, then produce a draft, then the
  final version.
- On first use of `motion-broll`, run `bash <skill>/scripts/setup.sh ./motion` to install Playwright.
- All three skills have a `?render` mode: no controls, the stage fixed at `w×h` in the top-left corner,
  for screenshots.

## 2. Wiring the output into the workbench (media card route)

The workbench's asset library scans the final-film project's `public/`: videos/images go to the
**Media** page, audio to the **SFX** page; dragging them onto the timeline creates `video-clip` /
`image-clip` / `audio-clip` (`timing:"realtime"`).

```bash
# 1) Create an asset directory in the final-film project (public is already within the workbench's link scope)
mkdir -p <final-film project>/public/broll
cp motion/out/*.mp4 <final-film project>/public/broll/

# 2) Have the workbench regenerate the asset manifest (works while the dev server is running)
node workbench/scripts/gen-index.mjs
```

Then refresh http://localhost:5198 → a `broll/` group appears on the Media page → drag it onto the
timeline. Video cards default to 150f; to cover a whole segment, drag the clip's right edge longer
(realtime cards play at their actual rate; beyond the original length the last frame freezes).

**Time alignment**: both sides convert with "seconds × project fps". The seconds in the skill's beat
sheet are the cut points; cutting the whole film by shot and putting each segment on the timeline
separately is easier to adjust than one long segment:

```bash
# example: cut a 60s final film into 5 segments per the beat sheet (-ss start -t duration, both in seconds)
ffmpeg -ss 0  -t 8  -i out/promo.mp4 -c copy out/seg-01.mp4
ffmpeg -ss 8  -t 10 -i out/promo.mp4 -c copy out/seg-02.mp4
```

Naming that follows `motion-broll`'s in-point convention (`0m32s40` = 0:32.40) makes it easier to line
up with the timeline.

**Transparent b-roll overlay**: `motion-broll`'s panel clips are ProRes 4444 `.mov` (with alpha), and
Chrome's `<video>` can't decode ProRes, so convert to VP9 WebM first and then put it in `public/`:

```bash
ffmpeg -i panel.mov -c:v libvpx-vp9 -pix_fmt yuva420p -b:v 0 -crf 18 panel.webm
```

After putting it on the timeline, use the video card's "Fit / Scale / Offset / Opacity" to lay it over
the speaker footage; sound effects go through the SFX page.

**Audio**: the skill's rendered MP4 already contains sound; if you only want the picture, use the video
card's "Mute" and route audio separately from wav/mp3 files in `public/` through SFX tracks, which makes
it easier to align them one by one.

## 3. When this doesn't apply

- The user wants **to change copy/color/font size per shot in the workbench**: media cards can't do
  that; follow `references/workbench.md` §3 to turn that motion into a Remotion shot card + `schema`.
- The user wants **shotcraft's template route** (Ink Press re-skin): don't mix the shot structures of
  the two systems; keep the template's existing timeline.
- Both skills' licences have been checked: motion-graphics is MIT (Geist font OFL, icons ISC,
  sound-effects' SFX CC0); Remotion's separate licence is still handled per this skill's instructions.

## 4. Suggested combinations

1. Use `explainer-*` first to settle the narrative structure (product brief → beat sheet → page).
2. When "the product's real page" is needed, have shotcraft capture the real page + use its shot cards
   for the UI section; splice the two skills' segments by timecode, then trim, speed-change, and add
   caption tracks uniformly in the workbench.
3. Adding b-roll to a talking-head video: `motion-broll` outputs transparent panel / full-frame segments
   → convert to WebM / MP4 → put in `public/broll/` → align per word in the workbench.

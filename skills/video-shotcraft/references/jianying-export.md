# JianYing project export: final film → editable JianYing draft

Export the Remotion timeline as a JianYing (CapCut CN) project file so the user can keep editing
caption content/font size/color in JianYing, apply speed change/reorder/color grade to each shot, and
adjust or replace SFX and BGM. In-shot motion (frame-by-frame procedural rendering) exceeds JianYing's
asset + keyframe model and can only be baked.

**When to trigger**: in any mode, after final film delivery, mention it once to the user as item 3 of
the three "delivery wrap-up" items — the final film can be exported as a JianYing project file (edit
captions, speed change, swap audio in JianYing). When the user asks, run the process in this document;
when the user explicitly asks to "export a JianYing project", run it directly without confirming again.

**Platform prerequisites**: verified on Mac JianYing Professional 11.2 (`jianying-export/mac_draft.py`);
the Windows version follows the upstream supported path but is not verified on real hardware
(`windows_draft.py`), so do a smoke test first (see §6). After JianYing opens a plaintext draft it
upgrades and saves it encrypted — a **one-way conversion**; to change anything, change the export script
and reinstall (idempotent overwrite), don't try to read back a draft that JianYing has modified.

## 1. Layering principle: what is editable, what is baked

| Level | Form in JianYing | Editability |
|---|---|---|
| In-shot motion (camera moves/particles/3D/per-element choreography) | Baked into the plate | Whole-segment speed change/color grade only |
| Shot boundaries | Plate cut per shot (same file, different source_timerange) | Speed change/reorder/trim |
| Screen-space captions/narration | JianYing native text tracks | Content/font size/color fully open |
| SFX / BGM | JianYing audio tracks (with volume) | Fully open |
| Individual elements the user names (logo/counter etc.) | Optional: picture-in-picture layer | Position/size/opacity |

Branded motion moments (title placements, logo lockup, and other custom-choreographed text) are baked by
default — splitting them into JianYing text loses the tuned entrance animation; split them only when the
user explicitly asks for editability, and explain the cost.

## 2. plate rendering

Add a `plate` inputProp to the Remotion project and render a clean plate with **no captions, no SFX, no
BGM**. Gate caption components with `getInputProps()` (no need to pass a prop down every level):

```tsx
// top of the caption component
import { getInputProps } from 'remotion';
const { plate } = getInputProps() as { plate?: boolean };
if (plate) return null;
```

```tsx
// gate all audio in Root
{bgm && !plate && <Audio src={staticFile('audio/bgm.mp3')} volume={0.72} />}
{!plate && SFX.map(...)}
```

```bash
npx remotion render src/index.ts <CompId> out/plate.mp4 \
  --props='{"bgm":false,"plate":true}'
```

After rendering, extract the same frames as the original film and compare (ffmpeg -ss): confirm captions
are stripped and everything else is visually identical frame by frame.

## 3. Extracting timeline data

Extract three tables from the Remotion project's constant tables (`SHOTS` in `theme.ts`, `CAPTIONS` and
the SFX table in Main.tsx). **Recompute the beat grid exactly in Python**; don't copy the approximate
frame numbers from comments:

```python
FPS = 30
BEAT0, BEAT_T = 0.0538, 0.47609        # exactly the same as theme.ts
def beatF(n): return round((BEAT0 + n * BEAT_T) * FPS)
def f2us(f): return round(f * 1_000_000 / FPS)   # frames → microseconds
```

- **Shot table** `(name, from frame, to frame)`: copy from the SHOTS definition (including non-beat
  boundaries pinned to real transients).
- **Caption table** `(Chinese, English, from frame, to frame)`: copy the arguments of each shot's caption
  component; **merge identical copy across adjacent shots into one segment** (a cross-shot continuation
  in the original film).
- **SFX table** `(file, target beat, peak second, volume)`: copy Root's pin-frame table. JianYing plays
  by placement position, so **do not include the Remotion-side output audio offset compensation** (that
  compensates for the coding offset of the Remotion render output chain, see sound-design §4.6, and is
  unrelated to JianYing playback): `start_f = beatF(beat) - round(peak_sec * FPS)`.
  Copy explicit truncation durations for long samples (e.g. keeping the reverb tail on an impact) as-is.

**Microsecond boundary rule**: adjacent segments' Timerange must "round the start/end separately, then
subtract" (`Timerange(f2us(f0), f2us(f1) - f2us(f0))`). Rounding the start and the duration separately
produces 1µs-level gaps/overlaps, and pyJianYingDraft reports SegmentOverlap outright.

## 4. Building tracks (pyJianYingDraft 0.3.x)

Environment: `python3.11 -m venv .venv && pip install pyJianYingDraft`; cover frame extraction needs
ffmpeg. Track-building skeleton (distilled from the synapse-promo-v2 acceptance version):

```python
import pyJianYingDraft as draft

folder = draft.DraftFolder(STAGING)          # create in a staging directory first; installing into the library is a separate step
script = folder.create_draft(NAME, 1920, 1080, fps=FPS, allow_replace=True)
script.append_track(draft.TrackSpec(draft.TrackType.video, name="Plate"))
script.append_track(draft.TrackSpec(draft.TrackType.audio, name="BGM"))
script.append_track(draft.TrackSpec(draft.TrackType.text, name="Captions EN"))
script.append_track(draft.TrackSpec(draft.TrackType.text, name="Captions ZH"))

# cut the plate: source=target over the same range → each segment can be speed-changed/reordered individually in JianYing
plate = draft.VideoMaterial(PLATE)
for _name, f0, f1 in SHOTS:
    rng = draft.Timerange(f2us(f0), f2us(f1) - f2us(f0))
    script.add_segment(draft.VideoSegment(plate, rng, source_timerange=rng),
                       "Plate")

# SFX: Remotion auto-mixes overlapping audio, but segments on the same JianYing track cannot overlap → greedy lane packing
sfx_segs = []
for file, beat, peak_sec, volume in SFX:
    mat = draft.AudioMaterial(os.path.join(SFX_DIR, file))
    start_f = max(0, beatF(beat) - round(peak_sec * FPS))
    dur_us = min(f2us(truncate_frames), mat.duration, f2us(TOTAL_F - start_f))
    sfx_segs.append((f2us(start_f), dur_us, mat, volume))
lanes, placed = [], []
for start, dur, mat, volume in sorted(sfx_segs):
    lane = next((i for i, end in enumerate(lanes) if end <= start), len(lanes))
    if lane == len(lanes): lanes.append(0)
    lanes[lane] = start + dur
    placed.append((lane, start, dur, mat, volume))
for i in range(len(lanes)):
    script.append_track(draft.TrackSpec(draft.TrackType.audio, name=f"SFX{i+1}"))
for lane, start, dur, mat, volume in placed:
    script.add_segment(draft.AudioSegment(mat, draft.Timerange(start, dur),
                                          volume=volume), f"SFX{lane+1}")

# one BGM segment (volume copied from Root)
bgm = draft.AudioMaterial(BGM)
script.add_segment(draft.AudioSegment(
    bgm, draft.Timerange(0, min(bgm.duration, f2us(TOTAL_F))), volume=0.72),
    "BGM")

# split bilingual captions into two tracks: one text segment can only have one font size, so larger Chinese / smaller English must be separate
for zh, en, f0, f1 in CAPTIONS:
    rng = draft.Timerange(f2us(f0), f2us(f1) - f2us(f0))
    script.add_segment(draft.TextSegment(zh, rng, **ZH_STYLE), "Captions ZH")
    script.add_segment(draft.TextSegment(en, rng, **EN_STYLE), "Captions EN")
script.save()
```

**Caption style conversion** (calibrated by measurement on Mac 11.2):

- JianYing's `TextStyle(size=…)` unit ≈ **percentage of canvas height**: size 15 renders
  ≈150px @1080p. CSS pixel font size ÷ 10.8 ≈ JianYing size (64px → 6.0).
- `ClipSettings(transform_y=t)` is normalized by half-height; `screen y = 540 × (1 − t)`:
  bottom caption area t ≈ −0.70 (y≈915) / −0.825 (y≈985).
- Use `TextBackground(color="#FFFFFF", alpha=0.82, round_radius=0.35)` for the scrim;
  colors are 0–1 float triples (#2C2C2C → (0.173,)*3).
- If no font is specified, JianYing's default is used; after export, remind the user they can switch
  fonts in JianYing for fine-tuning — font size/position are approximations, so tune parameters and
  reinstall to converge after user feedback.

## 5. Installing into the JianYing draft library

```python
import mac_draft                      # Mac; on Windows use windows_draft
info = mac_draft.macify(draft_dir, DRAFT_NAME)   # Mac three-pitfall adaptation + media packaging
bak = mac_draft.install(draft_dir, DRAFT_NAME, info)
```

The three Mac pitfalls (all handled by mac_draft.py; read its docstring before modifying the module):
the entry file name is `draft_info.json`; meta's `draft_materials(type 0)` must register all media
(otherwise a "media missing" dialog appears); sandboxed apps can only access `~/Movies`, so media must
be packaged into the draft's `Resources/` (otherwise "no access permission").

The Mac platform field needs local device fingerprints (device_id etc.); the module automatically
copies them from old drafts in the draft library that are still plaintext. **A brand-new machine often
has no plaintext old draft, in which case macify stops with an explicit error** (whether a
fingerprint-less draft can be loaded by JianYing is untested) — follow the error message to pass
`donor_draft`, or experimentally pass `allow_missing_fingerprint=True`, and feed the test results back
into the module comments.

Windows: `windows_draft.install(draft_dir, DRAFT_NAME)`, no registry; if the list doesn't refresh,
restart JianYing.

**The user must fully quit JianYing before installing** (Cmd+Q; osascript quit is ignored by JianYing,
don't force-kill). The install script has a built-in running check. Uninstall: `mac_draft.uninstall(name)`.

## 6. Acceptance

1. Script self-check: read the installed `draft_info.json` to verify track count/segment count/duration,
   and that every registered media entry passes `os.path.exists` with a path inside the draft directory.
2. Three checks on the user side: the whole film plays back smoothly and SFX land on the beat;
   double-click a caption to change text/font size/color; pick any plate segment and apply a speed change.
3. First use on a new machine / new JianYing version: run `jianying-export/smoke_test.py` first
   (injects a minimal three-track draft), confirm it opens with no "content damaged" and no "media
   missing" before doing the real film.
4. Explain at delivery: once JianYing saves, the draft is encrypted (one-way); to change the caption
   plan/shot segmentation, go back to the export script, change the parameters, and reinstall.
5. **Privacy**: the Mac draft's platform field contains local device identifiers (device_id/
   hard_disk_id/mac_address). **Do not distribute the self-contained draft directory directly to
   others** — deliver only the rendered final film externally; if someone really needs an editable
   project, re-export on their machine.

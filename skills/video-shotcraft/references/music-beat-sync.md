# music-beat-sync — BGM rhythm analysis and beat-sync methodology

For films with strong-beat BGM, **every transition and key motion must land on a beat**. This document gives a complete, reproducible process from "receiving a track" to "final film cut points with ≤3-frame error". Measured: a 70s, 18-shot, 131.97 BPM strong-drum promo produced this way had all cut points within ≤2.2f error in the post-render back-test (perceptual threshold about 3f).

## Contents

- When to enable
- Beat grid measurement
- Drum hit classification and energy structure
- Grid acceptance and artifacts
- Writing the timeline in beat numbers
- Post-render back-test
- Tool notes

## 0. When to enable

In stage 0, first check whether the user has already specified music.
- Already chosen → follow this document: analyze the rhythm first, then anchor every cut point/motion in the storyboard to a beat number
- Not chosen → defer BGM selection to stage 6 (see pipeline.md); at this point lay out the motion timeline by content rhythm, without forcing beat sync

**Iron rule: music first.** Do not design the storyboard before the grid passes acceptance; when durations don't match, change the time parameters, don't delete or alter the user's copy. Record all analysis timestamps in floating-point seconds, **convert to frames only in the last step before entering Remotion** (rounding early lets error snowball through the pipeline).

## 1. Beat grid measurement (don't trust beat_track's tempo scalar)

Run a one-off script with `uv run --with librosa --with scipy --python 3.11`:

```python
import numpy as np, librosa

y, sr = librosa.load("bgm.mp3", sr=None, mono=True)
tempo, beats = librosa.beat.beat_track(y=y, sr=sr, tightness=400, units="time")

# Key step: least-squares fit an evenly spaced grid to the beat sequence to get the true BPM and phase.
# The tempo scalar returned by beat_track can be off by 2%+ (measured 129.2 vs true 131.97),
# but the beat timestamp sequence it outputs is good—fit a line t_i = t0 + i*T to the whole sequence:
i = np.arange(len(beats))
A = np.vstack([i, np.ones_like(i)]).T
(T, t0), *_ = np.linalg.lstsq(A, beats, rcond=None)
bpm = 60.0 / T
residual = beats - (t0 + i * T)
print(f"BPM={bpm:.2f}  t0={t0:.4f}s  T={T:.5f}s  residual±{np.abs(residual).max()*1000:.0f}ms")
```

Acceptance criterion: a residual ≤ ±15ms (within half a frame) means the track is machine-timed and the grid is trustworthy; a large residual means tempo changes, requiring segmented fitting.

**Always check half/double ambiguity**: beat detection often jumps between 2x/0.5x (70 BPM reported as 140). The test is not listening but the drum data in the next section—under the correct grid, kicks should fall mostly on integer beats; if half the kicks fall on beats and half on half-beats, the grid is probably twice as fast. Score the three candidates 0.5x/1x/2x using the metrics in §3 and pick the one with the highest coverage.

**For complex tracks, separate the drum stem first**: dense vocals/bass bury drum attacks, and both beat_track and onset drift. A lightweight option is `librosa.effects.hpss` to take the percussive component; a heavier option is Demucs to separate the full drum track (see §6). After that, run all drum detection on the drum stem, not the full mix.

## 2. Drum hit classification and energy structure (decides what pins to which beat)

### 2a. Three-class transient detection

Different drum pieces drive different motion types; measure each frequency band separately (on the drum stem or the hpss percussive component):

| Class | Frequency band | Motion it drives |
|------|------|-----------|
| kick | 40–160 Hz | impact / slam / sudden shrink — the beat where the image "gets hit" |
| snare | 150–500 Hz body + 1–3 kHz attack (both required) | replace / flash cut / composition change — the beat where "something changes" |
| hihat | 6–14 kHz | micro-motion density — in dense hihat sections micro-motions can be dense; in sparse sections they must pull back |

```python
from scipy.signal import butter, sosfilt
def band_env(y, sr, lo, hi):
    sos = butter(4, [lo, hi], btype="band", fs=sr, output="sos")
    env = librosa.onset.onset_strength(y=sosfilt(sos, y), sr=sr)
    return env, librosa.times_like(env, sr=sr)

kick_env, times = band_env(y, sr, 40, 160)
# List the env energy at each integer beat position, sort to find the strongest hit:
for n in range(int((times[-1]-t0)/T)):
    t = t0 + n*T
    e = kick_env[np.argmin(np.abs(times - t))]
    # record (beat number n, energy e), take the top few as "big slam candidate beats"
```

Record hits as a list of `{t seconds, s strength, k class}` and archive it; when designing the storyboard, draw from them by class.

**The hit table is a candidate pool, not a trigger.** Every detected kick does not mean a picture impact every time—in strong-drum tracks (tech-house etc.) kicks occur on almost every beat, and executing "getting hit" every beat is just "the shot shaking with the rhythm" (an actual user complaint, see aesthetic-rules R4). The kick→impact mapping is only used to select the strongest hits of §2b from the candidate pool (2–3 in the whole film); all other kicks serve only as **timing** references for cut points and element-level motion, not as drivers of picture amplitude.

### 2b. RMS energy curve and structure table

Pull the whole-track energy curve with `librosa.feature.rms`, and use drum density to cut section boundaries. Produce two things for the design spec:

- **Music structure table**: from which beat the energy is full, at which beat the breakdown/silence section is—the storyboard's energy curve should follow it (a brand breathing slot at the breakdown is natural structure); in high-energy sections shots can run multiple layers of motion, in low-energy sections pull back to 1–2 layers
- **Strongest hit beat-number list**: the 2–3 biggest slams of the whole film (opening/climax/ending) must be pinned to these beats

**Common mistake (measured)**: the biggest slam was pinned to b52.5 (between two beats) while the strongest kick was on integer beat b52; post-render back-test deviation +5.75f. In strong-drum tracks accents almost always fall on integer beats; a half-beat pin must be supported by env data, not by ear.

## 3. Grid acceptance and artifacts (accept first, storyboard second)

Take the candidate grids (including 0.5x/1x/2x), align each against the nearest real drum transients, and compute four metrics:

| Metric | Meaning | Threshold |
|------|------|------|
| match | proportion of grid beats hitting real transients | ≥98% |
| mean_abs_ms | mean absolute alignment error | <10ms |
| drift | slope of the linear regression of residual over time (drift) | cumulative over the whole track <5ms |
| first-beat validity | whether grid beat 0 lands on a real musical attack | required |

Pick the winning grid by score and write **all candidates and the winning rationale** into the analysis artifacts for the record. When unsure, synthesize a click track for each candidate grid, overlay it on the original track and listen, but the metrics decide in the end, not the ear.

Analysis artifacts are archived with the project (they are the audit chain for every cut point):

```text
analysis/
  beat_data.json    # bpm, t0, T, beats[], hits[{t,s,k}], rms[], sections[]
  grid_drift.json   # match/error/drift of each candidate grid and winning rationale
  click_*.wav       # candidate click tracks (optional, for listening checks)
```

Timestamps in `beat_data.json` are always floating-point seconds, never pre-rounded; downstream depends only on the field names `bpm / beats / hits / rms / sections`.

## 4. Write the timeline in beat numbers, not frame numbers

In the Remotion project, make the grid constants; express all shot boundaries/motion keyframes with `beatF()`:

```ts
export const FPS = 30;
export const SOURCE_BEAT0 = 0.2244;  // source music analysis t0, seconds, consistent with beat_data.json
export const BEAT_INT = 0.45465;     // T, seconds
export const OUTPUT_AUDIO_OFFSET_SEC = 0; // fill with the measured value when post-render back-test confirms an output audio offset (§5b)
export const beatT = (n: number) =>
  SOURCE_BEAT0 + OUTPUT_AUDIO_OFFSET_SEC + n * BEAT_INT;           // beat→seconds
export const beatF = (n: number) => Math.round(beatT(n) * FPS);    // beat→frame

export const SHOTS = {
  s0_open:  { from: 0,        to: beatF(8) },
  s1_slam:  { from: beatF(8), to: beatF(16) },
  // …every shot boundary is beatF(integer beat); motion inside a shot uses local beats:
};
export const localBeat = (shot: {from: number}, n: number) => beatF(n) - shot.from;
```

Benefits: when swapping tracks/sections, change two constants and the whole film re-flows; the SFX pin-to-frame table also uses `beatF(n)`, sharing the same source of truth with the picture, so it never drifts. Keep source analysis values and render offset in separate accounts: `SOURCE_BEAT0` is the audit truth and never changes; the output offset only goes into `OUTPUT_AUDIO_OFFSET_SEC`.

**Anchor binding rules** (what uses the grid, what uses real transients):

- Dense regular cut points (a cut every beat/every two beats) → use the winning grid's `beatF(n)`
- Sparse accents, isolated freeze frames → **pin to real transients**, not grid interpolation points (tiny grid drift at sparse points gets amplified by a single accent into a perceptible deviation)
- Ending freeze → last real transient + RMS silence confirmation (to avoid pinning on the tail of the reverb)
- Video footage/SFX align by **internal peak**, not by file head:
  `clip start = target beat time − (peak time − trim offset)`; locate the peak with the audio energy envelope or FFmpeg frame difference

Design rules:
- Shot durations in beats (4/8 beats per shot); acceleration sections can use half-beat/quarter-beat steps
  (e.g. the converging approach of CUT_BEATS = [48, 49.5, 50.5, 51, 51.25])
- For step-type shots with one action per beat (checklist item by item, mosaic cell by cell), map the beat numbers directly
- When BGM drums are already dense, hold back SFX: pin only actions unique to the picture, give big slams only 2–3 places,
  leave the rest to the BGM drums
- **Full-frame impacts have a hard cap** (anything that applies instantaneous impact to the whole frame or camera layer:
  whole-frame scale pump/shake/flash frames/negative frames etc.): ≤3 per film, one-to-one with the §2b strongest hit
  list, adjacent occurrences ≥16 beats apart; beat-pump bursts ≤4 beats per burst
  and ≤1 per film, with a full hold after (the values marked on each card are the floor).
  The counting unit is **one use of a technique** (one application of a card = one slot); cards containing
  multiple internal flash frames (strobe/multi-cut string) are not counted per frame; their internal
  structure is governed by each card's own parameter table and use cap
- **Beat-sync motion lands on the hero element layer by default** (card/title/number); the whole frame and camera layer
  by default do not participate in per-beat movement; "one action per beat" means content stepping (checklist item by item/mosaic
  cell by cell), not whole-frame amplitude pulses
- Structural movement (shape morph/camera move/pose) uses continuous frame functions; impact events (appear/replace/
  flash/sudden shrink) switch on/off at the selected frame. Multiple layers of motion hitting the same frame creates the accent; if you need to
  offset, offset only 1–2 frames and it must be intentional, never accidental misalignment from rounding

## 5. Post-render back-test (closed loop, mandatory)

### 5a. Report the two kinds of error separately, don't conflate them

- **Audio truth error**: distance between designed cut-point seconds and real transient seconds; it verifies the
  analysis pipeline; thresholds: mean <5ms, all within ±33ms, 90% within ±15ms
- **Visual quantization error**: rounding error introduced when converting seconds to the nearest renderable frame; it verifies
  whether the frame rate is sufficient; it is the error of the `beatF()` rounding step, record it per anchor

The error ceiling for nearest-frame rounding is set by FPS: 30fps is ±16.7ms, 60fps is
±8.3ms, 120fps is ±4.2ms. **Do not claim <5ms visual precision on a 30fps delivery**;
if the quantization error report exceeds tolerance, raise the frame rate rather than changing the audio analysis.

### 5b. Extract the audio track from the rendered final film and back-test

```bash
ffmpeg -i out/promo.mp4 -vn -acodec pcm_s16le /tmp/render-audio.wav
```

Rerun the grid fit from step 1 on the rendered audio track (measure BGM from the video, not from the source file—
this validates audio encoding/alignment offset together), then compare one by one:
**designed cut-point frame number vs nearest measured beat frame number**, and output the error table.

| Verdict | Error |
|------|------|
| Pass | ≤3f (perceptual threshold) |
| Ideal | ≤1.5f |
| Must fix | any cut point >3f |

Pins that exceed the error threshold go back to step 4 to change the beat number or frame offset; re-render and re-measure until the whole table passes.

**For a systematic same-direction offset, check the output audio track offset first, don't hand-fix point by point.** If the error table shows a same-direction
equal offset (all cut points consistently +N frames), the root cause is almost always an audio track
offset in the render output chain (AAC encoder priming and other encoding/muxing stages; at 48kHz typically ≈1.28f;
mechanism and measurement method in sound-design §4.6), not beat analysis error. Diagnosis: take the
original BGM file and the rendered audio track through normalized cross-correlation to measure the offset. Fix: **set the output offset
as a separate constant, do not write it back into the source analysis value**—t0 in `beat_data.json` is the source music's
analysis truth and audit baseline; mixing in render offset causes double
compensation when changing codec or re-analyzing. Keep separate accounts in code:

```ts
export const SOURCE_BEAT0 = 0.2244;        // source music analysis t0, consistent with beat_data.json, never mixed with render offset
export const OUTPUT_AUDIO_OFFSET_SEC = 0.0427; // output audio track offset, measured per render pipeline (sound-design §4.6)
export const beatT = (n: number) => SOURCE_BEAT0 + OUTPUT_AUDIO_OFFSET_SEC + n * BEAT_INT;
```

All cut points in the film re-align at once via `beatT`; **do not hand-edit beat numbers per anchor**; on the SFX side, compensation
uses the same constant from sound-design §4.6. The perceptual harm of this kind of misalignment is more than "inaccuracy":
if the impact picture is off by 2–3 frames, viewers can't hear that it follows the drum, and a reasonable beat-sync motion reads as gratuitous shaking.

## 6. Tool notes

- librosa is not in the system python: `uv run --with librosa --with scipy --python 3.11 script.py`
- Tracks with vocals/complex arrangements drift with beat_track: first use `librosa.effects.hpss`
  to separate the percussive component and re-measure; if still not clean, run Demucs to separate the drum track—
  `uvx --from demucs demucs --two-stems=drums -n htdemucs bgm.mp3 -o analysis/`,
  then run all of §1/§2 on `drums.wav`
- BPM unstable (cross-validate multiple methods): madmom's RNN+DBN and Essentia's
  RhythmExtractor2013 can be the second and third votes beyond librosa; when the three disagree,
  go back to §3 and vote with transient coverage, don't guess
- Tempo-changing tracks (DJ transitions, accelerando): first use librosa's local tempogram
  (~5s window) to confirm the tempo change points, then fit in segments by energy section, each segment with its own t0/T

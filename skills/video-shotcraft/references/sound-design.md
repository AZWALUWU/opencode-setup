# sound-design — Sound design

Sound is a timeline-level asset: manage the SFX pin-to-frame table centrally; scene components do not embed audio.
New productions and sound swaps search and download from **Freesound**; see [sfx-sourcing.md](sfx-sourcing.md).
The repository no longer maintains a shared SFX library; the template's legacy audio is used only for as-is preview and regression verification.

## 1. Method

1. During storyboard, note the action, material, duration and timbre; pin SFX precisely after the picture timeline is locked.
   For beat-sync films where the user has already specified BGM, still analyze per [music-beat-sync.md](music-beat-sync.md) before storyboarding.
2. Lay the BGM first to set the energy skeleton, then pin actions unique to the picture. Strong drums already provide the beat; don't add an impact to every beat.
3. Choose SFX by film type and real sound source: whoosh (camera move), impact (landing), riser (buildup),
   sparkle (light effect), transition (transition); match distinctive actions with real foley.
4. Audition candidates in the context of the final film. Download counts, ratings, descriptions and waveforms are screening evidence;
   they cannot be written up as "already listened".
5. Download to the current project's `public/audio/sfx/`, keeping `audio-manifest.json` and
   `FREESOUND-CREDITS.md` with the files; Remotion reads only these fixed local files and does not go online to find sound at render time.
6. Derive the sound timeline from `SHOTS` for reuse by the workbench; re-check item by item after timeline changes, and finally accept per
   item A in [final-review.md](final-review.md).

## 2. BGM selection and mixing

The Freesound route covers SFX. BGM keeps user-specified music or the alternatives in `assets/audio/bgm/`;
for licensing see `assets/audio/ATTRIBUTION.md`; do not apply SFX licenses to music.

- Music energy should match the film structure. Product promos can try electronic beds with clear drums first; the user's tonal requirements take priority.
  Audition candidate tracks under the final film; avoid choosing music that doesn't fit the product character just because it is "upbeat/catchy".
- Set volume from measured material. The template's 0.34 BGM and 0.2–0.6 SFX are historical references only;
  `volume` is a multiplicative factor, not a target loudness. After layering multiple tracks, check for clipping and whether vocals/SFX are masked.
- Use `interpolate` for head/tail fades; lower the music during speech when there is voiceover.
- BGM `<Audio>` is controlled separately by the `bgm` inputProp (default true); films with BGM deliver two versions from the same
  timeline: with BGM / without BGM (SFX retained). Cross-platform no-BGM rendering uses
  `--props=props-nobgm.json`, file content `{"bgm":false}`.

## 3. Timbre and material selection

### 3.1 Build search terms from the picture

Full selection rules and CLI in [sfx-sourcing.md](sfx-sourcing.md). First clarify the sound source, texture,
attack length and tail, then search Freesound; don't use only broad words like `click` or `impact`.

| Picture | Query example | Screening focus |
|---|---|---|
| Card fly-in / camera move | `short soft whoosh` | attack peak position, no overly long tail |
| Paper card slide-in / page turn | `dry paper slide` / `single page turn` | real paper sound, single action |
| Switch / tap | `mechanical switch click` | short physical texture, avoid notification tones |
| Wordmark landing | `short cinematic impact` | weight, low end doesn't mask BGM |
| Typing | `computer keyboard typing` | rhythm density, section length, noise floor |
| Assembly and tail | `cinematic riser` / `subtle shimmer` | whether the rise reaches the landing point, whether the tail is natural |

### 3.2 Check duplicates before firing candidates

Two names or two Freesound IDs may correspond to the same sound. Use the manifest's SHA-256 to find identical files,
then audition to confirm timbre differences; the same recording in different encodings may have different hashes. Do not treat a renamed copy of the same sound
as two alternating samples. Don't download the whole library; take only the candidates the current action needs.

### 3.3 UI actions still need case-by-case timbre judgment

What S1 bans is game-style synthetic notification tone texture, not click actions. Real switch, shutter, glass, paper foley is usable;
`confirmation tone`, `bleep`, `notification` are often synthetic feedback and must not be selected just because the search term matches.
When the film deliberately depicts a "system notification", they can be used; explain the narrative reason in the design record.

Recording descriptions with an explicit sound source and equipment are useful clues; `made with my mouth`, `built-in mic`
may not suit a clean product film. Equipment names don't guarantee quality; still audition in the film.

## 4. Alignment techniques

### 4.1 Pin to frame, duration and volume

- Keep the central registry as `{ from, src, volume }[]`, extensible with `durationInFrames`;
  each entry's comment corresponds to an action, and the render layer mounts it with `<Sequence>`. The workbench derives tracks from the same table.
- Use the downloaded file's `analysis` as truth; do not treat duration/sample rate listed on the web page for the original file as measured on the preview file.
  `get` analyzes automatically; after processing or swapping files, run `analyze` again and update the manifest and hash.
- Set the playback window explicitly for action sounds, especially keyboard, ambience and mechanical long samples >5s.
  Trim Sequence to the action duration; lay the noise floor across the corresponding section; an impact's natural reverb may extend past the landing point—avoid hard truncation.
- For quiet material with peak below -12dB, first consider a cleaner candidate, or pre-process and re-analyze.
  A gain >1 can be used when necessary, but preview and render may behave differently; guard against clipping with measurements on the final film.
- The tool reports RMS energy peak in a 10ms window, sample peak and overall RMS, **not LUFS or true peak**.
  Material with multiple strikes or a crescendo requires manual choice of the semantic landing point; do not mechanically use the file's global maximum peak as the landing point for every action.

### 4.2 Prevent machine-gun feel on rapid-fire

Two-sample alternation, descending volume steps (e.g. 0.40→0.25), intervals following the animation acceleration.
When too dense to hear individually, collapse to a swoosh or fade out; don't let multiple long tails pile into noise.

### 4.3 riser→impact→sparkle: the shot-closing sentence

Start the assembly buildup with a riser, pin the impact at the landing, pair the tail with a sparkle. Determine the three intervals from the shot's
actual landing points, and select three matching sources from Freesound; don't reuse template file names or absolute frame numbers.
Whether to use this pattern is subject to the storyboard; don't force the same sound onto every ending.

### 4.4 Re-check after picture rework

If a shot's duration, order or action peak changes, re-check the corresponding sound window and all pin points after it;
adjusting only the picture without checking sound causes misalignment. Material selection can happen early; precise pinning happens after the timeline is locked.

### 4.5 Pin relative to shot start

Write `SHOTS.<shot>.from + offset`; beat-sync films write `beatF(n)`; new projects don't write bare absolute frame numbers.
When a shot start changes, SFX follows automatically, but after internal action changes you still need to re-check.

### 4.6 Two offsets to compensate for audio-picture alignment (hard rule)

The design intent is "the source peak lands on the target beat frame"; from intent to final film there are two offsets, and both
add up when uncompensated—in this repository's measurements the heaviest hit was 0.27s late, clearly reading as out of sync;
in beat-sync films 2–3 frames is enough that the audience can't hear "this hit follows the drum", and a reasonable beat-sync
motion reads as gratuitous shaking (S5 precedent). Unified formula (floating-point math, round in the last step):

```
Sequence.from = target peak frame − source peak lag frame − output audio track offset frame
```

**Offset one: final output audio track offset (measured per render pipeline).**
The final film's whole audio track has a fixed lag relative to video. The root cause is in the **output encoding/muxing
chain**, not the behavior of `<Audio>` or `Sequence.from`: AAC encoders have
encoder priming (warm-up samples padded at the head), typically 2048 samples at 48kHz
= 1.28f@30fps. In this repository's AiflPromo measurements click lagged 2032 samples,
impact 2066 samples (≈1.27–1.29f), matching the priming fingerprint; and the rendered artifact
(aifl-ref.mp4) audio track's edit list (elst media time=0) does not declare trimming this
padding, so after decoding it shows as a real offset. Remotion officially tracks the same family of issues:
remotion-dev/remotion#7099.

- **Record per pipeline, not per "film"**: the offset is determined by four factors: Remotion version + audio codec +
  sample rate + container; record the measured value together with the four factors; reuse only if all four are unchanged,
  re-measure if any changes. Priming magnitude varies by encoder (ffmpeg built-in
  aac ≈1024, fdk-aac 2048, Apple ≈2112 samples); do not assume a constant.
- The promo-ink era measured **4f** (≈133ms/6400 samples), far beyond what
  priming can explain, root cause unverified—kept only as a warning datum that "old constants cannot be carried across pipelines",
  not as a mechanism statement.

Measurement method (do after render; measure once per pipeline and reuse):

```bash
ffmpeg -i out/promo.mp4 -vn -acodec pcm_s16le /tmp/render-audio.wav
```

Normalized cross-correlation of 2–3 sharp SFX **original files** against the rendered audio track (numpy
`np.correlate` is enough); the peak position minus the designed frame number is the offset; the measurement
is only trustworthy when the residuals of multiple probes agree—measuring a single point may hit the source's own peak lag.

**Offset two: the source's own peak lag (measured per file).**
Many sources' energy peak is not at the file head (crescendo attacks, leading breath); aligning by file head means
arriving late. Measured examples: brush-write 2f, paper-slide 10f, ink-char as much as 24f.
Locate the peak with the audio energy envelope; record it with max_volume when a new SFX is ingested
(see 4.1; same principle as music-beat-sync §4 "align material by internal peak, not file
head").

Render layer implementation—the SFX table keeps the §4.1 `{ from, src, volume }` schema unchanged;
the three-term split happens in the calculation expression for `from` (audit chain complete, never hand-edit frame numbers one by one):

```tsx
// Measured on this pipeline: Remotion 4.x + AAC 48kHz mp4, 2026-08-23, click/impact two-probe cross-correlation
const OUTPUT_AUDIO_OFFSET_F = 1.28;
const PEAK_F: Record<string, number> = { 'impact-deep-whoosh.mp3': 2 /* measured per file */ };
const sfxFrom = (targetPeakF: number, src: string) =>
  Math.max(0, Math.round(targetPeakF - (PEAK_F[src] ?? 0) - OUTPUT_AUDIO_OFFSET_F));
// Table usage: { from: sfxFrom(SHOTS.outro.from + 35, 'impact-deep-whoosh.mp3'), src: …, volume: 0.55 }
```

Two boundary notes:
- **durationInFrames does not get the offset**: after the window shifts earlier, start and end re-align
  perceptually together; adding length to truncated SFX (explicit durationInFrames on long samples)
  would play content that should have been trimmed.
- `Math.max(0, …)` as a fallback means pins within about the first 2f of the film cannot receive full compensation,
  record the residual in the acceptance table; avoid designing head accents in the first 2 frames.

The BGM side is the same but accounted in a different place: the source music grid constant `SOURCE_BEAT0` stays at the analysis
truth, and the output offset is a separate constant participating in `beatT` conversion, see music-beat-sync
§5b—both use the same cross-correlation measurement method.

Acceptance: re-render after compensation, rerun cross-correlation on 2–3 probes, residual ≤0.5f passes.

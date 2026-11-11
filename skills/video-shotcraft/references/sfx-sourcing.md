# Freesound SFX sourcing

New productions and sound swaps get SFX directly from [Freesound](https://freesound.org); the shared local SFX library is no longer used.
User-specified sources still take priority. BGM follows a separate selection process, see [sound-design.md](sound-design.md) §2.
This module covers sourcing, download and provenance records; pinning, mixing and output offset compensation continue per sound-design.

## 1. Turn the picture into a sound requirement

For each cue record: corresponding shot/action, sound source or material, target duration, attack/tail, timbre and license requirements.
Example—paper card slide-in: `paper slide`, 0.2–0.8s, dry, single, no long tail, CC0.
Match the sound source first, then compare duration, recording description and popularity; don't search only for abstract emotions or a broad `click`.

- For single clicks/slides, don't pick long recordings mixing multiple actions unless the needed action can be clearly trimmed out.
- Download counts and rating counts assist ranking but cannot replace fit; a 4.4 with many ratings is usually more informative than a
  4.9 from 6 ratings. Cite actual data when recommending; keep missing values as unknown, never fabricate.
- Uploader descriptions provide clues about sound source, equipment, processing; prefer a clear and matching real sound source.
  Brand-name equipment doesn't guarantee quality, and mouth sounds or a built-in mic don't automatically mean unusable—judge by the project's texture.
- Judge UI action foley and synthetic notification tones separately; follow aesthetic-rules S1/S4.

## 2. Search

The script is self-contained, Python 3.9+ standard library, no Freesound API key needed; download/analyze need ffmpeg, ffprobe.
Run from the skill root; quote paths containing spaces. If installed elsewhere, use the script's absolute path.

```bash
python3 assets/scripts/sfx-source.py search "paper slide" --max-duration 1 --limit 5 --output /path/to/video/audio-search.json
python3 assets/scripts/sfx-source.py search "short cinematic impact" --license by --max-duration 3 --pages 2
```

Output JSON contains ID, title, author, asset page, preview URL, description, duration, download count, rating and rating count.
Preserve search relevance order, and filter license and duration again locally. `--pages` max 3 pages; narrow the keywords first,
don't substitute scraping more pages for sourcing. Search output is for comparison only, not license evidence for download.

License defaults to `cc0`; `by` allows CC0 and CC BY. Commercial product films do not accept BY-NC, Sampling+ or unknown licenses.
When the user is willing to accept attribution, use `--license by`; no need to ask repeatedly for each sound.

## 3. Download to the current video project

Replace the IDs with candidates returned by this search; `get` also supports known IDs and does not depend on a global cache.

```bash
python3 assets/scripts/sfx-source.py get fs:12345 fs:67890 --out-dir /path/to/video/public/audio/sfx
```

When CC BY is needed, pass `--license by` to `get` as well. Before downloading, re-read each asset's detail page,
verify the actual license URL and version, then download with bounded concurrency. It will not modify the network proxy, nor automatically switch to other sound sources.

Artifacts:

- `fs-<id>.mp3`: Freesound's high-quality **lossy MP3 preview**, not the uploader's original WAV.
- `audio-manifest.json`: source, author, asset page, license URL/version, preview flag, download time,
  SHA-256, modification records and actual audio analysis.
- `FREESOUND-CREDITS.md`: provenance and attribution list deliverable with the project; CC BY entries must go into the release page notes
  or final film credits, not just remain in project files. Edits such as cuts, speed changes, normalization must be recorded in `changes`.

Repeated downloads verify file hashes and will not overwrite same-named files that were self-modified or of unknown origin. Run only one `get` per output directory at a time.
On partial download failure the successful items still keep their manifest entries and the command exits non-zero; retry only the failed IDs based on per-item results.
When no candidates match, adjust the query; when the site times out/rate-limits/changes page structure, stop automated calls to that source and state the specific problem.
You may provide the asset page for manual download and then record provenance with the same fields; never pass off an HTML error page as audio.

When original quality or lossless processing is explicitly required, obtain the original file from the asset page via Freesound's supported login/download flow;
do not convert a preview to WAV and label it "original lossless material". Record the real file kind, address, hash and re-analyze.

## 4. Analysis, audition and integration

`get` automatically decodes and validates with ffprobe and ffmpeg, recording actual format/sample rate/channels, duration, sample peak,
overall RMS, 10ms RMS energy peak and the active region at -40dB relative to peak. These are not LUFS, true peak or exact action start points.
Recordings with multiple actions need the correct peak chosen; don't apply the file's global maximum peak to every cue.

Analyze processed files separately:

```bash
python3 assets/scripts/sfx-source.py analyze /path/to/video/public/audio/sfx/fs-12345.mp3 --output /path/to/video/audio-analysis.json
```

After processing, update the manifest's file name, SHA-256, `analysis` and `changes`; record the peak times of the original and processed files
separately. Audition in a browser or lay the candidate into the clip to check timbre, noise floor, tail and their relation to the music.
When the tool only has metadata/measurement capability, explicitly write "not auditioned"; do not describe download counts, waveforms or ffmpeg analysis as listening impressions.
Autonomous creation may select based on evidence and proceed; when the user asks to hear candidates, give the asset page or a supported local audio preview.

Then wire the fixed files into the central SFX table, with `from` derived from `SHOTS`/`beatF`, and compensate source peak and output offset per
sound-design §4.6. Downloaded files must be saved with the project; do not merely reference a remote URL.
The workbench shows project audio; after new downloads rerun `node workbench/scripts/open.mjs <project directory>` to update the index.

## 5. Template and delivery

Legacy files in `template/public/audio/` are kept for as-is runs and verification, not as a sourcing pool for new projects.
When using the template for a new product, keep the SFX action semantics and pin-to-frame structure, select sounds from Freesound, then re-measure and align;
when the user explicitly asks to reproduce the original sound, honor that and verify sources against the template license records.
Complete records from before the shared SFX directory was removed are available in Git history; BGM licensing remains in `assets/audio/ATTRIBUTION.md`.

Deliver audio files, manifest, attribution list and SFX timeline. Final check see [final-review.md](final-review.md) A10.

Sourcing method reference [vibe-motion/sound](https://github.com/vibe-motion/sound) (consulted version `01f81d6`);
this repository's CLI is an independent implementation and does not include its scripts or personal Clash config.

# Improving KeyFinder: notes to resume from

Started 2026-12-12. Status: reading and explaining done; no code changed yet.
Explainer page: https://claude.ai/artifact/JANHNAmv1A3mAo1y45v9SG (private to Peter); its source is [explainer.html](explainer.html).

## Where things live

- **Algorithm work:** this repo (fork of mixxxdj/libkeyfinder, identical to upstream as of 941e517, v2.2.8).
- **CLI:** `~/github/keyfinder-cli` (fork of evanpurkhiser/keyfinder-cli, with Peter's fixes and `tests/run-tests.sh`).
- **Caller:** djtools `ableton_aid.get_key_from_keyfinder_cli` runs `keyfinder-cli` and retries via a 16-bit WAV conversion if decoding fails; `actions.py` uses it to add keys to the database.
- **Test bench (not built):** probably in djtools, since that is where the library database and rekordbox keys are.
- **Report:** Ibrahim Sha'ath, *Estimation of key in digital music recordings*, MSc report, Birkbeck, 2011: https://www.ibrahimshaath.co.uk/keyfinder/KeyFinder.pdf

## How the current code works

1. **Preprocess** (`keyfinder.cpp`): mono average; windowed-sinc low-pass (Hamming window, 161 taps, cutoff B6 × 1.012 ≈ 2.0 kHz, built by inverse FFT in `lowpassfilter.cpp`); decimate by `floor(sr/2 / (B6 × 1.1))`, which is 10 at 44.1 kHz (giving 4410 Hz) and 11 at 48 kHz. Decimation keeps every Nth sample ("shortcut").
2. **Frames** (`spectrumanalyser.cpp`): `FFTFRAMESIZE` 16384 (about 3.7 s at 4.4 kHz), hop 4096 (about 0.93 s), Blackman window, FFTW real FFT, magnitudes. The end is zero-padded to whole hops.
3. **Direct spectral kernel** (`chromatransform.cpp`): 72 bands, C1 (32.70 Hz) to B6 (1975.5 Hz), on equal temperament at A440 (`constants.cpp`). Each band is a `1 - cos` window over FFT bins, width = center × p × (2^(1/12) − 1), with p = `DIRECTSKSTRETCH` = 0.8, so about ±41 cents and no overlap between bands. Coefficients are normalized by their sum and multiplied by the band frequency, so equal-amplitude tones give equal band values across octaves.
4. **Collapse** (`chromagram.cpp`): mean of all frames into one 72-vector. The values are linear magnitudes, with no log compression and no frame weighting.
5. **Classify** (`keyclassifier.cpp`, `toneprofiles.cpp`): each 72-element profile is a 12-element major or minor profile times six `OCTAVE_WEIGHTS` (0.40, 0.56, 0.52, 0.61, 0.60, 0.49, from C1 up). Cosine similarity is taken against all 12 rotations; the best of 24 wins. This is equivalent to an octave-weighted fold to 12 notes followed by a dot product with each profile, divided by that profile's norm. The `SILENCE` result only wins if every score is ≤ 0, which in practice means digital silence. `key_t` starts at A major = 0, and the profile ring is rotated 3 semitones because band 0 is C.
6. **API:** `keyOfAudio`, a progressive pair (`progressiveChromagram` / `finalChromagram` / `keyOfChromagram`) used by Mixxx, and `keyOfChromaVector` with override profiles. Only a `key_t` is returned; the 24 scores are discarded.

## Report vs. code

- **Kept:** DSK with p = 0.8, six octaves from C1 to B6, FFT 2^14 with a quarter hop, Blackman window, cosine similarity, no tuning correction, no segmentation. These were the report's chosen defaults.
- **Changed:** the profiles. The code's numbers do not match report Fig. 2.8 (major tonic 7.24, minor tonic 7.00, strong minor 4th), and the per-octave weights are new. Their origin is undocumented and looks like a later fit. The low-pass filter is computed for any sample rate; the report used Fisher's fixed coefficients.
- **Removed:** CQT, Goertzel, Harte's and the bin-adaptive tuning methods, HCDF and arbitrary segmentation, correlation scoring, and the Krumhansl, Temperley and Gómez profiles. Nothing is user-adjustable any more.
- **Report results** (100 dance tracks keyed by ear, MIREX scoring): KeyFinder 68.6 (59 exact), Mixed In Key 4.1 62.1 (51), Rapid Evolution 2 50.9, Rapid Evolution 3β 46.2. On the Beatles (179 songs) KeyFinder came last: 103.7/179 vs. Rapid Evolution 3β 137.9. Harte's tuning method helped the Beatles but hurt dance music. Segmentation did not help. The profile choice was the biggest single factor.

## Weak spots

- **Tuning.** Bands are pinned to A440 and only ±41 cents wide. In the explainer's model, results are stable to about ±25 cents and break down from about 35. This affects 432 Hz tracks (−32 cents), pitched masters and vinyl rips.
- **Relative and fifth confusions.** Am and C share every note. Bass overtones add energy on the fifth, and the 5th overtone of a root adds a major third.
- **Major or minor only.** There is no "ambiguous" answer and no modes. Riffs without a third get forced into major or minor.
- **One key per track.** Raw magnitudes are averaged, so loud drops dominate, drums and rap vocals flatten the pattern, and key changes are blended. The report noted hip-hop was hard.
- **No confidence output.**
- **Thin evidence.** The defaults were chosen on 100 tracks from 2011.
- **Code nit.** `LowPassFilterPrivate::filter` zeroes `workspace.lpfBuffer` on every call, so in progressive mode the first 160 samples of each chunk are filtered as if preceded by silence. The effect is tiny, and the fix is to keep the delay line across calls.

## Plan, in order

1. **Test bench.** Data: GiantSteps Key (604 Beatport two-minute previews), GiantSteps MTG Key (about 1,500), and a few hundred of Peter's tracks checked by ear. Run KeyFinder, rekordbox and every variant through it. Score exact matches, MIREX and Camelot-compatible results. Also record the margin between first and second place, so confidence can be calibrated.
2. **Expose the 24 scores and a margin** through a new API next to `keyOfAudio`, and add a `keyfinder-cli` flag. djtools could then flag close calls for a listen.
3. **Tuning estimate.** An extra pass at 3 bands per semitone finds the global offset; the kernel then shifts to match. Apply it only past about 15 cents, and keep it only if it wins on the bench.
4. **Frame weighting.** Compress magnitudes (log or square root), and down-weight percussive or noisy frames, using harmonic/percussive separation or spectral flatness.
5. **Refit the profiles and octave weights** on thousands of labeled tracks. Optionally add mode profiles or an "ambiguous" answer.
6. **Keys per rekordbox phrase**, for example "intro in Fm, body in Ab". rekordbox phrase data is already read in reforce (`tools/drop_review/rekordbox_phrases.py`).
7. **Benchmark a published neural key classifier** to see how much headroom is left.

Nothing has been decided beyond this order. Peter has not picked a first step yet.

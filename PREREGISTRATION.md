# Pre-registration of settings and analysis choices

Each section is filled in and marked APPROVED by the student, and committed, before the run
it governs. Changes after that go under "Deviations" with date and reason.

Status: EMPTY TEMPLATE (2026-12-05). Nothing decided yet.

## P1. TTV detection criteria (the rule being tested)
- Source of the rule and exact equations (ΔBIC, χ²_mod; MAD scaling as printed):
- Periodic model, period search range and grid:
- Preprocessing cuts applied to O–C before the test:
- Strong / weak thresholds:

## P2. How per-transit times are measured
- Timing method and why (and how it differs from the source survey's):

## P3. Null runs (no TTVs)
- Noise sources (templates, white, controlled red noise; β levels):
- SNR levels, transit counts, baseline:
- Trials per cell, master seed:

## P4. TTV-injection runs (detection power)
- Amplitudes (in units of per-transit timing error), periods, phases:
- Trials per cell, master seed:

## P5. Metrics and statistics
- False-alarm rate with intervals; detection power; comparisons:

## P6. ML false-alarm model (conditional)
- Label definition:
- Features (must exclude label-defining statistics):
- Models and baselines (base rate, lookup table, SNR-only rule):
- Grouped cross-validation scheme and final held-out fold:
- Calibration metrics (Brier, log loss, reliability diagram) and interpretability:
- Cut date after which ML moves to future work:

## P7. Catalog application
- Catalog file, version and download date:
- Which candidates are scored; out-of-range rule:
- Expected number of noise flags and its interval:

## Deviations
(none)

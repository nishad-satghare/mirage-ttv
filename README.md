# MIRAGE-TTV

**MIRAGE** — ML Inference of Rates of Artifact-Generated Events. (Unrelated to the STScI
"Mirage" JWST data simulator.)

CSRSEF / WSSEF 2027 science-fair project by Nishad Satghare. This project is separate from
the student's AP Research project (`tess-ephemeris-ap-research`); it reuses that project's
injection code and TESS noise templates as tools, credited in `data/README.md`.

## Goal (working summary)

Measure how often standard transit-timing-variation (TTV) detection criteria used in TESS
surveys flag planets with no TTVs as having TTVs when transits are injected into real TESS
noise, measure how often the same criteria detect injected TTVs, train an interpretable ML
model that estimates a per-system false-alarm probability, and use it to estimate how many
published TESS TTV candidates are consistent with noise alone.

## Status

| Part | Status |
|---|---|
| Repo structure, rules, AI-use record | Set up 2026-12-05 |
| Research Plan (student-written, CSRSEF, due Dec 18) | Not started in this repo |
| Pre-registration of Part 2 settings | Not started (`PREREGISTRATION.md`) |
| TTV detection test (student writes) | Not started |
| Null and TTV-injection runs | Not started |
| ML false-alarm model | Not started (conditional on the runs) |
| Catalog application | Not started |

No results exist yet. Do not quote any number from this repo until it is in a results file
produced by committed code.

## Layout

```
mirage_ttv/        package code (TTV test, injection wrappers, features, ML)
scripts/           runners and analysis scripts
configs/           run settings (one YAML per run; copied into each results folder)
tests/             unit tests; `python -m pytest -q` must pass before any run
data/templates/    TESS residual-noise templates (copied from the AP repo, see data/README.md)
data/external/     downloaded catalogs (e.g. CDS J/A+A/705/A5), with download date
figures/           committed figures
results/           run outputs (not committed; regenerable from config + seed)
PREREGISTRATION.md settings and analysis choices, fixed before each run
LAB_NOTEBOOK.md    dated log of every command, output, decision and fix
AI_USE.md          record of AI assistance (required for CSRSEF/ISEF)
```

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
pip freeze > requirements-lock.txt
python -m pytest -q
```

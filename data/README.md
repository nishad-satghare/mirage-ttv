# Data sources

Record every file here with its source, version and download date.

## Reused from the student's AP Research project
- `templates/`: TESS residual-noise templates (WASP-62 sectors 6–9, WASP-126 sectors 1–4,
  KELT-23 sectors 14–17), built by `scripts/build_templates.py` in
  `nishad-satghare/tess-ephemeris-ap-research`. Copy them with their `_meta.json` files and
  record the source commit here: ______ (not copied yet).

## External catalogs (to download; none downloaded yet)
- Naponiello (2026), A&A 705, A5 — CDS catalog J/A+A/705/A5 (Table A.1 and the full O–C
  list). Read the ReadMe first. Download date: ______
- NASA Exoplanet Archive / ExoFOP TOI table, if used. Download date: ______

## Raw TESS light curves
- Fetched from MAST via lightkurve into `data/raw/` (not committed). Log TIC, sector,
  cadence, product and quality mask in LAB_NOTEBOOK.md.

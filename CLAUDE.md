# Instructions for AI coding agents in this repo

High-school science-fair project (CSRSEF / WSSEF 2027), student: Nishad Satghare.
MIRAGE-TTV: false-alarm rate and detection power of TESS TTV detection criteria, measured by
injection–recovery in real TESS noise, plus an interpretable ML false-alarm model. Read
README.md, PREREGISTRATION.md and the end of LAB_NOTEBOOK.md first.

## Rules
- **Never invent, estimate, or fill in outputs, numbers, or results.** Report only what a
  command printed or a file contains. On failure, show the real error.
- **Label status honestly:** verified / in progress / proposed / not started. Pilot numbers
  are pipeline checks, never findings.
- **The student writes the core science code himself:** the TTV detection test
  (ΔBIC and χ²_mod), the label definitions, and the ML feature list. AI may explain, review,
  suggest tests and debug, and must say in AI_USE.md what it changed. Do not write these
  modules unless the student explicitly asks in that session, and log it if he does.
- **Do not change pre-registered settings** (PREREGISTRATION.md) after a run starts without
  the student's decision, logged as a deviation.
- **Do not run a main (full-size) experiment** unless the student explicitly says so in that
  session. Pilots first.
- **Stop at checkpoints** and wait for the student's decision: after the TTV-test unit tests,
  after each pilot, before each main run, before the ML test set is first used.
- **ML hygiene:** hold out whole noise templates (grouped CV); never use statistics that
  define the label as features; never touch the final test fold until the student says so.
- **Lab notebook:** append to LAB_NOTEBOOK.md after each step: date, command, key output,
  student decisions and why, errors and fixes.
- **AI_USE.md:** add a row for every file or function AI wrote or substantially changed.
- **Git identity for every commit:** `user.name "nishad-satghare"`,
  `user.email "2020496@apps.nsd.org"`. Don't commit `results/` or `data/raw/`.
- **Academic integrity:** do not write the Research Plan, abstract, poster or citations.
  Explaining, reviewing and suggesting structure is fine.
- Run `python -m pytest -q` after any code change; all tests must pass before a run.

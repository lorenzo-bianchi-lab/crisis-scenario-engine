# STATUS

Last completed: **v1.0.1: documentation fixes, a command-line default, a test** (2026-12-10). Before it: v1.0, a public project (2026-11-27), a university project (ESCP Business School, MiM) released for anyone running crisis simulation exercises. Done before: M0-M6, SPEC_V2 A-D and F, SPEC_V3 G, H, I, E, F (group and system-wide), K (prepared, not tested with a real model), SPEC_UI UI-1 to UI-4, the demo round, the Word documents round. Not built: phase J.

## What was built in v1.0.1
- **METHODOLOGY 8.2 and LIMITS, *The exercise script***: "carry no legal references" is gone; where an inject or a control team document names a decision, a stage or a resolution figure it carries a reference for orientation (METHODOLOGY, section 10).
- **LIMITS, *Simple funding***: no intragroup funding for a single bank; a cross-border group has intragroup transfers (see below).
- **LIMITS, *Cross-border group***: the joint decision of the college is recorded and changes nothing in the model. It was still listed as "Not built", against METHODOLOGY 9.1 and the CHANGELOG.
- **`python -m engine.group --system` without `--path`** runs the showcase's `path` of `config/systems.yaml` (early FoLtF, bail-in), as the app opens; it used to run `compare_path` (act_late, no decisions). `--help` says so; `--path act_late` gives the run with no decisions.
- **Slider timing test** (`tests/test_app.py`): a local benchmark. Target 1 second, limit 2 seconds: under the target it passes, between the two it passes with a warning, above the limit it fails.
- **Version 1.0.1**: CHANGELOG entry; `version` and `date-released` in CITATION.cff (affiliation unchanged); README project status and citation; test count 1,960 in README, METHODOLOGY and the workflow comment.

## How to run
- App: `./start.sh` | Tests: `.venv/bin/pytest -q` | Packs: see README, "Without the app"

## Acceptance, with real output
- `tests/test_system.py::test_the_command_line_runs_the_showcase_path_when_no_path_is_given`: `--system` prints the same as `--system --path early_foltf`, not the same as `--path act_late`; first line "Online bank X (first bank): Resolution: bail-in, last day 4, deposits lost 12.5%".
- Timing test: the warning branch and the failure branch were checked by lowering the target and the limit by hand ("re-runs took [0.93]s: slower than the 0.001s target"; "re-runs took [0.98]s, limit 0.002s").
- **`pytest -q` -> 1960 passed in one clean run (13 min 10 s), no warnings** (the slider re-run was under one second).

## From v1.0 (kept)
- Legal references from `config/legal.yaml` only (23 rows, from `docs/LEGAL_REFERENCES.md`, compiled by the author), with a switch in the app and `--no-legal-references`.
- `dev/` holds CLAUDE.md, the specs, the plans and this file; the Handbook PDF is not in the repository (README links to the EBA page).
- Public project files: README, LICENSE (MIT), CITATION.cff, CHANGELOG.md, `.github/workflows/tests.yml` (fast subset, about 915 tests in 20 seconds).
- The Word documents were opened in Word by the author and render correctly (2026-11-27); no PDF conversion here (no LibreOffice on this machine).

## Deviations and choices
- The LIMITS sentence on the college's joint decision was not in the list of fixes; it was corrected because it contradicted METHODOLOGY and the CHANGELOG.
- The timing test takes both forms asked for: one second stays the target, two seconds is the limit that fails.

## Open questions
- From before: decisions taken after FoLtF in design by objective; wording and legal references need a practitioner's review.

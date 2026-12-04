# AGENTS.md

Compact project context for coding agents (`claude`, `codex`, `agy`, ...).
Keep this short and current.

Coding standards and behavioral guidelines live in
[`CODING_RULES.md`](CODING_RULES.md); they apply to every session and every role.

## What this is

Credit risk portfolio project: a probability-of-default (PD) model on the
LendingClub dataset (2007-2018Q4), plus a recruiter dashboard (Streamlit, DE/EN,
`streamlit_app.py`, `app/`). Part of an application portfolio for data science
roles in the Swiss banking sector. The notebook lives in
`01_notebooks/prediction.ipynb`, the model code in `src/`, the bundle build in
`scripts/build_bundle.py` (output `04_models/bundle.joblib`, committed).
`docs/REPO_REVIEW.md` contains the repo review that produced the first work plan.

## Status

Issues #2-#13 (first work plan) and epic #39 (recruiter dashboard) are merged
into `main`, except #38: the deployment on Streamlit Community Cloud needs the
user's account; see `docs/DEPLOYMENT.md`. The relay handover notes are in the
git history (`HANDOVER.md`, `docs/handovers/`, removed 2026-12-04). New relay
runs are started with `agent-relay` (`relay init`); feature branches start from
the configured integration branch, or from `main` for interactive work.

## Working notes

- The raw dataset (`02_data/raw/accepted_2007_to_2018Q4.csv`, ~1.6 GB) is not in
  the repo. Tests and CI run on small synthetic DataFrames. Steps that need the
  real data: implement and document the code path, and say in the PR what could
  not be run against the full dataset so it can be verified locally.
- Never put a guessed metric in the README; only measured values from a run.
- Fill in the PR template (`.github/pull_request_template.md`), in particular
  the model/data leakage section. Do not write `Closes #N` in PRs into a
  non-default branch: it does not fire there, close the issue after the merge.
- `min_iv` is not stored in the bundle; it is read from the `train_scorecard`
  default (`default_min_iv`). Rebuilding with another threshold would make the
  scorecard page text wrong.
- Open: no test covers the order of `TARGET_NAMES` in `src/evaluate.py`; swapped
  labels would silently mislabel every classification report.

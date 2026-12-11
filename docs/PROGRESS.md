# Progress

## Current status

Phase: 1 complete (repo scaffolding, merged in PR #1) | Last checkpoint: 2026-12-10 | dbt build: n/a (no dbt project yet)

## Done

- Wrote the scaffolding: README (extended, not overwritten), LICENSE (MIT), .gitignore, .gitattributes, .env.example, .pre-commit-config.yaml, CONTRIBUTING.md, PR template, issue templates (phase task, bug report), CI workflow, dependabot config.
- Wrote docs/: PROGRESS, LEARNING_LOG, decisions, and skeletons for schema_notes, metric_dictionary and memo.
- PR #1 squash-merged into `main` (commit `79cbc9e`). CI job `lint-and-parse` passed on it in 51s. The lint and `dbt parse` steps skipped because no SQL or dbt project exists, so that pass only shows the workflow is valid.
- Branch protection enabled on `main`: PR required, `lint-and-parse` must pass, no force pushes or deletions, 0 required approvals, admin bypass left on.
- `gh` 2.106.1 installed and logged in (token in the Windows keyring, not in the repo).
- Local checks run: `git diff --check` (clean) and a manual final-newline and CRLF check (clean).
- Correction: real Python was installed all along (3.11 and 3.14 under `AppData\Local\Programs\Python`); the bare `python` command only hit the Microsoft Store stub because of PATH. Python 3.12.10 was installed with winget to match CI, and `.venv` was created with `py -3.12 -m venv .venv`.
- Installed in `.venv` and pinned in `requirements.txt`: pre-commit 4.7.0, sqlfluff 4.6.0, dbt-core 1.11.17, dbt-bigquery 1.11.3. `pip check` reports no broken requirements. dbt-core 1.12 was rejected: it pulls in `dbt-core-experimental-parser`, whose build failed with `CERTIFICATE_VERIFY_FAILED` while downloading from GitHub.
- `pre-commit run --all-files` (local, second run): trailing whitespace, end-of-file, check-yaml, large files, mixed line endings and gitleaks all Passed; sqlfluff skipped (no SQL files yet). The first run's mixed-line-ending hook rewrote CRLF to LF in the working tree (`core.autocrlf=true`) and reported Failed; it produced no tracked content change.
- CI now installs from `requirements.txt` so it matches local versions.
- Still not installed: gcloud CLI and a standalone gitleaks binary (the pre-commit gitleaks hook works without it).

## Decisions

- See [decisions.md](decisions.md) for the one-line decision log (includes the branch protection settings).

## Open questions

- Install the gcloud CLI (`Google.CloudSDK` on winget), then `gcloud auth application-default login`. Standalone gitleaks is optional.
- dbt-core is pinned to the 1.11 line. Revisit 1.12 later if the certificate error on `dbt-core-experimental-parser` is resolved.
- `pre-commit install` (git hook) has not been run yet; only `pre-commit run --all-files`.
- Repo location: CLAUDE.md says `C:\dev\ga4-growth-analytics`, but the working copy is under `C:\JOB\Data Projects 2026\`. Confirm it is outside OneDrive.
- CI placeholder dbt profile name `ga4_growth_analytics` must match `profile:` in `dbt_project.yml` when it is created, and the `dbt parse` step is still untested.
- Open one GitHub Issue per phase from the phase template (not done yet).
- The old `chore/repo-scaffolding` branch still exists on GitHub and locally. Delete it when convenient.

## Next step (exact)

Merge the `chore/python-tooling` PR once CI passes. Then install the gcloud CLI and authenticate with `gcloud auth application-default login`. After that, start phase 2 on branch `feat/staging-models` by inspecting the GA4 schema (`INFORMATION_SCHEMA` and `SELECT ... LIMIT`, dry-run first) and recording findings in `docs/schema_notes.md`.

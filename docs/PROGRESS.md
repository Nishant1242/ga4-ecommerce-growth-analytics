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
- Local checks NOT run: pre-commit, sqlfluff and gitleaks. They are not installed (`python` is only the Microsoft Store stub; pre-commit, sqlfluff, gitleaks, dbt and gcloud are missing).

## Decisions

- See [decisions.md](decisions.md) for the one-line decision log (includes the branch protection settings).

## Open questions

- Install tools: real Python (3.12 matches CI), then create `.venv`, install pre-commit, sqlfluff, dbt-bigquery; also gitleaks and the gcloud CLI.
- `requirements.txt` is in the CLAUDE.md repo structure but was not on the scaffolding list. Add a minimal one with pinned versions once Python is installed?
- Repo location: CLAUDE.md says `C:\dev\ga4-growth-analytics`, but the working copy is under `C:\JOB\Data Projects 2026\`. Confirm it is outside OneDrive.
- CI placeholder dbt profile name `ga4_growth_analytics` must match `profile:` in `dbt_project.yml` when it is created, and the `dbt parse` step is still untested.
- Open one GitHub Issue per phase from the phase template (not done yet).
- The old `chore/repo-scaffolding` branch still exists on GitHub and locally. Delete it when convenient.

## Next step (exact)

Merge this docs PR. Then install Python 3.12, the gcloud CLI and gitleaks, create `.venv`, install pre-commit, sqlfluff and dbt-bigquery, add a pinned `requirements.txt`, and run `pre-commit run --all-files`. After that, start phase 2 on branch `feat/staging-models` by inspecting the GA4 schema (`INFORMATION_SCHEMA` and `SELECT ... LIMIT`, dry-run first) and recording findings in `docs/schema_notes.md`.

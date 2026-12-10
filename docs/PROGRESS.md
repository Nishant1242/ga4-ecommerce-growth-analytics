# Progress

## Current status

Phase: 1 (repo scaffolding, branch `chore/repo-scaffolding`) | Last checkpoint: 2026-12-10 | dbt build: n/a (no dbt project yet)

## Done

- Wrote and committed the scaffolding: README (extended, not overwritten), LICENSE (MIT), .gitignore, .gitattributes, .env.example, .pre-commit-config.yaml, CONTRIBUTING.md, PR template, issue templates (phase task, bug report), CI workflow, dependabot config.
- Wrote docs/: PROGRESS, LEARNING_LOG, decisions (13 entries), and skeletons for schema_notes, metric_dictionary and memo.
- Checks run: `git diff --check` (clean) and a manual final-newline and CRLF check (clean).
- Checks NOT run: pre-commit, sqlfluff, gitleaks and the CI workflow. None of those tools are installed locally (`python` is only the Microsoft Store stub; pip, pre-commit, sqlfluff, gitleaks, dbt, gh and gcloud are all missing). CI has never run, and the `dbt parse` step is unverified because no dbt project exists.

## Decisions

- See [decisions.md](decisions.md) for the one-line decision log.

## Open questions

- Install tools: real Python (3.12 matches CI), then create `.venv`, install pre-commit, sqlfluff, dbt-bigquery; also gitleaks, gh and the gcloud CLI.
- `requirements.txt` is in the CLAUDE.md repo structure but was not on the scaffolding list. Add a minimal one with pinned versions once Python is installed?
- Repo location: CLAUDE.md says `C:\dev\ga4-growth-analytics`, but the working copy is under `C:\JOB\Data Projects 2026\`. Confirm it is outside OneDrive.
- CI placeholder dbt profile name `ga4_growth_analytics` must match `profile:` in `dbt_project.yml` when it is created.
- After the first green CI run: enable branch protection on `main`, and open one GitHub Issue per phase.

## Next step (exact)

Merge the `chore/repo-scaffolding` PR once CI passes (or confirm the first CI run). Then install Python and the tooling, run `pre-commit run --all-files`, and start phase 2 on branch `feat/staging-models` by inspecting the GA4 schema (`INFORMATION_SCHEMA` and `SELECT ... LIMIT`, dry-run first) and recording findings in `docs/schema_notes.md`.

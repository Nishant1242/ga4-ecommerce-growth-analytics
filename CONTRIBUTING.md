# Contributing

This is a solo portfolio project, but it follows a normal team workflow.

## Setup (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pre-commit install
```

Authenticate to BigQuery with `gcloud auth application-default login`. Do not download or commit key files. Copy `.env.example` to `.env` and fill in your own values.

## Workflow

1. Open (or pick) a GitHub Issue for the phase.
2. Create one branch per phase, for example `feat/staging-models` or `docs/readme-memo`.
3. Make small commits using [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`.
4. Open a pull request using the template. Link the issue ("Closes #N") and add a self-review comment.
5. CI must pass. `main` is protected, so changes land only through a squash-merged PR.

## Standards

- SQL: CTEs, consistent naming, comments on non-obvious logic. Linted with `sqlfluff` (BigQuery dialect).
- dbt naming: `stg_`, `int_`, `fct_`, `dim_`.
- Every figure in the README, memo or dashboard must come from a query or notebook committed here. No invented numbers.
- Never commit credentials, keyfiles or secrets.
- Record each design choice as one line in `docs/decisions.md`.

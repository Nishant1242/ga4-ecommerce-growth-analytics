# Decisions

One line per design choice: what, and why.

## Phase 1: Repo scaffolding

- README keeps the GitHub starter text and adds sections around it: nothing is overwritten, and the headline recommendation stays a placeholder until real results exist (Hard Rule 1).
- LICENSE is MIT with copyright 2026 Nishant Kadam: required by CLAUDE.md, permissive for a portfolio repo.
- `.gitignore` also ignores `profiles.yml` and `.claude/settings.local.json`: dbt profiles can hold project ids and keyfile paths, and local Claude settings should not be committed.
- `dashboard/data/` is not ignored: CLAUDE.md says the exported CSVs are committed for Tableau Public.
- `.gitattributes` forces LF on `.yml`, `.yaml` and `.sh` as well as `.sql`, and marks images binary: avoids Windows vs Linux CI differences (beyond the CLAUDE.md minimum).
- `.env.example` has no key file variable: authentication uses `gcloud auth application-default login`.
- `DBT_MAX_BYTES_BILLED` placeholder is 1 GB: a starting point only, to be confirmed with dry-run estimates in the dbt profile phase.
- pre-commit hook versions pinned to current release tags (pre-commit-hooks v6.0.0, sqlfluff 4.6.0, gitleaks v8.30.1): reproducible checks.
- pre-commit large-file limit is 1 MB: keeps dashboard CSV exports small.
- sqlfluff uses `--dialect bigquery` for now: the dbt templater is added once dbt models exist.
- CI never connects to BigQuery and only parses dbt with a placeholder OAuth profile: keeps cost at $0 and avoids stored credentials.
- CI steps skip cleanly when no SQL or dbt project exists: lets the first run pass so branch protection can be enabled.
- CI workflow token is `contents: read`: least privilege.
- Dependabot runs monthly for `github-actions` and `pip`: low PR noise on a solo repo.

## Phase 1: GitHub settings

- Branch protection on `main` requires a PR and a passing `lint-and-parse` check, and blocks force pushes and deletions: enforces the PR-per-phase workflow from CLAUDE.md.
- Required approvals set to 0: a solo owner cannot approve their own PR, so a higher number would block all merges.
- Admin enforcement left off: the owner can bypass in an emergency instead of being locked out.
- "Require branch up to date" left off: keeps squash-merges low-friction on a solo repo.
- `gh` token stored in the Windows keyring through `gh auth login`: no token or key file in the repo (Hard Rule 5).

## Phase 1: Python tooling

- Python 3.12 for `.venv`: matches the CI runner (3.12), so local and CI behave the same.
- Direct dependencies pinned in `requirements.txt` (pre-commit 4.7.0, sqlfluff 4.6.0, dbt-core 1.11.17, dbt-bigquery 1.11.3): reproducible installs, and Dependabot can now propose bumps.
- dbt-core held on the 1.11 line: 1.12 requires `dbt-core-experimental-parser`, whose build failed with `CERTIFICATE_VERIFY_FAILED`; certificate verification was not disabled as a workaround.
- CI installs from `requirements.txt` instead of unpinned packages: CI and local use identical versions.

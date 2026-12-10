# Learning Log

Each checkpoint adds concepts in my own simple words, plus self-check questions I got wrong.

## Phase 1: Repo scaffolding

### Concepts (draft notes, reword in your own words)

- **README:** the front door. Business question first, recommendation second, limitations stated plainly.
- **LICENSE (MIT):** without a license, public code is still "all rights reserved". MIT says reuse freely, keep my name.
- **.gitignore:** a "do not commit" list. Deleting a leaked secret later does not remove it from Git history.
- **.gitattributes:** pins line endings so Windows and Linux CI agree.
- **.env.example:** a blank form of the config. The real `.env` stays private.
- **pre-commit:** local checks that run before each commit (whitespace, YAML, sqlfluff, gitleaks).
- **CI:** a robot reviewer on a clean machine for every PR.
- **PR and issue templates:** the same questions every time, so nothing important is forgotten.
- **Dependabot:** proposes version upgrades as PRs.
- **PROGRESS.md:** the save-game file that lets any session resume cold.

### Self-check questions I got wrong

_None recorded yet. Add them here after answering the self-checks._

### Process lesson from this phase

- A check you did not run is not a passed check. The tools were missing, so pre-commit, sqlfluff, gitleaks and CI show as "not run" in PROGRESS.md, not "pass".

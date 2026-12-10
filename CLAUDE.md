# CLAUDE.md: GA4 E-commerce Growth Analytics

## 1. Project goal
Build a portfolio-grade analytics project on real GA4 e-commerce event data that shows what data analyst hiring managers screen for: advanced SQL, dbt, a cloud warehouse, a BI dashboard, statistics, and a clear business recommendation.

**Business question:** Where do users drop off, which acquisition channels bring valuable customers, and where should the next marketing dollar go?

**Owner:** Nishant Kadam (M.S. Data Science, UTA). Public GitHub repo. Budget: $0.

## 2. Environment
Windows 11, PowerShell, VS Code, Python venv at `.venv`, repo at `C:\dev\ga4-growth-analytics` (not inside OneDrive). Give PowerShell commands, not bash. Don't assume a tool is installed; check first.

## 3. Hard rules
1. Never invent numbers. Every figure in the README, memo or dashboard must come from a query or notebook committed in this repo.
2. The data is observational and obfuscated. Make no causal claims, and state limitations plainly.
3. Don't assume the schema. Inspect it first (`INFORMATION_SCHEMA`, `SELECT ... LIMIT`) and record findings in `docs/schema_notes.md`.
4. Write readable SQL: CTEs, consistent naming, comments on non-obvious logic.
5. Never commit credentials, keyfiles or secrets.
6. Record each design choice in one line in `docs/decisions.md`.
7. Do not add any resume claim or metric until it exists in the repo.

## 4. Data
- Source: `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` (Google Merchandise Store GA4 sample, about Nov 2020 to Jan 2021, one table per day).
- Event-level rows. Fields to inspect: `event_date`, `event_timestamp`, `event_name`, `event_params` (repeated key/value, holds `ga_session_id` and page info), `user_pseudo_id`, `traffic_source` (user-level first touch), `ecommerce`, `items`, `device`, `geo`.
- Session key: `user_pseudo_id` + `ga_session_id`.
- Expect `(not set)`, `(direct)`, `(data deleted)` and nulls in source and medium. Handle them explicitly and document how.

## 5. Cost guardrails (stay at $0)
- Use the BigQuery sandbox. Do NOT attach a billing account.
- Set a low `maximum_bytes_billed` in the dbt BigQuery profile. Check dry-run estimates before big queries.
- Always filter sharded tables with `_TABLE_SUFFIX`, select only needed columns, and materialize sessionized tables once.
- The public dataset is read-only. Write dbt output to a dataset in my own sandbox project.
- Authenticate with `gcloud auth application-default login`, not a downloaded key file.

## 6. Stack
BigQuery (sandbox), dbt Core + `dbt-bigquery`, SQL, Python (pandas, scipy or statsmodels, Jupyter), Tableau Public, Git + GitHub, GitHub Actions, `sqlfluff`, `pre-commit`, `gitleaks`.
Tableau Public cannot connect live to BigQuery, so export final mart tables as small CSVs to `dashboard/data/` and build the dashboard from those.

## 7. Repo structure
```
.
├── CLAUDE.md
├── README.md
├── LICENSE (MIT)
├── .gitignore  .gitattributes  .env.example  .pre-commit-config.yaml
├── requirements.txt
├── dbt_project.yml
├── models/
│   ├── staging/        # stg_ga4__events, stg_ga4__event_params
│   ├── intermediate/   # int_sessions, int_user_first_touch
│   └── marts/          # fct_sessions, fct_orders, fct_funnel_daily,
│                       # dim_channel, fct_cohort_retention, fct_customer_ltv
├── tests/              # singular tests
├── analyses/           # ad-hoc SQL, referenced from README
├── notebooks/          # power calculation, statistical checks
├── dashboard/          # data/ (CSV exports), screenshots, Tableau Public link
├── docs/               # PROGRESS.md, LEARNING_LOG.md, schema_notes.md,
│                       # decisions.md, metric_dictionary.md, memo.md
└── .github/            # workflows/ci.yml, PULL_REQUEST_TEMPLATE.md, ISSUE_TEMPLATE/
```
`.gitattributes`: `* text=auto` and `*.sql text eol=lf`.

## 8. dbt models
- `stg_ga4__events`: flatten sharded events, cast dates and timestamps, extract `ga_session_id`, page location and needed params with `UNNEST`.
- `int_sessions`: one row per session: start and end, event counts, engaged flag, device, country, session-level source and medium (documented fallback).
- `int_user_first_touch`: first-touch channel per user.
- `fct_sessions`, `fct_orders` (one row per transaction), `dim_channel` (documented channel grouping rules).
- `fct_funnel_daily`: sessions reaching view_item, add_to_cart, begin_checkout, purchase, by day, channel and device.
- `fct_cohort_retention`: users by first-visit week, with return activity by week.
- `fct_customer_ltv`: revenue per customer by acquisition channel over the observed window. State the short window as a limitation, since this is not true lifetime value.

## 9. dbt tests and docs
- `unique` and `not_null` on session and order keys; `accepted_values` on channel grouping; a relationship test between orders and sessions.
- Singular tests: funnel stages are monotonic per session, revenue is non-negative, order counts reconcile to raw purchase events.
- Descriptions for every mart and column. `dbt docs generate` must work.
- Naming: `stg_`, `int_`, `fct_`, `dim_`.

## 10. Metric dictionary (docs/metric_dictionary.md)
Define precisely: session, engaged session, conversion rate (session-based vs user-based), AOV, revenue per session, funnel step conversion, returning user, repeat purchaser, first-touch vs last-touch channel, and how `(not set)` is treated. The dictionary must match the code.

## 11. Analyses to complete
1. Funnel drop-off overall and by device and channel; identify the biggest leak.
2. Channel quality: sessions, conversion rate, revenue per session and AOV.
3. First-touch vs last-touch attribution, and where they disagree.
4. Cohort retention table with a short interpretation.
5. LTV by acquisition channel over the observed window, with caveats.
6. Experiment design for the biggest funnel leak: hypothesis, primary metric, minimum detectable effect, required sample size (Python power calculation in `notebooks/`). Label it clearly as a design, not a result.
7. Statistical checks: confidence intervals on key rates, and a significance test wherever a comparison is claimed.

## 12. Dashboard (Tableau Public)
Three views: (1) Executive KPIs and trend, (2) Funnel with device and channel filters, (3) Channel quality and cohort retention. Each view title states the takeaway.

## 13. Deliverables
- `docs/memo.md`: one-page recommendation: finding, evidence, proposed action, expected impact as a range with assumptions, and risks.
- `README.md`: opens with the business question and headline recommendation, then screenshots, how to run, caveats, and the dashboard link. Keep it updated at every checkpoint.
- CI: GitHub Actions running `sqlfluff lint` and `dbt parse` or `compile`. Run `dbt build` against BigQuery locally unless credentials can be stored safely, and paste the result into the PR.

## 14. LEARNING MODE (always on)
For every new concept, model or non-trivial query, before writing code give me:
1. **Layman explanation:** 2-3 sentences, no jargon, an everyday analogy.
2. **Industry example:** how a real team uses this in practice. Keep it realistic and generic; don't name a company unless certain of the fact.
3. **Why it matters here:** how it connects to this project's business question.
4. **Interview line:** one sentence I could say in an interview.
Then write the code with short comments, and end with a 3-question self-check. Do not continue until I say "next". Keep teaching blocks concise.

## 15. CHECKPOINT METHOD (protects the context window)
Work in small phases. At the end of every phase:
1. Update `docs/PROGRESS.md`: phase, what was done, files changed, decisions and why, open questions, exact next step.
2. Append to `docs/LEARNING_LOG.md`: concepts learned in my own simple words, plus self-check questions I got wrong.
3. Run the relevant checks (`dbt build`, lint) and record the result.
4. Commit and push (see section 16).
5. Say: "Checkpoint saved. Safe to start a new session."

At the start of every session, read only `CLAUDE.md` and `docs/PROGRESS.md` (plus files I name), summarize the state in 5 lines, and propose the next step. Don't re-read the whole repo.
Context hygiene: use targeted `grep` and partial reads, never paste large results (use `LIMIT` and aggregates), and if the conversation is getting long, checkpoint first.

`docs/PROGRESS.md` template:
```
# Progress
## Current status
Phase: <n> | Last checkpoint: <date> | dbt build: pass/fail
## Done
## Decisions
- <decision>: <why>
## Open questions
## Next step (exact)
```

## 16. GIT & GITHUB (production level from day one)
Setup before any modeling: public repo, README, MIT LICENSE, `.gitignore` (dbt `target/`, `dbt_packages/`, `logs/`, `.venv/`, `.env`, keyfiles, `.DS_Store`, notebook checkpoints), `.env.example`, `.gitattributes`, `pre-commit` (sqlfluff with BigQuery dialect, YAML check, trailing whitespace, gitleaks), short `CONTRIBUTING.md`, PR template (what changed, why, how tested, screenshots, checklist), issue templates.

Workflow:
- `main` is protected: PR required, CI must pass (enable branch protection after the first CI run).
- One branch per phase: `feat/staging-models`, `feat/sessionization`, `feat/marts`, `feat/analyses`, `feat/dashboard`, `docs/readme-memo`.
- Conventional commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `refactor:`), small and clear.
- One PR per phase with a self-review comment. Squash-merge. Tag `v0.1.0` after marts and `v1.0.0` when done.
- One GitHub Issue per phase as the backlog, linked in PRs ("Closes #N").
- CI badge in the README.

## 17. Session protocol
- **start:** read `CLAUDE.md` and `docs/PROGRESS.md`, summarize in 5 lines, propose the next step.
- **next:** move on after the self-check.
- **checkpoint:** run the checkpoint procedure now.
- **explain:** re-explain the last concept more simply with a different analogy.

## 18. Build order
1. Repo setup and tooling (scaffolding, pre-commit, CI, templates, BigQuery sandbox, dbt profile with bytes cap, schema inspection).
2. Staging and sessionization, plus tests.
3. Marts and metric dictionary.
4. Analyses, statistics and experiment plan.
5. Export CSVs and build the dashboard.
6. Memo, README, final CI and cleanup.

## 19. Definition of done
`dbt build` passes, CI is green, every number is traceable to committed SQL or a notebook, the metric dictionary matches the code, the README states limitations, and the dashboard is published.

## 20. Out of scope
Machine learning models, real-time pipelines, paid cloud services, and anything needing a billing account.

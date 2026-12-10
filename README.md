# ga4-ecommerce-growth-analytics

[![CI](https://github.com/Nishant1242/ga4-ecommerce-growth-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/Nishant1242/ga4-ecommerce-growth-analytics/actions/workflows/ci.yml)

End-to-end e-commerce growth analytics on real GA4 data: BigQuery + dbt marts for funnel, channel attribution, cohort retention and LTV, with a Tableau dashboard and a budget recommendation memo.

## Business question

Where do users drop off, which acquisition channels bring valuable customers, and where should the next marketing dollar go?

## Headline recommendation

_Pending. This section will be filled in only after the analyses are finished, and every figure will trace to committed SQL or a notebook._

## Status

Phase 1: repo scaffolding in progress. See [docs/PROGRESS.md](docs/PROGRESS.md) for the current state.

## Data

Google Merchandise Store GA4 sample, `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*` (event-level, one table per day, roughly Nov 2020 to Jan 2021).

## Screenshots

_Coming with the dashboard phase._

## How to run

_Coming once the dbt project exists. Setup will cover the Python venv, `gcloud auth application-default login` (no key files), the BigQuery sandbox and `dbt build`._

## Caveats

- The data is observational and obfuscated, so this project makes no causal claims.
- The observed window is short, so "LTV" here is revenue over the observed window, not true lifetime value.
- `(not set)`, `(direct)` and `(data deleted)` appear in source and medium. How they are handled will be documented in `docs/metric_dictionary.md`.

## Dashboard

_Tableau Public link coming in the dashboard phase._

## License

MIT. See [LICENSE](LICENSE).

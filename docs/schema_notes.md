# Schema Notes

Findings from inspecting `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`, recorded before any modeling (Hard Rule 3).

_Not inspected yet. This file is filled in during the staging phase using `INFORMATION_SCHEMA` and `SELECT ... LIMIT` queries, with dry-run byte estimates checked first and `_TABLE_SUFFIX` filters on every query._

## To record

- Table naming, date range and number of daily shards
- Column list and types (`event_params`, `user_properties`, `items`, `ecommerce`, `traffic_source`, `device`, `geo`)
- How `ga_session_id` and page location are stored in `event_params`
- Event names present and their counts
- Handling of `(not set)`, `(direct)`, `(data deleted)` and nulls in source and medium
- Anything that surprised me

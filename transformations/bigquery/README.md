# BigQuery SQL Transformations (Gold)

Plain BigQuery SQL that builds the **Gold layer**. BigQuery is the authoritative Gold layer. The SQL turns loaded data into a dimensional model for analytics and Looker Studio. **Airflow** runs these files in order: staging → core → marts.

| Layer | Folder | Purpose | Example objects |
|---|---|---|---|
| Staging | `staging/` | 1:1 with source tables. Rename to snake_case, cast types, light cleaning | `stg_results`, `stg_races`, `stg_laps` |
| Core | `core/` | Star schema: conformed dimensions and facts | `dim_driver`, `dim_constructor`, `dim_circuit`, `dim_race`, `fact_race_result`, `fact_lap` |
| Marts | `marts/` | Aggregates shaped for specific dashboards | `mart_driver_career_stats`, `mart_constructor_season_summary` |

## Conventions

- One object per `.sql` file, named after the object it creates.
- Use dataset placeholders (for example `${BQ_DATASET_CORE}`) rather than hardcoded project IDs.
- Prefer `MERGE` or partition overwrite for idempotent loads.
- Partition large facts by date and cluster by common filter keys (`season`, `driver_id`).

## Tooling decision

Plain `.sql` files, run by Airflow (for example with `BigQueryInsertJobOperator`). **dbt and Dataform are intentionally not used** at this stage. See `docs/decisions/`.

## Optional Gold export

Selected Gold tables may be exported to `gs://<lake>/gold/` as Parquet (for example with `EXPORT DATA`). These exports are derived copies. BigQuery stays the source of truth.

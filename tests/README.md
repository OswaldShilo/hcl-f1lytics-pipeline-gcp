# Testing Strategy

| Level | Folder | What it covers | Runs against |
|---|---|---|---|
| Unit | `unit/` | API response parsing, Beam `DoFn`s/`PTransform`s (via `TestPipeline` + `assert_that`), PySpark functions on small DataFrames | Local only, no network, no GCP |
| Integration | `integration/` | API clients against live public APIs, Beam pipelines on `DirectRunner` with real GCS/BigQuery in a dev project | Opt-in, marked `@pytest.mark.integration` |
| Data quality | (SQL, in `transformations/bigquery/`) | Not-null, uniqueness and referential checks on BigQuery tables | Run by Airflow after transformations |

## Fixtures

`fixtures/` holds **small, trimmed** sample API responses as JSON (for example a single race's results from Jolpica) so unit tests are deterministic and offline. JSON and CSV fixtures are tracked by Git. Never put real credentials or large datasets here. Avoid filenames containing `credentials`, `service-account` or `key`, because `.gitignore` blocks those names.

## Running

```bash
pip install -r requirements-dev.txt
pytest tests/unit
pytest -m integration          # requires GCP auth and a dev project
```

# Ingestion

Plain Python code that calls external F1 APIs and writes **raw, unmodified** responses to the GCS **Bronze** layer.

| Folder | Source | Data |
|---|---|---|
| `jolpica/` | [Jolpica F1 API](https://github.com/jolpica/jolpica-f1) (Ergast-compatible) | Seasons, races, results, qualifying, standings, drivers, constructors, circuits, pit stops, lap times |
| `openf1/` | [OpenF1 API](https://openf1.org) | Sessions, laps, positions, car data, intervals, weather (2023 onward) |

## Responsibilities

- Handle pagination, rate limits and retries.
- Write payloads to `gs://<lake>/bronze/<source>/<entity>/ingest_date=YYYY-MM-DD/`.
- Stay idempotent: re-running for the same date must not duplicate data.

## Out of scope

- No cleaning or reshaping. That belongs to `pipelines/batch/` (Beam).
- No direct writes to BigQuery.

## Notes

- Both APIs are public and need no API key.
- Respect each API's published rate limits. Jolpica enforces burst and hourly limits.

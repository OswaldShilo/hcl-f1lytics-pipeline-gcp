# Architecture Decision Records

Significant technical decisions are recorded here as short ADRs, numbered sequentially: `0001-<short-title>.md`.

Each ADR covers **Context**, **Decision**, **Alternatives considered** and **Consequences**.

## Decision log

| # | Topic | Decision | Status |
|---|---|---|---|
| 1 | Gold layer | BigQuery is the authoritative Gold layer. Optional Parquet export to GCS | Accepted |
| 2 | GCP region | `asia-south1` (Mumbai), consistent with the existing GCP project | Accepted |
| 3 | SQL tooling | Plain BigQuery SQL, executed by Airflow. No dbt or Dataform for now | Accepted |
| 4 | Python version | 3.12, **provisional**. Beam/Dataflow compatibility must be verified before installing or deploying | Accepted (provisional) |
| 5 | Dataflow packaging | Deferred until the first Beam pipeline is implemented. No custom containers now | Deferred |
| 6 | Infrastructure as Code | None for now. GCP resources are created and verified manually | Accepted |
| 7 | Streaming source | Simulator replays historical OpenF1 session data into Pub/Sub. No paid live telemetry | Accepted |
| 8 | Authentication | ADC locally. Attached service account on Compute Engine. Never create or commit SA JSON keys | Accepted |

## Still open

- Airflow runtime: self-managed (local / Compute Engine) vs Cloud Composer
- Dataflow packaging approach (see #5)
- Exact pinned dependency versions, after compatibility verification (see #4)

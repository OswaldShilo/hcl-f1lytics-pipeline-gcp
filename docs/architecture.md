# Architecture A — Dataflow-centric

## Overview

Architecture A uses **Apache Beam on Dataflow** as the single primary processing engine for batch and streaming. Other components each have a narrow, clearly defined role. All resources are in **`asia-south1` (Mumbai)**.

## Components and responsibilities

| # | Component | Responsibility | Input | Output |
|---|---|---|---|---|
| 1 | Python ingestion | Fetch raw data from APIs | Jolpica, OpenF1 | GCS Bronze (JSON) |
| 2 | Beam batch (Dataflow) | Parse, validate, type, deduplicate, conform | GCS Bronze | GCS Silver (Parquet), BigQuery staging tables |
| 3 | OpenF1 replay simulator | Replay **historical** OpenF1 session data as timed events | GCS Bronze (OpenF1) | Pub/Sub topic |
| 4 | Beam streaming (Dataflow) | Windowed aggregation of replayed telemetry | Pub/Sub | BigQuery, GCS Bronze archive |
| 5 | BigQuery SQL (plain) | Build the **Gold** layer: dimensional model and marts | BigQuery staging | BigQuery core and marts |
| 6 | Gold export *(optional)* | Export selected Gold tables to Parquet | BigQuery Gold | GCS `gold/` |
| 7 | PySpark (Dataproc) | Supplementary historical backfills / heavy analytics | GCS Silver | BigQuery |
| 8 | Airflow | Schedule and chain 1, 2, 5, 6, 7. Run BigQuery SQL and data-quality checks | — | — |
| 9 | Looker Studio | Dashboards | BigQuery marts | — |

## Medallion layers

| Layer | System of record | Notes |
|---|---|---|
| Bronze | GCS | Raw API payloads, immutable, partitioned by ingest date |
| Silver | GCS (Parquet), loaded into BigQuery staging | Cleaned, typed, deduplicated |
| **Gold** | **BigQuery** (authoritative) | `core` (dimensions/facts) and `marts` (dashboard aggregates) |
| Gold export | GCS (Parquet), optional | Derived copy exported from BigQuery. Never used as a pipeline input |

## Data lake layout (GCS)

```
gs://<lake-bucket>/
├── bronze/
│   ├── jolpica/<entity>/ingest_date=YYYY-MM-DD/*.json
│   ├── openf1/<entity>/ingest_date=YYYY-MM-DD/*.json
│   └── telemetry_stream/...           # raw archive of streamed events
├── silver/
│   └── <entity>/season=YYYY/*.parquet
└── gold/                              # OPTIONAL Parquet exports from BigQuery
    └── <table>/export_date=YYYY-MM-DD/*.parquet
```

## SQL transformations

- Gold is built with **plain BigQuery SQL** files in `transformations/bigquery/`.
- **Airflow** runs them (for example with `BigQueryInsertJobOperator`) in dependency order: staging → core → marts.
- dbt and Dataform are deliberately **not** used at this stage.

## Data sources

| Source | Coverage | Used for |
|---|---|---|
| Jolpica | 1950 → present | Results, standings, qualifying, pit stops, lap times, reference data |
| OpenF1 | 2023 → present (historical endpoints) | Sessions, laps, positions, car telemetry, intervals, weather. Also the source for the streaming replay |

## Streaming design (simulated)

The project does **not** use paid or live telemetry feeds. A simulator reads **historical** OpenF1 session data (already ingested to Bronze) and publishes it to Pub/Sub at real or accelerated speed, keeping each event's original timestamp. This exercises the same streaming path a live feed would use: event-time windowing, watermarks and late data.

## Security model

- **No service account JSON keys**, ever.
- Local development: Google **Application Default Credentials** (`gcloud auth application-default login`).
- Compute Engine: the VM's **attached service account**, found automatically through ADC.
- Dataflow / Dataproc: the worker service account configured on each job.
- Least-privilege IAM per workload. Secrets, if ever needed, live in Secret Manager.

## Infrastructure

GCP resources are currently **created and verified manually**. No Terraform or other IaC exists in this repository, and repository code must not create cloud resources. IaC may be introduced later through an ADR.

## Runtime and packaging

- **Python 3.12** is the provisional development version. Apache Beam and Dataflow support for it **must be verified** before installing dependencies or deploying.
- **Dataflow packaging** (`setup.py`, `pyproject.toml`, or a custom container) will be decided when the first Beam pipeline is built. Nothing is set up for it now.

## Cost controls

- Dataproc: ephemeral clusters or Dataproc Serverless only.
- Dataflow streaming jobs are **stopped when not demonstrating**. They bill continuously while running.
- Cloud Composer deferred. Airflow runs on a self-managed environment.
- GCS lifecycle rules on Bronze. BigQuery partitioning and clustering to limit bytes scanned.

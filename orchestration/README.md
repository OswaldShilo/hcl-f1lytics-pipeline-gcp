# Orchestration (Apache Airflow)

Airflow DAGs that schedule and chain the pipeline:

```
ingest (Jolpica / OpenF1) → Dataflow batch → BigQuery SQL (staging → core → marts) → data-quality checks
                                         ↘ Dataproc PySpark (periodic backfill)      ↘ optional Gold Parquet export
```

Airflow is also the **executor for the plain BigQuery SQL** in `transformations/bigquery/`. There is no dbt or Dataform layer.

DAG files go in `dags/`.

## Why Airflow isn't in `requirements.txt`

Airflow must be installed with its official **constraints file** and often conflicts with Apache Beam's dependency pins. Use a **separate virtual environment** (or Docker) for Airflow:

```bash
# Example only. Pick Airflow and Python versions that match your environment.
pip install "apache-airflow[google]==<AIRFLOW_VERSION>" \
  --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-<AIRFLOW_VERSION>/constraints-<PYTHON_VERSION>.txt"
```

## Runtime options

| Option | Cost | Notes |
|---|---|---|
| Local Airflow (Docker / standalone) | Free | Default for development. Authenticates via ADC |
| Self-managed on Compute Engine | Low | Authenticates via the VM's attached service account. No key files |
| Cloud Composer | High (always-on environment) | Deferred because of cost |

## Conventions

- DAGs only **orchestrate**. Business logic lives in `ingestion/`, `pipelines/` and `transformations/`.
- Use Google provider operators (`DataflowStartPythonJobOperator`, `BigQueryInsertJobOperator`, `DataprocSubmitJobOperator`).
- Read connection details from Airflow Connections/Variables, never from code.

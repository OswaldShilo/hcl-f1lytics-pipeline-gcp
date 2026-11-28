# PySpark on Dataproc (supplementary)

PySpark jobs submitted to **Dataproc**. This is a **supplementary** workload that shows distributed Spark processing. It is **not** the primary engine. Beam/Dataflow is.

## Intended use

- Heavy, one-off or periodic **historical backfills**, for example reprocessing all seasons of lap-time data from Silver.
- Analytical computations that suit Spark well, such as large window functions over full lap history.

## Conventions

- Jobs read from GCS Silver and write results to BigQuery (via the Spark BigQuery connector). BigQuery is the authoritative Gold layer.
- `pyspark` is **not** in `requirements.txt`. The Dataproc image provides Spark at runtime. Install it locally only if you need to test jobs.
- Prefer **ephemeral** clusters or **Dataproc Serverless** to control cost. Never leave clusters running.

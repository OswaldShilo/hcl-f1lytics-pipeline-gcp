# Pipelines (Apache Beam → Dataflow)

The **primary processing engine** for Architecture A. Every pipeline here is an Apache Beam (Python SDK) pipeline that runs on **Google Cloud Dataflow**, and on the `DirectRunner` locally for development and tests.

| Folder | Mode | Flow |
|---|---|---|
| `batch/` | Bounded | GCS Bronze (JSON) → parse, validate, type, deduplicate → GCS Silver (Parquet) and BigQuery tables |
| `streaming/` | Unbounded | Pub/Sub (historical OpenF1 sessions replayed by a simulator, not live or paid telemetry) → windowing / aggregation → BigQuery, with a raw archive to GCS Bronze |

## Conventions

- Keep transforms (`DoFn`s, `PTransform`s) small and unit-testable with `TestPipeline`.
- Pass project, bucket and dataset names as pipeline options. Never hardcode them.
- Dataflow workers run as a dedicated service account. No key files.
- Records that fail validation go to a dead-letter output, not silently dropped.

## Packaging (deferred)

Dataflow workers need this repo's shared code shipped with each job. **How it's packaged (`setup.py`, `pyproject.toml`, or a custom container) will be decided when the first Beam pipeline is implemented.** No packaging files or containers are added before then.

## Python / SDK compatibility

Development uses Python 3.12 provisionally. Before installing dependencies or submitting a job, check that the chosen Apache Beam version supports Python 3.12 and that Dataflow supports that Beam SDK version. The local Python version must match the Dataflow worker's Python version.

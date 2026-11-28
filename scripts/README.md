# Scripts

Small developer helper scripts, for example:

- Running a Beam pipeline locally with the `DirectRunner`
- Submitting a Dataflow or Dataproc job with the right options
- Running the Pub/Sub telemetry simulator

Scripts should be thin wrappers. Real logic belongs in `ingestion/`, `pipelines/` or `transformations/`. Scripts must read configuration from the environment and never contain credentials.

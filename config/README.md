# Config

**Non-secret** configuration shared across components, for example:

- BigQuery table schemas (JSON) used by Beam and load jobs
- Data lake path conventions per layer and entity
- Per-environment settings (`dev`, `prod`) such as dataset names and regions

## Rules

- No secrets, keys or credentials here. Ever.
- Environment-specific values (project ID, bucket names) come from environment variables (`.env` locally, see `.env.example`) or Airflow Variables.

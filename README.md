# F1lytics — GCP Data Pipeline

Formula 1 analytics on Google Cloud (Architecture A, Dataflow-centric). Data comes from the Jolpica and OpenF1 APIs, is processed with Apache Beam on Dataflow, and is modelled in BigQuery for Looker Studio.

**Stack:** Python · GCS · Dataflow (Beam) · Pub/Sub · BigQuery · Dataproc (PySpark) · Airflow · Looker Studio

## Setup
```bash
python -m venv .venv && .venv\Scripts\activate   # Python 3.12, provisional: verify Beam/Dataflow support first
pip install -r requirements-dev.txt
cp .env.example .env
gcloud auth application-default login            # never use service account key files
```

Design notes are in [`docs/`](docs/).

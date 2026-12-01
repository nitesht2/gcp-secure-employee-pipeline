<p align="center">
  <img src="assets/banner.png" alt="GCP Secure Employee Pipeline" width="100%">
</p>

# GCP Secure Employee Data Pipeline

A daily Google Cloud pipeline that generates synthetic employee records, masks salaries and hashes passwords before the data reaches BigQuery, and serves the result to Tableau.

[![tests](https://github.com/nitesht2/gcp-secure-employee-pipeline/actions/workflows/tests.yml/badge.svg)](https://github.com/nitesht2/gcp-secure-employee-pipeline/actions/workflows/tests.yml)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

<img width="675" height="431" alt="Pipeline dashboard" src="https://github.com/user-attachments/assets/e4b2692f-9c7a-4fb9-a4c3-0ff55d64e1c1" />

## Why it exists

Analytics teams often need HR-style data in the warehouse without exposing the sensitive columns. This project shows one way to do that on GCP: protect the sensitive fields in the transform layer, so the raw salary and password values never land in BigQuery, and run the whole thing on a schedule with Airflow. It runs on synthetic data, so it is safe to share and reproduce.

## Features

- Synthetic employee data generator (Faker) with a fixed seed, so output is reproducible
- Salary masked to `xxxxx` and password replaced by a one-way SHA-256 digest (or HMAC-SHA256 when a pepper is set)
- Optional upload of the raw extract to Cloud Storage when `GCS_BUCKET` is set
- Airflow DAG on Cloud Composer: `extract` then `start Data Fusion pipeline`, daily, with 1 retry and email on failure
- The no-code Data Fusion transform reproduced in plain Python (`transforms/secure_transform.py`) with unit tests, run in GitHub Actions
- All environment-specific values (bucket, region, Data Fusion instance and pipeline, alert email) read from environment variables

## Architecture

```mermaid
flowchart LR
    A[extract.py<br/>Faker to CSV] -->|upload| B[(Cloud Storage<br/>raw landing zone)]
    B --> C{Cloud Data Fusion<br/>no-code transform}
    C -->|mask salary to xxxxx| D
    C -->|SHA-256 hash password| D[(BigQuery<br/>warehouse)]
    D --> E[Tableau<br/>dashboard]
    O[Cloud Composer / Airflow<br/>@daily] -.runs.-> A
    O -.triggers.-> C
```

1. Airflow runs `dags/scripts/extract.py`, which writes `employee_data.csv` and uploads it to GCS.
2. Airflow then starts the Cloud Data Fusion pipeline, which masks `salary` and hashes `password`.
3. Data Fusion writes the protected rows to BigQuery, and Tableau reads from BigQuery.

The DAG orders the tasks as `extract_data >> start_datafusion_pipeline`, so the transform only runs after a successful extract.

## What the protection looks like

Sample rows from the committed files (`employee_data.csv` and `employee_data_secure.csv`, generated with seed 42):

| Field | Raw | Protected |
|-------|-----|-----------|
| `salary` | `46556` | `xxxxx` |
| `password` | `JFCrn](l.2ed` | `23b8e6eb...0a987ee7` (SHA-256) |

All other columns (name, email, phone, address, job title, department) pass through unchanged.

## Tech stack

Python, Faker, Google Cloud Storage, Cloud Data Fusion, BigQuery, Cloud Composer (Apache Airflow), Tableau, pytest, GitHub Actions.

## Run locally (no GCP needed)

These steps were run end to end on a clean virtualenv. No keys or cloud access are needed.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt pytest

python dags/scripts/extract.py                 # writes employee_data.csv (100 rows), skips upload
python transforms/secure_transform.py employee_data.csv employee_data_secure.csv
pytest tests/ -v                               # 3 unit tests for the transform
```

With the default seed and no `PII_PEPPER`, the regenerated files match the committed samples row for row.

## Run the full GCP pipeline (needs a GCP project)

The Cloud Data Fusion pipeline itself is not included in this repo. You build it in the Data Fusion UI.

1. Create a GCS bucket, a Cloud Data Fusion instance, and a BigQuery dataset.
2. In Data Fusion, build a pipeline that reads the CSV from GCS, masks `salary` to `xxxxx`, applies SHA-256 to `password`, and writes to BigQuery. `transforms/secure_transform.py` is the reference for the expected output.
3. Copy `dags/` (including `dags/scripts/`) to your Cloud Composer DAGs bucket and add `faker` to the environment's PyPI packages.
4. Set the environment variables below on the Composer environment.
5. Turn on the `employee_secure_daily_pipeline` DAG.

## Configuration

All values are read from environment variables. None are required for the local run.

| Variable | Used by | Purpose |
|----------|---------|---------|
| `NUM_EMPLOYEES` | `extract.py` | Number of rows to generate (default 100) |
| `GCS_BUCKET` | `extract.py` | If set, upload the raw CSV to this bucket as `employee_data.csv` |
| `PII_PEPPER` | `secure_transform.py` | If set, hash passwords with HMAC-SHA256 using this key |
| `ALERT_EMAIL` | DAG | Address for failure emails |
| `GCP_REGION` | DAG | Data Fusion instance region (default `us-west1`) |
| `DATAFUSION_INSTANCE` | DAG | Data Fusion instance name |
| `DATAFUSION_PIPELINE` | DAG | Data Fusion pipeline name |

## Project structure

```
dags/employee_secure_daily_pipeline.py   Airflow DAG (extract, then start Data Fusion)
dags/scripts/extract.py                  synthetic data generator, optional GCS upload
transforms/secure_transform.py           Python reference of the masking and hashing
tests/test_secure_transform.py           unit tests for the transform
employee_data.csv                        sample raw output (before protection)
employee_data_secure.csv                 sample protected output (after)
requirements.txt                         local deps (Faker, google-cloud-storage)
.github/workflows/tests.yml              CI: runs the unit tests on every push and PR
```

## Limitations

This is a reference pipeline on synthetic data, not a hardened production system.

- **Password hashing.** Without `PII_PEPPER` the hash is unsalted SHA-256, which can be reversed for weak passwords with precomputed tables. Setting `PII_PEPPER` switches to HMAC-SHA256. Real credential storage should use a salted, slow KDF such as bcrypt, scrypt or Argon2.
- **Raw data exposure.** The extract writes plaintext salary and password values to local disk and to the GCS landing bucket before masking. In production that bucket needs restricted IAM, encryption and lifecycle deletion.
- **Scope.** Only `salary` and `password` are protected. Names, email, phone and address pass through.
- **Fixed seed.** `extract.py` always seeds Faker and `random` with 42, so every daily run generates the same rows, and each upload overwrites the same GCS object.
- **Scale.** It has only been run at around 100 synthetic records. It has not been load tested.
- **Airflow version.** The DAG imports `airflow.operators.bash`, which matches Airflow 2.x (the version on Cloud Composer 2).

## License

MIT. See [LICENSE](LICENSE).

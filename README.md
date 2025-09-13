# ETL Data Lake: NYC Taxi

## Overview
End-to-end pipeline: Raw CSV → Landing (S3) → Cleaned/Partitioned (S3/Athena) → Warehouse (Redshift).
Business question: enable fast analytics on trips, fares, and demand patterns.

## Architecture
![Architecture](docs/architecture.png)

**Stages**
1) Ingest: pull monthly taxi CSVs → `s3://.../landing/`
2) Transform: clean types, drop bad rows, partition by `year/month`
3) Load: create/update warehouse tables (Redshift) and external tables (Athena)
4) Query: sample analytics queries

## Tech
Python • Pandas/PySpark • AWS S3 • AWS Glue • Athena • Redshift • Docker • Pytest

## Quickstart (Local)
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # fill values
make run-sample       # or: python src/ingest.py && python src/transform.py && python src/load.py

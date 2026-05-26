# Snowflake Data Warehouse — Caterpillar Inc.

Lead Snowflake Developer on the enterprise data platform team at Caterpillar Inc., architecting and building the core Snowflake data warehouse serving 15+ cross-functional analytics teams across the organization. 

Lead Snowflake Develope via Infosys

## Tech Stack

- Snowflake (Snowpipe · Tasks & Streams · Dynamic Tables · Time Travel · Zero-Copy Cloning · Secure Data Sharing · RBAC · External Stages)
- AWS S3 (source landing zone)
- Apache Airflow — Astronomer (orchestration)
- Python (automation and utility scripts)
- GitLab CI/CD

## Key Features

- Multi-layer warehouse design: Raw → Conformed → Curated
- Snowpipe auto-ingest from AWS S3 external stages 500 GB+ daily
- Snowflake Tasks and Streams for incremental data refresh patterns
- Dynamic Tables for automated downstream maintenance
- Row-level security, dynamic data masking, and RBAC governance
- Zero-Copy Cloning for safe dev/test environment management
- Virtual warehouse right sizing and auto suspend/resume policies
- Airflow DAGs for complex multi-step ELT orchestration

## Architecture

AWS S3 (External Stage)
↓
Snowpipe (auto-ingest)
↓
RAW layer (landed as-is)
↓
CONFORMED layer (cleaned, typed, standardized)
↓
CURATED layer (business-ready, analytics-facing)
↓
BI Tools / Self-serve Analytics (300+ users)


## Results

- 28% reduction in monthly Snowflake compute spend (~$45K annualized)
- Reduced pipeline failure rate from 12% to under 2%
- Same day self service analytics enabled for 300+ users across 15 teams
- Zero SOX compliance findings in internal data governance audit

## Author

Manasa Methuku — [Connect on LinkedIn](https://linkedin.com/in/manasamethuku)



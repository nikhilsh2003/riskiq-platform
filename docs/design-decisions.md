# Design Decisions – RiskIQ Platform

## Language Choices
- **Python**: Chosen for dashboard and orchestration due to its popularity, extensibility, and Airflow support.
- **R**: Kept for legacy model logging modules and statistical outputs.
- **SQL/PostgreSQL**: Used for robustness and compatibility with analytics tools.

## Pipeline Engine
- **Airflow** over Cron: For modularity, retries, scheduling, and integration with GCP Composer.

## Deployment Stack
- **GCP**: Cloud SQL for database, Cloud Composer for Airflow, Cloud Run/VM for dashboard.

## Database Design
- Tables optimized for AI model results, log granularity, and analyst annotations.

## Modular Dashboard
- Designed routes/services structure to support adding new diagnostic pages without breaking core app.

## Real-Time Logging
- R scripts push structured logs to the database using secure APIs and batch writes.

## Error Resilience
- Failures in the pipeline auto-retry with alerts. Logging scripts independently retry until network is up.

## Why Not...
- **Why not switch R to Python?** The current R-based logging module is deeply integrated with statistical packages not yet migrated.
- **Why not serverless?** GCP Cloud Run introduced latency spikes for real-time workflows; static VM preferred.
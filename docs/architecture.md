# RiskIQ Platform – System Architecture

## Overview
The RiskIQ Platform is a modular analytics system built for real-time diagnostics of AI models and flagging of investment anomalies.

## Components
1. **Python Dashboard**: Interface for analysts to view insights, trigger jobs, and monitor pipelines.
2. **R Logging System**: Scripts log AI model behavior and outputs in real-time.
3. **Airflow Pipelines**: Orchestrate data fetching, transformation, model execution, and R-based logging.
4. **PostgreSQL Database**: Central DB for logging, user interaction tracking, and pipeline results.
5. **GCP Deployment**: DAGs, database, and logging pipelines hosted in GCP using services like Cloud Composer, Cloud SQL.

## Architecture Diagram
(TODO: Add using draw.io or Excalidraw, upload to `docs/diagram.png` and embed)
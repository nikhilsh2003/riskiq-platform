# Pipeline Architecture – RiskIQ Platform

## DAG Steps
1. **Fetch data**: Pull data from internal and external sources.
2. **Run AI Models**: Predict outputs, confidence scores.
3. **Log Outputs**: Send to R scripts for real-time analysis and logging.
4. **Write to PostgreSQL**: Store results and logs.
5. **Notify dashboard**: Trigger update events.

## Failure Recovery
- Email & Slack alerts on DAG failure
- Auto-retries: up to 3 times with exponential backoff

## Scheduling
- Daily batch + ad-hoc manual triggers via dashboard

## GCP Integration
- Composer hosts DAGs
- Service Account with scoped permissions
- Logging via Cloud Logging and R log bridge
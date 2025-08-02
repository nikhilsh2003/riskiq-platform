# R-Based Real-Time Logging

## Purpose
Capture model internals and metrics in real-time for debugging and downstream validation.

## Components
- `logging_script.R`: Takes input via args/HTTP, writes structured logs to DB.

## Key Features
- Structured logs with model_id, timestamp, outcome, error_code
- Batch processing
- Uses `RPostgreSQL` to connect securely

## Sample Log
```r
log <- list(model="risk_ai_v2", status="SUCCESS", score=0.87)
dbWriteTable(con, "model_logs", as.data.frame(log), append=TRUE)
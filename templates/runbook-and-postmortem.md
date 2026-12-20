# Production Runbook & Postmortem Template — `<Service Name>`

## Part 1: Operations Runbook

### Service Overview
- **Repository:** `<repo-url>`
- **Primary Owner / On-Call:** `<name / channel>`
- **Dashboards & Logs:** `<monitoring-url>`
- **Dependencies:** PostgreSQL, External APIs, LLM Provider

### Health Checks & Key Metrics
- **Health endpoint:** `GET /healthz` (expects HTTP `200`)
- **SLOs:** Availability `99.5%`, API p95 `< 500ms`, Pipeline freshness `< 15m`
- **Key alerts:** Elevated 5xx rate, queue/pipeline lag, DB connection saturation, LLM eval/refusal spike.

### Common Failure Modes & Triage

| Symptom | Likely Cause | Immediate Check | Mitigation / Recovery |
|---|---|---|---|
| Elevated 5xx errors | Bad release or downstream outage | Check recent deploys + structured logs by `request_id` | Roll back last release or enable circuit breaker |
| High latency | Missing index, DB lock, or LLM timeout | Inspect slow query logs & trace spans | Kill runaway query, adjust timeout/cache |
| Stale data | Failed ingestion DAG or schema drift | Check Airflow/pipeline run logs & dead-letter table | Fix parser/schema, run targeted backfill |
| High AI hallucination/refusal | Retrieval degradation or prompt regression | Review recent eval scores & retrieved chunks | Pin previous prompt/index version |

### Rollback Procedure
1. Identify last known good release tag / container image digest.
2. Trigger rollback workflow (CI/CD or `terraform apply` / deployment revert).
3. Verify `/healthz`, error rates, and smoke tests return to baseline.
4. Notify customer stakeholders in the agreed status channel.

---

## Part 2: Incident Postmortem (RCA)

> **Incident ID:** INC-YYYY-MM-DD  
> **Severity:** SEV-1 | SEV-2 | SEV-3  
> **Duration:** `HH:MM UTC` – `HH:MM UTC`  
> **Author:** `<Your Name>`

### 1. Executive Summary
2–3 sentences describing what happened, customer impact, and how it was resolved.

### 2. Timeline (UTC)
- `HH:MM` — Triggering event or deploy occurred.
- `HH:MM` — Alert fired / customer reported issue.
- `HH:MM` — Triage started; root cause hypothesized.
- `HH:MM` — Mitigation / rollback applied; metrics recovered.

### 3. Root Cause & Contributing Factors
Explain the underlying technical and process causes (blameless).

### 4. Action Items

| Action | Type (Prevent / Detect / Mitigate) | Owner | Due Date | Status |
|---|---|---|---|---|
| Add regression test for failure mode | Prevent | | YYYY-MM-DD | Open |
| Add alert on leading indicator | Detect | | YYYY-MM-DD | Open |
| Automate one-click rollback | Mitigate | | YYYY-MM-DD | Open |

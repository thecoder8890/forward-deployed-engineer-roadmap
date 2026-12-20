# One-Page System Design Doc — `<System Name>`

> **Date:** YYYY-MM-DD  
> **Author:** `<Your Name>`  
> **Related Brief:** [Discovery Brief](./discovery-brief.md)

## 1. Context & Goals
Summarize the customer workflow, target scale (users, requests/sec, data volume), and SLO targets (availability, latency, freshness).

## 2. High-Level Architecture

```mermaid
flowchart LR
  U[End Users] --> UI[Web UI / React + TS]
  UI --> API[Backend API / FastAPI]
  API --> DB[(PostgreSQL)]
  API --> AI[LLM / RAG Service]
  ING[Data Pipeline / Airflow] --> DB
  API --> OBS[Logs, Metrics & Traces]
```

## 3. Key Components & Data Model
- **Ingestion / Data Pipeline:** Source systems, validation rules, idempotency, backfill strategy.
- **Core API & Auth:** Authentication/RBAC, tenant isolation, input validation, rate limiting.
- **Storage:** Relational schema, indexes, retention policy.
- **AI / Agent Layer (if applicable):** Retrieval strategy, prompt/tool boundaries, guardrails, offline/online evals.

## 4. Tradeoffs & Alternatives Considered (Well-Architected Lens)

| Pillar | Chosen Approach | Alternative Considered | Rationale |
|---|---|---|---|
| Security | Least-privilege IAM, encrypted secrets, audit logs | Shared service account | Required for enterprise compliance |
| Reliability | Idempotent jobs, retries with backoff, health checks | Fire-and-forget scripts | Prevents partial writes on transient failures |
| Performance | Indexed queries + read caching | Full-table scans | Keeps p95 latency under target |
| Cost | Managed serverless / right-sized containers | Always-on oversized cluster | Predictable spend at MVP scale |
| Operational Excellence | Terraform IaC + CI/CD + structured logs | Manual console setup | Reproducible customer environments |

## 5. Security & Threat Model (Top Risks)
1. **Unauthorized data access:** Mitigated via RBAC, tenant scoping, and least-privilege credentials.
2. **Injection / prompt injection:** Mitigated via parameterized queries, strict schema validation, and tool allowlists.
3. **Secret leakage:** Mitigated via managed secret store and CI secret scanning.

## 6. Phased Rollout & Rollback Plan
- **Phase 0 (Staging):** Deploy via IaC, run automated tests and load/eval suite.
- **Phase 1 (Pilot — 10% users):** Shadow mode or small pilot cohort; monitor error rate and latency.
- **Phase 2 (General Availability):** Full cutover with runbook handoff and stakeholder review.
- **Rollback Trigger & Procedure:** Revert deployment artifact and feature flag if p95 latency or 5xx rate breaches threshold for >5 minutes.

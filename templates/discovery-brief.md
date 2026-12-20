# Discovery Brief — `<Project / Customer Name>`

> **Date:** YYYY-MM-DD  
> **Owner:** `<Your Name>`  
> **Status:** Draft | In Review | Approved

## 1. Problem Statement
What business workflow is broken, slow, or error-prone today? Who feels the pain, and what happens if nothing changes?

## 2. Stakeholders & Users

| Role / Name | Team | Primary Goal | Decision Power | Engagement Cadence |
|---|---|---|---|---|
| Executive Sponsor | | | Approves scope & budget | Bi-weekly |
| Operations Lead | | | Defines workflow & acceptance | Weekly |
| End Users | | | Daily operators | Demo / UAT sessions |
| Security / IT | | | Approves access & deployment | Milestone gates |

## 3. Current Workflow & Pain Points
1. Step 1 (manual handoffs, data silos, latency, error rates)
2. Step 2
3. Step 3

## 4. Success Metrics (How Adoption Is Measured)

| Metric | Baseline | MVP Target | Measurement Method |
|---|---|---|---|
| Cycle time / resolution time | | | Application telemetry |
| Weekly active users / adoption | | | Usage logs |
| Error / escalation rate | | | Audit log / QA sample |
| AI answer groundedness (if applicable) | | | Offline & online eval suite |

## 5. MVP Scope & Explicit Non-Goals

### In Scope (Phase 1 — Weeks 1–4)
- [ ] Core workflow capability 1
- [ ] Core integration / data ingestion
- [ ] Basic auth, audit logging, and runbook

### Out of Scope (Non-Goals for Phase 1)
- Feature deferred to Phase 2
- Edge-case integration requiring separate security sign-off

## 6. Constraints, Dependencies & Risk Register

| Risk / Constraint | Impact (H/M/L) | Mitigation | Owner |
|---|---|---|---|
| Data access / PII compliance | High | Use anonymized staging dataset first; apply RBAC | |
| Legacy API rate limits | Medium | Add caching, retries, and backoff | |
| Low user adoption after launch | High | Run weekly shadow sessions & training playbook | |

## 7. Open Questions
- [ ] Question 1 (Owner, due date)
- [ ] Question 2 (Owner, due date)

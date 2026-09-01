# Implementation Skeleton

This skeleton is a starting structure for a customer-facing capstone that can move from MVP to production.

## Directory layout

```text
implementation-skeleton/
  backend/
    README.md
    api-contract-template.md
    test-plan-template.md
  frontend/
    README.md
    workflow-screen-template.md
  infra/
    README.md
    environment-matrix-template.md
    deployment-plan-template.md
  runbooks/
    smoke-test-template.md
    incident-triage-template.md
  docs/
    decision-log-template.md
```

## Suggested build order
1. Lock discovery artifacts and API contracts.
2. Implement happy-path backend and one end-to-end UI flow.
3. Add auth, input validation, and observability.
4. Add deployment automation and smoke tests.
5. Run incident drill and produce post-incident review.

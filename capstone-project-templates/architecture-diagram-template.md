# Architecture Diagram Template

Use this baseline to communicate system boundaries, trust zones, and production dependencies.

```mermaid
flowchart LR
  U[Operations User] --> FE[Frontend App]
  FE --> API[Backend API Service]
  API --> AUTH[Identity Provider / SSO]
  API --> DB[(Primary Application DB)]
  API --> CACHE[(Cache)]
  API --> BUS[Event Queue]
  BUS --> WORKER[Async Worker]
  WORKER --> LEGACY[(Legacy Source DB)]
  WORKER --> EXT[External Partner API]
  API --> OBS[Logging + Metrics + Tracing]
  API --> SEC[Secrets Manager]

  subgraph Customer_Network[Customer Restricted Network]
    FE
    API
    DB
    CACHE
    BUS
    WORKER
    OBS
  end

  subgraph Controlled_External[Controlled External Dependencies]
    AUTH
    LEGACY
    EXT
    SEC
  end
```

## Diagram annotation checklist
- Label trust boundaries and network zones.
- Mark every data store with ownership and backup policy.
- Show where credentials are retrieved and rotated.
- Show failure domains and rollback points.
- Attach SLOs for user-facing and async paths.

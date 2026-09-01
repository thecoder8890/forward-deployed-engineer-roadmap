# Zero-to-One Production Deployment Checklist

## Security hardening
- [ ] Threat model reviewed for auth, data flow, and external integrations.
- [ ] Least-privilege access enforced for service and operator roles.
- [ ] Secrets removed from code and injected via approved secret manager.
- [ ] Dependency and container vulnerability checks reviewed.
- [ ] Audit logging enabled for sensitive operations.

## Environment variable management
- [ ] Environment variable contract documented per environment.
- [ ] Required variables validated at service startup.
- [ ] No production secrets in `.env` files or source control.
- [ ] Rotation owner and cadence defined for high-risk credentials.
- [ ] Break-glass access path documented and restricted.

## Smoke testing protocol
- [ ] Post-deploy smoke tests executed on critical user workflows.
- [ ] Health checks and dependency checks return expected status.
- [ ] Synthetic transaction confirms data write and read path.
- [ ] Alerting path tested for one simulated failure.
- [ ] Rollback path tested or rehearsed before broad rollout.

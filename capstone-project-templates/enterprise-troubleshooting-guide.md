# Troubleshooting in Messy Enterprise Environments

## Legacy databases
1. Confirm source-of-truth tables with a business and DB owner jointly.
2. Build a schema map: keys, data types, nullable fields, and known anomalies.
3. Start with read-only extraction and reconciliation checks before writes.
4. Create compatibility wrappers for legacy date/time and enum formats.
5. Track data quality exceptions and route unresolved cases to manual queue.

## Missing documentation
1. Reconstruct workflows from logs, tickets, and shadow sessions.
2. Convert assumptions into a decision log with confidence levels.
3. Validate reconstructed behavior with end users in short review loops.
4. Capture runbooks while fixing incidents to avoid repeat ambiguity.
5. Publish a living “known unknowns” list with owners.

## Restricted network access
1. Enumerate approved ingress/egress paths and proxy requirements.
2. Verify DNS, certificate, and firewall dependencies early in staging.
3. Package offline diagnostics for environments without internet access.
4. Add retries/timeouts tuned for high-latency internal hops.
5. Keep an access escalation playbook with required approvers and SLA.

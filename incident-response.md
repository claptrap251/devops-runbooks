# Incident Response Runbook

## Severity Levels

| Level | Description | Response Time | Example |
|-------|------------|---------------|---------|
| **P1** | Complete outage | 5 minutes | All users affected, no workaround |
| **P2** | Major degradation | 15 minutes | Core feature broken for many users |
| **P3** | Minor issue | 1 hour | Non-critical feature degraded |
| **P4** | Low impact | Next business day | Cosmetic issue, edge case |

## Incident Flow

### 1. Detection & Alert
- PagerDuty fires alert to on-call engineer
- Engineer acknowledges within response time SLA
- If not acknowledged, escalates to secondary on-call

### 2. Triage
- Check monitoring dashboards: Grafana → "Service Overview"
- Identify affected services and scope of impact
- Assign severity level
- For P1/P2: Open incident channel in Slack (`#incident-YYYY-MM-DD`)

### 3. Mitigation
- **Goal**: Restore service, not find root cause
- Common mitigations:
  - Rollback last deployment
  - Scale up resources
  - Toggle feature flag off
  - Failover to secondary region
  - Restart affected pods

### 4. Communication
- P1: Status page update within 10 minutes
- P2: Status page update within 30 minutes
- Internal updates every 15 minutes in incident channel
- Customer-facing updates hourly for ongoing incidents

### 5. Resolution & Post-Mortem
- Mark incident resolved when service restored
- Schedule post-mortem within 48 hours (P1/P2)
- Post-mortem doc: Timeline, root cause, action items
- No blame — focus on systemic improvements

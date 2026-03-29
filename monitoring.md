# Monitoring & Alerting

## Stack

- **Metrics**: Prometheus + Grafana
- **Logs**: Fluent Bit → OpenSearch → Kibana
- **Traces**: OpenTelemetry → Jaeger
- **Alerts**: Prometheus Alertmanager → PagerDuty
- **Uptime**: Pingdom (external), Blackbox Exporter (internal)

## Key Dashboards

| Dashboard | URL | Purpose |
|-----------|-----|---------|
| Service Overview | `/d/svc-overview` | Health of all services |
| API Latency | `/d/api-latency` | P50/P95/P99 response times |
| Database | `/d/db-metrics` | Connections, query times, replication |
| Kubernetes | `/d/k8s-cluster` | Node/pod resource usage |
| Business Metrics | `/d/business` | Signups, orders, revenue |

## Alert Rules

### Critical (P1 — Pages immediately)

| Alert | Condition | Runbook |
|-------|-----------|---------|
| `ServiceDown` | No successful health check for 2 minutes | Restart pods, check logs |
| `HighErrorRate` | 5xx rate > 5% for 5 minutes | Check logs, recent deploys |
| `DatabaseDown` | Primary unreachable for 1 minute | Failover procedure |
| `DiskFull` | Disk usage > 90% | Expand volume, clean up |

### Warning (P2 — Notifies Slack)

| Alert | Condition | Action |
|-------|-----------|--------|
| `HighLatency` | P95 > 2s for 10 minutes | Check slow queries, scale up |
| `HighMemory` | Pod memory > 80% for 15 minutes | Check for memory leaks |
| `ReplicationLag` | Lag > 30s for 5 minutes | Check replica health |
| `CertExpiring` | TLS cert expires within 14 days | Renew via cert-manager |

## On-Call Rotation

- Primary: Rotates weekly (Monday to Monday)
- Secondary: Previous week's primary
- Escalation: Primary → Secondary → Engineering Manager
- Handoff: Monday 10 AM, documented in #oncall Slack channel

## Adding New Alerts

1. Define alert rule in `prometheus/alerts/` directory
2. Set appropriate severity label (`critical`, `warning`, `info`)
3. Add runbook link to alert annotations
4. Test with `promtool check rules`
5. Deploy via ArgoCD

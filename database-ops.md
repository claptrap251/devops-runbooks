# Database Operations Runbook

## Infrastructure

- **Primary**: PostgreSQL 15 on AWS RDS (Multi-AZ)
- **Read Replicas**: 2x in production, 1x in staging
- **Backups**: Automated snapshots every 6 hours, 35-day retention
- **Connection Pooling**: PgBouncer on each application server

## Common Operations

### Check Connection Count
```sql
SELECT count(*) FROM pg_stat_activity;
SELECT datname, count(*) FROM pg_stat_activity GROUP BY datname;
```

### Kill Long-Running Queries
```sql
-- Find queries running longer than 5 minutes
SELECT pid, now() - pg_stat_activity.query_start AS duration, query
FROM pg_stat_activity
WHERE state != 'idle' AND now() - pg_stat_activity.query_start > interval '5 minutes';

-- Cancel a query (graceful)
SELECT pg_cancel_backend(<pid>);

-- Terminate a connection (force)
SELECT pg_terminate_backend(<pid>);
```

### Check Replication Lag
```sql
SELECT client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn,
  (sent_lsn - replay_lsn) AS replication_lag
FROM pg_stat_replication;
```

## Failover Procedure

1. Verify primary is truly down (not just a network blip)
2. Promote read replica: `aws rds promote-read-replica --db-instance-identifier prod-replica-1`
3. Update connection string in SSM Parameter Store
4. Restart application pods: `kubectl rollout restart deployment/api -n production`
5. Verify connections and data integrity
6. Update monitoring to point to new primary

## Backup & Restore

### Manual Snapshot
```bash
aws rds create-db-snapshot \
  --db-instance-identifier prod-primary \
  --db-snapshot-identifier manual-$(date +%Y%m%d-%H%M)
```

### Point-in-Time Restore
```bash
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier prod-primary \
  --target-db-instance-identifier prod-restore-$(date +%Y%m%d) \
  --restore-time "2026-03-29T12:00:00Z"
```

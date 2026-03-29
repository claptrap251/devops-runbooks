# Kubernetes Troubleshooting

## Cluster Info

- **Provider**: AWS EKS 1.29
- **Namespaces**: `production`, `staging`, `monitoring`, `ingress`
- **Node Groups**: `general` (m5.xlarge), `compute` (c5.2xlarge)

## Common Issues

### Pods Not Starting

```bash
# Check pod status
kubectl get pods -n production -o wide

# Describe pod for events
kubectl describe pod <pod-name> -n production

# Check container logs
kubectl logs <pod-name> -n production --previous
```

**Common causes:**
- `ImagePullBackOff` — Wrong image tag or registry auth issue
- `CrashLoopBackOff` — App crashing on startup (check logs)
- `Pending` — Insufficient resources (check node capacity)
- `OOMKilled` — Memory limit exceeded (increase `resources.limits.memory`)

### High CPU / Memory

```bash
# Top pods by resource usage
kubectl top pods -n production --sort-by=cpu
kubectl top pods -n production --sort-by=memory

# Check resource requests vs limits
kubectl get pods -n production -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].resources}{"\n"}{end}'
```

### Scaling

```bash
# Manual scale
kubectl scale deployment/api --replicas=10 -n production

# Check HPA status
kubectl get hpa -n production

# Describe HPA for scaling decisions
kubectl describe hpa api -n production
```

### Rolling Restart (No Downtime)

```bash
kubectl rollout restart deployment/api -n production
kubectl rollout status deployment/api -n production
```

### Rollback Deployment

```bash
# Check rollout history
kubectl rollout history deployment/api -n production

# Rollback to previous version
kubectl rollout undo deployment/api -n production

# Rollback to specific revision
kubectl rollout undo deployment/api -n production --to-revision=5
```

## Ingress & Networking

```bash
# Check ingress rules
kubectl get ingress -n production

# Check service endpoints
kubectl get endpoints -n production

# DNS resolution test from inside cluster
kubectl run debug --rm -it --image=busybox -- nslookup api.production.svc.cluster.local
```

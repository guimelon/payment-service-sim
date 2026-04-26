# Runbook — payment-api Latency Degradation

**Symptom**: p99 latency > 800ms, alert `payment_api_latency_high`

## Step 1 — Identify the bottleneck (< 5 min)

Check the slowest span in traces:

```bash
# Tempo query: slow spans for payment-api last 15min
{resource.service.name="payment-api"} | duration > 500ms
```

**Decision tree:**

| Slow span | Go to |
|-----------|-------|
| `redis.GET` or `redis.SET` | Step 2 — Redis |
| `stripe.charge.create` | Step 3 — Stripe |
| `postgres.*` | Step 4 — DB |
| `fraud_detection.score` | Step 5 — Fraud |
| `http.handler` globally | Step 6 — CPU/Memory |

## Step 2 — Redis latency

```bash
# Check Redis CPU and connections in CloudWatch
aws cloudwatch get-metric-statistics \
  --namespace AWS/ElastiCache \
  --metric-name CurrConnections \
  --dimensions Name=CacheClusterId,Value=payments-redis-001 \
  --start-time $(date -u -v-30M +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 60 --statistics Maximum
```

- CurrConnections > 900: connection pool leak → restart payment-api tasks
- Redis CPU > 80%: scale up or reduce TTL aggressively
- Failover in progress: wait 60s, alert Elasticache team

## Step 3 — Stripe API

Check Stripe status page: https://status.stripe.com

```bash
# Check Stripe error rate in Loki
{service="payment-api"} |= "stripe" | json | status_code >= 500
```

- If Stripe degraded: enable fallback (set `STRIPE_TIMEOUT_FALLBACK=decline`, redeploy)
- If our retry logic is too aggressive: reduce `STRIPE_MAX_RETRIES` to 1

## Step 4 — PostgreSQL

```bash
# Check active connections
psql $PAYMENTS_DB_URL -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"

# Check slow queries
psql $PAYMENTS_DB_URL -c "SELECT query, mean_exec_time, calls FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;"
```

- Connections > 180: pool exhaustion imminent → scale down tasks or increase `max_connections`
- Slow query identified: check for missing index (see `db/migrations/`)
- Replication lag > 30s: switch reporting traffic back to primary

## Step 5 — Fraud Detection Service

```bash
# Check fraud-detection health
curl http://fraud-detection.internal/health

# Check timeout rate in Loki
{service="payment-api"} |= "fraud_detection" |= "timeout"
```

- If fraud service is down: payment-api fails-open (allows payments) by design
- If latency > 150ms consistently: page fraud-detection team

## Step 6 — CPU / Memory (task-level)

```bash
# ECS task CPU utilization
aws cloudwatch get-metric-statistics \
  --namespace AWS/ECS \
  --metric-name CPUUtilization \
  --dimensions Name=ServiceName,Value=payment-api Name=ClusterName,Value=payments-prod
```

- CPU > 85%: trigger manual scale-out: `aws ecs update-service --desired-count 8`
- Memory > 90%: likely memory leak → rolling restart, page dev team

## Rollback

If latency started after a recent deployment:

```bash
# Via ArgoCD
argocd app rollback payment-api-prod

# Or via git
git revert HEAD && git push origin main
```

## Escalation

- 0–15 min: on-call engineer handles
- 15–30 min: escalate to payments-lead + DB team if Step 4
- 30+ min: P1 bridge, engineering manager + Stripe TAM if Step 3

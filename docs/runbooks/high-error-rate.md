# Runbook — payment-api High Error Rate (5xx)

**Symptom**: 5xx error rate > 2%, alert `payment_api_error_rate_high`

## Immediate triage (< 3 min)

```bash
# 1. Check error breakdown in Loki
{service="payment-api", level="error"} | json | line_format "{{.error}} {{.path}}"

# 2. Check which endpoints are failing
{service="payment-api"} | json | status_code >= 500
  | stats count() by path, status_code
```

## Common causes and fixes

### A) Recent deployment regression

Check if error rate spiked after a deployment:

```bash
# ArgoCD last sync time
argocd app get payment-api-prod | grep 'Last Sync'

# Recent PRs merged
gh pr list --repo org/payment-service --state merged --limit 5
```

**Fix**: Roll back via ArgoCD or `git revert`

### B) Database errors (connection timeout, deadlock)

```bash
# Check DB errors in Loki
{service="payment-api"} |= "pq:" | json

# Most common: "pq: too many connections" or "pq: deadlock detected"
```

- Too many connections: reduce ECS desired count to 3, then scale back up slowly
- Deadlock: identify transaction, fix in code (non-trivial, escalate)

### C) Stripe API errors

```bash
{service="payment-api"} |= "stripe" | json | error_code != ""
  | stats count() by error_code
```

- `card_error`: normal, not our bug
- `api_error` > 5/min: Stripe issue, check status.stripe.com
- `authentication_error`: API key rotation issue → check secrets rotation job

### D) Redis serialization errors

```bash
{service="payment-api"} |= "redis" |= "WRONGTYPE"
```

Schema mismatch after deployment. Fix: flush affected keys or roll back.

```bash
redis-cli -u $REDIS_URL DEL payment:idempotency:*
```

### E) OOM / panic

```bash
{service="payment-api"} |= "panic" OR |= "runtime error"
```

Restart all tasks immediately:
```bash
aws ecs update-service --cluster payments-prod --service payment-api \
  --force-new-deployment
```

## Error budget

| Period | Budget (1% of requests) | Current burn rate |
|--------|------------------------|-------------------|
| 1h | 36 errors/h (at 3600 req/h) | Check CloudWatch |
| 24h | 864 errors/day | |
| 30 days | 25,920 errors/month | |

If burn rate > 5x: declare incident, stop all non-critical deployments.

## Escalation

- Error rate 2–5%: on-call handles, no escalation
- Error rate 5–15%: escalate to payments-lead, freeze deployments
- Error rate > 15%: P0, engineering-wide bridge, CEO notification SLA = 30min

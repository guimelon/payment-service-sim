# Runbook — Payments On-Call Guide

## First 5 minutes of any incident

1. **Acknowledge** the PagerDuty alert (stops escalation)
2. **Join** #payments-incidents Slack channel
3. **Check** the dashboard: https://grafana.internal/d/payments-overview
4. **Declare severity** (see table below)

| Severity | Criteria | Response time |
|----------|----------|--------------|
| P0 | > 15% error rate OR complete outage | Immediate, all hands |
| P1 | 5–15% error rate OR latency > 2s for > 10min | < 15 min |
| P2 | 2–5% error rate OR latency 800ms–2s | < 30 min |
| P3 | Degraded non-critical path, no SLO breach | Business hours |

## Escalation contacts

| Role | Name | Contact |
|------|------|---------|
| Payments lead | — | @payments-lead on Slack |
| DB on-call | — | PagerDuty: `database-oncall` |
| Platform on-call | — | PagerDuty: `platform-oncall` |
| Stripe TAM | — | Stripe support portal |

## Key dashboards

- **Overview**: https://grafana.internal/d/payments-overview
- **Latency breakdown**: https://grafana.internal/d/payments-latency
- **Error analysis**: https://grafana.internal/d/payments-errors
- **Database**: https://grafana.internal/d/payments-db
- **Redis**: https://grafana.internal/d/payments-redis

## Common quick commands

```bash
# Check current deployment
argocd app get payment-api-prod

# Scale up quickly
aws ecs update-service --cluster payments-prod --service payment-api --desired-count 8

# Force restart (rolling)
aws ecs update-service --cluster payments-prod --service payment-api --force-new-deployment

# Check Redis health
redis-cli -u $REDIS_URL PING

# Database connections
psql $PAYMENTS_DB_URL -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

## Post-incident

Within 24h of resolution:
1. Write PIR in Confluence: https://confluence.internal/payments/pir
2. Create Jira ticket for follow-up actions
3. Update this runbook if needed
4. Add test case to prevent regression

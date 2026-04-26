# Payment API — Architecture

## Overview

The `payment-api` service handles all payment processing for the platform. It is a Go HTTP service deployed on ECS Fargate behind an ALB.

## Stack

| Component | Technology | Notes |
|-----------|-----------|-------|
| Runtime | Go 1.22 | Stateless HTTP service |
| Cache | Redis 7 (Elasticache) | Session + idempotency keys, TTL 15min |
| Database | PostgreSQL 15 (RDS) | Primary payment records, read replica for reporting |
| Queue | SQS | Async webhook delivery to merchants |
| External | Stripe API | Payment authorization & capture |
| External | Fraud Detection | Internal service, gRPC |

## Request Flow

```
Client → ALB → payment-api → Redis (idempotency check)
                           → PostgreSQL (write intent)
                           → Stripe API (authorize)
                           → Fraud Detection (score)
                           → PostgreSQL (commit)
                           → SQS (webhook)
```

## SLOs

| Signal | Target | Alert threshold |
|--------|--------|----------------|
| p99 latency | < 500ms | > 800ms for 5min |
| Error rate (5xx) | < 1% | > 2% for 2min |
| Availability | > 99.9% | < 99.5% over 1h |

## Scaling

- ECS Fargate, min 2 / max 10 tasks
- CPU-based autoscaling at 70%
- Redis: `cache.r7g.large` (2 shards, 1 replica each)
- RDS: `db.r7g.2xlarge` Multi-AZ

## Deployments

- CI/CD: GitHub Actions → ArgoCD
- Deploy frequency: up to 10x/day on main
- Rollback: ArgoCD one-click, or `git revert` + push
- Blue/green via ALB target group weights

## Known Failure Modes

1. **Redis unavailability** — idempotency checks fail, requests fall through to Stripe (duplicate charge risk). Circuit breaker opens after 5 consecutive failures.
2. **Stripe API latency** — cascades to p99 latency. Retry budget: 3 attempts with exponential backoff, max 2s.
3. **PostgreSQL connection exhaustion** — pool size 20 per task, max_connections=200 on RDS. At 10 tasks fully loaded, pool exhaustion is possible.
4. **Fraud detection timeout** — 200ms hard timeout, defaults to `allow` on timeout (fail-open).

## Contacts

- Team: payments-team
- Slack: #payments-incidents
- On-call: PagerDuty escalation policy `payments-oncall`
- Manager: payments-lead@company.com

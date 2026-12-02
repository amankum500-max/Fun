# Non-Functional Requirements

## Performance
- API p95 latency: < 200ms
- Feed generation: < 300ms
- Video start time: < 1s
- App cold start: < 2s

## Scale (V1 target)
- 1M DAU
- 10K peak RPS
- 100TB media storage
- 500K uploads/day

## Availability
- 99.9% uptime (43 min downtime/month max)

## Security
- JWT + refresh tokens
- HTTPS everywhere
- Rate limiting
- OWASP Top 10 compliance
- Data at rest encrypted (AES-256)

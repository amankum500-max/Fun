# Tech Stack (Final)

| Layer | Choice | Reason |
|-------|--------|--------|
| Mobile | React Native (Expo) | 1 codebase, OTA updates |
| Web | Next.js 14 | SEO + SSR |
| Backend | Node.js (NestJS) | Team speed, TS types |
| ML Service | Python (FastAPI) | ML libraries |
| DB (primary) | PostgreSQL | Reliability, relations |
| DB (feed) | Cassandra | High-write timeline |
| Cache | Redis | Feed + counters |
| Queue | Kafka | Event streaming |
| Search | OpenSearch | Full-text search |
| Storage | AWS S3 | Media blobs |
| CDN | CloudFront + CDN77 | Multi-CDN fallback |
| Deploy | Kubernetes (EKS) | Auto-scaling |
| CI/CD | GitHub Actions | Free, familiar |
| Monitoring | Prometheus + Grafana | Standard |
| Error tracking | Sentry | Realtime crashes |
| Push | FCM + APNs | Native support |

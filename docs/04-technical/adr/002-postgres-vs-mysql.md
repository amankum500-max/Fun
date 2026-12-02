# ADR 002: PostgreSQL as Primary Relational Database

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** Backend Lead, Data Architect

## Context
Humein users, posts metadata, follow graphs, moderation reports, aur future creator payouts ke liye ACID-compliant primary database chahiye. Schema mein relational data ke saath flexible metadata (hashtags, device info, experiment flags) bhi store karna hoga.

## Decision
Hum **PostgreSQL (v16+)** ko primary OLTP database ke roop mein chunte hain, aur high-frequency counters/feeds ke liye Redis ka use karenge.

### Rationale
- **JSONB Support:** Dynamic post metadata, localization tags, aur audit payloads ko indexable JSONB columns mein bina frequent schema migrations ke store kiya ja sakta hai.
- **Advanced Indexing:** Partial indexes, GIN indexes (tags/search), aur composite indexes complex feed/moderation queries ko fast banate hain.
- **Data Integrity:** Strict foreign keys, check constraints, aur advisory locks concurrent updates mein data corruption rokte hain.
- **Ecosystem:** Partitioning (time-series events/logs ke liye) aur managed cloud support (RDS / Cloud SQL / Supabase) mature hai.

## Consequences
- **Positive:** Strong consistency, rich query capabilities, aur future analytics/vector extensions (`pgvector`) ke liye ready foundation.
- **Negative:** High write concurrency par connection pooling (PgBouncer) aur vacuum tuning mandatory hai.
- **Mitigation:** Read replicas aur PgBouncer connection pooling V1 launch se pehle configure ki jayegi.

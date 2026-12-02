# ADR 004: Apache Kafka for Asynchronous Event Streaming

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** System Architect, Data Engineering Lead

## Context
Har user session mein hazaron high-volume events generate hote hain: video watch duration, scroll impressions, likes, shares, aur upload triggers. Agar ye sab synchronous API calls mein process honge, toh user-facing latency badhegi aur database overload ho jayega.

## Decision
Hum **Apache Kafka** (managed Kafka service) ko central event backbone ke roop mein adopt karte hain.

### Key Event Topics
- `media.uploaded` — Transcoding pipeline aur AI moderation trigger karne ke liye.
- `user.engagement` — Likes, comments, shares, aur follow counters ko async update karne ke liye.
- `feed.impressions` — Watch-time aur skip signals ko recommendation engine aur analytics warehouse mein bhejne ke liye.
- `notifications.dispatch` — Push aur in-app notifications queue karne ke liye.

## Consequences
- **Positive:** API response times fast rehte hain; multiple consumers (analytics, ML ranking, moderation) ek hi event stream ko independently padh sakte hain; replay capability milti hai.
- **Negative:** Operational complexity, schema evolution management, aur duplicate event handling (idempotency) ki zaroorat padti hai.
- **Mitigation:** Event schema registry, unique `event_id` deduplication, aur dead-letter queues (DLQ) implement ki jayengi.

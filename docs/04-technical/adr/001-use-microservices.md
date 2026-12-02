# ADR 001: Modular Monolith to Microservices Architecture

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** Engineering Lead, System Architect

## Context
Social-app-platform mein alag-alag traffic patterns wale workloads hain: high-read vertical video feeds, CPU-heavy video transcoding, real-time notifications, aur transactional user/auth operations. Early MVP mein fast iteration chahiye, lekin V1 scale par independent scaling aur fault isolation zaroori hoga.

## Decision
Hum **Domain-Driven Modular Monolith (Phase 1 MVP)** se shuru karenge jisme strict module boundaries hongi, aur **Core Microservices (Phase 2/V1)** mein split karenge:
1. **Auth & User Service:** Login, OTP, profile, aur privacy settings.
2. **Media & Upload Service:** Pre-signed URLs, video transcoding jobs, aur thumbnail generation.
3. **Feed & Ranking Service:** Home/Discover feed generation aur Redis caching.
4. **Engagement & Graph Service:** Likes, comments, shares, follows, aur counters.
5. **Moderation & Notification Service:** Async AI safety checks aur push/in-app alerts.

## Consequences
- **Positive:** Video processing ya feed spike hone par auth aur core APIs down nahi hongi; alag teams independently deploy kar sakti hain.
- **Negative:** Distributed tracing, network latency, aur eventual consistency ko handle karne ke liye observability aur DevOps overhead badhega.
- **Mitigation:** Pehle din se clear API contracts, correlation IDs, aur centralized logging enforce kiya jayega.

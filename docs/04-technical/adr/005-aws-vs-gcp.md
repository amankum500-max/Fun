# ADR 005: AWS as Primary Cloud Infrastructure Provider

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** CTO, DevOps Lead

## Context
Platform ko India-first low-latency edge delivery (Mumbai/Hyderabad regions), scalable object storage, media transcoding pipelines, managed databases, aur startup cloud credits support ki zaroorat hai.

## Decision
Hum **Amazon Web Services (AWS)** ko primary cloud provider (`ap-south-1` Mumbai primary region) ke roop mein select karte hain.

### Rationale
- **Media & CDN Maturity:** S3 + CloudFront + AWS Elemental MediaConvert short-video storage, adaptive bitrate (HLS/DASH) transcoding, aur edge caching ke liye battle-tested stack deta hai.
- **Regional Latency:** `ap-south-1` (Mumbai) aur `ap-south-2` (Hyderabad) ke saath pan-India edge locations tier-2 aur tier-3 cities mein kam buffering ensure karte hain.
- **Managed Services:** EKS/ECS, RDS PostgreSQL, ElastiCache Redis, aur MSK (Kafka) ek hi ecosystem aur IAM security model mein tightly integrated hain.
- **Cost Controls:** S3 Intelligent-Tiering aur Spot Instances video transcoding costs ko kaafi kam rakhte hain.

## Consequences
- **Positive:** High reliability, strong compliance support (India DPDP Act data residency), aur rich media-processing ecosystem.
- **Negative:** Data egress aur CloudFront bandwidth costs scale ke saath tezi se badh sakte hain; vendor lock-in ka risk rehta hai.
- **Mitigation:** Terraform (IaC) aur Kubernetes containers use karke compute portable rakhenge, aur multi-CDN fallback ka option open rakhenge.

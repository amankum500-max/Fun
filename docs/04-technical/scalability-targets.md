# Scalability Targets (MVP to V1)

Is document mein launch stages ke hisaab se traffic, storage, aur throughput targets set kiye gaye hain.

## Capacity Benchmarks

| Stage | Target Users | Peak RPS / Throughput | Key Focus |
| --- | --- | --- | --- |
| **MVP / Beta** | Up to 100K users | ~2,000 RPS peak | Core stability, basic transcode |
| **V1 Launch** | 1M registered users | ~10,000 RPS peak | Feed caching, CDN offload |
| **V1 Growth** | 5M+ users | ~30,000+ RPS peak | Sharding/partitioning, multi-worker |

## Architectural Scaling Rules
- **Stateless Compute:** API aur worker nodes horizontally scale kar sakein bina local disk session state par depend kiye.
- **Read Heavy Offload:** Feed reads aur media chunks Redis cache aur CDN edge nodes se serve hon, primary database ke instead.
- **Database Growth:** High-volume event tables, audit logs, aur engagement partitions time-based ya hash-based partitioning ke liye ready rahein.
- **Media Storage & Bandwidth:** Raw uploads aur transcoded HLS segments object storage + CDN mein grow karein, lifecycle rules ke saath.

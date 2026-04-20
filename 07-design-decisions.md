← [Index](README.md)

## 7. Design Decisions & Trade-offs

| # | Problem | Decision | Why |
|---|---|---|---|
| 1 | Hot path had 4 gRPC service calls (Budget, FreqCap, ML, UserProfile) | Removed Budget, FreqCap, ML from hot path | Each gRPC hop costs ~2ms. We only have 20ms total. |
| 2 | Budget: per-bid Redis call at 600K/sec | Local in-memory allowance, flushed to Redis every 100ms in background | Zero network per bid. Redis sees 4K calls/sec instead of 600K. |
| 3 | FreqCap + ML features: separate service calls | Single Redis pipeline (1 round trip, **2 commands**: INCR + `HGETALL` on `feat:{user}`) | Same data store — no reason for a middle service. |
| 4 | ML math: separate service call | Inline dot product inside Bidding Engine (~200ns) | 8 multiplications + sigmoid. A gRPC call alone costs 1–2ms. |
| 5 | Pod throughput: original estimate was 100K req/sec | Revised to 50K req/sec per pod, 400 pods total | Accounts for GC, memory pressure, serialization under real load. |
| 6 | Bid context storage: originally Redis | Moved to DynamoDB (8-day TTL) | Redis memory is expensive at 8-day scale. DynamoDB is cheaper, durable, and has native TTL. |
| 7 | Kafka carries 20M events/sec? | Kafka only carries attribution events (~62K/sec) | 20M are bid requests. Only ~1% become winning bids that generate events. |
| 8 | UserProfile slow or down | Local LRU cache (5min TTL) + fallback to geo+device only | 80% cache hit rate. Miss = gRPC. Failure = degrade gracefully, never block. |

---

### Latency budget per stage

| Stage | Time | Notes |
|---|---|---|
| Gateway validation | 2ms | Sequential |
| Pre-filter (memory) | 3ms | Sequential, zero network |
| UserProfile gRPC + Redis pipeline | 8ms | **Parallel** — wall time = max of the two, not sum |
| ML inline math | 1ms | Sequential |
| **Total serial path** | **14ms** | 6ms buffer before 20ms hard deadline |

If UserProfile exceeds 6ms, a second call fires to a different pod in parallel — whichever responds first wins. Exchange timeout is 80–100ms, giving us 60–86ms of headroom after our 20ms internal budget.

---

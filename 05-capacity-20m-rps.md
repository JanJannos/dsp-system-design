← [Index](README.md)

## 5. Capacity at 20M RPS

**AWS cost / efficiency (PDF):** see [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) for ballpark monthly run-rate.

**Redis rollup** (all clusters, callers, nodes): [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md).

### Traffic Math

```
20M bid requests/sec inbound
  × 1–3% pass pre-filter = 200K–600K actual bids/sec

Internal ops per eligible bid (hot path):
  1 Aerospike read     (UserProfile)
  0 Redis budget ops   (local allowance — no Redis per bid)
  1 Redis INCR         (FreqCap, in pipeline)
  1 Redis HGETALL      (ML features — one Hash `feat:{user_id}`, same pipeline)
  1 logistic regression (pure CPU, ~200ns)

Total backend ops at 3% pass rate:
  Aerospike:         600K reads/sec
  Redis Budget:      ~4K DECRBY+GET/sec (400 pods × ~10/s to Redis — background every 100ms, not per bid)
  Redis FreqCap+ML:  1200K ops/sec (600K bids × 2 commands: INCR + HGETALL)
```

### Redis — cmds/s (from 20M inbound)

**“Cluster” here = one separate ElastiCache Redis deployment** (own endpoint, own keys). This design runs **two** of them: **Budget Redis** and **FreqCap + ML Redis** — not two queues inside one box.

**Global total** = every bidding pod in every region added up, at the **20M inbound bid/s** scale this section uses.

```
FreqCap+ML Redis (global total):
20M × 0.03 = 600K                 ← inbound × pre-filter pass (~3%) → eligible bids/s
600K × 2 = 1200K/s                ← 2 Redis cmds per eligible bid (INCR + HGETALL — Traffic Math)

FreqCap+ML Redis (each of 400 bidding pods):
(20M ÷ 400) × 0.03 × 2 = 3K/s     ← inbound/pod × pass × 2 cmds

Budget Redis (global total):
400 × 10 = 4K/s                   ← 400 bidding pods, each hits Budget Redis ~10×/s (background sync every 100ms, not per bid)
```

**Final — Redis command rate** (these are **Redis protocol commands/s**, not HTTP):

- **FreqCap + ML Redis (global total):** **1,200,000/s**
- **Budget Redis (global total):** **~4,000/s**
- **Each bidding pod → FreqCap + ML Redis only:** **3,000/s**

### Redis — shards (ElastiCache cluster mode)

Two **separate** Redis deployments (different keyspaces):

- **Budget Redis:** **6** shard primaries.
- **FreqCap + ML Redis:** **20** shard primaries.

SKUs / $ / node counts: [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) (Redis **6 + 20** shards line).

If keys hash evenly (planning only — hot keys skew this):

```
1200K ÷ 20 = 60K/s per FreqCap+ML primary
4K ÷ 6 ≈ 667/s per Budget primary
```

### Redis — read replicas

**Writer / reader layout** (ASCII + rules): [02-architecture-sketch.md § Redis FreqCap and Feature Store (primary vs read replica)](02-architecture-sketch.md#redis-freqcap-and-feature-store-primary-vs-read-replica). **cmds/s** above counts traffic as if **primaries** take both **`INCR`** and **`HGETALL`**; sending some **`HGETALL`** to **replicas** lowers **read** load on **`P`** but is **not** baked into those numbers.

### Multi-Region Budget Allocation

Budget cannot use a cross-region Redis (adds 50–150ms latency → kills the bid).

Solution: **Regional budget allocation**

```
Daily budget: $50,000

At midnight UTC:
  Budget API allocates per region proportionally to historical traffic:
    US-EAST: 40% → $20,000
    EU-WEST: 35% → $17,500
    AP-SE:   25% → $12,500

Every 60s:
  Reconciliation service checks unused allocation
  Redistributes to regions that are running low
  Acceptable over-delivery: <0.1% per minute window
```

Each region's Budget Service only touches its own Redis cluster. Zero cross-region calls in the hot path.

---

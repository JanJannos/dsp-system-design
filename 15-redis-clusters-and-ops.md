← [Index](README.md)

## 15. Redis — clusters, callers, ops/s, and nodes

Single place for **which** Redis systems exist in this design, **who** talks to them, **how many commands/s** are modeled at **20M inbound bid/s**, and **how many ElastiCache nodes** the **§13** bill uses.

**Related:** hot-path math — [05-capacity-20m-rps.md](05-capacity-20m-rps.md); keys — [11-data-model.md](11-data-model.md); primary vs replica — [02-architecture-sketch.md](02-architecture-sketch.md#redis-freqcap-and-feature-store-primary-vs-read-replica); $ table — [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md).

---

### Clusters we run (ElastiCache, cluster mode)

Two **separate** deployments (different endpoints / keyspaces). **Config cache**, **model weights**, and **dedup** are still **Redis** in the data model ([11-data-model.md](11-data-model.md)); this design **does not** add **third/fourth** ElastiCache rows in [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) — you **colocate** those keys on one of the two clusters (or split later). The **node count** below stays **6 + 20** primaries.

| Cluster | Shard primaries | Main key families |
|---------|----------------:|:--|
| **Budget Redis** | **6** | `budget:daily:*`, pod flush keys — [11](11-data-model.md) Budget |
| **FreqCap + Feature Redis** | **20** | `freqcap:*`, `feat:{user}` — [11](11-data-model.md) FreqCap + ML features |

**Where `config:campaigns` goes:** **`FreqCap + Feature Redis`** — colocate **`SET config:campaigns`** here with **`model:weights`**, optional **dedup**, and **`feat:*`** writers so **Budget Redis** stays **spend-only** (`budget:*` + flush). (You *could* put config on Budget Redis instead; this doc picks one default to avoid “either/or” confusion.)

---

### Commands/s by cluster (modeled at 20M inbound, §05)

Numbers are **Redis protocol commands/s**, **global** (all regions + all bidding pods). Source: [05-capacity-20m-rps.md](05-capacity-20m-rps.md).

| Cluster | Service | What | Global cmds/s |
|---------|---------|------|-------------:|
| **Budget Redis** | **Bidding Engine** (400 pods) | Background **~10**/s/pod to Redis (100ms loop): **DECRBY** + **GET** style flush — not per bid | **~4,000** |
| **FreqCap + Feature Redis** | **Bidding Engine** | **2** cmds per **eligible** bid: **`INCR`** (cap) + **`HGETALL`** (`feat:{user}`) | **1,200,000** |
| **FreqCap + Feature Redis** | **Bidding Engine** | Same, **per** bidding pod | **3,000**/pod |

**Not in the 1.2M / 4K lines** (must add yourself if you colocate on the same cluster):

| Service | Typical commands | Order of magnitude | Notes |
|---------|------------------|-------------------:|-------|
| **Event Ingestion** | **`SETNX`** dedup | **~60,000**/s | ~1 cmd per downstream event ([Kafka ~60k/s](13-aws-cost-efficiency.md) scale); cluster choice is design |
| **Attribution** | **`HINCRBY`** on `feat:{user}` | **60k–180k**/s | **1–3** writes × **~60k** events/s if colocated with `feat:*` |
| **Campaign Config** | **`SET`** snapshot + **`PUBLISH` `config:invalidate`** after each **`SET`**; **`SUB`** **`campaign-config:refresh`** | **≪** hot path | Poll **~60s** + refresh trigger; pods reload **~1s** on invalidate + **~60s** safety **GET** ([10-dynamic-config.md](10-dynamic-config.md)) |
| **ML Inference** | **`SET`** weights | **≪** hot path | cron / deploy |
| **Budget Service** | budget key lifecycle + **`PUBLISH` `campaign-config:refresh`** after budget write | **≪** vs flush | init / UI / midnight |

---

### Servers you pay for (ElastiCache nodes, §13)

From the **ballpark** table in [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md):

| Line item | Count × type |
|-----------|----------------|
| **Redis** | **26 × `cache.r7g.2xlarge`** = **6** (Budget shard primaries) **+** **20** (FreqCap + Feature shard primaries) |

That row is **shard primaries** in the interview model. **Read replicas** (optional — [02](02-architecture-sketch.md#redis-freqcap-and-feature-store-primary-vs-read-replica)) add **more** node hours; **§13** text mentions **replica** in the charge model but the **26** cell does **not** double-count replicas unless you extend the table.

**Budget Redis** is **regional** (one cluster per region for spend — see [05](05-capacity-20m-rps.md) Multi-Region); the **6** and **20** counts are the **global** shard layout used with the **20M** capacity story, not “×3 regions” again ([13](13-aws-cost-efficiency.md) assumption: do **not** multiply pod counts by **3**).

---

### One table — service → cluster → cmds/s (hot + listed async)

| Service | Cluster | Global cmds/s (as modeled above) |
|---------|---------|--------------------------------:|
| Bidding Engine | Budget Redis | **~4,000** |
| Bidding Engine | FreqCap + Feature Redis | **1,200,000** |
| Event Ingestion | (your choice; often FreqCap + Feature) | **~60,000** if dedup there, 1 cmd/event |
| Attribution | (same as `feat:*` writer) | **+60k–180k** if **1–3** cmds/event colocated |
| Campaign Config / ML Inference | **FreqCap + Feature** (default — see above) | **≪** vs rows above |
| Budget Service | **Budget Redis** | **≪** vs rows above |

---

**Interview line:** **Two** Redis clusters, **~1.2M + ~4k** cmds/s on the **bid + flush** paths, **26 × `r7g.2xlarge`** primaries in the **§13** napkin; **dedup + attribution** land on **Redis** too if you **colocate** — then **add** their cmds/s to the same cluster totals before sizing primaries.

---

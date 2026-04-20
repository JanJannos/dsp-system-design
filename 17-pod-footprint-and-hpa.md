← [Index](README.md)

## 17. Pod footprint, HPA, and $ (microservices only)

**Scale point:** sustained **~20M inbound OpenRTB RPS** fleet-wide — same assumption as [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) and [16-infra-cost-worksheet.md](16-infra-cost-worksheet.md). Pod counts are **global** (already across regions); **do not ×3**.

**Not in this table:** Aerospike, Redis, Kafka, ClickHouse, RDS — separate node counts in §13.

---

### Peak pods + instance (from §13 cost table)

| Microservice | Instance (§13) | **Peak pods** | ~**$/mo @ peak** (730 h, on-demand proxy) |
|--------------|------------------|--------------:|--------------------------------:|
| API Bid Gateway | `c7g.2xlarge` | **300** | **~60k** |
| Bidding Engine | `c7g.4xlarge` | **400** | **~168k** |
| UserProfile | `c7g.xlarge` | **30** | **~3k** |
| Budget | `c7g.xlarge` | **3** | **~0.4k** |
| FreqCap | `c7g.xlarge` | **3** | **~0.4k** |
| ML Inference | `c7g.xlarge` + `c7g.2xlarge` | **4** + **5** = **9** | **~1.2k** |
| Attribution | `c7g.xlarge` | **10** | **~1k** |
| Event Ingestion | `c7g.xlarge` *(not in §13 — sized here)* | **24** | **~2.4k** |
| Campaign Config | `c7g.large` *(not in §13 — HA pair)* | **2** | **~0.15k** |
| Reporting API | `c7g.xlarge` *(not in §13)* | **4** | **~0.4k** |
| Admin API | — | **0** (Lambda + API GW) **or** **2**× small ECS | **≪** §13 |

**§13 bundle split:** “**10×`c7g.xlarge` + 5×`c7g.2xlarge`**” for *Budget + FreqCap + ML* is shown above as **3 + 3 + (4+5)**; **ML** keeps the **5×`2xlarge`** for batch/heavier work. **~$2k/mo** for that bundle is split **~0.4k + 0.4k + 1.2k** (rounded).

**Event Ingestion:** §13 does not list it; **24×`c7g.xlarge`** is an **order-of-magnitude** placeholder (**~60k** dedup/s + HTTP edge — size with load test). **Campaign Config / Reporting** are **small HA / query** footprints not broken out in §13.

**Peak microservice EC2 (rounded):** **~60 + 168 + 3 + 0.4 + 0.4 + 1.2 + 1 + 2.4 + 0.15 + 0.4 ≈ ~237k/mo** + Admin negligible — **before** data-plane nodes, DynamoDB, transfer.

---

### Baseline vs peak + HPA (example policy)

**Idea:** **Peak** = table above (design max at **20M**). **Baseline** = **off-peak / minimum bill** when traffic is lower; use **HPA** between **min** and **max** on **CPU**, **memory**, and (for Gateway/Engine) **custom metrics** (RPS, NLB target connection count, p95 latency).

| Microservice | **HPA min** (example) | **HPA max** (= peak) | Metric hints |
|--------------|----------------------:|----------------------:|--------------|
| API Bid Gateway | **180** (60% of 300) | **300** | CPU **70%**, RPS per pod, **NLB** healthy targets |
| Bidding Engine | **240** (60% of 400) | **400** | CPU **70%**, queue depth, **eligible-bid RPS** if exported |
| UserProfile | **18** | **30** | CPU **70%**, gRPC concurrency |
| Budget | **2** | **3** | CPU **70%** (mostly idle) |
| FreqCap | **2** | **3** | CPU **70%** |
| ML Inference | **4** | **9** | **Cron/batch** jobs may use **KEDA** or fixed replicas; training spikes → **max** |
| Attribution | **6** | **10** | **Kafka lag** consumer metric + CPU |
| Event Ingestion | **12** | **24** | **HTTP/RPS** + Redis/Kafka client lag |
| Campaign Config | **2** | **2** | Usually **fixed** (HA) |
| Reporting API | **2** | **4** | CPU or **query queue** |
| Admin API | **—** | **—** | **Serverless** autoscale; or **fixed 2** if ECS |

**Baseline $ (illustration only):** scale **linearly** with pod count for the same SKU — e.g. Gateway **180/300 × ~60k ≈ ~36k/mo**; Engine **240/400 × ~168k ≈ ~101k/mo**. **Real** savings need **Savings Plans**, **spot** (non-bid tiers only), and **measured** curves — not linear at low load if you keep **min** replicas for **latency**.

**Interview line:** **HPA max** matches **§13**; **HPA min** is a **business + SLO** choice (cost vs cold-start / spike headroom). **Bid path** services use **custom metrics**, not CPU alone.

---

### Related

- **$/hr detail:** [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md)  
- **Worksheet totals:** [16-infra-cost-worksheet.md](16-infra-cost-worksheet.md)  
- **Per-pod Redis math:** [05-capacity-20m-rps.md](05-capacity-20m-rps.md)

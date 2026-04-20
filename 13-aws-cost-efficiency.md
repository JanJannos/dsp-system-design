← [Index](README.md)

## 13. AWS Cost Efficiency (PDF requirement)

**Goal:** keep infrastructure cost predictable while meeting 20M RPS, sub-100ms bids, and attribution. Numbers below are **order-of-magnitude** interview math — use AWS Pricing Calculator + your region for a quote.

---

### Billable infrastructure — services & databases (what you actually pay for)

Everything below is a **line item on the cloud bill** (or equivalent if you swap vendors). Microservices are mostly **compute** (EKS worker nodes or EC2); data stores are **managed fees + storage + IOPS** or **dedicated instances**.

**Microservices (11) — charge model** (10 DSP paths + **Admin API** for Web UI / FR 5.1)

| # | Service | Typical AWS charge |
|---|---------|-------------------|
| 1 | API Bid Gateway Service | EC2 / EKS pod CPU + mem + **ALB/NLB** LCU + TLS certs (ACM free) |
| 2 | Bidding Engine Service | EC2 / EKS pod CPU + mem (largest footprint) |
| 3 | UserProfile Service | EC2 / EKS pod CPU + mem |
| 4 | Budget Service | EC2 / EKS pod CPU + mem (few pods) |
| 5 | FreqCap Service | EC2 / EKS pod CPU + mem (few pods) |
| 6 | ML Inference Service | EC2 / EKS pod CPU + mem + **batch** runtime when training |
| 7 | Event Ingestion Service | EC2 / EKS pod CPU + mem + **ALB** if exposed |
| 8 | Attribution Service | EC2 / EKS pod CPU + mem + **Kafka consumer** throughput |
| 9 | Campaign Config Service | EC2 / EKS pod CPU + mem (tiny) |
| 10 | Reporting API Service | EC2 / EKS pod CPU + mem (isolated; can use smaller SKUs) |
| 11 | **Admin API** (Web UI — campaigns, budgets, pub/sub triggers) | **Lambda + API Gateway** (often with **HTTP→gRPC** to **Budget**) or a **small ECS/Fargate** **gRPC** service — cost is **negligible** vs the hot path; still a real line item for completeness (PDF FR 5.1). |

**Plus (not a “service” row but you pay for it):** **EKS control plane** per cluster (if EKS), **NAT Gateway** hourly + per-GB if private subnets, **CloudWatch** logs/metrics, **Secrets Manager** (optional).

---

**Data stores & messaging — charge model**

| System | Role | Typical AWS charge |
|--------|------|---------------------|
| **Amazon RDS PostgreSQL** | Campaign / advertiser config (source of truth) | Instance hours Multi-AZ + storage + IOPS + backups |
| **Amazon ElastiCache Redis** | Budget counters, FreqCap, ML features, dedup, model weights, config cache | Node hours per shard + replica + data transfer |
| **Amazon DynamoDB** | Bid context (TTL, durable) | On-demand or provisioned **RCU/WCU** + optional streams |
| **Aerospike** (on EC2) | User profiles | **EC2 `i4i`** NVMe instances (included in compute table) + optional EBS |
| **Apache Kafka** (on EC2 or **MSK**) | Attribution event bus | Broker EC2 **or** MSK broker hours + storage + cross-AZ traffic |
| **ClickHouse** (on EC2) | Analytics + ML training reads | **EC2 `r7g`** + EBS/S3 for cold tiers |
| **Amazon S3** (optional) | ClickHouse cold storage, logs archive | Storage + requests + egress |

---

### What drives cost (in this design)

| Driver | Why it matters |
|---|---|
| **Compute on the hot path** | Hundreds of `c7g` (Graviton) nodes for Gateway + Bidding Engine dominate the bill. |
| **Memory + IOPS** | Redis (`r7g`) and Aerospike (`i4i` NVMe) are sized for throughput, not cheapest tier. |
| **Managed vs self-run** | DynamoDB + RDS Multi-AZ buy ops time and durability; self-managed Kafka/ClickHouse on EC2 trades labor for margin. |
| **DynamoDB reads** | Attribution does **~1 GET per event** (~62k events/sec at peak). On-demand read cost dominates bid-context **writes** if not modeled — see table below. |

---

### Graviton — what it is, why we use it, alternatives

**What:** **AWS Graviton** is **ARM** silicon AWS designs (Graviton2 / Graviton3). On EC2, **`c7g`**, **`m7g`**, **`r7g`** are the Graviton families; **`c7i`** / **`c7a`** in the same generation are Intel / AMD **x86**.

**How it helps this design:** **Gateway + Bidding Engine** dominate **compute** spend (~**65%** of the EC2-style subtotal in the table below). Graviton SKUs usually list **lower price per vCPU-hour** than comparable **x86** for typical **stateless Linux** work (OpenRTB, gRPC, protobuf). Same architecture, **fewer dollars per RPS**, or **more headroom per dollar**.

**Hot path — mostly I/O or mostly CPU?** **Wall-clock** on a bid is **latency-bound** and **dominated by I/O**: **TLS**, **gRPC** hops, **Redis** round-trip, **UserProfile** call — the CPU is often **waiting** on network. **But** each pod still **burns CPU** on every request: **JSON** / **protobuf** parse and serialize, **RAM** pre-filter over campaigns, **TLS** crypto, **gzip** if used, and **inline** **logistic** score (**dot product + sigmoid** — **microseconds**, not GPU work). At **~20M inbound RPS**, that **mix** adds up to **hundreds** of **vCPUs** of **actual** utilization across Gateway + Bidders. **Graviton** is **not** “because we are HPC / GPU-bound”; it is because we **provision many general-purpose cores** for **stateless handlers** whose work is **I/O wait + per-request CPU**, and **Graviton lowers $ per vCPU-hour** for that **whole** process.

**Why not x86 (or another cloud) by default?** For this PDF we stay on **AWS**; **Graviton** is the default **cost** lever when **containers** target **`linux/arm64`** (most stacks today). Pick **`c7i`/`c7a`** when you need **x86-only** binaries or **benchmarks** favor x86 for that service. Other clouds have their own ARM/x86 curves — same pattern: **SKU choice from list price + measured throughput** for your binary.

---

### Cross-AZ data transfer (hot path) — must be explicit

If **API Bid Gateway Service** and **Bidding Engine Service** pods sit in **different AZs** and the load balancer spreads requests randomly, **every** forwarded bid crosses an AZ boundary. At **20M req/s** and ~**1–2 KB** per hop, inter-AZ data transfer (order **$0.01/GB** in-region) can grow until it **rivals or exceeds total compute** — the exact $ depends on payload and fan-out, but the **shape** of the mistake is “transfer dwarfs instances.”

**Design fix:** use an **NLB** (or equivalent) with **AZ affinity / zonal routing** so a Gateway pod forwards to Bidders **in the same AZ**. Hot-path cross-AZ traffic → **effectively zero**. Document this in architecture review — it is a **cost control** as much as latency.

---

### Ballpark monthly run-rate (on-demand, US East list prices as proxy)

Assumptions: **on-demand** public list prices (rounded), **730 h/mo**, **global pod counts** in the table below (**300** Gateway + **400** Bidding Engine pods — already across **3** regions; do **not** multiply by 3 again).

| Layer | Count × type | ~$/hr | ~$/mo (730 h) |
|---|---:|---:|---:|
| API Bid Gateway | 300 × `c7g.2xlarge` (~$0.273/hr) | ~82 | ~60k |
| Bidding Engine | 400 × `c7g.4xlarge` (**~$0.576/hr** each → **400 × 0.576 ≈ $230/hr**) | **~230** | **~$168k** |
| UserProfile | 30 × `c7g.xlarge` | ~4 | ~3k |
| Budget + FreqCap + ML Inference | 10×`c7g.xlarge` + 5×`c7g.2xlarge` | ~3 | ~2k |
| Attribution | 10 × `c7g.xlarge` | ~1.4 | ~1k |
| Aerospike | 10 × `i4i.4xlarge` | ~12 | ~9k |
| Redis (6 + 20 shards) | 26 × `r7g.2xlarge` | ~13 | ~10k |
| Kafka | 5 × `r7g.2xlarge` | ~2.5 | ~2k |
| ClickHouse | 4 × `r7g.4xlarge` | ~4 | ~3k |
| RDS Multi-AZ | `db.r7g.large` (primary + standby) | ~0.5 | ~0.4k |
| **Subtotal (EC2 + Redis/Kafka/CH nodes + RDS)** | | **~353** | **~$258k** |

**Bidding Engine alone ≈ 65%** of that EC2/ElastiCache-style subtotal — the line item to watch when rightsizing.

| DynamoDB (on-demand) | Bid context **writes** ~1.2k/s + **Attribution reads** ~62k GET/s (1 RCU per read for items under 4 KB) | — | **~$44k/mo** |

*Rough check:* reads **62k × 2.6M s/mo** × **$0.25/M RCU** ≈ **$40k/mo**; writes ~**1.2k/s** sustained × **$1.25/M WCU** (simplified) ≈ **~$4k/mo**.

**Grand total (compute + DynamoDB, rounded):** **~$300k/mo** order of magnitude — **before** NAT, **controlled** cross-AZ transfer (see above), CloudWatch, support, and labor. *Verify RCU/WCU pricing in your region and whether strong consistency / DAX changes the read model.*

**Additive worksheet (same numbers, row-by-row):** [16-infra-cost-worksheet.md](16-infra-cost-worksheet.md).

**Pods per microservice + HPA (baseline vs peak):** [17-pod-footprint-and-hpa.md](17-pod-footprint-and-hpa.md).

**After Savings Plans + reserved Redis/RDS (typical 30–40% off the EC2-heavy portion):** compute-heavy subtotal drops a lot; **DynamoDB** is discounted differently (provisioned capacity, reserved capacity, or DAX) — re-run the calculator before committing.

---

### Managed services (bid path + attribution)

| Service | Rough sizing idea | Cost lever |
|---|---|---|
| **DynamoDB** (bid context) | **Writes** ~1–2k items/sec. **Reads** ~62k/sec from Attribution (GET by `bid_id`) — **read $ dominates** if left on-demand at scale. | Model both RCU and WCU; consider **DAX** only if it pays for itself vs cheaper read patterns; tune item size to stay under 4KB for 1 RCU. |
| **ElastiCache** (Redis) | Cluster mode, two logical clusters | Pick `r7g` for memory bandwidth; use **reserved nodes** after steady load. |
| **ALB / NLB** | 20M req/s ingress | **NLB + AZ affinity** (see above) keeps hot-path inter-AZ transfer near **zero**; still pay LCU hours. |

Add **~5–15%** for NAT, logging, backups, and sandbox — **much smaller** than an accidental full cross-AZ hot path.

---

### How we keep cost manageable (design choices)

1. **Graviton (`c7g`, `r7g`)** — better $/vCPU and $/GiB vs comparable x86 for many stateless Linux workloads; see **Graviton** subsection above.
2. **97% pre-filter in RAM** — avoids 97% of expensive downstream calls; cost scales with *eligible* bids, not raw requests.
3. **DynamoDB for bid context** — durable TTL storage cheaper than holding 8 days of bid JSON in Redis memory at high write rates.
4. **Kafka for events only** — Kafka brokers sized for ~62k events/sec, not 20M bid/sec (would be impossible cost).
5. **ClickHouse on dense `r7g`** — columnar compression; tier cold data to S3-backed storage policies if retention grows.
6. **Purchase strategy** — after load is stable: **Compute Savings Plans** + **ElastiCache / RDS reserved** commonly cut **30–45%** off the on-demand table above.
7. **Hourly budgets (PDF)** — today we model **daily** Redis keys; adding **hourly** budget keys is **~100 extra keys per campaign** with the **same 100ms flush pattern** — **negligible** Redis cost, trivial extension if product requires it.

---

### Interview one-liner

“We sized Graviton for the hot path, Redis for sub-ms counters, DynamoDB for durable bid context — and we **model Dynamo reads** (~62k Attribution GETs/sec), not just writes. Kafka is sized for **~62k events/sec**, not 20M bids. **NLB AZ affinity** keeps Gateway→Bidder traffic in-zone — otherwise data transfer alone could exceed compute. Savings Plans shave the big EC2 lines once load is stable.”

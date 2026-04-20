← [Index](README.md)

## 16. Total infrastructure cost worksheet

**What this is:** one additive table for **estimated monthly run-rate** of the whole stack at **~20M inbound OpenRTB RPS**, using the same assumptions as [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md). Replace unit prices with **AWS Pricing Calculator** output for your account, region, and purchase option (on-demand vs Savings Plan / reserved).

**Not included as hard $** (model separately or use calculator): **NLB LCU**, **NAT Gateway** + egress, **EKS control plane** hours per cluster, **CloudWatch**, **Secrets Manager**, **S3** archive, **support plan**, **labor**. [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) suggests **~5–15%** on top for some of that after hot-path transfer is controlled.

---

### Assumptions (must match or recompute)

| Assumption | Value |
|------------|--------|
| Hours per month | **730** |
| Price basis | **On-demand** public list (US East as **proxy**); rounded |
| Gateway + Bidding Engine pod counts | **300** + **400** — **global** totals (already spread across **3** regions; **do not ×3**) |
| Inbound bid RPS (top of funnel) | **20M** — see [05-capacity-20m-rps.md](05-capacity-20m-rps.md) |
| Hot-path cross-AZ | **~0** (NLB **AZ affinity** Gateway → Bidding Engine — see [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md)) |

---

### A. Compute & stateful nodes (EC2-shaped hours)

**Formula per row:** `$/mo ≈ count × $/hr × 730`.

| # | Line item | Count | Instance / SKU | ~$/hr each | ~$/hr total | ~$/mo |
|---|-----------|------:|----------------|------------:|------------:|------:|
| 1 | API Bid Gateway | 300 | `c7g.2xlarge` | 0.273 | 81.9 | **~60k** |
| 2 | Bidding Engine | 400 | `c7g.4xlarge` | 0.576 | 230.4 | **~168k** |
| 3 | UserProfile | 30 | `c7g.xlarge` | — | ~4 | **~3k** |
| 4 | Budget + FreqCap + ML Inference | 15 | mix `c7g.xlarge` / `c7g.2xlarge` | — | ~3 | **~2k** |
| 5 | Attribution | 10 | `c7g.xlarge` | — | ~1.4 | **~1k** |
| 6 | Aerospike | 10 | `i4i.4xlarge` | — | ~12 | **~9k** |
| 7 | Redis (ElastiCache nodes: 6 + 20 shards) | 26 | `r7g.2xlarge` | — | ~13 | **~10k** |
| 8 | Kafka | 5 | `r7g.2xlarge` | — | ~2.5 | **~2k** |
| 9 | ClickHouse | 4 | `r7g.4xlarge` | — | ~4 | **~3k** |
| 10 | RDS PostgreSQL Multi-AZ | 1 pair | `db.r7g.large` | — | ~0.5 | **~0.4k** |
| | **Subtotal A** | | | | **~353** | **~258k** |

**Check:** Bidding Engine ≈ **168 ÷ 258 ≈ 65%** of subtotal A — main rightsizing lever.

---

### B. DynamoDB (bid context + Attribution reads)

**Modeled in §13 as on-demand (proxy):**

| Flow | Rough rate | Cost driver |
|------|------------|-------------|
| Bid context writes | ~**1.2k** items/s sustained | WCU |
| Attribution **GET** by `bid_id` | ~**62k** reads/s | **RCU dominates** |

**§13 consolidated estimate:** **~$44k/mo** (split ~$40k reads + ~$4k writes in their rough check).

| | ~$/mo |
|--|------:|
| **Subtotal B** | **~44k** |

---

### C. Grand total (core infra only)

| Bucket | ~$/mo |
|--------|------:|
| A — EC2 / Redis nodes / Kafka / CH / RDS (table above) | **~258k** |
| B — DynamoDB (modeled) | **~44k** |
| **Sum (A + B)** | **~302k** |

**After commitments:** [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) notes **~30–45%** off the **compute-heavy** portion with Savings Plans + Redis/RDS reserved; DynamoDB discounts use a different mechanism (provisioned, reserved capacity, DAX tradeoffs).

**Sensitivity (order of magnitude):**

- **±10%** on Bidding Engine pod count or instance class → **±~17k/mo** on line A (dominant term).
- **Uncontrolled** Gateway↔Bidder **cross-AZ** at 20M RPS → can add **transfer** that **rivals compute** (see §13); treat as **engineering failure mode**, not a line item to accept.

---

### D. Optional overlay (fill from calculator)

| Line item | Your $/mo | Notes |
|-----------|-----------|--------|
| NLB (LCU + hours) | | 20M RPS ingress |
| EKS control plane | | $/cluster-hr × # clusters × 730 |
| NAT Gateway | | Per-AZ NAT + processing + egress |
| CloudWatch + logs | | |
| **Subtotal D** | | |

**Band:** **(A + B) + D**; sanity-check with **+5–15%** if you want a single “all-in” envelope before finance review.

---

### Interview / exec summary

At **20M** inbound RPS with this footprint, **on-demand proxy math** lands about **~$300k/mo** for **compute + Redis/Kafka/ClickHouse/RDS + DynamoDB** as modeled — **before** NLB/NAT/EKS/logging and **before** discounts. **Bidding Engine** is the largest slice; **DynamoDB read** volume from Attribution is the largest **managed-API** slice next to that.

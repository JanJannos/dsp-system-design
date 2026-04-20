← [Index](README.md)

## 18. Hot Path — How to Explain It in an Interview

**Goal:** one crisp story: **what runs on the latency-critical clock**, **what is explicitly off it**, and **why** — without drowning in service names.

**Cross-links:** ingress + engine steps — [03-services-and-protocols.md](03-services-and-protocols.md); phased responsibilities — [12-service-responsibilities.md](12-service-responsibilities.md); latency trade-offs — [07-design-decisions.md](07-design-decisions.md); **~20M inbound** math — [05-capacity-20m-rps.md](05-capacity-20m-rps.md).

---

### One-sentence definition

**Hot path** = everything that must finish **before** the exchange’s **deadline** (order **~20–100ms** end-to-end) to return a **price + creative** for **this** OpenRTB opportunity — **today:** **API Bid Gateway → Bidding Engine** (plus **only** the downstream calls the engine makes **inside** that deadline).

**Not hot path** = anything that can happen **after** the HTTP response (async), on a **timer**, or in another region without blocking **this** bid.

---

### The 60-second pitch (say this verbatim shape)

“We take **OpenRTB HTTP/2** at the **Gateway**, validate, forward **gRPC** to the **Bidding Engine**. The engine **pre-filters** ~100 campaigns **in RAM** — **no network** — and **~97%** of traffic exits as **no-bid** there. For **~3%**, we do **UserProfile → Aerospike** for **segments**, one **Redis pipeline** for **freq cap + ML feature hash**, **budget** from **local allowance** (refreshed every **100ms** from Redis, **not** per bid), inline **logistic** score, pick creative, return. **DynamoDB bid context** is **async**. **Kafka, Attribution, ClickHouse** are **after** the auction — if you size them like **20M events/sec**, you failed the interview.”

---

### Diagram (logical order)

```mermaid
flowchart LR
  subgraph hot["HOT PATH — bounded ms"]
    EX[Exchange OpenRTB] --> GW[API Bid Gateway]
    GW --> BE[Bidding Engine]
    BE --> PF[Pre-filter RAM]
    PF -->|~3% survive| UP[UserProfile gRPC]
    PF -->|parallel| RD[Redis pipeline INCR + HGETALL]
    BE --> SC[Score + pick creative]
    SC --> GW
    GW --> EX
  end
  subgraph async["AFTER response — not hot"]
    BE -.-> DY[DynamoDB Put bid_context]
  end
```

---

### Step-by-step (what to say when they ask “walk me through a request”)

| Step | Where | What happens | Network? |
|:--:|--------|----------------|:-:|
| 1 | **Exchange → Gateway** | **OpenRTB HTTP/2** JSON in; TLS, rate limit, validate structure | ✓ |
| 2 | **Gateway → Engine** | **gRPC** `BidEvaluate` (protobuf); same region, **NLB in-AZ** where possible | ✓ |
| 3 | **Pre-filter** | Loop **in-memory** campaigns (from **`config:campaigns`**): geo, device, size, status, **`exclude_exch`** | ✗ |
| 4 | **If no campaign qualifies** | Return **no-bid** | ✗ |
| 5 | **Else** — **UserProfile** | **gRPC** lookup **`user_id`** → **Aerospike**-backed segments | ✓ |
| 6 | **Redis (one RTT)** | Pipeline: **`INCR freqcap:*`**, **`HGETALL feat:{user}`** (FreqCap + Feature cluster) | ✓ |
| 7 | **Budget** | Read **local allowance** computed from **100ms** background **DECRBY/GET** — **not** a Redis hop **on the bid** | ✗ |
| 8 | **ML** | Inline **dot product** with weights already in RAM (from Redis reload) | ✗ |
| 9 | **Pick** | Best **campaign + creative** (size match + **hist_ctr** style logic) | ✗ |
|10 | **Engine → Gateway → Exchange** | **gRPC** response → **OpenRTB JSON** bid | ✓ |
|11 | **Async** | **PutItem** **bid context** to **DynamoDB** — **must not** block step 10 | fire-and-forget |

---

### What is **not** on the hot path (say this loudly)

| Item | Why it’s off-path |
|------|-------------------|
| **PostgreSQL** | Config is **snapshotted** to Redis; no SQL per bid. |
| **Campaign Config** | **Background** poll + **`config:campaigns`** + pub/sub. |
| **Budget Service** | **Admin / midnight** — not per bid. |
| **Kafka** | Sized for **~62k attribution events/s**, **not** 20M bids. |
| **Attribution** | **Consumer** after **Kafka**. |
| **ClickHouse / Reporting** | Analytics + dashboards. |
| **ML Inference (training)** | **Offline**; **weights** pushed to Redis. |
| **Event Ingestion** | **HTTP POST** **pixels** — **after** the auction. |

---

### Numbers that matter (order-of-magnitude)

- **~20M RPS** inbound OpenRTB — **global** assumption ([05](05-capacity-20m-rps.md)).
- **~97%** no-bid after **pre-filter** — expensive work avoided ([03](03-services-and-protocols.md)).
- **~3%** may call **UserProfile** + **Redis pipeline** (eligible path).
- **100ms** background loop for **budget flush** — **not** per bid.
- **Bid context** to **DynamoDB** — **async**.

---

### Panel pitfalls (short rebuttals)

1. **“Is Kafka on the hot path?”** — **No.** **Kafka** is **post-bid** events; sizing it at **20M/sec** is wrong.
2. **“Does every bid hit DynamoDB?”** — **Write** is **async**; **Attribution read** is **later**, **~62k GET/s** scale — not on bid clock.
3. **“Where is campaign data?”** — **RAM** from **`config:campaigns`** snapshot — not **Postgres** per request.
4. **“Cross-AZ cost?”** — **NLB zonal affinity** Gateway→Engine so **hot path** **stays in-AZ** ([13](13-aws-cost-efficiency.md)).

---

### Interview one-liner (hot path only)

**“Hot path is Gateway + Bidding Engine: RAM pre-filter, then UserProfile + one Redis pipeline + inline ML + local budget allowance; Dynamo async; everything else is post-auction.”**

---

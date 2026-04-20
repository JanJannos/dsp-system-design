# RTB DSP — System design notes

This repository holds a **written system-design solution** for a **senior-level RTB DSP** workshop-style exercise: a high-level architecture for a **Real-Time Bidding (RTB) Demand-Side Platform (DSP)** that buys impressions on behalf of advertisers across ad exchanges.

The numbered Markdown files (`01`–`21`) are the **solution**, split into focused topics so you can read or present one slice at a time. The single-file rollup is [`full-design.md`](full-design.md).

---

## Background (from the workshop brief)

**What a DSP does here.** Exchanges send bid requests; the platform must **ingest**, **filter**, **decide a bid** (with **ML-based CPC optimization** in scope), respect **budget and pacing**, then process **downstream events** (impressions, clicks, conversions) and **attribute** them back to the original bid context (up to about **7 days** lookback).

**Scale and SLOs (as stated in the brief).**

| Area | Requirement |
|------|-------------|
| Peak traffic | **1M+** bid requests per second |
| Bid rate | Only about **1–3%** of requests should become bids after filtering |
| Campaigns | **100+** active campaigns, **50+** advertisers |
| Latency | End-to-end bid response **under 100 ms**; plan for roughly **20–30 ms** internal work |
| Availability | **99.99%** |
| ML | **Logistic regression**; features include user history, campaign stats, and request fields; must fit the latency budget |
| Infra | **AWS**; managed vs self-managed trade-offs and **cost efficiency** matter |

**Mandatory workshop themes:** clear **components** (ingestion, bidding engine, budget, events, attribution), **diagrams** (services, stores, bid path, attribution path), **data model**, and depth on the **bidding engine** (filtering before expensive work, feature lookup, pacing, dynamic config).

---

## How to use this repo

- **Quick tour:** start with [`01-what-we-are.md`](01-what-we-are.md) (DSP vs auction), then [`02-architecture-sketch.md`](02-architecture-sketch.md) and [`12-service-responsibilities.md`](12-service-responsibilities.md).
- **Interview / panel prep:** [`18-hot-path-interview.md`](18-hot-path-interview.md) and [`20-interview-faq.md`](20-interview-faq.md).
- **One file:** [`full-design.md`](full-design.md) concatenates `01`–`21` (regenerate or edit splits when sections change).

**Diagram:** [`system-design.excalidraw`](system-design.excalidraw) — import into Excalidraw (or a compatible tool).

**Legacy pointer:** [`system-design-20m-rps.md`](system-design-20m-rps.md) — short link to this index.

---

## Document index

| # | File | What |
|---|------|------|
| 1 | [01-what-we-are.md](01-what-we-are.md) | DSP vs auction |
| 2 | [02-architecture-sketch.md](02-architecture-sketch.md) | ASCII diagram |
| 3 | [03-services-and-protocols.md](03-services-and-protocols.md) | Service table + how they talk |
| 4 | [04-e2e-nike-espn.md](04-e2e-nike-espn.md) | Nike / ESPN story |
| 5 | [05-capacity-20m-rps.md](05-capacity-20m-rps.md) | Traffic math + Redis cmds/s |
| 6 | [06-resilience.md](06-resilience.md) | Failure modes table |
| 7 | [07-design-decisions.md](07-design-decisions.md) | Trade-offs + latency budget |
| 8 | [08-budget-pacing.md](08-budget-pacing.md) | Budget pacing model + worked example (allowance vs `P×target` vs CPM, three competitors) |
| 9 | [09-ml-inference.md](09-ml-inference.md) | PDF ML reqs + worked example |
| 10 | [10-dynamic-config.md](10-dynamic-config.md) | Config reload + pub/sub |
| 11 | [11-data-model.md](11-data-model.md) | PostgreSQL, Redis, DynamoDB, ClickHouse |
| 12 | [12-service-responsibilities.md](12-service-responsibilities.md) | Phases + one-line roles |
| 13 | [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) | AWS cost drivers + ballpark $/mo |
| 14 | [14-services-inventory.md](14-services-inventory.md) | All services + data plane + AWS list |
| 15 | [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md) | Redis clusters, callers, cmds/s, ElastiCache nodes |
| 16 | [16-infra-cost-worksheet.md](16-infra-cost-worksheet.md) | Total infra cost worksheet (sum A+B+D; links §13) |
| 17 | [17-pod-footprint-and-hpa.md](17-pod-footprint-and-hpa.md) | Microservice pod counts, HPA min/max, pro-rated $ |
| 18 | [18-hot-path-interview.md](18-hot-path-interview.md) | Hot path — how to explain it in a panel |
| 19 | [19-p-click-and-target-cpc.md](19-p-click-and-target-cpc.md) | `P(click) × target_CPC` — sources, units; internal selection vs external auction |
| 20 | [20-interview-faq.md](20-interview-faq.md) | Interview FAQ + panel pitfalls |
| 21 | [21-user-profile-ingestion.md](21-user-profile-ingestion.md) | Who writes Aerospike — User Profile Ingestion (Kafka → UPSERT), vs Attribution vs batch |

---

*Workshop materials are for evaluation and learning; this repo is an independent design write-up aligned to that brief.*

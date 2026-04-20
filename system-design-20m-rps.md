# RTB DSP — System Design (20M RPS)

This file is the **legacy entry point**. The full design is split into **numbered topic files** under the same folder so you can work on one topic at a time.

**Start here:** [README.md](README.md) — index with links to every chunk.

| Read this if you need… |
|---|
| [01-what-we-are.md](01-what-we-are.md) — what a DSP is |
| [02-architecture-sketch.md](02-architecture-sketch.md) — big picture diagram |
| [03-services-and-protocols.md](03-services-and-protocols.md) — all services + protocols |
| [04-e2e-nike-espn.md](04-e2e-nike-espn.md) — end-to-end story |
| [05-capacity-20m-rps.md](05-capacity-20m-rps.md) — traffic math + Redis |
| [06-resilience.md](06-resilience.md) — what breaks when |
| [07-design-decisions.md](07-design-decisions.md) — why we built it this way |
| [08-budget-pacing.md](08-budget-pacing.md) — budget model |
| [09-ml-inference.md](09-ml-inference.md) — ML + PDF requirements + example |
| [10-dynamic-config.md](10-dynamic-config.md) — campaign reload |
| [11-data-model.md](11-data-model.md) — schemas and keys |
| [12-service-responsibilities.md](12-service-responsibilities.md) — who does what by phase |
| [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md) — AWS cost ballpark + efficiency levers |
| [14-services-inventory.md](14-services-inventory.md) — all services + stores + AWS |
| [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md) — Redis clusters, cmds/s, nodes |
| [16-infra-cost-worksheet.md](16-infra-cost-worksheet.md) — total infra $/mo worksheet (A+B+D) |
| [17-pod-footprint-and-hpa.md](17-pod-footprint-and-hpa.md) — pods per microservice, HPA, $ |
| [18-hot-path-interview.md](18-hot-path-interview.md) — **hot path** interview script |
| [19-p-click-and-target-cpc.md](19-p-click-and-target-cpc.md) — **`P(click) × target_CPC`** |
| [20-interview-faq.md](20-interview-faq.md) — **interview FAQ** + **panel pitfalls** (PDF cost §13/§16, bottlenecks, tough questions, Postgres/Dynamo, Aerospike, ClickHouse, Kafka, Redis) |

**Diagram:** [system-design.excalidraw](system-design.excalidraw)

**One-file copy (everything in one place):** [full-design.md](full-design.md) — rebuilt from the numbered chunks; use for attach / search / print. If splits drift, regenerate that file the same way.

---

*Edit the numbered `01-…`–`20-…` files for day-to-day work.*

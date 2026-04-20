← [Index](README.md)

## 3. Exact Services List

### RPC rule

- **Microservice → microservice (east-west):** **gRPC + protobuf** only.
- **Exchange → us (north-south):** **HTTP** only because **SSPs require it** — **OpenRTB HTTP/2** to **API Bid Gateway**, **HTTP POST** webhooks to **Event Ingestion**’s public port. After parse/validate, the **application path** is **gRPC** (Gateway maps OpenRTB ↔ `BidEvaluate`-style RPC to **Bidding Engine**; Ingestion runs a **gRPC** service behind **Envoy / grpc-gateway / tiny HTTP→gRPC shim** for pixels).
- **Browser → Reporting:** **grpc-web**, **Connect**, or a **BFF** that is **gRPC** to **Reporting API** — no REST between your services.

| # | Service | Hot Path | Port | Protocol | What it does exactly |
|---|---|---|---|---|---|
| 1 | **API Bid Gateway** | ✅ YES — every request | 8080 | OpenRTB HTTP/2 (SSP); **gRPC → Bidding Engine** | The front door. Exchanges send **OpenRTB over HTTP/2** — you cannot change that wire format. After rate limit + TLS + JSON validate, the Gateway calls **Bidding Engine** over **gRPC** (protobuf carries bid request/response or a stable OpenRTB-bytes envelope). Returns **OpenRTB HTTP/2** to the exchange. Rejects excess with HTTP 429. **No campaign logic.** |
| 2 | **Bidding Engine** | ✅ YES — every request | 8081 | **gRPC + protobuf** | The brain. Does everything needed to produce one bid price in under 20ms. Exact steps: **(1) Pre-filter** — loops over all 100 campaigns in memory, drops any that don't match geo/device/size/status. 97% of requests end here with no-bid. Zero network calls. **(2) Score remaining campaigns** — for each surviving campaign, runs UserProfile gRPC + Redis pipeline in parallel to get user segments and ML features, checks FreqCap inline, checks local budget bucket. Computes `p_click × target_CPC` for each. **(3) Internal selection** — picks the campaign with the highest score. This is NOT an auction — we own all campaigns, we just pick our best one. **(4) Returns one bid** — price + creative to the Gateway as **gRPC** response; Gateway writes OpenRTB JSON for the SSP. Async: saves bid context to DynamoDB (fire-and-forget, doesn't block). |
| 3 | **UserProfile Service** | ✅ YES — only for 3% of requests that pass pre-filter | 9003 | gRPC + protobuf | The exchange tells us: user_id=uid-8a2f, device=mobile, geo=US. That's it. This service answers: **what else do we know about this user?** It looks up uid-8a2f in Aerospike and returns their interest segments (e.g. ["sports","running","outdoor"]). The Bidding Engine needs this to finish filtering — Nike's campaign requires "sports" segment. Without this call, we can't complete campaign selection. The Bidding Engine caches results locally (LRU, 5min TTL) so ~80% of calls are served from cache — only ~120K/sec hit this service live instead of 600K/sec. |
| 4 | **Budget Service** | ❌ NO — never on bid path | 9001 | **gRPC + protobuf** (Admin API) + **Redis pub/sub** | Owns budget **Redis keys**: creates keys when campaigns go live, resets at midnight, updates when **Admin API** calls via **gRPC** after a UI budget change (**PostgreSQL** + **`budget:daily:*`**). After a successful budget write, **`PUBLISH`es `campaign-config:refresh`** so **Campaign Config** rebuilds **`config:campaigns`** immediately (does **not** write that blob itself). Does **not** run the 100ms flush — each **Bidding Engine** pod flushes spend to Redis in its own background thread. |
| 5 | **FreqCap Service** | ❌ NO — owns rules only, never touches live bids | 9002 | gRPC + protobuf | Owns the frequency cap rules per campaign. "Nike: max 5 impressions per user per day." That's a rule stored in PostgreSQL and loaded into Bidding Engine memory via Campaign Config Service. **This service does not perform the per-bid cap check.** The check itself runs inline inside the Bidding Engine: `INCR freqcap:uid-8a2f:camp-001` in the Redis pipeline — one command, zero extra hops. If the counter exceeds the cap, no bid. This service only gets involved when an advertiser creates or changes a cap rule. |
| 6 | **ML Inference Service** | ❌ NO — offline/batch only, never on bid path | 9004 | gRPC + protobuf | Responsible for training and deploying the logistic regression model. Runs offline every few hours. Reads all attributed impressions and clicks from ClickHouse, retrains the model, and writes updated weights + normalization constants to Redis (`model:weights:current`). **The actual ML math does not run in this service during a bid.** It runs inline inside the Bidding Engine as a dot product: `p_click = sigmoid(w·features)`. 200 nanoseconds. This service's only job is to keep the weights fresh. It also handles canary deployments — new model goes to 10% of pods first, monitored for 24h, then promoted or rolled back. |
| 7 | **Event Ingestion Service** | ❌ NO — async, fires after auction is over | 8082 | **gRPC + protobuf** (**HTTP POST** only at edge for SSP webhooks) | Exchanges still fire **HTTP POST** pixels — a **listener** (same pod sidecar or colocated proxy) accepts that and invokes the **gRPC** `IngestEvent` handler. Three event kinds: impression (~80ms after bid), click (hours later), conversion (days later); body carries `bid_id`. **(1) Deduplication** — `SETNX dedup:{bid_id}:{event_type}` in Redis. **(2) Fan-out** — if new, Kafka produce to `attribution-events`; edge returns **HTTP 200** to the SSP. No bid-context lookup here. |
| 8 | **Attribution Service** | ❌ NO — Kafka consumer, async | — | Kafka consumer | Closes the loop between a bid and its outcome. Reads events from Kafka. For each event: **(1)** fetches the original bid context from DynamoDB (`GET bid:abc-123`) — this gives us campaign, user, price, P(click). **(2)** Updates ML feature counters in Redis (`HINCRBY feat:uid-8a2f clk_1h 1` — same **`feat:{user}`** hash as bidding reads) so the next bid for this user uses fresh data. **(3)** Writes the attributed event to ClickHouse (campaign + user + event type + prices). This is what feeds the ML retraining cycle and the advertiser reporting dashboard. Without this service, we'd be bidding blind — no learning, no reporting, no billing. |
| 9 | **Campaign Config Service** | ❌ NO — background, config propagation | 9005 | gRPC + protobuf + **Redis SUB** (`campaign-config:refresh`) | **Sole** writer of **`config:campaigns`**. Polls PostgreSQL every **60s** + **`SUBSCRIBE`s `campaign-config:refresh`** (from **Budget Service** after budget saves) → **`SET`** blob → **PUBLISH** **`config:invalidate`**. Each Bidding Engine pod **subscribes** only to **`config:invalidate`** and **GET**s on a **~60s** safety timer — not gRPC to this service directly. If Campaign Config crashes, pods still read the last valid blob from Redis. See [10-dynamic-config.md](10-dynamic-config.md). |
| 10 | **Reporting API** | ❌ NO — read-only, zero connection to bid path | 8090 | **gRPC + protobuf** (UI via **grpc-web** / **Connect** / BFF) | Serves aggregated stats for the advertiser dashboard (impressions, clicks, CTR, spend, avg CPC). Reads ClickHouse (filled by **Attribution**). **Pure gRPC** service mesh–side; browsers talk through a **gRPC-web** or **BFF** layer — not REST between microservices. Read-only; slow queries cannot affect bids. |
| 11 | **Admin API** | ❌ NO — Web UI / ops | 8443 | **gRPC + protobuf** → **Budget** (+ **Redis pub/sub** for urgent `config:invalidate`) | Campaign/budget UI backend. Updates budgets through **gRPC** to **Budget Service**; urgent pauses still **publish** to Redis pub/sub so all bidders reload within ~1s (fan-out pattern, not HTTP). |
| 12 | **User Profile Ingestion Service** | ❌ NO — async, Kafka consumer | — | **Kafka** consumer + **Aerospike** client | **Primary writer** of **`segments[]` / `segment_version`** in **Aerospike** (`user_id` key). Consumes **`user-profile-events`** (DMP, CDP, pixel enrichment, batch-validated uploads). **UPSERT** + optional **TTL**. **Not** on bid path — keeps **UserProfile** read-only for lookups. See **[§21](21-user-profile-ingestion.md)**. |

### How Services Talk to Each Other

```
Exchange ──OpenRTB HTTP/2──────────► API Bid Gateway
                                              │
                                    gRPC (internal, same region)
                                              │
                                              ▼
                                     Bidding Engine (hot path)
                                     ┌────────────────────────────────────────┐
                                     │ 1. Pre-filter  — in memory, 0 network  │
                                     │ 2. If passes (~3%):                    │
                                     │                                        │
                                     │   gRPC  ──► UserProfile Svc ── Aerospike
                                     │   (parallel, 8ms deadline)             │
                                     │   Redis pipeline ──► FreqCap INCR      │
                                     │                  ──► HGETALL feat:{user}│
                                     │   Budget ──► local in-memory bucket    │
                                     │   ML math ──► inline dot product       │
                                     │                                        │
                                     │ 3. DynamoDB PUT (async, non-blocking)  │
                                     └────────────────────────────────────────┘

Background (not on any bid):
  Bidding Engine background thread ──► Redis (budget flush + read, every 100ms)
  Campaign Config Service  ──► Redis (SET config:campaigns ~60s + on SUB campaign-config:refresh; PUBLISH config:invalidate after each SET)
  Budget Service           ──► Redis (budget keys + PUBLISH campaign-config:refresh after budget write)
  Bidding Engine pods      ──► Redis (reload on config:invalidate ~1s + GET config:campaigns ~60s safety poll)
  ML Inference Service     ──► Redis (model:weights write, on cron)
  Bidding Engine pods      ──► Redis (model:weights read, every 60s)

Exchange ──HTTP POST (webhook)────► Event Ingestion edge ──gRPC──► handler
                                              │ Redis SETNX (dedup)
                                              │ Kafka Produce
                                              ▼
                                         Kafka Cluster
                                              │ Kafka Consume
                                              ▼
                                     Attribution Service
                                     ├──► DynamoDB GET (bid context)
                                     ├──► Redis INCR (update ML features)
                                     └──► ClickHouse INSERT

ClickHouse ◄── SQL ── Reporting API ◄── grpc-web / BFF (gRPC) ◄── Advertiser UI
```

---

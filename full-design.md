# RTB DSP — Full System Design at 20M RPS

> **Monolith** (`full-design.md`) — generated from numbered splits `01-…` through `20-…` in this folder. Edit those files; regenerate this monolith when they change.

---
## 1. What We Are

**A DSP (Demand-Side Platform)** buys on exchanges but does **not** run the auction.

```
AD EXCHANGE           sends bid request to us (one of many DSPs)
OUR BIDDING ENGINE    calculates bid price (ML-based CPC optimization)
AD EXCHANGE           collects all DSP bids, picks winner, runs second-price auction
```

We submit one bid. The exchange decides who wins. We find out via a win notification (impression event).


---

## 2. Full Architecture Sketch

**Creative vs CDN:** The **image file** lives on **S3**, served at the edge as **CloudFront** (CDN). The **Bidding Engine never downloads that file** during scoring. It only copies the **`creative_url` string** from **in-memory campaign rows** (loaded from **Redis** — **Campaign Config** **`SET`s** from **PostgreSQL** ~**60s** and **`PUBLISH`es `config:invalidate`** after each write so pods reload **~1s**; **~60s** poll is backup — see [10-dynamic-config.md](10-dynamic-config.md)). After we return the bid, the **exchange / browser** does **HTTPS GET** on that URL to pull bytes from the CDN.

```
╔══════════════════════════════════════════════════════════════════════════════════╗
║                    AD EXCHANGES  (AppNexus · OpenX · Google AdX · PubMatic)     ║
║                         OpenRTB HTTP/2 bid requests — 20M req/sec               ║
╚═══════════════════════════════╤══════════════════════════════════════════════════╝
                                │
                                ▼
              ┌─────────────────────────────────┐
              │   Anycast DNS + Global Load      │
              │   Balancer (BGP anycast)         │
              │   Routes to nearest PoP          │
              └───────┬──────────┬───────────────┘
                      │          │          │
           ┌──────────▼──┐  ┌───▼──────┐  ┌▼──────────────┐
           │  US-EAST    │  │ EU-WEST  │  │ AP-SOUTHEAST  │
           │  ~8M RPS    │  │ ~7M RPS  │  │ ~5M RPS       │
           │             │  │          │  │               │
           │ ┌─────────┐ │  │┌────────┐│  │┌─────────────┐│
           │ │   API   │ │  ││  API   ││  ││     API     ││
           │ │Bid GW   │ │  ││Bid GW  ││  ││   Bid GW    ││
           │ └────┬────┘ │  │└───┬────┘│  │└──────┬──────┘│
           │      │      │  │    │     │  │       │       │
           │ ┌────▼────┐ │  │┌───▼────┐│  │┌──────▼──────┐│
           │ │Bidding  │ │  ││Bidding ││  ││Bidding      ││
           │ │Engine   │ │  ││Engine  ││  ││Engine       ││
           │ └─────────┘ │  │└────────┘│  │└─────────────┘│
           └──────┬───────┘  └────┬─────┘  └──────┬────────┘
                  │               │                │
                  └───────────────┼────────────────┘
                                  │  gRPC (protobuf), deadline 25ms
          ┌───────────────────────┼────────────────────────────────┐
          │                       │                                │
          ▼                       ▼                 ▼              ▼
┌──────────────────┐  ┌───────────────────┐  ┌─────────────┐  ┌──────────────────┐
│ UserProfile Svc  │  │  Budget Service   │  │FreqCap Svc  │  │ML Inference Svc  │
│  (gRPC :9003)    │  │  (gRPC :9001)     │  │(gRPC :9002) │  │(gRPC :9004)      │
└────────┬─────────┘  └─────────┬─────────┘  └──────┬──────┘  └────────┬─────────┘
         │ sub-ms read           │ atomic decr        │ INCR+TTL         │ HGETALL feat:{user}
         ▼                       ▼                    ▼                  │
  ╔══════════╗          ╔═════════════════╗  ╔═══════════════════════════════════╗◄─────────┘
  ║Aerospike ║          ║  Redis Budget   ║  ║ Redis FreqCap + Feature Store     ║
  ║10 nodes  ║          ║  Cluster        ║  ║ 20 shards · PRIMARY + REPLICA(s)  ║
  ║(user     ║          ║  6 primaries    ║  ║ INCR+HINCRBY→P · HGETALL→P or R   ║
  ║profiles) ║          ║  shard:camp_id  ║  ║ hash by user · repl = read scale  ║
  ╚══════════╝          ╚═════════════════╝  ╚═══════════════════════════════════╝

  ── CREATIVE BYTES (CDN) vs URL ON THE BID (RAM) — not on the scoring clock ──────────

       upload / CI
            │
            ▼
         ┌──────┐         ┌─────────────────────┐
         │  S3  │────────►│ CloudFront (CDN)    │◄── GET (browser / SSP, after bid wins)
         └──┬───┘ origin  └──────────▲──────────┘
            │                        │
            │ object URL             │ same URL string in DB + bid JSON
            ▼                        │
  ╔══════════════════════════════════╧════════════════════════════════╗
  ║  PostgreSQL — creatives.creative_url, campaigns, advertisers      ║
  ╚══════════════════════════════════╤════════════════════════════════╝
                                     ▲
                                     │ SQL poll ~60s; SUB campaign-config:refresh (from Budget)
                           ┌─────────┴─────────┐
                           │ Campaign Config   │  background service
                           └─────────┬─────────┘
                                     │ SET snapshot + PUBLISH config:invalidate
                                     ▼
                           ┌───────────────────┐
                           │ Redis config keys │
                           └─────────┬─────────┘
                                     │ BE pod: SUB invalidate ~1s + GET ~60s safety
                                     ▼
                           ┌───────────────────┐
                           │ Bidding Engine    │  hot path: pick URL from RAM (no CDN I/O)
                           │ in-memory catalog │
                           └───┬───────────┬───┘
                               │           │
                  async PutItem│           │ OpenRTB HTTP/2 response
                               ▼           │ (price + creative_url)
                    ╔════════════════════╗ │
                    ║ DynamoDB bid ctx   ║ │
                    ║ bid:{uuid} TTL 8d  ║ │
                    ╚════════════════════╝ │
                                           ▼
                               ┌──────────────────────────────┐
                               │ AD EXCHANGE = CLIENT       │
                               │ SSP / marketplace · OpenRTB│
                               │ (calls us; gets bid JSON)  │
                               └──────────────┬──────────────┘
                                              │
                         later: browser / app GETs creative_url (not our bid latency)
                                              ▼
                                   CloudFront row above ← same CDN

═══════════════════════════════ ASYNC EVENT PIPELINE ════════════════════════════════

  (Exchange fires win notification / impression pixel)
                    │
                    ▼
         ┌──────────────────────┐
         │  Event Ingestion Svc │  gRPC :8082 (+ HTTP edge for pixels)
         │  Dedup: Redis SETNX  │
         └──────────┬───────────┘
                    │  Publish
                    ▼
         ╔════════════════════════════╗
         ║  Kafka  (5 brokers, RF=3) ║
         ║  topic: attribution-events ║
         ╚════════════════╤═══════════╝
                          │  Consume
                          ▼
         ┌────────────────────────────┐
         │  Attribution Service       │
         │  (Kafka consumer x5 pods)  │
         │  Lookup bid context        │
         │  Update ML feature store   │
         └──────┬────────────┬────────┘
                │            │
                ▼            ▼
     ╔══════════════╗  ╔════════════════╗
     ║  DynamoDB    ║  ║  ClickHouse    ║
     ║GET bid:{id}  ║  ║  (analytics)   ║
     ╚══════════════╝  ╚═══════╤════════╝
                               │
                               ▼
                    ┌──────────────────────┐
                    │  Reporting API       │
                    │  Advertiser Dashboard│
                    └──────────────────────┘
```

### Redis FreqCap and Feature Store (primary vs read replica)

Each **shard** in **Redis FreqCap + Feature** is one **slot owner (PRIMARY, `P`)** plus **zero or more READ REPLICAS (`R`)**. Async replication copies writes from **`P`** to **`R`**; **`R`** can lag **`P`** by a small window.

```
  Bidding Engine                              One shard (same hash slot)
       │                                      ┌────────── PRIMARY ──────────┐
       ├─ INCR freqcap:{user}:{camp} ────────►│ cap counter — writer only │
       │                                      │ feat hash — writer too      │
       ├─ HGETALL feat:{user}  (default) ────►│ read ML fields on P         │
       │                                      └─────────────┬───────────────┘
       │                                                    │ replication
       └─ HGETALL feat:{user}  (optional) ────────────────►└─────── REPLICA(s)
                                         offload read CPU / accept tiny staleness

  Attribution Service
       └─ HINCRBY feat:{user} … ─────────────► PRIMARY always (same key as HGETALL)
```

**Why:** **`INCR`** on a cap **must** see the latest counter → **always `P`**. **`HGETALL`** on **`feat:{user}`** is a **read**; if ML tolerates **eventual** freshness (Attribution updates async anyway), **`R`** can shave **read** load off **`P`**. **Budget Redis** is **not** drawn with **`R`** here: **`GET` after `DECRBY`** in the **100ms** loop should stay on **`P`** unless you explicitly accept money drift.

**Capacity note:** [05-capacity-20m-rps.md](05-capacity-20m-rps.md) counts **commands hitting primaries**; routing some **`HGETALL`** to **`R`** lowers **read** pressure on **`P`** but does **not** change how many **writes** **`P`** takes.


---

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

## 4. E2E Example — Nike Ad, User on ESPN

**Story:** Nike is running a campaign. A user opens ESPN on their phone. What happens.

---

```
BEFORE ANY REQUEST HAPPENS
──────────────────────────
Campaign Config Service    →  wrote Nike's targeting rules to Redis cache (config:campaigns)
                               Every Bidding Engine pod read it at boot and holds it in memory
                               (mobile, US, sports fans, max bid $3, budget $50K/day)
                               No DB call, no service call per request.

Budget Service             →  set budget:daily:camp-nike = 5000000 in Redis (Nike's $50K day)
                               Each Bidding Engine pod has a background thread
                               Every 100ms it reads Redis, computes its allowance locally
                               e.g. $50K remaining / 86400s / 400 pods × 0.1 = $0.014/pod
                               Pod holds that allowance in memory. No Redis call per bid.
```

---

```
ACT 1 — THE BID  (exchange is waiting, 20ms window)
────────────────────────────────────────────────────

AppNexus (exchange)
  │  "User on ESPN, mobile, US. Fill this ad slot. You have 80ms."
  ▼
API Bid Gateway Service
  │  Checks AppNexus rate limit → OK
  │  Forwards request
  ▼
Bidding Engine Service — Pre-filter
  │  Checks all 100 campaigns in memory
  │  97 campaigns don't match (wrong geo, wrong device, wrong size) → DROPPED instantly
  │  Nike + 2 others pass → proceed
  ▼
UserProfile Service — called by Bidding Engine Service (only network call for user data)
  │  Bidding Engine asks: "who is this user?"
  │  UserProfile looks up user in Aerospike
  │  Returns: sports fan, mobile, New York
  │  Nike needs "sports fan" → MATCH ✓
  │  Other 2 campaigns need "shopping" and "finance" → DROPPED
  │  Only Nike left
  ▼
Bidding Engine Service — checks in parallel (no extra service calls):
  │  FreqCap  →  direct Redis call: user has seen Nike ad 2 times today, max is 5 → OK ✓
  │  ML score →  user clicked recently → probability to click = high → bid = $2.61
  │  Budget   →  local allowance in memory: $0.014 remaining → OK ✓
  ▼
Bidding Engine Service
  │  Returns bid $2.61 to AppNexus
  │  Saves bid record to DynamoDB in background (won't block the response)
  ▼
AppNexus collects bids from all DSPs
  Our DSP: $2.61  ← winner
  Competitor A: $1.10
  Competitor B: $0.80
  Nike banner appears on ESPN. Total time: 18ms.
```

---

```
ACT 2 — AFTER THE AUCTION  (we already responded, exchange does its thing)
──────────────────────────────────────────────────────────────────────────

AppNexus
  │  "Our DSP won; impression shown"  (fires a pixel to us)
  ▼
Event Ingestion Service
  │  Checks: have we seen this event before? No → not a duplicate
  │  Drops event into Kafka
  │  Returns 200 OK immediately. Done.
  ▼
Kafka
  │  (holds the event, Attribution Service picks it up)
  ▼
Attribution Service
  │  Reads the event from Kafka
  │  Fetches the original bid record from DynamoDB (we saved it in Act 1)
  │  Updates user's click history counters → ML model gets smarter
  │  Writes to ClickHouse: Nike | this user | impression | $2.61 | ESPN
```

---

```
ACT 3 — TWO HOURS LATER
────────────────────────

User clicks the Nike ad.
AppNexus fires another pixel to us.

Event Ingestion Service  →  Kafka  →  Attribution Service
  Attribution Service finds the original bid in DynamoDB (still there, 8 day TTL)
  Updates click counters → ML knows this user type clicks Nike ads
  Writes to ClickHouse: Nike | this user | click | cost $2.61
```

---

```
WHENEVER NIKE'S MANAGER OPENS THEIR DASHBOARD
──────────────────────────────────────────────

Reporting API Service
  Reads from ClickHouse
  Returns: 12,400 impressions | 248 clicks | CTR 2% | avg CPC $1.82
  Completely separate from any bid. A slow query here affects zero bids.
```

---

### Every service in one line

| Service | Role in this story |
|---|---|
| **API Bid Gateway Service** | Received AppNexus request, checked rate limit, forwarded it |
| **Bidding Engine Service** | Ran the whole logic, returned $2.61 bid in 18ms |
| **UserProfile Service** | Told us this user is a sports fan on mobile |
| **Budget Service** | Set the Redis budget key at campaign start — Bidding Engine background thread does the 100ms flush |
| **FreqCap Service** | Owns the "max 5 ads/day" rule — check ran inline inside Bidding Engine Service |
| **ML Inference Service** | Already deployed model weights — the math ran inside Bidding Engine Service |
| **Event Ingestion Service** | Received "impression shown" pixel, deduplicated, sent to Kafka |
| **Attribution Service** | Joined the impression event to the original bid in DynamoDB, updated ML data |
| **Campaign Config Service** | Wrote Nike targeting to Redis cache — Bidding Engine pods read it at boot |
| **Reporting API Service** | Serves Nike's spend/clicks dashboard from ClickHouse |


---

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

## 6. Resilience — Failure Modes

| Dependency Fails | Bid Response | Revenue Impact | Data Loss | Recovery Time |
|---|---|---|---|---|
| Aerospike (single node) | Zero impact | None | None | 0s (RF=2) |
| Aerospike (full cluster) | No-bid | 100% loss | None | Minutes |
| UserProfile pods crash | Fallback: geo+device only | ~30% quality drop, bidding continues | None | < 15s (K8s) |
| Redis Budget | No-bid | 100% loss | Slight under-billing | < 30s (Multi-AZ) |
| Redis FreqCap | Bid-through | None | Counters reset | < 30s |
| Redis Feature Store | Bid at cold-start quality | ~20% degraded | 1h of counters | < 30s |
| DynamoDB Bid Context | Bid continues | None | Attribution gap only | AWS SLA 99.999% |
| Kafka | Bid continues | None | Events beyond buffer (10K) | RF=3: 0 on single broker |
| PostgreSQL | Bid continues (stale config) | None | None | < 60s (Multi-AZ) |
| ML Inference pods | Bid at hist_ctr quality | ~15% degraded | None | < 15s (K8s) |
| Budget reconciliation service | Regions frozen at last allocation | Possible regional underspend | None | < 15s (K8s) |


---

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

## 8. Budget System — Pacing Model

**The problem:** Nike has a $50,000 daily budget. 400 pods are bidding. How do we spend the budget smoothly over the day without overspending, and without every bid hitting a central counter?

**The answer:** Each pod gets a small spending allowance every 100ms. It spends from that allowance locally — no Redis call per bid. Every 100ms it reports what it spent and gets a new allowance.

---

### How pacing works

**Budget Service** seeds the daily budget in Redis (**cents**, TTL to midnight) when a campaign goes live or the advertiser changes budget in the UI. It does not run during a bid.

Each **Bidding Engine** pod runs a **background** step every **100 ms**: subtract what **that** pod spent from the shared Redis key (**`DECRBY`**), read what is left (**`GET`**), compute how much **this** pod may spend from memory in the next window (**allowance**), and store that in **RAM**. A live bid only looks at that in-memory allowance, so **no Redis on the hot path**.

**We implement `smooth` and `aggressive` per campaign** in PostgreSQL (`pacing_type` on `campaigns` — [11-data-model.md](11-data-model.md)). **Why:** some buyers want **even spend** through the day (brand, always-on); others want **delivery stacked early** (product drop, day-parted flight, “spend it while the audience is here”). Same **100 ms / Redis / local allowance** machinery — only the **time divisor** in the formula changes. Each pod reads that field per campaign and uses **`seconds_until_midnight`** (**`smooth`**) or **`300`** (**`aggressive`**, five-minute runway, larger refills). The Nike walkthrough below is **smooth** unless you say otherwise.

**Optional third mode — `daypart`:** hourly (or slot) **multipliers** that shape how much of **remaining** daily budget is available in each window — see **Third mode: dayparting** below.

**Allowance** — how many **cents** this pod may spend from **RAM** before the next **100 ms** refresh (same unit as **`remaining`** in Redis):

`allowance = remaining ÷ (time_divisor × active_pods × 0.1)` (0.1 = 100ms)

**In English:** split **what is left** across **how many seconds** you are pacing over and **how many pods** share the load; the result is a small per-pod slice. The **`× 0.1`** caps that slice so all pods flushing together do not hand out the whole budget at once.

**Worked example (smooth, cents):** **`GET`** returns **`3,145,000`** cents (**$31,450**). **36,000** seconds left in the UTC day, **400** pods, **`pacing_type = smooth`**.

`3_145_000 ÷ (36_000 × 400 × 0.1) ≈ 2.2` → about **2.2 cents** of headroom in **RAM** per pod for the **next 100 ms**.

That pod spent **150** cents in the window → **`DECRBY budget:daily:camp-001 150`** → **`GET`** again → recompute **allowance** from the new **remaining**.

**Aggressive:** same **remaining** and pods, **`time_divisor = 300`:** `3_145_000 ÷ (300 × 400 × 0.1) ≈ 262` cents per pod per **100 ms** (front-loaded vs **~2.2** cents smooth for this snapshot).

---

### Third mode: dayparting (`pacing_type = daypart`)

**Idea:** Instead of **even** spend across the **whole** day (**smooth**) or **front-loading** with a **short** runway (**aggressive**), define a **spend curve** — **multipliers per hour** (or **slot**) that control how much of the **daily** budget is **available** in each window. Advertisers with **known** audience patterns (commute, lunch, prime time) avoid burning budget during **dead** hours.

**Mechanics:** The **100 ms** flush and **`allowance = remaining ÷ (time_divisor × active_pods × 0.1)`** stay the same; **`time_divisor`** is **derived** from **remaining** budget **allocated to the current hour** using that hour’s **weight** in the curve (curve **normalized** so the **full** daily budget still paces correctly across the day). **Exact algebra** is an implementation detail; **no** new Redis cluster or service — **`daypart_schedule`** JSON lives on **`campaigns`**, **snapshotted** into **`config:campaigns`**, read from **RAM** like the other pacing fields ([10-dynamic-config.md](10-dynamic-config.md)).

**Trade-off:** Mid-day **curve** edits use the same **`config:invalidate`** **~1s** path as **other** **campaign** **changes**; worst case **~60s** safety poll if pub/sub is missed.

---

### How it works — Nike example

Nike has $50,000 for today. It's 2pm, 10 hours left, 400 pods running.

**Every 100ms, each pod:**

1. Reports to Redis what it spent for Nike in the last 100ms
2. Reads how much Nike has left — e.g. $31,450
3. Calculates its own allowance (same math as above): **`3,145,000` cents ÷ `(36,000 × 400 × 0.1)` ≈ `2.2` cents (~`$0.022`)** per pod per **100 ms** — if **`pacing_type = aggressive`**, use **`300`** instead of **`36,000`** inside the parentheses
4. Holds that allowance in memory and bids from it until the next **100 ms** pass refreshes it

Every live bid just checks the in-memory number. No Redis, no network.

---

### Self-correcting pacing

The formula uses *remaining* budget, not the original. So:

| Situation | Remaining at noon | Allowance per pod | Effect |
|---|---|---|---|
| On pace (50% spent) | $25,000 | $0.014 | Normal |
| Overspending (70% spent) | $15,000 | $0.0087 | Slows down |
| Underspending (30% spent) | $35,000 | $0.020 | Speeds up |

No controller needed. The math corrects itself automatically.

---

### When budget runs low

- **Below 5% remaining** — pod stops using the local allowance and checks Redis before every bid. Slows the pod down but prevents overspend.
- **Budget is done** — remaining hit zero; the Bidding Engine background thread sees it on the next 100ms read and triggers the same urgent reload path as pause (see [10-dynamic-config.md](10-dynamic-config.md)). All 400 pods drop Nike from pre-filtering within ~1 s. Budget Service is not involved. Zero more bids.

---

### Advertiser-level cap

Nike may run 10 campaigns. Each has its own budget, but Nike also has a total daily cap across all campaigns. Both are tracked in Redis. The same 100ms flush updates both. If Nike's total cap hits zero, all Nike campaigns are dropped — not just one.

---

### Worst-case overspend

All 400 pods could spend their full $0.022 allowance simultaneously before the next flush. That's $0.022 × 400 = **$8.80 overspend on a $50,000 budget = 0.018%.** The task explicitly allows slight over-delivery.


---

## 9. ML Inference — How We Meet the PDF Requirements

**Requirement 5.1 — logistic regression model for bid optimization**

The model runs inline inside Bidding Engine Service on every bid. It computes:
`P(click) = sigmoid(w · features)` → `bid price = P(click) × target_CPC`

It is a dot product — 8 multiplications and a sigmoid. Takes ~200ns. No separate service call.

---

**Requirement 5.2 — feature lookup (impressions/clicks in last 1min, 1h, 24h)**

Features are stored in **one Redis Hash per user** (fewer commands than five string keys):

| Hash key | Fields (all integer counters) |
|---|---|
| `feat:{user_id}` | `imp_1m`, `imp_1h`, `imp_24h`, `clk_1h`, `clk_24h` |

**Bid path:** `HGETALL feat:{user_id}` in the same **pipeline** as FreqCap `INCR` → **2 Redis commands**, one round trip, ~1ms.

**Write path:** Attribution uses **`HINCRBY`** on the fields that change for each confirmed impression/click (and refreshes **`EXPIRE`** on the hash as needed). Rolling-window semantics stay in Attribution logic (same five signals as before).

---

**Concrete example — user opens ESPN on mobile, US, Nike ad slot**

```
Step 1 — `HGETALL feat:{user_id}` in pipeline with FreqCap (~1ms)

  impressions last 1 min:    1
  impressions last 1 hour:   4
  impressions last 24 hours: 12
  clicks last 1 hour:        1
  clicks last 24 hours:      2

Step 2 — apply the multipliers (loaded from Redis at boot, live in memory)

  1  × 0.5  =  0.5
  4  × 0.3  =  1.2
  12 × 0.1  =  1.2
  1  × 2.3  =  2.3   ← clicked in last hour, strong signal
  2  × 1.1  =  2.2
  base      = -2.5
  ──────────────────
  total     =  4.9

Step 3 — sigmoid(4.9) = 0.93 → 93% chance this user clicks

Step 4 — bid = 0.93 × $3.00 (Nike's target CPC) = $2.79
```

Same user but zero clicks today:
```
  clicks: 0 × 2.3 = 0,  0 × 1.1 = 0
  total = 1.2 - 2.5 = -1.3
  sigmoid(-1.3) = 0.21 → bid = 0.21 × $3.00 = $0.63
```

We still bid — just much less. The model self-adjusts based on user behaviour.

---

**Requirement 5.3 — feature lookup + inference must complete within latency budget**

| Step | Time | How |
|---|---|---|
| Feature lookup (Redis pipeline) | ~1ms | Runs in parallel with UserProfile gRPC call |
| Logistic regression math | ~200ns | Inline in Bidding Engine Service |
| Total for ML | ~1ms wall time | Parallel with UserProfile, not sequential |

Serial path is 14ms total. ML adds zero extra time — it runs inside the same 8ms parallel window.

**Fallback if Redis is slow:** use `hist_ctr` from campaign config (already in memory). Bid quality degrades but latency is preserved.

---

**Model deployment**

Model weights live in Redis (`model:weights:current`). Every Bidding Engine pod loads them at boot and polls for updates every 60s — hot-swap, zero pod restarts.

**Canary:** new model goes to 10% of pods first. After 24h, compare CTR/CPC. Promote if better, rollback if worse.


---

## 10. Dynamic Configuration

**Campaign path (normal):** Advertiser clicks Save → **PostgreSQL** updates → **Campaign Config Service** picks it up on its **~60s** poll → **`SET config:campaigns`** in Redis → **immediately `PUBLISH` Redis pub/sub `config:invalidate`** → every **Bidding Engine** pod **reloads from Redis within ~1 second** (same channel as urgent admin actions).

**Why publish after every successful `SET`:** without it, each pod could keep **stale in-memory campaigns for up to ~60s** until its **next** periodic `GET`. **Invalidate + reload** makes **Redis the source of truth** visible to all pods **right after** the snapshot is written.

**Safety net:** each Bidding Engine pod **still `GET`s `config:campaigns` on a ~**60s** timer (and at boot) so a pod that **missed** a pub/sub message (reconnect, network blip) **eventually** converges.

**Budget changes → fresh `config:campaigns` without waiting for the ~60s poll:** after **Budget Service** commits **PostgreSQL** and updates **`budget:daily:*`** on **Budget Redis**, it **`PUBLISH`es `campaign-config:refresh`** on the **same Redis deployment** where **`config:campaigns`** lives (**FreqCap + Feature** cluster in [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md)) — pub/sub does **not** cross clusters, so Budget needs a **second client** (or **TLS proxy**) to that cluster for **this one channel**, or you use **SQS/Kafka** instead. Payload can include `campaign_id` (optional). **Only Campaign Config** subscribes to **`campaign-config:refresh`**; on message it runs the **same** snapshot build as the timer (**`SELECT` all campaigns → `SET config:campaigns` → `PUBLISH config:invalidate`**). **Bidding Engine** does **not** subscribe to **`campaign-config:refresh`** — only to **`config:invalidate`**. This keeps **Campaign Config** the **sole** writer of **`config:campaigns`** while **Budget** does not duplicate blob logic.

**Urgent changes** (campaign paused, **budget is done**) that must land **before** the next Campaign Config poll: **Admin API** may **`PUBLISH` `config:invalidate`** directly after updating Postgres / Budget, or rely on **`campaign-config:refresh`** if Campaign Config runs first — **idempotent** reloads are safe. When a pod’s **100ms** flush sees **zero** remaining budget, it uses the **same** **`config:invalidate`** channel — see [08-budget-pacing.md](08-budget-pacing.md).

**Pub/sub reliability:** Redis pub/sub **drops** messages if the subscriber is down — the **~60s** poll + safety **GET** still converge; for **stronger** delivery, use **Redis Streams** or **SQS** for **`campaign-config:refresh`** in production hardening.

**Why Redis, not direct gRPC to 400 pods:** if **Campaign Config Service** crashes, pods still read the **last** value from Redis; **invalidate** is best-effort fan-out. **400** concurrent `GET`s after an invalidate is trivial load.


---

## 11. Data Model

Structure + **exact example payloads** (literals you can point at in an interview). Behavior: [03-services-and-protocols.md](03-services-and-protocols.md), [12-service-responsibilities.md](12-service-responsibilities.md).

---

### Stores overview — PostgreSQL, Redis, DynamoDB, Aerospike, ClickHouse

| Store | What lives here (this design) | Access pattern |
|--------|-------------------------------|----------------|
| **PostgreSQL** | **Transactional config:** `campaigns`, `creatives`, `advertisers`, frequency-cap **rules** — source of truth for trafficking and admin edits | **SQL**, **ACID**, migrations, joins, rare writes; **not** on the **per-bid** hot path at 20M RPS ([10-dynamic-config.md](10-dynamic-config.md)) |
| **Redis** | **Working state:** budgets, freq-cap counters, ML feature hashes, `config:campaigns` blob, model weights | Sub-ms **string/hash** ops; **decouples** bidders from Postgres |
| **DynamoDB** | **`bid_context`** only — one **item per bid_id**, JSON blob, **TTL** expiry ([07-design-decisions.md](07-design-decisions.md)) | **Key-value** `PutItem` after bid, **`GetItem`** days later in Attribution; **no** relational model here |
| **Aerospike** | **User profiles** — segments / audience keyed by `user_id` | **Huge** keyspace, **read-heavy** point lookups on the **eligible** bid path (UserProfile → Bidding Engine) |
| **ClickHouse** | **Attributed facts** — impressions, clicks, conversions for reporting + ML training scans | **Append** + **OLAP** aggregates (CTR, spend); async from Attribution |

**PostgreSQL in one line:** it is the **relational brain** for **who is allowed to spend what** and **what creatives exist**; everything else is **either cache** (Redis), **fleeting bid facts** (DynamoDB), **profiles at scale** (Aerospike), or **analytical history** (ClickHouse).

---

### Why not put PostgreSQL tables in DynamoDB (or replace Dynamo with Postgres) for the same job?

**They are not interchangeable copies of the same data.**

- **Campaign / advertiser / cap rows in PostgreSQL** need **multi-table consistency**, **operability** (humans run SQL), and **predictable migrations**. Mirroring those tables **into DynamoDB as the second source of truth** doubles write paths, complicates **sync**, and loses **ad-hoc JOINs** unless you denormalize everything into items — doable, but you pay **engineering tax** and still often keep **RDS** for admin UIs anyway. This design uses **one** authority: **Postgres**, then **pushes snapshots** to Redis (`config:campaigns`), not **DynamoDB for config**.

- **`bid_context` in DynamoDB** is **not** a normalized copy of `campaigns`. It is a **high-volume, short-lived, append-only fact** per auction: one **partition key** (`bid_id`), optional **TTL**, **no foreign keys** to “rows” — Attribution only needs **“given `bid_id`, return the blob.”** Running that as **millions of wide rows per day** in **PostgreSQL** would inflate **OLTP** size, **VACUUM** churn, and **DELETE/TTL** **jobs**; Dynamo’s **native TTL** and **regional key-value scale** match **write rate + discard** without turning OLTP into a log table.

- **Vice versa — store only `bid_context` in Postgres, drop Dynamo:** Reasonable at **small** scale; at **this** design’s **bid rate + retention window**, dedicated **key-value + TTL** storage is simpler ops than growing a **single** Postgres with **hot inserts** and **range deletes** for expired bids.

- **Vice versa — campaigns only in DynamoDB, drop Postgres:** Possible (single-table or multi-table design in Dynamo), but you reimplement **constraints**, **migrations**, and **reporting ergonomics** that **RDS** gives for **free-ish**; teams usually keep **Relational DB = config**, **KV/OLAP = specialized workloads** as here.

**Interview line:** *Postgres is for **config truth** and **SQL ops**; Dynamo is for **ephemeral bid records** keyed by `bid_id` with **TTL** — different **axes** (relational vs high-cardinality KV), not a 1:1 migration.*

---

### PostgreSQL — `campaigns` (one row)

| Column | Description |
|--------|-------------|
| `campaign_id` | PK string |
| `advertiser_id` | FK |
| `name`, `status` | human + `active` / `paused` / `exhausted` |
| `daily_budget` | cents |
| `target_cpc` | cents |
| `hist_ctr` | float |
| `geo_targets`, `device_targets`, `ad_sizes` | JSON / array columns |
| `segments` | required segment tags |
| `exclude_exch` | blocklist |
| `pacing_type` | `smooth` / `aggressive` / `daypart` (optional third — [08-budget-pacing.md](08-budget-pacing.md)) |
| `daypart_schedule` | optional JSON — hour/slot **multipliers** when `pacing_type = daypart` |
| `updated_at` | timestamp |

**EXACT example row (values as stored in SQL):**

```text
campaign_id:     camp-001
advertiser_id:   adv-nike
name:            Nike Summer 2026
status:          active
daily_budget:    5000000
target_cpc:      300
hist_ctr:        0.035
geo_targets:     ["US","CA","UK"]
device_targets:  ["mobile","desktop"]
ad_sizes:        ["300x250","728x90"]
segments:        ["sports","running"]
exclude_exch:    ["rubicon"]
pacing_type:     smooth
updated_at:      2026-04-13 14:00:00+00
```

**What it does:** Truth for **rules + budgets as configured**. **Why:** relational edits; loaded to Redis/RAM, not queried per bid on SQL.

---

### PostgreSQL — `creatives` (one row)

**EXACT example row:**

```text
creative_id:   cr-001
campaign_id:   camp-001
ad_size:       300x250
creative_url:  https://cdn.example.com/nike-300x250.jpg
hist_ctr:      0.041
status:        active
```

**What it does:** Creatives for size match + rank. **Why:** normalized from `campaigns`.

---

### PostgreSQL — `advertisers` (one row)

**EXACT example row:**

```text
advertiser_id:  adv-nike
name:           Nike Inc.
timezone:       America/New_York
daily_cap:      50000000
```

(`daily_cap` **50000000** cents = **$500,000.00** advertiser-wide daily cap in this example.)

**What it does:** Advertiser-level cap. **Why:** mirrored to Redis `budget:daily:adv-nike`.

---

### Redis — `budget:daily:{campaign_id}` (string, integer cents)

**Key:** `budget:daily:camp-001`  
**EXACT value stored in Redis (STRING):** `3145000`  
**TTL:** midnight reset (e.g. `86400` or calculated seconds to UTC midnight — whatever Budget Service sets).

**What it does:** Remaining daily budget for that campaign. **Why:** `DECRBY` / `GET` on flush; no per-bid read.

---

### Redis — `budget:regional:{region}:{campaign_id}`

**Key:** `budget:regional:us-east:camp-001`  
**EXACT value (STRING cents):** `1258000`

**What it does:** Regional slice remaining. **Why:** multi-region pacing ([05-capacity-20m-rps.md](05-capacity-20m-rps.md)).

---

### Redis — `budget:daily:adv-{advertiser_id}` (advertiser cap)

**Key:** `budget:daily:adv-nike`  
**EXACT value (STRING cents):** `48230000`

**What it does:** Remaining **advertiser** daily cap. **Why:** same flush loop `DECRBY`s spend across all Nike campaigns.

---

### Redis — in-process allowance (NOT a Redis key)

**EXACT example (float dollars in RAM on one pod — or use cents everywhere in code):** `0.0218` USD headroom until next 100 ms refresh for `camp-001` on `pod-be-042`.  
(Your code may store **218** hundredths of a cent — pick **one unit** and stick to it; [08-budget-pacing.md](08-budget-pacing.md).)

**What it does:** Local spend cap between Redis flushes. **Why:** zero Redis on hot bid path.

---

### Redis — `freqcap:{user_id}:{campaign_id}`

**Key:** `freqcap:uid-8a2f:camp-001`  
**EXACT value (STRING int):** `3`  
**TTL:** `86400` (typical “reset daily”).

**What it does:** Times user saw this campaign today. **Why:** `INCR` in pipeline with ML read.

---

### Redis — `feat:{user_id}` (hash)

**Key:** `feat:uid-8a2f`  
**EXACT fields + values (HASH):**

```text
imp_1m:    1
imp_1h:    4
imp_24h:   12
clk_1h:    1
clk_24h:   2
```

**What it does:** ML counters for bid path. **Why:** `HGETALL` + `INCR` freq in one round trip.

---

### Redis — `dedup:{bid_id}:{event_type}`

**Key:** `dedup:abc-123:impression`  
**EXACT value after successful SET (STRING):** `1`  
**TTL:** `172800`

**Commands:** `SETNX dedup:abc-123:impression` → `1` first time, `0` duplicate.

**What it does:** Drop duplicate exchange posts. **Why:** retries.

---

### Redis — `config:campaigns` (one blob; truncated EXACT shape)

Campaign Config Service writes **one serialized snapshot**. **EXACT start of value (STRING)** — JSON string in Redis:

```json
[{"campaign_id":"camp-001","advertiser_id":"adv-nike","status":"active","daily_budget":5000000,"target_cpc":300,"segments":["sports","running"],"geo_targets":["US","CA","UK"],"device_targets":["mobile","desktop"],"ad_sizes":["300x250","728x90"],"exclude_exch":["rubicon"],"pacing_type":"smooth"}]
```

(Real blob = **array of all campaigns**; one object shown.)

**What it does:** Hot reload without Postgres on bid — after each **`SET`**, Campaign Config **`PUBLISH`es `config:invalidate`** so pods reload **~1s** ( **`~60s` `GET`** is safety net). **Budget Service** triggers **`campaign-config:refresh`** after budget writes so Campaign Config **rebuilds** this blob **without** waiting for the next poll. **Why:** [10-dynamic-config.md](10-dynamic-config.md).

---

### Redis — `model:weights:current` (example shape)

**Key:** `model:weights:current`  
**EXACT example (STRING JSON — illustrative numbers):**

```json
{"version":42,"w":[0.12,-0.05,0.33,0.01,0.08,0.02,0.15,-0.11],"bias":-2.5,"norm":{"imp_1m":{"mean":2.1,"std":1.4}}}
```

**What it does:** Weights for inline dot product. **Why:** ML Inference pushes; pods hot-reload.

---

### DynamoDB — table `bid_context` (one item)

**Partition key:** `bid_id` (string)  
**TTL attribute:** `expires_at` (Number, Unix seconds)

**EXACT example item (JSON as stored):**

```json
{
  "bid_id": "abc-123",
  "campaign_id": "camp-001",
  "advertiser_id": "adv-nike",
  "user_id": "uid-8a2f",
  "exchange_id": "appnexus",
  "bid_price": 261,
  "clearing_price": null,
  "click_prob": 0.87,
  "creative_id": "cr-001",
  "creative_url": "https://cdn.example.com/nike-300x250.jpg",
  "geo": "US",
  "device": "mobile",
  "page_url": "https://espn.com/nfl",
  "bid_at": "2026-04-13T14:30:22Z",
  "expires_at": 1745280622
}
```

**What it does:** Join later events to bid. **Why:** TTL + write volume.

---

### Aerospike — user profile (one record)

**Primary key in Aerospike:** `uid-8a2f` (same as `user_id`)

**EXACT example record (as JSON view of bins — your bin names may differ):**

```json
{
  "user_id": "uid-8a2f",
  "segments": ["sports", "running", "outdoor"],
  "segment_version": 17,
  "last_updated": "2026-04-12T08:00:00Z"
}
```

**What it does:** Audience for **UserProfile** → **Bidding Engine**. **Why:** huge keyspace, read-heavy, off-bid writes from ingestion.

**Who writes:** **Primary:** **User Profile Ingestion Service** (**Kafka** → **UPSERT**) — **[§21](21-user-profile-ingestion.md)**. **Bidding Engine** / **UserProfile** **read only**.

---

### ClickHouse — table `attributed_events` (one row)

**EXACT example row (column → value):**

```text
event_id:        7f3a2b1c-9d0e-4a1b-8c2d-6e5f4a3b2c1d
bid_id:          abc-123
event_type:      click
campaign_id:     camp-001
advertiser_id:   adv-nike
user_id:         uid-8a2f
exchange_id:     appnexus
bid_price:       261
clearing_price:  110
geo:             US
device:          mobile
page_url:        https://espn.com/nfl
event_at:        2026-04-13 16:45:00
bid_at:          2026-04-13 14:30:22
```

**What it does:** Facts for reporting + ML. **Why:** OLAP scans.


---

## 12. Service Responsibilities

Services grouped by when they fire in the lifecycle of a single bid request.

**Why some services have no “Phase 1–5” block:** anything that **never** runs during ingress, the hot bid, the webhook, attribution, or reporting is folded into **Phase 0** (background / admin). **FreqCap Service** is one of those: only **Bidding Engine** touches caps on the clock ([03-services-and-protocols.md](03-services-and-protocols.md)).

---

### Phase 0 — Before Any Request (Startup & Background)

**Campaign Config Service**
- Polls PostgreSQL every 60s and reads all campaign data
- **`SUBSCRIBE`s** to Redis pub/sub **`campaign-config:refresh`** — when **Budget Service** publishes after a budget change, runs an **immediate** full snapshot (**same** as poll): **`SET config:campaigns`** → **`PUBLISH config:invalidate`** (see [10-dynamic-config.md](10-dynamic-config.md))
- **`SET`s** the full campaign list to Redis **`config:campaigns`**, then **`PUBLISH`es `config:invalidate`** on **every** successful write (timer **or** refresh-triggered)
- All 400 Bidding Engine pods **subscribe** to **`config:invalidate`** only (not **`campaign-config:refresh`**) and **also** **`GET`** on a **~60s** timer as a safety net — never gRPC to this service directly
- If an urgent change is needed (campaign paused, **budget is done**), the Admin API publishes a signal to Redis pub/sub and all pods reload immediately from Redis
- If this service crashes, Redis still holds the last valid config and pods keep running unaffected

**Budget Service**
- Creates a Redis budget key for each campaign and advertiser when they go live
- Resets all budget keys to their new daily values at midnight
- Does NOT poll for exhaustion — the Bidding Engine background thread already reads Redis every 100ms and detects zero itself
- When an advertiser saves a new budget in the UI, the Admin API calls Budget Service via **gRPC** — Budget Service updates **PostgreSQL** and **`budget:daily:*`** Redis keys, then **`PUBLISH`es `campaign-config:refresh`** so **Campaign Config** immediately rebuilds **`config:campaigns`** (new **`daily_budget`** in the blob) + **`config:invalidate`** — see [10-dynamic-config.md](10-dynamic-config.md)
- Never communicates with Bidding Engine pods directly — Redis is the only shared state

**FreqCap Service**
- Persists frequency-cap **policy** in **PostgreSQL** (source of truth: e.g. max impressions per user per campaign per time window)
- Exposes **gRPC** for **Admin API** / ops to **create, update, or delete** rules when advertisers change caps — **never** per bid
- Does **not** enforce caps, hold counters, or sit on the hot path (no Redis, no `INCR`, no bidder traffic) — **Bidding Engine** applies replicated limits in **Phase 2**; see [03-services-and-protocols.md](03-services-and-protocols.md).

**ML Inference Service**
- Runs on a scheduled cron job (e.g. nightly) or when triggered manually by the data team
- Reads the last 7 days of attributed events from ClickHouse
- Trains a new logistic regression model and produces updated feature weights
- Calculates normalization constants (mean and standard deviation per feature)
- Writes the new model weights to Redis
- Deploys to 10% of pods first — if metrics improve after 24h, promotes to all pods; otherwise rolls back

---

### Phase 1 — Request Arrives

**API Bid Gateway Service**
- Receives every incoming bid request from every ad exchange over **OpenRTB HTTP/2** (SSP contract)
- Enforces per-SSP rate limits (AppNexus, Google AdX, OpenX each get their own limit) — rejects excess traffic with HTTP 429
- Terminates TLS so no internal service ever handles encryption
- Validates that the request is a valid OpenRTB JSON structure
- Forwards to one Bidding Engine pod via **gRPC**; maps **gRPC** bid response back to **OpenRTB HTTP/2** for the exchange

---

### Phase 2 — Bid Decision (Hot Path, 20ms budget)

**Bidding Engine Service**

On every live bid:
- **Pre-filter (same as §3 step 1):** walks **every** campaign row in local memory against **this** request’s geo, device, ad size, status, exchange exclusions. Rows that fail are skipped for this request only. **~97% of *requests* leave here with no-bid** (no row survived); that is **not** “keep 3 random campaigns every time” — zero network calls
- Campaign list: **reload from Redis on `config:invalidate`** (~**1s**) after Campaign Config **`SET`s** a new snapshot; **~60s** **`GET`** safety poll if a message is missed. Urgent **Admin** paths also publish **`config:invalidate`**. See [10-dynamic-config.md](10-dynamic-config.md).
- For **~3% of requests** (at least one campaign survived pre-filter), calls UserProfile Service in parallel with a Redis pipeline call
- The Redis pipeline performs a FreqCap increment and **`HGETALL feat:{user}`** (five counters in one hash) in one round trip — **2 commands**
- Drops any campaign where the frequency cap is exceeded
- Checks the local in-memory budget allowance — zero network
- Scores each surviving campaign using logistic regression inline: `P(click) × target_CPC`
- Picks the campaign with the highest score (internal selection, not an auction)
- Selects the best creative for that campaign by matching ad size then ranking by historical CTR
- Returns one bid response (price + creative URL) to the **Gateway** as **gRPC**; Gateway responds **OpenRTB** to the exchange
- Saves the full bid context to DynamoDB asynchronously — never blocks the response

Every 100ms in the background (same process, never blocks a live bid):
- Flushes what this pod spent to Redis for each campaign and advertiser
- Reads back remaining budget from Redis
- Computes the next spending allowance: `remaining ÷ (time_divisor × active_pods × 0.1)` — **smooth:** `seconds_until_midnight`; **aggressive:** `300`; **daypart:** `time_divisor` from **hour slice** + **`daypart_schedule`** — [08-budget-pacing.md](08-budget-pacing.md)
- Stores that allowance in local memory for live bids to use
- **Budget is done** (remaining hit zero): next flush triggers urgent reload — all pods drop that campaign within ~1 s

**UserProfile Service**
- Receives a user lookup request from the Bidding Engine via gRPC (includes **`user_id`** from the bid request; **geo** and **device** for this impression are **already** on the OpenRTB payload — **not** read from Aerospike)
- Loads **interest segments** (and related profile bins) from **Aerospike** by **`user_id`** — that is the only Aerospike read here
- Returns a structured protobuf response to the Bidding Engine
- ~80% of calls are served from the Bidding Engine's own local LRU cache (5-minute TTL) — only cache misses reach this service

---

### Phase 3 — After Auction (Exchange fires win notification)

**Event Ingestion Service**
- Public **HTTP POST** webhooks from exchanges terminate at an **edge** (sidecar / Envoy / grpc-gateway) that calls the **gRPC** ingestion handler
- Checks Redis to see if this exact event was already received — drops duplicates
- Publishes new events to Kafka; edge returns **HTTP 200** to the SSP
- Does not look up bid context, does not update counters — receives, deduplicates, enqueues only

---

### Phase 4 — Attribution & Learning Loop

**Attribution Service**
- Reads events from Kafka
- Looks up the original bid context in DynamoDB using the bid_id from the event
- Updates ML feature counters in Redis for that user (impression and click counts per time window)
- Writes the complete attributed event to ClickHouse for reporting and ML retraining
- This is what closes the loop: the next bid for the same user uses updated features, making the model smarter over time

---

### Phase 4b — Audience store (async, not bid clock)

**User Profile Ingestion Service** ([§21](21-user-profile-ingestion.md))

- **Kafka** consumer on **`user-profile-events`** (DMP, CDP, pixel-derived enrichment, offline pipelines).
- **Aerospike** **UPSERT** by **`user_id`**: **`segments`**, **`segment_version`**, **`last_updated`** — **primary** writer for **interest segments** used by **UserProfile** on the **~3%** path.
- **Bidding Engine** and **UserProfile** **never** write here; **Attribution** remains focused on **Redis `feat:`** + **ClickHouse** (optional **segment** signals may still **fan in** via **Kafka** or **batch**).

---

### Phase 5 — Visibility

**Reporting API Service**
- **gRPC** service; browser hits **grpc-web** / **Connect** / a **BFF** that speaks **gRPC** to this service
- Queries ClickHouse for impressions, clicks, spend, CTR, and avg CPC
- Returns aggregated metrics per campaign, advertiser, or date range
- Has zero connection to the bid path — a slow query here cannot affect a single bid

---

### One-Line Role Per Service

| Service | Role |
|---|---|
| **API Bid Gateway Service** | traffic cop — lets valid requests in, blocks the rest |
| **Bidding Engine Service** | decision maker — filters, scores, selects, responds |
| **UserProfile Service** | data provider — who is this user? |
| **Budget Service** | key manager — owns budget Redis keys and exhaustion signals |
| **FreqCap Service** | rule store — owns cap rules, check runs inline in Bidding Engine Service |
| **ML Inference Service** | learning system — keeps the model weights fresh |
| **Event Ingestion Service** | data collector — captures what happened after the bid |
| **Attribution Service** | learning loop — connects outcomes back to decisions |
| **User Profile Ingestion Service** | audience writer — **Kafka** → **Aerospike** **UPSERT** (**segments**); **not** on bid path ([§21](21-user-profile-ingestion.md)) |
| **Campaign Config Service** | config manager — keeps all pods in sync with advertiser rules |
| **Reporting API Service** | visibility — shows advertisers what their money bought (**gRPC**; UI via grpc-web / BFF) |
| **Admin API** | ops UI — **gRPC** to **Budget**; Redis pub/sub for urgent invalidations |

---

> **Interview Q: "Bidding Engine does too much — should you split it?"**
> Everything that justified a service boundary already has one (UserProfile, Budget, ML training). What's left is in-memory math and direct store calls. Any network hop costs 1–2ms and we only have 20ms. If bid strategies ever became complex (CPC/CPM/CPA/ROAS A/B tests), we'd extract a Scoring Strategy Service.

---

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

---

## 14. Services inventory

### DSP microservices (runtime)

**East-west RPC:** **gRPC + protobuf** between services. **North-south:** **OpenRTB HTTP/2** and exchange **HTTP POST** webhooks only at the **edge** (see [03-services-and-protocols.md](03-services-and-protocols.md)).

| # | Service |
|---|---------|
| 1 | API Bid Gateway |
| 2 | Bidding Engine |
| 3 | UserProfile |
| 4 | Budget |
| 5 | FreqCap |
| 6 | ML Inference |
| 7 | Event Ingestion |
| 8 | Attribution |
| 9 | Campaign Config |
| 10 | Reporting API |
| 11 | Admin API |
| 12 | User Profile Ingestion |

### Data / messaging

| System | Where it runs (design) |
|--------|-------------------------|
| PostgreSQL | RDS |
| Redis (budget, freq cap + ML features, config cache, dedup, weights) | ElastiCache — [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md) |
| Bid context (`bid:{uuid}`) | DynamoDB |
| User profiles | Aerospike on EC2 |
| Attribution events | Kafka on EC2 **or** MSK |
| Analytics / reporting | ClickHouse on EC2 |
| Creative files + CDN URL | S3 + CloudFront |
| ClickHouse cold / logs (optional) | S3 |

### AWS primitives (non-app)

| Item |
|------|
| EC2 / EKS workers |
| ALB / NLB |
| ACM |
| NAT Gateway |
| CloudWatch |
| Secrets Manager (optional) |
| Lambda + API Gateway (optional Admin API) |

### Not used

| Task example | This design |
|----------------|-------------|
| Kinesis | Kafka (or MSK), ~62k events/s |

---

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

---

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

---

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

## 19. Bid price — `P(click) × target_CPC`

**Where the formula comes from:** [09-ml-inference.md](09-ml-inference.md) (PDF §5.1–5.2). **Hot-path context:** [18-hot-path-interview.md](18-hot-path-interview.md).

---

### The formula (one line)

**`bid_price = P(click) × target_CPC`**

- **`P(click)`** — probability in **\[0, 1\]** from **inline logistic regression** in **Bidding Engine** (`sigmoid(w · features)`). **~200ns** — no ML microservice on the clock.
- **`target_CPC`** — advertiser’s **target cost per click** for **this campaign**, from **trafficking** (stored per campaign, read from **in-memory** config).

---

### `target_CPC` — where it lives

| Field | Meaning |
|--------|--------|
| **Campaign economics** | “How much we’re willing to **pay per click** (in expectation)” — scales the bid. |
| **PostgreSQL** | `campaigns.target_cpc` in **cents** in [11-data-model.md](11-data-model.md) (example: **300** = **$3.00**). |
| **Bidding Engine** | Same value inside **`config:campaigns`** / parsed campaign row in **RAM** — **no SQL** per bid. |

---

### `P(click)` — where it comes from

| Piece | Source |
|--------|--------|
| **Model** | **Logistic regression:** **`P(click) = sigmoid(w · x)`** |
| **Weights `w`** | Redis **`model:weights:current`** — trained **offline** by **ML Inference Service**, loaded into **Bidding Engine** process memory (hot reload on schedule / deploy). |
| **Features `x`** | Redis **`feat:{user_id}`** — **`HGETALL`** in the **same** round trip as FreqCap (**[09](09-ml-inference.md)**): `imp_1m`, `imp_1h`, `imp_24h`, `clk_1h`, `clk_24h`, plus **normalization** (`norm` in weights JSON). |
| **Who computes** | **Only Bidding Engine** — dot product + sigmoid **inline**. |

---

### How the engine calculates it (steps)

1. After **pre-filter**, **freq cap**, and **budget allowance** checks, for each **surviving** campaign you have **`target_cpc`** from the campaign row in RAM.
2. **`HGETALL feat:{user}`** (with FreqCap in one pipeline) → build **feature vector** → apply **`w`** and **`norm`** from **`model:weights`** in memory.
3. **`logit = w · x`**, then **`P(click) = 1 / (1 + exp(-logit))`** (sigmoid).
4. **`bid_price = P(click) × target_cpc`** with **one consistent unit system** (cents vs dollars — pick one in code; the **worked example** in §9 uses dollars for readability).

---

### Worked example (from §9)

**`target_cpc` = $3.00** (Nike). Features + weights produce **logit** such that **`sigmoid → 0.93`**.

**`bid = 0.93 × $3.00 = $2.79`**

Same user, no recent clicks → lower **`P(click)`** → lower bid (e.g. **$0.63** in the doc’s second table).

---

### Interview one-liner

**“`target_cpc` is from the **campaign** row in RAM; **`P(click)`** is **sigmoid(weights · Redis feature hash)** loaded with **`model:weights`** — we multiply to get a price aligned with **pay-per-expected-click**.”**


---

## 20. Interview FAQ — short answers

**Use with:** [18-hot-path-interview.md](18-hot-path-interview.md), [19-p-click-and-target-cpc.md](19-p-click-and-target-cpc.md), [03-services-and-protocols.md](03-services-and-protocols.md), [05-capacity-20m-rps.md](05-capacity-20m-rps.md), [06-resilience.md](06-resilience.md), [10-dynamic-config.md](10-dynamic-config.md), [13-aws-cost-efficiency.md](13-aws-cost-efficiency.md), [16-infra-cost-worksheet.md](16-infra-cost-worksheet.md), [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md).

---

### PDF — **Cost Efficiency** (manageable AWS cost)

**Q:** The brief asks to keep AWS costs manageable — **efficient instance types**, **storage tiers**. Do we answer that?

**A:** **Yes.** **[§13](13-aws-cost-efficiency.md)** is **explicitly** for that **PDF** line: **Graviton** **`c7g`/`r7g`** (lower **$/vCPU** on stateless compute); **memory / IOPS**-appropriate **Redis**, **Aerospike**, **ClickHouse** SKUs; **DynamoDB + TTL** for **`bid_context`** instead of **8-day** blobs in **Redis RAM** ([07](07-design-decisions.md)); **Kafka** sized to **~62k events/s**, not **20M** bids; **NLB zonal routing** so **cross-AZ transfer** does not dominate; **ballpark** **$/mo** plus **[§16](16-infra-cost-worksheet.md)** rollup. Figures are **order-of-magnitude** — **AWS Pricing Calculator** for real quotes.

---

### Hot path — **PostgreSQL** or **SQL per bid**?

**Q:** Do we query Postgres on every bid?

**A:** **No.** Campaign rows are **snapshotted** into **`config:campaigns`** in Redis; the engine **pre-filters in RAM**. Postgres is the **editor** truth, not the **request** path ([03](03-services-and-protocols.md), [10](10-dynamic-config.md), [18](18-hot-path-interview.md)).

---

### Hot path — **DynamoDB** on every bid?

**Q:** Does every bid block on DynamoDB?

**A:** **No.** **PutItem** **bid context** is **async** (fire-and-forget). Attribution **reads** happen **later** at Kafka scale — not on the bid deadline ([18](18-hot-path-interview.md), [11](11-data-model.md)).

---

### **~97% no-bid** — what does that mean?

**Q:** Why do you say most requests are no-bid?

**A:** **Pre-filter** in **RAM** (geo, device, size, status, …) drops **~97%** before **UserProfile** + **Redis**; only **~3%** take the expensive path ([03](03-services-and-protocols.md), [18](18-hot-path-interview.md)).

---

### **UserProfile** — why **Aerospike**?

**Q:** Why not Redis or Postgres for `user_id` → segments?

**A:** **Segments** by **`user_id`** at **billions-of-keys** scale — **read-heavy** point lookups on the **eligible ~3%** path, **sub-ms**. **Redis** here holds **freq caps + ML features + config**, not the **full audience** graph. **Aerospike** is built for that **KV profile** workload (**NVMe**, scale-out) ([03](03-services-and-protocols.md), [11](11-data-model.md)).

---

### **Aerospike** vs **DynamoDB** for `user_id` → segments?

**Q:** Dynamo is also key-value — why not Dynamo for profiles?

**A:** **DynamoDB** can **`GetItem`** by **`user_id`** — **same KV** pattern. **Aerospike** is not “the only KV that works”; **this** design uses it for **audience** data because it is tuned for **predictable sub-ms** reads at **sustained** **high QPS** on **NVMe** nodes you **size for capacity** ([13](13-aws-cost-efficiency.md)). **Dynamo** at **hundreds of thousands** of **reads/s** is **valid** too — you **provision RCU** (or **DAX**), watch **P99**, and **model $** (on-demand can sting at that read rate). **Here** **Dynamo** is **already** the **`bid_context`** store (**TTL**, **async**); **profiles** are **split out** as a **different** **long-lived** **KV** **with** **different** **read** **shape** — **pick** **Aerospike** **vs** **Dynamo** **on** **latency**, **$,** **ops** **preference**, **not** **because** **Dynamo** **isn’t** **key-value**.

---

### **ClickHouse** — why?

**Q:** Why ClickHouse for reporting and ML training reads?

**A:** **Attribution** appends impression/click **facts** (async). **Reporting** needs fast **OLAP** aggregates (CTR, spend, time ranges); **ML Inference** scans **history** to **retrain** weights. **Columnar ClickHouse** matches **append + analytics + batch reads**; **Postgres** stays **OLTP** for campaigns. **Off** the bid deadline ([03](03-services-and-protocols.md), [11](11-data-model.md), [12](12-service-responsibilities.md)).

---

### **Auction** — who wins? **Second price**?

**Q:** Does the DSP pick the winner? What do we pay?

**A:** The **exchange** collects bids from **many DSPs**, runs the **auction**, and applies **second price** (per OpenRTB). We only **submit one bid**; we **do not** run the auction ([01](01-what-we-are.md)).

---

### **Config** — how fast after **Save** in the UI?

**Q:** How long until all bidding pods see a campaign change?

**A:** **Campaign Config** **`SET`s `config:campaigns`** then **`PUBLISH`es `config:invalidate`** → pods reload **within ~1s**. The **~60s** poll is a **safety net** if pub/sub is missed ([10](10-dynamic-config.md)).

---

### **Budget** spend updated — must **`config:campaigns`** refresh **now**?

**Q:** Budget writes Postgres + Redis — do we wait up to 60s for Campaign Config?

**A:** **Budget Service** can **`PUBLISH`** the **`campaign-config:refresh`** channel so **Campaign Config** rebuilds the snapshot **without** waiting for its timer. **Pub/sub is per Redis** — if **`config:campaigns`** lives on **another** cluster than Budget, Budget needs a **way to publish there** (second client / bus) ([10](10-dynamic-config.md), [15](15-redis-clusters-and-ops.md)).

---

### Messaging — why **Kafka** and not **Amazon Kinesis**?

**Q:** You used Kafka for attribution events — why not Kinesis?

**A1 — Portability / lock-in:** **Kafka** is **open-source**; we can run it on **EC2** (as in our cost model) or **MSK**. Team and **consumer-group** patterns **transfer** across clouds. **Kinesis** is **AWS-only** — different **shards**, **pricing**, and **APIs** — harder to **swap** if strategy changes.

**A2 — Log semantics + replay:** **Attribution** needs a **durable log**, **consumer groups**, and **replay** for **backfill / reprocessing**. **Kafka** is the **default** story for that. **Kinesis** can work, but **retention**, **replay cost**, and **tooling** are often **less flexible** than **Kafka** for **analytics-style** consumers at comparable scale.

**One-liner:** *“Portable **log** + **consumer groups** + **replay**; **Kinesis** trades that for **fully managed AWS** — we picked **Kafka** for **semantics** and **portability**.”*

---

### Hot path — is **Kafka** on it?

**Q:** Does every bid go through Kafka?

**A:** **No.** **Kafka** carries **~62k attribution events/s**, **not** **20M** bids. **Hot path** = **Gateway → Bidding Engine**; **Kafka** is **after** the auction ([05](05-capacity-20m-rps.md), [18](18-hot-path-interview.md)).

---

### Stores — why **PostgreSQL** and **DynamoDB** both?

**Q:** Why not put everything in DynamoDB?

**A:** **Postgres** = **relational config** (campaigns, creatives, **ACID** edits). **DynamoDB** = **high-volume `bid_id` + TTL** items for **attribution join** — **different workload** ([11](11-data-model.md)).

---

### **`bid_context`** — why **DynamoDB**, not **Postgres + index**?

**Q:** Why treat `bid_context` as key-value? What is wrong with **PostgreSQL**, **`bid_id` index**, `JSONB` column?

**A:** **Attribution** only needs **`GetItem(bid_id)`** — **no joins**, no reporting SQL on this **blob**. **Postgres works** at **small** scale; at **this** **write rate** and **multi-day retention** you get a **huge** append-only table, **TTL/delete** jobs, and **VACUUM** churn, and **every** async **INSERT** competes with **campaign** OLTP on **RDS**. **DynamoDB** matches **point lookup + native TTL + elastic scale**; **§07** also chose it over **Redis** for **8-day** blobs (**cost + durability**) ([07](07-design-decisions.md), [11](11-data-model.md)).

---

### **Graviton** — what is it, why not **x86**?

**Q:** What is Graviton and why do we use it instead of Intel/AMD?

**A:** **AWS Graviton** = ARM CPUs AWS builds; **`c7g`/`r7g`** are Graviton SKUs. They usually list **lower $/vCPU-hour** than comparable **x86** for **stateless Linux** RTB services — **Gateway + Bidding Engine** dominate **compute** spend, so **SKU** matters. Pick **`c7i`/`c7a`** when you need **x86-only** binaries or **benchmarks** favor x86 ([13](13-aws-cost-efficiency.md)).

---

### Hot path — **I/O** vs **CPU** — what do we do most?

**Q:** Is our code mostly I/O or mostly CPU? How does that fit **Graviton**?

**A:** **Latency** is **I/O-heavy** (TLS, gRPC, **Redis**, **UserProfile**) — **CPU waits** on the network. **Per request** we still **burn CPU** on **parse**, **pre-filter**, **serialize**, **TLS crypto**, and **tiny** **ML** (**dot + sigmoid**). **× millions of RPS** that is **lots of vCPUs**. **Graviton** is **not** “for HPC”; it is **cheaper $/vCPU** for **that mixed** **stateless** **handler** **workload** ([13](13-aws-cost-efficiency.md), [18](18-hot-path-interview.md)).

---

### Bottlenecks — **what**, **where**, **how we handle**

**Q:** What are the main bottlenecks and how do we handle them?

**A:** **Compute ($ + throughput):** **API Bid Gateway + Bidding Engine** — **every** inbound bid touches them; **largest** EC2 slice (**§13**). **Handle:** **HPA**, **replica** counts, **Graviton** SKUs, **RPS/pod** in range ([05](05-capacity-20m-rps.md), [17](17-pod-footprint-and-hpa.md)).

**Redis FreqCap + Feature** — **~1.2M** cmds/s **globally** on eligible traffic (**two** cmds per bid: **INCR + HGETALL**). **Handle:** **cluster sharding** ([15](15-redis-clusters-and-ops.md)), **monitor** hot keys.

**UserProfile → Aerospike** — **~600K** reads/s at **~3%** pass. **Handle:** **LRU** cache in engine (**§03**), **scale** Aerospike / pods.

**Networking:** **random** cross-AZ **Gateway → Bidder** → **latency +** inter-AZ **transfer $**. **Handle:** **NLB zonal affinity** ([13](13-aws-cost-efficiency.md)).

**Cost (not bid latency):** **DynamoDB** **GETs** for Attribution — **model** RCU; can dominate **managed** **$** ([13](13-aws-cost-efficiency.md)).

**Outages / degradation:** see **failure table** — **no-bid**, **geo+device** fallback, **bid-through** without freq cap, **etc.** ([06](06-resilience.md)).

---

### Redis — **how** sharded?

**Q:** How do we shard Redis?

**A:** **Redis cluster mode** on ElastiCache: **keys** → **hash slots** across **shard primaries**. We run **two** clusters: **6** for **budget**, **20** for **freqcap + features** (and **config** / **model weights** live there) ([15](15-redis-clusters-and-ops.md)).

---

### Redis sharding — **what does it buy us?**

**Q:** What does sharding Redis give us?

**A:** **You are not stuck on one box.** Sharding means **many Redis nodes share the load**, so **total** **commands/s** and **data** can grow **past** what a **single** server could do. **Two clusters** (budget vs freqcap/features) means **scoring traffic** and **budget** do **not** share **one** pipe — a spike in caps/features work **does not** slow **spend** accounting ([15](15-redis-clusters-and-ops.md), [05](05-capacity-20m-rps.md)).

---

### Redis — **one primary + replicas for everything**?

**Q:** What if we used one Redis cluster with **one writer** and **3–4 replicas**, full replication, **all** keys in one place?

**A:** **Replicas only help reads** — **every write** still lands on **that one primary**, and **caps** (`INCR`) and **budget** (`DECRBY` / **`GET`**) are **writes or primary-only reads** for **correct** numbers. You **cannot** scale **write** load by adding **`R`** nodes. **Stuffing** budget + freqcap + features + **big** config into **one** Redis also **RAM**-limits **one** machine and **mixes** **money** traffic with **high-volume** scoring. **Many shard primaries** + **two** clusters is how you **scale writes** and **isolate** those workloads ([15](15-redis-clusters-and-ops.md), [05](05-capacity-20m-rps.md), [02](02-architecture-sketch.md#redis-freqcap-and-feature-store-primary-vs-read-replica)).

---

### Exchange vs SSP

**Q:** Is the exchange the same as an SSP?

**A:** **Not** the same word. **SSP** = **supply-side** tools for publishers; **exchange** = **auction venue**. In practice **big SSPs run auctions**; your **DSP** integrates **OpenRTB** to the **sell-side endpoint** — **same wire**, **different** labels.

---

### Budget — **100 ms** vs **60 s**

**Q:** What runs every 100 ms vs every 60 s on the Bidding Engine?

**A:** **100 ms** = **budget flush** (`DECRBY` / `GET` on **`budget:daily:*`**, recompute **local allowance**). **~60 s** = **safety** **`GET`** on **`config:campaigns`** + **model weights** reload — **not** spend flush ([08](08-budget-pacing.md), [10](10-dynamic-config.md)).

---

### Budget pacing — **third** strategy: **dayparting**

**Q:** Beyond **smooth** and **aggressive**, what’s a **strong third** pacing option?

**A:** **Dayparting** — multipliers per hour (or slot) shape **remaining** daily budget across the day (commute, lunch, prime). Same **100 ms** shell: **`allowance = remaining ÷ (time_divisor × active_pods × 0.1)`** with **`time_divisor`** from the **current hour’s** slice of the curve, not only **`seconds_until_midnight`** or **`300`**. **`pacing_type = daypart`**, **`daypart_schedule`** on **`campaigns`**, in **`config:campaigns`** — **no** new infra. Curve edits: **`config:invalidate`** **~1 s** ([10](10-dynamic-config.md)). Full walkthrough **[§08](08-budget-pacing.md)**.

---

### `feat:{user_id}` — what does **`feat`** mean?

**Q:** What is “feat” in Redis?

**A:** **ML feature** counters (impressions/clicks in time windows) for **`P(click) = sigmoid(w·x)`** — not “feature flags” ([09](09-ml-inference.md)).

---

## 21. User Profile Ingestion — who writes Aerospike

**Problem:** [11-data-model.md](11-data-model.md) and [12-service-responsibilities.md](12-service-responsibilities.md) describe **reading** **`user_id` → segments** from **Aerospike** on the bid path (**UserProfile Service**). They do **not** name the **writer** — **by design**: writing audience data is **outside** the **DSP core bid loop**.

**Answer:** a **dedicated User Profile Ingestion** path (**async**, **not** on the hot path), with **Kafka** as the buffer. **Bidding Engine** **never** writes to Aerospike — **only reads** via **UserProfile**.

---

### Recommended architecture (best single choice)

**User Profile Ingestion Service** — **Kafka consumer** → **Aerospike UPSERT** by **`user_id`**.

```
External sources (DMP, CDP, pixel fires, offline files, 3rd-party segments)
         │
         ▼
   Kafka topic: user-profile-events  (or equivalent)
         │
         ▼
User Profile Ingestion Service   ← async, NOT on bid path
         │
         ├── consume, validate, dedupe
         └── Aerospike PUT / UPSERT (segments[], segment_version, last_updated)
```

**Why this wins vs alternatives:**

| Option | Issue |
|--------|--------|
| **Only Attribution** | Attribution already closes **bid → outcome** and **`HINCRBY feat:{user}`** in **Redis**. Making it **also** own **full segment membership** couples **two jobs**; segment churn can **pile** on attribution **lag**. **Optional** thin Aerospike updates for **behavioral** tags are OK; **primary** segment source should stay separate. |
| **Only nightly batch from ClickHouse** | **Too slow** for “user just hit Nike running page → sports segment” — hours **lag** vs **seconds** via **stream**. |
| **Dedicated ingestion + Kafka** | **Async**, **decoupled**, **single responsibility**. If Aerospike blips, **events queue** and **replay** — **no** bid-path impact. |

---

### Three realistic sources (all can feed the same topic)

1. **User Profile Ingestion Service (primary)** — consumes **`user-profile-events`**: **DMP** (OnAudience, Lotame, …), **CDP**, **pixel** enrichment, **batch** uploads after validation. **UPSERT** **`segments[]`**, **`segment_version`** in Aerospike.

2. **Attribution Service (secondary / optional)** — already updates **`feat:{user_id}`** in **Redis** (fine-grained **imp/clicks** windows). **May** emit **coarser** **segment** updates to **Kafka** or **optional** direct **Aerospike** upserts for **behavior-derived** labels — **not** the main owner of **static** **DMP** segments.

3. **Batch enrichment (ML Inference / data jobs)** — **hourly / nightly** rebuild from **ClickHouse** (“bought running shoes in 30d → `running`”) → **bulk** **UPSERT** to Aerospike. Complements **streaming** for **heavy** recomputes.

---

### Aerospike write pattern (pseudocode)

**Key:** namespace/set/`user_id` as in your Aerospike schema.

**Bins:** `segments`, `segment_version`, `last_updated` — see [11-data-model.md](11-data-model.md).

```typescript
// Pseudocode — UPSERT; not on hot path
const key = new Key("profiles", "users", userId);

const bins = {
  segments: ["sports", "running", "outdoor"],
  segment_version: currentVersion + 1,
  last_updated: new Date().toISOString(),
};

await aerospikeClient.put(key, bins, {
  ttl: 30 * 24 * 3600, // optional: stale users expire — keeps RAM lean
});
```

**Design choices:**

- **UPSERT**, not insert-only — user may already exist with partial segments.
- **TTL** (optional) — auto-expire keys not refreshed (policy choice).
- **`segment_version`** — lets **UserProfile** / **Bidding Engine LRU** detect **stale** cache.
- **Merge vs replace** for `segments` — **merge** is safer when multiple sources overlap; **replace** is simpler if each batch is **authoritative**.

---

### How it fits existing services

| Service | Aerospike |
|---------|-----------|
| **Bidding Engine** | **Read** only (via **UserProfile** gRPC → Aerospike read). **Never** write. |
| **UserProfile** | **Read** only on bid path. |
| **User Profile Ingestion** | **Primary writer** for **`segments`** (from **Kafka**). |
| **Attribution** | **Redis `feat:`** + **ClickHouse**; **optional** segment signals → **Kafka** or **optional** Aerospike. |
| **Batch jobs** | **Bulk** **UPSERT** from **ClickHouse** / warehouse. |

---

### Interview one-liner

**“Aerospike segments are written by an async **User Profile Ingestion** service consuming a **Kafka** topic — **DMP**, **pixels**, **offline** enrichment. **Attribution** stays focused on **bid→outcome** and **Redis** **feat** counters; **batch** jobs can **bulk-refresh** from **ClickHouse**. **Bidding** only **reads** — **sub-ms** reads, **no** write **contention** on the hot path.”**

---

**See also:** [11-data-model.md](11-data-model.md) (Aerospike record shape), [03-services-and-protocols.md](03-services-and-protocols.md) (service list), [12-service-responsibilities.md](12-service-responsibilities.md) (phases).

---

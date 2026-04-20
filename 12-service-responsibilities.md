← [Index](README.md)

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
- Computes the next spending allowance: `remaining ÷ (time_divisor × active_pods × 0.1)` — **smooth:** `seconds_until_midnight`; **aggressive:** `300` — [08-budget-pacing.md](08-budget-pacing.md)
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
| **Campaign Config Service** | config manager — keeps all pods in sync with advertiser rules |
| **Reporting API Service** | visibility — shows advertisers what their money bought (**gRPC**; UI via grpc-web / BFF) |
| **Admin API** | ops UI — **gRPC** to **Budget**; Redis pub/sub for urgent invalidations |

---

> **Interview Q: "Bidding Engine does too much — should you split it?"**
> Everything that justified a service boundary already has one (UserProfile, Budget, ML training). What's left is in-memory math and direct store calls. Any network hop costs 1–2ms and we only have 20ms. If bid strategies ever became complex (CPC/CPM/CPA/ROAS A/B tests), we'd extract a Scoring Strategy Service.

← [Index](README.md)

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

**Who writes:** **not** named on the bid path on purpose. **Primary:** **User Profile Ingestion Service** consumes **Kafka** (`user-profile-events`) and **UPSERT**s **`segments` / `segment_version`** — **[§21](21-user-profile-ingestion.md)**. **Optional:** **batch** jobs from **ClickHouse**, **optional** thin paths from **Attribution**. **Bidding Engine** and **UserProfile** **read only**.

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

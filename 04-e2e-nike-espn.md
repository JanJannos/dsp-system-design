← [Index](README.md)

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

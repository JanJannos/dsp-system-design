← [Index](README.md)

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

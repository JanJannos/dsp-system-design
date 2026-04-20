← [Index](README.md)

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

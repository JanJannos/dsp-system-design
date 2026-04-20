← [Index](README.md)

## 10. Dynamic Configuration

**Campaign path (normal):** Advertiser clicks Save → **PostgreSQL** updates → **Campaign Config Service** picks it up on its **~60s** poll → **`SET config:campaigns`** in Redis → **immediately `PUBLISH` Redis pub/sub `config:invalidate`** → every **Bidding Engine** pod **reloads from Redis within ~1 second** (same channel as urgent admin actions).

**Why publish after every successful `SET`:** without it, each pod could keep **stale in-memory campaigns for up to ~60s** until its **next** periodic `GET`. **Invalidate + reload** makes **Redis the source of truth** visible to all pods **right after** the snapshot is written.

**Safety net:** each Bidding Engine pod **still `GET`s `config:campaigns` on a ~**60s** timer (and at boot) so a pod that **missed** a pub/sub message (reconnect, network blip) **eventually** converges.

**Budget changes → fresh `config:campaigns` without waiting for the ~60s poll:** after **Budget Service** commits **PostgreSQL** and updates **`budget:daily:*`** on **Budget Redis**, it **`PUBLISH`es `campaign-config:refresh`** on the **same Redis deployment** where **`config:campaigns`** lives (**FreqCap + Feature** cluster in [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md)) — pub/sub does **not** cross clusters, so Budget needs a **second client** (or **TLS proxy**) to that cluster for **this one channel**, or you use **SQS/Kafka** instead. Payload can include `campaign_id` (optional). **Only Campaign Config** subscribes to **`campaign-config:refresh`**; on message it runs the **same** snapshot build as the timer (**`SELECT` all campaigns → `SET config:campaigns` → `PUBLISH config:invalidate`**). **Bidding Engine** does **not** subscribe to **`campaign-config:refresh`** — only to **`config:invalidate`**. This keeps **Campaign Config** the **sole** writer of **`config:campaigns`** while **Budget** does not duplicate blob logic.

**Urgent changes** (campaign paused, **budget is done**) that must land **before** the next Campaign Config poll: **Admin API** may **`PUBLISH` `config:invalidate`** directly after updating Postgres / Budget, or rely on **`campaign-config:refresh`** if Campaign Config runs first — **idempotent** reloads are safe. When a pod’s **100ms** flush sees **zero** remaining budget, it uses the **same** **`config:invalidate`** channel — see [08-budget-pacing.md](08-budget-pacing.md).

**Pub/sub reliability:** Redis pub/sub **drops** messages if the subscriber is down — the **~60s** poll + safety **GET** still converge; for **stronger** delivery, use **Redis Streams** or **SQS** for **`campaign-config:refresh`** in production hardening.

**Why Redis, not direct gRPC to 400 pods:** if **Campaign Config Service** crashes, pods still read the **last** value from Redis; **invalidate** is best-effort fan-out. **400** concurrent `GET`s after an invalidate is trivial load.

---

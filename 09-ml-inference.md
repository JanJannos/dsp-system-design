← [Index](README.md)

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

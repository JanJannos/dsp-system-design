← [Index](README.md)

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
5. **Internal selection** — among **all surviving campaigns**, take **argmax `P(click) × target_cpc`** (same user, same request). **One** campaign wins; that score is what you map to **CPM** for the response. This is **not** the exchange’s auction — see **[§03](03-services-and-protocols.md)** (“internal selection, not an auction”) and the **table** in **[§08 — Worked example](08-budget-pacing.md#worked-example-allowance-vs-bid-cpm-three-competitors)**.

---

### Internal selection vs external auction (two steps)

| Step | Where | What happens |
|------|--------|----------------|
| **Internal** | **Inside our Bidding Engine** | Score **each** of **our** eligible campaigns with **`P × target`**, pick **highest** → **one** line item + creative. |
| **External** | **Exchange (SSP)** | Our **single** CPM bid competes with **other DSPs**; **floor**, **second price**, etc. |

You only send **one** `seatbid` from our side for that impression — the **internal** step chooses **which campaign** it represents.

---

### Worked example (from §9)

**`target_cpc` = $3.00** (Nike). Features + weights produce **logit** such that **`sigmoid → 0.93`**.

**`bid = 0.93 × $3.00 = $2.79`**

Same user, no recent clicks → lower **`P(click)`** → lower bid (e.g. **$0.63** in the doc’s second table).

---

### Interview one-liner

**“`target_cpc` is from the **campaign** row in RAM; **`P(click)`** is **sigmoid(weights · Redis feature hash)** loaded with **`model:weights`** — we multiply to get a price aligned with **pay-per-expected-click**.”**

---

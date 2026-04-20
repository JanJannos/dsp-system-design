← [Index](README.md)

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

**Mechanics:** The **100 ms** flush and **`allowance = remaining ÷ (time_divisor × active_pods × 0.1)`** stay the same; **`time_divisor`** is **derived** from **remaining** budget **allocated to the current hour** using that hour’s **weight** in the curve (curve **normalized** so the **full** daily budget still paces correctly across the day). **No** new Redis cluster or service — **`daypart_schedule`** JSON lives on **`campaigns`**, **snapshotted** into **`config:campaigns`**, read from **RAM** like the other pacing fields ([10-dynamic-config.md](10-dynamic-config.md)).

**How the curve plugs in (one standard construction):**

1. **Lookup** **`m(h)`** for the current clock hour **`h`** (UTC or advertiser TZ — **pick one** and use it everywhere). Example schedule (same idea as interview notes):

   | Hours | `m(h)` |
   |-------|--------|
   | 0–6 | 0.3 |
   | 7–9 | 2.0 |
   | 10–11 | 0.8 |
   | 12–13 | 1.8 |
   | 14–19 | 0.9 |
   | 20–22 | 2.1 |
   | 23 | 0.4 |

2. **`W`** = **sum of `m(k)`** for **`k`** from **current hour through end of day** (e.g. **`k = h … 23`** on a **UTC** calendar day). This **reweights** whatever is **left** in **`remaining`** across **future** slots.

3. **This hour’s share** of **`remaining`:**  
   **`R_slot = remaining × (m(h) / W)`** (cents). That is the slice you try to spend **during the current hour** (or current **slot**, if your JSON uses ranges — then use **seconds left in that slot** below).

4. **`S`** = **seconds left** in the **current hour** (or **slot**) until the next boundary.

5. **Same shell as smooth, but only over this slot’s slice:**  
   **`allowance = R_slot ÷ (S × active_pods × 0.1)`**

   **Equivalent** single **`time_divisor`** form (fits the original one-liner):  
   **`time_divisor = S × (W / m(h))`**  
   so **`allowance = remaining ÷ (time_divisor × active_pods × 0.1)`** — i.e. **low `m(h)`** → **larger** divisor → **smaller** allowance; **high `m(h)`** → **smaller** divisor → **fatter** allowance that hour.

6. **`remaining`** in Redis is still the **global** daily key; each flush **`GET`** updates **`R_slot`** from fresh **`remaining`**. Underspend in a slot naturally **raises** what’s left for later hours via **`W`** and **`remaining`**.

**Trade-off:** Mid-day **curve** edits use the same **`config:invalidate`** **~1s** path as **other** **campaign** **changes**; worst case **~60s** safety poll if pub/sub is missed.

---

### Smooth vs daypart — **same** shell, **different** `time_divisor`

**Always:**

`allowance = remaining ÷ (time_divisor × active_pods × 0.1)`

| Mode | What you use |
|------|----------------|
| **Smooth** | **`time_divisor = seconds_until_midnight`** — even spread across the **rest of the day**. |
| **Aggressive** | **`time_divisor = 300`** — short runway (~5 min). |
| **Daypart** | Build **`time_divisor = S × (W / m(h))`** where **`m(h)`** = multiplier this hour, **`W`** = sum of **`m(k)`** from **this hour → 23**, **`S`** = seconds left **this hour** (or slot). Same line as above — **no** second formula family. |

**Daypart (expanded — same math as the table):**

1. **`R_slot = remaining × (m(h) / W)`** — this hour’s **share** of what’s left.  
2. **`allowance = R_slot ÷ (S × active_pods × 0.1)`** — pace **that** slice over **`S`**.

**One number (illustrative):** **`remaining = 3_145_000`** cents, **`400`** pods, **clock = 14:00** UTC (full hour 14 left → **`S = 3600`**), **`m(14) = 0.9`**. For hours **14–23**, take **`m`** per hour from the table above → **`W ≈ 12.1`** (sum of those weights). Then **`R_slot ≈ 3_145_000 × (0.9 / 12.1) ≈ 233_884`** cents, **`allowance ≈ 233_884 ÷ (3600 × 400 × 0.1) ≈ 1.62`** cents per pod per **100 ms** this hour. **Smooth** at the same instant with **`36_000`** s left would be **~2.18** cents — **daypart** can be **lower** or **higher** depending on **`m(h)`** and **`W`**.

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

### Worked example: allowance vs bid CPM (three competitors)

**Purpose:** One timeline from **inputs → allowance → `P(click) × target_CPC` → CPM bid → auction vs three rivals → actual spend → how that spend fits inside allowance.**  
**Allowance is not derived from CPM**; **CPM is not derived from allowance** — they connect only when **wins** charge **small per-impression costs** that **sum** within the **100 ms** slice.

#### 0) Inputs (given)

| Symbol | Meaning | Value used |
|--------|---------|------------|
| `remaining` | Nike budget left in Redis (**cents**) | **3,145,000** c = **$31,450** |
| `time_divisor` | Smooth: seconds left in UTC day | **36,000** s |
| `active_pods` | Pods pacing this campaign | **400** |
| `P(click)` | Model output | **0.002** (0.2%) |
| `target_CPC` | Advertiser max $/click | **$3.00** |

#### 1) Allowance — pacing only (no `P(click)`, no CPM)

`allowance_cents = remaining ÷ (time_divisor × active_pods × 0.1)`

`allowance_cents = 3_145_000 ÷ (36_000 × 400 × 0.1) = 3_145_000 ÷ 1_440_000 ≈ 2.184` **cents per pod per 100 ms**

In dollars: **≈ $0.0218** (~**$0.022**). That is only “max Nike spend this pod may accrue in the **next 100 ms**.”

#### 2) Score **each** of **our** eligible campaigns (internal — **before** the exchange)

Same OpenRTB request, same user: several campaigns in RAM pass **pre-filter**, **freq cap**, and **allowance > 0**. For **each**, compute **`bid_score = P(click) × target_CPC`** (same features, different **`target_cpc`** / campaign context).

| Our campaign | `P(click)` | `target_CPC` | **`P × target` ($/imp)** |
|--------------|------------|--------------|---------------------------|
| **Nike — Running** | 0.002 | $3.00 | **0.006** |
| Nike — Basketball | 0.0015 | $3.00 | 0.0045 |
| Adidas — Deals | 0.002 | $2.00 | 0.004 |

*(Toy numbers — only to show ordering.)*

#### 3) Internal selection (“internal auction”) — **one** campaign out

**Pick the campaign with the highest `P × target`.** Here **Nike — Running** wins (**0.006**). **No exchange yet** — this is only **which line item** we will bid with. In **[§03](03-services-and-protocols.md)** this is called **internal selection** (we own all campaigns; it is **not** a formal second-price auction — **argmax**, **one** winner).

If **every** score is **0** or all lines fail gates → **no-bid** to the exchange.

#### 4) Map **only the winning** campaign to OpenRTB **`price`**

For **Nike — Running** only:

`bid_value_per_impression = 0.006` USD/imp → **CPM = × 1000** → **`$6.00` CPM** → our response **`price = 6.00`**.

#### 5) **External** auction — our DSP vs three competitors (same impression)

| Bidder | CPM |
|--------|-----|
| **Our DSP** | **$6.00** |
| Competitor **Volt** | $4.00 |
| Competitor **Nova** | $5.50 |
| Competitor **Acme** | $3.20 |

Assume **bidfloor $0.85** — all bids valid.

**We win** ($6.00 is highest).

#### 6) What we pay (not $6.00 per impression as a flat charge)

Illustrative **second-price** style: pay **next-highest** → **$5.50 CPM**.

**Cost per impression:** `$5.50 / 1000 = $0.0055` = **0.55 cents** — that is what **`DECRBY`** from Nike’s budget for **this win**.

#### 7) Allowance after one win

Started with **~2.18¢** allowance this 100 ms; one win used **~0.55¢** → **~1.63¢** left in the same window for more wins (until the next flush recomputes). If stacked wins exceeded **~2.18¢** in **100 ms**, this pod would **no-bid** or throttle for Nike — **even if** `P×target` still wanted **$6 CPM**.

#### Relationship (one block)

- **Pacing (Redis + clock)** → **allowance ~$0.022** = max spend this pod can stack in **100 ms**.
- **Economics (ML + campaign)** → per campaign **`P × target`**.
- **Internal selection** → **argmax** across **our** campaigns → **one** line item.
- **Map winner** → **$/imp × 1000 = CPM** on the wire.
- **External exchange** → win/lose by **CPM** vs **other DSPs**.
- **Billing** → each win charges **≈ clearing_CPM / 1000** per impression; those charges **must fit** under **allowance** (and **`remaining`**).

See also **[19-p-click-and-target-cpc.md](19-p-click-and-target-cpc.md)** for **`bid_price = P(click) × target_CPC`** in isolation.

---

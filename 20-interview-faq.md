← [Index](README.md)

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

**Q:** Beyond **smooth** (even across the day) and **aggressive** (front-loaded), what’s a **strong third** pacing option?

**A:** **Dayparting** — a **spend curve**: **multipliers per hour** (or per slot) that control how much of **remaining daily budget** is **available** in each window. Advertisers with known audience patterns (commute, lunch, prime time) avoid burning budget in dead hours; **smooth** pacing wastes money overnight. This is a **standard** lever in production RTB, not a gimmick.

**Example** (illustrative curve — e.g. brand retail / sports, **$50k** daily feel):

| Window (hour) | Multiplier |
|---------------|------------|
| 0–6 | 0.3 |
| 7–9 | 2.0 |
| 10–11 | 0.8 |
| 12–13 | 1.8 |
| 14–19 | 0.9 |
| 20–22 | 2.1 |
| 23 | 0.4 |

**Mechanics:** The **100 ms** flush shell stays the same: **`allowance = remaining ÷ (time_divisor × active_pods × 0.1)`**. **`time_divisor`** is derived from **remaining budget allocated to the current hour** using that hour’s weight on the curve (normalized so the full daily budget still paces across the day) — not plain **`seconds_until_midnight`** or **`300`** alone. Details in **[§08](08-budget-pacing.md)**.

**Schema:** **`pacing_type = daypart`**; **`daypart_schedule`** JSON on **`campaigns`** (ranges + multipliers). Campaign Config includes it in **`config:campaigns`**; the Bidding Engine reads it from **RAM** with **no** new services or Redis clusters.

**Interview angle:** It is a **third** strategy buyers actually want; it **extends** the existing formula instead of inventing new infrastructure.

**Trade-off:** Mid-day curve edits follow the same **`config:invalidate`** **~1 s** path as other campaign changes ([10](10-dynamic-config.md)); worst case **~60 s** safety poll — same as today.

---

### `feat:{user_id}` — what does **`feat`** mean?

**Q:** What is “feat” in Redis?

**A:** **ML feature** counters (impressions/clicks in time windows) for **`P(click) = sigmoid(w·x)`** — not “feature flags” ([09](09-ml-inference.md)).

---

## Panel pitfalls — **tough** interview questions (landmines)

Same topics as above — **more adversarial** phrasing. **Short** answers; follow links for depth.

---

### Pitfall — size **Kafka** for **20M events/sec**

**Q:** So Kafka needs to absorb **20 million events/sec**?

**A:** **No — classic failure.** **20M** = **inbound bid requests**. **Kafka** in this design is **~62k attribution-scale events/s** — **wins/pixels**, **not** every bid ([05](05-capacity-20m-rps.md), [18](18-hot-path-interview.md)).

---

### Pitfall — **Lambda / Fargate** the **Bidding Engine**

**Q:** Why not **serverless** for **elastic** **20M RPS**?

**A:** Cold starts, per-invoke limits, concurrency envelopes — RTB needs warm pods, stable CPU, large in-memory campaign state and local budget allowance. Serverless fits Admin or webhooks, not the millisecond hot path.

---

### Pitfall — **double-spend** budget **US** vs **EU**

**Q:** How do **two regions** **not** **spend** **the** **same** **daily** **dollar** **twice**?

**A:** **No** cross-region **Redis** on the **bid clock** **—** adds **50–150 ms** (kills latency) ([05](05-capacity-20m-rps.md)). **Budget** is **allocated** **per** **region** **from** **history**; **each** **region** uses **its** **own** **Budget** **Redis** **keys**; **reconciliation** **moves** **slack** ([08](08-budget-pacing.md)).

---

### Pitfall — **`HGETALL feat:{user}`** on a **read replica**

**Q:** Offload **feature** **reads** to **`R`** **only**?

**A:** **Only** if you **accept** **staleness** **—** Attribution **updates** **async** **anyway**. **INCR** **freq** **caps** **and** **money** **paths** **stay** **primary** so **counters** **aren’t** **wrong** ([02](02-architecture-sketch.md#redis-freqcap-and-feature-store-primary-vs-read-replica)). **§05** **cmd** **math** assumes **primaries** **take** **the** **write** **path**.

---

### Pitfall — **gRPC** not **REST** east-west

**Q:** Why **gRPC** between microservices?

**A:** **Protobuf** **over** **binary** **RPC** **—** **less** **CPU** **and** **bytes** **than** **JSON** **REST** **on** **every** **internal** **hop** ([03](03-services-and-protocols.md)). **Edge** **is** **still** **OpenRTB** **HTTP** **JSON**.

---

### Pitfall — **Snowflake** instead of self-run **ClickHouse**

**Q:** Why not **managed** **warehouse** for **analytics**?

**A:** Snowflake / BigQuery are valid for BI — often higher $ at continuous high ingest; model $ in [§13](13-aws-cost-efficiency.md). This design uses columnar OLAP on EC2 (optional S3 cold tier) — swap vendor if finance prefers fully managed; pattern stays: OLAP off the bid deadline.

---

### Pitfall — **paused** campaign still **bidding** “**forever**”

**Q:** Worst-case **how long** **after** **pause**?

**A:** Happy path: **`config:invalidate`** → pods reload **~1s**. Worst: missed pub/sub → **~60s** safety poll ([10](10-dynamic-config.md)). Ops can push invalidate or zero budget faster ([08](08-budget-pacing.md)).

---

### Pitfall — **one** **hot** Redis **key** (**mega-campaign**)

**Q:** Sharding **doesn’t** **help** **if** **everyone** **hits** **the** **same** **`freqcap:`** **—** **then** **what**?

**A:** **Slot** **hash** **spreads** **different** **keys** **;** **one** **logical** **key** **can** **still** **saturate** **a** **primary**. **Mitigate** **:** **split** **counters** **in** **app** **design**, **campaign** **throttles**, **exchange** **caps** **—** **[§15](15-redis-clusters-and-ops.md)** **planning** **assumes** **roughly** **even** **spread** **;** **prod** **watch** **hot** **keys**.

---

### Pitfall — **20M RPS** is **made up**

**Q:** You **multiplied** **pods** **—** **hand-wave**.

**A:** Stated assumption (PDF scale); math is explicit in [§05](05-capacity-20m-rps.md) (cmds/s, pods). Production: load test, buffer, and [§07](07-design-decisions.md) already revised per-pod RPS down for GC and serialization pressure.

---

### Pitfall — **one** **binary** instead of **microservices**

**Q:** Why not **merge** **Gateway** **+** **Bidding** **+** **the** **world**?

**A:** **Scale** **ingress** **vs** **CPU** **cores** **independently** **;** **keep** **reporting** **/** **Kafka** **consumers** **from** **stealing** **bid** **CPU** **;** **blast** **radius** **(**§12**,** **§14**). **Merging** **is** **allowed** **—** **trade** **is** **deploy** **rigidity** **and** **shared** **failure** **domain**.

---

### Pitfall — **duplicate** impression / click **webhooks**

**Q:** **Exchange** **retries** **the** **same** **POST** **—** **double-count** **spend** **/** **features**?

**A:** **Event** **Ingestion** **dedup** **:** **`SETNX`** **`dedup:{bid_id}:{event_type}`** **in** **Redis** **—** **first** **wins**, **dup** **dropped** ([11](11-data-model.md), [12](12-service-responsibilities.md)). **Retries** **are** **expected** **—** **design** **for** **them**.

---

### Pitfall — **Kafka** **exactly-once** **end-to-end**

**Q:** **Prove** **each** **attributed** **event** **is** **processed** **exactly** **once**.

**A:** **Kafka** delivery is **at-least-once** in practice; **consumers** must be **idempotent** (natural keys, dedup before billing side effects, ClickHouse/Dynamo write patterns — you choose). **Claiming** **Kafka EOS** for **Dynamo + Redis + CH** **end-to-end** **without** a concrete story — **that** loses the panel.

---

### Pitfall — **400** **pods** **drain** **budget** **in** **one** **100ms** **window**

**Q:** **Won’t** **parallel** **pods** **massively** **overspend**?

**A:** **[§08](08-budget-pacing.md)** walks **worst-case** — all pods spend their **allowance** **slice** before the next **flush**; overspend is **bounded** (e.g. **~0.018%** on a **$50k** daily in the doc’s math). **Product** accepts **slight** over-delivery; **below ~5%** **remaining**, pods **read** **Redis** **per** **bid** **to** **tighten** **—** see **§08**.

---

### Pitfall — **no** **DDoS** **protection** **/** **open** **firehose**

**Q:** **Anyone** **can** **POST** **20M** **garbage** **bids**?

**A:** **Gateway** enforces **per-SSP** rate limits (**HTTP 429**); **TLS** terminates **at** **Gateway** — **Bidding** **Engine** does **not** terminate **TLS** ([03](03-services-and-protocols.md), [12](12-service-responsibilities.md)). **Full** **WAF/DDoS** product **story** **is** **outside** **this** **PDF** **—** **edge** **is** **where** **policy** **lives**.

---

### Pitfall — **OpenRTB** **JSON** **not** **protobuf** **at** **the** **edge**

**Q:** **Why** **not** **compress** **the** **wire** **to** **the** **exchange**?

**A:** **Exchanges** **standardize** **OpenRTB** (**HTTP JSON**) — **you** **do** **not** **control** **their** **wire** **format**. **Internal** **east-west** **:** **gRPC** **+** **protobuf** ([03](03-services-and-protocols.md)).

---

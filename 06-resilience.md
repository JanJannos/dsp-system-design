← [Index](README.md)

## 6. Resilience — Failure Modes

| Dependency Fails | Bid Response | Revenue Impact | Data Loss | Recovery Time |
|---|---|---|---|---|
| Aerospike (single node) | Zero impact | None | None | 0s (RF=2) |
| Aerospike (full cluster) | No-bid | 100% loss | None | Minutes |
| UserProfile pods crash | Fallback: geo+device only | ~30% quality drop, bidding continues | None | < 15s (K8s) |
| Redis Budget | No-bid | 100% loss | Slight under-billing | < 30s (Multi-AZ) |
| Redis FreqCap | Bid-through | None | Counters reset | < 30s |
| Redis Feature Store | Bid at cold-start quality | ~20% degraded | 1h of counters | < 30s |
| DynamoDB Bid Context | Bid continues | None | Attribution gap only | AWS SLA 99.999% |
| Kafka | Bid continues | None | Events beyond buffer (10K) | RF=3: 0 on single broker |
| PostgreSQL | Bid continues (stale config) | None | None | < 60s (Multi-AZ) |
| ML Inference pods | Bid at hist_ctr quality | ~15% degraded | None | < 15s (K8s) |
| Budget reconciliation service | Regions frozen at last allocation | Possible regional underspend | None | < 15s (K8s) |

---

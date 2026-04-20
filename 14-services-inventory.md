← [Index](README.md)

## 14. Services inventory

### DSP microservices (runtime)

**East-west RPC:** **gRPC + protobuf** between services. **North-south:** **OpenRTB HTTP/2** and exchange **HTTP POST** webhooks only at the **edge** (see [03-services-and-protocols.md](03-services-and-protocols.md)).

| # | Service |
|---|---------|
| 1 | API Bid Gateway |
| 2 | Bidding Engine |
| 3 | UserProfile |
| 4 | Budget |
| 5 | FreqCap |
| 6 | ML Inference |
| 7 | Event Ingestion |
| 8 | Attribution |
| 9 | Campaign Config |
| 10 | Reporting API |
| 11 | Admin API |
| 12 | User Profile Ingestion |

### Data / messaging

| System | Where it runs (design) |
|--------|-------------------------|
| PostgreSQL | RDS |
| Redis (budget, freq cap + ML features, config cache, dedup, weights) | ElastiCache — [15-redis-clusters-and-ops.md](15-redis-clusters-and-ops.md) |
| Bid context (`bid:{uuid}`) | DynamoDB |
| User profiles | Aerospike on EC2 |
| Attribution events | Kafka on EC2 **or** MSK |
| Analytics / reporting | ClickHouse on EC2 |
| Creative files + CDN URL | S3 + CloudFront |
| ClickHouse cold / logs (optional) | S3 |

### AWS primitives (non-app)

| Item |
|------|
| EC2 / EKS workers |
| ALB / NLB |
| ACM |
| NAT Gateway |
| CloudWatch |
| Secrets Manager (optional) |
| Lambda + API Gateway (optional Admin API) |

### Not used

| Task example | This design |
|----------------|-------------|
| Kinesis | Kafka (or MSK), ~62k events/s |

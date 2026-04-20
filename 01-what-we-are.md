← [Index](README.md)

## 1. What We Are

**A DSP (Demand-Side Platform)** buys on exchanges but does **not** run the auction.

```
AD EXCHANGE           sends bid request to us (one of many DSPs)
OUR BIDDING ENGINE    calculates bid price (ML-based CPC optimization)
AD EXCHANGE           collects all DSP bids, picks winner, runs second-price auction
```

We submit one bid. The exchange decides who wins. We find out via a win notification (impression event).

---

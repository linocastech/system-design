# NN · <Title>

> **Status:** draft · **Published:** YYYY-MM-DD · **Video:** <YouTube link> · **Time box:** ~4h30

## 0. TL;DR

<!-- 3 lines: the problem, the core idea of the solution, the one trade-off that matters most. -->

![Architecture](./diagram.svg)

## 1. Requirements

**Functional**
- 

**Non-functional** (SLO, latency, RTO/RPO, compliance, security)
- 

**Out of scope**
- 

## 2. Estimates

| Item | Assumption | Number |
|---|---|---|
| Users / services / tenants | | |
| Requests per second (avg / peak) | | |
| Storage per day / per year | | |
| Data transfer | | |

## 3. Design

<!-- Diagram above. Explain the flow with numbered steps that match the arrows in the diagram. -->

1. 
2. 
3. 

### Key components

| Component | Responsibility | Why this choice |
|---|---|---|
| | | |

## 4. Trade-offs & decisions

| Decision | Alternatives considered | Why | When I'd change it |
|---|---|---|---|
| | | | |

## 5. Failure modes & security

**What breaks and how it recovers**

| Failure | Impact | Detection | Recovery |
|---|---|---|---|
| | | | |

**Threats (STRIDE, light)**

| Threat | Where | Mitigation |
|---|---|---|
| | | |

## 6. Patterns used

| # | Problem | Pattern | Used? | Where / why not |
|---|---|---|---|---|
| 1 | Slow reads | Cache | | |
| 2 | Write spikes | Queue as a buffer | | |
| 3 | Too much traffic | Load balancer | | |
| 4 | Read-heavy database | Read replicas | | |
| 5 | Write-heavy database | Sharding | | |
| 6 | Slow queries | Indexes | | |
| 7 | Slow files | Object storage + CDN | | |
| 8 | Transient failures | Retry with backoff (and jitter) | | |
| 9 | Too many requests | Rate limiting | | |
| 10 | A service failing | Circuit breaker | | |
| 11 | Duplicate requests | Idempotency keys | | |
| 12 | Can't see what broke | Logs, metrics and tracing | | |

## 7. Cost

| Item | Assumption | Monthly (USD) |
|---|---|---|
| | | |
| **Total** | | |

<!-- Always state the region and pricing date. Prices from the official AWS pricing pages. -->

## 8. 10× scale

- What breaks first:
- What I'd change:

## What I'd do differently

- 

## References

- 

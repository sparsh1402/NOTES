# F08 · Load Balancing, API Gateway and Rate Limiting

**Phase 1 · Week 2 · Foundations**

> **One-line idea:** the **load balancer** spreads traffic across healthy servers, the **API gateway** is the single front door that handles cross-cutting concerns (auth, rate limits, routing), and the **rate limiter** protects the system from overload and abuse.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. Load Balancers](#1-load-balancers)
- [2. Load Balancing Algorithms](#2-load-balancing-algorithms)
- [3. Health Checks, Sticky Sessions and Statelessness](#3-health-checks-sticky-sessions-and-statelessness)
- [4. API Gateway](#4-api-gateway)
- [5. Rate Limiting Algorithms](#5-rate-limiting-algorithms)
- [6. Distributed Rate Limiting with Redis](#6-distributed-rate-limiting-with-redis)
- [7. Resilience Patterns at the Edge](#7-resilience-patterns-at-the-edge)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions with Answers](#9-interview-questions-with-answers)
- [10. Practice Drills](#10-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **L4 LB** | Routes by IP/port (TCP/UDP). Fast, no request inspection |
| **L7 LB** | Routes by HTTP path, headers, cookies. TLS termination, smarter routing |
| **Algorithms** | Round robin, weighted, least connections, least response time, IP / consistent hash |
| **Health checks** | Remove unhealthy instances automatically |
| **Stateless servers** | Session in Redis or a JWT so any server can serve any request |
| **API gateway does** | Auth, rate limiting, routing, TLS, request validation, logging, aggregation |
| **Token bucket** | Bucket of N tokens refilled at rate r; allows bursts up to N. Most common |
| **Leaky bucket** | Fixed outflow rate; smooths bursts |
| **Fixed window** | Counter per minute; burst at window edges (2x) |
| **Sliding log** | Exact, stores every timestamp; memory heavy |
| **Sliding window counter** | Weighted current + previous window; good accuracy, cheap |
| **Distributed limiter** | Redis with atomic Lua script; key per user/IP/API key |
| **Response** | HTTP 429 with `Retry-After`; fail open or closed by policy |

---

## 1. Load Balancers

```mermaid
flowchart LR
    U["Clients"] --> DNS["DNS / GeoDNS"]
    DNS --> LB["L7 Load Balancer<br/>TLS termination"]
    LB --> GW["API Gateway"]
    GW --> S1["Service A pod 1"]
    GW --> S2["Service A pod 2"]
    GW --> S3["Service B pod 1"]
```

| | L4 | L7 |
|---|---|---|
| Sees | IP, port | Full HTTP request |
| Can route by | Connection | Path, host, header, cookie |
| Speed | Fastest | Slightly more work |
| Examples | AWS NLB, LVS | AWS ALB, Nginx, Envoy, HAProxy (both modes) |

Load balancers themselves are redundant (active-active pairs or managed services) so they are not a single point of failure. Global traffic: **GeoDNS / anycast** sends users to the nearest region.

---

## 2. Load Balancing Algorithms

| Algorithm | How | Good for |
|---|---|---|
| Round robin | Next server in turn | Equal servers, similar requests |
| Weighted round robin | More traffic to bigger servers | Mixed instance sizes, canary rollouts |
| Least connections | Server with fewest open connections | Long-lived connections (WebSockets) |
| Least response time | Fastest recent responses | Variable request costs |
| IP hash / consistent hash | Same client or key → same server | Cache locality, sticky routing, sharded in-memory state |
| Random with two choices | Pick 2 at random, choose the less loaded | Large fleets, simple and effective |

---

## 3. Health Checks, Sticky Sessions and Statelessness

- **Health checks:** LB polls `/health` (liveness) and `/ready` (readiness: DB reachable, warmed up). Failing instances are removed; traffic drains gracefully during deploys.
- **Sticky sessions:** pin a user to one server (cookie). Simple but uneven load and lost sessions when the server dies.
- **Prefer stateless servers:** keep sessions in Redis or use signed tokens (JWT). Then any server handles any request, and autoscaling is easy.
- **WebSockets** are long-lived: use least connections, and keep a registry (userId → server) in Redis so other services can find where a user is connected.

---

## 4. API Gateway

The single entry point in front of microservices.

| Responsibility | Detail |
|---|---|
| Authentication | Validate JWT / OAuth token once at the edge, pass the user ID downstream |
| Rate limiting & quotas | Per user, IP, API key, endpoint |
| Routing | `/orders/**` → order service; versioning; canary routing |
| TLS termination | Decrypt at the edge |
| Request validation, size limits | Reject bad input early |
| Observability | Access logs, metrics, tracing headers (trace ID) |
| Aggregation (BFF) | Combine several service calls for one screen |
| Caching | Cache public GET responses |

Examples: Kong, AWS API Gateway, Apigee, Spring Cloud Gateway, Envoy-based gateways.

**Interview tip:** put "API Gateway (auth, rate limit)" as one box in the diagram. Do not draw auth as a separate step in the core path (F01).

---

## 5. Rate Limiting Algorithms

### Token bucket (default answer)

- Bucket holds up to **capacity C** tokens; refilled at **r tokens/s**.
- Each request takes one token; empty bucket → reject (429).
- Allows bursts up to C, average rate r. Store `tokens` and `last_refill_ts` per key.

### Comparison

| Algorithm | Burst handling | Accuracy | Memory per key | Notes |
|---|---|---|---|---|
| **Token bucket** | Allows bursts up to C | Good | 2 numbers | Most APIs (AWS, Stripe style) |
| **Leaky bucket** | Smooths to a fixed rate | Good | Queue or 2 numbers | Traffic shaping |
| **Fixed window counter** | Up to 2x at window boundaries | Low | 1 counter | Simplest (`INCR` + `EXPIRE`) |
| **Sliding window log** | Exact | Exact | One timestamp per request | Expensive at high rates |
| **Sliding window counter** | Small error | High | 2 counters | `count = curr + prev × overlap%`. Great default for Redis |

**Fixed-window edge problem:** limit 100/min. 100 requests at 12:00:59 and 100 at 12:01:00 → 200 in two seconds.

---

## 6. Distributed Rate Limiting with Redis

Many gateway instances must share counters, so the state lives in Redis.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Redis
    participant S as Service
    C->>G: request with API key
    G->>R: EVAL token bucket script for key
    R-->>G: allowed, tokens left
    alt allowed
        G->>S: forward
        S-->>G: response
        G-->>C: 200 plus rate limit headers
    else rejected
        G-->>C: 429 with Retry-After
    end
```

Design points:
- **Atomicity:** read-modify-write in a **Lua script** (or `INCR` for fixed window) so concurrent gateways do not race.
- **Key:** `rl:{apiKey}:{endpoint}`; TTL so idle keys disappear.
- **Latency:** one Redis round trip (~sub-ms) per request. For extreme scale, keep a **local token bucket** per gateway and sync with Redis periodically (approximate, much cheaper).
- **Redis down:** decide **fail open** (allow traffic, risk overload) or **fail closed** (reject, protect backends). Usually fail open for user traffic, closed for expensive endpoints.
- **Headers:** `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`.
- **Layers:** per IP at the edge (abuse), per user / API key at the gateway (fairness), per downstream service (protect DBs).

---

## 7. Resilience Patterns at the Edge

| Pattern | What it does |
|---|---|
| Timeouts | Never wait forever on a downstream call |
| Retries with backoff + jitter | Only for idempotent or keyed requests |
| Circuit breaker | Stop calling a failing dependency for a while; fail fast |
| Bulkhead | Separate thread pools / connection pools per dependency |
| Load shedding | Drop low-priority traffic under overload |
| Graceful degradation | Serve cached or partial responses |

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| LB as a single point of failure | Redundant LBs / managed service |
| Sticky sessions by default | Stateless services, session in Redis or JWT |
| "Add rate limiting" with no algorithm | Name token bucket or sliding window, the key, and the store |
| Non-atomic Redis counter (GET then SET) | Lua script or atomic INCR |
| No decision on limiter failure | State fail-open or fail-closed |
| Retrying non-idempotent calls | Idempotency key first |

---

## 9. Interview Questions with Answers

**Q1. L4 vs L7 load balancer?**
L4 routes connections by IP/port, fast and protocol-agnostic. L7 understands HTTP, so it can route by path or header, terminate TLS, and do retries.

**Q2. How do you handle WebSocket load balancing?**
Least connections, long idle timeouts, and a connection registry (userId → server) so messages can be routed to the right server.

**Q3. Token bucket vs leaky bucket?**
Token bucket allows bursts up to capacity while enforcing an average rate. Leaky bucket enforces a smooth constant output rate.

**Q4. Why is fixed window inaccurate?**
Bursts at window edges can allow up to twice the limit in a short period.

**Q5. How do you rate limit across 50 gateway instances?**
Shared counters in Redis updated atomically with Lua, keyed by user or API key, or local buckets with periodic sync for lower latency.

**Q6. What does the API gateway do that a load balancer does not?**
Authentication, per-user rate limits, request validation, routing to many services, aggregation, and API-level observability.

**Q7. Fail open or fail closed when the limiter's store is down?**
Depends on what you protect: fail open for normal user traffic (availability), fail closed for expensive or abuse-prone endpoints (protection).

**Q8. Where do you put rate limiting?**
At several layers: edge/IP for abuse, gateway per user or key for fairness, and in front of fragile dependencies to protect them.

---

## 10. Practice Drills

1. A public API allows 1,000 requests/hour per key with short bursts of 50. Which algorithm and parameters?
2. Write the Redis steps for a fixed window limit of 100/min per user.
3. Your chat servers hold 1M WebSocket connections across 20 servers. One server dies. What happens and how do you recover?

**Answers**
1. Token bucket: capacity 50, refill 1,000/3,600 ≈ 0.28 tokens/s.
2. Key `rl:{userId}:{currentMinute}`; `INCR` it; if result is 1, `EXPIRE 60`; if result > 100 → 429. (Use a Lua script or `MULTI` to keep it atomic.)
3. ~50k clients disconnect, reconnect with backoff + jitter via the LB to healthy servers (least connections), re-register in the connection registry, and fetch missed messages from storage using their last-seen message ID.

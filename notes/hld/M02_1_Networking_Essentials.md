# M02.1 · Networking Essentials

**Module 2 of 12 · Foundations · Lesson 1 of 4** · Read 26 Dec 2026

> **Source:** Hello Interview course, Foundations → Networking Essentials, summarised in my own words, plus extra examples and interview Q&A.
>
> **What this lesson gives you:** the defaults to use without thinking (TCP, REST, L7 load balancer, round robin), the few cases where you deviate (UDP, gRPC, SSE, WebSockets, WebRTC, L4), and the networking deep dives interviewers like (regions, CDNs, retries, idempotency, circuit breakers).

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. How Much Networking Interviews Need](#1-how-much-networking-interviews-need)
- [2. The Three Layers That Matter](#2-the-three-layers-that-matter)
- [3. What Happens in One Web Request](#3-what-happens-in-one-web-request)
- [4. Network Layer: IP](#4-network-layer-ip)
- [5. Transport Layer: TCP vs UDP](#5-transport-layer-tcp-vs-udp)
- [6. HTTP and HTTPS](#6-http-and-https)
- [7. API Styles: REST, GraphQL, gRPC](#7-api-styles-rest-graphql-grpc)
- [8. Pushing Data to Clients: SSE, WebSockets, WebRTC](#8-pushing-data-to-clients-sse-websockets-webrtc)
- [9. Choosing a Protocol: Decision Guide](#9-choosing-a-protocol-decision-guide)
- [10. Load Balancing](#10-load-balancing)
- [11. Regions, Latency and CDNs](#11-regions-latency-and-cdns)
- [12. Handling Failures](#12-handling-failures)
- [13. Common Mistakes](#13-common-mistakes)
- [14. Interview Questions with Answers](#14-interview-questions-with-answers)
- [15. Practice Drills](#15-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Layers that matter** | L3 network (IP) · L4 transport (TCP, UDP, QUIC) · L7 application (DNS, HTTP, WebSockets, WebRTC) |
| **Transport default** | **TCP**. Usually not even worth mentioning |
| **Pick UDP when** | Low latency matters more than every packet · some loss is fine · huge telemetry volume · no browser clients, or a fallback for them |
| **API default** | **REST** over HTTP with JSON. Resources are nouns, HTTP methods are verbs |
| **GraphQL** | Only when the prompt stresses fast-changing frontends or uncertain requirements |
| **gRPC** | Internal service-to-service calls where speed matters. REST outside, gRPC inside |
| **SSE** | Server → client push over HTTP (live auction price, notifications). Auto-reconnects with last event ID |
| **WebSockets** | Two-way, high-frequency, persistent (chat, games). Justify it: stateful connections are expensive |
| **WebRTC** | Peer-to-peer, uses UDP. Only for audio/video calls |
| **Scaling** | Vertical first if it fits; interviews usually go horizontal → need load balancing |
| **Client-side LB** | Client picks the server from a registry (Redis Cluster, gRPC, DNS). Good for internal services |
| **L4 LB** | Routes TCP connections; fast; best for **WebSockets** |
| **L7 LB** | Reads HTTP; routes by path, header, cookie; terminates connections; default for HTTP |
| **LB algorithm** | Round robin / random for stateless; **least connections** for SSE and WebSockets |
| **Latency physics** | Light in fibre ≈ 200,000 km/s → NY↔London round trip ≥ ~56 ms before any work |
| **Regional fixes** | CDN for cacheable data · regional partitioning (Uber by city/region) |
| **Failure toolkit** | Timeouts · **retry with exponential backoff + jitter** · **idempotency keys** · **circuit breakers** |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Networking"))
    R --> C0["Layers"]
    C0 --> D0["L3 IP: addressing, routing<br/>L4 TCP, UDP, QUIC<br/>L7 HTTP, DNS, WebSockets, WebRTC"]
    R --> C1["Transport"]
    C1 --> D1["TCP by default: reliable, ordered<br/>UDP: live, loss-tolerant data<br/>Browsers: no raw UDP, plan a fallback"]
    R --> C2["HTTP"]
    C2 --> D2["Stateless<br/>GET, PUT, DELETE idempotent; POST not<br/>4xx client fault, 5xx server fault<br/>HTTPS, but never trust the body"]
    R --> C3["API styles"]
    C3 --> D3["REST default<br/>GraphQL: clients need different data<br/>gRPC: fast internal service calls"]
    R --> C4["Push to clients"]
    C4 --> D4["SSE: server to client<br/>WebSockets: two-way, justify it<br/>WebRTC: audio/video calls only"]
    R --> C5["Load balancing"]
    C5 --> D5["Client-side: registry, DNS<br/>L7 for HTTP, L4 for WebSockets<br/>Round robin; least connections for long-lived<br/>Health checks remove dead servers"]
    R --> C6["Latency"]
    C6 --> D6["Physics: NY to London 56 ms minimum<br/>CDN for cacheable data<br/>Regional partitioning, data near users"]
    R --> C7["Failures"]
    C7 --> D7["Timeouts<br/>Retry: exponential backoff + jitter<br/>Idempotency keys<br/>Circuit breaker: closed, open, half-open"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. How Much Networking Interviews Need

- Networking is deep in **infrastructure / distributed systems** interviews; for **product** interviews you need the surface level plus good defaults.
- Know the defaults and the reasons to break them. Interviewers sometimes probe whatever hurt them recently (load balancers, CDNs), so have one level of depth ready.

---

## 2. The Three Layers That Matter

Layers are abstractions: each one lets the layer above ignore details below. You use the next layer down the way you use `open()` on a file without driving the disk yourself.

```mermaid
flowchart TB
    L7["Layer 7 · Application<br/>DNS, HTTP, WebSockets, WebRTC"]
    L4["Layer 4 · Transport<br/>TCP, UDP, QUIC"]
    L3["Layer 3 · Network<br/>IP: addressing and routing"]
    L7 --> L4 --> L3
```

| Layer | Job | Protocols |
|---|---|---|
| **L3 Network** | Address machines, route packets between networks, best-effort delivery | IP (InfiniBand in ML clusters) |
| **L4 Transport** | End-to-end delivery between applications: reliability, ordering, flow control (or none) | TCP, UDP, QUIC |
| **L7 Application** | What the app actually says | DNS, HTTP, WebSockets, WebRTC |

**Where code runs:** L7 runs in **user space** (your app; flexible, easy to change). Lower layers run in the **OS kernel** (hard to change, very efficient).

---

## 3. What Happens in One Web Request

```mermaid
sequenceDiagram
    participant C as Client
    participant D as DNS
    participant S as Server
    C->>D: resolve example.com
    D-->>C: IP address
    C->>S: SYN
    S-->>C: SYN-ACK
    C->>S: ACK (TCP connection open)
    C->>S: HTTP GET /page
    S-->>C: HTTP 200 + body
    C->>S: FIN
    S-->>C: ACK
    S->>C: FIN
    C-->>S: ACK (connection closed)
```

1. **DNS** turns a name into an IP address.
2. **TCP three-way handshake:** SYN → SYN-ACK → ACK.
3. **HTTP request**, server processing (the only part most engineers think about), **HTTP response**.
4. **TCP teardown:** FIN / ACK in each direction (four steps).

**Three things to take away**
- **You get reliability for free.** TCP gives ordered, checked delivery; IP and routers find the server. The app doesn't worry about either.
- **One "request" is many packets and round trips.** Each adds latency; the higher up the stack, the more processing. This matters for load balancers.
- **A connection is state on both sides.** Without keep-alive or HTTP/2 multiplexing, every request pays the setup cost again. Systems needing long-lived connections (real-time updates) must plan for that state.

---

## 4. Network Layer: IP

- Machines get IP addresses (often from DHCP at boot). Inside a private network you can use any addresses.
- To be reachable from the internet you need **public, routable IPs** allocated by a regional internet registry. Internet routing knows which organisation owns which ranges and sends packets there.
- Interview depth needed: very little. Know IPs exist, public vs private, and DNS maps names to them.

---

## 5. Transport Layer: TCP vs UDP

### UDP: fast, no promises
- **Connectionless:** no handshake.
- **No delivery guarantee:** packets can vanish silently.
- **No ordering:** packets can arrive shuffled.
- **Low overhead:** 8-byte header, minimal processing.
- The receiver sees source and destination IP/port; everything else is just bytes.
- **Good for:** live video, VoIP, online games, DNS lookups. For a voice call, a dropped packet is a tiny audio glitch; resending it late would be worse and would clog the network with acknowledgements.

### TCP: reliable, ordered, with overhead
- **Connection-oriented:** handshake first; the connection is a stateful **stream**.
- **Reliable, ordered delivery:** messages in one connection arrive in order; unacknowledged data is resent.
- **Flow control:** doesn't overwhelm a slow receiver.
- **Congestion control:** backs off when the network is congested.
- **Good for:** everything where correctness matters, which is almost everything.

| | UDP | TCP |
|---|---|---|
| Connection | None | Handshake, stateful stream |
| Reliability | Best effort | Guaranteed |
| Ordering | None | In order |
| Flow / congestion control | No | Yes |
| Header | 8 bytes | 20-60 bytes |
| Speed | Faster | Slower (overhead) |
| Typical use | Streaming, games, VoIP, telemetry | Everything else |

**QUIC:** a newer transport (behind HTTP/3) that runs over UDP and gives TCP-like reliability with modern performance improvements. Treat it as "a better TCP, less universal". Mention only to performance-focused interviewers.

### Interview stance
- **Assume TCP** by default; you usually don't say it.
- You earn points by **correctly** arguing for UDP when it fits:
  - latency is critical (real-time, gaming),
  - some loss is acceptable (media),
  - very high-volume telemetry or logs,
  - no browser clients, or you have a plan for them.
- Real apps mix both: a video-call app uses TCP/HTTP for sign-in and call setup, and UDP (WebRTC) for the audio and video.

### The browser catch
Web pages can't open raw UDP sockets (browsers block it for security). WebRTC is the main exception. Native mobile apps can use UDP directly.

**Pattern (Facebook Live reactions):** app users get a real-time UDP stream of hearts; browser users get one small batched message every 1-2 s over HTTP (e.g. `{"hearts": 347}`), and the UI spreads the animation over the interval so it still looks live. Batching also cuts fan-out cost massively.

---

## 6. HTTP and HTTPS

**HTTP** is a request-response protocol and is **stateless**: each request stands alone. Keep as much of your system stateless as you can; a simple HTTP server is basically a function of the request.

A request/response has: **method**, **status code**, **headers** (key-value metadata), **body**.

### Methods

| Method | Meaning | Idempotent? |
|---|---|---|
| GET | Read (no body) | Yes |
| POST | Create / send data | **No** → use an idempotency key |
| PUT | Replace / update | Yes |
| PATCH | Partial update | Not necessarily |
| DELETE | Remove | Yes |

### Status codes to know

| Code | Meaning |
|---|---|
| 200 OK | Success |
| 201 Created | Success, new resource created |
| 301 / 302 | Moved permanently / temporarily (URL shortener redirects!) |
| 401 Unauthorized | Not authenticated |
| 403 Forbidden | Authenticated but not allowed |
| 404 Not Found | No such resource |
| 429 Too Many Requests | Rate limited |
| 500 Server Error | Bug or crash on the server |
| 502 Bad Gateway | Upstream server gave a bad response (seen at proxies and LBs) |

### Headers as good API design
Headers are open-ended key-value pairs, so new features can be added without breaking old clients. Example, **content negotiation**: the client sends `Accept-Encoding: gzip, br`; the server picks the best one it supports and says which in `Content-Encoding`. Old clients still work; new ones get better compression.

### HTTPS
- HTTP + **TLS** encryption: protects against eavesdropping and man-in-the-middle attacks. Every public site uses it.
- **Encrypted ≠ trustworthy.** The body can still be crafted by an attacker. Never use a `userId` from the request body to load data; take identity from the auth token, and validate anything you accept.

---

## 7. API Styles: REST, GraphQL, gRPC

### REST (default)
- Model **resources** (like tables or files) and use HTTP methods on them, usually with JSON bodies.
- Core entities from the delivery framework usually become the resources.

```
GET    /users/{id}          → User
PUT    /users/{id}          → User      (update)
POST   /users               → User      (create; server assigns the id)
GET    /users/{id}/posts    → Post[]    (nested = relationship)
```

- **Operations are not resources.** `updateUser` → `PUT /users/{id}`. `startGame` → `PATCH /games/{id}` with `{ "status": "started" }`.
- **Weakness:** JSON is slow to serialise; REST isn't the fastest for very high-throughput internal traffic. Rarely the real bottleneck.

### GraphQL
- Client sends a query naming exactly the fields and nested objects it needs; the server returns that shape.
- **Solves:**
  - **Under-fetching:** a page needs many REST calls (list of users, then 10 detail calls) → many round trips.
  - **Over-fetching:** endpoints return far more than needed "just in case" → slow, heavy responses.
  - Writing a new endpoint for every new screen.
- **Costs:** query execution can be slow and complex on the backend.
- **Interview stance:** usually murky value, because requirements are fixed and interviewers want to see specific query paths optimised. Bring it up only if the prompt is about flexibility or deliberately uncertain requirements.

### gRPC
- RPC framework from Google over **HTTP/2** using **Protocol Buffers**: a strict schema, binary encoding.
- The same `{id, name}` record is roughly 40 bytes as JSON vs about 15 bytes as protobuf: less bandwidth and less CPU to parse.
- `.proto` service definitions compile into client and server stubs in many languages; it also offers streaming, deadlines and client-side load balancing.
- **Use for internal service-to-service calls** when performance matters, especially when network time dominates. Benchmarks often show big throughput gains.
- **Not for public APIs:** binary, weaker tooling, no browser support.

**Common pattern:** REST at the edge for clients, gRPC between internal services. Using REST everywhere is also fine in most interviews; don't over-optimise the protocol before you've solved the real bottlenecks.

---

## 8. Pushing Data to Clients: SSE, WebSockets, WebRTC

### Server-Sent Events (SSE): server → client
- One long HTTP response that delivers many small messages over time (`data: {...}` lines), each handled as it arrives.
- Connections get cut by servers, LBs or proxies after a while. The browser's `EventSource` **reconnects automatically and sends the last event ID**; the server must replay missed events.
- Some networks buffer the stream and deliver it in one lump, which defeats the point.
- **Use for:** live auction prices, notifications, live scores, progress updates, anything one-way.

### WebSockets: two-way, persistent
- Starts as an HTTP request that **upgrades** the TCP connection to the WebSocket protocol, so cookies and headers from the HTTP session can be reused.
- After that, both sides send binary messages any time until someone closes it.
- No built-in message format: you define one (often JSON messages like `{"type":"send_message", ...}`), which is effectively your real-time API.
- **Every hop must support it:** firewalls, proxies and load balancers are frequent trouble spots.
- **Use for:** chat, multiplayer games, collaborative editing, high-frequency two-way traffic.
- **Don't use by default.** Persistent stateful connections at scale need extra infrastructure (connection registries, L4 LBs, reconnection logic). If request/response or SSE is enough, WebSockets are overkill and interviewers mark it down.

### WebRTC: peer-to-peer
- Browsers talk **directly** to each other; the only common application protocol here that uses **UDP**.
- Most devices are behind **NAT** and refuse inbound connections, so setup needs helpers:
  - **Signaling server:** peers find each other and exchange connection info.
  - **STUN:** discovers a peer's public IP and port ("hole punching").
  - **TURN:** relay server used when direct connection fails.

```mermaid
sequenceDiagram
    participant A as Peer A
    participant SG as Signaling server
    participant ST as STUN server
    participant B as Peer B
    A->>SG: register, find peers
    A->>ST: what is my public IP and port?
    ST-->>A: public address
    A->>SG: send my address to B
    SG->>B: A's address
    A->>B: direct peer-to-peer media
    Note over A,B: if direct fails, relay through TURN
```

- **Use for:** audio and video calls and conferencing. That's it, in interviews.
- Collaborative editors can use WebRTC + CRDTs, but you usually need a central server anyway (to store the document), so WebSockets are the normal answer.
- It's hard to get right and connections still drop. Candidates who reach for peer-to-peer designs often go off track.

---

## 9. Choosing a Protocol: Decision Guide

```mermaid
flowchart TB
    Q1{"Does the server need to<br/>push data unprompted?"} -- "No" --> REST["REST over HTTP<br/>(gRPC for fast internal calls)"]
    Q1 -- "Yes" --> Q2{"Does the client also send<br/>frequent real-time messages?"}
    Q2 -- "No" --> SSE["SSE"]
    Q2 -- "Yes" --> Q3{"Audio or video<br/>between users?"}
    Q3 -- "No" --> WS["WebSockets<br/>(L4 load balancer)"]
    Q3 -- "Yes" --> RTC["WebRTC"]
```

| Need | Pick | Example |
|---|---|---|
| CRUD, normal app traffic | REST | Orders, profiles, bookings |
| Fast internal calls | gRPC | Order service → inventory service |
| Many clients with different data shapes | GraphQL (rarely in interviews) | Big app with many screens and teams |
| Server → client updates | SSE | Auction price, order status, live score |
| Two-way real time | WebSockets | Chat, multiplayer game, live editor |
| Audio / video calls | WebRTC | Video conferencing |
| Lossy, very high-volume live data | UDP (with a browser fallback) | Live reactions, game state, telemetry |

---

## 10. Load Balancing

### Vertical vs horizontal
- **Vertical:** a bigger machine. Modern hardware is very powerful; often simpler than you'd think (see Numbers to Know).
- **Horizontal:** more machines. The usual interview pattern, and it requires something to tell clients which server to use: **load balancing**.

### Client-side load balancing
The client gets the server list from a registry and picks a server itself.

- **Fast:** no extra hop per request; only periodic list refreshes.
- **Redis Cluster:** nodes share cluster state via gossip. The client asks any node for the node and shard map, hashes the key, and sends the request straight to the right node. Wrong node → it gets a `MOVED` reply pointing to the right one.
- **DNS:** returns a rotated list of IPs, so different clients hit different servers. Also how you avoid the load balancer being a single point of failure: two LBs in different regions behind DNS.
- **Works when:** few clients that you control (internal services, gRPC has it built in), or many clients that can tolerate slow updates (DNS changes are limited by TTL).

### Dedicated load balancers
A server or device between clients and backends. Costs one extra hop, but gives instant server-list updates and fine routing control.

| | L4 load balancer | L7 load balancer |
|---|---|---|
| Works on | TCP/UDP: IPs and ports | HTTP: URL, headers, cookies |
| Connection | Client's TCP connection effectively goes through to one backend | **Terminates** the client connection, opens its own to backends |
| Speed | Very fast, little inspection | More CPU per request |
| Routing smarts | None (can't see the request) | Path-based, header-based, cookie stickiness, API-gateway-like |
| Best for | **WebSockets**, persistent connections, raw performance | **HTTP traffic** (REST, SSE, long polling) |

```mermaid
flowchart LR
    U["Clients"] --> DNS["DNS<br/>two LB IPs"]
    DNS --> L7["L7 LB<br/>HTTP: REST, SSE"]
    DNS --> L4["L4 LB<br/>WebSockets"]
    L7 --> A1["API servers"]
    L4 --> W1["WebSocket servers"]
```

### Health checks
- The LB stops sending traffic to servers that fail checks, and resumes when they recover. This automatic failover is why LBs are key to availability.
- **TCP check:** can the server accept a connection? Cheap.
- **HTTP (L7) check:** does `/health` return 200 (not 500, not a timeout)?

### Algorithms

| Algorithm | How | Use |
|---|---|---|
| Round robin | In turn | Stateless services (default) |
| Random | Random pick | Stateless services |
| **Least connections** | Fewest open connections | **SSE / WebSockets**, so one server doesn't pile up connections |
| Least response time | Fastest recent responses | Uneven request costs |
| IP hash | Hash of client IP | Simple session stickiness |

Round robin and random automatically start using new servers when you scale out.

### Real implementations
- **Hardware:** F5 BIG-IP (can handle hundreds of millions of requests/s).
- **Software:** HAProxy, NGINX, Envoy.
- **Cloud:** AWS ELB / ALB (L7) / NLB (L4), Google Cloud LB, Azure LB.
- Scaling the LB itself is rarely an interview topic. If LB throughput gets huge, mentioning hardware LBs is a fine answer.

---

## 11. Regions, Latency and CDNs

- Global systems use **several data centres per region** (availability zones, so one building's failure doesn't take you down), repeated in several regions worldwide.
- **Physics sets a floor on latency.** Light in fibre travels about 200,000 km/s. New York ↔ London is ~5,600 km, so a round trip is at least ~56 ms before any processing; a nearby server answers in under 1 ms.
- **Data locality:** keep the data a query needs close together **and** close to the user. A web server in New York reading a database in Los Angeles adds tens of ms to every query.

### CDN
- Servers in hundreds or thousands of cities (**edge locations**). If the edge can answer from cache, the user gets a very fast response.
- Works for data that's **cacheable**: images, video, static assets, and even some query results (e.g. popular search results), which also cuts backend load.

### Regional partitioning
- Split data and services by geography when users only need local data.
- **Uber:** a rider in Miami never needs a driver in New York. Millions of users globally, but only thousands per city. Group nearby cities into regions, give each region its own database and services in that geography: requests are served by regional services hitting a regional database.

---

## 12. Handling Failures

> **"The network is reliable" is a fallacy.** Calls fail, hang, or return garbage. Design for it.

### Timeouts and retries
- Set a **timeout** on every network call; give up and retry when it's exceeded.
- Retries fix **transient** failures, but only safely if the API is **idempotent**.

### Exponential backoff with jitter
- Immediate retries can pile load onto a struggling service and make things worse.
- **Exponential backoff:** wait longer after each failure (e.g. 100 ms, 200 ms, 400 ms ...).
- **Jitter:** add randomness so thousands of clients don't retry in lockstep.
- The phrase interviewers listen for: **"retry with exponential backoff"**; more senior rounds ask about **jitter**.

### Idempotency
- Retrying a payment without protection can charge $10 twice (or 200 times).
- **Idempotent** = calling it again has no extra effect. GET is naturally idempotent.
- For writes, add an **idempotency key**: a unique ID for the logical request. The server checks whether that key was already processed (or is in progress) and does the work only once.
  - Friendly APIs wait and return the original result to every duplicate caller.
  - Stricter APIs return an error saying the request already exists.
- Choosing the key: identify the **operation**, not the attempt. If a user can buy only one item per day, `userId + date` works; in general a client-generated UUID per checkout.

### Circuit breakers
**Cascading failure:** one service fails, and retries plus user traffic hammer it (or its dependencies) so hard it can't recover. Example: a database restarting one node at a time gets flooded by retries, so even the first node never comes up (**thundering herd**).

```mermaid
flowchart LR
    C["Closed<br/>calls go through"] -- "failures over threshold" --> O["Open<br/>fail fast, no calls"]
    O -- "after cool-down" --> H["Half-open<br/>allow a test call"]
    H -- "test succeeds" --> C
    H -- "test fails" --> O
```

- **Benefits:** fail fast instead of waiting for timeouts · less load on the struggling service · automatic recovery testing · quick fallback responses for users · one failure doesn't spread through the system.
- **Where:** calls to third-party APIs (payment gateways, FCM), database connections, service-to-service calls, slow or heavy operations, any network call that can fail.

---

## 13. Common Mistakes

| Mistake | Fix |
|---|---|
| Reaching for WebSockets by default | Justify with two-way, high-frequency traffic; otherwise REST or SSE |
| UDP without thinking about browsers | Name the browser fallback (batched HTTP/SSE) |
| GraphQL "because it's flexible" | Only when the prompt is about flexibility |
| gRPC for public APIs | REST outside, gRPC inside |
| L7 LB for WebSockets with no comment | L4 LB, least connections |
| Trusting `userId` in the body because it's HTTPS | Identity from the auth token; validate everything |
| Retries with no backoff or idempotency | Exponential backoff + jitter + idempotency key |
| Ignoring cross-region latency | Data locality, CDN, regional partitioning |
| LB as a single point of failure | Redundant LBs behind DNS |
| No answer to "what if this service goes down?" | Timeouts, retries, circuit breaker, fallback |

---

## 14. Interview Questions with Answers

**Q1. TCP or UDP for a chat app?**
TCP (via WebSockets). Messages must arrive, in order. UDP is for data where loss is fine and lateness is useless.

**Q2. When is UDP the right choice, and what's the catch?**
Real-time, loss-tolerant, high-volume data (voice, video, game state, telemetry). Browsers can't use raw UDP, so web clients need a fallback.

**Q3. Why is HTTP being stateless a good thing?**
Any server can handle any request, so you can add servers, use simple load balancing, and lose a server without losing user state.

**Q4. 401 vs 403?**
401: not authenticated (who are you?). 403: authenticated but not allowed.

**Q5. 301 vs 302 for a URL shortener?**
301 is permanent and browsers cache it (less load, but you lose click analytics). 302 is temporary, so every click comes back to you (analytics work, more load).

**Q6. When would you choose gRPC over REST?**
Internal service-to-service calls where efficiency matters: binary protobuf, HTTP/2, strong typing, streaming. Keep REST for public clients.

**Q7. SSE vs WebSockets?**
SSE: one-way server → client over plain HTTP, auto-reconnect, simple. WebSockets: two-way, persistent, more infrastructure. Use SSE unless clients also stream data back frequently.

**Q8. How does a WebSocket connection start?**
An HTTP request asks to upgrade; the server agrees; the same TCP connection switches to the WebSocket protocol.

**Q9. Why use an L4 load balancer for WebSockets?**
It keeps a client's long-lived TCP connection pinned to one backend cheaply. L7 LBs terminate and inspect HTTP, which suits request/response traffic better.

**Q10. Which LB algorithm for WebSocket servers and why?**
Least connections, so new long-lived connections go to the least loaded server instead of piling up on one.

**Q11. What is client-side load balancing and when does it fit?**
The client fetches the server list and picks a server itself (Redis Cluster, gRPC, DNS). Fits internal services with controlled clients, or huge client counts that tolerate slow updates.

**Q12. How do you avoid the load balancer being a single point of failure?**
Run several LBs (ideally in different zones or regions) and spread clients across them with DNS.

**Q13. Why can't you get under ~56 ms between New York and London?**
Light in fibre covers about 200,000 km/s; 5,600 km each way gives ~56 ms round trip before any processing.

**Q14. How do you reduce latency for global users?**
CDN for cacheable content, servers and data in multiple regions, regional partitioning so requests stay local, keep data close to the compute that uses it.

**Q15. Why exponential backoff with jitter?**
Backoff gives the failing service room to recover; jitter stops all clients retrying at the same moment and creating load spikes.

**Q16. How do you make a payment API safe to retry?**
Client sends an idempotency key per logical payment; the server records it and returns the original result for repeats instead of charging again.

**Q17. Explain the circuit breaker states.**
Closed (normal), open (fail fast after too many failures), half-open (after a cool-down, try a test request; success closes it, failure re-opens it).

**Q18. What is a thundering herd?**
A flood of simultaneous requests (often retries) hitting a service as it tries to recover, keeping it down.

---

## 15. Practice Drills

Pick the protocol, the load balancer type and the failure handling. Answers below.

1. A live cricket score page with millions of viewers and a "reactions" counter.
2. A ride-sharing app: drivers send location every 4 s; riders watch the car move.
3. A payments service calling an external payment gateway that sometimes times out.

**Answers (one acceptable version)**
1. Score updates: **SSE** (one-way push, reconnect with last event ID) behind an **L7 LB** with least connections; heavy caching / CDN for the score page. Reactions: batch counts every 1-2 s, animate on the client; lost reactions are fine, score updates are not.
2. Driver → server: frequent small updates; HTTP POST every 4 s is fine (or a WebSocket if two-way messaging is needed). Rider screen: **SSE or WebSocket** push from a location service. **Regional partitioning** by city. L4 LB if WebSockets.
3. **Timeout** on every call, **retry with exponential backoff + jitter**, an **idempotency key** per payment so retries don't double-charge, a **circuit breaker** around the gateway with a "payment pending" fallback, and reconciliation with the gateway's records.

# M02.2 · API Design

**Module 2 of 12 · Foundations · Lesson 2 of 4** · Read 29 Dec 2026

> **Source:** Hello Interview course, Foundations → API Design, summarised in my own words, with my own examples (Zomato-style food ordering) and interview Q&A.
>
> **The one thing to remember:** interviewers rarely care about a perfect API. They want a **reasonable** one in **about 5 minutes**, then you move on to the hard parts. Candidates lose more by over-spending time here than by under-spending.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. How Much API Design Matters](#1-how-much-api-design-matters)
- [2. Choosing the Protocol](#2-choosing-the-protocol)
- [3. REST: Resource Modeling](#3-rest-resource-modeling)
- [4. REST: HTTP Methods and Idempotency](#4-rest-http-methods-and-idempotency)
- [5. REST: Where Input Goes](#5-rest-where-input-goes)
- [6. REST: Returning Data](#6-rest-returning-data)
- [7. GraphQL in Interviews](#7-graphql-in-interviews)
- [8. RPC and gRPC in Interviews](#8-rpc-and-grpc-in-interviews)
- [9. The Nine Design Principles](#9-the-nine-design-principles)
- [10. Common Patterns](#10-common-patterns)
- [11. Security](#11-security)
- [12. Worked Example: Food Ordering API in 5 Minutes](#12-worked-example-food-ordering-api-in-5-minutes)
- [13. Common Mistakes](#13-common-mistakes)
- [14. Interview Questions with Answers](#14-interview-questions-with-answers)
- [15. Practice Drills](#15-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Time budget** | ~5 minutes. Reasonable, not perfect |
| **Protocol** | Say "I'll use REST" and move on. GraphQL if the prompt hints at different clients needing different data. gRPC for internal service calls (mention in the HLD, not in the API step) |
| **Real-time** | WebSockets / SSE are persistent connections, not request APIs. Add them separately |
| **Resources** | = core entities. **Plural nouns**, never verbs (`/bookings`, not `/bookTicket`) |
| **Path vs query** | **Required** to identify the thing → path (`/restaurants/{id}/menu`). **Optional** filter → query (`/orders?status=DELIVERED`) |
| **Body** | The actual data you create or update; anything big or sensitive |
| **Idempotent** | GET, PUT, DELETE: yes. POST: no. PATCH: depends ("set" yes, "append" no) |
| **Status codes** | 200, 201, 400, 401, 404, 500. Know 4xx = client's fault, 5xx = server's fault |
| **Principles** | Resources not actions · consistent · no surprises · stateless · safe retries · paginate lists · secure by default · evolve without breaking · actionable errors |
| **Pagination** | Offset is fine in most interviews; cursor for live / high-volume feeds. **Always cap page size** |
| **Filter / sort** | `?status=...&sort=-createdAt` (minus = descending). Same names on every endpoint |
| **Idempotency key** | Header `Idempotency-Key: <uuid>` on POSTs that create bookings, orders, payments. Server stores key → result |
| **Errors** | One envelope everywhere: `{ "error": { "code": "...", "message": "..." } }` |
| **Versioning** | `/v1/...` in the URL (safe default). Header versioning is the alternative |
| **Auth** | JWT for users (stateless, carries user ID and role) · API keys for servers and third-party developers · user ID from the token, never the body |
| **Authorization** | Check "can **this** user act on **this** resource?" (own order or admin). RBAC = roles → permissions |
| **Rate limits** | Per user, per IP, per endpoint; at the gateway; 429 when exceeded. One sentence unless asked |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("API<br/>Design"))
    R --> C0["Protocol"]
    C0 --> D0["REST default<br/>GraphQL if clients need different data<br/>gRPC internal<br/>SSE or WebSockets for push"]
    R --> C1["Resources"]
    C1 --> D1["Plural nouns, never verbs<br/>Path when the parent is required<br/>Query param when the filter is optional"]
    R --> C2["Methods"]
    C2 --> D2["GET, PUT, DELETE idempotent<br/>POST not idempotent<br/>PATCH depends: set yes, append no"]
    R --> C3["Input"]
    C3 --> D3["Path: which resource<br/>Query: how to return it<br/>Body: the data itself"]
    R --> C4["Principles"]
    C4 --> D4["Consistent names · least surprise · stateless<br/>Safe retries · paginate with a max size<br/>Secure by default · don't break clients<br/>Actionable errors"]
    R --> C5["Patterns"]
    C5 --> D5["Offset or cursor pagination<br/>?status=...&sort=-createdAt<br/>Idempotency-Key header<br/>Error envelope: code + message<br/>Version in URL: /v1"]
    R --> C6["Security"]
    C6 --> D6["Authentication: who are you<br/>Authorization: may you touch this<br/>JWT for users, API keys for servers<br/>RBAC roles · rate limit with 429"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6 cat
    class D0,D1,D2,D3,D4,D5,D6 det
```

---

## 1. How Much API Design Matters

- It's one step of the delivery framework, about **5 minutes**.
- Most interviewers just check that the API is sensible and covers the functional requirements.
- It matters **more** for frontend / product-engineering roles and junior roles (less distributed-systems depth expected, more time on APIs).
- **Don't** list internal service-to-service APIs in this step. Cover the user-facing ones; mention "internal calls use gRPC" later in the high-level design if relevant.

---

## 2. Choosing the Protocol

```mermaid
flowchart TB
    S{"Who calls it?"} -- "Users / public clients" --> Q{"Do different clients need<br/>very different data shapes?"}
    S -- "Our own internal services" --> RPC["gRPC<br/>fast, typed, binary"]
    Q -- "No" --> REST["REST (default)"]
    Q -- "Yes, interviewer stresses it" --> GQL["GraphQL"]
    REST --> RT{"Need live server push?"}
    RT -- "Yes" --> PUSH["Add SSE or WebSockets"]
```

| Protocol | Thinks in | Pick when |
|---|---|---|
| **REST** | Resources (things) | Default: CRUD for web and mobile apps (~90% of cases) |
| **GraphQL** | One endpoint + a query language | Web and mobile need very different data; interviewer mentions over-/under-fetching or fast frontend iteration |
| **RPC (gRPC, Thrift)** | Actions (function calls) | Internal microservices, performance-critical, many languages, streaming |

Interview line: *"I'll use REST for the public API. Internal services can talk gRPC if latency matters."*

---

## 3. REST: Resource Modeling

**Resources are your core entities.** For food ordering: restaurants, menu items, orders, payments, reviews.

```
GET   /restaurants                     list restaurants
GET   /restaurants/{id}                one restaurant
GET   /restaurants/{id}/menu-items     menu of that restaurant
POST  /orders                          place an order
GET   /orders/{id}                     one order (status, rider)
POST  /orders/{id}/reviews             review a delivered order
```

**Rules**
- Name **things that exist**, not what users do. "Place order" is `POST /orders`, not `/placeOrder`.
- **Plural nouns** (`/orders`). Few interviewers care, but it costs nothing.

**Nested vs flat**

| Use | When | Example |
|---|---|---|
| **Nested / path parameter** | The parent is **required** for the query to make sense | `/restaurants/{id}/menu-items`: a menu always belongs to one restaurant |
| **Flat + query parameter** | The filter is **optional**, one of many | `/orders?restaurantId=12&status=PREPARING`: all orders, or filtered any way |

**Operations that aren't CRUD:** model them as a state change on a resource. "Cancel order" → `PATCH /orders/{id}` with `{ "status": "CANCELLED" }` (or `POST /orders/{id}/cancellation` if cancelling creates a record with a reason and refund).

---

## 4. REST: HTTP Methods and Idempotency

**Idempotent** = repeating the request leaves the server in the same final state. It matters because networks fail and clients retry.

| Method | Use | Idempotent? | Example |
|---|---|---|---|
| **GET** | Read, never changes data | ✅ | `GET /orders/{id}` |
| **POST** | Create; server assigns the ID | ❌ each call creates another | `POST /orders` |
| **PUT** | Replace the whole resource (or create at a known ID) | ✅ same data → same state | `PUT /users/{id}` full profile |
| **PATCH** | Change some fields | ⚠️ depends: "set email = X" ✅, "append item" ❌ | `PATCH /users/{id}` `{email}` |
| **DELETE** | Remove | ✅ stays deleted (first call 204, later 404) | `DELETE /carts/{id}/items/{itemId}` |

POST and non-idempotent PATCH are the ones that need **idempotency keys** (section 10).

---

## 5. REST: Where Input Goes

| Place | Role | Use for | Example |
|---|---|---|---|
| **Path parameter** | Structural: *which* resource | Required identifiers | `/orders/789` |
| **Query parameter** | Modifier: *how* to return it | Optional filters, sorting, pagination, flags | `/restaurants?city=Pune&cuisine=bengali&limit=20` |
| **Request body** | Payload: *the data* | What you create or update; large or sensitive data | Order items, address, payment method |

Query syntax: first parameter after `?`, the rest joined with `&`.

**Putting it together**
```
POST /restaurants/12/orders?notifyByWhatsapp=true
Idempotency-Key: 3f9c...
{
  "items": [ { "menuItemId": "m1", "qty": 2 }, { "menuItemId": "m7", "qty": 1 } ],
  "addressId": "a3",
  "paymentMethod": "UPI"
}
```
Restaurant ID in the path (required), notification flag in the query (optional behaviour), order contents in the body (the data). The customer is **not** in the body: it comes from the token.

---

## 6. REST: Returning Data

A response = **status code** + **body** (usually JSON).

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created (after POST) |
| 400 | Bad request (invalid input) |
| 401 | Not authenticated |
| 403 | Authenticated but not allowed |
| 404 | Not found |
| 429 | Rate limited |
| 500 | Server error |

Interviewers care that you know **4xx = client mistake, 5xx = server mistake**. Writing `4xx` or `2xx` on the whiteboard is fine.

---

## 7. GraphQL in Interviews

**Why it exists:** Facebook's mobile and web apps needed different data from the same backend. With REST you either keep adding endpoints per screen (endpoint sprawl) or return everything to everyone (mobile downloads data it never uses).

**How it works:** one endpoint; the client sends a query describing the exact shape it wants; the server returns exactly that.

```graphql
query {
  restaurant(id: "12") {
    name
    rating
    menuItems { name price isVeg }
  }
}
```

You design a **schema** (types and their relationships) instead of endpoints:

```graphql
type Restaurant { id: ID!  name: String!  menuItems: [MenuItem!]! }
type MenuItem   { id: ID!  name: String!  price: Int! }
type Query      { restaurant(id: ID!): Restaurant
                  restaurants(limit: Int, after: String): [Restaurant!]! }
```

**Gotchas to know**
- **N+1 problem:** fetching 100 restaurants then each one's menu separately = 101 queries instead of 2. Fix with batching (the **DataLoader** pattern). The biggest GraphQL pitfall.
- **Field-level authorization:** you secure individual fields in resolvers, not whole endpoints.
- More backend complexity: query parsing, validation, harder caching.

**When to bring it up:** the interviewer mentions different clients needing different data, over-/under-fetching, or frontend teams iterating without backend changes. Otherwise REST.

---

## 8. RPC and gRPC in Interviews

- **Action-oriented:** you call remote functions as if local: `getOrder(orderId)`, `checkPermission(userId, resource)`. Some internal operations (permission checks, price calculation) don't map naturally to resources, and RPC fits them better.
- **gRPC** = Protocol Buffers (binary) + HTTP/2. **Apache Thrift** (from Facebook) is another RPC framework.
- A `.proto` file defines the service; code is generated for every language, so a Go service and a Java service get **compile-time type safety**.

```proto
service OrderService {
  rpc GetOrder (GetOrderRequest) returns (Order);
  rpc CreateOrder (CreateOrderRequest) returns (Order);
}
message GetOrderRequest { string order_id = 1; }
```

**Pick RPC when:** performance is critical · type safety matters · it's service-to-service · you need streaming (gRPC supports two-way streams).

**Typical split:** REST for the mobile and web clients; gRPC between order, payment and inventory services. In the interview's API step, show only the public REST API.

---

## 9. The Nine Design Principles

Interviewers judge "clean API" against these. Don't recite them; **use them as reasons** for your choices ("idempotency key here so a retry can't place the order twice").

| # | Principle | In practice |
|---|---|---|
| 1 | **Resources, not actions** | `/getUserOrders` → `GET /users/{id}/orders`; `/processPayment` → `POST /payments` |
| 2 | **Consistent everywhere** | Same names, parameters and response shapes. Not `?status=` on one endpoint and `?state=` on another |
| 3 | **Least surprise** | Use HTTP normally: GET never changes data; 200 means success, not `{ "success": false }` |
| 4 | **Stateless** | Each request carries token, parameters, payload. Any server handles any request, so scaling is just adding servers behind a load balancer. (Why JWTs are popular) |
| 5 | **Retries are safe** | GET/PUT/DELETE are naturally; POSTs that create bookings, orders, payments get idempotency keys |
| 6 | **Paginate anything that grows** | Every list endpoint paginated from day one, with a **max page size** so `?limit=100000` can't hurt the DB |
| 7 | **Secure by default** | Every endpoint needs a valid token unless deliberately public; check the caller may act on this resource; rate limit |
| 8 | **Evolve without breaking clients** | Adding a field is safe. Renaming, removing or changing meaning breaks old app versions (which live for years) → versioning |
| 9 | **Actionable errors** | Right status class + machine-readable code + human message |

---

## 10. Common Patterns

### Pagination

| | Offset | Cursor |
|---|---|---|
| Request | `/orders?offset=20&limit=10` (rows 21-30) | `/orders?limit=10`, then `/orders?cursor=<last_id>&limit=10` |
| How | Skip N rows | Start after a pointer to the last record seen (ID or timestamp, often encoded) |
| Good | Simple; "jump to page 5" works | Stable when new rows arrive; fast at any depth |
| Bad | New rows shift pages → duplicates or missed items; deep offsets are slow | No random page jumps; a bit more work |
| Use in interviews | Most cases | Live feeds, chat history, high-volume lists, or if asked |

Response shape for cursor pagination:
```json
{ "orders": [ ... ], "nextCursor": "ord_01HV..." }
```

**What matters most:** that you included pagination at all. Mention the page-size cap.

### Filtering and sorting
- Query parameters: `/orders?status=DELIVERED&city=Pune`, `/orders?sort=-createdAt` (leading minus = descending).
- The real design work is **consistency**: if orders filter by `status`, payments filter by `status` too. Show one filtered endpoint and say the same conventions apply everywhere.

### Idempotency keys
Scenario interviewers love: the user taps "Place order", the request times out, the app retries. Was the first one processed? Without protection: two orders, two charges.

```
POST /orders
Idempotency-Key: 8e03978e-740c-4c2e-abd1-52f427d5c177
{ "items": [...] }
```

- The **client** generates one key per **logical operation** (one checkout), reused on every retry.
- The **server** stores key → result. A repeat with the same key gets the **stored response**; nothing is processed twice.
- This is how Stripe's API handles payment retries.
- Mention it whenever the design has **payments, bookings or orders**. It shows you think past the happy path.

### Consistent error envelope
```json
{ "error": { "code": "ITEM_OUT_OF_STOCK", "message": "Paneer Tikka is no longer available" } }
```
- `code`: stable string the app can branch on (show "remove item" when it sees `ITEM_OUT_OF_STOCK`).
- `message`: for humans; can change freely.
- Same shape on every endpoint. In the interview: one sentence.

### Versioning

| | URL versioning | Header versioning |
|---|---|---|
| Looks like | `/v1/orders`, `/v2/orders` | `API-Version: 2` or `Accept-Version: v2` |
| Good | Obvious, easy to route and test | Cleaner URLs, more "HTTP-correct" |
| Bad | Version in every URL | Less visible, harder to test in a browser |
| Interview pick | ✅ default | Only if asked |

Many interview answers skip versioning entirely; it matters in practice but rarely in the round.

---

## 11. Security

### Authentication vs authorization
- **Authentication:** *who* is calling? (valid token for sparsh@example.com)
- **Authorization:** *may they do this to this resource?* (Sparsh can cancel **his** order, not anyone's)

### API keys vs JWTs

| | API key | JWT |
|---|---|---|
| What | Long random secret string, looked up in your DB | Signed token containing user ID, role, expiry |
| Verify by | DB lookup of the key | Checking the signature; no DB lookup needed |
| Carries user context | No (identifies an application) | Yes |
| Expires | Not by itself | Yes (`exp`) |
| Use for | Server-to-server calls, third-party developer access | **User sessions** in web and mobile apps |
| Never for | End users of a consumer product | — |

```json
// JWT payload (signed by the server)
{ "userId": "u123", "role": "customer", "exp": 1767225600 }
```

JWTs suit distributed systems: any service with the verification key (e.g. the API gateway) can validate the token on its own and pass the user ID downstream.

**Interview depth:** say which endpoints need authentication and that you'd use JWTs (or a session stored in a DB). Rarely more.

### Role-based access control (RBAC)
Users get roles; roles get permissions.

| Role | Can |
|---|---|
| customer | Place orders, see own orders, write reviews |
| restaurant_owner | Edit own menu, accept or reject orders for own restaurant |
| admin | Everything |

For `GET /orders/{id}`: (1) valid JWT? (2) caller owns the order, or is the restaurant on it, or is admin? At most, note which roles can call which endpoints.

### Rate limiting
- **Per user:** e.g. 1,000 requests/hour per logged-in user.
- **Per IP:** stricter for unauthenticated traffic.
- **Per endpoint:** e.g. only a few order or booking attempts per minute (stops scalping and bots).
- Usually enforced at the **API gateway** or middleware; return **429**.
- One sentence in the interview unless they ask about algorithms (see the draft rate-limiting note).

---

## 12. Worked Example: Food Ordering API in 5 Minutes

Functional requirements: browse restaurants near me · view a menu · place an order and pay · track the order.

```
GET   /v1/restaurants?lat=..&lng=..&cuisine=..&cursor=..&limit=20   → { restaurants: Restaurant[], nextCursor }
GET   /v1/restaurants/{restaurantId}/menu-items                     → MenuItem[]
POST  /v1/orders                                                    → 201 Order { status: PENDING_PAYMENT }
      Idempotency-Key: <uuid>
      { restaurantId, items: [{ menuItemId, qty }], addressId }
POST  /v1/orders/{orderId}/payments                                 → Payment
      Idempotency-Key: <uuid>
      { method: "UPI" }
GET   /v1/orders/{orderId}                                          → Order { status, riderLocation }
```

What to say while writing it (about 60 seconds of talking):
- "REST, JSON, versioned under `/v1`."
- "The customer comes from the JWT, never the body. `GET /orders/{id}` checks the caller owns the order."
- "Both POSTs take an idempotency key so a retry can't create two orders or two charges."
- "Lists are cursor-paginated with a max page size."
- "Live tracking: polling `GET /orders/{id}` first; I'll switch to SSE if the interviewer wants real-time."
- "Errors use one envelope with a machine-readable code. Rate limits at the gateway."

Then **move on** to the high-level design.

---

## 13. Common Mistakes

| Mistake | Fix |
|---|---|
| Spending 10+ minutes on APIs | ~5 minutes, then high-level design |
| Verbs in URLs (`/placeOrder`, `/getMenu`) | Nouns + HTTP methods |
| `userId` in the body or path for "my" data | Identity from the token |
| Payment attached to the wrong resource | Attach to what's being paid for (order, booking) |
| No pagination on list endpoints | Always paginate; cap page size |
| Calling PATCH idempotent | Depends on the operation |
| GraphQL "because it's modern" | Only with a clear over-/under-fetching reason |
| Listing every internal endpoint | Public API only; mention gRPC inside later |
| `200` with `{ "success": false }` | Correct 4xx/5xx status + error envelope |
| No idempotency key on orders, bookings, payments | Always add it there |

---

## 14. Interview Questions with Answers

**Q1. REST, GraphQL or gRPC for a food-delivery app?**
REST for the public API (simple CRUD, great tooling). gRPC between internal services if latency matters. GraphQL only if many clients need very different data.

**Q2. Path parameter or query parameter for filtering orders by restaurant?**
Query (`/orders?restaurantId=12`) if it's one optional filter among many; path (`/restaurants/12/orders`) if you always list orders within one restaurant.

**Q3. Which HTTP methods are idempotent?**
GET, PUT, DELETE. POST isn't. PATCH depends on whether it sets a value or applies a relative change.

**Q4. Why is DELETE idempotent if the second call returns 404?**
Idempotency is about server state, not the response code. After one or many calls, the resource is gone.

**Q5. How do you stop a retried POST from creating two orders?**
Client sends an `Idempotency-Key` per logical order; server stores key → result and returns the stored result for repeats.

**Q6. Offset or cursor pagination?**
Offset is simple and fine for most cases. Cursor for live or large lists, because new rows don't shift pages and deep pages stay fast.

**Q7. Why cap page size?**
So a client can't request `?limit=100000` and overload the database.

**Q8. What is the N+1 problem in GraphQL?**
Resolving a list then each item's related data separately: 1 query for the list + N for the children. Fixed by batching (DataLoader).

**Q9. API key vs JWT?**
API keys identify applications (server-to-server, third-party developers). JWTs identify users, carry context like role and expiry, and can be verified without a DB lookup.

**Q10. Authentication vs authorization?**
Authentication proves who you are; authorization checks whether you may perform this action on this resource.

**Q11. What breaks old clients?**
Renaming or removing fields, or changing what a field means. Adding new optional fields is safe.

**Q12. How would you version the API?**
URL versioning (`/v1/...`) by default: obvious and easy to route. Header versioning keeps URLs clean but is less visible.

**Q13. Why should the API be stateless?**
Any server can handle any request, so you scale by adding servers behind a load balancer; no session affinity needed.

**Q14. What should an error response contain?**
A correct status code (4xx vs 5xx), a stable machine-readable code, and a human-readable message, in the same shape everywhere.

**Q15. Where does rate limiting live and what does it return?**
At the API gateway or middleware, per user / IP / endpoint; it returns 429 Too Many Requests.

---

## 15. Practice Drills

Design the public API in under 5 minutes. Answers below.

1. A URL shortener: create short links, redirect, see click counts.
2. A cab app: request a ride, cancel it, see the driver's location.
3. A review site: post a review of a restaurant, list reviews newest first, like a review.

**Answers (one acceptable version)**
1. `POST /v1/urls { longUrl, customAlias? }` → `201 { shortCode, shortUrl }` · `GET /{shortCode}` → `302 Location: longUrl` · `GET /v1/urls/{shortCode}/stats` → `{ clicks }` (owner only).
2. `POST /v1/rides { pickup, drop }` + Idempotency-Key → `201 Ride { status: SEARCHING }` · `PATCH /v1/rides/{rideId} { status: "CANCELLED" }` · `GET /v1/rides/{rideId}` → `{ status, driver, driverLocation }` (poll, or SSE for live updates).
3. `POST /v1/restaurants/{id}/reviews { rating, text }` · `GET /v1/restaurants/{id}/reviews?sort=-createdAt&cursor=..&limit=20` · `PUT /v1/reviews/{reviewId}/likes/me` (PUT makes liking idempotent; `DELETE` the same path to unlike).

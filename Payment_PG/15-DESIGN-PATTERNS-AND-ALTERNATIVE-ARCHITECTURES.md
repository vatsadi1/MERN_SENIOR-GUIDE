# 15 — Design Patterns and Alternative Architectures

> Every pattern below is verified as **actually implemented** in `backend/src/modules/payments/` and its shared infrastructure.

---

## 1. Patterns Implemented in MDP

| Pattern | Where Used in Code | Problem Solved | Key Trade-off |
| :--- | :--- | :--- | :--- |
| **Facade / Adapter** | `PhonePeClient` (`phonepe.client.js`) | Insulates business logic from `@phonepe-pg/pg-sdk-node`, adds 10s timeouts, simulation mode, & error wrapping | Slight boilerplate wrapper; massive payoff when upgrading/switching gateways |
| **Service Layer + Thin Controller** | `payments.controller.js` → `PaymentService` | Keeps HTTP parsing separate from transaction/lock/settlement logic | Service file grows large (`3494` lines) without sub-service splitting |
| **Singleton** | `export const phonePeClient`, `export const paymentService` | Reuses PhonePe SDK OAuth client & stateless service methods across requests | Requires careful `mock.method` cleanup in unit tests |
| **Finite State Machine (FSM)** | `PAYMENT_STATUS_TRANSITIONS`, `buildStatusTransitionFilter`, `pre('validate')` | Eliminates illegal status jumps (e.g. `COMPLETED → FAILED`) | Adding a new status requires updating transition maps & tests |
| **Distributed Mutex + Watchdog** | `acquireRedisLock` (`redisLock.js`) | Serializes concurrent double-taps, webhook vs poll races, and leader workers | Requires Redis; gracefully bypassed to DB CAS when Redis is unavailable |
| **Two-Tier Idempotency** | Redis cache + `{ customer, idempotencyKey }` partial unique index | Safe client retries without duplicate PhonePe sessions | Clients must generate & reuse `Idempotency-Key` per attempt |
| **Transactional Outbox + Observer** | `OutboxEvent`, `outbox.service.js`, `eventBus`, `subscribers/index.js` | Solves dual-write crash loss with at-least-once delivery & backoff retries | Subscribers must be idempotent; events are eventually consistent |

---

## 2. Key Architectural Trade-Offs & Alternatives

### A. Redis Locking + MongoDB CAS vs MongoDB-Only Locking
- **MDP Choice:** Redis `SET NX PX` as fast Layer 1 + MongoDB partial unique index & CAS `findOneAndUpdate` as durable Layer 2.
- **Why:** Redis rejects double-clicks in `<1ms` before creating DB/PhonePe load, while MongoDB still guarantees correctness if Redis goes down.

### B. Webhooks + Active Polling + Worker vs Webhook-Only
- **MDP Choice:** All three combined (`POST /webhook`, `GET /status/:orderId`, `payments.worker.js`), all converging on `settleCapturedPayment`.
- **Why:** Webhooks can be delayed or blocked in dev; polling gives instant UI feedback; the 60s worker heals abandoned/timeout sessions.

### C. Transactional Outbox vs Direct `eventBus.emit()`
- **MDP Choice:** `recordOutboxEvent` inside MongoDB transaction + post-commit dispatch + worker sweep.
- **Why:** Direct `emit()` loses events on process crashes between DB commit and notification; Outbox guarantees at-least-once execution.

### D. Monolithic `PaymentService` vs Split Sub-Services
- **Current State:** `payments.service.js` handles initiation, webhooks, settlements, refunds, QR, and reconciliation in one class (`3494` lines).
- **Trade-off:** Shared helper visibility is easy, though long-term maintainability would benefit from splitting settlement/refund/reconciliation into focused collaborators once the team scales.

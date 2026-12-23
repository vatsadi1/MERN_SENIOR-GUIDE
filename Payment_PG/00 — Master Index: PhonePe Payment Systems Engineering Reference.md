# 00 — Master Index: PhonePe Payment Systems Engineering Reference

> **Repository:** `mdp-mvp/backend`  
> **Payment Gateway SDK:** `@phonepe-pg/pg-sdk-node` (`^2.0.6`)  
> **Primary Source of Truth:** Actual codebase in `backend/src/modules/payments/` and its verified cross-module dependencies.

---

## 1. Documentation Navigation & Recommended Study Order

Follow this progressive sequence (matching the 5-level learning methodology from Beginner to Production Engineer):

| Order | Document | Focus Area | Status |
| :---: | :--- | :--- | :---: |
| 00 | **Master Index** *(this file)* | Navigation, architecture map, dependency matrix, coverage tracker | `VERIFIED` |
| 01 | [01 — Payment Fundamentals](./01-PAYMENT-FUNDAMENTALS.md) | Gateway vs Aggregator, UPI, PSP, Auth/Capture/Settlement, Sync vs Async | `VERIFIED` |
| 02 | [02 — PhonePe Business Architecture](./02-PHONEPE-BUSINESS-ARCHITECTURE.md) | PhonePe v2 SDK (`StandardCheckoutClient` & `CustomCheckoutClient`), OAuth, Webhooks | `VERIFIED` |
| 03 | [03 — Complete Payment Module Architecture](./03-COMPLETE-PAYMENT-MODULE-ARCHITECTURE.md) | Folder structure, boundaries, data flow, DB/Redis/PhonePe diagrams | `VERIFIED` |
| 04 | [04 — Complete Payment Lifecycle](./04-COMPLETE-PAYMENT-LIFECYCLE.md) | Step-by-step code walkthrough from initiation to settlement/reversal | `VERIFIED` |
| 05 | [05 — File-by-File Explanation](./05-FILE-BY-FILE-EXPLANATION.md) | Responsibilities, imports/exports, line ranges for every file | `VERIFIED` |
| 06 | [06 — Function-by-Function Deep Explanation](./06-FUNCTION-BY-FUNCTION-DEEP-EXPLANATION.md) | Structured deep dive into core payment, client, and worker functions | `VERIFIED` |
| 07 | [07 — Database and Data Models](./07-DATABASE-AND-DATA-MODELS.md) | `PaymentTransaction`, `Order`, `OutboxEvent`, indexes, ACID & CAS | `VERIFIED` |
| 08 | [08 — Redis and Concurrency Management](./08-REDIS-AND-CONCURRENCY-MANAGEMENT.md) | Distributed mutex, Lua watchdog renewal, CAS release, fallback | `VERIFIED` |
| 09 | [09 — Idempotency and Duplicate Payment Prevention](./09-IDEMPOTENCY-AND-DUPLICATE-PAYMENT-PREVENTION.md) | Client keys, request-hash parity, partial unique indexes, duplicate capture refunds | `VERIFIED` |
| 10 | [10 — Webhooks and Payment Security](./10-WEBHOOKS-AND-PAYMENT-SECURITY.md) | Raw body capture, `validateCallback`, replay/out-of-order handling | `VERIFIED` |
| 11 | [11 — Transactional Outbox and Event-Driven Architecture](./11-TRANSACTIONAL-OUTBOX-AND-EVENT-DRIVEN-ARCHITECTURE.md) | Dual-write problem, `OutboxEvent`, exponential backoff, dead-lettering | `VERIFIED` |
| 12 | [12 — Payment State Machine](./12-PAYMENT-STATE-MACHINE.md) | `PAYMENT_STATUS_TRANSITIONS`, `pre('validate')` guard, CAS transitions | `VERIFIED` |
| 13 | [13 — Error Handling and Failure Recovery](./13-ERROR-HANDLING-AND-FAILURE-RECOVERY.md) | Timeouts, `UNKNOWN` reconciliation, orphan sync, late refunds | `VERIFIED` |
| 14 | [14 — Security and Production Readiness Audit](./14-SECURITY-AND-PRODUCTION-READINESS-AUDIT.md) | Severity-rated findings, file/line evidence, score out of 10 | `VERIFIED` |
| 15 | [15 — Design Patterns and Alternative Architectures](./15-DESIGN-PATTERNS-AND-ALTERNATIVE-ARCHITECTURES.md) | Facade, State Machine, Outbox, Singleton, trade-offs | `VERIFIED` |
| 16 | [16 — Complete Complex Terminology Dictionary](./16-COMPLETE-COMPLEX-TERMINOLOGY-DICTIONARY.md) | Comprehensive engineering & fintech glossary | `VERIFIED` |
| 17 | [17 — Testing and Debugging](./17-TESTING-AND-DEBUGGING.md) | Unit/mocking strategies, sandbox quirks, failure simulation | `VERIFIED` |
| 18 | [18 — Complete Execution Flow Reference](./18-COMPLETE-EXECUTION-FLOW-REFERENCE.md) | Quick-reference endpoint matrix & Mermaid sequence diagrams | `VERIFIED` |

---

## 2. High-Level Architecture Overview

MDP's payment subsystem is a **strictly layered, fault-tolerant settlement engine** built around:

1. **HTTP Ingress & Validation (`payments.routes.js`, `payments.validation.js`, `app.js`):**
   - Captures `req.rawBody` on `/payments/webhook` for exact signature verification (`backend/src/app.js#L83-L86`).
   - Enforces JWT role auth (`authenticateCustomer`, `authenticateDriver`, `authenticateAdmin`) and Zod schemas (`backend/src/modules/payments/payments.routes.js#L35-L92`).
2. **Gateway Facade (`phonepe.client.js`):**
   - Wraps `@phonepe-pg/pg-sdk-node` (`StandardCheckoutClient` and `CustomCheckoutClient`) with a `10000ms` fail-fast timeout (`GATEWAY_REQUEST_TIMEOUT_MS`), error classification (`isAmbiguousGatewayError`), and multi-capture inspection (`inspectPhonePePaymentDetails`).
3. **Core Engine (`payments.service.js`):**
   - Coordinates Redis distributed locks (`acquireRedisLock`), two-tier idempotency (Redis + MongoDB partial unique index), MongoDB ACID transactions + CAS `findOneAndUpdate`, `settleCapturedPayment`, automated reversals (`executeLateRefund`, `executeDuplicateCaptureRefund`), and reconciliation sweeps.
4. **Durability & Async Recovery (`outbox.model.js`, `outbox.service.js`, `payments.worker.js`):**
   - Persists `OutboxEvent` records in the same transaction as order/payment updates and sweeps stuck transactions/outbox entries on a background interval.

---

## 3. Core File & Folder Map

```text
backend/src/
├── app.js                                      # Captures req.rawBody for /payments/webhook; mounts /api/v1
├── server.js                                   # Boots EventBus subscribers & payments reconciliation worker
├── config/
│   ├── env.js                                  # PhonePe/Mongo/Redis env schema & production placeholder fail-fast
│   ├── database.js                             # MongoDB connection & replica-set topology check
│   ├── redis.js                                # Redis client lifecycle
│   └── logger.js                               # Structured Pino logger
├── middlewares/
│   ├── auth.js                                 # authenticateCustomer, authenticateDriver, authenticateAdmin
│   ├── validate.js                             # Zod request validator middleware
│   └── errorHandler.js                         # Global ApiError / Mongoose / Zod error serializer
├── routes/
│   └── index.js                                # Mounts paymentsRouter at /api/v1/payments
├── shared/
│   ├── BaseService.js                          # Shared Mongoose CRUD/list helpers
│   └── events/
│       ├── eventBus.js                         # In-process pub/sub emitter
│       ├── events.constants.js                 # DOMAIN_EVENTS registry
│       ├── outbox.model.js                     # OutboxEvent schema & unique dedupeKey
│       ├── outbox.service.js                   # Atomic recordOutboxEvent & exponential backoff dispatch
│       └── subscribers/index.js                # Subscribers for PAYMENT.SUCCESS & auto-refund triggers
├── utils/
│   └── redisLock.js                            # Distributed Redis mutex (Lua watchdog + CAS release)
└── modules/
    ├── orders/
    │   ├── orders.constants.js                 # ORDER_STATUS, ORDER_PAYMENT_STATUS, SLA config
    │   ├── orders.model.js                     # Order schema (status, paymentStatus, statusHistory)
    │   ├── orders.service.js                   # resolveOrder, storeAcceptOrder, etc.
    │   └── orders.worker.js                    # Store SLA expiry worker (triggers STORE_REJECTED)
    └── payments/
        ├── payments.constants.js               # PAYMENT_STATUS FSM, limits, webhook state sets
        ├── payments.model.js                   # PaymentTransaction schema, sub-schemas, 9 indexes
        ├── payments.validation.js              # Zod schemas & isAllowedRedirectUrl whitelist
        ├── payments.controller.js              # HTTP transport handlers
        ├── payments.routes.js                  # Express route bindings
        ├── phonepe.client.js                   # @phonepe-pg/pg-sdk-node facade
        ├── payments.service.js                 # PaymentService business & settlement engine
        └── payments.worker.js                  # Targeted & periodic reconciliation worker
```

---

## 4. Function Dependency Map (Summary)

```mermaid
flowchart TD
  Routes["payments.routes.js"] --> Ctrl["payments.controller.js"]
  Ctrl --> Svc["payments.service.js (PaymentService)"]
  Svc -->|"Locks"| Lock["utils/redisLock.js: acquireRedisLock / safeReleaseLock"]
  Svc -->|"Idempotency Cache"| Redis["config/redis.js"]
  Svc -->|"Orders"| OrderSvc["orders.service.js / Order model"]
  Svc -->|"Ledger"| TxnModel["payments.model.js (PaymentTransaction)"]
  Svc -->|"Gateway Calls"| PG["phonepe.client.js (PhonePeClient)"]
  PG -->|"SDK v2"| SDK["@phonepe-pg/pg-sdk-node"]
  Svc -->|"Events"| Outbox["shared/events/outbox.service.js"]
  Outbox --> EventBus["shared/events/eventBus.js"]
  EventBus --> Subs["shared/events/subscribers/index.js"]
  Subs -->|"Auto-Refunds"| Svc
  Worker["payments.worker.js"] --> Svc
```

---

## 5. Documentation Coverage Tracker

> **Rule:** Statuses follow `NOT ANALYZED`, `ANALYZED`, `DOCUMENTED`, `VERIFIED`, `NEEDS CLARIFICATION`.  
> **Current Phase:** Phase 7 (`Final Verification`) complete — **19/19 documents (`00`–`18`) `VERIFIED`**.

| Component / File | Type | Current Status | Notes |
| :--- | :--- | :---: | :--- |
| `backend/src/modules/payments/payments.routes.js` | Route | `VERIFIED` | Mapped in `03`, `05`, `14`, `18` |
| `backend/src/modules/payments/payments.controller.js` | Controller | `VERIFIED` | Mapped in `03`, `05`, `06`, `18` |
| `backend/src/modules/payments/payments.validation.js` | Validation | `VERIFIED` | Mapped in `03`, `05`, `10`, `14` |
| `backend/src/modules/payments/payments.constants.js` | Constants / FSM | `VERIFIED` | Mapped in `05`, `06`, `12`, `15` |
| `backend/src/modules/payments/payments.model.js` | Mongoose Model | `VERIFIED` | Mapped in `03`, `05`, `07`, `09`, `12` |
| `backend/src/modules/payments/phonepe.client.js` | Gateway Facade | `VERIFIED` | Mapped in `02`, `03`, `05`, `06`, `10`, `14`, `15` |
| `backend/src/modules/payments/payments.service.js` | Core Service | `VERIFIED` | Mapped in `04`, `05`, `06`, `08`, `09`, `10`, `13`, `14` |
| `backend/src/modules/payments/payments.worker.js` | Worker | `VERIFIED` | Mapped in `03`, `05`, `06`, `11`, `13`, `18` |
| `backend/src/utils/redisLock.js` | Utility | `VERIFIED` | Full file verified in `05`, `08`, `15` |
| `backend/src/shared/events/outbox.model.js` | Outbox Model | `VERIFIED` | Mapped in `03`, `07`, `11` |
| `backend/src/shared/events/outbox.service.js` | Outbox Service | `VERIFIED` | Mapped in `05`, `11`, `13`, `15` |
| `backend/src/shared/events/subscribers/index.js` | Subscribers | `VERIFIED` | Full file verified in `05`, `11`, `14` |
| `backend/src/app.js` / `server.js` / `config/env.js` | App Infrastructure | `VERIFIED` | `rawBody`, worker boot, env fail-fast verified |
| `backend/src/modules/orders/orders.worker.js` | Cross-Module Worker | `VERIFIED` | Verified SLA expiry → `STORE_REJECTED` auto-refund |
| `backend/test/modules/payments/*.test.js` | Test Suite | `VERIFIED` | `159 / 159` tests documented in `17` |

- **Current Inventory Progress:** `15 / 15` tracked components `VERIFIED` (`100.0%`).

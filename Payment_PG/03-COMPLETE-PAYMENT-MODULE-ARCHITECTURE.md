# 03 — Complete Payment Module Architecture

> **Source of Truth:** Verified directly against `backend/src/modules/payments/`, `backend/src/app.js`, `backend/src/server.js`, `backend/src/routes/index.js`, `backend/src/shared/events/`, and `backend/src/utils/redisLock.js`.

---

## 1. Folder Structure & File Responsibilities

All payment domain code lives inside [backend/src/modules/payments/](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments):

| File | Responsibility | Layer |
| :--- | :--- | :--- |
| [payments.routes.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.routes.js) | Mounts the 5 `/api/v1/payments/*` routes with role-based JWT auth and Zod validation middlewares. | Transport / Routing |
| [payments.validation.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.validation.js) | Defines Zod input schemas (`initiatePaymentSchema`, `refundPaymentSchema`, `driverDoorstepQrSchema`, param schemas) and `isAllowedRedirectUrl` (OWASP CWE-601 guard). | Input Validation |
| [payments.controller.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.controller.js) | Extracts verified identities (`req.customer`, `req.driver`), `Idempotency-Key` header, `req.rawBody`, calls `paymentService`, and emits `200`/`201` responses (with `Idempotent-Replayed: true` on replays). | HTTP Controller |
| [payments.service.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js) | `PaymentService` (extends `BaseService`): orchestrates initiation, idempotency, locking, webhook settlement, status self-healing, reversals/refunds, doorstep QR, and background reconciliation. | Business & Settlement |
| [phonepe.client.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js) | `PhonePeClient` facade around `@phonepe-pg/pg-sdk-node` (`^2.0.6`). Enforces 10s timeouts, placeholder simulation mode, error classification, and multi-capture detection (`inspectPhonePePaymentDetails`). | External Gateway Adapter |
| [payments.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js) | `PaymentTransaction` Mongoose schema, 3 embedded sub-schemas (`statusHistory`, `instrument`, `refund`), whole-paise validators, `pre('validate')` FSM guard, and 9 indexes. | Persistence |
| [payments.constants.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js) | `PAYMENT_STATUS` enums, `PAYMENT_STATUS_TRANSITIONS` FSM matrix, CAS filter builders, `PAYMENT_CONFIG` limits, webhook state sets, and `REFUND_TYPE`. | Domain Constants / FSM |
| [payments.worker.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.worker.js) | Runs periodic reconciliation ticks (`startPaymentsReconciliationWorker`) and targeted delayed reconciliation timers (`scheduleTransactionReconciliation`). | Background Worker |

---

## 2. System Architecture Diagram

```mermaid
flowchart LR
  subgraph Clients
    CustApp["Customer App (Flutter)"]
    DriverApp["Driver App"]
    AdminPanel["Admin Dashboard"]
    PhonePePG["PhonePe Business PG v2"]
  end

  subgraph Express["Express App (app.js + routes/index.js)"]
    RawBody["express.json verify(): captures req.rawBody"]
    AuthMW["middlewares/auth.js (JWT Customer/Driver/Admin)"]
    ValMW["middlewares/validate.js (Zod)"]
    Ctrl["payments.controller.js"]
  end

  subgraph Core["Payment Engine"]
    Svc["payments.service.js (PaymentService)"]
    Adapter["phonepe.client.js (PhonePeClient)"]
    Worker["payments.worker.js"]
  end

  subgraph Infra["State, Locks & Events"]
    Redis[("Redis: Mutex Locks & Idempotency Cache")]
    Mongo[("MongoDB: PaymentTransaction, Order, OutboxEvent")]
    Bus["EventBus + subscribers/index.js"]
  end

  CustApp -->|"POST /initiate, GET /status/:orderId"| RawBody
  DriverApp -->|"POST /driver/generate-qr"| RawBody
  AdminPanel -->|"POST /:orderId/refund"| RawBody
  PhonePePG -->|"POST /webhook (S2S)"| RawBody

  RawBody --> AuthMW --> ValMW --> Ctrl --> Svc
  Svc <-->|"acquireRedisLock / cache"| Redis
  Svc <-->|"ACID Txn / CAS / Outbox"| Mongo
  Svc <--> Adapter <-->|"HTTPS (10s timeout)"| PhonePePG
  Worker -->|"reconcilePendingTransactions"| Svc
  Svc -->|"dispatchOutboxEvent"| Bus
  Bus -->|"Auto-Refund on Cancel/Reject/Fail"| Svc
```

---

## 3. Module Boundaries & Cross-Module Dependencies

### Incoming Callers (Who calls `payments`)
1. **API Router** ([routes/index.js#L28](file:///C:/MDP%20Backend/mdp-mvp/backend/src/routes/index.js#L28), [#L58](file:///C:/MDP%20Backend/mdp-mvp/backend/src/routes/index.js#L58)): mounts `paymentsRouter` at `/api/v1/payments`.
2. **Server Boot / Shutdown** ([server.js#L35-L37](file:///C:/MDP%20Backend/mdp-mvp/backend/src/server.js#L35-L37), [#L59](file:///C:/MDP%20Backend/mdp-mvp/backend/src/server.js#L59), [#L91](file:///C:/MDP%20Backend/mdp-mvp/backend/src/server.js#L91)): starts and gracefully stops `payments.worker.js`.
3. **Domain Event Subscribers** ([subscribers/index.js#L17-L18](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/subscribers/index.js#L17-L18)): invokes `paymentService.processRefund(...)` on `ORDER.CANCELLED`, `ORDER.STORE_REJECTED`, and `DELIVERY.FAILED`.

### Outgoing Dependencies (What `payments` calls)
- **`orders` module:** `orderService.resolveOrder(...)` and direct atomic CAS updates on the `Order` model during `settleCapturedPayment` and refund settlement.
- **`utils/redisLock.js`:** `acquireRedisLock` & `safeReleaseLock` for both per-order (`lock:payment:initiate:<orderId>`) and per-transaction (`lock:payment:txn:<merchantTransactionId>`) serialization.
- **`shared/events/outbox.service.js`:** `recordOutboxEvent` (inside MongoDB transactions) and `dispatchOutboxEvent` / `dispatchPendingOutboxEvents` (post-commit & worker sweep).
- **`@phonepe-pg/pg-sdk-node`:** Wrapped exclusively inside `phonepe.client.js`; no other file imports PhonePe SDK classes.

---

## 4. Database Relationship Map

```mermaid
erDiagram
  ORDER ||--o{ PAYMENT_TRANSACTION : "has 0..N attempts (max 1 ACTIVE)"
  CUSTOMER ||--o{ PAYMENT_TRANSACTION : "initiates"
  STORE ||--o{ PAYMENT_TRANSACTION : "assigned to"
  DRIVER ||--o{ PAYMENT_TRANSACTION : "collects COD QR (optional)"
  PAYMENT_TRANSACTION ||--o{ OUTBOX_EVENT : "emits durable events"

  ORDER {
    ObjectId _id
    string orderCode
    string status "PAYMENT_PENDING -> ORDER_PLACED -> ..."
    string paymentStatus "PENDING -> PAID -> REFUND_PENDING -> REFUNDED"
    string paymentMethod "ONLINE | COD"
    int totalPayablePaise
  }

  PAYMENT_TRANSACTION {
    ObjectId _id
    string merchantTransactionId "UNIQUE (TXN-...)"
    string phonePeTransactionId
    string idempotencyKey "UNIQUE per customer (partial)"
    string idempotencyRequestHash
    int amountPaise "Safe integer >= 100"
    string status "INITIATED|PENDING|UNKNOWN|COMPLETED|FAILED|REFUND_*"
    object instrument "Masked UTR, VPA, Card last4"
    object refund "merchantRefundId (sparse unique), status, refundUtr"
  }

  OUTBOX_EVENT {
    ObjectId _id
    string eventName
    string aggregateType
    string aggregateId
    string dedupeKey "UNIQUE"
    string status "PENDING|DISPATCHED|FAILED"
    int attempts
  }
```

### Critical Integrity Constraints in `PaymentTransaction` ([payments.model.js#L373-L408](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L373-L408))
1. `{ merchantTransactionId: 1 }` (`unique: true`): Prevents duplicate gateway order IDs.
2. `{ order: 1 }` (`unique: true`, `partialFilterExpression: { status: { $in: ACTIVE_ORDER_PAYMENT_STATUSES } }`): Guarantees at most **one** active (`INITIATED`, `PENDING`, `UNKNOWN`) or `COMPLETED` transaction per order even if Redis is down.
3. `{ customer: 1, idempotencyKey: 1 }` (`unique: true`, `partialFilterExpression: { idempotencyKey: { $type: 'string' } }`): DB-backed idempotency anchor.
4. `{ 'refund.merchantRefundId': 1 }` (`unique: true`, `sparse: true`): Prevents duplicate refund execution.

---

## 5. External Communication Architecture

| External System | Protocol / Mechanism | Purpose | Timeout / Fallback |
| :--- | :--- | :--- | :--- |
| **PhonePe PG v2** | HTTPS via `@phonepe-pg/pg-sdk-node` (`StandardCheckoutClient`, `CustomCheckoutClient`) | Pay URL creation, COD UPI QR, `getOrderStatus`, `refund`, `getRefundStatus`, `validateCallback` | `10000ms` (`withGatewayTimeout`); ambiguous errors transition to `UNKNOWN` for reconciliation |
| **MongoDB** | Mongoose 9 (`startPaymentDbTransaction`, CAS `findOneAndUpdate`) | Durable ledger (`PaymentTransaction`), `Order`, `OutboxEvent` | Graceful fallback to single-doc CAS when running without replica set in local dev/test |
| **Redis** | `redis` v6 client | Distributed locks (`PX`/`NX` + Lua) & idempotency cache | Graceful bypass in `acquireRedisLock` when Redis is disconnected; MongoDB partial unique indexes act as Layer 2 safety net |
| **Client Apps** | REST JSON over HTTPS (`/api/v1/payments/*`) | Initiate checkout (`paymentUrl`), poll status (`/status/:orderId`), driver QR | Flutter/WebView polls `GET /status/:orderId` as recovery alongside S2S webhooks |

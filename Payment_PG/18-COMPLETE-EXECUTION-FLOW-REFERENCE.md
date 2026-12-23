# 18 — Complete Execution Flow Reference

> Quick-reference map of every payment endpoint, controller, service, external call, and background worker in `backend/src/modules/payments/`.

---

## 1. API Endpoint Matrix

| Method | Endpoint | Auth Middleware | Validator | Controller | Service Method | External / DB / Redis |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/payments/initiate` | `authenticateCustomer` | `initiatePaymentSchema` | `paymentsController.initiatePayment` | `paymentService.initiatePayment` | Redis Lock + Cache, `Order`, `PaymentTransaction`, `OutboxEvent`, PhonePe `pay()` |
| `GET` | `/api/v1/payments/status/:orderId` | `authenticateCustomer` | `orderIdParamSchema` | `paymentsController.getPaymentStatus` | `paymentService.getPaymentStatus` | Redis Lock, `Order`, `PaymentTransaction`, PhonePe `getOrderStatus()` / `getRefundStatus()` |
| `POST` | `/api/v1/payments/webhook` | Public *(cryptographic header check)* | None *(uses `req.rawBody`)* | `paymentsController.handleWebhook` | `paymentService.handleWebhook` | PhonePe `validateCallback()`, Redis Lock, `Order`, `PaymentTransaction`, `OutboxEvent` |
| `POST` | `/api/v1/payments/driver/generate-qr` | `authenticateDriver` | `driverDoorstepQrSchema` | `paymentsController.generateDriverDoorstepQr` | `paymentService.generateDriverDoorstepQr` | `Order`, `PaymentTransaction`, PhonePe `CustomCheckoutClient.pay()` (UPI QR) |
| `POST` | `/api/v1/payments/:orderId/refund` | `authenticateAdmin` | `orderIdParamSchema`, `refundPaymentSchema` | `paymentsController.processRefund` | `paymentService.processRefund` | `Order`, `PaymentTransaction`, PhonePe `refund()`, `OutboxEvent` |

---

## 2. Online Payment Initiation Sequence (`POST /api/v1/payments/initiate`)

```mermaid
sequenceDiagram
  autonumber
  actor C as Customer App
  participant R as payments.routes / controller
  participant S as paymentService.initiatePayment
  participant Redis as Redis (Cache + Mutex)
  participant DB as MongoDB (Order + Txn + Outbox)
  participant PG as phonePeClient.createPayOrder

  C->>R: POST /api/v1/payments/initiate (Idempotency-Key)
  R->>S: initiatePayment(customerId, payload, { idempotencyKey })
  S->>DB: resolveOrder() + assertOrderEligibleForInitiation()
  S->>Redis: resolveIdempotentInitiation() [Redis + DB]
  alt Idempotent Replay Hit
    S-->>C: 200 OK (Idempotent-Replayed: true, same paymentUrl)
  else New Initiation
    S->>Redis: acquireRedisLock(lock:payment:initiate:<orderId>)
    S->>DB: PaymentTransaction.create(status: INITIATED)
    S->>PG: createPayOrder({ merchantOrderId, amountPaise, redirectUrl })
    alt PhonePe Returns paymentUrl
      S->>DB: Update Txn (paymentUrl) & cache in Redis
      S-->>C: 201 Created ({ paymentUrl, merchantTransactionId })
    else Ambiguous Timeout / 5xx
      S->>DB: Mark Txn UNKNOWN + recordOutboxEvent(RECONCILIATION_REQUESTED)
      S-->>C: 503 Service Unavailable (background worker reconciles)
    else Definite 4xx Rejection
      S->>DB: Mark Txn FAILED (allows fresh retry with new Idempotency-Key)
      S-->>C: 4xx/502 ApiError
    end
    S->>Redis: safeReleaseLock()
  end
```

---

## 3. Webhook & Active Status Settlement Sequence

```mermaid
sequenceDiagram
  autonumber
  participant PG as PhonePe PG
  actor C as Customer App
  participant Svc as paymentService (handleWebhook / getPaymentStatus)
  participant Lock as Redis Lock (lock:payment:txn:<id>)
  participant Settle as settleCapturedPayment()
  participant DB as MongoDB (ACID Txn + Outbox)
  participant Bus as EventBus & Subscribers

  alt Path A: S2S Webhook
    PG->>Svc: POST /api/v1/payments/webhook (rawBody + Authorization)
    Svc->>PG: validateCallback(username, password, authHeader, rawBody)
    Svc->>Svc: parseWebhookPayload() -> inspectPhonePePaymentDetails()
  else Path B: Active Polling / Recovery
    C->>Svc: GET /api/v1/payments/status/:orderId
    Svc->>Lock: acquireRedisLock()
    Svc->>PG: getOrderStatus() -> inspectPhonePePaymentDetails()
  end

  Svc->>Lock: Acquire txn mutex (if not already held)
  Svc->>Settle: settleCapturedPayment({ transaction, order, amountPaise, ... })
  Settle->>DB: Verify amountPaise parity
  Settle->>DB: CAS PaymentTransaction -> COMPLETED
  alt Order is PAYMENT_PENDING
    Settle->>DB: CAS Order -> ORDER_PLACED + paymentStatus: PAID + 15m SLA
    Settle->>DB: recordOutboxEvent(PAYMENT.SUCCESS)
    Settle->>Bus: safeDispatchCommittedOutbox() -> eventBus.emit(PAYMENT.SUCCESS)
  else Order is CANCELLED / EXPIRED (Late Capture)
    Settle->>Svc: executeLateRefund()
  else Order already PAID by another Txn (Duplicate Capture)
    Settle->>Svc: executeDuplicateCaptureRefund()
  end
  Svc->>Lock: safeReleaseLock()
```

---

## 4. Background Reconciliation Worker (`payments.worker.js`)

- **Boot Hook:** [server.js#L59](file:///C:/MDP%20Backend/mdp-mvp/backend/src/server.js#L59) calls `startPaymentsReconciliationWorker()`.
- **Initial Kickoff:** Runs `runPaymentsReconcileTick()` `5000ms` after startup, then repeats every `PAYMENT_CONFIG.RECONCILIATION_INTERVAL_MS`.
- **What `reconcilePendingTransactions()` does:**
  1. Sweeps `INITIATED` / `PENDING` / `UNKNOWN` transactions whose `nextReconciliationAt <= now` via `getOrderStatus()`.
  2. Sweeps `REFUND_PENDING` transactions via `getRefundStatus()`.
  3. Recovers orphan `COMPLETED` transactions missing `orderSyncedAt`.
  4. Dispatches pending `OutboxEvent` records via `dispatchPendingOutboxEvents()`.

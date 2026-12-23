# 09 — Idempotency and Duplicate Payment Prevention

> **Goal:** Guarantee that network retries, mobile double-taps, duplicate webhooks, and concurrent race conditions **never** charge a customer twice or leave an extra capture unrefunded.

---

## 1. What Is Idempotency?
- **Simple Meaning:** Pressing an elevator button 5 times still calls the elevator **once**.
- **In MDP:** Calling `POST /api/v1/payments/initiate` 3 times with the **same `Idempotency-Key`** and **same request body** returns the exact same `paymentUrl` (`200 OK`, `Idempotent-Replayed: true`) and calls PhonePe **only once**.

---

## 2. MDP's 5-Layer Duplicate Payment Defense

### Layer 1: Mandatory Client `Idempotency-Key` + Request Fingerprint
- **Files:** [payments.validation.js#L87-L92](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.validation.js#L87-L92), [payments.service.js#L317-L348](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L317-L348)
- Every `POST /initiate` must supply an 8–128 char `Idempotency-Key` (e.g. UUID v4).
- `buildInitiationRequestHash` computes a SHA-256 hash of `{ customerId, orderId, redirectUrl }`. Reusing the same key for a different order or redirect URL throws `409 Conflict`.

### Layer 2: Two-Tier Replay Cache (`resolveIdempotentInitiation`)
- **File:** [payments.service.js#L460-L545](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L460-L545)
- **Fast Path (Redis):** Looks up `idemp:payment:initiate:<customerId>:<idempotencyKey>` (`86400s` TTL).
- **Durable Path (MongoDB):** Falls back to `PaymentTransaction.findOne({ customer, idempotencyKey })` backed by the unique partial index `{ customer: 1, idempotencyKey: 1 }`.
- **Failed-Attempt Rule:** If the previous attempt using that key already ended in `FAILED`, MDP rejects replaying it and tells the client to generate a **fresh `Idempotency-Key`** (`409` / fresh retry flow).

### Layer 3: Distributed Order Mutex + Single-Active-Attempt Guard
- **File:** [payments.service.js#L620-L660](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L620-L660)
- `acquireRedisLock('lock:payment:initiate:<order._id>')` blocks simultaneous double-taps even before any DB record is written.
- `findActiveOrderTransaction` blocks creating a second attempt if an `INITIATED`, `PENDING`, `UNKNOWN`, or `COMPLETED` attempt already exists for that order — even across *different* `Idempotency-Key`s.

### Layer 4: MongoDB Partial Unique Index (`{ order: 1 }`)
- **File:** [payments.model.js#L379-L385](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L379-L385)
- Even if Redis is down and two requests race into `PaymentTransaction.create()`, MongoDB rejects the second insert with `E11000` (`409 Conflict`).

### Layer 5: Duplicate Capture Auto-Refund (`executeDuplicateCaptureRefund`)
- **Files:** [payments.service.js#L1329-L1376](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L1329-L1376), [#L2320-L2327](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L2320-L2327)
- If two *different* `merchantTransactionId`s somehow both capture money for one order (e.g., an abandoned `UNKNOWN` session settled after a retry succeeded), `settleCapturedPayment` detects `orderAlreadyPaidByAnotherTxn` and automatically initiates a `REFUND_TYPE.DUPLICATE_CAPTURE` reversal for the excess transaction while keeping the active `Order` `PAID`.

### Known Edge Case / Limitation: Same-QR Concurrent Capture
- Handled via detection alert in `inspectPhonePePaymentDetails` ([phonepe.client.js#L45-L92](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L45-L92)): if PhonePe reports `> 1` `COMPLETED` entries inside a single `merchantOrderId`'s `paymentDetails[]`, MDP logs `CRITICAL` (`MULTIPLE_COMPLETED_ATTEMPTS_IN_SINGLE_ORDER`) because `RefundRequest` only targets `originalMerchantOrderId` (not sub-attempt IDs).

# 06 — Function-by-Function Deep Explanation

> **Scope:** Deep technical walkthrough of every critical function across `payments.service.js`, `phonepe.client.js`, `payments.controller.js`, `payments.constants.js`, and `payments.worker.js`. All line numbers match the verified source files.

---

## 1. `paymentsController.initiatePayment`

1. **Location:** [payments.controller.js#L35-L51](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.controller.js#L35-L51)
2. **Purpose:** HTTP entry point to start an online checkout session for a customer order.
3. **Called By:** `paymentsRouter.post('/initiate', ...)` ([payments.routes.js#L35-L40](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.routes.js#L35-L40)).
4. **Execution Timing:** Whenever Customer App taps **Pay Online**.
5. **Parameters:** `(req, res, next)` — uses `req.customer` (JWT), `req.validated?.body || req.body`, `req.headers['idempotency-key']`.
6. **Return Value:** `201 Created` (`sendCreated`) on new session, or `200 OK` (`sendSuccess`) with header `Idempotent-Replayed: true` on replay.
7. **Original Code:**
```js
const rawKey = req.headers['idempotency-key'];
const idempotencyKey = Array.isArray(rawKey) ? rawKey[0] : rawKey;
const result = await paymentService.initiatePayment(customerId, payload, { idempotencyKey });
if (result.idempotentReplay) {
  res.set('Idempotent-Replayed', 'true');
  return sendSuccess(res, result);
}
return sendCreated(res, result);
```
8. **Line-by-Line & JS Mechanics:** Express lowercases all HTTP header keys (`req.headers['idempotency-key']`). `Array.isArray(rawKey)` protects against duplicate headers sent by proxies. Optional chaining (`req.validated?.body`) safely falls back if called directly in unit tests.
9. **Internal Working / DB / External:** Delegates all DB, Redis, and PhonePe work to `paymentService.initiatePayment`.
10. **Error Scenarios:** Any thrown `ApiError` is caught and forwarded to `next(err)` → global `errorHandler`.
11. **Trade-offs & Production Review:** Clean thin controller; keeps HTTP concerns separate from business logic.

---

## 2. `paymentService.initiatePayment(customerId, payload, options)`

1. **Location:** [payments.service.js#L586-L945](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L586-L945)
2. **Purpose:** Safely creates a PhonePe checkout session once per `Idempotency-Key` and prevents concurrent double-payments on the same order.
3. **Called By:** `paymentsController.initiatePayment`.
4. **Parameters:** `customerId` (string/ObjectId), `payload` (`{ orderId, redirectUrl?, idempotencyKey? }`), `options` (`{ idempotencyKey }`).
5. **Return Value:** `{ paymentId, merchantTransactionId, orderId, orderCode, paymentUrl, amountPaise, currency, status, idempotentReplay? }`.
6. **Internal Working & DB/Redis/PhonePe Flow:**
   - `normalizeIdempotencyKey(...)` rejects missing/invalid keys (`400`).
   - `orderService.resolveOrder(payload.orderId)` + `assertOrderEligibleForInitiation(order, customerId)` enforce ownership, `ONLINE` method, `paymentStatus !== 'PAID'`, `status === 'PAYMENT_PENDING'`, and safe-integer `totalPayablePaise >= 100`.
   - `buildInitiationRequestHash(...)` computes SHA-256 of `{ customerId, orderId, redirectUrl }`.
   - `resolveIdempotentInitiation(...)` checks Redis + MongoDB (`409` on hash mismatch; returns cached response on match).
   - `acquireRedisLock('lock:payment:initiate:<order._id>')` blocks double-clicks (`409` if held).
   - Re-checks eligibility, idempotency, `findActiveOrderTransaction`, and `attemptCount < 5` inside the lock.
   - Pre-persists `PaymentTransaction` (`INITIATED`) with CSPRNG `TXN-<orderCode>-<attemptIndex>-<8-bytes-hex>` (retries up to `3` times on `E11000`).
   - Calls `phonePeClient.createPayOrder(...)` (`10000ms` timeout).
   - On ambiguous timeout/5xx: CAS-updates status to `UNKNOWN`, schedules `nextReconciliationAt`, and records `OutboxEvent` (`RECONCILIATION_REQUESTED`).
   - On definite 4xx: CAS-updates status to `FAILED` so customer can retry with a new `Idempotency-Key`.
   - Always releases Redis lock in `finally` via `safeReleaseLock(lock)`.
7. **Production Review:** Multi-layered defense (Redis mutex + Redis replay cache + MongoDB partial unique indexes + pre-persist ledger + timeout-to-`UNKNOWN` healing). Note: `safeReleaseLock` executes cleanly even on errors.

---

## 3. `parseWebhookPayload(payload, verifiedCallback)`

1. **Location:** [payments.service.js#L208-L315](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L208-L315)
2. **Purpose:** Normalizes PhonePe v2 (`envelope.payload` + `paymentDetails[]`) and legacy v1 (`{ response: base64 }` / `envelope.data`) webhook envelopes into one canonical object.
3. **Called By:** `paymentService.handleWebhook`.
4. **Parameters:** `payload` (string | object), `verifiedCallback` (optional SDK `CallbackResponse`).
5. **Return Value:** `{ merchantTransactionId, phonePeTransactionId, rawState, outcome, amountPaise, currency, instrument, hasMultipleCompleted, completedAttemptsCount, errorCode, errorMessage }`.
6. **JS Mechanics:** Uses `Buffer.from(rawEnvelope.response, 'base64').toString('utf8')` when base64-wrapped, short-circuit fallbacks (`||`), and calls `inspectPhonePePaymentDetails(tx.paymentDetails, { merchantOrderId: merchantTransactionId, source: 'WEBHOOK' })` to pick the authoritative attempt and alert on duplicate `COMPLETED` entries inside `paymentDetails[]`.

---

## 4. `paymentService.settleCapturedPayment({ transaction, order, amountPaise, ... })`

1. **Location:** [payments.service.js#L1217-L1575](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L1217-L1575)
2. **Purpose:** Single shared settlement engine called by **both** `handleWebhook` and `getPaymentStatus` so webhook and polling never diverge.
3. **Key Invariants Enforced:**
   - **Strict Integer Amount Parity:** Validates `Number.isSafeInteger(amountPaise)` and `amountPaise === transaction.amountPaise`.
   - **ACID Session + CAS:** Opens MongoDB session (`startPaymentDbTransaction`), atomically claims `PaymentTransaction` → `COMPLETED` using `buildStatusTransitionFilter(PAYMENT_STATUS.COMPLETED)`.
   - **Order Settlement:** Atomically transitions `Order` from `PAYMENT_PENDING` → `ORDER_PLACED`, sets `paymentStatus: 'PAID'`, starts 15-minute `storeAcceptanceDeadlineAt`, and pushes UTR into `Order.statusHistory`.
   - **Doorstep COD QR Settlement:** If `Order.status === 'OUT_FOR_DELIVERY'` and `method === 'COD_DYNAMIC_QR'`, marks `paymentStatus: 'PAID'` and `codCollectionMode: 'DYNAMIC_QR'`.
   - **Transactional Outbox:** Calls `recordOutboxEvent(DOMAIN_EVENTS.PAYMENT.SUCCESS)` inside the same session, commits, marks `orderSyncedAt`, and best-effort dispatches via `safeDispatchCommittedOutbox`.
   - **Late / Duplicate Capture Protection:** Calls `executeLateRefund` if order became `CANCELLED`/`EXPIRED`, or `executeDuplicateCaptureRefund` if order was already `PAID` by another transaction.

---

## 5. `phonePeClient.inspectPhonePePaymentDetails(paymentDetails, context)`

1. **Location:** [phonepe.client.js#L45-L92](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L45-L92)
2. **Purpose:** Safely inspects PhonePe v2 `paymentDetails[]` for a single `merchantOrderId` and emits a critical structured alert if more than one `COMPLETED` sub-attempt appears.
3. **Called By:** `phonePeClient.getOrderStatus` (`source: 'GET_ORDER_STATUS'`) and `parseWebhookPayload` (`source: 'WEBHOOK'`).
4. **Why This Approach:** Because PhonePe's `RefundRequest` (`originalMerchantOrderId`) cannot target an individual `PaymentDetail.transactionId`, detecting `completedDetails.length > 1` immediately raises `alert: 'MULTIPLE_COMPLETED_ATTEMPTS_IN_SINGLE_ORDER'` in `logger.error` with all `transactionId`s and `utr`s for ops/PhonePe reconciliation.

---

## 6. `phonePeClient.getOrderStatus(merchantOrderId, expectedAmountPaise)`

1. **Location:** [phonepe.client.js#L388-L498](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L388-L498)
2. **Purpose:** Authoritative S2S status check against PhonePe (`StandardCheckoutClient.getOrderStatus`).
3. **Key Error Handling:**
   - `404` / `ResourceNotFound` / `ORDER_NOT_FOUND` / `TRANSACTION_NOT_FOUND` → normalized to `{ state: 'FAILED', notFoundAtGateway: true }` so abandoned/uncreated `UNKNOWN` attempts unlock for customer retry.
   - `5xx` / timeout → wrapped via `wrapGatewayError` (`503 Service Unavailable`) so ambiguous states remain `UNKNOWN` for worker retry.

---

## 7. `phonePeClient.validateCallback(username, password, authorizationHeader, responseBody)`

1. **Location:** [phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)
2. **Purpose:** Cryptographically verifies incoming PhonePe webhooks using `PHONEPE_WEBHOOK_USERNAME` and `PHONEPE_WEBHOOK_PASSWORD` (never `clientId`/`clientSecret`) against the raw request body.
3. **Error Scenarios:** Missing header or invalid signature throws `401 Unauthorized`; missing server webhook credentials throw `503 Service Unavailable`.

---

## 8. `paymentService.getPaymentStatus(orderIdOrCode, customerId, options)`

1. **Location:** [payments.service.js#L2466-L2725](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L2466-L2725)
2. **Purpose:** Customer polling & background self-healing endpoint (`GET /api/v1/payments/status/:orderId`).
3. **Internal Working:**
   - Resolves target `PaymentTransaction` (by `merchantTransactionId`, `transactionId`, or latest for order).
   - If status is in `RECONCILABLE_TRANSACTION_STATUSES` (`INITIATED`, `PENDING`, `UNKNOWN`, `REFUND_PENDING`), acquires `lock:payment:txn:<merchantTransactionId>`, re-reads DB, and queries PhonePe (`getOrderStatus` or `syncRefundGatewayStatus` via `getRefundStatus`).
   - Settles `COMPLETED` payments via `settleCapturedPayment` or transitions definite `FAILED` payments atomically.

---

## 9. `paymentService.reconcilePendingTransactions({ olderThanMinutes, limit })` & `payments.worker.js`

1. **Location:** [payments.service.js#L3285-L3494](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L3285-L3494), [payments.worker.js#L17-L149](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.worker.js#L17-L149)
2. **Purpose:** Distributed leader-locked recovery worker (`lock:payments:reconcile:leader`) preventing multi-instance duplicate sweeps.
3. **Four Sweeps Performed:**
   - Stuck `INITIATED` / `PENDING` / `UNKNOWN` payments (`nextReconciliationAt <= now`) with exponential backoff up to `MAX_RECONCILIATION_ATTEMPTS = 8`.
   - Stuck `REFUND_PENDING` transactions via `getRefundStatus`.
   - Orphan `COMPLETED` transactions missing `orderSyncedAt`.
   - Pending `OutboxEvent` records via `dispatchPendingOutboxEvents()`.

---

## 10. FSM Helpers in `payments.constants.js`

- `canTransitionPaymentStatus(from, to)` ([L72-L75](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L72-L75)): Boolean membership check on `PAYMENT_STATUS_TRANSITIONS[from]`.
- `assertPaymentStatusTransition(from, to)` ([L83-L89](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L83-L89)): Throws `Error` on illegal jumps (used by `payments.model.js` `pre('validate')` hook).
- `getAllowedSourceStatuses(target, opts)` & `buildStatusTransitionFilter(target, opts)` ([L100-L132](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L100-L132)): Dynamically builds Mongoose `{ status: ... }` CAS filters directly from the FSM definition so queries and the FSM can never drift out of sync.

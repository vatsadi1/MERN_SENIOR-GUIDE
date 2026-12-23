# 04 — Complete Payment Lifecycle (Actual Code Walkthrough)

> **Purpose:** Trace a real online payment from the moment a customer taps **Pay** in the app until the order is `ORDER_PLACED` (`PAID`) — or safely recovered/reversed on failure.

---

## Step-by-Step Lifecycle Mapping

### Steps 1–3: Client Request, Authentication & Input Validation
- **Files & Functions:** [payments.routes.js#L35-L40](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.routes.js#L35-L40), [payments.validation.js#L98-L114](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.validation.js#L98-L114), [payments.controller.js#L35-L51](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.controller.js#L35-L51)
- **What Happens:**
  1. Customer app sends `POST /api/v1/payments/initiate` with `Authorization: Bearer <jwt>`, `Idempotency-Key: <uuid>`, and `{ orderId, redirectUrl? }`.
  2. `authenticateCustomer` sets `req.customer`.
  3. `validate({ body: initiatePaymentSchema })` verifies `orderId` format (24-hex ObjectId or `ORD-YYYY-N`) and checks `redirectUrl` via `isAllowedRedirectUrl()` (allowing only `localhost`, `127.0.0.1`, `medplatform.in`, `*.medplatform.in`).
  4. `paymentsController.initiatePayment` extracts `customerId`, `payload`, and `idempotencyKey`, then calls `paymentService.initiatePayment(...)`.

### Step 4: Idempotency Check (`resolveIdempotentInitiation`)
- **File & Function:** [payments.service.js#L460-L545](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L460-L545), [#L588-L616](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L588-L616)
- **What Happens:**
  - `normalizeIdempotencyKey` rejects missing/malformed keys (`400 Bad Request`).
  - `orderService.resolveOrder` + `assertOrderEligibleForInitiation` verify ownership (`order.customer === customerId`), `paymentMethod === 'ONLINE'`, `paymentStatus !== 'PAID'`, `status === 'PAYMENT_PENDING'`, and `Number.isSafeInteger(totalPayablePaise)`.
  - `buildInitiationRequestHash` creates a SHA-256 fingerprint of `{ customerId, orderId, redirectUrl }`.
  - `resolveIdempotentInitiation` checks **Redis** (`idemp:payment:initiate:<customerId>:<key>`) first, then **MongoDB** (`PaymentTransaction.findOne({ customer, idempotencyKey })`).
  - **Failure / Replay:** Matching key + matching hash + non-failed status returns the original `{ paymentUrl, ... , idempotentReplay: true }` with `200 OK` and `Idempotent-Replayed: true`. Reusing the same key with different params throws `409 Conflict`.

### Step 5: Distributed Redis Lock Acquisition
- **File & Function:** [payments.service.js#L620-L630](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L620-L630), [redisLock.js#L52](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L52)
- **Redis Operation:** `SET lock:payment:initiate:<order._id> <uuid> PX 30000 NX`, renewed every `10000ms` via Lua `RENEW_LOCK_LUA`.
- **Failure Scenario:** If a concurrent double-tap holds the lock, `acquireRedisLock` returns `{ acquired: false }` and `initiatePayment` immediately returns `409 Conflict` ("A payment session for this order is currently being initiated"). Inside the lock, order eligibility, idempotency, and `findActiveOrderTransaction` are re-checked, plus `MAX_ATTEMPTS_PER_ORDER` (`5`) rate limit.

### Step 6: Pre-Persist Payment Record Creation
- **File & Lines:** [payments.service.js#L674-L760](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L674-L760)
- **Database Change:** Inserts `PaymentTransaction` with `status: 'INITIATED'`, `merchantTransactionId: 'TXN-<orderCode>-<attemptIndex>-<16-hex-csprng>'`, `amountPaise: order.totalPayablePaise`, `idempotencyKey`, `idempotencyRequestHash`.
- **Why Pre-Persist:** Even if the process crashes or PhonePe times out in Step 7, an auditable ledger row already exists. DB partial unique indexes catch `E11000` collisions (`merchantTransactionId`, active `{ order: 1 }`, `{ customer, idempotencyKey }`).

### Steps 7–9: PhonePe API Request, `paymentUrl` Generation & Client Redirect
- **Files & Lines:** [payments.service.js#L764-L940](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L764-L940), [phonepe.client.js#L223-L300](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L223-L300)
- **External API:** `phonePeClient.createPayOrder` calls `StandardCheckoutClient.pay(...)` with a `10000ms` timeout (`withGatewayTimeout`).
- **Success:** Updates `PaymentTransaction.paymentUrl`, caches replay payload in Redis (`86400s` TTL), releases lock via `safeReleaseLock`, returns `201 Created` with `paymentUrl`.
- **Ambiguous Error (Timeout / 5xx):** `isAmbiguousGatewayError(err) === true` → atomically transitions transaction `INITIATED → UNKNOWN`, sets `nextReconciliationAt`, records & dispatches `DOMAIN_EVENTS.PAYMENT.RECONCILIATION_REQUESTED` via `OutboxEvent`.
- **Definite 4xx Rejection:** Transitions `INITIATED → FAILED`, freeing the order's partial unique index so the customer can retry with a new `Idempotency-Key`.

### Steps 10–13: Customer Pays → Webhook Arrives → Signature Verification & Parsing
- **Files & Lines:** [app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86), [payments.service.js#L948-L1010](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L948-L1010), [phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)
- **What Happens:**
  1. Customer completes payment on PhonePe (`paymentUrl`).
  2. PhonePe sends `POST /api/v1/payments/webhook` with `Authorization` header and JSON body (`req.rawBody` preserved by Express `verify` hook).
  3. `handleWebhook` calls `phonePeClient.validateCallback(PHONEPE_WEBHOOK_USERNAME, PHONEPE_WEBHOOK_PASSWORD, authHeader, rawBody)`. Invalid signature → `401 Unauthorized`.
  4. `parseWebhookPayload` extracts `merchantTransactionId`, `outcome` (`COMPLETED` / `PENDING` / `FAILED`), `amountPaise`, masked `instrument`, and runs `inspectPhonePePaymentDetails` (emitting a critical error alert if >1 `COMPLETED` sub-attempt appears in `paymentDetails[]`).
  5. Acquires per-transaction Redis mutex `lock:payment:txn:<merchantTransactionId>`.

### Steps 14–16: Settlement, Order Update & Outbox Event Creation
- **File & Function:** `settleCapturedPayment` ([payments.service.js#L1217-L1575](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L1217-L1575))
- **What Happens:**
  1. Verifies strict integer `amountPaise` parity (`transaction.amountPaise === amountPaise`); mismatch throws `400 Bad Request` and triggers critical mismatch handling.
  2. Opens MongoDB ACID session (`startPaymentDbTransaction` when replica set is active).
  3. CAS-updates `PaymentTransaction` (`status` → `COMPLETED`, saves `phonePeTransactionId`, `instrument`, appends `statusHistory`).
  4. CAS-updates `Order`: `PAYMENT_PENDING` → `ORDER_PLACED`, `paymentStatus: 'PAID'`, sets `storeAcceptanceDeadlineAt` (`+15 min`), appends `statusHistory` with UTR.
  5. Calls `recordOutboxEvent({ eventName: DOMAIN_EVENTS.PAYMENT.SUCCESS, ... , session })` inside the **same transaction**.
  6. Commits transaction, marks `orderSyncedAt`, and runs `safeDispatchCommittedOutbox` → `eventBus.emit(DOMAIN_EVENTS.PAYMENT.SUCCESS, ...)`.
- **Exception Paths:**
  - If `Order` was already `CANCELLED` / `EXPIRED`: triggers `executeLateRefund` (auto-refunds customer).
  - If `Order` was already `PAID` by another transaction: triggers `executeDuplicateCaptureRefund` (refunds excess capture while keeping active order `PAID`).

### Steps 17–18: Background Worker, Active Client Polling & Final Confirmation
- **Files:** [payments.worker.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.worker.js), [payments.service.js#L2466-L2725](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L2466-L2725) (`getPaymentStatus`), [#L3285-L3490](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L3285-L3490) (`reconcilePendingTransactions`)
- **What Happens:**
  - Customer app polls `GET /api/v1/payments/status/:orderId`. If transaction is still `INITIATED`/`PENDING`/`UNKNOWN`, backend acquires `lock:payment:txn:<id>`, calls `phonePeClient.getOrderStatus()`, and settles immediately via `settleCapturedPayment()` if `COMPLETED` (or marks `FAILED` if gateway confirms failure/`404 ORDER_NOT_FOUND`).
  - Meanwhile, `payments.worker.js` sweeps any unattended stuck payments, `REFUND_PENDING` transactions, orphan `COMPLETED` rows missing `orderSyncedAt`, and pending `OutboxEvent` records every `60s`.

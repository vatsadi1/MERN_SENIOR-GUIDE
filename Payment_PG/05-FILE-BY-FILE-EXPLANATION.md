# 05 — File-by-File Explanation

> Detailed breakdown of every file in the payment subsystem and its supporting infrastructure.

---

## 1. [payments.routes.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.routes.js)
- **Purpose:** Declares all HTTP endpoints under `/api/v1/payments` (mounted by [routes/index.js#L58](file:///C:/MDP%20Backend/mdp-mvp/backend/src/routes/index.js#L58)).
- **Lines:** 1–92.
- **Imports:** `express.Router`, `auth.js` (`authenticateCustomer`, `authenticateDriver`, `authenticateAdmin`), `validate.js`, `payments.controller.js`, `payments.validation.js`.
- **Exports:** `paymentsRouter`.
- **Endpoints:** `POST /initiate`, `GET /status/:orderId`, `POST /webhook` (no JWT middleware; signature verified in service), `POST /driver/generate-qr`, `POST /:orderId/refund`.
- **Error Strategy:** Validation/auth rejections short-circuit before hitting controller; async controller errors pass to `next(err)` → global `errorHandler`.

## 2. [payments.validation.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.validation.js)
- **Purpose:** Enforces strict request schemas and prevents Open Redirect phishing (`isAllowedRedirectUrl`).
- **Lines:** 1–164.
- **Imports:** `zod`, `paginationQuerySchema`, `payments.constants.js` (`IDEMPOTENCY_KEY_REGEX`, `PAYMENT_GATEWAY`, `PAYMENT_METHOD`, `PAYMENT_STATUS`).
- **Exports:** `orderIdParamSchema`, `transactionIdParamSchema`, `isAllowedRedirectUrl`, `idempotencyKeySchema`, `initiatePaymentSchema`, `refundPaymentSchema`, `driverDoorstepQrSchema`, `listPaymentsQuery`.
- **Production Considerations:** Rejects partial refunds (`amountPaise !== undefined` at lines 131–134) and untrusted redirect domains outside `localhost`, `127.0.0.1`, `medplatform.in`, and `*.medplatform.in` (lines 65–85).

## 3. [payments.controller.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.controller.js)
- **Purpose:** Thin HTTP transport adapter between Express `req`/`res` and `PaymentService`.
- **Lines:** 1–164.
- **Imports:** `ApiError`, `sendCreated`, `sendSuccess`, `paymentService`.
- **Exports:** `paymentsController`.
- **Execution Flow:** Extracts authenticated ID (`getCustomerId`, `getDriverId`), `req.validated?.body || req.body`, `req.headers['idempotency-key']`, and `req.rawBody` (on webhook). Sets `Idempotent-Replayed: true` header and returns `200` on replay vs `201` on fresh initiation (lines 43–47).

## 4. [payments.constants.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js)
- **Purpose:** Central Finite State Machine (FSM), frozen enums, timeout/retry limits, regexes, and PhonePe webhook state sets.
- **Lines:** 1–267.
- **Exports:** `PAYMENT_STATUS`, `PAYMENT_STATUS_TRANSITIONS`, `canTransitionPaymentStatus`, `assertPaymentStatusTransition`, `getAllowedSourceStatuses`, `buildStatusTransitionFilter`, `PROCESSABLE_TRANSACTION_STATUSES`, `ACTIVE_ORDER_PAYMENT_STATUSES`, `SETTLED_OR_LATE_STATUSES`, `RECONCILABLE_PAYMENT_STATUSES`, `RECONCILABLE_TRANSACTION_STATUSES`, `PAYMENT_GATEWAY`, `PAYMENT_METHOD`, `PAYMENT_CONFIG`, `IDEMPOTENCY_KEY_REGEX`, `UPI_VPA_REGEX`, `PAYMENT_METHOD_ALIAS_MAP`, `WEBHOOK_COMPLETED_STATES`, `WEBHOOK_FAILED_STATES`, `WEBHOOK_PENDING_STATES`, `REFUND_TYPE`.

## 5. [payments.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js)
- **Purpose:** Mongoose schema for `PaymentTransaction`, enforcing integer-paise math (`wholeNumber`), PCI-DSS safe instrument snapshots, audit trail (`statusHistory`), 9 indexes (including partial unique indexes), and `pre('validate')` FSM checks.
- **Lines:** 1–428.
- **Imports:** `mongoose`, `payments.constants.js`.
- **Exports:** `PaymentTransaction`.

## 6. [phonepe.client.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js)
- **Purpose:** Gateway Adapter / Facade isolating `@phonepe-pg/pg-sdk-node` (`^2.0.6`).
- **Lines:** 1–623.
- **Imports:** `StandardCheckoutClient`, `CustomCheckoutClient`, `StandardCheckoutPayRequest`, `CustomCheckoutPayRequest`, `PrefillUserLoginDetails`, `RefundRequest`, `Env` from `@phonepe-pg/pg-sdk-node`; `config`, `logger`, `ApiError`, `payments.constants.js`.
- **Exports:** `inspectPhonePePaymentDetails`, `isAmbiguousGatewayError`, `phonePeClient`.
- **Error Strategy:** Wraps SDK promises in `withGatewayTimeout(..., 10000)`; `wrapGatewayError` classifies 4xx definite rejections vs 5xx/timeout/network ambiguous errors (`isAmbiguous`).

## 7. [payments.service.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js)
- **Purpose:** Core FinTech state & settlement engine (`PaymentService extends BaseService`).
- **Lines:** 1–3494.
- **Dependencies:** `PaymentTransaction`, `Order`, `orderService`, `phonePeClient`, `acquireRedisLock`/`safeReleaseLock`, `redis`, `recordOutboxEvent`/`dispatchOutboxEvent`/`dispatchPendingOutboxEvents`, `isReplicaSetTopology`, `config`, `logger`, `ApiError`, `DOMAIN_EVENTS`.
- **Exports:** `resolveOrderCasMiss`, `normalizePaymentMethod`, `parseWebhookPayload`, `PaymentService`, `paymentService`.

## 8. [payments.worker.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.worker.js)
- **Purpose:** Background healing worker for stuck payments, pending refunds, orphan settlements, and outbox retries.
- **Lines:** 1–149.
- **Imports:** `mongoose`, `logger`, `PAYMENT_CONFIG`, `paymentService`.
- **Exports:** `scheduleTransactionReconciliation`, `runPaymentsReconcileTick`, `startPaymentsReconciliationWorker`, `stopPaymentsReconciliationWorker`.

## 9. Supporting Shared Infrastructure Files
- [backend/src/utils/redisLock.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js): Tokenized Redis mutex (`PX`/`NX`), Lua watchdog (`RENEW_LOCK_LUA`), and atomic Lua compare-and-delete (`RELEASE_LOCK_LUA`).
- [backend/src/shared/events/outbox.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.model.js) & [outbox.service.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.service.js): Transactional Outbox persistence (`dedupeKey` unique index) and exponential backoff retries (`MAX_OUTBOX_ATTEMPTS = 5`).
- [backend/src/shared/events/subscribers/index.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/subscribers/index.js): Registers `DOMAIN_EVENTS.PAYMENT.SUCCESS` logging and auto-refund triggers on `ORDER.CANCELLED`, `ORDER.STORE_REJECTED`, `DELIVERY.FAILED`.
- [backend/src/modules/orders/orders.worker.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/orders/orders.worker.js): Every 60s calls `orderService.processExpiredOrders()` to expire unaccepted `ORDER_PLACED` orders after 15m SLA, emitting `ORDER.STORE_REJECTED` which triggers automated refunds.
- [backend/src/app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86) & [backend/src/server.js#L55-L91](file:///C:/MDP%20Backend/mdp-mvp/backend/src/server.js#L55-L91): Raw body capture on `/payments/webhook` and worker/subscriber lifecycle hooks.

# 14 — Security and Production Readiness Audit

> **Methodology:** Evidence-based audit grounded strictly in verified files in `backend/src/modules/payments/`, `backend/src/config/`, `backend/src/shared/`, and `backend/src/utils/`.  
> **Overall Production Readiness Score:** **8.4 / 10** *(Strong FinTech settlement, concurrency, idempotency, and recovery core; gaps remain in real-time store push delivery, HTTP-layer rate limiting, and ops alerting pipelines.)*

---

## 1. Evidence Supporting the Score (What Is Production-Grade Today)

1. **Cryptographic Webhook Verification:** Uses `req.rawBody` ([app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86)) + dedicated `PHONEPE_WEBHOOK_USERNAME`/`PASSWORD` inside `validateCallback` ([phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)), with boot-time fail-fast in `PRODUCTION` ([env.js#L106-L128](file:///C:/MDP%20Backend/mdp-mvp/backend/src/config/env.js#L106-L128)).
2. **Whole-Paise Financial Parity:** `Number.isSafeInteger` validator on all money fields (`payments.model.js#L32-L35`) + strict `amountPaise` equality check in `settleCapturedPayment`.
3. **Multi-Layer Concurrency & Idempotency:** Redis tokenized mutex (`acquireRedisLock` + Lua watchdog + CAS delete) backed by MongoDB partial unique indexes (`{ order: 1 }`, `{ customer: 1, idempotencyKey: 1 }`, `{ 'refund.merchantRefundId': 1 }`).
4. **FSM + ACID + Outbox + Worker:** `PAYMENT_STATUS_TRANSITIONS` enforced in both CAS filters and Mongoose `pre('validate')`, ACID sessions when replica set is active, `OutboxEvent` persistence, and 60s leader-locked reconciliation sweeps.
5. **Automated Test Coverage:** `159` unit/module tests in `test/modules/payments/*.test.js` (`377` total suite tests) passing with `npm run lint` at `0` errors.

---

## 2. Prioritized Audit Findings

### Critical Issues
- **None found** in core money movement, signature verification, or duplicate-capture protection.

### High-Priority Issues

| # | Location | Problem & Real-World Impact | Recommended Fix | Mandatory Pre-Prod? |
| :-: | :--- | :--- | :--- | :---: |
| **H1** | [subscribers/index.js#L118-L123](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/subscribers/index.js#L118-L123) | `DOMAIN_EVENTS.PAYMENT.SUCCESS` only logs via Pino (`logger.info`). Store Dashboard receives no real-time WebSocket/FCM push when an online order becomes `ORDER_PLACED`. *(RECOMMENDED IMPROVEMENT — NOT CURRENTLY IMPLEMENTED)* | Wire FCM/WebSocket notification or enforce Store UI polling on `GET /api/v1/orders/store/queue`. | **Recommended** (depends on Store UI polling) |
| **H2** | [payments.routes.js#L35-L92](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.routes.js#L35-L92) | No Express HTTP IP/user rate-limiter middleware on `/initiate`, `/status/:orderId`, or `/webhook` (only DB-level `MAX_ATTEMPTS_PER_ORDER = 5` exists). Burst polling or abusive `/initiate` calls hit Redis/Mongo/PhonePe. *(RECOMMENDED IMPROVEMENT — NOT CURRENTLY IMPLEMENTED)* | Add Redis-backed rate limiting per IP/user on `/payments/initiate` and `/payments/status/:orderId`. | **Yes** (before high public traffic) |

### Medium-Priority Improvements

| # | Location | Problem & Impact | Recommended Fix |
| :-: | :--- | :--- | :--- |
| **M1** | [phonepe.client.js#L45-L92](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L45-L92) | Same-`merchantOrderId` multi-`COMPLETED` `paymentDetails[]` emits `logger.error` (`MULTIPLE_COMPLETED_ATTEMPTS_IN_SINGLE_ORDER`), but does not persist an ops-review flag on `PaymentTransaction` or notify an alerting channel (Slack/PagerDuty/email). | Connect `logger.error` alert fields to log-based alerting + optional admin review flag. |
| **M2** | [payments.service.js#L3285-L3353](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L3285-L3353) | `[RECONCILIATION EXHAUSTED]` (`MAX_RECONCILIATION_ATTEMPTS = 8`) and `OutboxEvent` dead-letters (`MAX_OUTBOX_ATTEMPTS = 5`) only log errors; no Admin dashboard queue/webhook alert notifies operators. | Expose an Admin ops endpoint / alert hook for exhausted reconciliations and `FAILED` outbox rows. |
| **M3** | [phonepe.client.js#L223-L275](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L223-L275) | Uses web `StandardCheckoutPayRequest` (`paymentUrl`). Mobile in-app browsers (`SFSafariViewController`) require `webview_flutter` redirect interception for clean auto-close. Native `createSdkOrder` is not yet exposed. | Keep `webview_flutter` for MVP; add optional `checkoutMode: 'SDK'` (`createSdkOrder`) post-launch for native UPI UX. |

### Low-Priority Improvements
- **L1 ([payments.validation.js#L131-L134](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.validation.js#L131-L134)):** Partial refunds are intentionally disabled; if item-level partial cancellations are introduced later, `refundPaymentSchema` and `PaymentTransaction.refund` will need multi-refund ledger support.
- **L2 (`test/modules/payments/*.test.js`):** Current test suite runs with mocked MongoDB/Redis/SDK; add a staging smoke test suite against a real MongoDB replica set + Redis instance.

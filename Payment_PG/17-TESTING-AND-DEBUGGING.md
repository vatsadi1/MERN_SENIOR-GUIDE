# 17 — Testing and Debugging Guide

> **Verified Test Suite:** `159 / 159` tests in `test/modules/payments/*.test.js` (`21` suites) and `377 / 377` tests across `backend/test/**/*.test.js` (`103` suites), with `npm run lint` passing at `0` errors.

---

## 1. Test Inventory (`backend/test/modules/payments/`)

| Test File | What It Verifies |
| :--- | :--- |
| `payments.constants.test.js` | `PAYMENT_STATUS`, `PAYMENT_STATUS_TRANSITIONS`, FSM helpers (`canTransitionPaymentStatus`, `buildStatusTransitionFilter`), limits |
| `payments.validation.test.js` | Zod schemas (`orderIdParamSchema`, `initiatePaymentSchema`, `refundPaymentSchema`, `driverDoorstepQrSchema`), `isAllowedRedirectUrl` |
| `payments.model.test.js` | `wholeNumber` integer-paise rejection of floats/unsafe ints, required refs, sub-schemas, 9 indexes, `pre('validate')` FSM hook |
| `payments.controller.test.js` | Identity extraction (`req.customer`/`req.driver` vs spoofable headers), `req.rawBody` forwarding, `paymentsRouter` auth middleware mounting |
| `payments.service.test.js` | Initiation, idempotency replays, Redis locks, gateway timeouts (`UNKNOWN`), webhooks (`validateCallback`, amount parity), `settleCapturedPayment`, `DUPLICATE_CAPTURE` auto-refund, `404 ORDER_NOT_FOUND` mapping, multi-`COMPLETED` `paymentDetails[]` critical alert |
| `payments.worker.test.js` | DB readiness skip, `reconcilePendingTransactions` overlap guard, `scheduleTransactionReconciliation` deduplication |

---

## 2. Running Tests & Linting

```powershell
# Run ESLint
npm run lint

# Run only Payment Module tests (fast, mocked DB/Redis/SDK)
node --test --import ./test/setup.js "test/modules/payments/*.test.js"

# Run full backend suite (needs localhost socket binding for supertest route tests)
npm test
```

---

## 3. Debugging Real Issues (Playbook)

### Scenario A: Flutter Stuck on "Confirming Payment" / `PENDING` After Paying
1. Check backend logs for `PhonePe getOrderStatus response received`:
   - **If `GET /api/v1/payments/status/:orderId` is NOT logged:** Flutter is not triggering polling after `paymentUrl` return (e.g., `SFSafariViewController` via `url_launcher` cannot auto-close; switch to `webview_flutter` intercepting `redirectUrl`).
   - **If `rawState: "PENDING"` appears in logs:** PhonePe UAT/Sandbox has not settled the payment yet (in Sandbox, real UPI apps like CRED/GPay do not approve UAT — use Test Card/Netbanking or PhonePe UAT Simulator).
   - **If `rawState: ""` and `ORDER_NOT_FOUND` (404):** Mapped by `getOrderStatus` to `FAILED` so the customer can retry with a new `Idempotency-Key`.

### Scenario B: Webhook Returns `401 Unauthorized`
- Verify `req.rawBody` capture in [app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86) is active (no middleware parses/mutates body before it).
- Verify `PHONEPE_WEBHOOK_USERNAME` and `PHONEPE_WEBHOOK_PASSWORD` match the PhonePe Dashboard Webhook configuration (do **not** put `clientId`/`clientSecret` there).

### Scenario C: Duplicate Capture or Same-QR Concurrent Scan
- Search Pino logs for:
  - `DUPLICATE_CAPTURE` (different `merchantTransactionId`s on 1 order → auto-refunded automatically).
  - `alert: "MULTIPLE_COMPLETED_ATTEMPTS_IN_SINGLE_ORDER"` (same `merchantOrderId` with >1 `COMPLETED` items in `paymentDetails[]` → requires PhonePe/ops reconciliation using the logged `completedAttempts[].transactionId` and `utr`).

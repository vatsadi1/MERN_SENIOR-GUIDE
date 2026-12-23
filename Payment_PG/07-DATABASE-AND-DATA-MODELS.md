# 07 — Database and Data Models (`PaymentTransaction`, `Order`, `OutboxEvent`)

> **Source of Truth:** [payments.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js), [outbox.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.model.js), and [orders.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/orders/orders.model.js).

---

## 1. Whole-Paise Money Invariant (`wholeNumber`)

Defined at [payments.model.js#L32-L35](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L32-L35):

```js
const wholeNumber = {
  validator: Number.isSafeInteger,
  message: '{PATH} must be a safe whole integer in paise (no decimals or unsafe precision allowed)',
};
```

- **Why `Number.isSafeInteger`:** Rejects floating-point rupees (`482.50`), `NaN`, `Infinity`, and integers exceeding `Number.MAX_SAFE_INTEGER`.
- **Applied To:** `amountPaise` (`min: 100`, i.e., ₹1.00), `gatewayFeePaise`, and `refund.amountPaise`.

---

## 2. `PaymentTransaction` Sub-Schemas

### A. `paymentStatusHistorySchema` ([payments.model.js#L41-L70](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L41-L70))
- **Fields:** `status` (`enum: PAYMENT_STATUS`), `changedAt` (`Date`), `source` (`'SYSTEM' | 'PHONEPE_S2S_WEBHOOK' | 'STATUS_API_POLL' | 'ADMIN' | 'DRIVER'`), `note`, `rawGatewayResponseCode`.
- **Purpose:** Append-only financial audit trail (`{ _id: false }`).

### B. `paymentInstrumentSchema` ([payments.model.js#L76-L115](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L76-L115))
- **Fields:** `type`, `utr`, `vpa`, `cardNetwork`, `cardLast4`, `bankTransactionId`, `pgServiceTransactionId`.
- **PCI-DSS Rule:** Only masked instrument metadata from PhonePe is persisted — never card numbers, CVVs, or UPI PINs.

### C. `paymentRefundSchema` ([payments.model.js#L121-L180](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L121-L180))
- **Fields:** `merchantRefundId`, `phonePeRefundId`, `amountPaise` (`wholeNumber`), `status` (`REFUND_PENDING | REFUNDED | REFUND_FAILED`), `refundUtr`, `reason`, `refundType` (`ORDER_REFUND | DUPLICATE_CAPTURE`), `attemptCount`, `initiatedAt`, `completedAt`, `failureReason`.

---

## 3. Main `PaymentTransaction` Fields ([payments.model.js#L185-L367](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L185-L367))

| Field | Type | Constraints / Defaults | Why It Exists |
| :--- | :--- | :--- | :--- |
| `merchantTransactionId` | `String` | `required`, `unique: true`, `index: true` | Gateway order key (`TXN-...`) sent to PhonePe |
| `phonePeTransactionId` | `String` | `default: null`, `index: true` | PhonePe's internal payment reference (`OM...` / attempt ID) |
| `order`, `orderCode` | `ObjectId`, `String` | `required`, `index: true` | Links transaction to `Order` (`orderCode` uppercase snapshot) |
| `customer`, `store` | `ObjectId` | `required`, `index: true` | Ownership & multi-tenant store queries |
| `amountPaise`, `currency`, `gatewayFeePaise` | `Number`, `String` | `wholeNumber`, default `'INR'` | Zero-rounding financial totals |
| `gateway`, `method` | `String` | Enums (`PAYMENT_GATEWAY`, `PAYMENT_METHOD`) | Distinguishes `PHONEPE` online vs `COD_DYNAMIC_QR` |
| `status` | `String` | `enum: PAYMENT_STATUS`, default `'INITIATED'` | Current FSM state |
| `idempotencyKey`, `idempotencyRequestHash` | `String` | `default: null` | DB-backed idempotency & payload parity |
| `driver`, `dynamicQrString` | `ObjectId`, `String` | `default: null` | Doorstep COD UPI QR attribution |
| `reconciliationAttempts`, `reconciliationScheduleVersion`, `nextReconciliationAt`, `lastReconciledAt`, `reconciliationExhaustedAt`, `orderSyncedAt`, `reconciliationOutboxRecordedAt` | `Number` / `Date` | Defaults `0` / `null` / `Date.now` | Durable crash-safe scheduling, exponential backoff, & orphan detection |

---

## 4. All 9 Indexes on `PaymentTransaction` ([payments.model.js#L188-L408](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L188-L408))

1. `{ merchantTransactionId: 1 }` (`unique: true`) — gateway webhook & status lookup anchor.
2. `{ order: 1, createdAt: -1 }` — lists all attempts for an order (newest first).
3. `{ order: 1 }` (`unique: true`, `partialFilterExpression: { status: { $in: ACTIVE_ORDER_PAYMENT_STATUSES } }`) — **DB-enforced single active/completed payment per order** even if Redis is unavailable.
4. `{ customer: 1, createdAt: -1 }` — customer payment history.
5. `{ status: 1, createdAt: -1 }` — admin ledger & settlement queries.
6. `{ status: 1, nextReconciliationAt: 1, reconciliationAttempts: 1 }` — worker Sweep 1 & 2 without collection scans.
7. `{ status: 1, orderSyncedAt: 1, updatedAt: 1 }` — orphan `COMPLETED` sync sweep.
8. `{ status: 1, updatedAt: 1 }` — fallback cutoff sweep.
9. `{ 'refund.merchantRefundId': 1 }` (`unique: true`, `sparse: true`) & `{ customer: 1, idempotencyKey: 1 }` (`unique: true`, `partialFilterExpression: { idempotencyKey: { $type: 'string' } }`) — refund & idempotency uniqueness anchors.

---

## 5. Schema-Level FSM Hook, ACID Sessions & CAS

- **Hydrated Document Guard ([payments.model.js#L413-L426](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L413-L426)):** `post('init')` records `doc._persistedStatus`, and `pre('validate')` calls `assertPaymentStatusTransition(this._persistedStatus, this.status)` so even direct `.save()` calls cannot bypass the FSM.
- **Atomic CAS Updates:** Service methods use `PaymentTransaction.findOneAndUpdate({ _id, status: buildStatusTransitionFilter(nextStatus) }, ...)` so concurrent webhook + polling threads never overwrite each other.
- **Replica-Set Aware ACID Transactions (`startPaymentDbTransaction`):** Uses `mongoose.startSession()` + `session.startTransaction()` when `isReplicaSetTopology()` is true (`payments.service.js#L62-L115`), falling back gracefully to atomic single-doc CAS in standalone local MongoDB.

---

## 6. `OutboxEvent` Model ([outbox.model.js#L17-L78](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.model.js#L17-L78))

- **Fields:** `eventName`, `aggregateType`, `aggregateId`, `dedupeKey` (`unique: true`), `payload` (`Mixed`), `status` (`PENDING | DISPATCHED | FAILED`), `attempts`, `nextRetryAt`, `dispatchedAt`, `lastError`.
- **Index:** `{ status: 1, createdAt: 1 }` for chronological FIFO worker recovery.

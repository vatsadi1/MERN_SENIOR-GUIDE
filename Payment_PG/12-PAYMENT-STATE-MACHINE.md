# 12 — Payment State Machine (FSM)

> **Primary File:** [payments.constants.js#L16-L132](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L16-L132) and [payments.model.js#L413-L426](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L413-L426)

---

## 1. Exact State Diagram (`PAYMENT_STATUS_TRANSITIONS`)

```mermaid
stateDiagram-v2
  [*] --> INITIATED: initiatePayment / generateQr
  INITIATED --> PENDING: Intermediate webhook / poll
  INITIATED --> UNKNOWN: Gateway timeout / 5xx
  INITIATED --> COMPLETED: Captured (Webhook / Poll)
  INITIATED --> FAILED: 4xx rejection / gateway FAILED
  INITIATED --> REFUND_PENDING: Late / Duplicate capture auto-reversal

  PENDING --> UNKNOWN: Ambiguous error
  PENDING --> COMPLETED: Captured
  PENDING --> FAILED: Gateway FAILED / expired
  PENDING --> REFUND_PENDING: Late / Duplicate capture auto-reversal

  UNKNOWN --> PENDING: Poll returns PENDING
  UNKNOWN --> COMPLETED: Poll/Webhook returns COMPLETED
  UNKNOWN --> FAILED: Poll returns FAILED / 404 ORDER_NOT_FOUND
  UNKNOWN --> REFUND_PENDING: Late / Duplicate capture auto-reversal

  COMPLETED --> REFUND_PENDING: processRefund / reversal
  REFUND_PENDING --> REFUNDED: Gateway refund COMPLETED
  REFUND_PENDING --> REFUND_FAILED: Gateway refund FAILED
  REFUND_FAILED --> REFUND_PENDING: Admin/System retry (-R2, -R3)

  FAILED --> [*]
  REFUNDED --> [*]
```

---

## 2. How the FSM Is Enforced at Runtime (Zero Illegal Jumps)

1. **Frozen Definition ([payments.constants.js#L31-L63](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L31-L63)):** `Object.freeze` prevents accidental runtime mutation of allowed transitions.
2. **CAS Query Filter Builder ([payments.constants.js#L100-L132](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L100-L132)):** `buildStatusTransitionFilter(targetStatus)` computes the exact MongoDB `{ status: { $in: [...] } }` filter directly from `PAYMENT_STATUS_TRANSITIONS` so atomic `findOneAndUpdate` queries can never perform illegal transitions.
3. **Mongoose Schema Hook ([payments.model.js#L413-L426](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.model.js#L413-L426)):** Tracks `_persistedStatus` on `init` and runs `assertPaymentStatusTransition` in `pre('validate')` for hydrated `.save()` calls.
4. **Decoupled Eligibility Sets ([payments.constants.js#L138-L174](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.constants.js#L138-L174)):** Separate frozen arrays distinguish `PROCESSABLE_TRANSACTION_STATUSES` (`INITIATED`, `PENDING`, `UNKNOWN`), `ACTIVE_ORDER_PAYMENT_STATUSES` (+ `COMPLETED` for partial unique index), and `RECONCILABLE_TRANSACTION_STATUSES` (+ `REFUND_PENDING`).

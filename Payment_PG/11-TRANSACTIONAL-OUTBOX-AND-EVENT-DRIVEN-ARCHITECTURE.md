# 11 — Transactional Outbox and Event-Driven Architecture

> **Primary Files:** [outbox.model.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.model.js), [outbox.service.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.service.js), [subscribers/index.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/subscribers/index.js), [payments.worker.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.worker.js)

---

## 1. The Dual-Write Problem (Why Direct `eventBus.emit()` Inside DB Work Is Unsafe)
If your server updates MongoDB (`Order.status = ORDER_PLACED`) and *then* emits an event to notify downstream consumers, what happens if Node.js crashes right between the DB write and the `emit()`? The order is `PAID`, but the event is **permanently lost**.

---

## 2. How MDP's Transactional Outbox Solves It

```mermaid
flowchart LR
  Txn["MongoDB ACID Session<br/>(Order + PaymentTransaction + OutboxEvent)"] -->|"Commit"| SafeDispatch["safeDispatchCommittedOutbox()"]
  SafeDispatch -->|"CAS Claim (PENDING -> DISPATCHED)"| Emit["eventBus.emit()"]
  Emit -->|"Throws"| Retry["Backoff Retry (30s..15m)<br/>up to 5 attempts -> FAILED"]
  Worker["payments.worker.js (60s sweep)"] -->|"dispatchPendingOutboxEvents()"| Emit
```

1. **Atomic Recording ([outbox.service.js#L24-L59](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.service.js#L24-L59)):**
   `recordOutboxEvent` inserts an `OutboxEvent` (`status: 'PENDING'`, unique `dedupeKey`) **inside the same `session`** as `PaymentTransaction` and `Order` updates (`settleCapturedPayment`, `initiatePayment` timeout, refunds). Duplicate `dedupeKey` (`E11000`) returns the existing record idempotently.
2. **Atomic Claim & Dispatch ([outbox.service.js#L64-L118](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.service.js#L64-L118)):**
   `dispatchOutboxEvent` atomically claims `status: 'PENDING' → 'DISPATCHED'` (`$inc: { attempts: 1 }`) before calling `eventBus.emit()`.
3. **Exponential Backoff & Dead-Lettering:**
   If `eventBus.emit()` throws, it reverts `status` to `'PENDING'` with `nextRetryAt = 30s * 2^(attempt-1)` capped at `15m` (`computeNextRetryAt` at [outbox.service.js#L15-L18](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.service.js#L15-L18)). After `MAX_OUTBOX_ATTEMPTS = 5`, it marks the record `'FAILED'` (dead-letter).
4. **Durable Worker Sweep ([outbox.service.js#L123-L145](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/outbox.service.js#L123-L145)):**
   `payments.worker.js` calls `dispatchPendingOutboxEvents()` every `60s` so crash-orphaned events always recover (**at-least-once delivery**).

---

## 3. Event Subscribers Wired to Payments ([subscribers/index.js#L118-L206](file:///C:/MDP%20Backend/mdp-mvp/backend/src/shared/events/subscribers/index.js#L118-L206))

| Event | Trigger | Action in Subscriber |
| :--- | :--- | :--- |
| `DOMAIN_EVENTS.PAYMENT.SUCCESS` | Order settled (`PAID`) | Logs capture details & UTR (future hook for store push/socket) |
| `DOMAIN_EVENTS.ORDER.CANCELLED` | Customer cancels `ONLINE` + `PAID` order | Calls `paymentService.processRefund(...)` |
| `DOMAIN_EVENTS.ORDER.STORE_REJECTED` | Store declines or 15m `orders.worker.js` SLA expires | Calls `paymentService.processRefund(...)` |
| `DOMAIN_EVENTS.DELIVERY.FAILED` | Doorstep delivery fails (`ONLINE` or paid `DYNAMIC_QR`) | Calls `paymentService.processRefund(...)` |
| `DOMAIN_EVENTS.PAYMENT.RECONCILIATION_REQUESTED` | Ambiguous `UNKNOWN` / intermediate `PENDING` | Calls `scheduleTransactionReconciliation(...)` (`15s` delay) |

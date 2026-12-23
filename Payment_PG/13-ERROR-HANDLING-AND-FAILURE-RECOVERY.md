# 13 — Error Handling and Failure Recovery (15 Real-World Scenarios)

> Every failure scenario below is mapped to MDP's actual recovery path in `payments.service.js`, `phonepe.client.js`, `payments.worker.js`, and `redisLock.js`.

| # | Real-World Scenario | What Happens in MDP | Functions / Code Path | Handled? |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **Customer double-clicks Pay** | 1st holds `lock:payment:initiate:<orderId>`; 2nd fails fast with `409 Conflict` | `initiatePayment` (`payments.service.js#L620-L630`) | **Yes** |
| 2 | **App retries on network timeout with same `Idempotency-Key`** | Returns cached `paymentUrl` (`200`, `Idempotent-Replayed: true`) with 0 gateway calls | `resolveIdempotentInitiation` (`#L460-L545`) | **Yes** |
| 3 | **PhonePe `createPayOrder` times out (10s)** | `isAmbiguousGatewayError` → marks `UNKNOWN`, schedules `OutboxEvent` + worker poll in `15s` | `initiatePayment` (`#L771-L869`) | **Yes** |
| 4 | **Payment succeeds, app never returns** | Webhook (`POST /webhook`) or `payments.worker.js` settles order to `ORDER_PLACED` + `PAID` | `handleWebhook` / `reconcilePendingTransactions` | **Yes** |
| 5 | **Webhook arrives twice** | 2nd call sees `status === 'COMPLETED'`, ensures `orderSyncedAt`, returns `200` idempotently | `handleWebhook` (`#L1015-L1035`) | **Yes** |
| 6 | **Webhook arrives before app polls `/status`** | Webhook settles DB; app's `/status/:orderId` reads settled `COMPLETED` state immediately | `getPaymentStatus` (`#L2497-L2507`) | **Yes** |
| 7 | **Webhook processing throws mid-way** | Redis lock releases in `finally`; PhonePe retries + `payments.worker.js` reconciles | `safeReleaseLock` + `payments.worker.js` | **Yes** |
| 8 | **Redis goes down** | `acquireRedisLock` degrades gracefully (`bypassed: true`); MongoDB partial unique index & CAS protect consistency | `redisLock.js#L74-L81`, `payments.model.js#L379` | **Yes** |
| 9 | **MongoDB transaction aborts** | Aborts session cleanly (`#L1562`), rolls back both `Order` & `PaymentTransaction` | `startPaymentDbTransaction` + `settleCapturedPayment` | **Yes** |
| 10 | **Worker crashes before marking Outbox `DISPATCHED`** | Outbox remains `PENDING`; next worker tick (`dispatchPendingOutboxEvents`) re-emits it | `outbox.service.js#L123-L145` | **Yes** |
| 11 | **Two webhooks race on same txn** | `lock:payment:txn:<id>` serializes them; DB CAS rejects the 2nd claim (`[CONCURRENT SETTLEMENT]`) | `handleWebhook#L990`, `settleCapturedPayment#L1370` | **Yes** |
| 12 | **Payment succeeded, Order sync missed (orphan)** | Worker Sweep 3 finds `COMPLETED` with `orderSyncedAt: null` and syncs Order | `reconcilePendingTransactions` | **Yes** |
| 13 | **Transaction stuck `PENDING`/`UNKNOWN` long-term** | Worker polls with exponential backoff up to `8` attempts, then logs `[RECONCILIATION EXHAUSTED]` for ops | `reconcilePendingTransactions#L3318-L3353` | **Yes** |
| 14 | **Customer pays on cancelled/expired order (Late Capture)** | `settleCapturedPayment` detects dead order and triggers `executeLateRefund` | `payments.service.js#L1488`, `#L2313` | **Yes** |
| 15 | **Two separate attempts capture for 1 order (Duplicate Capture)** | 2nd capture triggers `executeDuplicateCaptureRefund` while keeping Order `PAID` | `payments.service.js#L1329`, `#L2320` | **Yes** |
| 16 | **Concurrent same-QR scan yields 2 `COMPLETED` items in `paymentDetails[]`** | `inspectPhonePePaymentDetails` logs `CRITICAL` alert with all UTRs/txnIds (SDK `RefundRequest` targets `merchantOrderId` only) | `phonepe.client.js#L45-L92` | **Alert Only** |

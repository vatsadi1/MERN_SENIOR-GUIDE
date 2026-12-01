# MDP Payment Module — Complete Edge Cases, Solutions & Architectural Alternatives

**Target Codebase:** `mdp-mvp/backend` (`src/modules/payments/`, `src/utils/redisLock.js`, `src/shared/events/`, `src/modules/orders/orders.service.js`)  
**Gateway:** PhonePe Standard Checkout (`@phonepe-pg/pg-sdk-node`) + Doorstep NPCI UPI QR  
**Verification Status:** 92/92 unit tests passing across 18 suites + `eslint .` 0 errors.

---

## Architecture Quick Map

| Layer | File | Core Responsibility |
| :--- | :--- | :--- |
| **Constants & FSM** | `src/modules/payments/payments.constants.js` | Lifecycle states (`INITIATED`, `PENDING`, `UNKNOWN`, `COMPLETED`, `FAILED`, `REFUND_PENDING`, `REFUNDED`, `REFUND_FAILED`), strict transitions, lock/idempotency/retry limits |
| **Ledger Model** | `src/modules/payments/payments.model.js` | Integer paise schema, PCI-DSS masked instrument snapshot, audit `statusHistory`, unique `merchantTransactionId` & partial unique `(customer, idempotencyKey)` indexes |
| **Validation** | `src/modules/payments/payments.validation.js` | Zod schemas, integer paise bounds, `Idempotency-Key` format check, OWASP Open Redirect URL domain allowlist |
| **Gateway Adapter** | `src/modules/payments/phonepe.client.js` | 10s fail-fast timeout wrapper, ambiguous vs definite 4xx error classification, callback signature verification, refund & status APIs |
| **Service Engine** | `src/modules/payments/payments.service.js` | Payment initiation, S2S webhook processor, self-healing `getPaymentStatus`, late/manual refunds, Doorstep COD QR, `reconcilePendingTransactions` |
| **Controller & Routes** | `src/modules/payments/payments.controller.js`, `payments.routes.js` | `Idempotency-Key` header extraction (`201` fresh vs `200` replay + `Idempotent-Replayed: true`), auth & Zod boundary |
| **Distributed Mutex** | `src/utils/redisLock.js` | Tokenized (`crypto.randomUUID()`) Redis lock, Lua `PEXPIRE` watchdog renewal, atomic Lua Compare-and-Delete release |
| **Transactional Outbox** | `src/shared/events/outbox.model.js`, `outbox.service.js` | Persists domain events inside DB transaction session with unique `dedupeKey`, dispatches post-commit, recovers on restart |
| **Order Serialization** | `src/modules/orders/orders.service.js` | Per-order mutex (`lock:order:state:<orderId>`) + atomic CAS `Order.findOneAndUpdate` in `cancelOrder` & idempotent `markOrderRefunded` |
| **Auto-Refund Subscribers** | `src/shared/events/subscribers/index.js` | Event-driven refund triggers on `ORDER.CANCELLED`, `ORDER.STORE_REJECTED`, and `DELIVERY.FAILED` |

---

## Category A — Financial Precision, Amount Parity & Security Guards

### 1. Floating-Point Rounding Drift (Zero-Rounding Paise Rule)
- **Problem:** Storing amounts in decimal rupees (`540.50`, `0.1 + 0.2 === 0.30000000000000004`) causes silent paisa drift across carts, gateway captures, settlements, and refunds.
- **Solution Implemented:**
  - Every financial field (`amountPaise`, `gatewayFeePaise`, `refund.amountPaise`) is strictly integer paise (`₹1.00 = 100 paise`), minimum `100` paise.
  - Enforced across 3 layers: Zod (`payments.validation.js`: `.int().min(100)`), Gateway Adapter (`phonepe.client.js`: `Number.isInteger(amountPaise) && amountPaise >= 100`), and Mongoose (`payments.model.js`: `wholeNumber` validator using `Number.isInteger`).
- **Alternatives & Trade-offs:**
  - *Decimal/Numeric DB types (`Decimal128` in MongoDB / `NUMERIC(12,2)` in PostgreSQL) + `Big.js`/`decimal.js`:* Accurate for fractional sub-paise tax splits, but adds serialization overhead everywhere in JS and still requires conversion because Indian payment gateways (PhonePe/Razorpay) natively take integer paise.
  - *String-formatted currency (`"540.50"`):* Avoids binary float precision loss in JSON, but makes arithmetic/comparisons error-prone without parsing back to integers.

### 2. Untrusted Client Redirect URL / Open Redirect Phishing (OWASP CWE-601)
- **Problem:** If `POST /api/v1/payments/initiate` blindly passes `payload.redirectUrl` to PhonePe, an attacker can send `https://evil-phishing-site.com/verify-bank`. After paying on PhonePe, the victim is redirected inside the app's WebView or browser to a malicious phishing page under the trust of the MDP checkout flow.
- **Solution Implemented (`payments.validation.js` -> `isAllowedRedirectUrl` + `payments.service.js`):**
  - Strictly allows only `http:`/`https:` schemes (blocking `javascript:`, `data:`, custom arbitrary schemes).
  - Enforces hostname allowlist: `localhost` / `127.0.0.1` (dev) and `medplatform.in` / `*.medplatform.in` (production/staging subdomains).
  - Falls back to trusted server config (`config.phonepe.redirectUrl`) when omitted.
- **Alternatives & Trade-offs:**
  - *Relative path only (`returnPath: "/orders/123"`):* Client only sends a path; server joins it with `config.phonepe.redirectUrl` origin. Zero external host parsing needed, though slightly less flexible if multiple web portals exist (e.g., customer web vs PWA vs app link).
  - *Zero client input (Canonical server-constructed URL):* Backend always builds `https://app.<brand>/payment-status?orderId=...` and rejects client overrides completely. Strongest security, zero flexibility for multi-client callback routes.

### 3. Spoofed / Unauthenticated Webhook Requests
- **Problem:** `POST /api/v1/payments/webhook` is a public endpoint reachable on the internet. An attacker can send a fake `{ state: "COMPLETED" }` JSON payload to get free medicines without paying.
- **Solution Implemented (`phonepe.client.js` -> `validateCallback` + `payments.service.js` Step 1):**
  - Verifies cryptographic signature header (`authorization` / `x-verify`) using `client.validateCallback(clientId, clientSecret, authHeader, rawBody)` via `@phonepe-pg/pg-sdk-node` before touching any database record.
  - Missing header or `PhonePeException` signature mismatch immediately throws HTTP `401 Unauthorized` (`ApiError.unauthorized`).
- **Alternatives & Trade-offs:**
  - *IP Whitelisting + mTLS:* Restricting ingress at NGINX/API Gateway/WAF to PhonePe's published webhook CIDR ranges. Great defense-in-depth, but IP ranges can change and still requires cryptographic HMAC/SHA verification at the app layer.
  - *No-Trust Status Re-Query:* Ignore webhook payload contents entirely; only extract `merchantTransactionId` and call `phonePeClient.getOrderStatus()` directly. Very secure against spoofing, but adds extra network latency and gateway rate-limit usage to every single webhook.

### 4. Webhook Amount Missing, Zero, Decimal, or Mismatched (`if (amountPaise)` Falsy Bypass)
- **Problem:** Previously, `if (amountPaise && amountPaise !== transaction.amountPaise)` had a classic JS truthiness bug: if a malformed or spoofed payload arrived with `amount: 0`, `amount: undefined`, or `amount: null`, `if (amountPaise ...)` evaluated to `false` and **skipped the parity check completely**.
- **Solution Implemented (`payments.service.js` -> `handleWebhook` CASE A 5.1):**
  - Strict mandatory integer parity check:
    ```js
    if (!Number.isInteger(amountPaise) || amountPaise <= 0 || amountPaise !== transaction.amountPaise)
    ```
  - Rejects `0`, negative numbers, `undefined`, `null`, floats (`540.5`), and mismatched amounts with HTTP `400 Bad Request` (`[FINANCIAL MISMATCH]`).
- **Alternatives & Trade-offs:**
  - *Query authoritative `getOrderStatus()` on mismatch vs hard-rejecting:* Rejecting with `400` immediately prevents fraud and prevents crediting underpaid orders; ops/reconciliation can separately inspect disputed anomalies.

### 5. PCI-DSS Compliance & Raw Instrument Exposure
- **Problem:** Storing raw debit/credit card numbers, CVVs, or full expiry dates violates RBI/PCI-DSS regulations and creates catastrophic breach liability.
- **Solution Implemented (`payments.model.js` -> `paymentInstrumentSchema`):**
  - Card/UPI collection happens entirely on PhonePe's hosted Standard Checkout page; backend stores only masked metadata returned by PhonePe (`utr`, `vpa`, `cardNetwork`, `cardLast4`, `bankTransactionId`, `pgServiceTransactionId`).
- **Alternatives & Trade-offs:**
  - *Custom Checkout + Tokenized Vault (PhonePe Custom Checkout / Tokenization API):* Gives full custom UI inside Flutter, but increases PCI-DSS SAQ scope and requires managing RBI Card-on-File Tokenization (CoFT) compliance. Standard Checkout keeps compliance scope minimal (`SAQ-A`).

---

## Category B — Initiation Concurrency, Idempotency & Guards

### 6. Order Ownership, Payment Method (COD vs ONLINE), & Terminal State Guards
- **Problem:** A malicious customer tries to pay for another customer's order, initiates online payment for a `COD` order, or pays for an already `CANCELLED` / `STORE_REJECTED` order.
- **Solution Implemented (`payments.service.js` -> `initiatePayment` Steps 3, 4, 5):**
  - Verifies `String(order.customer) === String(customerId)` (`403 Forbidden`).
  - Verifies `order.paymentMethod === 'ONLINE'` (`400 Bad Request`).
  - Rejects `CANCELLED`, `STORE_REJECTED`, or non-`PAYMENT_PENDING` states before acquiring any lock or calling PhonePe.
- **Alternatives & Trade-offs:**
  - *Switching COD -> Online mid-checkout:* Could allow upgrading COD to Online via a dedicated `POST /orders/:id/switch-payment-method` endpoint before dispatch; keeping `initiatePayment` strict avoids split-ledger confusion.

### 7. `order.status === PAYMENT_PENDING` vs `order.paymentStatus === PAID` Nested Logic Desync
- **Problem:** Earlier, the already-paid guard (`order.paymentStatus === 'PAID'`) was nested *inside* `if (order.status !== ORDER_STATUS.PAYMENT_PENDING)`. If an inconsistent state ever occurred (`status: 'PAYMENT_PENDING'` + `paymentStatus: 'PAID'`), execution skipped the nested `if` and called PhonePe anyway, risking double payment.
- **Solution Implemented (`payments.service.js` -> `initiatePayment` Step 4.5):**
  - Un-nested into an independent top-level guard before Step 5:
    ```js
    if (order.paymentStatus === ORDER_PAYMENT_STATUS.PAID || order.status === ORDER_STATUS.ORDER_PLACED) {
      throw ApiError.conflict(...);
    }
    ```
  - Note: Online payment completion updates `order.status` and `order.paymentStatus` together in atomic MongoDB writes so the inconsistent combination shouldn't arise normally, and Step 4.5 defends against it even if manual/external scripts mutate one field.
- **Alternatives & Trade-offs:**
  - *Derived single enum / Mongoose pre-save invariant hook:* Rejecting `(PAYMENT_PENDING + PAID)` inside `Order` pre-save middleware prevents invalid writes at the schema level too (defense-in-depth alongside Step 4.5).

### 8. Infinite Payment Retry Abuse (Rate Limiting per Order)
- **Problem:** During the 15-minute checkout/cart lock window, a user or bot could trigger hundreds of `POST /payments/initiate` calls, exhausting PhonePe API quotas or polluting the DB ledger.
- **Solution Implemented (`payments.constants.js` + `payments.service.js` Step 6):**
  - Enforces `PAYMENT_CONFIG.MAX_ATTEMPTS_PER_ORDER = 5` by counting `PaymentTransaction.countDocuments({ order: order._id })` and rejecting the 6th attempt with `400 Bad Request`.
- **Alternatives & Trade-offs:**
  - *Sliding-window IP/User rate limiter in Redis (`express-rate-limit` + Redis):* Protects across multiple orders too (e.g., max 20 payment initiations per user per hour). Best used alongside per-order limit, not instead of it.
  - *Atomic `$inc` counter on `Order` document:* Avoids `countDocuments()` query entirely, though querying `PaymentTransaction` directly stays accurate when idempotent replays don't create new documents.

### 9. Double-Click `countDocuments()` TOCTOU Race Condition
- **Problem:** If a customer double-clicks "Pay Now" within 2ms, Request A and Request B both read `countDocuments() === 0`, compute `attemptIndex = 1`, and hit PhonePe simultaneously — risking duplicate checkout sessions or `E11000` collisions.
- **Solution Implemented (`payments.service.js` Step 5.5 + `src/utils/redisLock.js`):**
  - Per-order Redis distributed mutex `lock:payment:initiate:<order._id>` is acquired **before** `countDocuments()`, `PaymentTransaction.create()`, and `phonePeClient.createPayOrder()`.
  - Concurrent Request B is rejected in `< 1ms` with HTTP `409 Conflict` without touching PhonePe.
- **Alternatives & Trade-offs:**
  - *MongoDB atomic `$inc` `paymentAttempts` on `Order` document:* Gives unique `attemptIndex` without Redis, **but** still lets Request A and Request B both call PhonePe and create 2 live checkout URLs simultaneously. Mutex stops the 2nd gateway call at the gate.

### 10. `Math.random()` Nonce Collision Claim vs CSPRNG + DB Unique Index
- **Problem:** Generating transaction IDs with `Math.random().toString(36).substring(2, 6)` (~1.6M combinations) is neither cryptographically random nor collision-free. Under high scale or birthday-paradox collisions, duplicate IDs fail with unhandled `500` errors.
- **Solution Implemented (`payments.model.js` + `payments.service.js` Step 7):**
  - Replaced `Math.random()` with Node's CSPRNG `crypto.randomBytes(8).toString('hex')` (64-bit cryptographic entropy, 16 hex chars, safe within PhonePe's `merchantOrderId` limits).
  - Enforced uniqueness at the database layer via `merchantTransactionId: { unique: true }` index on `PaymentTransaction`.
  - Wrapped `PaymentTransaction.create()` in a bounded retry loop (`MAX_TXN_ID_RETRIES = 3`) catching `E11000` duplicate key errors on `merchantTransactionId` and regenerating a fresh nonce.
- **Alternatives & Trade-offs:**
  - *Full `crypto.randomUUID()` / ULID / MongoDB `Counter` sequence:* `UUIDv4` (36 chars) or sequential `Counter.nextSequence()` guarantees zero collision by design. `crypto.randomBytes(8)` keeps `TXN-ORD-YYYY-XXXX-1-<16hex>` compact (~36–40 chars) for both PhonePe and UPI `tr` limits without an extra `Counter` DB roundtrip.

### 11. Naive Redis Lock Flaws (`TTL < Gateway Timeout` & Blind `redis.del()`)
- **Problem:**
  1. Earlier lock TTL was `10s` (`EX: 10`), equal to PhonePe's `10s` API timeout. If gateway call took `10s` + DB writes took `1s`, the lock expired *before* Request A hit `finally`.
  2. Request B then acquired the lock, and Request A's `finally { redis.del(lockKey) }` blindly deleted Request B's active lock, letting Request C enter too.
- **Solution Implemented (`src/utils/redisLock.js` -> `acquireRedisLock` + `payments.constants.js`):**
  - **Random Owner Token:** Every acquisition generates `crypto.randomUUID()` and stores it via `SET key <token> NX PX <ttlMs>`.
  - **Extended TTL + Watchdog Heartbeat:** `INITIATE_LOCK_TTL_MS = 30_000` (30s) with `.unref()`'d heartbeat every `10_000ms` running Lua `RENEW_LOCK_LUA` (`GET == token` -> `PEXPIRE` so deleted keys are never recreated). If process crashes, Redis auto-expires after 30s (no deadlock).
  - **Atomic Compare-and-Delete Release:** `lock.release()` runs Lua `RELEASE_LOCK_LUA`:
    ```lua
    if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("DEL", KEYS[1]) else return 0 end
    ```
    An expired holder can never delete another request's lock.
- **Alternatives & Trade-offs:**
  - *Redlock across 3–5 independent Redis masters:* Useful if Redis runs as non-replicated cluster where single-node failover could lose locks. In single-Redis setups, tokenized Lua CAS + downstream MongoDB unique indexes / CAS acts as the true fencing barrier.
  - *PostgreSQL advisory locks / ZooKeeper / etcd:* Stronger linearizability guarantees, at the cost of extra infrastructure complexity beyond MDP's MongoDB + Redis stack.

### 12. Mutex vs Idempotency-Key (Sequential Retries & Parameter Tampering)
- **Problem:** A Redis mutex only prevents *concurrent* requests running at the same millisecond. Once Request A succeeds and releases the lock, if a mobile app drops Wi-Fi before reading the `201` response and retries 5 seconds later, the mutex is already free — creating Attempt #2, burning retry quota, and hitting PhonePe again.
- **Solution Implemented (`payments.model.js`, `payments.validation.js`, `payments.controller.js`, `payments.service.js`):**
  - **Client `Idempotency-Key` Header / Payload:** Validated against `^[a-zA-Z0-9._:-]{8,128}$`.
  - **SHA-256 Request Fingerprint:** `idempotencyRequestHash` hashes `{ customerId, orderId, redirectUrl }`. Reusing a key with different order/redirect parameters immediately throws `409 Conflict`.
  - **Durable DB Anchor + Fast Redis Cache:** Partial unique compound index `{ customer: 1, idempotencyKey: 1 }` (`partialFilterExpression: { idempotencyKey: { $type: 'string' } }`) on `PaymentTransaction`, backed by Redis cache (`idemp:payment:initiate:<customerId>:<key>`, `IDEMPOTENCY_TTL_SECONDS: 86_400`).
  - **Pre-Lock Fast Check + In-Lock Double-Check + `E11000` Race Fallback:** Sequential retries replay the exact original `{ paymentId, merchantTransactionId, paymentUrl, ... }` (`200 OK` + `Idempotent-Replayed: true`, `idempotentReplay: true`) with **0 gateway calls** and **0 extra attempts**. Retrying a `FAILED` or `UNKNOWN` key throws `409` requiring a fresh key.
- **Alternatives & Trade-offs:**
  - *Dedicated `IdempotencyRecord` collection/middleware for all POST APIs:* Generalizes idempotency to `createOrder` and `processRefund` too, whereas embedding on `PaymentTransaction` avoids cross-collection writes for payment initiation.

---

## Category C — Gateway Timeouts, Network Failures & Persistence Isolation

### 13. Unbounded PhonePe SDK Hang / Thread Exhaustion
- **Problem:** If PhonePe servers become unresponsive or drop packets without TCP RST, Node.js promises can hang indefinitely, exhausting Express connections and holding Redis locks.
- **Solution Implemented (`phonepe.client.js` -> `withGatewayTimeout`):**
  - Wraps all 4 PhonePe SDK calls (`createPayOrder`, `getOrderStatus`, `refundOrder`, `getRefundStatus`) in `Promise.race` against `GATEWAY_REQUEST_TIMEOUT_MS = 10_000` (10s) with `clearTimeout` cleanup, failing fast with `ETIMEDOUT` -> `503 Service Unavailable`.
- **Alternatives & Trade-offs:**
  - *`AbortController` passed directly to Axios/HTTP layer:* Cancels the underlying TCP socket immediately rather than only rejecting the outer Promise while the SDK's Axios request finishes in the background. Ideal future enhancement if migrating off the opaque SDK wrapper to direct REST calls.

### 14. Half-Open Timeout Marked `FAILED` vs `UNKNOWN` (Gateway May Have Created Session)
- **Problem:** Previously, any error thrown by `phonePeClient.createPayOrder()` — including a network `ETIMEDOUT` or `503` — immediately marked `PaymentTransaction.status = 'FAILED'` (a terminal state). If PhonePe had actually created the session just before the network drop, the local ledger falsely showed terminal `FAILED`.
- **Solution Implemented (`payments.constants.js`, `phonepe.client.js` -> `isAmbiguousGatewayError`, `payments.service.js` Step 8A & `getPaymentStatus`):**
  - Added `PAYMENT_STATUS.UNKNOWN` (`UNKNOWN -> PENDING | COMPLETED | FAILED`).
  - `isAmbiguousGatewayError(err)` classifies **definite `4xx` gateway rejections** (`400`, `401`, `403`, `404`, `409`, `422`, `429`, excluding `408`) as `isAmbiguous = false` ➔ **`FAILED`**, while timeouts (`ETIMEDOUT`, `408`), socket drops, and `5xx` errors become `isAmbiguous = true` ➔ **`UNKNOWN`**.
  - `getPaymentStatus()` and `reconcilePendingTransactions()` actively poll `phonePeClient.getOrderStatus()` for `UNKNOWN` transactions to reconcile them to `COMPLETED`, `PENDING`, or `FAILED`.
- **Alternatives & Trade-offs:**
  - *Background verification immediately after timeout (inline retry of `getOrderStatus` once):* Immediately resolves fast transient drops before returning to client, at the cost of adding 1–2s extra latency to an already timed-out request.

### 15. Gateway Success Followed by Local `transaction.save()` Failure
- **Problem:** Previously, `phonePeClient.createPayOrder()` and `transaction.save()` (saving `paymentUrl`) lived inside a single `try/catch`. When PhonePe succeeded and created a live session, a subsequent MongoDB failure in `transaction.save()` jumped into `catch (gatewayErr)` and overwrote `transaction.status = 'FAILED'`.
- **Solution Implemented (`payments.service.js` -> Step 8A vs Step 8B):**
  - Strictly isolated **Step 8A (Gateway Call)** and **Step 8B (Local DB Save)** into separate `try/catch` blocks.
  - Because `PaymentTransaction.create()` already pre-persisted `INITIATED` **before** calling PhonePe (Pre-Persist Ledger Pattern), if Step 8B's `transaction.save()` fails after PhonePe succeeds, Step 8B logs `[LOCAL PERSISTENCE FAILURE]`, throws `503 Service Unavailable`, and **leaves the pre-persisted transaction non-terminal (`INITIATED`)** so webhooks or `getPaymentStatus` can still reconcile it.
- **Alternatives & Trade-offs:**
  - *Async retry queue (BullMQ) to persist `paymentUrl` in background + cache URL in Redis:* Lets customer still recover the exact `paymentUrl` on retry if MongoDB was momentarily down while Redis stayed up.

---

## Category D — S2S Webhook Processing, DB Atomicity & Events

### 16. PhonePe API v1 vs v2 Payload Format Assumptions & Enum Mismatch
- **Problem:**
  1. Code only parsed v1 structures (`payload.response` base64 -> `data.merchantTransactionId`, `data.paymentInstrument`) and ignored the `CallbackResponse` object returned by PhonePe Node SDK v2's `validateCallback()` (`payload.merchantOrderId`, `payload.paymentDetails[]`, `rail.utr`, `rail.vpa`).
  2. PhonePe returns `'UPI'` or `'NET_BANKING'`, while `payments.model.js` `method` enum expects `'UPI_INTENT'` or `'NETBANKING'` — risking Mongoose validation errors on save.
- **Solution Implemented (`phonepe.client.js` + `payments.service.js` -> `parseWebhookPayload`, `normalizePaymentMethod`):**
  - `validateCallback` returns the parsed `CallbackResponse` cleanly; `parseWebhookPayload(payload, verifiedCallback)` seamlessly normalizes PhonePe v2 (`payload` + `paymentDetails[]`), v1 Base64 (`{ response }`), and flat sandbox payloads into one canonical structure.
  - `normalizePaymentMethod()` maps `UPI -> UPI_INTENT`, `NET_BANKING -> NETBANKING`, `CREDIT_CARD`/`DEBIT_CARD -> CARD`, etc., safely preserving model enum compliance.
- **Alternatives & Trade-offs:**
  - *Strict Zod discriminated union per PhonePe API version:* Fails fast on unknown schema drift instead of permissive field fallback, though requiring immediate schema updates whenever PhonePe adds optional fields.

### 17. Concurrent Duplicate Webhook Race
- **Problem:** Two identical webhooks arriving at the exact same millisecond both pass an initial `if (transaction.status === COMPLETED)` read check before either writes `COMPLETED`, leading to duplicate `ORDER_PLACED` transitions, duplicate `eventBus.emit()` notifications, or double `refundOrder()` calls on dead orders.
- **Solution Implemented (`payments.service.js` Step 2.5 + Step 5):**
  - **Layer 1:** Per-transaction Redis mutex (`lock:payment:txn:${merchantTransactionId}`) acquired *before* `resolveTransaction()` and `Order.findById()`, blocking concurrent duplicates with `409 Conflict`.
  - **Layer 2 (Redis-down resilience):** Atomic MongoDB Compare-and-Swap (`PaymentTransaction.findOneAndUpdate({ _id, status: { $in: ['INITIATED', 'PENDING', 'UNKNOWN'] } }, ...)`). Only one worker can match; the loser receives `null` and exits cleanly without side effects.
  - Same mutex + CAS protects `getPaymentStatus()` so client polling never races with incoming webhooks.
- **Alternatives & Trade-offs:**
  - *Webhook Inbox / Event Deduplication Table (`WebhookEvent` keyed by `providerEventId` or payload hash):* Deduplicates at HTTP ingress before touching business tables, though relies on PhonePe always supplying a stable event ID across retries.

### 18. Stale / Concurrent `FAILED` Webhook Downgrading a `COMPLETED` Transaction
- **Problem:** Out-of-order network delivery (e.g., bank initially delayed/failed a sub-attempt, then customer paid, and delayed `FAILED` webhook arrived afterwards) could overwrite `COMPLETED -> FAILED` if updates don't enforce state preconditions.
- **Solution Implemented (`payments.service.js` Step 4 + CASE B CAS):**
  - Step 4 exits idempotently if `transaction.status` is `COMPLETED`, `REFUND_PENDING`, `REFUNDED`, or `FAILED`.
  - CASE B `PaymentTransaction.findOneAndUpdate` explicitly filters `status: { $in: ['INITIATED', 'PENDING', 'UNKNOWN'] }` — mathematically preventing a `FAILED` webhook from ever overwriting `COMPLETED` even in a concurrent race.
- **Alternatives & Trade-offs:**
  - *Numeric monotonic state rank (`INITIATED: 1, PENDING: 2, COMPLETED: 10, REFUNDED: 20`) or Mongoose optimistic concurrency (`__v`):* Useful if many intermediate states have strict precedence ordering.

### 19. Order State Concurrency (Customer `cancelOrder` Racing With `handleWebhook`)
- **Problem:** Webhook reads `order.status === 'PAYMENT_PENDING'` (passes `isDeadOrder === false`). At that instant, customer taps "Cancel Order" -> `orders.service.js` releases inventory, sets `order.status = 'CANCELLED'`, and saves. Webhook then runs blind `await order.save()`, overwriting `CANCELLED` back to `ORDER_PLACED` **after stock was already released**!
- **Solution Implemented (`orders.service.js` -> `cancelOrder` + `payments.service.js` -> `handleWebhook` / `getPaymentStatus`):**
  - Shared per-order distributed mutex `lock:order:state:${order._id}` serializes `cancelOrder()` and payment order transitions (acquired *after* `lock:payment:txn:...` in webhooks, maintaining strict lock hierarchy to stay deadlock-free).
  - Re-reads `freshOrder = await Order.findById(order._id)` inside the order lock.
  - Replaces blind `order.save()` with atomic conditional `Order.findOneAndUpdate({ _id, status: ORDER_STATUS.PAYMENT_PENDING }, ...)` (and `{ status: { $in: CANCELLABLE_ORDER_STATUSES } }` in `cancelOrder`).
  - If `Order.findOneAndUpdate` returns `null` because the order was cancelled mid-flight, webhook aborts `ORDER_PLACED`, checks latest order state, and automatically triggers `executeLateRefund()`!
- **Alternatives & Trade-offs:**
  - *MongoDB multi-document transaction locking both `Order` and `PaymentTransaction` with `readConcern: 'snapshot'` & `writeConcern: 'majority'`:* Works cleanly inside a replica set without Redis, though requires replica-set infrastructure and retry loops on `WriteConflict` (`TransientTransactionError`).

### 20. MongoDB Replica-Set Fallback Partial Writes
- **Problem:** On standalone MongoDB (or when replica set transactions fail to start), `session` falls back to `null`. Updating `PaymentTransaction` and `Order` sequentially risks `PaymentTransaction === COMPLETED` while `Order === PAYMENT_PENDING` if the 2nd write fails.
- **Solution Implemented (`payments.service.js` -> `handleWebhook`, `reconcileCompletedTransaction`, `reconcilePendingTransactions`):**
  - Uses replica-set ACID `session` whenever `mongoose.connection?.readyState === 1` supports transactions.
  - In standalone fallback mode, both `PaymentTransaction` and `Order` updates remain atomic conditional `findOneAndUpdate` calls.
  - If `Order` update fails or sees mid-flight cancellation, Step 4 (`reconcileCompletedTransaction`) on PhonePe's next webhook retry AND `reconcilePendingTransactions()` automatically detect `COMPLETED` transaction + `PAYMENT_PENDING` (or dead) order and heal it (or initiate late refund).
- **Alternatives & Trade-offs:**
  - *Hard-fail startup if MongoDB is not a Replica Set:* Guaranteeing ACID multi-doc transactions by refusing standalone deployments in staging/production (e.g. checking `hello.setName` at boot) eliminates split writes altogether.

### 21. Process Crash Between DB Commit & Event Emission (Event Delivery Loss)
- **Problem:** Emitting `eventBus.emit(DOMAIN_EVENTS.PAYMENT.SUCCESS)` only in memory *after* `commitTransaction()` means if Node crashes (OOM / deploy kill) in that 1ms gap, the database says `ORDER_PLACED` & `PAID`, but downstream subscribers (Chemist alert, notifications, refunds) never run.
- **Solution Implemented (`src/shared/events/outbox.model.js`, `outbox.service.js`, `payments.service.js`):**
  - **Transactional Outbox Pattern:** `OutboxEvent` document (with unique `dedupeKey`, e.g., `payment.success:<merchantTransactionId>`) is inserted **inside the same MongoDB `session`** as `PaymentTransaction` and `Order`.
  - After commit, `dispatchOutboxEvent()` atomically claims `{ _id, status: 'PENDING' } -> 'DISPATCHED'` and emits via `eventBus`.
  - Recovery sweep `dispatchPendingOutboxEvents()` (invoked in `reconcilePendingTransactions()`) replays any `PENDING` events left behind after a crash.
- **Alternatives & Trade-offs:**
  - *MongoDB Change Streams + Kafka / BullMQ / SQS relay:* A separate worker tails MongoDB's oplog (`OutboxEvent` inserts) or pushes committed jobs to Redis/BullMQ for persistent cross-process retries with exponential backoff. Best upgrade once moving beyond a modular monolith.

### 22. Unknown / Pending Gateway Webhook States Silently Acknowledged
- **Problem:** Previously, any state other than `COMPLETED` or `FAILED` (e.g. `PENDING`, `DEEMED`, or an unrecognized gateway code) hit the default fallback `return { success: true, message: 'Webhook received and processed' }` with zero DB status update or reconciliation trigger.
- **Solution Implemented (`payments.service.js` -> `handleWebhook` CASE C/D + `reconcilePendingTransactions`):**
  - `PENDING` (`CASE C`) updates `INITIATED`/`UNKNOWN -> PAYMENT_STATUS.PENDING` (`needsReconciliation: true`).
  - Unrecognized states (`CASE D`) persist `PAYMENT_STATUS.UNKNOWN` with `gatewayErrorCode: rawState` (`needsReconciliation: true`) and warn log `[WEBHOOK UNKNOWN STATE]`.
  - `reconcilePendingTransactions()` sweeps stuck `INITIATED` / `PENDING` / `UNKNOWN` transactions via `phonePeClient.getOrderStatus()` and `REFUND_PENDING` reversals via `phonePeClient.getRefundStatus()`.
- **Alternatives & Trade-offs:**
  - *Delayed BullMQ / Agenda job scheduled +30s / +2m whenever `PENDING` or `UNKNOWN` occurs:* Provides event-driven targeted polling per transaction instead of fixed-interval cron scans.

---

## Category E — Refunds, Late Payments & Automated Reversals

### 23. Last-Second Late Payment After 15-Min Expiry / Rejection
- **Problem:** Customer opens PhonePe checkout at minute 14:55. At minute 15:00, order/cart TTL expires (`ORDER_STATUS.CANCELLED`) and reserved medicine stock is released. At minute 15:02, customer enters UPI PIN and PhonePe sends a `COMPLETED` webhook. Accepting the order with released stock would oversell inventory; ignoring the webhook would steal customer money.
- **Solution Implemented (`payments.service.js` -> `handleWebhook` `DEAD_ORDER_STATUSES` + `executeLateRefund`):**
  - Detects `CANCELLED`, `STORE_REJECTED`, and `DELIVERY_FAILED` on captured payments and immediately triggers `executeLateRefund()` without waiting for human support.
- **Alternatives & Trade-offs:**
  - *Manual Customer Support Refund Queue:* Holding funds and waiting for support slows refunds by days and damages trust in healthcare emergencies. Automated instant reversal is strictly superior.

### 24. Late Refund Reliability (PhonePe Refund Succeeds, Local DB Fails Afterwards)
- **Problem:** In the earlier code, `phonePeClient.refundOrder()` was called **first**, and `REFUND_PENDING` was saved to MongoDB **afterwards**. If PhonePe accepted the refund and then MongoDB save failed, PhonePe returned money while local DB still showed `COMPLETED` and `CANCELLED`, and webhook retries did nothing.
- **Solution Implemented (`payments.service.js` -> `executeLateRefund` & Step 4 recovery):**
  - **Pre-Record Refund Intent:** Atomically claims `REFUND_PENDING` + deterministic `merchantRefundId = REF-${merchantTransactionId}` + audit trail in MongoDB **before** calling `phonePeClient.refundOrder()`.
  - If `refundOrder()` fails: definite `4xx` rejection marks `REFUND_FAILED`; ambiguous timeout/5xx leaves `REFUND_PENDING` so `reconcilePendingTransactions()` verifies via `getRefundStatus()`.
  - If `orderService.markOrderRefunded()` fails after PhonePe accepted the refund: Step 4 (`if (transaction.status === REFUND_PENDING && order.paymentStatus !== REFUNDED)`) and `reconcilePendingTransactions()` automatically finish syncing `Order` without calling PhonePe refund twice.
- **Alternatives & Trade-offs:**
  - *Apply the exact same pre-record + CAS pattern to manual/subscriber `processRefund()` too:* Currently `executeLateRefund()` uses pre-record CAS; bringing `processRefund()` onto the same pre-record + Outbox helper removes the last divergence between automated late refunds and cancellation refunds. *(Noted as recommended follow-up hardening for `processRefund()`.)*

### 25. Anti-Over-Refund Guard, Duplicate Refund Block & Automated Event Subscribers
- **Problem:** Refunding COD orders, unpaid orders, refunding twice, or issuing partial/manual refunds exceeding the captured transaction amount causes direct financial loss.
- **Solution Implemented (`payments.service.js` -> `processRefund` + `src/shared/events/subscribers/index.js`):**
  - 5 sequential guards in `processRefund()`: requires `ONLINE` method, `paymentStatus === PAID`, existing `COMPLETED` transaction, rejects already `REFUNDED` / `REFUND_PENDING` (`409 Conflict`), and enforces `100 <= refundAmount <= transaction.amountPaise`.
  - Event subscribers automatically invoke `processRefund()` on `ORDER.CANCELLED`, `ORDER.STORE_REJECTED`, and `DELIVERY.FAILED` for prepaid online orders.
- **Alternatives & Trade-offs:**
  - *Cumulative multi-partial-refund ledger (`totalRefundedPaise` tracked across refund array):* Required if supporting multiple partial refunds on one order (e.g., 1 of 3 medicines missing). Currently MDP handles single full/capped refund per transaction.

---

## Category F — Doorstep COD Dynamic UPI QR

### 26. Doorstep COD QR Tampering, Unauthorized Driver Generation & Handover OTP Bypass
- **Problem:** On Cash-on-Delivery orders, customers often prefer paying via UPI at the doorstep. If drivers show personal static QRs, funds bypass MDP's settlement ledger or amounts can be mistyped. Conversely, webhook confirmation of doorstep QR payment must NOT mark the order `DELIVERED` without physical Delivery OTP verification.
- **Solution Implemented (`payments.service.js` -> `generateDriverDoorstepQr` & `handleWebhook` CASE A2):**
  - `generateDriverDoorstepQr` validates 4 guards: assigned driver match (`403`), `order.status === OUT_FOR_DELIVERY` (`400`), `paymentMethod === COD` (`400`), and `paymentStatus !== PAID` (`409`).
  - Generates deterministic `TXN-${order.orderCode}-QR` locked to exact integer `totalPayablePaise` (`am=${amountRupees}&tr=${merchantTransactionId}`) and upserts transaction with `method: COD_DYNAMIC_QR`.
  - When PhonePe webhook verifies QR capture, `handleWebhook` atomically sets `paymentStatus: PAID` + `codCollectionMode: DYNAMIC_QR` via `Order.findOneAndUpdate({ _id, status: OUT_FOR_DELIVERY, paymentStatus: { $ne: PAID } })`, intentionally keeping `order.status === OUT_FOR_DELIVERY` until the customer gives the 4-digit Delivery OTP.
- **Alternatives & Trade-offs:**
  - *PhonePe Dynamic QR API / Payment Link (`CreateQr` server-generated UPI intent) instead of locally formatted `upi://pay` string:* Required in production so PhonePe actually tracks and triggers S2S webhooks for `tr=TXN-...-QR` against MDP's PhonePe merchant VPA rather than a placeholder VPA (`phonepe@mdpbank`). Swap `upiQrString` generation cleanly inside `generateDriverDoorstepQr()` during Phase 2 UAT integration.

---

## Recommended Next Hardening Backlog (Minor Gaps Still Worth Polishing)

While the core checkout + webhook engine covers all 26 edge cases above, audit found 3 secondary improvements outside `handleWebhook`:
1. **Unify `processRefund()` with `executeLateRefund()`:** Apply the same pre-recorded `REFUND_PENDING` + Outbox + `acquireRedisLock` guard to `processRefund()` so admin/subscriber refunds have identical crash-safety.
2. **Replace placeholder Doorstep QR URI (`phonepe@mdpbank`) with live PhonePe Dynamic QR / PayLink API** before going to production.
3. **Schedule `paymentService.reconcilePendingTransactions()`** in server boot / cron runner (e.g., every 2 minutes) so `PENDING`, `UNKNOWN`, `REFUND_PENDING`, and un-dispatched `OutboxEvent` records heal automatically without manual calls.

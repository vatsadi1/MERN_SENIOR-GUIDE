# 16 — Complete Complex Terminology Dictionary

> Comprehensive glossary of payment, distributed systems, MongoDB, Redis, JavaScript, and security terms discovered in `backend/src/modules/payments/`.

| Term | Simple Meaning | Technical Meaning | Real-Life Example | Where Used in My Code |
| :--- | :--- | :--- | :--- | :--- |
| **Payment Gateway (PG)** | Online payment counter software | Software pipes connecting merchant app to banks/networks | Card swipe machine / checkout page | `phonepe.client.js` |
| **Payment Aggregator (PA)** | Licensed middleman holding/settling funds | RBI-regulated entity collecting payments & settling T+1 | PhonePe Business collecting UPI for stores | `PhonePeClient` (`@phonepe-pg/pg-sdk-node`) |
| **Merchant** | Seller receiving money | Registered business entity identified by `clientId` | MDP Platform / Pharmacy | `config.phonepe.clientId` (`env.js`) |
| **PSP** | App user uses to pay via UPI | Payment Service Provider handling VPAs & UPI app switch | PhonePe App, GPay, BHIM | `instrument.vpa` (`payments.model.js`) |
| **Issuer Bank** | Customer's bank | Bank holding customer's funds that debits on PIN/OTP | Customer's SBI/HDFC account | `instrument.bankTransactionId` |
| **Acquirer Bank** | Merchant/PA's receiving bank | Bank settling captured funds into merchant/escrow account | PhonePe's partner bank | `instrument.utr` |
| **UPI** | Instant bank-to-bank transfer | NPCI's real-time mobile payment rail using VPAs/QRs | Paying via `@ybl` or QR code | `PAYMENT_METHOD.UPI_INTENT` |
| **VPA** | UPI username address | Virtual Payment Address masking bank account numbers | `rahul@ybl` | `UPI_VPA_REGEX` (`payments.constants.js#L223`) |
| **UTR** | Bank's receipt number | 12-digit Unique Transaction Reference proving settlement | Reference printed on UPI receipt | `instrument.utr`, `Order.statusHistory` |
| **Paise** | 1/100th of a Rupee | Integer minor currency unit avoiding float rounding errors | ₹482.50 = `48250` paise | `amountPaise` + `wholeNumber` (`payments.model.js#L32`) |
| **Zero-Rounding Standard** | Never use decimals for money | Enforcing `Number.isSafeInteger` across DB & APIs | Avoiding `0.1 + 0.2 = 0.30000000000000004` | `wholeNumber` validator (`payments.model.js#L32-L35`) |
| **Initiation** | Starting a payment session | Creating `PaymentTransaction` (`INITIATED`) & gateway order | Generating a bill before paying | `initiatePayment` (`payments.service.js#L586`) |
| **Capture** | Money successfully taken | Confirmation that funds moved from customer to gateway | Receipt marked "Paid" | `settleCapturedPayment` (`payments.service.js#L1217`) |
| **Settlement** | Moving captured money to ledger | Updating local DB (`COMPLETED`, `ORDER_PLACED`, `PAID`) + T+1 bank payout | Pharmacy register marked paid | `settleCapturedPayment` |
| **Reconciliation** | Checking who actually paid | Comparing local `INITIATED`/`PENDING`/`UNKNOWN` records with PhonePe `getOrderStatus` | Matching shop register against bank statement | `reconcilePendingTransactions` (`payments.worker.js`) |
| **Refund / Reversal** | Returning money to customer | Reversing a captured charge back to original payment source | Returning cash for out-of-stock medicine | `processRefund`, `refundOrder` |
| **Idempotency** | Repeating same action gives same result | Applying an operation N times with identical side-effects as 1 time | Pressing elevator button 5 times | `resolveIdempotentInitiation` (`payments.service.js#L460`) |
| **Idempotency-Key** | Unique ticket for one attempt | Client-generated UUID (`8–128` chars) identifying one logical retry group | Token number for one order attempt | `normalizeIdempotencyKey`, `idempotencyKeySchema` |
| **Request Hash / Fingerprint** | Tamper check on retries | SHA-256 of `{ customerId, orderId, redirectUrl }` ensuring key isn't reused for another order | Matching receipt barcode to order | `buildInitiationRequestHash` (`payments.service.js#L337`) |
| **Race Condition** | Two requests colliding on same data | Timing-dependent bug when concurrent async ops interleave unsafely | Two cashiers selling the last box | Guarded by `acquireRedisLock` + CAS |
| **Distributed Lock / Mutex** | "One at a time" token across servers | Redis `SET key token NX PX ttl` preventing parallel execution | Bathroom key — only 1 holder at a time | `acquireRedisLock` (`redisLock.js#L52`) |
| **TTL** | Auto-expiry timer | Time-To-Live (`PX` ms / `EX` sec) so crashed locks/caches expire | Parking ticket valid for 30s | `INITIATE_LOCK_TTL_MS = 30000` |
| **Watchdog / Heartbeat** | Auto-extending lock while busy | Periodic Lua `PEXPIRE` keeping lock alive during slow gateway calls | Renewing library book while reading | `RENEW_LOCK_LUA` (`redisLock.js#L33`, `#L155`) |
| **CAS (Compare-And-Set)** | Update only if unchanged | Atomic read-check-write (`findOneAndUpdate` with expected `status` or Lua `GET==token`) | Signing contract only if price didn't change | `buildStatusTransitionFilter`, `RELEASE_LOCK_LUA` |
| **ACID Transaction** | All-or-nothing DB bundle | MongoDB replica-set session ensuring `Order`, `Txn`, & `Outbox` commit or abort together | Bank transfer: debit & credit together | `startPaymentDbTransaction` (`payments.service.js#L62`) |
| **Webhook (S2S)** | PhonePe calling our server | Asynchronous Server-to-Server HTTP POST notifying payment outcome | Courier calling your phone on delivery | `POST /api/v1/payments/webhook` |
| **Raw Wire Body** | Unparsed HTTP JSON bytes | Exact UTF-8 string before `JSON.parse()` so signature hashes match byte-for-byte | Sealed envelope before opening | `req.rawBody` (`app.js#L83-L86`) |
| **Signature Verification** | Proving webhook is genuine | Checking `Authorization` signature + raw body using webhook credentials | Checking bank stamp on cheque | `validateCallback` (`phonepe.client.js#L593`) |
| **Out-of-Order Event** | Old message arriving late | Earlier `PENDING` webhook arriving after `COMPLETED` already settled | Yesterday's SMS arriving after today's | Blocked by `PAYMENT_STATUS_TRANSITIONS` FSM |
| **Open Redirect (CWE-601)** | Phishing redirect attack | Attacker passing malicious `redirectUrl` after checkout | Fake exit sign pointing to trap | Blocked by `isAllowedRedirectUrl` (`payments.validation.js#L65`) |
| **PCI-DSS** | Card data security standard | Storing only masked card metadata (`cardLast4`, `cardNetwork`), never CVV/PAN | Writing `**** 4242` instead of full card | `paymentInstrumentSchema` (`payments.model.js#L76`) |
| **FSM (Finite State Machine)** | Strict allowed-status rules | Directed graph of valid `from -> to` status jumps (`PAYMENT_STATUS_TRANSITIONS`) | Traffic light sequence | `payments.constants.js#L31-L89` |
| **Partial Unique Index** | Conditional uniqueness in DB | Unique constraint applied only to docs matching `partialFilterExpression` | Only 1 active ticket per order allowed | `{ order: 1 }` index (`payments.model.js#L379`) |
| **Dual-Write Problem** | DB succeeds, event fails | Process crash between MongoDB commit and `eventBus.emit()` losing event | Paid at counter, forgot to tell kitchen | Solved by `OutboxEvent` |
| **Transactional Outbox** | Save event inside DB txn | Writing `OutboxEvent` in same MongoDB transaction before async dispatch | Putting kitchen slip in cash register | `recordOutboxEvent` (`outbox.service.js#L24`) |
| **Exponential Backoff** | Wait longer after each failure | Doubling retry delay (`30s`, `60s`, `120s`...) to avoid hammering down services | Calling busy number after 1m, 2m, 4m | `computeNextRetryAt` (`outbox.service.js#L15`), `reconcilePendingTransactions` |
| **Dead-Letter (DLQ / FAILED)** | Quarantine after max retries | Marking exhausted events/txns for operator inspection instead of infinite loops | Undeliverable mail return bin | `OUTBOX_STATUS.FAILED`, `reconciliationExhaustedAt` |
| **At-Least-Once Delivery** | Event guaranteed to run >=1 time | Retrying until dispatched; consumers must handle duplicates idempotently | Postman ringing until answered | `dispatchPendingOutboxEvents` |
| **Ambiguous Error** | Outcome unknown (might have paid) | Network timeout / 5xx where gateway state is uncertain → `UNKNOWN` | Call drops mid-sentence | `isAmbiguousGatewayError` (`phonepe.client.js#L98`) |
| **Orphan Transaction** | Payment done, Order not updated | `PaymentTransaction` is `COMPLETED` but `orderSyncedAt` is `null` | Money taken, order slip missing | Worker Sweep 3 (`reconcilePendingTransactions`) |
| **Late Capture** | Paid after order expired/cancelled | Payment succeeds after order turned `CANCELLED`/`EXPIRED` → auto-refund | Paying after restaurant closed | `executeLateRefund` (`payments.service.js#L2313`) |
| **Duplicate Capture** | Two attempts paid for 1 order | Second capture on already-`PAID` order → auto-refund excess txn | Swiping card twice for 1 bill | `executeDuplicateCaptureRefund` (`payments.service.js#L2320`) |
| **Facade / Adapter Pattern** | Clean wrapper over 3rd-party SDK | Isolating `@phonepe-pg/pg-sdk-node` behind `PhonePeClient` | Universal power adapter | `PhonePeClient` (`phonepe.client.js`) |
| **CSPRNG** | Cryptographically random bytes | `crypto.randomBytes()` / `crypto.randomUUID()` preventing guessable IDs | Unpredictable lottery draw | `merchantTransactionId` nonce, Redis lock token |
| **Optional Chaining (`?.`)** | Safe property access | Returns `undefined` instead of throwing if left side is null/undefined | Checking if wallet exists before opening | Throughout `payments.service.js`, `phonepe.client.js` |

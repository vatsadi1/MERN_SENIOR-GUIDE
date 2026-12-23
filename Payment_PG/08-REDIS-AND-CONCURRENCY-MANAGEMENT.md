# 08 — Redis and Concurrency Management

> **Primary Files:** [redisLock.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js), [payments.service.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js), [config/redis.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/config/redis.js)

---

## 1. Fundamentals: Why Redis Instead of Only MongoDB?

- **What Redis Is:** An in-memory key-value store running single-threaded atomic commands in sub-millisecond latency.
- **Why Payments Need Locks:** Imagine a user double-tapping **Pay** (`POST /initiate` arrives twice within 15ms) OR PhonePe's **webhook** and the customer app's **`GET /status`** poll hitting your server at the exact same millisecond. Without a lock, both Node.js async handlers could call PhonePe or try to update the same order concurrently.

---

## 2. How MDP's Distributed Lock Works ([redisLock.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js))

### A. Atomic Acquisition (`SET key token PX ttl NX`)
- **Location:** [redisLock.js#L123-L126](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L123-L126)
- Generates a cryptographic random owner token (`crypto.randomUUID()`).
- Calls `client.set(key, token, { NX: true, PX: ttlMs })`:
  - `NX` = set **only if key does not exist** (only 1 caller wins).
  - `PX` = auto-expire after `ttlMs` (`30000ms` default) so a crashed Node process never leaves a permanent deadlock.

### B. Background Watchdog Renewal (`RENEW_LOCK_LUA`)
- **Location:** [redisLock.js#L33-L39](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L33-L39), [#L155-L180](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L155-L180)
- Every `renewIntervalMs` (`10000ms` in `PAYMENT_CONFIG`), an `.unref()`ed timer executes Lua:
  `if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("PEXPIRE", KEYS[1], ARGV[2]) else return 0 end`
- Only extends TTL if this process **still owns** the exact UUID token.

### C. Safe Atomic Release (`RELEASE_LOCK_LUA` + `safeReleaseLock`)
- **Location:** [redisLock.js#L21-L27](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L21-L27), [#L182-L234](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L182-L234)
- **Foreign-Lock Protection:** Never runs blind `DEL key`! If Request A paused beyond TTL and Request B acquired the lock, Request A's `RELEASE_LOCK_LUA` checks `GET == token` first and refuses to delete Request B's lock.
- `safeReleaseLock(lock)` wraps `lock.release()` in a `try/catch` inside `finally` blocks so lock cleanup never masks a real response or error.

### D. Re-Entrant Nested Lock Verification
- **Location:** [redisLock.js#L85-L121](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L85-L121)
- When `handleWebhook` already holds `lock:payment:txn:<id>` and calls `settleCapturedPayment` (or `getPaymentStatus` nests), passing `ownerToken` verifies ownership atomically via `RENEW_LOCK_LUA` without deadlocking or releasing the outer caller's lock.

---

## 3. Lock Keys Used in MDP Payments

| Lock Key | TTL / Heartbeat | Where Acquired | Purpose |
| :--- | :---: | :--- | :--- |
| `lock:payment:initiate:<orderId>` | `30s` / `10s` | `initiatePayment` | Prevents parallel `createPayOrder` calls for the same order |
| `lock:payment:txn:<merchantTxnId>` | `30s` / `10s` | `handleWebhook`, `getPaymentStatus` | Serializes webhook vs status polling on one transaction |
| `lock:payments:reconcile:leader` | `60s` / `10s` | `reconcilePendingTransactions` | Ensures only one server instance runs the 60s background sweep |

---

## 4. Redis Failure Scenario (Graceful Degradation)

```mermaid
flowchart TD
  A["acquireRedisLock(key)"] --> B{"client.isReady?"}
  B -->|"No / Redis Down"| C["Return acquired: true, bypassed: true"]
  C --> D["Layer 2 Safety Net:<br/>MongoDB Partial Unique Index + Atomic CAS"]
  B -->|"Yes"| E["SET NX PX + Lua Watchdog"]
```

- When Redis is unavailable (`!client.isReady` or `client.set` throws), `acquireRedisLock` returns `{ acquired: true, bypassed: true }` ([redisLock.js#L74-L81](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L74-L81), [#L127-L140](file:///C:/MDP%20Backend/mdp-mvp/backend/src/utils/redisLock.js#L127-L140)) instead of failing payments completely.
- **Layer 2 Protection:** MongoDB's partial unique index `{ order: 1 }` (`ACTIVE_ORDER_PAYMENT_STATUSES`) and CAS `findOneAndUpdate` filters still prevent duplicate active transactions and illegal double-settlements.

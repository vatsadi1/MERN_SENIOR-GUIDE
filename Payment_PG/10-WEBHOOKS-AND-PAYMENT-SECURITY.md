# 10 — Webhooks and Payment Security

> **Primary Files:** [app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86), [payments.service.js#L948-L1215](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L948-L1215), [phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)

---

## 1. Why Webhooks Are Mandatory
Frontend redirects (`redirectUrl`) happen on the user's device and can be closed, lost on bad mobile networks, or spoofed by attackers. PhonePe's **Server-to-Server (S2S) Webhook** delivers payment truth directly from PhonePe's backend to `POST /api/v1/payments/webhook`.

---

## 2. Cryptographic Signature Verification (`validateCallback`)

1. **Raw Wire Body Capture ([app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86)):**
   Express `verify` callback captures `req.rawBody = buf.toString('utf8')` before `JSON.parse()` runs, ensuring exact byte-for-byte hash parity.
2. **Dedicated Webhook Credentials ([env.js#L81-L82](file:///C:/MDP%20Backend/mdp-mvp/backend/src/config/env.js#L81-L82)):**
   `handleWebhook` passes `PHONEPE_WEBHOOK_USERNAME` and `PHONEPE_WEBHOOK_PASSWORD` (strictly distinct from `PHONEPE_CLIENT_ID`/`CLIENT_SECRET`) to `phonePeClient.validateCallback(...)`.
3. **Fail-Closed Checks ([phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)):**
   - Missing `Authorization` header → `401 Unauthorized`.
   - Missing server webhook credentials → `503 Service Unavailable` (also blocked at production boot by `env.js#L114-L128`).
   - Invalid signature → `401 Unauthorized`.

---

## 3. Webhook Threat Defenses in `handleWebhook`

| Threat | How MDP Defends Against It | Code Reference |
| :--- | :--- | :--- |
| **Forged Webhook Attack** | SDK `validateCallback` rejects unauthorized callers before touching DB | `phonepe.client.js#L593-L620` |
| **Duplicate Webhook Delivery** | Returns idempotently when `transaction.status === 'COMPLETED'` (still repairs missing `orderSyncedAt`) | `payments.service.js#L1015-L1035` |
| **Concurrent Webhook Race** | Per-transaction Redis mutex `lock:payment:txn:<merchantTxnId>` + CAS `findOneAndUpdate` | `payments.service.js#L990-L999` |
| **Amount Tampering** | Strict integer equality `amountPaise === transaction.amountPaise` inside `settleCapturedPayment` | `payments.service.js#L1217-L1260` |
| **Out-of-Order Events** | `PAYMENT_STATUS_TRANSITIONS` FSM forbids `COMPLETED` → `PENDING`/`FAILED` downgrades | `payments.constants.js#L51-L53`, `payments.model.js#L417` |
| **Open Redirect Phishing** | `isAllowedRedirectUrl` allows only `localhost`, `127.0.0.1`, `medplatform.in`, `*.medplatform.in` | `payments.validation.js#L65-L85` |
| **PCI-DSS Exposure** | Only masked `vpa`, `utr`, `cardNetwork`, `cardLast4` stored | `payments.model.js#L76-L115` |

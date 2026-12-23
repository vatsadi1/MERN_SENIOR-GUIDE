# 02 — PhonePe Business Architecture (MDP Implementation vs Legacy Docs)

> **Exact SDK Verified in `backend/package.json`:** `@phonepe-pg/pg-sdk-node` (`^2.0.6`)  
> **Primary Code File:** [phonepe.client.js](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js)

---

## 1. Critical Distinction: PhonePe v2 SDK vs Outdated v1 Docs

Many online blogs and older PhonePe tutorials describe **PhonePe PG v1**. MDP uses **PhonePe PG v2 (`@phonepe-pg/pg-sdk-node` `^2.0.6`)** — mixing them up causes authentication and signature bugs.

| Feature | Legacy PhonePe v1 *(Outdated)* | MDP's Actual PhonePe v2 SDK Integration |
| :--- | :--- | :--- |
| **Auth Credentials** | `merchantId`, `saltKey`, `saltIndex` | `PHONEPE_CLIENT_ID`, `PHONEPE_CLIENT_SECRET`, `PHONEPE_CLIENT_VERSION` ([env.js#L75-L77](file:///C:/MDP%20Backend/mdp-mvp/backend/src/config/env.js#L75-L77)) |
| **API Auth Mechanism** | Manual `SHA256(base64Payload + endpoint + saltKey) + "###" + saltIndex` in `X-VERIFY` header | OAuth 2.0 `client_credentials` token fetched & cached automatically inside `StandardCheckoutClient` / `CustomCheckoutClient` |
| **SDK Clients** | Raw `axios`/`fetch` HTTP calls | `StandardCheckoutClient.getInstance(...)` and `CustomCheckoutClient.getInstance(...)` ([phonepe.client.js#L175-L210](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L175-L210)) |
| **Webhook Payload Shape** | `{ response: "<base64>" }` with `data: { merchantTransactionId, ... }` | `envelope.payload` with `merchantOrderId` and `paymentDetails[]` (`parseWebhookPayload` defensively supports **both** v2 and v1 envelopes at [payments.service.js#L208-L315](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/payments.service.js#L208-L315)) |
| **Webhook Signature Verification** | Manual `SHA256` + `X-VERIFY` comparison | `client.validateCallback(username, password, authorizationHeader, responseBody)` using `PHONEPE_WEBHOOK_USERNAME` and `PHONEPE_WEBHOOK_PASSWORD` ([phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)) |

---

## 2. Environment Credentials & Production Fail-Fast Guards

Defined in [backend/src/config/env.js#L74-L128](file:///C:/MDP%20Backend/mdp-mvp/backend/src/config/env.js#L74-L128):

- `PHONEPE_CLIENT_ID` / `PHONEPE_CLIENT_SECRET` / `PHONEPE_CLIENT_VERSION`: OAuth client credentials for PhonePe PG v2.
- `PHONEPE_ENV`: `'SANDBOX'` (`Env.SANDBOX`) or `'PRODUCTION'` (`Env.PRODUCTION`).
- `PHONEPE_WEBHOOK_USERNAME` / `PHONEPE_WEBHOOK_PASSWORD`: Dedicated Basic/SHA256 callback credentials configured in the PhonePe Merchant Dashboard (separate from `clientId`/`clientSecret`).
- `PHONEPE_REDIRECT_URL`: Default browser return URL (`http://localhost:5173/payment-status` in dev; overridden per request if whitelisted by `isAllowedRedirectUrl`).
- **Fail-Fast Boot Guard:** If `NODE_ENV === 'production'` or `PHONEPE_ENV === 'PRODUCTION'`, `env.js` refuses to boot when PhonePe credentials or webhook credentials are missing or contain `'placeholder'`.
- **Local Dev Simulation Mode:** When `isPlaceholder` is true in non-production (`phonepe.client.js#L160-L168`), `PhonePeClient` logs a warning and returns deterministic simulated responses (`isSimulated: true`) so local development works without live PhonePe keys.

---

## 3. PhonePe SDK Endpoints & Methods Used in MDP

All PhonePe calls go through `withGatewayTimeout(..., 10000, ...)` ([phonepe.client.js#L120-L135](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L120-L135)):

### A. Online Checkout Initiation (`createPayOrder`)
- **Location:** [phonepe.client.js#L223-L300](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L223-L300)
- **SDK Call:** `StandardCheckoutClient.pay(StandardCheckoutPayRequest)`
- **Inputs:** `merchantOrderId` (`TXN-...`), `amount` (integer paise >= 100), `redirectUrl`, `message`, optional `PrefillUserLoginDetails` (`phoneNumber`).
- **Output:** `{ redirectUrl, state, raw }` (`redirectUrl` is returned to Flutter/Web as `paymentUrl`).
- *Note:* `createSdkOrder` (for PhonePe Native Flutter SDK `orderToken`) exists in `@phonepe-pg/pg-sdk-node` (`StandardCheckoutClient.createSdkOrder`) but is **NOT IMPLEMENTED IN CURRENT CODEBASE** — MDP currently uses Standard Checkout web `paymentUrl`.

### B. Driver Doorstep COD UPI QR (`createUpiQrOrder`)
- **Location:** [phonepe.client.js#L307-L380](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L307-L380)
- **SDK Call:** `CustomCheckoutClient.pay(CustomCheckoutPayRequest.UpiQrRequestBuilder())`
- **Inputs:** `merchantOrderId`, `amount`, `expireAfter` (default `600` seconds).
- **Output:** `{ qrData, intentUrl, state, raw }`.

### C. Order Status Verification (`getOrderStatus`)
- **Location:** [phonepe.client.js#L388-L498](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L388-L498)
- **SDK Call:** `StandardCheckoutClient.getOrderStatus(merchantOrderId)`
- **Normalization:**
  - Inspects `response.paymentDetails[]` via `inspectPhonePePaymentDetails(..., { source: 'GET_ORDER_STATUS' })`.
  - Maps `WEBHOOK_COMPLETED_STATES` → `'COMPLETED'`, `WEBHOOK_FAILED_STATES` / `CANCELLED` / `TIMED_OUT` / `404 ResourceNotFound` (`ORDER_NOT_FOUND`) → `'FAILED'`, `WEBHOOK_PENDING_STATES` / `'INITIATED'` → `'PENDING'`, otherwise `'UNKNOWN'`.
  - Preserves exact `amount` so `settleCapturedPayment` can verify strict amount parity.

### D. Refund & Refund Status (`refundOrder`, `getRefundStatus`)
- **Location:** [phonepe.client.js#L505-L586](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L505-L586)
- **SDK Call:** `client.refund(RefundRequest.builder().merchantRefundId(...).originalMerchantOrderId(...).amount(...).build())` and `client.getRefundStatus(merchantRefundId)`.
- **Important SDK Constraint:** Verified in `RefundRequest.d.ts`: PhonePe `RefundRequest` targets `originalMerchantOrderId` only — it cannot refund a specific sub-attempt `PaymentDetail.transactionId` if multiple `COMPLETED` entries appear inside one `merchantOrderId`. That is why `inspectPhonePePaymentDetails()` emits a critical `logger.error` alert (`MULTIPLE_COMPLETED_ATTEMPTS_IN_SINGLE_ORDER`) whenever `completedDetails.length > 1`.

### E. Webhook Signature Verification (`validateCallback`)
- **Location:** [phonepe.client.js#L593-L620](file:///C:/MDP%20Backend/mdp-mvp/backend/src/modules/payments/phonepe.client.js#L593-L620)
- **SDK Call:** `client.validateCallback(username, password, authorizationHeader, responseBody)`
- **Why `req.rawBody` matters:** Signature verification hashes the exact raw wire JSON string sent by PhonePe. Express `json()` middleware in [app.js#L83-L86](file:///C:/MDP%20Backend/mdp-mvp/backend/src/app.js#L83-L86) saves `req.rawBody = buf.toString('utf8')` before JSON parsing so key ordering/whitespace never breaks verification.

---

## 4. PhonePe Checkout & Verification Sequence

```mermaid
sequenceDiagram
  autonumber
  participant Backend as MDP Backend (phonepe.client.js)
  participant SDK as @phonepe-pg/pg-sdk-node
  participant PhonePe as PhonePe PG v2 API

  Backend->>SDK: StandardCheckoutClient.pay(request)
  SDK->>PhonePe: POST OAuth Token (cached) + POST /checkout/v2/pay
  PhonePe-->>SDK: { redirectUrl, state: "PENDING" }
  SDK-->>Backend: { redirectUrl }

  Note over PhonePe,Backend: Later: S2S Callback OR Active Poll
  PhonePe->>Backend: POST /api/v1/payments/webhook (Authorization + rawBody)
  Backend->>SDK: validateCallback(user, pass, authHeader, rawBody)
  SDK-->>Backend: Verified CallbackResponse (payload.state, paymentDetails[])

  Backend->>SDK: getOrderStatus(merchantOrderId) [on poll/worker]
  SDK->>PhonePe: GET /checkout/v2/order/{id}/status
  PhonePe-->>SDK: OrderStatusResponse (state, amount, paymentDetails[])
```

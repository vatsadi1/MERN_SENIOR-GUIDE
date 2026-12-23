# 01 — Payment Fundamentals (From Zero to Backend Engineer)

> **Goal:** Before diving into `payments.service.js`, you need a rock-solid mental model of how money actually moves online in India, who the players are, and why backend payment code looks so different from ordinary CRUD APIs.

---

## 1. Real-Life Analogy First (Level 1 — Absolute Beginner)

Imagine buying medicines at a local pharmacy counter:

1. **You (Customer)** want to pay ₹482.50 (`48250` paise in MDP).
2. **The Pharmacy (Merchant)** doesn't want to build direct software connections to 50+ Indian banks (SBI, HDFC, ICICI, etc.).
3. So the pharmacy puts a **PhonePe Business QR / Payment Terminal** on its counter.
4. You scan it with your **UPI App (PSP)**, enter your PIN, and your **Bank (Issuer)** deducts ₹482.50 and sends it through **NPCI (UPI Network)** to the pharmacy's bank (**Acquirer**).
5. Even if your phone loses internet 1 second after you enter your PIN, the bank transfer still happens in the background — so the pharmacy's billing computer must check **directly with PhonePe's server** before handing over the medicines.

That exact counter workflow is what MDP's backend automates over the internet.

---

## 2. The Key Actors in Every Online Payment

| Actor | Plain-English Role | Example in India | How It Appears in MDP |
| :--- | :--- | :--- | :--- |
| **Customer** | The buyer paying for medicines | App user | `Customer` model (`order.customer`, `authenticateCustomer`) |
| **Merchant** | The business selling goods | MDP Platform / Pharmacy | Configured via `PHONEPE_CLIENT_ID` (`env.js`) |
| **Payment Gateway (PG) / Aggregator (PA)** | Technical bridge + regulated funds collector between Merchant and Banks | **PhonePe Business** | Wrapped by `PhonePeClient` (`phonepe.client.js`) |
| **PSP (Payment Service Provider)** | Customer-facing app/handle (`@ybl`, `@okicici`) | PhonePe App, GPay, BHIM | Captured in `instrument.vpa` (`payments.model.js`) |
| **Issuer Bank** | Customer's bank where money is debited | Customer's HDFC/SBI account | Referenced via `instrument.bankTransactionId` |
| **Acquirer Bank / Sponsor Bank** | Merchant/Aggregator's bank receiving money | PhonePe's partner bank | Tracked via `instrument.utr` (12-digit bank reference) |
| **Payment Network / Switch** | National rails connecting banks | **NPCI (UPI)**, Visa, Mastercard | `instrument.type` / `cardNetwork` (`UPI`, `CARD`, `NET_BANKING`) |

### Payment Gateway vs Payment Processor vs Payment Aggregator
- **Payment Gateway:** The *software pipes* (APIs, checkout page, encryption) that securely transmit payment instructions.
- **Payment Processor:** The backend routing engine communicating with card networks / NPCI to authorize & clear transactions.
- **Payment Aggregator (PA):** An RBI-licensed entity (like PhonePe Business) that collects customer funds into an escrow/nodal account and settles them to the merchant later (`T+1` / `T+2`), so the merchant doesn't need individual bank agreements.

---

## 3. UPI Fundamentals (How India's Real-Time Rail Works)

1. **VPA (Virtual Payment Address):** An alias like `rahul@ybl` so you never expose your bank account/IFSC (`UPI_VPA_REGEX` in `payments.constants.js#L223`).
2. **Dynamic QR vs Static QR:**
   - *Static QR:* Fixed sticker on a shop wall; customer types the amount.
   - *Dynamic QR:* Generated for **one exact order & exact amount** (e.g., `createUpiQrOrder` in `phonepe.client.js#L307` for Doorstep COD collection) so the customer cannot edit the amount and the server can match the payment 1-to-1 with `merchantTransactionId`.
3. **UTR (Unique Transaction Reference):** A bank-generated reference proving real money moved across banks. MDP saves this in `PaymentTransaction.instrument.utr` and includes it in `Order.statusHistory` (`payments.service.js#L1394`).

---

## 4. The Payment Lifecycle (Step by Step)

```mermaid
flowchart LR
  A["1. Initiation<br/>(Create Intent)"] --> B["2. Authorization<br/>(PIN / OTP / 3DS)"]
  B --> C["3. Capture / Confirmation<br/>(Gateway marks COMPLETED)"]
  C --> D["4. Settlement<br/>(Bank payout T+1)"]
  C -.->|"Cancel / Reject / Duplicate"| E["5. Refund / Reversal<br/>(Money back to source)"]
```

1. **Initiation:** Backend creates a local `PaymentTransaction` (`INITIATED`) and asks PhonePe for a checkout session (`paymentUrl`), locking the order amount in **whole integer paise** (`amountPaise`).
2. **Authorization:** Customer enters UPI PIN / OTP / Card CVV on PhonePe's hosted page or UPI app (MDP never sees PINs/cards — PCI-DSS boundary).
3. **Capture / Confirmation:** PhonePe confirms funds were debited (`COMPLETED`) via:
   - Asynchronous **S2S Webhook** (`POST /api/v1/payments/webhook`), or
   - Active **Status Poll** (`GET /api/v1/payments/status/:orderId` / `payments.worker.js`).
4. **Settlement:** Bank-to-merchant payout happens later via PhonePe settlement cycles (external to real-time order placement; MDP transitions `Order` to `ORDER_PLACED` + `PAID` immediately on capture).
5. **Refunds & Failures:**
   - **Failure (`FAILED`):** Customer cancelled, wrong PIN, bank down, or `ORDER_NOT_FOUND` at gateway. Order remains `PAYMENT_PENDING` and customer can retry.
   - **Refund (`REFUND_PENDING` → `REFUNDED`):** Reverses captured money back to customer's original source account (e.g., order cancelled, store SLA expired, delivery failed, late capture, or duplicate capture).

---

## 5. Synchronous vs Asynchronous Communication (Why MERN CRUD Habits Break Here)

### Level 2 — Junior Backend Connection
In normal MERN CRUD (e.g., updating a user's profile), one HTTP request does everything synchronously:
`POST /profile` → `User.updateOne()` → `200 OK`.

In payments, **the user leaves your server** to authenticate on PhonePe / their bank app:
- **Synchronous part:** `POST /api/v1/payments/initiate` immediately returns `paymentUrl` (`201 Created`).
- **Asynchronous part:** 10–120 seconds later, PhonePe sends an independent server-to-server HTTP POST (`POST /api/v1/payments/webhook`) to your backend.

### Level 4 & 5 — Distributed Systems & Production Reality
Because the user browser/app and PhonePe's webhook are **two independent networks**, three things happen in production that break naive code:
1. **Webhook arrives before the app returns** (or app returns before the webhook arrives).
2. **User double-taps "Pay"** or retries on slow 4G mobile data.
3. **Gateway times out** — you don't know if PhonePe created/charged the payment (`UNKNOWN` state).

**How MDP solves this:**
- Never trust the frontend redirect URL (`redirectUrl`) as proof of payment — only trust cryptographic S2S webhooks (`validateCallback`) or server-to-server `getOrderStatus()` calls.
- Store all money in integer paise (`wholeNumber` validator in `payments.model.js#L32-L35`) to eliminate JavaScript `0.1 + 0.2 !== 0.3` float bugs.
- Protect every state mutation with Redis mutexes (`acquireRedisLock`), MongoDB partial unique indexes, and Transactional Outbox events.

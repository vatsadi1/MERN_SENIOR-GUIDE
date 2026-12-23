# Node.js Background Worker --- Zero se Production Concepts Tak

> **Goal:** Is document ko padhne ke baad aap samajh paoge ki Node.js
> worker kya hota hai, worker file kahan banti hai, uska lifecycle kaise
> manage hota hai, aur production me multiple server instances ke beech
> duplicate processing kaise roki jaati hai.

------------------------------------------------------------------------

## 1. Worker hota kya hai?

Node.js backend me do tarah ke kaam samjho:

### A. Request-response kaam (API)

User ya frontend request bhejta hai:

``` http
POST /api/orders
```

Flow:

``` text
Frontend
   |
   | HTTP request
   v
Express Route
   |
   v
Controller
   |
   v
Service
   |
   v
Database
   |
   v
HTTP response
```

API ka kaam request aane par start hota hai. Request complete hone ke
baad response bhej diya jaata hai.

### B. Background kaam (Worker)

Kuch kaam aise hote hain jinhe user ke request bhejne ka wait nahi karna
chahiye:

-   15 minute se unpaid orders ko expire/cancel karna.
-   Pending payments ka status reconcile karna.
-   Outbox events ko process/publish karna.
-   Expired OTP ya temporary records clean karna.
-   Failed notifications ko retry karna.

Worker in kaamon ko background me chalata hai. Iske liye timer, queue,
scheduler ya alag worker process use ho sakta hai.

**Important correction:** Worker ka matlab hamesha `setInterval()` nahi
hota. `setInterval()` ek simple scheduling technique hai. Production
systems me queue-based workers (jaise BullMQ), cron schedulers, ya
dedicated worker processes bhi use hote hain.

------------------------------------------------------------------------

## 2. `setInterval()` worker kaise chalta hai?

Example:

``` js
setInterval(() => {
  console.log('Worker tick');
}, 60_000);
```

`60_000` milliseconds = 60 seconds.

Matlab Node.js roughly har 60 seconds baad callback schedule karega.

Lekin `setInterval()` ka ek important risk hai:

``` js
setInterval(async () => {
  await doHeavyWork();
}, 10_000);
```

Agar `doHeavyWork()` ko 25 seconds lagte hain, to 10 seconds baad next
callback bhi start ho sakta hai. Isse ek hi process ke andar overlapping
execution ho sakti hai.

Isliye worker me overlap guard chahiye, ya phir self-scheduling
`setTimeout()` pattern use karna chahiye.

### Simple mental model

``` text
Timer
  |
  | interval complete
  v
Worker tick
  |
  v
Check: previous tick still running?
  |
  +-- Yes --> Skip this tick
  |
  +-- No ---> Run service function
                 |
                 v
              Finish
                 |
                 v
             Release lock
```

------------------------------------------------------------------------

## 3. Worker file kahan banani chahiye?

Worker ko us module ke paas rakho jiska background kaam woh trigger
karta hai.

Example folder structure:

``` text
src/
├── config/
│   ├── database.js
│   ├── redis.js
│   └── logger.js
│
├── modules/
│   ├── orders/
│   │   ├── orders.model.js
│   │   ├── orders.controller.js
│   │   ├── orders.routes.js
│   │   ├── orders.service.js
│   │   └── orders.worker.js
│   │
│   ├── payments/
│   │   ├── payments.model.js
│   │   ├── payments.controller.js
│   │   ├── payments.routes.js
│   │   ├── payments.service.js
│   │   └── payments.worker.js
│   │
│   └── notifications/
│       ├── notifications.service.js
│       └── notifications.worker.js
│
└── server.js
```

### Worker aur Service ki responsibility

  File                  Responsibility
  --------------------- --------------------------------------------
  `orders.worker.js`    Kab aur kitni baar kaam trigger karna hai
  `orders.service.js`   Business rules aur actual processing
  `orders.model.js`     MongoDB schema/model
  `server.js`           Application startup aur shutdown lifecycle

**Rule:** Worker me business logic ka duplicate version mat likho.
Worker service ka function call kare. Wahi service API, worker, ya kisi
doosre internal flow se reuse ho sakti hai.

------------------------------------------------------------------------

## 4. Worker ke 4 essential parts

Ek basic timer-based worker ko chaar parts me samjho:

1.  **Tick function:** Ek execution me actual kaam trigger karta hai.
2.  **Start function:** Timer start karta hai.
3.  **Stop function:** Timer band karta hai.
4.  **Lifecycle integration:** Server start/shutdown par worker ko
    start/stop karta hai.

Neeche ek example hai. Isse apne project ke actual imports aur service
method ke hisaab se adjust karna hoga.

### Example: `orders.worker.js`

``` js
import mongoose from 'mongoose';
import { logger } from '../../config/logger.js';
import { orderService } from './orders.service.js';

let intervalId = null;
let isProcessing = false;

// PART 1: Tick — ek baar ka worker execution
export async function runOrdersWorkerTick() {
  // Database connected nahi hai to DB work mat chalao.
  if (mongoose.connection.readyState !== 1) {
    logger.warn('Orders worker skipped: MongoDB is not connected');
    return;
  }

  // Isi Node.js process me previous tick abhi chal raha hai.
  if (isProcessing) {
    logger.info('Orders worker skipped: previous tick is still running');
    return;
  }

  isProcessing = true;

  try {
    // Actual business logic service me hai.
    await orderService.processExpiredOrders();
  } catch (err) {
    // Error log karo; worker tick ki failure se process crash nahi hona chahiye.
    logger.error({ err }, 'Orders worker tick failed');
  } finally {
    // Success ho ya failure, local overlap guard release karo.
    isProcessing = false;
  }
}

// PART 2: Start — timer register karo
export function startOrdersWorker(intervalMs = 60_000) {
  // Same process me accidental double-start ko roko.
  if (intervalId) {
    logger.warn('Orders worker is already running');
    return intervalId;
  }

  intervalId = setInterval(() => {
    // runOrdersWorkerTick apni errors catch karta hai.
    void runOrdersWorkerTick();
  }, intervalMs);

  // Timer ko process alive rakhne ki wajah mat banne do.
  // Note: unref() timer ko stop nahi karta; sirf event-loop reference hataata hai.
  intervalId.unref?.();

  logger.info({ intervalMs }, 'Orders worker started');

  return intervalId;
}

// PART 3: Stop — timer clear karo
export function stopOrdersWorker() {
  if (!intervalId) return;

  clearInterval(intervalId);
  intervalId = null;

  logger.info('Orders worker stopped');
}
```

### Code ko line-by-line samjho

#### `let intervalId = null`

-   `intervalId` timer ka reference rakhta hai.
-   `null` ka matlab worker timer abhi start nahi hua.
-   Start function timer create karke uska ID yahan store karta hai.
-   Stop function isi ID se timer clear karta hai.

#### `let isProcessing = false`

Yeh **process-local overlap guard** hai.

-   `false`: Is process me tick currently run nahi ho raha.
-   `true`: Is process me ek tick already run ho raha hai.

Yeh sirf ek Node.js process ke andar protection deta hai. Yeh multiple
PM2 instances, containers, ya servers ko coordinate nahi karta.

#### MongoDB `readyState`

``` js
if (mongoose.connection.readyState !== 1) return;
```

Mongoose me `1` ka matlab connected state hai. DB connection ready nahi
hai to worker service ko call nahi karega.

Yeh check helpful hai, lekin DB operation ke beech connection drop ho
sakta hai. Isliye service ko database errors handle karne honge.

#### `try / catch / finally`

-   `try`: Actual service call.
-   `catch`: Error log karna.
-   `finally`: Lock ko release karna.

`finally` isliye zaroori hai kyunki service fail hone par bhi
`isProcessing = false` hona chahiye. Warna worker permanently stuck ho
sakta hai.

#### `intervalId.unref?.()`

`unref()` timer ko cancel nahi karta. Yeh Node.js ko batata hai ki sirf
is timer ki wajah se process ko alive rakhna zaroori nahi hai.

Agar process ke paas aur koi active event-loop work nahi hai, to woh
exit kar sakta hai.

------------------------------------------------------------------------

## 5. `server.js` me worker kahan start hota hai?

Worker ko DB connection establish hone ke baad start karna chahiye.

Example lifecycle:

``` js
import express from 'express';
import mongoose from 'mongoose';

import { connectRedis } from './config/redis.js';
import { startOrdersWorker, stopOrdersWorker } from './modules/orders/orders.worker.js';

const app = express();

let server;

async function startServer() {
  try {
    // 1. Required infrastructure ready karo.
    await mongoose.connect(process.env.MONGODB_URI);
    await connectRedis();

    // 2. HTTP server start karo.
    server = app.listen(process.env.PORT || 5000, () => {
      console.log('HTTP server started');
    });

    // 3. Dependencies ready hone ke baad worker start karo.
    startOrdersWorker(60_000);
  } catch (err) {
    console.error('Application startup failed', err);
    process.exit(1);
  }
}

async function shutdown(signal) {
  console.log(`${signal} received. Shutting down...`);

  // 1. New timer ticks schedule hona band karo.
  stopOrdersWorker();

  // 2. HTTP server ko gracefully close karo.
  if (server) {
    await new Promise((resolve) => server.close(resolve));
  }

  // 3. Database connection close karo.
  await mongoose.disconnect();

  // 4. Redis connection close karna ho to yahan apne client ke
  //    actual quit/disconnect method ko call karo.

  process.exit(0);
}

process.on('SIGTERM', () => void shutdown('SIGTERM'));
process.on('SIGINT', () => void shutdown('SIGINT'));

void startServer();
```

**Note:** Yeh illustrative skeleton hai, drop-in production
implementation nahi. Aapke Redis client, HTTP server, worker list,
logging aur shutdown timeout ke actual APIs ke mutabik code adjust hoga.
Production shutdown me in-flight worker task ko finish karne ka wait bhi
karna chahiye, ya uske liye controlled timeout rakhna chahiye.

### Startup order

``` text
Node process starts
       |
       v
Connect MongoDB
       |
       v
Connect Redis (if required)
       |
       v
Start HTTP server
       |
       v
Start background workers
```

### Shutdown order

``` text
SIGTERM / SIGINT received
       |
       v
Stop scheduling new worker ticks
       |
       v
Wait for in-flight work (with timeout)
       |
       v
Close HTTP server
       |
       v
Close Redis and MongoDB
       |
       v
Exit process
```

------------------------------------------------------------------------

## 6. End-to-end example: Expired orders

Maan lo rule hai:

> Payment 15 minutes me complete nahi hua to order expire karna hai.

Worker har minute service ko call karega.

### Worker ka kaam

``` js
await orderService.processExpiredOrders();
```

Worker ko yeh nahi pata hona chahiye ki: - Order ka schema kya hai. -
Expiry condition ka exact query kya hai. - Status kaise update hota
hai. - Payment state kaise verify hoti hai.

Yeh sab service ki responsibility hai.

### Service ka simplified example

``` js
export async function processExpiredOrders() {
  const expiryTime = new Date(Date.now() - 15 * 60 * 1000);

  const result = await Order.updateMany(
    {
      status: 'PENDING',
      createdAt: { $lte: expiryTime },
    },
    {
      $set: {
        status: 'EXPIRED',
        expiredAt: new Date(),
      },
    }
  );

  return result;
}
```

Yeh sirf concept samjhane ke liye simplified example hai. Real payment
system me `createdAt` ke basis par blindly order expire karna unsafe ho
sakta hai. Payment provider se payment success aa chuki ho, webhook late
ho, ya payment verification in progress ho sakti hai. Real
implementation me status transition, payment reconciliation aur
concurrency rules ko carefully define karo.

------------------------------------------------------------------------

## 7. Sabse important: `isProcessing` aur Redis lock same cheez nahi hain

Yeh distinction yaad rakho.

### A. `isProcessing` --- same process protection

``` js
let isProcessing = false;
```

Yeh ek Node.js process ke andar do ticks ko overlap hone se rokta hai.

### B. Redis lock / atomic DB update --- multiple processes protection

Maan lo deployment me 3 app instances chal rahe hain:

``` text
Server A  ---> orders worker
Server B  ---> orders worker
Server C  ---> orders worker
```

Teeno ke paas apna alag `isProcessing` variable hai.

Isliye:

``` text
Server A: isProcessing = false
Server B: isProcessing = false
Server C: isProcessing = false
```

Teeno ek hi waqt same service call kar sakte hain. Local boolean unke
beech shared nahi hota.

Distributed coordination ke liye options:

-   Redis distributed lock, correct TTL and ownership-safe release ke
    saath.
-   MongoDB ka atomic conditional update (`findOneAndUpdate`).
-   Queue system jisme job claiming/locking built-in ho.

### Atomic DB update ka concept

Do workers ek hi record ko claim karne ki koshish karte hain:

``` js
const order = await Order.findOneAndUpdate(
  {
    _id: orderId,
    status: 'PENDING',
  },
  {
    $set: {
      status: 'PROCESSING',
    },
  },
  {
    new: true,
  }
);
```

Database atomic condition check + update karta hai. Ek worker ko
matching document milega; doosre ko nahi, kyunki status ab `PROCESSING`
ho chuka hai.

Lekin is snippet ko complete job-claiming system mat samjho. Real system
me lease/timeout, retry, stuck `PROCESSING` recovery, ownership,
idempotency aur final status transitions bhi design karne honge.

------------------------------------------------------------------------

## 8. Idempotency kya hai aur worker me kyun chahiye?

**Idempotency:** Ek hi operation multiple baar execute ho, tab bhi final
business result duplicate ya incorrect na ho.

Example:

-   Worker ne order expire karne ka kaam start kiya.
-   DB update ho gaya.
-   Process response/logging se pehle crash ho gaya.
-   Next run me worker same order ko dobara dekhta hai.

Service ko aise design karo ki already expired order par duplicate side
effect na ho.

Status condition useful hai:

``` js
{
  _id: orderId,
  status: 'PENDING'
}
```

Aur update:

``` js
{
  $set: { status: 'EXPIRED' }
}
```

Lekin sirf status update idempotency ki complete guarantee nahi deta
agar saath me email, refund, payment API ya event publish karna hai.
External side effects ke liye idempotency key, unique event ID, outbox
pattern, ya provider-side idempotency support use karo.

------------------------------------------------------------------------

## 9. `setInterval()` kab enough hai aur queue kab chahiye?

  -----------------------------------------------------------------------
  Requirement                         Suitable approach
  ----------------------------------- -----------------------------------
  Har 1 minute simple DB cleanup      Timer / scheduler

  Daily report generation             Cron scheduler

  Bahut saare retryable jobs          Queue (e.g. BullMQ)

  Email/SMS delivery with retries     Queue

  Multiple consumers and job          Queue
  distribution                        

  Durable jobs across process restart Persistent queue

  Payment event processing            Queue + idempotent service +
                                      durable state
  -----------------------------------------------------------------------

### Timer ki limitations

-   Process down hua to scheduled tick miss ho sakta hai.
-   `setInterval()` khud durable job store nahi hai.
-   Multiple instances me same task multiple baar run ho sakta hai.
-   Retry, backoff, dead-letter handling built-in nahi hota.
-   Long-running task ke saath overlapping ticks ho sakte hain.

Agar task miss nahi hona chahiye, queue ya durable scheduler par
consider karo. Timer-based worker ko critical payment processing ka sole
reliability mechanism mat banao.

------------------------------------------------------------------------

## 10. Production checklist

Worker deploy karne se pehle yeh check karo:

-   [ ] Worker DB connection ready hone ke baad start hota hai.
-   [ ] Same process me double-start guard hai.
-   [ ] Overlapping tick protection hai.
-   [ ] Errors catch aur structured logging hoti hai.
-   [ ] `finally` me local lock release hota hai.
-   [ ] Shutdown par timer stop hota hai.
-   [ ] In-flight task ke liye graceful shutdown policy hai.
-   [ ] Multiple instances ke liye distributed coordination hai, agar
    required ho.
-   [ ] Service operation idempotent hai.
-   [ ] Failed/stuck jobs recover karne ka mechanism hai.
-   [ ] Worker metrics/alerts hain (duration, failures, processed count,
    lag).
-   [ ] Timer interval aur batch size DB load ke hisaab se set hain.
-   [ ] Worker ke paas required tenant/store scope hai, agar app
    multi-tenant hai.

------------------------------------------------------------------------

## 11. Common mistakes

### Mistake 1: Worker me poora business logic likh dena

**Problem:** Logic duplicate hota hai aur test karna mushkil hota hai.

**Better:** Worker orchestration kare; service business logic own kare.

### Mistake 2: `isProcessing` ko distributed lock samajhna

**Problem:** Har process ka variable alag hota hai.

**Better:** Multi-instance deployment me DB atomic claim, Redis lock, ya
queue coordination.

### Mistake 3: `setInterval(async () => ...)` me overlap ignore karna

**Problem:** Previous execution complete hone se pehle next execution
start ho sakta hai.

**Better:** Overlap guard ya self-scheduling timeout.

### Mistake 4: Error catch hi na karna

**Problem:** Unhandled rejection process-level instability create kar
sakta hai.

**Better:** Tick ke andar errors handle aur log karo. Error ko silently
swallow mat karo.

### Mistake 5: Shutdown me sirf `clearInterval()` karna

**Problem:** Timer band hota hai, lekin already running async task
automatically cancel nahi hota.

**Better:** In-flight task track karo aur graceful shutdown me uske
finish hone ka wait karo, bounded timeout ke saath.

------------------------------------------------------------------------

## 12. Quick revision --- 4-part pattern

``` text
1. TICK
   Ek baar ka kaam trigger karta hai.
   DB readiness + overlap guard + service call + error handling.

2. START
   Timer register karta hai.
   Double-start guard rakhta hai.

3. STOP
   Timer clear karta hai.
   Shutdown ke waqt call hota hai.

4. LIFECYCLE
   server.js me dependencies ready hone ke baad start.
   Shutdown signal par stop + in-flight work drain.
```

**One-line mental model:**

> Worker batata hai *kab* kaam chalana hai; Service batati hai *kaise*
> kaam karna hai; Database/Redis/Queue ensure karte hain ki concurrent
> execution me data safe rahe.

------------------------------------------------------------------------

## 13. Checkpoint questions

In questions ka answer khud likho. Agar inka answer samajh aa gaya, to
worker ka basic design clear hai.

1.  API aur worker me fundamental difference kya hai?
2.  `isProcessing` multiple PM2 instances ko kyun nahi rok sakta?
3.  `finally` block me `isProcessing = false` kyun rakha?
4.  `clearInterval()` already-running async function ko kyun cancel nahi
    karta?
5.  Payment/order worker me idempotency kyun zaroori hai?
6.  Worker ko service function call karna chahiye; business logic worker
    me kyun nahi?
7.  Agar task miss nahi hona chahiye, simple `setInterval()` ke bajaye
    durable queue kyun better ho sakti hai?

------------------------------------------------------------------------

## Final takeaway

Basic worker banana simple hai. **Reliable production worker banana**
alag problem hai.

Timer sirf execution schedule karta hai. Production safety ke liye aapko
concurrency control, idempotency, retries/recovery, observability aur
graceful shutdown bhi design karna padta hai.

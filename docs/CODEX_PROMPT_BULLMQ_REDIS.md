# Codex Task Prompt — Production BullMQ + Redis Integration (Skillio LMS)

You are a senior backend engineer working inside the Skillio repository. Your job is to make the asynchronous architecture production-grade with **BullMQ + Redis** without breaking a single existing behaviour. This is not a demo or a toy queue. Every component you add must be wired, tested, observable, and safe to deploy.

Read the whole prompt before touching code. Do not ask clarifying questions. Where a choice is ambiguous, choose the safer, backward-compatible option and document the decision in `docs/async-architecture.md`.

---

## 1. Non-negotiables

1. **Zero regressions.** The full existing suite must pass:
   ```bash
   npm test
   ```
   There are 30+ test scripts chained in the root `package.json`. Do not remove, rename, or weaken any of them. Append new tests at the end of the chain.

2. **Every existing API contract must stay intact.** Status codes, response fields, auth behaviour, tenant isolation, payment semantics, and client expectations must not change. You may add fields (for example `emailQueued: true`), never remove or repurpose existing ones.

3. **Redis must remain optional.** If `REDIS_URL` is missing, or `NODE_ENV=test`, or `QUEUES_ENABLED=false`, the application must still work exactly as it does today using explicit inline fallbacks. Never require Redis to boot the API or to pass tests.

4. **Never connect to Redis or start workers at module import time.** All connections, queues, workers, and schedulers must be lazily created. Tests import controllers and route modules directly; importing `bullmq` must not open sockets.

5. **MongoDB remains the source of truth.** Redis holds queue state, locks, and cache. Workers mutate Mongo through the existing services/models. Do not make Redis the authoritative store for users, payments, entitlements, lectures, or notes.

6. **Exactly-once is a myth; design for at-least-once.** Every job processor must be idempotent. Use the existing state guards (`processingStatus`, `pendingAssetId`, `assetVersion`, `PaymentWebhookEvent.eventId`, invitation atomic claim) rather than inventing new ones where they already exist.

7. **Do not leak secrets or OTPs.** Never put OTPs, JWTs, passwords, raw file buffers, or full user documents into Redis job payloads or logs. Job payloads contain IDs, paths, and minimal metadata only.

8. **Use the existing style.** ESM imports, double quotes, semicolons, existing folder conventions, existing MongoDB models. No new frameworks. No client rewrite unless a response field is genuinely broken (it is not expected).

9. **No placeholders.** No `TODO`, no fake metrics, no commented-out code, no hard-coded credentials, no “simulate success” paths in production code.

10. **Commit-ready output.** Update `server/package.json` and `server/package-lock.json`, `.env.example`, `render.yaml`, and `docs/async-architecture.md`. Never edit `.env` with real secrets.

---

## 2. Repository facts you must respect

- Backend: Express 5, ESM (`"type": "module"`), Mongoose, Node.
- Entrypoint: `server/index.js`.
- Deploy: Render web service from `render.yaml`, start command `node server/index.js`.
- Dependency install on Render: `npm ci --prefix server` and `npm ci --prefix client`. Backend dependencies must live in `server/package.json` and its lockfile.
- Tests run from the repo root as plain `node server/tests/*.test.js`; many import controllers directly and override model methods. They must keep working with no Redis running.
- Existing optional Redis attempt: `server/services/session/sessionService.js` dynamically imports `ioredis`, but `ioredis` is not installed. That path currently falls back to MongoDB. Install it properly and keep the fallback.
- Existing async debt to replace:
  - `server/controller/authController.js:597`, `:910`, `:1172` — email/SMS OTP awaited in the request.
  - `server/controller/invitationController.js:96` and `server/controller/institutionStudentController.js:840` — invitation email awaited in the request.
  - `server/services/youtubeLiveSync.js:87-95` — `setInterval` inside `app.listen`.
  - `server/services/lectureService.js:104-181` and `:238-346` — `setImmediate` upload + `setInterval` transcode polling.
  - `server/controller/resourceController.js:108-129`, `server/controller/noteController.js:262-282` and `:511-518` — protected PDF upload awaited in the request.
  - `server/controller/paidResourceController.js:88-201` — Razorpay webhook does external calls and writes in the request.
  - `server/middleware/tenantResolver.js:4-5`, `:161-164` — process-local `Map` cache with no cross-instance invalidation.
- Existing useful primitives to reuse:
  - `server/config/sendMail.js` (`sendMail`, `sendInvitationEmail`).
  - `server/services/sms/smsService.js` (`sendOtp`).
  - `server/services/bunnyVideoService.js`, `server/config/cloudinary.js`, `server/services/protectedPdf.js`.
  - `server/services/noteProcessing.js` (`commitPendingNoteAsset`, `failPendingNoteAsset`, `completeNotePdfProcessing`).
  - `server/models/paymentWebhookEventModel.js` (unique `eventId`).
  - `server/services/session/sessionService.js` (session fallback behaviour).

---

## 3. Target architecture

### 3.1 Queue topology

Use one Redis connection namespace, prefixed by `QUEUE_PREFIX` (default `skillio`).

| Queue | Purpose | Concurrency | Attempts | Backoff |
|---|---|---|---|---|
| `notifications` | OTP email, OTP SMS, invitation email | 5 | 5 | exponential, 5s base |
| `media` | Lecture video upload/poll, protected PDF upload | 2 | 4 | exponential, 15s base |
| `webhooks` | Razorpay + Cloudinary webhook processing | 5 | 8 | exponential, 10s base |
| `maintenance` | Scheduled jobs: YouTube sync, stale reaper, expiry sweep, outbox dispatcher | 1 | 3 | fixed, 30s |

Job names must be stable constants, for example:

```
email.otp
email.invitation
sms.otp
lecture.video.process
lecture.video.poll
resource.pdf.process
note.pdf.process
payment.webhook.process
cloudinary.eager.process
youtube.live.sync
maintenance.reap-stale-processing
maintenance.expire-invitations
maintenance.dispatch-outbox
maintenance.prune-old-logs
```

### 3.2 Redis responsibilities

Redis is used for four distinct things. Keep them logically separated even if one physical instance is used initially:

1. **BullMQ backing store** — queues, delayed jobs, repeatable schedulers, job state.
2. **Shared cache** — tenant resolution L2 cache with pub/sub invalidation.
3. **Rate limiting** — OTP send cooldowns and per-IP limits (replace the timestamp arithmetic where practical, while keeping the same user-facing 429 messages).
4. **Coordination** — BullMQ repeatable jobs replace per-process `setInterval`; worker locks prevent duplicate scheduled runs.

**Critical Redis configuration requirement:** the Redis instance backing BullMQ must use `maxmemory-policy noeviction` (never `allkeys-lru`), and should have AOF persistence enabled. Document this in `docs/async-architecture.md` and in the Render blueprint comments. If a separate cache instance is provided via `REDIS_CACHE_URL`, it may use `allkeys-lru`; otherwise the queue instance must be `noeviction` and cache TTLs must stay conservative.

### 3.3 Runtime topology

```
Client
  |
  v
Express API (Render web service)
  |-- tenantResolver ---------> Redis L2 tenant cache + pub/sub
  |-- auth / OTP -------------> notifications queue
  |-- lecture create/update --> media queue
  |-- resource/note upload ---> media queue
  |-- Razorpay/Cloudinary ----> verify -> Mongo ledger -> webhooks queue
  v
MongoDB (source of truth)
  ^
  |
Background worker (separate Render worker in production, same process in dev)
  |-- notifications worker --> SMTP / Twilio / Fast2SMS
  |-- media worker ----------> Bunny / Cloudinary + delayed poll jobs
  |-- webhooks worker -------> Razorpay fetch + entitlements
  |-- maintenance scheduler -> YouTube sync, stale reaper, expiry, outbox
  v
Redis (BullMQ + cache + pub/sub + rate limits)
```

### 3.4 Delivery semantics

- At-least-once with exponential backoff.
- `jobId` for de-duplication while a job exists, but **database ledgers are authoritative** for correctness.
- Notifications: add a `NotificationLog` model with a unique `dedupeKey` and status lifecycle (`queued`, `sent`, `failed`) to prevent duplicate SMS charges and duplicate invitation emails.
- Payments: keep `PaymentWebhookEvent` as the idempotency ledger; use `eventId` as both the Mongo unique key and the BullMQ `jobId`.
- Media: guard every update with `processingStatus: "processing"` plus `assetVersion`/`assetId` where relevant. A duplicate or late job must not downgrade a `ready` record.
- Webhooks: verify the signature in the HTTP handler, persist the event, enqueue, and return `200` quickly. Never enqueue before signature verification.
- Payments and enrolment state that must be immediately authoritative can still be written in the request; queue only the follow-up side effects (notification, reconciliation, entitlement repair) and use the outbox for anything that must not be lost.

### 3.5 Graceful shutdown

On `SIGTERM` and `SIGINT`:

1. Stop accepting new HTTP requests (`server.close`).
2. Close BullMQ workers (`worker.close()`), then queues, then Redis clients.
3. Wait for in-flight jobs up to a bounded timeout.
4. Exit cleanly.

Render sends `SIGTERM` on deploy. Without this, jobs are interrupted and retried as stalled.

### 3.6 Observability

- Add `server/utils/logger.js`: structured JSON logs with `level`, `message`, `requestId`, `queue`, `jobName`, `jobId`, `tenantId`, `durationMs`. Redact secrets and OTPs.
- Add request correlation middleware before `tenantResolver`: generate/propagate `X-Request-Id` using `AsyncLocalStorage`.
- Use the logger in all new queue/worker/cache code. Do not refactor every existing `console.log`; that is unnecessary risk.
- Add `GET /api/health/queues` returning queue counts and worker status. Protect it with `HEALTH_DETAILS_TOKEN` when that env var is set; otherwise expose only in non-production. Keep `GET /api/health` exactly as it is.
- Optional but preferred: Bull Board at `BULL_BOARD_PATH` behind basic auth (`BULL_BOARD_USERNAME`/`BULL_BOARD_PASSWORD`) and only when `BULL_BOARD_ENABLED=true`. Never expose an unauthenticated queue dashboard in production.

---

## 4. Files to create

Create this structure (adjust only if an existing file makes a name impossible):

```
server/
  config/
    redis.js                     # connection factories: app/cache client + BullMQ client
  queues/
    names.js                     # queue and job name constants
    options.js                   # default job options, retry policies, retention
    index.js                     # lazy Queue singletons, getQueue(), closeQueues()
  services/
    queue/
      queueService.js            # public facade used by controllers
      notificationService.js     # enqueue + inline fallback for email/SMS
      mediaService.js            # enqueue + inline fallback for video/PDF
      webhookService.js          # enqueue + inline fallback for webhooks
      schedulerService.js        # register repeatable jobs on startup
    cache/
      redisCache.js              # get/set/del/publish/subscribe helpers
      tenantCache.js             # L1 Map + L2 Redis + invalidation
    jobs/
      notificationJobs.js
      mediaJobs.js
      webhookJobs.js
      maintenanceJobs.js
  workers/
    index.js                     # start/stop workers, queue-to-processor mapping
    notificationWorker.js
    mediaWorker.js
    webhookWorker.js
    maintenanceWorker.js
  middleware/
    requestContext.js            # request ID + AsyncLocalStorage
  utils/
    logger.js
  models/
    notificationLogModel.js
    outboxEventModel.js
  worker.js                      # separate worker entrypoint
```

Create `docs/async-architecture.md` with the diagram above, queue options, retry policy, failure modes, Redis configuration, and the “why here” rationale.

---

## 5. Implementation phases

Do the phases in order. Each phase must leave the app working and tests green.

### Phase 0 — Foundation

1. Install in `server/`:
   ```bash
   npm install bullmq ioredis
   ```
   Optional only if you implement it: `@bull-board/api @bull-board/express`.

2. `server/config/redis.js`:
   - Export `isRedisConfigured()`, `getRedisUrl()`, `getCacheRedisUrl()`.
   - Export lazy `getAppRedis()` (normal retry settings) and `getBullRedis()` (`maxRetriesPerRequest: null`, required by BullMQ).
   - Do not create clients at import time.
   - Log one clear line on first connection, and one clear warning on failure.
   - Never throw from module import or from `index.js` startup if Redis is down.

3. `server/queues/index.js`:
   - Export `getQueue(name)` and `closeQueues()`.
   - Create queues lazily only when `isQueueEnabled()` is true.
   - Use `QUEUE_PREFIX` as the BullMQ `prefix`.

4. `server/services/queue/queueService.js`:
   - Export `enqueueNotification`, `enqueueMedia`, `enqueueWebhook`, `isQueueEnabled`.
   - When queues are disabled, call the registered inline fallback handler instead. The fallback must reproduce today’s behaviour (await the send for OTP/invite, run the existing media path for uploads).
   - Never throw from an enqueue failure into an unrelated code path: catch, log, and either fall back to inline execution or return a controlled error depending on the job class. Document the choice.
   - All queue adds must pass `jobId` where a stable de-dupe key exists.

5. `server/workers/index.js`:
   - Export `startWorkers({ queues })` and `stopWorkers()`.
   - Never start at import time.
   - In `server/index.js`, after `connectDB()` and `ensureDefaultTenants()`, start workers only if `START_WORKERS !== "false"` and queues are enabled.
   - In `server/worker.js`, load dotenv, connect to Mongo, start all workers (or the subset in `WORKER_QUEUES`), register schedulers only if `RUN_SCHEDULER !== "false"`, and handle shutdown signals.

6. `server/utils/logger.js` and `server/middleware/requestContext.js`:
   - Additive only. Mount request context before `tenantResolver` in `server/index.js`.
   - Preserve existing response shapes.

**Phase 0 acceptance:** app boots with and without `REDIS_URL`; `npm test` passes; `GET /api/health` unchanged; no Redis connection when `NODE_ENV=test`.

### Phase 1 — Notifications + YouTube scheduler

1. Notification jobs:
   - `email.otp` → `sendMail(to, otp, institutionName)`.
   - `email.invitation` → `sendInvitationEmail({...})`.
   - `sms.otp` → `sendOtp(phone, otp, institutionName)`.
   - Validate payloads; reject or fail fast on missing fields.
   - Add a `NotificationLog` record with a unique `dedupeKey` (for example `email.otp:<userId>:<otpExpiresISO>`), status transitions, attempts, and last error. Do not store the plain OTP in the log.
   - For SMS, check the log before sending to avoid duplicate charges on retries.

2. Controller changes:
   - `authController.sendOtp`: persist the hashed OTP as today, then enqueue. Keep returning `devOtp` in non-production. Preserve the success message and status code. If enqueue fails and fallback is enabled, send inline as today.
   - `authController.sendPhoneOtp`: same pattern. Preserve the 45s cooldown semantics and messages.
   - `authController` password-reset SMS at `:1172`: same pattern.
   - `invitationController.createCourseInvitation`: create invitation, enqueue email, return the same response. Add `emailQueued: true` when queued; keep `emailDelivered` for compatibility (`false` until delivery is confirmed).
   - `institutionStudentController.inviteStudent`: same pattern and same `inviteUrl` response.
   - Do not change `user.save()` ordering or OTP hashing.

3. YouTube live sync:
   - Add `youtube.live.sync` to the `maintenance` queue as a repeatable Job Scheduler every `YOUTUBE_LIVE_SYNC_INTERVAL_MS` (minimum 15s), only when `YOUTUBE_API_KEY` is set.
   - Remove the `setInterval` from `startYouTubeLiveSync`, or keep the function as a compatibility wrapper that registers the scheduler when queues are enabled and falls back to the existing interval when they are not.
   - Preserve `syncYouTubeLiveClasses()` behaviour and its existing test (`server/tests/youtubeLiveSync.test.js`).

**Phase 1 acceptance:** OTP email/SMS and invitation email still work end-to-end; with Redis running they execute in the worker; with Redis absent they execute inline; the YouTube sync test still passes; no duplicate scheduler runs with two workers.

### Phase 2 — Media processing (flagship)

1. Lecture video:
   - In `server/services/lectureService.js`, replace the `setImmediate` + `setInterval` blocks for create and update with a `lecture.video.process` job.
   - Job flow:
     - Upload to Bunny if configured; otherwise Cloudinary.
     - Update Mongo to `ready`/`failed` with the same fields the current code writes (`videoProvider`, `videoUrl`, `bunnyVideoId`, `bunnyLibraryId`, `processingStatus`).
     - For Bunny, schedule a delayed `lecture.video.poll` job (`delay: 2000`) with a bounded poll count (max 30 attempts), rather than a local timer.
   - Keep the existing provider fallback: Bunny failure falls back to Cloudinary.
   - Keep temp-file cleanup. Never put the file buffer in Redis; pass the path and delete it in a `finally` block.
   - Guard all updates with the current `processingStatus` so a duplicate job cannot overwrite a completed lecture.

2. Protected PDFs:
   - In `resourceController.js` and `noteController.js`, replace awaited `uploadProtectedPdf` calls with a `resource.pdf.process` / `note.pdf.process` job where the response contract already allows `processingStatus: "processing"` (resource upload already returns `202`; preserve that).
   - Keep `inspectProtectedPdf` in the request because validation and page count are needed before creating the record. Queue only the upload/eager work.
   - Reuse `completeNotePdfProcessing`, `commitPendingNoteAsset`, and `failPendingNoteAsset`; do not duplicate their logic.
   - The Cloudinary eager webhook stays as the completion signal; optionally enqueue its processing via `cloudinary.eager.process`.

3. Stale processing reaper:
   - Add `maintenance.reap-stale-processing` every 10 minutes.
   - Lectures stuck in `processing` for more than 30 minutes: re-enqueue once with a `reapCount` guard, otherwise mark `failed` and log.
   - Resources/notes with `processingStartedAt` older than 15 minutes: preserve/extend the existing behaviour in `resourceController.js:268`, but move it into the scheduled job.
   - Never downgrade `ready` records.

**Phase 2 acceptance:** a lecture upload returns quickly, status transitions `processing → ready` or `failed`, a worker restart resumes polling, duplicate jobs are harmless, and the resource/note upload contracts are unchanged.

### Phase 3 — Webhooks + maintenance

1. `payment.webhook.process`:
   - In `handleResourcePaymentWebhook`, keep signature verification, parse, and the `PaymentWebhookEvent` insert in the HTTP handler.
   - Enqueue the processing job with `jobId: eventId` and return `200` immediately.
   - Move the Razorpay fetches, entitlement writes, refund handling, and `record.status` updates into the worker.
   - On duplicate `eventId`, return `200` and do not enqueue twice.
   - Keep `failed` status updates and idempotent entitlement creation (`11000` handling).
   - The existing `orderController` payment verification path stays synchronous because it is user-facing confirmation; only add follow-up side effects if needed.

2. `cloudinary.eager.process`:
   - Keep signature/secret validation in the HTTP handler; enqueue the Mongo updates.
   - Preserve the existing success/failure rules and status codes.

3. Maintenance jobs:
   - `maintenance.expire-invitations`: mark old `pending` invitations `expired` (only if the model has a status for it; otherwise leave them queryable and document why). Do not break `verifyInvitation`.
   - `maintenance.prune-old-logs`: prune `NoteAccessLog`, old `PaymentWebhookEvent`, and old notification logs using retention env vars. Never delete active entitlements or payments.
   - `maintenance.dispatch-outbox`: if you add `OutboxEvent`, dispatch pending events to BullMQ with `dedupeKey`; mark `processedAt` only after enqueue succeeds. Make this the required mechanism for payment-related async side effects.

4. Outbox:
   - Add `server/models/outboxEventModel.js` with `dedupeKey` (unique), `type`, `payload`, `status`, `attempts`, `availableAt`, `processedAt`, `lastError`, `tenantId`.
   - Use it for payment follow-up notifications/entitlement repair. Use Mongo transactions when the deployment supports them (Atlas does); otherwise document the best-effort limitation.
   - Do not make the outbox a second queue: it is a durable database log; BullMQ remains the delivery mechanism.

**Phase 3 acceptance:** Razorpay/Cloudinary webhooks ACK fast, signature failures still return the same errors, duplicate events are idempotent, and the existing webhook tests pass.

### Phase 4 — Redis cache + rate limiting (backward-compatible)

1. Tenant cache:
   - Create `server/services/cache/tenantCache.js` with L1 (in-process `Map`, short TTL) and L2 (Redis JSON, `TENANT_CACHE_TTL_SECONDS`).
   - Modify `server/middleware/tenantResolver.js` to use it. Preserve the exact resolution order, suspended-tenant response, and `req.tenant`/`req.tenantId`/`req.tenantSlug` shapes.
   - Revive `_id`/`ownerId` to `mongoose.Types.ObjectId` after JSON deserialization so existing queries and comparisons keep working.
   - `clearTenantCache` must keep its current synchronous call signature. It should clear L1 immediately and publish an invalidation message; subscribers clear their own L1. If Redis is unavailable, behave exactly like today.
   - Channel: `skillio:tenant:invalidate`. Include slug and id.
   - In multi-instance deployments this removes the current stale-branding/suspended-tenant window.

2. Analytics cache (optional but preferred):
   - Cache `analyticsService.getAcademyAnalytics` per `tenantId + userId + role` for 60 seconds. Invalidate on enrolment/revocation via a version key or explicit delete. If this adds risk, skip it and document why.

3. Rate limiting:
   - Add Redis counters for OTP per user/IP (`otp:cooldown:<key>`, `otp:ip:<ip>`) with TTLs.
   - Keep the same 429 messages and `cooldown` response fields. If Redis is unavailable, fall back to the existing timestamp/DB checks.
   - Do not add a new third-party rate-limit library unless it is strictly necessary.

**Phase 4 acceptance:** existing tenant resolution tests pass; branding updates invalidate across two simulated instances; suspended tenants are never served from a stale cache; rate-limit behaviour matches today.

---

## 6. Environment variables

Add these to `.env.example` (and to `render.yaml` where noted). Never write real secrets into `.env.example`.

```dotenv
# Redis / BullMQ
REDIS_URL=redis://localhost:6379
REDIS_CACHE_URL=
QUEUES_ENABLED=true
QUEUE_PREFIX=skillio
START_WORKERS=true
RUN_SCHEDULER=true
WORKER_QUEUES=notifications,media,webhooks,maintenance
WORKER_CONCURRENCY_NOTIFICATIONS=5
WORKER_CONCURRENCY_MEDIA=2
WORKER_CONCURRENCY_WEBHOOKS=5
WORKER_CONCURRENCY_MAINTENANCE=1
QUEUE_JOB_ATTEMPTS_NOTIFICATIONS=5
QUEUE_JOB_ATTEMPTS_MEDIA=4
QUEUE_JOB_ATTEMPTS_WEBHOOKS=8
QUEUE_REMOVE_ON_COMPLETE_AGE=86400
QUEUE_REMOVE_ON_FAIL_AGE=604800
TENANT_CACHE_TTL_SECONDS=300
TENANT_CACHE_L1_TTL_SECONDS=30
NOTIFICATION_LOG_RETENTION_DAYS=30
HEALTH_DETAILS_TOKEN=
BULL_BOARD_ENABLED=false
BULL_BOARD_PATH=/admin/queues
BULL_BOARD_USERNAME=
BULL_BOARD_PASSWORD=
```

Keep the existing `YOUTUBE_LIVE_SYNC_INTERVAL_MS`, `REDIS_URL` (already present at line 34), and `MAX_ACTIVE_SESSIONS`.

---

## 7. Deployment wiring

### 7.1 Package scripts

Add to `server/package.json`:

```json
"scripts": {
  "dev": "nodemon index.js",
  "worker": "node worker.js",
  "dev:worker": "nodemon worker.js"
}
```

Add to the root `package.json`:

```json
"worker": "node server/worker.js"
```

Append new test scripts to the existing root `test` chain; do not replace it.

### 7.2 `render.yaml`

Add:

1. A Redis service (`type: redis`, name `skillio-redis`, starter plan). Render Redis must be configured with **`maxmemoryPolicy: noeviction`** for BullMQ. If the Render schema cannot express that, add a comment and document the manual dashboard setting.
2. A background worker service (`type: worker`, name `skillio-worker`) with:
   - the same repo and build command,
   - `startCommand: node server/worker.js`,
   - `REDIS_URL` from the Redis service,
   - `START_WORKERS=true`, `RUN_SCHEDULER=true`, `WORKER_MODE=true`,
   - the same Mongo, Cloudinary, Razorpay, email, SMS, and Bunny env vars as the web service.
3. On the web service:
   - `REDIS_URL` from the Redis service,
   - `START_WORKERS=false` (workers live in the background service),
   - `RUN_SCHEDULER=false` (the scheduler runs once, in the worker service).
4. If only one service is used (no separate worker), set `START_WORKERS=true` and `RUN_SCHEDULER=true` on the web service and document the trade-off.

Use `fromService` where Render supports it. Keep the file valid YAML.

### 7.3 Local development

Document in `docs/async-architecture.md`:

```bash
docker run --rm -p 6379:6379 redis:7-alpine redis-server \
  --appendonly yes --maxmemory-policy noeviction
```

Then run the API and, in a second terminal, `npm run worker` from the repo root. Without Docker/Redis, the app must still run with inline fallbacks.

---

## 8. Tests to add

Follow the existing test style (plain Node scripts, overridden model methods, no live infrastructure). Add these to the root `test` chain:

1. `server/tests/queueFoundation.test.js`
   - `isQueueEnabled()` false when `REDIS_URL` is missing, `QUEUES_ENABLED=false`, or `NODE_ENV=test`.
   - Queue/worker modules import without opening connections.
   - Default job options match the specified attempts/backoff/retention.
   - BullMQ connection uses `maxRetriesPerRequest: null`.

2. `server/tests/notificationQueue.test.js`
   - Enqueue path uses `jobId` de-dupe.
   - Dedupe log prevents a second SMS send.
   - Inline fallback sends when Redis is disabled.
   - OTP and secrets are never present in logs or serialized job data beyond the minimum required.

3. `server/tests/mediaQueue.test.js`
   - Duplicate `lecture.video.process` does not overwrite `ready`.
   - Delayed poll job is bounded and stops at the max attempt.
   - Bunny failure falls back to Cloudinary.
   - Stale reaper re-enqueues once and then marks failed.

4. `server/tests/tenantCache.test.js`
   - L1 hit avoids L2.
   - L2 hit repopulates L1.
   - Invalidation publishes and clears locally.
   - `_id` is revived as an ObjectId.
   - Redis-disabled behaviour matches the old Map-only path.

5. `server/tests/webhookQueue.test.js`
   - Invalid signature still returns 401/400 and never enqueues.
   - Valid duplicate `eventId` returns 200 and enqueues once.
   - Worker is idempotent for entitlement creation (`11000`).
   - Refund handling keeps the same statuses.

6. `server/tests/queueFallback.test.js`
   - `sendOtp`, `sendPhoneOtp`, and invitation creation still succeed with Redis disabled.
   - Response fields and status codes are unchanged.
   - `devOtp` still appears only in non-production.

If any test cannot be written without a live Redis, mock `ioredis`/the queue facade. Do not weaken existing tests to make new ones pass.

---

## 9. Definition of done

Do not declare completion until all of the following are true:

1. `npm test` passes from the repo root, including the new tests.
2. `npm start` boots the API with **no** `REDIS_URL` and all existing endpoints work.
3. `npm start` boots with Redis running; queues connect; workers process jobs.
4. `node server/worker.js` boots independently, connects to Mongo, runs workers and the scheduler, and shuts down cleanly on `SIGINT`.
5. With Redis stopped mid-run, the API does not crash; notification fallbacks work; the failure is logged clearly.
6. `GET /api/health` response is unchanged. `GET /api/health/queues` reports queue counts.
7. Manual verification:
   - Send an email OTP → API responds fast → worker sends → `NotificationLog` shows `sent`.
   - Send an SMS OTP → worker sends → duplicate job does not double-send.
   - Create a lecture with a video → status moves `processing → ready`.
   - Kill the worker during upload → restart → the job retries/resumes; no permanent `processing` stuck state.
   - Trigger a Razorpay test webhook → fast `200` → entitlement created once.
   - Update tenant branding on one instance → a second instance sees the new value (cache invalidation).
8. `README` or `docs/async-architecture.md` explains how to run Redis, the API, and the worker locally.

---

## 10. Anti-patterns — do not do any of these

- Do not create a Redis client at module top level.
- Do not start workers or schedulers during tests.
- Do not reuse the `maxRetriesPerRequest: 1` session client for BullMQ workers.
- Do not use `allkeys-lru` for the BullMQ Redis instance.
- Do not put file buffers, OTPs, JWTs, passwords, or full documents in job payloads.
- Do not queue OTP generation or payment signature verification; those must stay synchronous.
- Do not make Redis authoritative for entitlements, payments, or enrolment.
- Do not add unbounded retries or infinite poll loops.
- Do not remove or rename existing API response fields.
- Do not refactor unrelated controllers, UI, or models.
- Do not add `TODO`, placeholder jobs, or fake success paths.
- Do not commit `.env` with secrets.

---

## 11. Final report (required)

When you finish, write a concise report in the chat and in `docs/async-architecture.md` containing:

1. Files added/changed, grouped by phase.
2. Queue names, job names, retry/backoff/concurrency values.
3. New env vars and where they are consumed.
4. Test results — paste the actual command output summary.
5. Manual verification results — what you ran and what you observed.
6. Remaining risks and any intentional fallbacks (for example, inline mode when Redis is down).
7. A one-paragraph “why this architecture” explanation suitable for a senior engineering interview.

Work carefully, keep the app runnable at every phase, and stop only when the definition of done is fully satisfied.

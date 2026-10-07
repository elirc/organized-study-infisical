# Side Effects, Async, and Reliability

## Map of side effects (where the outside world gets touched)

| Side effect | Trigger | Mechanism | Anchor |
| --- | --- | --- | --- |
| Integration sync (push secrets to GitHub/AWS/...) | SecretSync worker | BullMQ `IntegrationSync`, 5 attempts, exp backoff, `jobId: randomUUID()` (no dedupe) | [secret-queue.ts:565-579](../../backend/src/services/secret/secret-queue.ts) |
| Secret replication (copy across projects/envs) | SecretSync worker | BullMQ `SecretReplication`, 5 attempts, random id | [secret-queue.ts:581-592](../../backend/src/services/secret/secret-queue.ts) |
| Secret sync fan-out | secret change | BullMQ `SecretSync`, **3-second time-bucketed** `jobId` + `delay: 3000` (a debounce) | [secret-queue.ts:264-271](../../backend/src/services/secret/secret-queue.ts), [secret-queue.ts:594-647](../../backend/src/services/secret/secret-queue.ts) |
| Webhooks (outbound HTTP to user URLs) | enqueued *by the SecretSync worker*, not the request | BullMQ `SecretWebhook` (stable id per env/project/path) → `fnTriggerWebhook` | [secret-queue.ts:674-698](../../backend/src/services/secret/secret-queue.ts), [webhook-fns.ts:285-320](../../backend/src/services/webhook/webhook-fns.ts) |
| Failure-notification email | sync failures | dedicated queue job, 1-min delay, **no `attempts`**, skipped entirely when SMTP is unconfigured (650) | [secret-queue.ts:648-658](../../backend/src/services/secret/secret-queue.ts) |
| Audit logs | ~every mutating request | audit-log service/queue in [backend/src/ee/services/audit-log/](../../backend/src/ee/services/audit-log/) | — |
| Reminders / cron | schedules | cron lib ([lib/cron/cron-job.test.ts](../../backend/src/lib/cron/cron-job.test.ts) shows the wrapper is unit-tested) | — |

Pattern to internalize: **the request path writes the DB and enqueues; workers touch the world.** The user's latency budget is spent on durable state, not on third parties.

## The reliability toolkit, as used here

- **Retries + exponential backoff**: `attempts: 5, backoff: {type: "exponential", delay: 3000}` on the sync, integration, replication and webhook producers (not on the email job). Retries only help with *transient* faults; a 400 from GitHub will fail five times identically — which is why failures escalate to email (when SMTP is configured).
- **Idempotency** (safe to apply twice): required because BullMQ is at-least-once. `$getJobKey` ([secret-queue.ts:264-271](../../backend/src/services/secret/secret-queue.ts), used at 638) appends `Math.floor(Date.now()/3000)`, so it collapses duplicates only inside a 3-second bucket. It is a debounce, not an identity key. Handlers should also be *logically* idempotent — syncing the current state (not a delta) is naturally so: pushing the full current secret set twice converges.
- **Recursion guard**: secret imports and replication can trigger syncs of other paths, which trigger more syncs. `_deDupeQueue`, `_deDupeReplicationQueue` and `_depth` travel *inside the job payload* and stop the chain at `MAX_SYNC_SECRET_DEPTH = 5` ([secret-queue.ts:138](../../backend/src/services/secret/secret-queue.ts), [secret-queue.ts:613-625](../../backend/src/services/secret/secret-queue.ts)).
- **Timeouts**: any outbound HTTP without a timeout is a worker leak. `triggerWebhookRequest` ([webhook-fns.ts:38-63](../../backend/src/services/webhook/webhook-fns.ts)) sets both `timeout` and `AbortSignal.timeout` to `WEBHOOK_TRIGGER_TIMEOUT = 15 * 1000` (line 20), plus `maxRedirects: 0`.
- **Defaults hidden in the queue wrapper**: [queue-service.ts:703-716](../../backend/src/queue/queue-service.ts) defaults every job to `removeOnFail: true, removeOnComplete: true`. Failed jobs therefore vanish from Redis unless a caller overrides that (the webhook job keeps 5 with `removeOnFail: { count: 5 }`). It calls `q?.add(...)`, so enqueueing to a queue name missing from `queueContainer` is a **silent no-op**, not an error.
- **Failure visibility**: the failed-sync email job is the humble version of alerting: *someone finds out.* A senior asks of every async path, "who notices when this silently fails, and how fast?"
- **Locks/coordination**: Redis-backed keystore provides distributed locks ([backend/src/keystore/](../../backend/src/keystore/)) for work that must not run concurrently across instances.

## Risky-place checklist (flag these in review)

- Side effect *before* the DB commit → effect fires, transaction rolls back, world and DB disagree. When reviewing, check ordering: are jobs enqueued after the transaction commits? (The create-secret path enqueues after the write — verify the transaction boundary each time; labeled **investigate** per call site.)
- Side effect inside a loop without concurrency limits → self-inflicted DoS on a partner API.
- Enqueue failure unhandled → user saw success, sync never scheduled. What happens here if Redis is down at enqueue time? `queueService.queue` ([queue-service.ts:703-716](../../backend/src/queue/queue-service.ts)) has no try/catch, so a failing `add` rejects into whoever awaited `syncSecrets`. Whether that becomes a 500 *after* the secret already committed depends on each call site (**investigate** per caller).
- Missing the outbox pattern: this repo does *not* use a transactional outbox (job enqueue is a separate Redis write, not part of the DB transaction) — meaning "DB committed but job lost" is possible in a crash window. Small blast radius here because syncs also run on schedules/retries, but know the term: **outbox** = write the "event to publish" into the DB in the same transaction, publish from a relay. This is a favorite senior interview topic; this repo is your concrete example of the tradeoff of *not* having one.

## Fake-code contrast

```ts
// Illustrative fake code: not from this repo.
// BAD: side effect in-request, unreliable, slow, unordered with the tx
await db.transaction(async (tx) => {
  await secretDAL.create(data, tx);
  await fetch(webhookUrl, { method: "POST", body: ... }); // partner outage = user's save fails
});

// BETTER (this repo's shape): commit, then enqueue retryable work
await db.transaction(async (tx) => { await secretDAL.create(data, tx); });
await queue.enqueue("SecretWebhook", { projectId, env, path }, { attempts: 5, backoff: exp });
```

## Drills

1. Trace one secret update through every queue it fans into; draw the tree of jobs with their retry configs.
2. Open [webhook-fns.ts:38-64](../../backend/src/services/webhook/webhook-fns.ts) and answer: what timeout, what counts as failure, what's recorded on failure?
   **Check:** 15 s (line 20) enforced twice (axios `timeout` and `AbortSignal`), and redirects are failures because `maxRedirects: 0`. For "what's recorded", follow `fnTriggerWebhook` (285+) to where it writes the webhook's last-run status. If you can't find a write, that absence is itself the finding.
3. Design (paper) the outbox version of `syncSecrets`: which table, which columns, what the relay does, what new failure modes appear (relay lag, poison messages).

Self-grade — Basic: drew the fan-out. Solid: correct retry/idempotency story incl. `jobId` semantics. Strong: articulated the missing-outbox tradeoff and its crash window unprompted.

Interview angle: "How would you make X reliable?" — the answer template is exactly this page: durable state first, queue with retries/backoff, idempotent handlers, dedupe keys, visibility on failure, outbox if you need atomicity. Cross-linked in [08-interview-prep/04](../08-interview-prep/04-system-design-from-this-repo.md).

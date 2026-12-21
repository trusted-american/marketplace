## Retries and idempotency

### Delivery guarantees (Cloud Functions v2)

- Event-driven functions are delivered **at least once**: any trigger may run twice for one
  write, with or without `retry: true`.
- Without `retry: true`, a thrown error is logged and the event is dropped.
- With `retry: true`, a thrown error is redelivered with backoff for up to 7 days — so a
  permanent failure (bad input) must **return**, not throw, or it retries forever.
- Scheduled jobs retry only if `retryCount` is set. HTTPS and callables never retry; the caller
  does.

### The four `retry: true` triggers

| Trigger | Why it retries |
|---------|----------------|
| `firestore/enrollment-log-row-files/write.ts` `setHasFile` | Recomputes `hasFile` on before/after rows; invalid refs are dropped silently because throwing would retry forever |
| `firestore/enrollment-log-rows/delete.ts` `cascadeDelete` | Deletes matched PDFs (Storage bytes, then docs) in pages; rethrows so the platform retries |
| `firestore/enrollment-logs/delete.ts` `cascadeDelete` | Clears files then rows of a deleted log; idempotent |
| `firestore/tma-referrals/write.ts` `setTmaReferralTargets` | A dropped run would leave a revoked referral target authorized; recomputes from the collection inside a transaction rather than `arrayUnion`/`arrayRemove` |

Copy their shape: recompute from source of truth, make the write idempotent, rethrow only
transient failures after `captureException`.

### Idempotency tools A3 uses

**`claimSend` — one send per document** (`functions/src/utils/claim-send.ts`). A transaction
moves the doc from a sendable status to `sending` and returns `true` only for the invocation
that won:

```ts
import claimSend from '../../utils/claim-send.js';

if (message?.status !== 'scheduled') {
  return;
}
// validate first: a doc with nothing to send must stay `scheduled`, not strand in `sending`
if (!subject || !body) {
  return;
}
if (!(await claimSend(after.ref, 'scheduled'))) {
  return; // another delivery already claimed it
}
try {
  await sendEmail({ /* … */ });
} catch (error) {
  captureException(error);
  return after.ref.update({ status: 'error' });
}
return after.ref.update({ status: 'completed', sentAt: FieldValue.serverTimestamp(), sentBy: null });
```
Used by `firestore/messages/write.ts` (`publish`, status `scheduled`) and
`firestore/statements/write.ts` (`publish`, status `initiated`). Use it for any trigger that
emails, charges or otherwise has an external side effect keyed to a status field.

**Stripe idempotency keys.** Money movement passes a deterministic key so a redelivered
webhook can't pay twice, e.g. in `https/stripe/events.ts`:
`stripe.transfers.create({ … }, { idempotencyKey: \`transfer_${invoice.id}\` })` and
`` `transfer_${invoice.id}_referrer` `` for the referral slice. Stripe keeps keys ~24h while it
retries webhooks for days, so `events.ts` also records each paid invoice in
`stripePayoutAlerts/{invoiceId}` and returns early when a `transfer` is already recorded — read
it before touching payouts (see the `stripe` skill).

**Status-guarded early returns.** Most triggers start with "is there anything to do?"
(`status !== 'scheduled'`, unchanged fields, `!after.exists`) so a duplicate or self-caused
re-fire exits immediately. Compare Firestore values with `utils/deep-equal.ts` (Timestamps by
value, references by path) — `===` on two snapshots is always false.

**Recompute, don't increment.** Denormalized flags (`setHasIssues`, `setHasNotes`,
`setHasFinalFile`, `setCoverageConflict`) query the current children and write the result, so
running twice gives the same answer. Avoid `FieldValue.increment` / `arrayUnion` in triggers.

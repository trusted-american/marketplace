## Backend — @sentry/node 9 in Cloud Functions

### Initialization (`functions/src/index.ts`)

All functions share one module scope, so Sentry is initialized once at the top of the entry
file, right after `initializeApp()`:

```ts
import { init } from '@sentry/node';
import { initializeApp } from 'firebase-admin/app';

initializeApp();

const environment =
  process.env.FUNCTIONS_EMULATOR !== 'true' ? 'production' : 'development';

init({
  dsn: process.env.SENTRY_DSN!,
  enabled: 'production' === environment,
  environment,
  maxValueLength: 500, // to fit firestore create index link
});
```

`SENTRY_DSN` is read from `functions/.env`. Don't add a second `init` in a function file.
The mocha suite (`functions/src/tests/index.ts`) imports function modules directly and never
loads `src/index.ts`, so Sentry is not initialized in tests and `captureException` does nothing
there.

### User scope

`createHttpApp()` (`functions/src/utils/create-http-app.ts`) sets the Sentry user after it
verifies the Bearer token and loads `users/{uid}`:

```ts
const { id, email } = res.locals.authUser;
const scope = getCurrentScope();
scope.setUser({ id, email });
```

Its auth middleware also calls `captureException(error)` when token verification throws,
then answers `401`. Callables (`onCall`) and triggers don't set a user.

### Capture patterns

**`createHttpApp` route** — capture, then send a status. Keep every awaited call inside the
`try`: Express 5 forwards an uncaught rejection to its default handler as a bare 500 and
nothing reaches Sentry (see the comment in `functions/src/https/stripe/balance-transactions.ts`).

```ts
try {
  const customer = await stripe.customers.retrieve(id);
  res.send(customer);
} catch (error) {
  captureException(error);
  res.sendStatus(HttpStatus.NOT_FOUND);
}
```

**`onCall` callable** — let your own `HttpsError`s through untouched; capture anything else
and convert it (real, `functions/src/https/purls/get.ts`):

```ts
} catch (error) {
  if (error instanceof HttpsError) {
    throw error;
  }
  captureException(error);
  throw new HttpsError('internal', 'Unable to initialize payment');
}
```

**Firestore trigger / schedule** — capture and decide whether to swallow or rethrow. Most
triggers don't set `retry: true`, so a thrown error is simply lost after it is logged; capture
it first. `functions/src/firestore/messages/write.ts` captures a Mailgun failure and writes
`status: 'error'` to the document instead of throwing. Errors built from context carry
`tags`/`extra`:

```ts
captureException(
  new Error(`TMA enrollment ${after.id} missing stripeSubscription`),
  { tags: zohoTags, extra: { enrollmentId: after.id } },
);
```

(`functions/src/firestore/enrollments/write.ts`, which also logs through
`firebase-functions/logger`. Use `logger` for diagnostics and Sentry for things a person must
look at.)

### TMA audit trail (`functions/src/utils/tma-audit.ts`)

Sentry is the audit log for TMA membership billing. `recordTmaEvent(level, title, body,
context)` uses `withScope` to set the level, a `tma.event` tag, a `['tma', title]`
fingerprint (one Sentry issue per event title), and a `tma` context holding only the ids
that were passed (`clientId`, `enrollmentId`, `userId`, `subscriptionId`, `invoiceId`,
`customerId`, `accountId`, `transferId`). It then calls `captureMessage`. Level is `'info'`
for routine lifecycle events and `'error'` for anything someone must follow up on.

Callers: `functions/src/https/stripe/events.ts` (through the exported `tmaAudit.record`
wrapper so tests can stub it) and `functions/src/https/stripe/commissions.ts`. Use
`recordTmaEvent` for new membership/commission/transfer events instead of building your own
scope.

### API used in `functions/src`

`init`, `captureException`, `captureMessage`, `withScope`, `getCurrentScope`. Nothing calls
`flush`, `setupExpressErrorHandler`, or the tracing APIs.

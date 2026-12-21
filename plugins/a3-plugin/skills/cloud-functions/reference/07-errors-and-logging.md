## Errors and logging

Sentry (`@sentry/node` 9) is initialized once in `functions/src/index.ts` and enabled only
outside the emulator. Report unexpected failures with the named import
`captureException` — never `import * as Sentry` — then respond in the way the function kind
expects. Details: the `sentry` skill.

### Per function kind

| Kind | Expected failure | Unexpected failure |
|------|------------------|--------------------|
| `onCall` | `throw new HttpsError(code, message)` — `'unauthenticated'`, `'permission-denied'`, `'invalid-argument'`, `'not-found'`, `'failed-precondition'`, `'already-exists'` | `captureException(error)` then `throw new HttpsError('internal', '<safe message>')` (never leak raw errors) |
| `createHttpApp` route | `res.sendStatus(HttpStatus.FORBIDDEN)` / `NOT_ACCEPTABLE` / `NOT_FOUND` and `return` | `captureException(error); res.sendStatus(HttpStatus.INTERNAL_SERVER_ERROR)` (some Stripe routes use `BAD_REQUEST`/`NOT_FOUND` for SDK errors) |
| Raw webhook | `res.sendStatus(HttpStatus.NOT_ACCEPTABLE)` for a malformed body (Mailgun); Stripe answers a missing/bad signature with `BAD_REQUEST` | `captureException` then `INTERNAL_SERVER_ERROR` — the sender redelivers, so the handler must be idempotent (`stripeEvents` does this around `dispatch(event)`) |
| Firestore trigger (no retry) | `return` early | `captureException(error)`; write an `error` status if the doc has one (`messages/write.ts`); throwing just drops the event |
| Firestore trigger (`retry: true`) | `return` (throwing retries forever) | `captureException(error); throw error;` so the platform redelivers |
| `onSchedule` | `return` | `captureException`/`logger.error`; throwing marks the run failed (retried only with `retryCount`) |
| Identity blocking | `throw new HttpsError('permission-denied', …)` blocks the sign-up/sign-in | — |

`HttpStatus` is the enum in `functions/src/utils/http-status.ts`
(`import HttpStatus from '../../utils/http-status.js'`). `HttpsError` comes from
`firebase-functions/v2/https`.

Callable pattern (condensed from `reconcileExistingAccount` in `https/users/register.ts`):

```ts
} catch (error) {
  if (error instanceof FirebaseAuthError) {
    if (error.code === 'auth/email-already-exists') {
      throw new HttpsError('invalid-argument', 'Email is already in use');
    }
  }
  captureException(error, { tags: { flow: 'admin-register' }, extra: { uid: id } });
  throw new HttpsError('internal', 'Could not connect to Firebase');
}
```

### Logging

Use the structured logger from firebase-functions; its second argument becomes searchable
`jsonPayload` fields in Cloud Logging:

```ts
import * as logger from 'firebase-functions/logger';

logger.info('refreshed license statuses', result);
logger.error('[zoho] ZOHO_TMA_LIST / ZOHO_TMA missing — refusing to call', { ...context, env: envAudit() });
```

- There are no `logInfo`/`logError` wrappers in A3. Some older files use `console.*`, which
  still reaches Cloud Logging; prefer `logger` in new code. (Two callables import
  `{ logger } from 'firebase-functions'` — same API.)
- Prefix messages with a module tag (`[zoho]`, `[zoho-sync]`) and pass correlation ids
  (enrollment id, subscription id) in the payload; Firestore triggers have no request scope.
- Never log secrets or full third-party bodies. `utils/zoho.ts` masks values (`mask()`) and
  truncates bodies (`MAX_LOGGED_BODY`).
- Logging is not alerting: anything a human must act on goes to Sentry (`captureException`),
  and the TMA membership/payout domain records its lifecycle with `recordTmaEvent(level, title,
  body, context)` (`utils/tma-audit.ts`: a fingerprinted Sentry `captureMessage` — Sentry *is*
  that audit trail), often alongside an admin notification.

## Testing functions

**Never run these locally** (plugin policy). CI runs them on every non-draft PR in the
`Test (Functions)` job via the root script
`pnpm test:functions` = `firebase emulators:exec --project demo-project --import=./emulator-data … "cd functions && pnpm test"`,
where `functions` `test` = `tsc && mocha "lib/tests"`. Your job is to write the test correctly
and register it.

### Harness

- **mocha** (`describe`/`it`, `this.timeout(…)` with `function () {}` callbacks) +
  **`node:assert/strict`** — not Jest, not chai, no supertest.
- **firebase-functions-test** in online-against-emulator mode: `const { wrap } = test();`
- Data lives in the emulators seeded from `emulator-data/` (Auth 9099, Firestore 8080), project
  `demo-project`. Create your own docs with `uniq(...)` ids; don't depend on counts.
- Location mirrors the source: `functions/src/tests/<kind>/<dir>/<file>-test.ts`, describe name
  like `'Https | users/check-email'` or `'Firestore | notifications/create | notifyChannels'`.
- **Registration is manual.** Add `import './<kind>/<dir>/<file>-test.js';` to
  `functions/src/tests/index.ts`, which also loads `dotenv/config`, points Auth/Firestore at the
  emulator, sets `ALGOLIA_PREFIX = 'dev_'`, and calls `initializeApp({ projectId: 'demo-project' })`.
  An unregistered file never runs.

### Helpers in `functions/src/tests/utils/`

| File | Exports | Use |
|------|---------|-----|
| `stub.ts` | `stub(obj, key, replacement)` → restore fn; `uniq(prefix)` | Swap a method (e.g. `getMessaging().send`) for a test; unique ids |
| `mailgun-stub.ts` | `stubMailgun(onSend?)` → sent mail list + restore | Capture `sendEmail` output without network (ESM bindings are read-only, so it patches `Mailgun.prototype.client`) |
| `http-app.ts` | `serve(fn)`, `call(url, { method, token, body })`, `seedCaller({ stripeAccount, permission })`, `removeCallers()` | Serve an `onRequest`/`createHttpApp` function on a local port and call it with a signed-in user's ID token |

### Callable

```ts
import test from 'firebase-functions-test';
import type { Request } from 'firebase-functions/v2/https';
import assert from 'node:assert/strict';
import https_users_check_email from '../../../https/users/check-email.js';

const { wrap } = test();
// SEEDED_USER_ID / SEEDED_USER_EMAIL: a user that exists in emulator-data — the real test
// uses literal ids from the seed data; reuse those rather than inventing new ones.

describe('Https | users/check-email', () => {
  it('works', async () => {
    const wrapped = wrap(https_users_check_email);
    const result = await wrapped({
      data: { id: SEEDED_USER_ID, email: SEEDED_USER_EMAIL },
      auth: { uid: SEEDED_USER_ID, token: { /* DecodedIdToken fields */ }, rawToken: '' },
      rawRequest: {} as Request,
      acceptsStreaming: false,
    });
    assert.deepEqual(result, { isRegistered: false });
  });
});
```
(`functions/src/tests/https/users/check-email-test.ts` spells out the full token object.) When
the callable exports `run(uid, data)`, call it directly instead of building an event:
`await assert.rejects(() => run(stranger, { formId }), /Forbidden/);`
(`tests/https/client-form-recipients/list-test.ts`).

### Firestore trigger

Write the document to the emulator, then invoke the wrapped trigger with its snapshot:

```ts
import { notifyChannels } from '../../../firestore/notifications/create.js';
const { wrap } = test();

const fire = async (ref: DocumentReference) => {
  const wrapped = wrap(notifyChannels);
  await wrapped({ document: ref.path, data: await ref.get() } as unknown as Parameters<typeof wrapped>[0]);
};
```
For `onDocumentUpdated`/`Written`, the existing tests pass plain `before`/`after` objects and
let firebase-functions-test build the snapshots:

```ts
const wrapped = wrap(createEvent); // firestore/users/update.js
await wrapped({
  data: {
    before: { businessName: 'Business Name' },
    after: {
      businessName: 'Business Name 1',
      modifiedBy: getFirestore().collection('users').doc(SEEDED_USER_ID),
    },
  },
});
```
Add `params: { enrollment: 'enr_…' }` when the handler reads `event.params`
(`tests/firestore/enrollments/write-test.ts`). Assert on documents read back from the emulator.

### `createHttpApp` / `onRequest`

```ts
import https_stripe_balances from '../../../https/stripe/balances.js';
import { call, removeCallers, seedCaller, serve } from '../../utils/http-app.js';

before(async () => {
  served = await serve(https_stripe_balances);
  [agent, otherAgent] = await Promise.all([
    seedCaller({ stripeAccount: uniq('acct_agent') }),
    seedCaller({ stripeAccount: uniq('acct_other') }),
  ]);
});
after(async () => {
  await served.close();
  await removeCallers();
});

it("refuses an agent reading another agent's balance", async () => {
  const status = await call(`${served.url}/0?userId=${encodeURIComponent(otherAgent.id)}`, {
    token: agent.token,
  });
  assert.equal(status, HttpStatus.FORBIDDEN);
});
```

### Scheduled jobs and utils

Test the exported worker rather than the schedule wrapper — e.g.
`tests/pubsub/refresh-license-statuses-test.ts` calls `refreshLicenseStatuses()` from
`utils/license-status.ts`. Pure helpers get plain unit tests in `tests/utils/*-test.ts`.

### Firestore rules tests (also in this suite)

`functions/src/tests/rules/*-test.ts` run the real repo-root `firestore.rules` with
`@firebase/rules-unit-testing` under the separate project id **`demo-rules`**
(`tests/rules/setup.ts`: `rulesEnv()`, `seedUser`, `as(uid)`, `anonymous()`, `baseCreate`,
`baseUpdate`, `storedBase`, then `assertSucceeds`/`assertFails`). Add one when a function
change depends on a rules change. They're registered in `tests/index.ts` like everything else.

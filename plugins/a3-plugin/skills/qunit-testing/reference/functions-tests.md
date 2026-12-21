# Cloud Functions tests (`functions/src/tests/`)

Runner: `pnpm test:functions` at the repo root =
`firebase emulators:exec --project demo-project --import=./emulator-data … "cd functions && pnpm test"`,
and `functions`' `test` script is `tsc && mocha "lib/tests"`. CI runs it as the **Test (Functions)** job
(no app build). Never run it locally — write the test, open a ready-for-review PR, read the job.

## Layout

| Dir | Tests | `describe` naming |
|---|---|---|
| `firestore/<collection>/<create\|update\|write>-test.ts` | Firestore triggers | `'Firestore \| notifications/create \| notifyChannels'` |
| `https/<area>/<name>-test.ts` | `onCall` / `onRequest` functions | `'Https \| users/check-email'` |
| `pubsub/<name>-test.ts` | scheduled functions | `'PubSub \| email-expiring-credentials \| sendReminder'` |
| `rules/<collection>-test.ts` | `firestore.rules` | `'Rules \| groups'` |
| `utils/<name>-test.ts` | pure helpers in `functions/src/utils` | `'Utils \| license-status \| makeStatus'` |
| `utils/stub.ts`, `utils/mailgun-stub.ts`, `utils/http-app.ts`, `rules/setup.ts` | shared test helpers | — |

Style: mocha `describe`/`it` (`before`/`afterEach`, `this.timeout(20000)` for slow emulator work),
assertions from `node:assert/strict`, ESM imports with `.js` suffixes
(`import { notifyChannels } from '../../../firestore/notifications/create.js'`).

## Registration — required

Mocha is pointed at `lib/tests`, whose only entry is the compiled `index.ts`. **A test file runs only if
`functions/src/tests/index.ts` imports it**, in its section, with the `.js` extension:

```ts
import './firestore/notifications/create-test.js';
import './rules/groups-test.js';
import './utils/timestamp-test.js';
```

`index.ts` also loads `dotenv/config` (values from `functions/.env` — never copy them into tests or docs),
points the Admin SDK at the Auth (`127.0.0.1:9099`) and Firestore (`localhost:8080`) emulators, and calls
`initializeApp({ projectId: 'demo-project' })` and `test({ projectId: 'demo-project' })`.

## Triggers: `wrap()` from firebase-functions-test

`functions/src/tests/firestore/ticket-messages/create-test.ts` — the wrapped `onDocumentCreated` handler
takes `{ data }` (for `onDocumentUpdated`/`Written`, `data` is `{ before, after }`):

```ts
import { getFirestore, type Timestamp } from 'firebase-admin/firestore';
import test from 'firebase-functions-test';
import assert from 'node:assert/strict';
import { setLastMessage } from '../../../firestore/ticket-messages/create.js';
import TicketModel from '../../../models/ticket.js';
import converter from '../../../utils/converter.js';

const { wrap } = test();

describe('Firestore | ticket-messages/create | setLastMessageCreatedAt', function () {
  it('works', async function () {
    const wrapped = wrap(setLastMessage);

    const snapshot = {
      data: {
        createdAt: new Date(2022, 0, 1),
        ticket: getFirestore().collection('tickets').doc('tic_BLiz500AcPsTD9JbLlfg'),
        content: '',
      },
    };

    await wrapped({ ...snapshot });

    const ticketDoc = await getFirestore()
      .collection('tickets')
      .withConverter(converter(TicketModel))
      .doc('tic_BLiz500AcPsTD9JbLlfg')
      .get();
    const ticket = ticketDoc.data();

    assert.strictEqual(
      (ticket?._lastMessage.createdAt as Timestamp).toDate().getTime(),
      snapshot.data.createdAt.getTime(),
    );
  });
});
```

That test reads a document that exists in `emulator-data`. For new fixtures, seed with the Admin SDK under
unique ids (`uniq(prefix)` from `utils/stub.ts`, as `firestore/notifications/create-test.ts` does) so tests
never collide with seeded data or each other. `stub(object, key, replacement)` returns a `restore`
function — call it in `afterEach`.

## Callables: wrap with a full `CallableRequest`

`functions/src/tests/https/users/check-email-test.ts`:

```ts
import test from 'firebase-functions-test';
import type { Request } from 'firebase-functions/v2/https';
import assert from 'node:assert/strict';
import https_users_check_email from '../../../https/users/check-email.js';

const { wrap } = test();

describe('Https | users/check-email', () => {
  it('works', async () => {
    const wrapped = wrap(https_users_check_email);

    const result = await wrapped({
      data: { id: 'vm6m0jmF9ZzseFgXi6rleFGvDfco', email: 'cfries@taia.us' },
      auth: {
        uid: 'vm6m0jmF9ZzseFgXi6rleFGvDfco',
        token: { aud: '', auth_time: 0, exp: 0, firebase: { identities: {}, sign_in_provider: '' }, iat: 0, iss: '', sub: '', uid: '' },
        rawToken: '',
      },
      rawRequest: {} as Request,
      acceptsStreaming: false,
    });

    assert.deepEqual(result, { isRegistered: false });
  });
});
```

`onRequest` / `createHttpApp` endpoints are served on a local port instead: `serve(fn)`, `call(...)`,
`seedCaller(...)` (users doc + Auth emulator account + ID token) and `removeCallers()` from
`utils/http-app.ts` — see `https/stripe/balances-test.ts`.

## Rules: `rulesEnv` on project `demo-rules`

`functions/src/tests/rules/setup.ts` loads the real `firestore.rules` into
`@firebase/rules-unit-testing` under `PROJECT_ID = 'demo-rules'`, so rules tests never touch the seeded
`demo-project` data. Helpers: `rulesEnv()`, `seed(fn)` (rules disabled), `seedUser(uid, { permission, isEnabled, agency, status })`,
`as(uid)` / `anonymous()` (a Firestore subject to the rules), `uniq(prefix)`, and the base-field builders
`baseCreate(db, uid)`, `baseCreateAnonymous()`, `baseUpdate(db, uid)`, `storedBase(db, uid)`.

`functions/src/tests/rules/client-merges-test.ts` (condensed):

```ts
import { assertFails, assertSucceeds } from '@firebase/rules-unit-testing';
import { doc, getDoc, setDoc } from 'firebase/firestore';
import { as, baseCreate, seed, seedUser, uniq } from './setup.js';

describe('Rules | clientMerges', function () {
  this.timeout(30_000);

  const seedMerge = async (id: string, uid: string) => {
    await seed(async (db) => {
      await setDoc(doc(db, 'clientMerges', id), {
        target: doc(db, 'clients', 'target'),
        sourceIds: ['source'],
        isReverted: false,
        ...baseCreate(db, uid),
      });
    });
  };

  it('lets an admin who can read contacts read it', async function () {
    const uid = uniq('admin');
    await seedUser(uid, { permission: { isAdmin: true, canReadClient: true } });
    const id = uniq('merge');
    await seedMerge(id, uid);

    await assertSucceeds(getDoc(doc(await as(uid), 'clientMerges', id)));
  });

  it('hides it from an admin without contact access, and from agents', async function () {
    const admin = uniq('admin');
    await seedUser(admin, { permission: { isAdmin: true } });
    const agent = uniq('agent');
    await seedUser(agent);
    const id = uniq('merge');
    await seedMerge(id, admin);

    await assertFails(getDoc(doc(await as(admin), 'clientMerges', id)));
    await assertFails(getDoc(doc(await as(agent), 'clientMerges', id)));
  });
});
```

Cover allowed and denied for each persona the rule distinguishes (admin with/without the permission
flag, owner, unrelated user, anonymous). See `firestore-rules` for the helpers being tested.

## Email: stub Mailgun

Triggers call `sendEmail` directly, so `utils/mailgun-stub.ts` replaces the Mailgun client factory:

```ts
import { type SentMail, stubMailgun } from '../../utils/mailgun-stub.js';

let sent: SentMail[];
let restore: () => void;

beforeEach(function () {
  ({ sent, restore } = stubMailgun());      // pass (mail) => { throw … } to simulate a failure
});
afterEach(function () {
  restore();
});
// assert on sent[0].to / .subject / .html
```

Used by `firestore/messages/write-test.ts`, `firestore/statements/write-test.ts`,
`pubsub/email-expiring-credentials-test.ts`.

## Checklist

- [ ] File under the matching dir, `describe('<Kind> | <path> | <export>')`
- [ ] Imported from `functions/src/tests/index.ts` with a `.js` suffix
- [ ] Unique ids via `uniq`; stubs restored and seeded docs removed
- [ ] Rules tests use `rules/setup.ts` (never the `demo-project` data)
- [ ] No secrets or real API calls; network services stubbed

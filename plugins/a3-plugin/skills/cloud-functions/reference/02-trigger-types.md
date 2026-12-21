## Trigger types A3 uses (firebase-functions 6.x, v2)

A3 uses only the kinds below. There are no Storage, Pub/Sub-topic, Task Queue, Eventarc,
Remote Config or Test Lab triggers — don't introduce one without a reason the reviewer will
accept. Import paths are the v2 subpaths (`firebase-functions/v2/...`).

### Firestore — `firebase-functions/v2/firestore`

Option 1: path string. Option 2: options object with `document` plus runtime options.

```ts
import { type DocumentSnapshot, type QueryDocumentSnapshot } from 'firebase-admin/firestore';
import {
  type Change,
  onDocumentCreated,
  onDocumentDeleted,
  onDocumentUpdated,
  onDocumentWritten,
} from 'firebase-functions/v2/firestore';
import type UserModel from '../../models/user.js';

// create — data: QueryDocumentSnapshot | undefined
export const createStripeCustomer = onDocumentCreated('users/{user}', async ({ data }) => {
  const doc = data as QueryDocumentSnapshot<UserModel, UserModel> | undefined;
  if (!doc) {
    return;
  }
  // ...
});

// update — data: Change<QueryDocumentSnapshot> | undefined
export const createEvent = onDocumentUpdated('clients/{client}', async ({ data }) => {
  const { before, after } = data as Change<QueryDocumentSnapshot<ClientModel, ClientModel>>;
  // ...
});

// write (create | update | delete) — data: Change<DocumentSnapshot> | undefined
export const updateSearchCache = onDocumentWritten('clients/{client}', ({ data }) =>
  updateIndex('clients', data),
);

// delete, with options — event.data is the deleted QueryDocumentSnapshot
export const cascadeDelete = onDocumentDeleted(
  { document: 'enrollmentLogRows/{enrollmentLogRow}', retry: true },
  async (event) => {
    const rowRef = event.data?.ref;
    if (!rowRef) {
      return;
    }
    // ...
  },
);
```

- Wildcards are the singular of the collection (`'clients/{client}'`); read them from
  `event.params.client`.
- `onDocumentWritten` is the common choice: it sees create, update and delete, so check
  `before.exists` / `after.exists` yourself.
- A trigger that writes the document it listens to re-fires. Guard with a no-change check
  (`utils/deep-equal.ts` or comparing fields) before writing — see `firestore/clients/write.ts`
  `normalizeFields`.
- A3 collections are flat top-level camelCase collections; there are no subcollection triggers.

### Callable — `onCall` (`firebase-functions/v2/https`)

The default for new request/response work.

```ts
import { getFirestore } from 'firebase-admin/firestore';
import { HttpsError, onCall } from 'firebase-functions/v2/https';
import UserModel from '../../models/user.js';
import converter from '../../utils/converter.js';

export default onCall<unknown, Promise<{ password: string }>>(async (request) => {
  if (!request.auth?.uid) {
    throw new HttpsError('unauthenticated', 'Unauthorized');
  }
  const userDoc = await getFirestore()
    .collection('users')
    .withConverter(converter(UserModel))
    .doc(request.auth.uid)
    .get();
  if (!userDoc.data()?.permission.isAdmin) {
    throw new HttpsError('permission-denied', 'Forbidden');
  }
  // ...
  return { password };
});
```
(`functions/src/https/users/generate-password.ts`.) Options go first:
`onCall<Body, Promise<Result>>({ cors: true }, handler)` — many recent callables pass
`{ cors: true }`; heavy ones add `memory`/`timeoutSeconds`. `request.data` is untrusted:
validate types before use (`https/users/check-email.ts`). Unauthenticated callables exist on
purpose for link-token flows (`client-form-recipients/get.ts`, `purls/get.ts`,
`groups/form-employer.ts`) — the token is the credential.

Testable shape used by about half the callables (`clients/merge.ts`, `tma-memberships/*`,
`groups/*`, `client-form-recipients/*`): export the logic as `run` and keep the default thin.

```ts
export const run = async (uid: string | undefined, data: AgentBody): Promise<{ url: string }> => {
  if (!uid) {
    throw new HttpsError('unauthenticated', 'Unauthorized');
  }
  // ...
};

export default onCall<AgentBody, Promise<{ url: string }>>({ cors: true }, (request) =>
  run(request.auth?.uid, request.data),
);
```
(`https/tma-memberships/agent-checkout.ts`; tests import `run`. Only the default export is
registered in `index.ts`.)

Frontend: `httpsCallable<Req, Res>(getFunctions(), 'https_users_generate_password')()` from
`firebase/functions`; the result is in `.data`. Services that call several wrap it once:
`private call<Req, Res>(name: string) { return httpsCallable<Req, Res>(getFunctions(), name); }`
(`app/services/tma-groups.ts`).

### HTTP — `onRequest`

Two shapes:
- **REST app** for Ember Data adapters: `const app = createHttpApp(); app.get<…>('/:id', …);
  export default onRequest(RUNTIME_OPTS, app);` — see the `express-http` skill.
- **Raw webhook** receivers: `export default onRequest(async (req, res) => { … })` —
  `https/stripe/events.ts` (verifies `stripe.webhooks.constructEvent(req.rawBody, signature,
  secret)`), `https/mailgun/events.ts` and `https/pandadoc/notify.ts` (their verification is a
  maintainer decision, #2325 — don't change it as a drive-by).

### Scheduled — `onSchedule` (`firebase-functions/v2/scheduler`)

```ts
import * as logger from 'firebase-functions/logger';
import { onSchedule } from 'firebase-functions/v2/scheduler';

export const refreshStatuses = onSchedule(
  { schedule: 'every day 00:15', timeZone: 'America/Los_Angeles', timeoutSeconds: 540 },
  async () => {
    const result = await refreshLicenseStatuses();
    logger.info('refreshed license statuses', result);
  },
);
```
All six jobs in `functions/src/pubsub/` use `timeZone: 'America/Los_Angeles'`.
`send-client-form-recipients.ts` runs `every 5 minutes` with `maxInstances: 1` so runs don't
overlap; `backup-firestore.ts` sets `retryCount: 2`.

### Identity blocking — `firebase-functions/v2/identity`

```ts
import { HttpsError } from 'firebase-functions/v2/https';
import { type BlockingOptions, beforeUserCreated } from 'firebase-functions/v2/identity';

const RUNTIME_OPTS: BlockingOptions = { timeoutSeconds: 30 };

export const blockSelfSignUp = beforeUserCreated(RUNTIME_OPTS, () => {
  throw new HttpsError('permission-denied', 'Registration is disabled. …');
});
```
`auth/before-user-created.ts` blocks every client-SDK sign-up; accounts are created by an admin
through `https_users_register` (Admin SDK `createUser`, which blocking functions don't see). Do
not soften this. `auth/before-user-signed-in.ts` (`trackSession`) records `sessions`.

### Realtime Database — `firebase-functions/v2/database`

```ts
import { onValueWritten } from 'firebase-functions/v2/database';

export const onUserStatusChanged = onValueWritten('/status/{uid}', async ({ data, params }) => {
  // mirrors RTDB presence into Firestore `status/{uid}`
});
```
(`database/status/write.ts` — the only RTDB trigger.)

---
name: cloud-function
description: Templates for A3 Cloud Functions — Firestore triggers, onCall callables, createHttpApp REST apps, onSchedule jobs, their index.ts registration, and mocha tests
---

# Cloud Function Templates

Before using a template, open the closest real file and match it (paths below). Every relative
import ends in `.js` (Node 22 ESM, NodeNext). Read and write Firestore through
`.withConverter(converter(<Model>))` with a model from `functions/src/models/`.

## Variables

- `{{dir}}` — kebab-case directory = kebab form of the collection (`enrollment-notes`)
- `{{dir_snake}}` — same with `_` (`enrollment_notes`)
- `{{collection}}` — camelCase collection (`enrollmentNotes`)
- `{{wildcard}}` — singular camelCase wildcard (`enrollmentNote`)
- `{{Model}}` / `{{model-file}}` — backend model class and its file (`EnrollmentNoteModel`, `enrollment-note`)
- `{{model-name}}` — Ember model name served by a REST app (`pandadoc/document`)
- `{{area}}` / `{{action}}` — callable folder and kebab file name (`clients` / `send-email`)
- `{{area_snake}}` / `{{action_snake}}` — the same with `_`
- `{{exportName}}` — trigger export (`setHasNotes`, `updateSearchCache`, `createEvent`, …) or REST export (`pandadocDocuments`)

## Firestore trigger

```ts
// functions/src/firestore/{{dir}}/write.ts   (op file: create | update | write | delete)
// pattern: firestore/enrollment-issues/write.ts, firestore/clients/write.ts
import { captureException } from '@sentry/node';
import { type DocumentSnapshot } from 'firebase-admin/firestore';
import { type Change, onDocumentWritten } from 'firebase-functions/v2/firestore';
import type {{Model}} from '../../models/{{model-file}}.js';

/**
 * <One line: what this keeps true.>
 */
export const {{exportName}} = onDocumentWritten(
  '{{collection}}/{WILDCARD}', // e.g. 'enrollmentNotes/{enrollmentNote}' — the {{wildcard}} in braces
  async ({ data }) => {
    const { before, after } = data as Change<DocumentSnapshot<{{Model}}, {{Model}}>>;
    const previous = before.data();
    const current = after.data();

    // nothing to do? return early — duplicates and self-caused re-fires must exit here
    if (!current || current.someField === previous?.someField) {
      return;
    }

    try {
      // recompute from source of truth and write the result (idempotent)
    } catch (error) {
      captureException(error);
      // without retry: return (and set an `error` status if the doc has one)
      // with { document: '…', retry: true }: rethrow transient errors only
    }
  },
);
```

Audit trail on update: copy `firestore/clients/update.ts` `createEvent` (serialize →
`diff(after, before)` → `deleteUndefinedProperties` → `TRACKED_ATTRIBUTES` → `events`). There is
no `activities` collection. Admin fan-out: copy `firestore/inquiries/create.ts`
`createAdminNotifications`. Outbound email: write a `messages` doc (`createMessage` in
`utils/notifications.ts`) or guard the send with `claimSend` (`utils/claim-send.ts`).

## Callable (`onCall`) — default for new request/response work

```ts
// functions/src/https/{{area}}/{{action}}.ts
// pattern: https/users/check-email.ts, https/tma-memberships/agent-checkout.ts
import { captureException } from '@sentry/node';
import { getFirestore } from 'firebase-admin/firestore';
import { HttpsError, onCall } from 'firebase-functions/v2/https';
import UserModel from '../../models/user.js';
import converter from '../../utils/converter.js';

interface Body {
  id?: unknown;
}

interface Result {
  ok: boolean;
}

export const run = async (uid: string | undefined, data: Body): Promise<Result> => {
  if (!uid) {
    throw new HttpsError('unauthenticated', 'Unauthorized');
  }
  if (typeof data.id !== 'string' || !data.id) {
    throw new HttpsError('invalid-argument', 'id is required');
  }

  const authUser = (
    await getFirestore().collection('users').withConverter(converter(UserModel)).doc(uid).get()
  ).data();
  if (!authUser?.permission.isAdmin) {
    throw new HttpsError('permission-denied', 'Forbidden');
  }

  try {
    // ...
    return { ok: true };
  } catch (error) {
    captureException(error);
    throw new HttpsError('internal', 'Could not complete the request');
  }
};

export default onCall<Body, Promise<Result>>({ cors: true }, (request) =>
  run(request.auth?.uid, request.data),
);
```

Frontend call (model, service or route):

```ts
import { getFunctions, httpsCallable } from 'firebase/functions';

const { data } = await httpsCallable<{ id: string }, { ok: boolean }>(
  getFunctions(),
  'https_{{area_snake}}_{{action_snake}}',
)({ id });
```

## REST app (`createHttpApp`) — only for an Ember Data model

```ts
// functions/src/https/{{area}}/{{action}}.ts   pattern: https/mailgun/domains.ts, https/pandadoc/forms.ts
import { captureException } from '@sentry/node';
import { onRequest } from 'firebase-functions/v2/https';
import type { SingleResourceDoc } from 'jsonapi-typescript';
import { type Locals, createHttpApp } from '../../utils/create-http-app.js';
import HttpStatus from '../../utils/http-status.js';

const app = createHttpApp();

app.get<{ id: string }, SingleResourceDoc<'{{model-name}}', Record<string, unknown>>, unknown, unknown, Locals>(
  '/:id',
  async (req, res) => {
    const { authUser } = res.locals;
    if (!authUser.permission.isAdmin) {
      res.sendStatus(HttpStatus.FORBIDDEN);
      return;
    }
    try {
      const attributes = {}; // fetch from the service
      res.send({ data: { type: '{{model-name}}', id: req.params.id, attributes } });
    } catch (error) {
      captureException(error);
      res.sendStatus(HttpStatus.INTERNAL_SERVER_ERROR);
    }
  },
);

export default onRequest(app);
```

Export name must equal `FirebaseAdapter.pathForType('{{model-name}}')` (`pandadoc/document` →
`pandadocDocuments`). Webhooks are raw `onRequest(async (req, res) => …)` handlers instead;
Stripe's handler verifies its signature with `constructEvent`; leave the Mailgun/PandaDoc handlers'
verification as it is (a maintainer decision, #2325).

## Scheduled job

```ts
// functions/src/pubsub/{{action}}.ts   pattern: pubsub/refresh-license-statuses.ts
import * as logger from 'firebase-functions/logger';
import { onSchedule } from 'firebase-functions/v2/scheduler';

export const {{exportName}} = onSchedule(
  { schedule: 'every day 00:15', timeZone: 'America/Los_Angeles', timeoutSeconds: 540 },
  async () => {
    const result = await doWork(); // keep the worker in utils/ so tests can call it
    logger.info('<what happened>', result);
  },
);
```

## Register in `functions/src/index.ts`

```ts
// trigger group (one deployed function per named export: firestore_{{dir_snake}}_write-{{exportName}})
import * as firestore_{{dir_snake}}_write from './firestore/{{dir}}/write.js';
// callable
import https_{{area_snake}}_{{action_snake}} from './https/{{area}}/{{action}}.js';
// REST app
import {{exportName}} from './https/{{area}}/{{action}}.js';
// schedule
import * as pubsub_{{action_snake}} from './pubsub/{{action}}.js';

export {
  // …existing exports, in the matching group…
  firestore_{{dir_snake}}_write,
  https_{{area_snake}}_{{action_snake}},
};
```

If the file already exists and is registered, just add the new named export to it.

## Test — `functions/src/tests/<kind>/{{dir}}/<file>-test.ts`

```ts
import test from 'firebase-functions-test';
import assert from 'node:assert/strict';
import { run } from '../../../https/{{area}}/{{action}}.js';
import { uniq } from '../../utils/stub.js';

const { wrap } = test(); // for triggers: await wrap({{exportName}})({ data: { before: {…}, after: {…} } })

describe('Https | {{area}}/{{action}}', function () {
  this.timeout(10000);

  it('refuses a signed-out caller', async function () {
    await assert.rejects(() => run(undefined, { id: uniq('x') }), /Unauthorized/);
  });
});
```

Then add `import './https/{{area}}/{{action}}-test.js';` to `functions/src/tests/index.ts`.
Don't run it — CI's `Test (Functions)` job does.

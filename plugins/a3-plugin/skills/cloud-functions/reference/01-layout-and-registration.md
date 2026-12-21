## Layout and registration

### `functions/src` tree

```
functions/
├── .env, .env.default, .env.local   # config (see 03); never copy values
├── package.json                     # "type": "module", engines.node 22, test: tsc && mocha "lib/tests"
├── tsconfig.json                    # module NodeNext, strict, noUncheckedIndexedAccess
└── src/
    ├── index.ts          # the ONLY place functions are registered; also initializeApp() + Sentry init()
    ├── auth/             # identity blocking: before-user-created.ts, before-user-signed-in.ts
    ├── database/status/  # RTDB presence: write.ts
    ├── firestore/<collection-dir>/{create,update,write,delete}.ts   # ~40 files in ~30 dirs
    ├── https/<area>/<action>.ts      # callables, createHttpApp apps, webhooks
    │   └── areas: agencies algolia carriers client-form-recipients clients firebase groups
    │              mailgun memberships openai pandadoc purls stripe (+ stripe/checkout)
    │              tma-memberships users
    ├── pubsub/           # onSchedule jobs (6)
    ├── models/           # backend model classes (+ models/algolia, models/mailgun)
    ├── utils/            # shared helpers (converter, notifications, send-email, search, stripe, tma-*, …)
    ├── scripts/          # one-off maintenance scripts (not deployed: firebase.json ignores lib/scripts)
    ├── tests/            # mocha suites, registered in tests/index.ts (not deployed)
    └── types/global.d.ts
```

`firestore/` directories are the kebab-case form of the camelCase collection:
`firestore/enrollment-log-rows/` ↔ collection `enrollmentLogRows`. File name = trigger op.

### `index.ts` — real pattern

```ts
// functions/src/index.ts (excerpt)
import { init } from '@sentry/node';
import { initializeApp } from 'firebase-admin/app';

import * as auth_before_user_created from './auth/before-user-created.js';
import * as database_status_write from './database/status/write.js';
import * as firestore_clients_write from './firestore/clients/write.js';

import https_users_check_email from './https/users/check-email.js';
import https_pandadoc_notify from './https/pandadoc/notify.js';

import algoliaApiKeys from './https/algolia/api-keys.js';
import stripeCustomers from './https/stripe/customers.js';
import stripeCheckoutSessions from './https/stripe/checkout/sessions.js';

import * as pubsub_backup_firestore from './pubsub/backup-firestore.js';

initializeApp();
const environment =
  process.env.FUNCTIONS_EMULATOR !== 'true' ? 'production' : 'development';
init({ dsn: process.env.SENTRY_DSN!, enabled: 'production' === environment, environment, maxValueLength: 500 });

export {
  auth_before_user_created,
  database_status_write,
  firestore_clients_write,
  https_users_check_email,
  https_pandadoc_notify,
  algoliaApiKeys,
  stripeCustomers,
  stripeCheckoutSessions,
  pubsub_backup_firestore,
};
```

Imports are grouped by kind (auth, database, firestore, callables, REST apps, pubsub); add
yours to the matching group and to the `export { … }` list, which mirrors the imports.

### The three naming conventions

| Kind | Import | Deployed name(s) |
|------|--------|------------------|
| Trigger group (Firestore, auth, database, pubsub) | `import * as firestore_<dir_snake>_<op> from './firestore/<dir>/<op>.js'` | One function per named export, deployed as `<group>-<export>`, e.g. `firestore_clients_write-updateSearchCache`, `firestore_users_update-createEvent`, `pubsub_backup_firestore-backupFirestore` |
| Callable | `import https_<dir_snake>_<file_snake> from './https/<dir>/<file>.js'` | `https_users_check_email`, `https_tma_memberships_agent_checkout` — the frontend passes this exact string to `httpsCallable` |
| `createHttpApp` REST app | `import <camelCase> from './https/<area>/<file>.js'` | `stripeCustomers`, `pandadocDocuments`, `mailgunDomains`, `algoliaApiKeys`, `firebaseUsers`, `stripeCheckoutSessions` |

Notes:
- A namespace import exports every named export of the module. Only exports that are Cloud
  Functions are deployed, so a trigger file can also export plain helpers (e.g.
  `enrollments/write.ts` exports `hasCoverageConflict`, `exports/write.ts` exports
  `secureExportScope`) — keep that intentional.
- Exceptions to the table: `openaiResponses` is an `onCall` with a camelCase name, and two raw
  webhooks are camelCase (`stripeEvents`, `mailgunEvents`) while `https_pandadoc_notify` is not.
  Don't rename deployed functions: renaming = delete + create on the next release, and external
  webhook URLs or frontend call sites would break.

### Why `createHttpApp` names must be camelCase

`app/adapters/firebase.ts` is a `RESTAdapter` whose host is
`https://us-central1-<projectId>.cloudfunctions.net` (or the emulator) and whose
`pathForType` replaces `/` with `-` and then camelizes + pluralizes:

| Ember model | `pathForType` | Function export |
|-------------|---------------|-----------------|
| `stripe/customer` | `stripeCustomers` | `stripeCustomers` (`https/stripe/customers.ts`) |
| `stripe/checkout/session` | `stripeCheckoutSessions` | `stripeCheckoutSessions` (`https/stripe/checkout/sessions.ts`) |
| `algolia/api-key` | `algoliaApiKeys` | `algoliaApiKeys` |
| `pandadoc/document` | `pandadocDocuments` | `pandadocDocuments` |

The request path after the function name (`/`, `/:id`) is what the Express routes match.
Adapters/serializers per integration live in `app/adapters/{stripe,pandadoc,mailgun}.ts`
(+ subfolders) and `app/serializers/*`.

### Backend models and `converter`

`functions/src/models/*.ts` are plain classes with `declare`d fields (no decorators):
`Model` (`-model.ts`, just `id?`) and `BaseModel` (`base.ts`, adds `createdAt/createdBy/
modifiedAt/modifiedBy`). Read and write through the converter so documents are typed and
`id` is filled from the doc id:

```ts
import { getFirestore } from 'firebase-admin/firestore';
import UserModel from '../../models/user.js';
import converter from '../../utils/converter.js';

const userDoc = await getFirestore()
  .collection('users')
  .withConverter(converter(UserModel))
  .doc(uid)
  .get();
const user = userDoc.data(); // UserModel | undefined, with id
```

`converter(Model).toFirestore` strips `id`. When a collection has no backend model yet, add
one next to the others rather than using untyped `DocumentData`.

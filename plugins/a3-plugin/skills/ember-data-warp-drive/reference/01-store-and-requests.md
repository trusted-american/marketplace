## Store and requests

### The store service (`app/services/store.ts`)

```ts
import { JSONAPICache } from '@warp-drive/json-api';
import { useLegacyStore } from '@warp-drive/legacy';
import { LegacyNetworkHandler, type CompatStore } from '@warp-drive/legacy/compat';
import { Auth } from 'a3/handlers/auth';
import { WordPress } from 'a3/handlers/wordpress';
import { AlgoliaApiKeySchema } from 'a3/models/algolia/api-key';

const Store = useLegacyStore({
  linksMode: false,
  cache: JSONAPICache,
  handlers: [LegacyNetworkHandler, WordPress, Auth],
  schemas: [AlgoliaApiKeySchema],
});
```

The service class `_Store extends Store` and is registered as `store: _Store & CompatStore`.
Request pipeline, in order:

| Handler | File | Does |
|---|---|---|
| `LegacyNetworkHandler` | `@warp-drive/legacy/compat` | Handles builder requests that have an `op` and **no `url`** (`findRecord`, `query`, `findAll`…) by calling the model's adapter + serializer. Everything else passes through. |
| `WordPress` | `app/handlers/wordpress.ts` | Fetches `brokers.taia.us` URLs itself and returns `{ data, meta: { total, totalPages } }`. |
| `Auth` | `app/handlers/auth.ts` | Adds `Authorization: Bearer <Firebase ID token>` when a user is signed in. |

`schemas: [AlgoliaApiKeySchema]` registers the one schema-record type (`algolia/api-key`,
`app/models/algolia/api-key.ts`). All other types are classic `Model` classes.

### Loading: `store.request` + builders

Builders come from `@warp-drive/legacy/compat/builders` (`findRecord`, `query`, `findAll`;
`queryRecord`/`saveRecord` exist but A3 does not use them). They are deprecated upstream but
are A3's standard; the legacy `store.findRecord(...)`-style methods are not used in `app/`.

```ts
import Route from '@ember/routing/route';
import { service } from '@ember/service';
import { findRecord } from '@warp-drive/legacy/compat/builders';
import type StatementModel from 'a3/models/statement';
import type Store from 'a3/services/store';

interface Model {
  statement: StatementModel;
}

export default class AdminAccountingStatementsStatementRoute extends Route<Model> {
  @service declare store: Store;

  async model({ statement_id }: { statement_id: string }) {
    const { content: statement } = await this.store.request(
      findRecord<StatementModel>('statement', statement_id),
    );
    return { statement };
  }
}
```
(`app/routes/admin/accounting/statements/statement.ts`)

`findAll` (small reference collections only — it reads the whole collection):

```ts
const { content: brands } = await this.store.request(findAll<BrandModel>('brand'));
```
(`app/routes/admin/contracting/brands.ts`)

#### Query object keys

The second argument to `query` is passed straight to `ApplicationAdapter.query` as its
options. Keys A3 uses:

| Key | Type | Meaning |
|---|---|---|
| `filter` | `(ref: Query) => Query` | Narrow the model's default collection (`collection(db, '<camelPlural>')`). |
| `buildReference` | `(db: Firestore) => Query` | Build the whole query yourself (any collection, document refs from `db`). |
| `isRealtime` | `boolean` | Keep an `onSnapshot` listener on the query (rare). |
| `queryId` | `string` | Stable id for a realtime query listener (only with `isRealtime`). |

```ts
import { query as _query } from '@warp-drive/legacy/compat/builders';
import { type Query, orderBy, query } from 'firebase/firestore';

const { content: carriers } = await this.store.request(
  _query<CarrierModel>('carrier', {
    filter: (ref: Query) => query(ref, orderBy('name')),
  }),
);
```
(`app/routes/admin.ts`)

```ts
const { content } = await this.store.request(
  _query<EnrollmentLogRowFileModel>('enrollment-log-row-file', {
    buildReference: (db: Firestore) =>
      query(
        collection(db, 'enrollmentLogRowFiles'),
        where('log', '==', doc(db, 'enrollmentLogs', logId)),
        where('row', '==', null),
        orderBy('name', 'asc'),
        limit(UNMATCHED_FILE_LIMIT),
      ),
  }),
);
```
(`app/routes/admin/enrollments/enrollment-logs/enrollment-log/row.ts`)

There is no object-style `filter: { status: 'x' }`, no `$ne`/`$in`, no `sort` string and no
`page: { limit, offset }`. Query constraints: `ember-cloud-firestore` skill.

#### `findRecord` options

`findRecord<T>(type, id, { reload, backgroundReload, adapterOptions })`. A3 uses
`reload: true` to force a server read and `adapterOptions: { isRealtime: true }` only in
`app/services/current-user.ts`:

```ts
const { content: user } = await this.store.request(
  findRecord<UserModel>('user', uid, {
    reload: true,
    adapterOptions: { isRealtime: true },
  }),
);
```

`StripeAdapter` reads `adapterOptions.userId` (see `app/controllers/tma-admin/agents/agent/stripe.ts`).

#### Result types

- `findRecord` → `content` is the record.
- `query` / `findAll` → `content` is a `LegacyQueryArray<T>` (type from
  `@warp-drive/core/reactive`). Use `content.slice()` / `Array.from(content)` for a plain array.
- Firestore queries carry `meta: { params, hasMore }` (`Meta` in `app/serializers/application.ts`):
  `hasMore` drives pagination, `params` (the query's Firestore filters) is copied into
  `export` records (`app/controllers/admin/agencies/index.ts`).

```ts
interface Model {
  agencies: LegacyQueryArray<AgencyModel>;
  states: LegacyQueryArray<StateModel>;
}
```

### Creating, saving, deleting

```ts
const note = this.store.createRecord<ClientNoteModel>('client-note', {
  client,
  content,
});
await note.save();
```
(`app/controllers/tma/contacts/contact/activate.ts`)

- `record.save()` creates or updates; `BaseModel.save()` stamps `createdBy`/`modifiedBy` and
  server timestamps first, `FileModel.save()` uploads the file first.
- `record.destroyRecord()` deletes (and `FileModel` removes the Storage object first).
- `record.rollbackAttributes()` discards unsaved changes; `record.reload()` re-reads.
- `record.unloadRecord()` drops a record from the cache without deleting it.
- Form saves are wrapped in the `@confirm`/`@loading`/`@notify` decorators from
  `a3/utils/form-decorators.ts` (see other skills for UI wiring).

### Cache lookups

`this.store.peekRecord<UserModel>('user', id)` returns the cached record or `null` and never
fetches (used in `enrollment-log/row.ts` before falling back to `findRecord`). There is one
identity map: a record loaded by `findRecord`, a query, or a relationship is the same
instance everywhere.

### Aggregations: `getCount` / `getSum`

Both build `query(collection(db, buildCollectionName(type)), ...constraints)` and run a
Firestore aggregation (`getCountFromServer` / `getAggregateFromServer(sum)`). The constraint
callback receives `db` so you can build document references:

```ts
this.store.getCount<ClientModel>('client', (db) => [
  where('isArchived', '==', false),
  where('user', '==', doc(db, 'users', user.id!)),
  where('createdAt', '>=', dayjs().subtract(30, 'day').toDate()),
]),
```
(`app/routes/authenticated/users/user/index.ts`)

```ts
this.store.getSum<StatementModel>('statement', 'amount', (db) => [
  where('user', '==', doc(db, 'users', user_id)),
])
```
(`app/routes/admin/users/user.ts`)

`app/components/record-count.gts` wraps `getCount` for count badges. Aggregations are still
subject to rules: an agent's count must be scoped the same way their list query would be.

### Non-Firestore requests

- **Cloud Functions JSON:API** — `a3/builders/functions.ts` wraps `findRecord`/`query` from
  `@warp-drive/utilities/json-api` and sets `resourcePath` to the camelCase plural of the type
  (`pandadoc/form` → `pandadocForms`). The host is set once in `app/app.ts` with
  `setBuildURLConfig` (Functions URL in production, emulator otherwise). Because these
  requests have a `url`, they skip `LegacyNetworkHandler`; `Auth` adds the token and the
  JSON:API response is cached directly. Used for `pandadoc/form`, `pandadoc/document`,
  `firebase/user`:

  ```ts
  import { query } from 'a3/builders/functions';
  const { content } = await this.store.request(query<PandadocFormModel>('pandadoc/form'));
  return content.data;
  ```

- **Legacy REST models** (`stripe/*`, `mailgun/*`, `ritter/*`) use the normal compat builders;
  `LegacyNetworkHandler` routes them through their REST adapters
  (`reference/03-adapters-serializers-transforms.md`).
- **WordPress** — `query()` from `a3/builders/wordpress.ts` returns a request the `WordPress`
  handler fulfils (`app/routes/authenticated/resources/blog.ts`).

### Rendering async values: `<Await>`

```gts
import { Await } from '@warp-drive/ember';

<Await @promise={{@model.statement.files}}>
  <:pending>
    <Spinner @loadingLabel={{t "loading"}} />
  </:pending>
  <:error as |error|>
    <Error @error={{error}} @isCompact={{true}} />
  </:error>
  <:success as |statementFiles|>
    …
  </:success>
</Await>
```
(`app/templates/admin/accounting/statements/statement.gts`; `Spinner` from
`@trusted-american/ember`, `Error` from `a3/components/error`)

`a3/components/maybe-empty-async` wraps `<Await>` in `AccessControl` for a single
`AsyncBelongsTo`/`AsyncHasMany` value. `@warp-drive/ember` also exports `<Request>`, but A3
does not use it.

### Errors

| Error | Where it comes from | How A3 handles it |
|---|---|---|
| `AdapterRecordNotFoundError` (`ember-cloud-firestore-adapter/utils/custom-errors`) | `findRecord` / `belongsTo` on a missing document | `instanceof` check, e.g. `app/components/csv-import.gts`, `app/models/enrollment-merge.ts` |
| Firestore `permission-denied` | rules refused a read/write | `isPermissionDenied(error)` from `a3/utils/is-permission-denied` (walks `cause`) |
| `new Error('ability-denied')` | thrown in route `beforeModel` when `this.abilities.cannot('read x')` | route `error` templates render `<AccessDenied />` when `@model.message` is `"ability-denied"` (e.g. `app/templates/admin/error.gts`) |
| Validation errors | `model.validate()` (`ember-model-validator`) | `record.errors`, rendered by `a3/components/form/errors` |
| 401 from Functions | `FirebaseAdapter.handleResponse` | invalidates the session |

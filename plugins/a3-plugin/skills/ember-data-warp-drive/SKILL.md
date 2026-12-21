---
name: ember-data-warp-drive
description: A3's WarpDrive 5.8 data layer — useLegacyStore store service, store.request with @warp-drive/legacy/compat/builders (findRecord, query with Firestore filter/buildReference, findAll), getCount/getSum, BaseModel/FileModel/NoteModel and the [Type] brand, adapter/serializer hierarchy (Firestore, Functions REST, Stripe, Ritter), transforms, cursor pagination, <Await>
version: 0.2.0
---

# WarpDrive / Ember Data in A3

## How to use this skill

This file is an **index** plus the facts every data-layer change needs. Detail lives in
`reference/`; read only the file your task needs.

| File | Covers |
|------|--------|
| `reference/01-store-and-requests.md` | Store service, `store.request` + builders, query-object keys, create/save/delete, `getCount`/`getSum`, Functions/WordPress builders, `<Await>`, errors |
| `reference/02-models.md` | Base classes (`BaseModel`, `FileModel`, `NoteModel`, plain `Model`), attrs, relationships, hasMany `filter`/`buildReference`, `[Type]` brand, IDs, lifecycle flags |
| `reference/03-adapters-serializers-transforms.md` | Real adapter and serializer hierarchy, per-model `attrs`, the 5 transforms (`null-timestamp`) |
| `reference/04-pagination.md` | `PaginatedRoute` / `PaginatedController`, cursor paging, `meta.hasMore` |

Firestore-specific behaviour (collection names, write path, hasMany resolution, query
constraints) is in the `ember-cloud-firestore` skill. Validation is in `ember-model-validator`.
Who may read/write a collection is in `firestore-rules` and `auth-permissions`.

## Installed packages (A3 `package.json`)

| Package | Version | Used for |
|---|---|---|
| `@warp-drive/core` | ~5.8 | types (`Type` symbol, `TypeFromInstance`), `LegacyQueryArray` (`@warp-drive/core/reactive`), `Handler` |
| `@warp-drive/legacy` | ~5.8 | `useLegacyStore`, `Model`/`attr`/`belongsTo`/`hasMany` (`@warp-drive/legacy/model`), compat builders, adapters, serializers, transforms |
| `@warp-drive/ember` | ~5.8 | `<Await>` |
| `@warp-drive/json-api` | ~5.8 | `JSONAPICache` |
| `@warp-drive/utilities` | ~5.8 | JSON:API builders behind `a3/builders/functions.ts`, `setBuildURLConfig` |
| `ember-cloud-firestore-adapter` | 4.3.2 | Firestore adapter/serializer (`*-modular`) |

`@ember-data/model` and `@ember-data/store` are **not installed**. `@ember-data/adapter`,
`/serializer` and `/graph` (~5.8) are in `package.json` because the Firestore addon imports
them; app code never imports `@ember-data/*` — use the `@warp-drive/legacy/*` paths.

## The store (`app/services/store.ts`)

```ts
const Store = useLegacyStore({
  linksMode: false,
  cache: JSONAPICache,
  handlers: [LegacyNetworkHandler, WordPress, Auth],
  schemas: [AlgoliaApiKeySchema],
});

type Store = InstanceType<typeof Store>;

export default class _Store extends Store {
  // getCount<T>(type: TypeFromInstance<T>,
  //   withConstraints: (db: Firestore) => QueryConstraint[]): Promise<number>
  // getSum<T>(type: TypeFromInstance<T>, property: keyof T & string,
  //   withConstraints?: (db: Firestore) => QueryConstraint[]): Promise<number>
}
```

Inject it as `@service declare store: Store;` with `import type Store from 'a3/services/store';`.

## Loading data — always `store.request` + a builder

The legacy `store.findRecord/query/findAll/queryRecord` methods are not used anywhere in
`app/`. Every load goes through a builder and destructures `content`:

```ts
import { findRecord, query as _query } from '@warp-drive/legacy/compat/builders';
import { type Query, orderBy, query } from 'firebase/firestore';

const { content: statement } = await this.store.request(
  findRecord<StatementModel>('statement', statement_id),
);

const { content: states } = await this.store.request(
  _query<StateModel>('state', {
    filter: (ref: Query) => query(ref, orderBy('name')),
  }),
);
```

`query` is imported as `_query` because Firebase's `query` is needed in the same file.
`filter` and `buildReference` are **functions over the Firestore modular API**, placed
directly on the query object — there is no object-style `filter: { … }`, no `sort`, no
`page`. Details: `reference/01-store-and-requests.md`.

## Model essentials

```ts
import type { Type } from '@warp-drive/core/types/symbols';
import { type AsyncBelongsTo, belongsTo } from '@warp-drive/legacy/model';
import type ClientModel from './client';
import NoteModel from './note';

export default class ClientNoteModel extends NoteModel {
  @belongsTo<ClientModel>('client', { async: true, inverse: 'notes' })
  declare client: AsyncBelongsTo<ClientModel>;

  declare [Type]: 'client-note';
}
```

- Firestore-backed models extend `BaseModel` (`./base`), or `FileModel` / `NoteModel` for
  attachments and notes. `BaseModel` extends `./-model`, which applies `@modelValidator`.
- Every relationship is `async: true`; `inverse` is the **camelCase property name** on the
  other model (`'notes'`, `'paymentIntent'`) or `null`.
- `declare [Type]: '<model-name>'` makes `findRecord<T>('name', …)` type-check.
- IDs are `<first 4 chars of model name>_<Firestore auto-id>` (`clie_…`), generated by
  `app/adapters/application.ts`.

Details: `reference/02-models.md`.

## Adapter / serializer hierarchy (summary)

| Data source | Adapter | Serializer |
|---|---|---|
| Firestore (default) | `ApplicationAdapter` → `CloudFirestoreAdapter` (`…/cloud-firestore-modular`) | `ApplicationSerializer` → `CloudFirestoreSerializer` |
| Cloud Functions REST | `FirebaseAdapter` → `RESTAdapter` (`@warp-drive/legacy/adapter/rest`) | `FirebaseSerializer` → `JSONAPISerializer` |
| Stripe via Functions | `StripeAdapter` → `FirebaseAdapter`; per-model files in `app/adapters/stripe/` | `StripeSerializer` → `JSONSerializer.extend(EmbeddedRecordsMixin)` |
| Mailgun / PandaDoc via Functions | `MailgunAdapter`, `PandadocAdapter` → `FirebaseAdapter` | `MailgunSerializer`, `PandadocSerializer` → `FirebaseSerializer` |
| Third-party REST, direct | `RitterAdapter`, `contact-center-compliance/scrub` → `RESTAdapter` | `RitterSerializer` → `JSONSerializer` |

New Firestore models almost never need their own adapter or serializer. Details:
`reference/03-adapters-serializers-transforms.md`.

## Transforms (`app/transforms/`)

`boolean`, `date`, `number`, `string` (re-exports from `@warp-drive/legacy/serializer/transform`)
and `null-timestamp`. `null-timestamp` deserializes Firestore `Timestamp` to `Date` and
serializes `undefined` to `serverTimestamp()` (a `Date` or `null` is kept). `BaseModel.save()`
sets `createdAt`/`modifiedAt` to `undefined` so they are written as server timestamps, which
is what the rules' `baseCreate()` / `baseUpdate()` require.

## Pagination

List routes extend `PaginatedRoute` (`app/routes/-paginated.ts`) and controllers extend
`PaginatedController` (`app/controllers/-paginated.ts`): cursor-based (`startAfter` /
`endBefore`), 20 per page, `meta.hasMore` from the adapter's n+1 fetch. No offsets, no page
numbers. Details: `reference/04-pagination.md`.

## Rendering async data

`<Await @promise={{@model.statement.files}}>` from `@warp-drive/ember` with `<:pending>`,
`<:error>`, `<:success>` blocks; `a3/components/maybe-empty-async` wraps it for a single
relationship cell. The `<Request>` component is not used.

## Rules of thumb

- Load in the route `model()` hook with `store.request`; read relationships in templates via
  `<Await>` or in code with `await record.relation`.
- `record.belongsTo('user').id()` reads a foreign key without fetching it.
- Records save as a **whole-document merge** (see `ember-cloud-firestore`), so every attribute
  must be allowed by the collection's rules block.
- Agent-side (non-admin) queries must be scoped so Firestore rules can prove every result is
  readable (e.g. `where('user', '==', doc(db, 'users', uid))`); otherwise the whole query is
  denied.
- Never invent cascade-delete triggers or subcollections; child data lives in flat top-level
  collections (`clientNotes`, `clientFiles`).

## Further reading

- WarpDrive: https://github.com/emberjs/data (5.8 tags)
- ember-cloud-firestore-adapter: https://github.com/mikkopaderes/ember-cloud-firestore-adapter

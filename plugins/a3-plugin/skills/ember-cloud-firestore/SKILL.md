---
name: ember-cloud-firestore
description: ember-cloud-firestore-adapter 4.3.2 as A3 uses it — the cloud-firestore-modular adapter/serializer, camelCase plural collection names, function-style filter/buildReference queries on the Firebase modular API, whole-record batched merge writes (what the rules see), hasMany resolution via top-level inverse queries, rare isRealtime listeners, config and pitfalls
version: 0.3.0
---

# ember-cloud-firestore-adapter in A3

## How to use this skill

This file is an **index** plus the facts every Firestore-backed change needs. Read only the
reference file your task needs.

| File | Covers |
|------|--------|
| `reference/01-adapter-internals.md` | What each adapter/serializer method does, A3's overrides, the data-manager service |
| `reference/02-query-constraints.md` | Firestore modular query API as used in A3 (`where`, `or`, `orderBy`, cursors, limits), indexes, rules-provable queries |
| `reference/03-relationships.md` | belongsTo references, hasMany resolution, `filter` / `buildReference`, flat child collections |
| `reference/04-realtime-errors-pitfalls.md` | `isRealtime`, errors, pitfalls (timestamps, merges vs rules, invented triggers) |

Store/model/pagination conventions are in `ember-data-warp-drive`; access control is in
`firestore-rules`.

## Package

- `ember-cloud-firestore-adapter` **4.3.2** — https://github.com/mikkopaderes/ember-cloud-firestore-adapter
- A3 imports the **modular** variants only:
  - `ember-cloud-firestore-adapter/adapters/cloud-firestore-modular` (`app/adapters/application.ts`)
  - `ember-cloud-firestore-adapter/serializers/cloud-firestore-modular` (`app/serializers/application.ts`)
  - `ember-cloud-firestore-adapter/authenticators/firebase` (re-exported by `app/authenticators/firebase.ts`)
  - `ember-cloud-firestore-adapter/-private/build-collection-name`, `…/-private/flatten-doc-snapshot`,
    `…/services/-firestore-data-manager`, `…/utils/custom-errors`
- Firebase JS SDK 11 (`firebase/firestore`, `firebase/auth`, `firebase/storage`) — modular API
  only (`query(ref, where(...))`), never `ref.collection().doc()` chaining.

## Configuration

`config/environment.js` sets `ENV['ember-cloud-firestore-adapter']` with these keys (values
are project config — read them there, never copy them into docs or code):

| Key | Purpose |
|---|---|
| `firebaseConfig` | Firebase web app config (`projectId`, `storageBucket`, …); development and test switch `projectId` to the `demo-project` emulator project |
| `firestore.emulator` | Firestore emulator host/port |
| `auth.emulator` | Auth emulator host/port/options |
| `storage.emulator` | Storage emulator host/port |
| `functions.emulator` | Functions emulator host/port (also used by `app/adapters/firebase.ts` and `app/app.ts` to build the Functions URL outside production) |

The production branch sets all four `emulator` keys to `null`. The addon's instance
initializer reads this block and initializes Firebase. There is no
adapter-wide `isRealtime` setting and A3 does not enable Firestore offline persistence.

## How store operations become Firestore calls

| Store request | Adapter method | Firestore |
|---|---|---|
| `findRecord<T>(type, id)` | `findRecord` | `getDoc(doc(collection(db, name), id))`; missing → `AdapterRecordNotFoundError` |
| `query<T>(type, { filter })` | `ApplicationAdapter.query` | `getDocs(filter(collection(db, name)))` (+1 doc when limited, for `meta.hasMore`) |
| `query<T>(type, { buildReference })` | same | `getDocs(buildReference(db))` |
| `findAll<T>(type)` | `findAll` | `getDocs(collection(db, name))` — whole collection |
| `record.save()` (new or existing) | `createRecord` → `updateRecord` | `writeBatch(db)`; `batch.set(docRef, serialize(snapshot), { merge: true })`; `commit()` |
| `record.destroyRecord()` | `deleteRecord` | `writeBatch(db)`; `batch.delete(docRef)`; `commit()` |
| `await record.someBelongsTo` | `findBelongsTo` | `getDoc` on the stored reference's path |
| `await record.someHasMany` | `ApplicationAdapter.findHasMany` | query on the child's top-level collection (`reference/03-relationships.md`) |

Where `name = buildCollectionName(modelName) = camelize(pluralize(modelName))`:
`client` → `clients`, `client-note` → `clientNotes`, `knowledge-hub-category` →
`knowledgeHubCategories`. Every Firestore collection is top-level; there are no
subcollections.

## What a save sends (this is what the rules evaluate)

- **The whole record**, every attribute, as `set(..., { merge: true })` — creates and updates
  use the same path. Rules therefore see the full document in `request.resource.data`; every
  attribute must be in the block's `hasKeys(...)` / `changedKeys(...)` allowlist.
- `ApplicationSerializer` omits `createdAt` on updates; `BaseModel.save()` makes
  `createdAt`/`modifiedAt` serialize as `serverTimestamp()` (`== request.time` in rules).
- `belongsTo` values are written as `DocumentReference`s (`doc(db, 'users', id)`), so rules
  test them with `is path` and compare with `get(...)`; `null` when empty.
- `hasMany` values are deleted from the payload — never stored.
- Fields marked `serialize: false` in a model serializer are not sent (server-owned fields such as `enrollment.hasNotes`).
- An optional `include(batch, db)` adapter option can add writes to the same batch; A3 does
  not currently use it.

## Querying (quick reference)

```ts
import { query as _query } from '@warp-drive/legacy/compat/builders';
import { type Query, orderBy, query, where } from 'firebase/firestore';

const { content: products } = await this.store.request(
  _query<ProductModel>('product', {
    filter: (ref: Query) => query(ref, orderBy('name')),
  }),
);
```

`filter` / `buildReference` / `isRealtime` / `queryId` sit directly on the query object.
There is no `$ne`/`$in`/`$contains` object syntax, no `sort: '-createdAt'`, no
`page: { offset }`. See `reference/02-query-constraints.md`.

## Realtime

Opt-in per request: `adapterOptions: { isRealtime: true }` on `findRecord`, or
`isRealtime: true` on a query object / hasMany options. Only `app/services/current-user.ts`
uses it (the signed-in user's document). Everything else is a one-shot read; refresh with
`router.refresh()` or `record.reload()`.

## Pitfalls (details in reference/04)

- A nullable `null-timestamp` attribute without `{ defaultValue: null }` is saved as "now".
- Removing an attribute from a model does not remove it from stored documents; a cached old
  build still sends it, so rules keep it in the allowlist for one release
  (`docs/legacy/README.md`).
- Don't invent cascade-delete triggers or `onDelete*` function files; check
  `functions/src/firestore/<kebab-collection>/` (e.g. `clients/`, `enrollment-files/`) for what exists.
- Agent queries must be constrained so the rules can prove every result readable.

## Further reading

- Firestore queries: https://firebase.google.com/docs/firestore/query-data/queries
- Firestore indexes: https://firebase.google.com/docs/firestore/query-data/indexing

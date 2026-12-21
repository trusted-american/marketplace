## Adapter and serializer internals

Source: `node_modules/ember-cloud-firestore-adapter/addon/` (v4.3.2) plus A3's subclasses.
Read this when debugging what actually reaches Firestore.

### `AdapterOption` (the addon's options type)

```ts
export interface AdapterOption {
  isRealtime?: boolean;
  queryId?: string;
  buildReference?(db: Firestore): CollectionReference;
  filter?(db: CollectionReference): Query;
  include?(batch: WriteBatch, db: Firestore): void;
  [key: string]: unknown;
}
```

For `query` requests this object is the query you pass to the builder; for
`findRecord`/`save`/`destroyRecord` it is `adapterOptions`. A3 passes `buildReference`
functions that return a `Query`, not just a `CollectionReference` — `ApplicationAdapter.query`
accepts either.

### Adapter methods (`CloudFirestoreAdapter`, `cloud-firestore-modular`)

| Method | Behaviour |
|---|---|
| `generateIdForRecord` | `doc(collection(db, name)).id` (Firestore auto-id). **A3 override** prefixes it: `${type.substring(0, 4)}_${id}`, `null` for types with `/`. |
| `createRecord` | Calls `updateRecord` — create and update share one path. |
| `updateRecord` | `buildWriteBatch`: `batch.set(docRef, this.serialize(snapshot, {}), { merge: true })` then `include?.(batch, db)`; `commit()`; resolves with the serialized data. Starts a realtime listener only if `adapterOptions.isRealtime`. |
| `deleteRecord` | `batch.delete(docRef)` + `include`; `commit()`. Does not touch other documents. |
| `findRecord` | `getDoc(doc(colRef, id))`, or `findRecordRealtime` when `isRealtime`; rejects `AdapterRecordNotFoundError` if the document doesn't exist. |
| `findAll` | `getDocs(collection(db, name))` — every document. |
| `query` | Base: `getDocs(queryOption.filter?.(colRef) || colRef)`. **A3 override** (`app/adapters/application.ts`): adds n+1 `limit`/`limitToLast` handling and returns `{ docs, meta: { params, hasMore } }`. |
| `findBelongsTo` | Splits the stored reference path into collection + id, `getDoc`; missing → `AdapterRecordNotFoundError`. |
| `findHasMany` | `buildHasManyCollectionRef` then `getDocs`. **A3 override** adds `meta`. See `03-relationships.md`. |
| `buildCollectionRef(modelName, options)` | `options.buildReference?.(db) || collection(db, buildCollectionName(modelName))`. |

`referenceKeyName = 'referenceTo'`: the addon can follow a `referenceTo` field on query
results. A3 turns that off — `app/services/-firestore-data-manager.ts` overrides
`queryWithReferenceTo` to return `getDocs(queryRef).docs` directly.

### Serializer (`CloudFirestoreSerializer`, `cloud-firestore-modular`)

| Method | Behaviour |
|---|---|
| `extractRelationship` | A `DocumentReference` → `{ id: <last path segment>, type }`. |
| `extractRelationships` | belongsTo → link = the reference's `path`; hasMany → link = the child collection name (manyToOne) or `<collection>/<id>/<field>` (otherwise). |
| `serializeBelongsTo` | id → `doc(db, '<collection>/<id>')` (or `doc(buildReference(db, record), id)` if the relationship defines `buildReference`). |
| `serialize` | JSONSerializer output minus every hasMany key. |

A3's `ApplicationSerializer` adds: `normalizeQueryResponse` / `normalizeFindHasManyResponse`
copy the adapter's `meta`; `serializeAttribute` skips `createdAt` unless `snapshot.record.isNew`
(an unsaved server-timestamp sentinel would otherwise be re-sent).

`flattenDocSnapshot(snapshot)` (`-private/flatten-doc-snapshot`) is `{ ...snapshot.data(), id }`.

### `-firestore-data-manager` service

Owns realtime listeners: `findRecordRealtime`, `findAllRealtime`, `queryRealtime`
(keyed by `queryId` or a random id), `findHasManyRealtime` (keyed
`<model>_<id>_<field>`). Subsequent snapshots push updated records into the store and unload
deleted ones; all listeners are unsubscribed in `willDestroy`. A3 subclasses it only for the
`queryWithReferenceTo` change above.

### Other addon exports A3 uses

- `authenticators/firebase` — `authenticate(callback)` runs `callback(getAuth())` and stores
  `{ user }`; `restore()` waits for `onAuthStateChanged`; `invalidate()` signs out. See the
  `auth-permissions` skill.
- `utils/custom-errors` — `AdapterRecordNotFoundError`.
- `transforms/timestamp` is **not** used; A3's `null-timestamp` transform replaces it.

FastBoot branches (`isFastBoot`) exist in the addon but A3 does not use FastBoot.

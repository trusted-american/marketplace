## Relationships in Firestore

### Storage shape

| Relationship | Stored as | Example document |
|---|---|---|
| `belongsTo` | a `DocumentReference` field | `clientNotes/clie_…` → `client: /clients/clie_…` |
| `hasMany` | **nothing** — removed from the payload by the serializer, resolved by a query | `clients/clie_…` has no `notes` field |

Child records live in **flat, top-level, camelCase plural collections** (`clientNotes`,
`clientFiles`, `enrollmentFiles`, `contractNotes`) with a reference back to the parent.
There are no subcollections (`clients/{id}/notes`) and no arrays of references.

### belongsTo

- Serialize: id → `doc(db, '<collection>/<id>')` (`serializeBelongsTo`); empty → `null`.
- Read: `findBelongsTo` splits the stored path, `getDoc`s it; a reference to a missing
  document rejects with `AdapterRecordNotFoundError`
  (`ember-cloud-firestore-adapter/utils/custom-errors`). A denied read rejects with
  `permission-denied` (`a3/utils/is-permission-denied`).
- Read the id without a fetch: `record.belongsTo('client').id()`.

### hasMany resolution (`buildHasManyCollectionRef`)

1. **`buildReference` defined** → `buildReference(db, record)`, then `filter?.(ref, record)`.
2. **Inverse is a belongsTo (manyToOne)** → query the child model's **top-level** collection:
   ```ts
   query(collection(db, '<childCollection>'), where('<inverse>', '==', doc(db, '<parentCollection>/<id>')))
   ```
   then `filter?.(queryRef, record)`.
3. **Anything else** (`inverse: null` without `buildReference`, manyToMany) → falls back to a
   subcollection path `<parentCollection>/<id>/<field>`. A3 has no subcollections and
   `firestore.rules` has no match for one, so the read is denied. Always pair
   `inverse: null` with `buildReference`.

`ApplicationAdapter.findHasMany` (A3 override) wraps the result as `{ docs, meta }` like
`query`, and honours `isRealtime` in the relationship options (A3 sets it nowhere).

### Patterns

Inverse + `filter` (rule 2) — `app/models/client.ts`:

```ts
@hasMany<EventModel>('event', {
  async: true,
  inverse: 'client',
  filter: (ref: Query) => query(ref, orderBy('createdAt', 'desc')),
})
declare events: AsyncHasMany<EventModel>;
```

`inverse: null` + `buildReference` (rule 1) — `app/models/client.ts`:

```ts
@hasMany<ClientModel>('client', {
  async: true,
  inverse: null,
  buildReference: (db: Firestore, client: ClientModel) => {
    let ref = query(
      collection(db, 'clients'),
      where('isArchived', '==', false),
      where(documentId(), '!=', client.id),
      where('firstName_normalized', '==', normalize(client.firstName ?? '')),
      where('lastName_normalized', '==', normalize(client.lastName ?? '')),
    );
    const id = client.belongsTo('user').id();
    if (id) {
      ref = query(ref, where('user', '==', doc(db, 'users', id)));
    }
    return ref;
  },
})
declare related: AsyncHasMany<this>;
```

Deliberately no hasMany at all — `app/models/knowledge-hub-category.ts` documents that
learning modules point at their category with no `hasMany` back; the page groups modules
client-side by `module.belongsTo('category').id()`.

### Rules implications

- A hasMany is a **list query**; the child collection's `read` rule must be provable for it
  (see `02-query-constraints.md`). If only some viewers may list it, scope the query in
  `buildReference` by viewer, as `client.ts` `membershipEnrollments` does.
- A belongsTo write is checked with `body().client is path` and parent access with
  `get(body().client)` / `isOwner('user', get(body().client))` in `firestore.rules`.
- `inverse` must name the camelCase property on the other model. On a hasMany it names the
  child's belongsTo (`inverse: 'client'`), and that property name is the Firestore field the
  adapter queries (`where('client', '==', parentRef)`); on the belongsTo it names the
  parent's hasMany (`inverse: 'notes'`).

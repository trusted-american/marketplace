## Realtime, errors, pitfalls

### Realtime (`isRealtime`)

| Where | How |
|---|---|
| `findRecord` | `findRecord<T>(type, id, { adapterOptions: { isRealtime: true } })` |
| `query` | `_query<T>(type, { filter, isRealtime: true, queryId: 'stable-id' })` |
| hasMany | `isRealtime: true` in the relationship options |
| `save()` | `adapterOptions: { isRealtime: true }` starts a document listener after commit |

Listeners live in the `-firestore-data-manager` service: later snapshots push into the store
(templates update) and a deleted document is unloaded. They stay open until the service is
destroyed.

A3 uses realtime in exactly one place, `app/services/current-user.ts`:

```ts
/**
 * Realtime because the server writes this document too (Stripe webhook
 * markers, admin edits), and every save sends every attribute, so a stale
 * copy would clobber those writes.
 *
 * A plain read goes first because only it is guaranteed to ask the server,
 * so a refused record invalidates the session; the listener may answer from
 * a cache.
 */
await this.store.request(findRecord<UserModel>('user', uid, { reload: true }));
const { content: user } = await this.store.request(
  findRecord<UserModel>('user', uid, { reload: true, adapterOptions: { isRealtime: true } }),
);
```

Everything else is one-shot. Refresh with `this.router.refresh()` or `record.reload()`.
Don't add listeners to lists without a reason as strong as the one above.

### Errors

| Situation | What you get |
|---|---|
| `findRecord` / belongsTo on a missing document | `AdapterRecordNotFoundError` (`import AdapterRecordNotFoundError from 'ember-cloud-firestore-adapter/utils/custom-errors'`) |
| Rules deny a read, list, write or aggregation | `FirebaseError` with `code === 'permission-denied'`; test with `isPermissionDenied()` from `a3/utils/is-permission-denied` (walks `cause` chains) |
| Missing composite index | `failed-precondition` with a console link; add the index to `firestore.indexes.json` |
| Batch write denied | the whole batch fails, `save()` rejects, and the record keeps its unsaved changes |

### Pitfalls

1. **Every save is a whole-record merge.** `set(data, { merge: true })` sends every
   serialized attribute, so:
   - each attribute must be in the rules block's `hasKeys(...)` (create) and
     `changedKeys(...)` (update) allowlists;
   - a stale in-memory record silently overwrites fields the server changed since it was
     loaded (why `current-user` is realtime);
   - fields written only by triggers must be `serialize: false` in the model's serializer
     (`app/serializers/enrollment-log-row.ts`, `enrollment.ts`).
2. **Removing an attribute** leaves it in stored documents (`merge: true` preserves it) and
   browsers on the previous build still send it. Keep it in the rules allowlist for one
   release, and add a page under `docs/legacy/` in the same PR
   (`docs/legacy/README.md`). See the `firestore-rules` skill.
3. **Timestamps.** `null-timestamp` serializes `undefined` to `serverTimestamp()`; give
   nullable timestamp attributes `{ defaultValue: null }`. `ApplicationSerializer` drops
   `createdAt` on update because re-sending an unsaved sentinel fails; never set
   `createdAt`/`modifiedAt` by hand.
4. **No implicit cascades.** The adapter deletes only the one document. Cascades exist only
   where a trigger was written for them — today `functions/src/firestore/enrollment-logs/delete.ts`
   and `enrollment-log-rows/delete.ts`. There is no `onDeleteClient.ts`; triggers live in
   `functions/src/firestore/<kebab-collection>/{create,update,write,delete}.ts`, so check
   what exists before relying on one. Many collections are never deleted at all (`clients`
   has `allow delete: if false`; records are archived with `isArchived`).
5. **IDs** are `<4-char prefix>_<auto-id>` and the prefix is not unique per model; never
   derive the type from an id. Don't pass your own ids to `createRecord` for Firestore models.
6. **`findAll`** reads the entire collection — only for small reference data (`brand`).
7. **Subcollection fallback.** A hasMany with `inverse: null` and no `buildReference`
   queries `<collection>/<id>/<field>`, which doesn't exist in A3. Always give it a
   `buildReference`.
8. **Rules are not filters.** An unscoped agent query fails outright even if most results
   would be readable (`02-query-constraints.md`).

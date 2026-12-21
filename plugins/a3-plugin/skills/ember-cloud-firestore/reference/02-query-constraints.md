## Query constraints (Firebase modular API)

All queries are plain Firebase JS SDK 11 calls inside a `filter` or `buildReference`
function. Import everything from `firebase/firestore`:

```ts
import {
  type Firestore,
  type Query,
  collection,
  doc,
  documentId,
  endBefore,
  limit,
  limitToLast,
  or,
  orderBy,
  query,
  startAfter,
  where,
} from 'firebase/firestore';
```

`filter: (ref: Query) => query(ref, …)` narrows the model's own collection.
`buildReference: (db: Firestore) => query(collection(db, 'camelPlural'), …)` builds it from
scratch — use it when you need `doc(db, …)` references or a different collection.

### Operators A3 uses

| Constraint | A3 example |
|---|---|
| `where(f, '==', v)` | `where('isArchived', '==', false)` — the most common filter |
| `where(f, '==', docRef)` | `where('user', '==', doc(db, 'users', user.id!))` — relationships are references, never bare ids |
| `where(f, '==', null)` | `where('row', '==', null)` (`enrollment-log/row.ts`; a missing field does **not** match `null`) |
| `where(f, '!=', v)` / `where(documentId(), '!=', id)` | `client.ts` `related` excludes the record itself |
| `<`, `<=`, `>`, `>=` | `where('createdAt', '>=', createdAt.gte)` (`authenticated/enrollments/index.ts`) |
| `where(f, 'in', list)` | `where('year', 'in', year.map((y) => parseInt(y)))` (`admin/carriers/carrier/contracting/contracts.ts`) |
| `where(f, 'array-contains', v)` | `where('states', 'array-contains', state)` (`components/editors/enrollment.gts`) |
| `where(f, 'array-contains-any', list)` | `where('products', 'array-contains-any', product)` |
| `or(where…, where…)` | `app/utils/group-query.ts` (six `user*`/`company*` fields), `or(where('plan', '==', null), where('plan', '==', ''))` |
| Nested map field | `where('_client.medicareNumber', '==', medicareNumber)` |
| `orderBy(f, 'asc' \| 'desc')` | `orderBy('createdAt', 'desc')`; `orderBy(documentId())` as a pagination tiebreak |
| `limit(n)` / `limitToLast(n)` | page size; `ApplicationAdapter` adds one for `meta.hasMore` |
| `startAfter(value, id)` / `endBefore(value, id)` | cursors from `buildPaginatedQuery` (`app/routes/-paginated.ts`) |

Firestore limits worth remembering: `in` / `array-contains-any` take at most 30 values and
`not-in` at most 10; `orderBy(f)` silently drops documents that lack field `f`; inequality
filters combined with `orderBy` need a matching composite index (the console error links to
the index to create).

### Indexes

Single-field equality and single `orderBy` queries use automatic indexes. Equality + range,
equality + `orderBy`, or several `orderBy`s need a composite index in
`firestore.indexes.json` at the repo root — add it in the same PR as the query. Indexes and
rules are applied by the release deploy, which is a human step. Code comments in A3 often
name the composite a query relies on (`enrollment-log/row.ts`: "Uses the `log, row, name`
composite"); follow that habit.

To avoid an index, A3 sometimes sorts in JavaScript instead (`app/routes/authenticated/knowledge-hub.ts`
sorts by `order` client-side).

### Queries must be provable by the rules

Rules are not filters. For a `list`, Firestore checks the rule against the query's
constraints, not each document; if any document the query *could* return would be denied,
the whole query fails with `permission-denied`.

```ts
/**
 * Both queries filter on `isArchived`: `firestore.rules` refuses agents an
 * archived document, so a list query that could return one is refused
 * outright. Sorting happens here rather than with `orderBy('order')`, which
 * needs a composite index and drops documents missing the field.
 */
_query<KnowledgeHubCategoryModel>('knowledge-hub-category', {
  filter: (ref: Query) => query(ref, where('isArchived', '==', false)),
}),
```
(`app/routes/authenticated/knowledge-hub.ts`)

Typical constraints that make an agent query provable: `where('user', '==', doc(db, 'users', uid))`
for owner-scoped collections, `where('isArchived', '==', false)` where the rule hides
archived documents. Admin screens can skip them only when the admin rule
(`hasPermission('canReadX')`) covers every document. The same applies to hasMany relationships
(they are queries) and to `store.getCount` / `getSum` aggregations.

### Not supported (do not write)

- Object filters: `filter: { status: 'active' }`, `$ne`, `$in`, `$contains`.
- `sort: '-createdAt'`, `page: { limit, offset }`, `offset()` — Firestore has no offsets.
- Namespaced/compat API: `ref.collection('x').doc(id)`, `firebase.firestore()`.
- Subcollection paths (`clients/<id>/notes`) — child records live in top-level collections.

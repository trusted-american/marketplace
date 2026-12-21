## Pagination (cursor-based)

A3 pages Firestore lists with cursors, never offsets or page numbers. Three pieces:

| Piece | File |
|---|---|
| `PaginatedRoute<RouteModel, T, P>` + `buildPaginatedQuery()` + `PAGE_SIZE = 20` | `app/routes/-paginated.ts` |
| `PaginatedController<T, M>` (`sortBy`, `sortAscending`, `startAfter`, `endBefore`, `selected`, `next`, `previous`, `setFilter`, `setSort`) | `app/controllers/-paginated.ts` |
| n+1 fetch → `meta.hasMore` | `ApplicationAdapter.query` in `app/adapters/application.ts` |

### Cursor

```ts
export type Cursor = { id: string; value: unknown } | [];
```

`[]` means "no cursor". `next(last)` sets `startAfter = { id: last.id, value: last[sortBy] }`
and clears `endBefore`; `previous(first)` does the reverse. `setFilter` and `setSort` reset
both cursors. `PaginatedRoute.deserializeQueryParam` restores `Date` values inside cursor
objects (query params lose millisecond precision otherwise), and `resetController` clears
cursors on exit.

### `buildPaginatedQuery(params, ref)`

```ts
ref = query(
  ref,
  orderBy(sortBy, sortAscending ? 'asc' : 'desc'),
  orderBy(documentId(), sortAscending ? 'asc' : 'desc'), // tiebreak for equal sort values
);
if (!Array.isArray(startAfter)) {
  ref = query(ref, _startAfter(startAfter.value, startAfter.id));
} else if (!Array.isArray(endBefore)) {
  ref = query(ref, _endBefore(endBefore.value, endBefore.id), limitToLast(PAGE_SIZE));
}
if (Array.isArray(endBefore)) {
  ref = query(ref, limit(PAGE_SIZE));
}
```

The adapter sees the `limit` / `limitToLast`, asks Firestore for one extra document, sets
`meta.hasMore`, and drops the extra document before returning.

### Route (`app/routes/admin/agencies/index.ts`)

```ts
export default class AdminAgenciesIndexRoute extends PaginatedRoute<Model, AgencyModel> {
  queryParams = {
    sortBy: { refreshModel: true },
    sortAscending: { refreshModel: true },
    startAfter: { refreshModel: true },
    endBefore: { refreshModel: true },
  };

  async model(params: PaginatedParams) {
    const { states } = this.modelFor('admin') as ModelFrom<AdminRoute>;
    const { content: agencies } = await this.store.request(
      query<AgencyModel>('agency', {
        filter: (ref: Query) => buildPaginatedQuery(params, ref),
      }),
    );
    return { agencies, states };
  }
}
```

`PaginatedRoute` already injects `store`. Extra filters become extra query params (extend
`PaginatedParams`) and extra `where(...)` before `buildPaginatedQuery`.

### Controller

```ts
export default class AdminAgenciesIndexController extends PaginatedController<
  AgencyModel,
  ModelFrom<AdminAgenciesIndexRoute>
> {
  @tracked sortBy = 'name' as const;
  @tracked sortAscending = true;
}
```

The default sort is `createdAt` descending; override `sortBy`/`sortAscending` per list.

### Template (`app/templates/admin/agencies/index.gts`)

```gts
<ListsAgency
  @model={{@model.agencies}}
  @canNext={{if @controller.endBefore true (get @model.agencies.meta "hasMore")}}
  @canPrevious={{if
    @controller.startAfter
    true
    (if @controller.endBefore (get @model.agencies.meta "hasMore") false)
  }}
  @onNext={{@controller.next}}
  @onPrevious={{@controller.previous}}
/>
```

### Agent-side lists must be owner-scoped

Firestore rules are not filters: a list query is refused unless every document it could
return is readable. Admin lists use `filter`; agent lists build the scoped query with
`buildReference` and then paginate it (`app/routes/authenticated/enrollments/index.ts`):

```ts
_query<EnrollmentModel>('enrollment', {
  buildReference: (db: Firestore) => {
    let ref = query(
      collection(db, 'enrollments'),
      where('isArchived', '==', false),
      where(_type === '_clientReferredBy' ? '_client.referredBy' : _type, '==', doc(db, 'users', user.id!)),
    );
    // …optional where(...) filters from query params…
    return buildPaginatedQuery(params, ref);
  },
}),
```

### Gotchas

- Sorting by a field plus `where` filters usually needs a composite index; add it to
  `firestore.indexes.json` in the same PR (indexes are applied on release, not by you).
- Inequality filters (`>=`, `!=`) combined with the sort `orderBy` also need an index; see
  the `ember-cloud-firestore` skill's query reference.
- `meta.params` from the same response feeds CSV/Excel `export` records; keep filters in the
  Firestore query rather than filtering in JavaScript if the export must match the list.

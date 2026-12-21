---
name: tracked-built-ins
description: tracked-built-ins and reactive collections in A3 — the package is installed but not imported; A3's convention is a @tracked field holding a plain Array/Set/Map that is replaced, never mutated. Covers that pattern, Ember's built-in @ember/reactive/collections, and the tracked-built-ins v4 API
version: 0.2.0
---

# Reactive collections in A3

## A3 reality — read this first

- `tracked-built-ins` (^4.1) is in `package.json`, but **no file in `app/` or `tests/` imports it**.
  Do not introduce `TrackedArray`/`TrackedSet`/`TrackedMap`/`TrackedObject` to follow "the A3 pattern",
  because there isn't one.
- The A3 convention: put a plain `Array`, `Set` or `Map` in a `@tracked` field and **replace it** on every
  change. `@tracked` sees reassignment, not in-place mutation (`push`, `add`, `set`, `delete`).

```ts
// app/services/recent-records.ts
@tracked favorites: Loggable[] = [];
@tracked recents: Loggable[] = [];

favorite = (record: Loggable) => {
  this.favorites = [...this.favorites, record];
  this.write();
};

unfavorite = (record: Loggable) => {
  this.favorites = this.favorites.filter((favorite) => favorite !== record);
  this.write();
};
```

```ts
// app/components/modals/create-membership-workbench.gts
@tracked coveredHits = new Set<string>();
@tracked lockedFields = new Set<QuestionKey>();

// later — build a new Set, then assign it
this.lockedFields = locked;
// reset
this.lockedFields = new Set();
```

```ts
// app/services/remediation-enrollments.ts: build the Map locally, assign once
@tracked productBuckets: ReadonlyMap<string, PlanBucket> = new Map();

setProducts(products: readonly ProductModel[]): void {
  const buckets = new Map<string, PlanBucket>();
  for (const product of products) {
    // … buckets.set(id, bucket)
  }
  this.productBuckets = buckets;
}
```

Other real copies of the pattern: `app/components/csv-import.gts` (`this.tags = [...this.tags, tag]`),
`app/components/enrollment-log-attach.gts` (`this.chosen = this.chosen.filter(…)`),
`app/components/tma/purl-send/contacts.gts` (`@tracked covered = new Set<string>()`).

### Rules for new code

1. Default to `@tracked field = [] / new Set() / new Map()` plus reassignment, like the files above.
2. Never call `.push()`, `.splice()`, `.add()`, `.set()`, or `.delete()` on a `@tracked` collection and expect
   a re-render. Copy it, change the copy, assign it.
3. Typing a `Map`/`Set` field as `ReadonlyMap`/`ReadonlySet` (as `remediation-enrollments.ts` does) makes the
   compiler reject accidental in-place mutation.
4. If you truly need in-place mutation (a large collection where copying hurts), raise it in review first. Ember 6.9
   ships its own reactive collections (below), which avoids adding a new dependency.

## If in-place mutation is really needed

### Ember built-ins: `@ember/reactive/collections` (Ember 6.9)

```ts
import { trackedArray, trackedMap, trackedObject, trackedSet } from '@ember/reactive/collections';

class Example {
  ids = trackedSet<string>();        // .add/.delete re-render readers
  rows = trackedArray<string>([]);   // copies the input, so the original stays untracked
}
```

Also exported: `trackedWeakMap`, `trackedWeakSet`. Not used in A3 today.

### tracked-built-ins v4 API (installed, unused)

```ts
import {
  TrackedArray,
  TrackedMap,
  TrackedObject,
  TrackedSet,
  TrackedWeakMap,
  TrackedWeakSet,
  tracked, // function form: tracked([]) → TrackedArray, tracked(new Set()) → TrackedSet, …
} from 'tracked-built-ins';

const items = new TrackedArray<string>(['a']);
items.push('b'); // re-renders anything that read `items`

const byId = new TrackedMap<string, number>();
byId.set('x', 1);

const form = new TrackedObject({ name: '' });
form.name = 'Jane';
```

Notes:

- A `TrackedArray` field does not need `@tracked` unless you also reassign the field itself.
- `tracked` from `tracked-built-ins` is a different function from `tracked` in `@glimmer/tracking`. Don't
  import both under the same name.

## Related

- `ember-core` skill: autotracking and `@tracked` basics.
- `ember-local-storage` skill: `@localStorage` fields follow the same rule. The decorator stores a frozen copy,
  so assign a new value instead of mutating.

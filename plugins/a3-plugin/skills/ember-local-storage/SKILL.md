---
name: ember-local-storage
description: ember-local-storage-decorator 0.3 reference for A3. Covers the default-imported @localStorage decorator for persisting UI state (theme, dismissed welcome alerts, displayed list columns, favorites, impersonation token), property-name keys shared across classes, frozen values, and clearLocalStorageCache/initalizeLocalStorageKey in tests
version: 0.2.0
---

# ember-local-storage-decorator in A3

`ember-local-storage-decorator` 0.3 provides a `@localStorage` field decorator. The field is tracked, persisted to `window.localStorage` as JSON, and kept in sync across browser tabs. A3 routes all `localStorage` reads and writes through it. Nothing in `app/` calls `window.localStorage` directly.

## Import: default export only

```ts
import localStorage from 'ember-local-storage-decorator';
```

There is no named `{ localStorage }` export. A3's type shim (`types/ember-local-storage-decorator/index.d.ts`) declares:

```ts
export default function localStorage(_target: unknown, _propertyKey: PropertyKey): void;
export function clearLocalStorageCache(): void;
export function initalizeLocalStorageKey(key: string): void; // sic: "initalize"
```

## Usage: bare decorator, key = property name

```ts
@localStorage theme: Theme = 'light';
@localStorage dismissWelcome = false;
@localStorage formerToken: string | null = null;
@localStorage enrollmentDisplayedAttributes = listAttributes.enrollment;
@localStorage favoriteLearningModules: string[] = [];
```

- The storage key is the **property name, in camelCase** (`dismissWelcome`, not `a3:dismiss-welcome`). At runtime the addon also accepts `@localStorage('custom-key')`, but A3's shim types only the bare form, so the factory form won't type-check. Every A3 call site uses the bare form.
- The initializer is the default. It is returned whenever the stored value is `null`/missing and is **not** written to storage until you assign the field.
- Works anywhere a class field does: components, controllers, services, route-template classes (`app/templates/**/*.gts`), and even a model (`app/models/learning-module.ts`).

## Same name = same value, everywhere

The cache is one module-level `TrackedMap` keyed on the storage key. Any two classes that declare the same property name read and write **the same entry**, and both re-render when it changes. A3 relies on this:

| Key | Declared in |
|---|---|
| `theme` | `app/templates/application.gts` (applies it with the DS `theme` helper), `authenticated/settings/appearance.gts` (the picker), `application-loading.gts`, `application-error.gts`, `components/admin-nav.gts`, `components/authenticated-nav.gts`, `services/chart-theme.ts` (re-themes ECharts) |
| `formerToken` | `controllers/admin/users/index.ts` (impersonate), `templates/application.gts` (de-impersonate), `components/banners/impersonation.gts`, `templates/admin/users/user.gts`, `templates/tma-admin/agents/agent.gts` |
| `enrollmentDisplayedAttributes` | several enrollment list controllers and templates, plus `components/csv-import.gts` |
| `contractDisplayedAttributes` | the contract list controllers |

So **pick the name deliberately**:
- To share state, reuse the exact existing name and type, e.g. `@localStorage theme: Theme = 'light';` with `import type { Theme } from '@trusted-american/ember/helpers/theme';`.
- For new, independent state, choose a name that is unique across `app/`. Grep `@localStorage <name>` first.

Existing families to follow: `dismiss<Thing>Welcome` (dismissible welcome alerts/modals), `<model>DisplayedAttributes` (list column choice, default from `a3/utils/list-attributes`), `<model>SortBy`, `hide<Thing>`, `favorite<Things>`.

## Values are frozen: reassign, never mutate

The addon stores `JSON.stringify(value)` and returns a **deep-frozen** parse of it. Mutating in place throws in strict mode and never persists. Always assign a new value. From `app/models/learning-module.ts`:

```ts
@localStorage favoriteLearningModules: string[] = [];

favorite = () => {
  this.favoriteLearningModules = [...this.favoriteLearningModules, this.id!];
};

unfavorite = () => {
  this.favoriteLearningModules = this.favoriteLearningModules.filter((id) => id !== this.id);
};
```

Only store JSON-serializable data: no `Date`, `Map`, `Set`, or records. `app/services/recent-records.ts` stores `{ type, id }` references (`favoriteRecords`) and reloads the records with `store.request(findRecord(...))`.

## Binding from templates

The field is tracked, so ordinary patterns work:

```gts
@onChange={{fn (mut this.theme)}}
@onDisplayedAttributes={{fn (mut @controller.enrollmentDisplayedAttributes)}}
```

## What not to put in localStorage

Anything another device or user must see belongs in Firestore. Secrets (other than the existing `formerToken` impersonation flow) do not belong here. Neither does anything whose loss would break a flow: users clear storage, and private windows start empty.

## Testing

The decorator reads each key into its cache **when the class is defined** and never rereads `localStorage` after that. Clearing `localStorage` alone does not reset state between tests.

```ts
import { clearLocalStorageCache, initalizeLocalStorageKey } from 'ember-local-storage-decorator';

// fresh defaults (tests/integration/components/modals/welcome-test.gts)
hooks.beforeEach(function () {
  localStorage.clear();
  clearLocalStorageCache();
});

// seeded value (tests/integration/components/banners/impersonation-test.gts)
hooks.beforeEach(function () {
  localStorage.setItem('formerToken', JSON.stringify('test')); // must be JSON
  clearLocalStorageCache();
  initalizeLocalStorageKey('formerToken');
});
hooks.afterEach(function () {
  localStorage.clear();
  clearLocalStorageCache();
});
```

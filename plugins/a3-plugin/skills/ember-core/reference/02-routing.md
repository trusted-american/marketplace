## 2. Routing

### 2.1 Router Map (`app/router.ts`)

```ts
import EmberRouter from '@embroider/router';
import config from 'a3/config/environment';

export default class Router extends EmberRouter {
  location = config.locationType;
  rootURL = config.rootURL;
}

Router.map(function () {
  this.route('authenticated', { path: '/a3' }, function () {
    this.route('clients', { path: '/contacts' }, function () {
      this.route('client', { path: '/:client_id' }, function () {
        this.route('enrollments');
        this.route('quotes');
        this.route('health');
        this.route('files');
      });
    });
    // …
    this.route('not-found', { path: '/*path' });
  });
  // admin, tma, tma-admin (path '/tma/admin'), public routes …
});
```

- Route **names** and **paths** differ in places: `clients` → `/contacts`, `users` →
  `/agents`, `purls` → `/forms`, `marketing-events` → `/upcoming-trainings`,
  `inquiries` → `/commissions-inquiries`. Templates, tests, and `transitionTo` use names.
- Dynamic segments are `:<model>_id` (`client_id`, `agency_id`, `user_id`).
- Each tree (`authenticated`, `admin`, `tma`, `tma-admin`) ends with a `not-found` wildcard.
- Read `app/router.ts` before adding a route; insert it next to its siblings.

### 2.2 Route Hooks

| Hook | A3 use |
|------|--------|
| `beforeModel(transition)` | auth/onboarding gates on tree roots; ability guards on sections |
| `model(params)` | load data with `this.store.request(...)` |
| `afterModel(model)` | side effects that need the model, e.g. `this.recentRecords.add(agency)` |
| `setupController` / `resetController` | controller state; `PaginatedRoute.resetController` clears selection and cursors |
| `redirect`, `serialize`, `buildRouteInfoMetadata` | rarely used in A3 |

Order: parent `beforeModel` → `model` → `afterModel`, then the child's, then
`resetController` on exiting routes, `setupController` on entering ones, then render. A
rejected hook aborts the transition into the nearest error substate.

### 2.3 Loading Data — `store.request`

```ts
// app/routes/authenticated/clients/client.ts
import Route from '@ember/routing/route';
import { service } from '@ember/service';
import type { LegacyQueryArray } from '@warp-drive/core/reactive';
import { query as _query, findRecord } from '@warp-drive/legacy/compat/builders';
import type ClientModel from 'a3/models/client';
import type StateModel from 'a3/models/state';
import type Store from 'a3/services/store';
import { type Query, orderBy, query } from 'firebase/firestore';

interface Model {
  client: ClientModel;
  states: LegacyQueryArray<StateModel>;
}

export default class AuthenticatedClientsClientRoute extends Route<Model> {
  @service declare store: Store;

  async model({ client_id }: { client_id: string }) {
    const [{ content: client }, { content: states }] = await Promise.all([
      this.store.request(findRecord<ClientModel>('client', client_id)),
      this.store.request(
        _query<StateModel>('state', {
          filter: (ref: Query) => query(ref, orderBy('name')),
        }),
      ),
    ]);
    return { client, states };
  }
}
```

- Builders come from `@warp-drive/legacy/compat/builders`; alias `query` to `_query` when
  Firestore's `query` is also imported.
- Destructure params (`{ client_id }`) and type `Route<Model>` with an explicit `Model`.
- Reuse parent data instead of refetching:
  `const { states } = this.modelFor('admin') as ModelFrom<AdminRoute>;`
- Multi-collection or multi-`where` queries: `buildReference: (db: Firestore) => query(collection(db, 'clients'), where(…))`
  (see `app/routes/authenticated/leads.ts`).
- Cloud Functions resources: `findRecord`/`query` from `a3/builders/functions` (see
  `app/routes/admin/contracting/documents/index.ts`).
- Never `store.findRecord/query/findAll` — 0 uses in `app/routes`.

### 2.4 Guards

Tree roots (`authenticated.ts`, `admin.ts`, `tma.ts`, `tma-admin.ts`) call
`this.session.requireAuthentication(transition, 'login')` and redirect to `onboarding` /
`index`. Sections check abilities and throw a sentinel the error template recognises:

```ts
// app/routes/admin/agencies.ts
import Route from '@ember/routing/route';
import { service } from '@ember/service';
import type Abilities from 'ember-can/services/abilities';

export default class AdminAgenciesRoute extends Route {
  @service declare abilities: Abilities;

  beforeModel() {
    if (this.abilities.cannot('read agency')) {
      throw new Error('ability-denied');
    }
  }
}
```

TMA pages extend `GatedTmaRoute` (`app/routes/tma/-gated.ts`); a subclass that defines
`beforeModel` **must** call `super.beforeModel()`.

### 2.5 Loading and Error Substates

Ember looks up `<route>-loading` / `<route>/loading` (and `-error` / `/error`) up the tree.
A3 ships many of each. Loading templates are all the same shape:

```gts
// app/templates/admin/agencies/loading.gts
import { MainBody, Spinner } from '@trusted-american/ember';
import { breadcrumb } from 'ember-breadcrumb-trail';
import { t } from 'ember-intl';
import { pageTitle } from 'ember-page-title';

<template>
  {{pageTitle "…"}}
  {{breadcrumb "…"}}

  <MainBody @isCentered={{true}}>
    <Spinner @isLarge={{true}} @loadingLabel={{t "loading"}} />
  </MainBody>
</template>
```

Error templates receive the error as `@model` — see `reference/17-error-handling-patterns.md`.

### 2.6 Query Params and Pagination

Query params are declared on the **route** (`queryParams = { x: { refreshModel: true } }`)
and backed by `@tracked` fields on the controller. Ember merges route-declared params into
the controller's, so `PaginatedController`s don't repeat the list; `queryParams` on a
controller only adds type info, e.g. `queryParams = [{ email: { type: 'boolean' } }] as const`.

List pages extend the A3 base classes:

```ts
// app/routes/admin/agencies/index.ts (abridged)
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

- `PaginatedRoute` / `buildPaginatedQuery` / `PAGE_SIZE` (20): `app/routes/-paginated.ts`.
  Cursor-based (`startAfter` / `endBefore`), not page numbers.
- `PaginatedController<T, M>` (`app/controllers/-paginated.ts`) owns `sortBy`,
  `sortAscending`, cursors, `selected`, and `setFilter` / `setSort` / `next` / `previous`.
- Extra filters: extend `PaginatedParams`, add each to the route's `queryParams` and a
  `@tracked` field on the controller (see `app/routes/authenticated/leads.ts` +
  `app/controllers/authenticated/leads.ts`).
- Templates pass `@canNext` / `@canPrevious` from `meta.hasMore` and
  `@onNext={{@controller.next}}` (see `app/templates/admin/agencies/index.gts`).

### 2.7 Transitions

```ts
this.router.transitionTo('admin.agencies.agency', agency.id!);
this.router.transitionTo('admin.search', {
  queryParams: { _type: ['agency'], query, page: 0 },
});
```

`Transition` (`@ember/routing/transition`) exposes `to`/`from` (`RouteInfo`), `abort()`,
`retry()`, `isAborted`, `promise`, `data`. `ApplicationRoute.error` reads `{ to }` to skip
Sentry for the `session` route.

### 2.8 Links

```gts
import { hash } from '@ember/helper';
import { LinkTo } from '@ember/routing';
import { t } from 'ember-intl';

<template>
  <LinkTo @route="authenticated.clients.client" @model={{@client.id}}>
    {{@client.name}}
  </LinkTo>
  <LinkTo @route="authenticated.clients" @query={{hash isReferredBy=true}}>
    {{t "…"}}
  </LinkTo>
</template>
```

`@models={{array a b}}` for several segments; `@current-when` to widen the active match.
For styled links prefer the DS `Link` component or `Button` with `@route`.

---
name: route-template
description: Template for generating A3 route files and GTS route templates — store.request builders, destructured params, typed Route<Model>, ability guards, global ModelFrom, interface XSignature + satisfies TOC, pageTitle + breadcrumb, MainBody + Heading
---

# Route + GTS Route Template

Add the route to `app/router.ts` next to its siblings first. Route **names** are what files
and `transitionTo` use (`authenticated.clients` is the `/a3/contacts` path).

## Detail Route (`app/routes/{{routePath}}.ts`)

```ts
import Route from '@ember/routing/route';
import { service } from '@ember/service';
import { findRecord } from '@warp-drive/legacy/compat/builders';
import type {{ModelName}}Model from 'a3/models/{{modelName}}';
import type Store from 'a3/services/store';

interface Model {
  {{modelProp}}: {{ModelName}}Model;
}

export default class {{RouteName}}Route extends Route<Model> {
  @service declare store: Store;

  async model({ {{paramName}} }: { {{paramName}}: string }) {
    const { content: {{modelProp}} } = await this.store.request(
      findRecord<{{ModelName}}Model>('{{modelName}}', {{paramName}}),
    );
    return { {{modelProp}} };
  }
}
```

Copy: `app/routes/authenticated/clients/client.ts`, `app/routes/admin/agencies/agency.ts`.

## List Route (non-paginated)

```ts
import Route from '@ember/routing/route';
import { service } from '@ember/service';
import type { LegacyQueryArray } from '@warp-drive/core/reactive';
import { query as _query } from '@warp-drive/legacy/compat/builders';
import type {{ModelName}}Model from 'a3/models/{{modelName}}';
import type Store from 'a3/services/store';
import { type Query, orderBy, query, where } from 'firebase/firestore';

interface Model {
  {{modelPropPlural}}: LegacyQueryArray<{{ModelName}}Model>;
}

export default class {{RouteName}}Route extends Route<Model> {
  @service declare store: Store;

  async model() {
    const { content: {{modelPropPlural}} } = await this.store.request(
      _query<{{ModelName}}Model>('{{modelName}}', {
        filter: (ref: Query) =>
          query(ref, where('isArchived', '==', false), orderBy('name')),
      }),
    );
    return { {{modelPropPlural}} };
  }
}
```

Paginated lists extend `PaginatedRoute` instead and get a `PaginatedController` — see
`templates/controller.md` and `app/routes/admin/agencies/index.ts`. A `where` + `orderBy` on
different fields needs a composite index in `firestore.indexes.json`.

## Section Guard (parent route, when an ability gates the section)

```ts
import Route from '@ember/routing/route';
import { service } from '@ember/service';
import type Abilities from 'ember-can/services/abilities';

export default class {{RouteName}}Route extends Route {
  @service declare abilities: Abilities;

  beforeModel() {
    if (this.abilities.cannot('read {{modelName}}')) {
      throw new Error('ability-denied');
    }
  }
}
```

The tree's `error.gts` renders `<AccessDenied />` for `ability-denied`. TMA pages extend
`GatedTmaRoute` from `a3/routes/tma/-gated` and call `super.beforeModel()` if they override it.

## GTS Route Template (`app/templates/{{routePath}}.gts`)

```gts
import type { TOC } from '@ember/component/template-only';
import { Heading, MainBody } from '@trusted-american/ember';
import Viewers{{ModelName}} from 'a3/components/viewers/{{modelName}}';
import type {{RouteName}}Route from 'a3/routes/{{routePath}}';
import { breadcrumb } from 'ember-breadcrumb-trail';
import { t } from 'ember-intl';
import { pageTitle } from 'ember-page-title';

interface {{RouteName}}Signature {
  Args: {
    model: ModelFrom<{{RouteName}}Route>;
  };
}

<template>
  {{pageTitle (t "routes.{{translationPath}}.title")}}
  {{breadcrumb (t "routes.{{translationPath}}.title") route="{{routeName}}"}}

  <MainBody>
    <Heading @title={{t "routes.{{translationPath}}.title"}} />

    <Viewers{{ModelName}} @model={{@model.{{modelProp}}}} />
  </MainBody>
</template> satisfies TOC<{{RouteName}}Signature>;
```

- `ModelFrom` is **global** (`types/global.d.ts`) — do not import it.
- Add `controller: {{RouteName}}Controller` to `Args` when a controller exists.
- Detail pages title/breadcrumb with the record:
  `{{breadcrumb @model.agency.name route="admin.agencies.agency" model=@model.agency.id}}`.
- A parent route with only children uses a template that sets the section breadcrumb and
  `{{outlet}}` (`app/templates/admin/agencies.gts`).
- Page needs state or actions but no query params → make the template a **class component**
  (`export default class {{RouteName}} extends Component<{{RouteName}}Signature>`) instead of
  adding a controller — see `app/templates/authenticated/services/logo-designs.gts`.
- Loading/error siblings: copy `app/templates/admin/agencies/loading.gts` and
  `app/templates/admin/clients/client-error.gts`.

## Variables

- `{{routePath}}` — file path (`authenticated/clients/client`); `{{routeName}}` — dotted name
  (`authenticated.clients.client`)
- `{{RouteName}}` — path in PascalCase (`AuthenticatedClientsClient`)
- `{{modelName}}` — model name (`client`); `{{ModelName}}` — class prefix (`Client`)
- `{{modelProp}}` / `{{modelPropPlural}}` — keys in the returned model hash
- `{{paramName}}` — the router's dynamic segment (`client_id`)
- `{{translationPath}}` — camelCase path under `translations/routes/en-us.yml`
  (`authenticated.services.logoDesigns`)

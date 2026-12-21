---
name: controller
description: Template for A3 controllers — only for query-param pages; list pages extend PaginatedController (cursor pagination, sort, filters) paired with a PaginatedRoute; page state without query params belongs in a class-based route template instead
---

# Controller Template (query-param pages only)

Create a controller only when the page has URL query params — in A3 that is almost always a
paginated list. Page state or actions **without** query params go in a class-component
route template (`app/templates/authenticated/services/logo-designs.gts`), not a controller.

Copy the trio `app/routes/admin/agencies/index.ts` + `app/controllers/admin/agencies/index.ts`
+ `app/templates/admin/agencies/index.gts`; with extra filters,
`app/routes/authenticated/leads.ts` + `app/controllers/authenticated/leads.ts`.

## Route (`app/routes/{{routePath}}.ts`)

```ts
import type { LegacyQueryArray } from '@warp-drive/core/reactive';
import { query } from '@warp-drive/legacy/compat/builders';
import type {{ModelName}}Model from 'a3/models/{{modelName}}';
import type { Query } from 'firebase/firestore';
import PaginatedRoute, {
  type PaginatedParams,
  buildPaginatedQuery,
} from '{{relativePathToRoutesRoot}}/-paginated';

interface Model {
  {{modelPropPlural}}: LegacyQueryArray<{{ModelName}}Model>;
}

export default class {{RouteName}}Route extends PaginatedRoute<Model, {{ModelName}}Model> {
  queryParams = {
    sortBy: { refreshModel: true },
    sortAscending: { refreshModel: true },
    startAfter: { refreshModel: true },
    endBefore: { refreshModel: true },
  };

  async model(params: PaginatedParams) {
    const { content: {{modelPropPlural}} } = await this.store.request(
      query<{{ModelName}}Model>('{{modelName}}', {
        filter: (ref: Query) => buildPaginatedQuery(params, ref),
      }),
    );
    return { {{modelPropPlural}} };
  }
}
```

`PaginatedRoute` already injects `store` and resets selection/cursors in `resetController`.
Extra filters: declare `interface Params extends PaginatedParams { status?: … }`, pass it as
the third type argument, add each filter to `queryParams`, and apply it to `ref` before
`buildPaginatedQuery(params, ref)`.

## Controller (`app/controllers/{{routePath}}.ts`)

```ts
import { action } from '@ember/object';
import type RouterService from '@ember/routing/router-service';
import { service } from '@ember/service';
import { tracked } from '@glimmer/tracking';
import PaginatedController from 'a3/controllers/-paginated';
import type {{ModelName}}Model from 'a3/models/{{modelName}}';
import type {{RouteName}}Route from 'a3/routes/{{routePath}}';
import type Store from 'a3/services/store';
import { confirm, notify } from 'a3/utils/form-decorators';
import { tKey } from 'ember-intl';

export default class {{RouteName}}Controller extends PaginatedController<
  {{ModelName}}Model,
  ModelFrom<{{RouteName}}Route>
> {
  @service declare router: RouterService;
  @service declare store: Store;

  // the base defaults are createdAt / descending; override only when they differ
  @tracked sortBy = 'name' as const;
  @tracked sortAscending = true;

  @tracked {{modelProp}}?: {{ModelName}}Model;

  create = () => {
    this.{{modelProp}} = this.store.createRecord<{{ModelName}}Model>('{{modelName}}', {});
  };

  view = ({{modelProp}}: {{ModelName}}Model) => {
    this.router.transitionTo('{{detailRouteName}}', {{modelProp}}.id!);
  };

  cancel = ({{modelProp}}?: {{ModelName}}Model) => {
    {{modelProp}}?.rollbackAttributes();
    this.{{modelProp}} = undefined;
  };

  @action
  @notify(
    tKey('models.{{modelKey}}.actions.save.success'),
    tKey('models.{{modelKey}}.actions.save.error'),
  )
  async save({{modelProp}}: {{ModelName}}Model) {
    await {{modelProp}}.save();
    this.cancel({{modelProp}});
    await this.model.{{modelPropPlural}}.update();
  }

  @action
  @confirm(tKey('models.{{modelKey}}.actions.delete.confirm'))
  @notify(
    tKey('models.{{modelKey}}.actions.delete.success'),
    tKey('models.{{modelKey}}.actions.delete.error'),
  )
  async delete({{modelProp}}: {{ModelName}}Model) {
    await {{modelProp}}.destroyRecord();
    await this.model.{{modelPropPlural}}.update();
  }
}

declare module '@ember/controller' {
  interface Registry {
    '{{routePath}}': {{RouteName}}Controller;
  }
}
```

- `sortBy` must be a field the query can `orderBy` (and that has an index for any filters).
- Filters are `@tracked` fields with defaults; change them via the inherited
  `setFilter(key, value)` so cursors reset.
- Plain handlers are arrow fields; `@action` only on the decorated save/delete methods.

## Template wiring (`app/templates/{{routePath}}.gts`)

```gts
<Lists{{ModelName}}
  @model={{@model.{{modelPropPlural}}}}
  @canNext={{if @controller.endBefore true (get @model.{{modelPropPlural}}.meta "hasMore")}}
  @canPrevious={{if
    @controller.startAfter
    true
    (if @controller.endBefore (get @model.{{modelPropPlural}}.meta "hasMore") false)
  }}
  @onView={{@controller.view}}
  @onEdit={{fn (mut @controller.{{modelProp}})}}
  @onDelete={{@controller.delete}}
  @onNext={{@controller.next}}
  @onPrevious={{@controller.previous}}
/>
```

The template's Signature includes `controller: {{RouteName}}Controller` alongside
`model: ModelFrom<{{RouteName}}Route>`. Edit/create modals use `ModalsEditor` with
`@onSave={{@controller.save}} @onDelete={{@controller.delete}} @onCancel={{@controller.cancel}}`.

## Variables

- `{{routePath}}` — e.g. `admin/agencies/index`; `{{RouteName}}` — `AdminAgenciesIndex`
- `{{relativePathToRoutesRoot}}` — `../..` for `app/routes/admin/agencies/index.ts`
- `{{modelName}}` / `{{ModelName}}` / `{{modelKey}}` — `agency` / `Agency` / `agency`
- `{{modelProp}}` / `{{modelPropPlural}}` — `agency` / `agencies`
- `{{detailRouteName}}` — e.g. `admin.agencies.agency`

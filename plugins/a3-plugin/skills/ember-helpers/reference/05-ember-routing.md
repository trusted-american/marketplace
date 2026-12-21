## @ember/routing

### `LinkTo`

`import { LinkTo } from '@ember/routing';`

| Arg | Use |
|-----|-----|
| `@route` | route **name** (`authenticated.clients.client`, not the `/a3/contacts` path) |
| `@model` / `@models` | one dynamic segment (A3 passes the **id**: `@model={{record.id}}`) / several |
| `@query` | query params (`@query={{hash isReferredBy=true}}`) |
| `@current-when`, `@disabled`, `@activeClass` | active-state tweaks |

```gts
{{! app/components/carrier-tree.gts }}
<LinkTo @route="admin.carriers.carrier" @model={{model.id}}>
```

For styled links use the DS: `<Link>` or `<Button @label={{…}} @route="…" @model={{…}} />`
(both accept `@route`, `@model`, `@query`, `@href`). Route names to remember:
`authenticated.clients` (`/a3/contacts`), `authenticated.users` (`/a3/agents`),
`admin.inquiries` (`/admin/commissions-inquiries`), `tma.purls` (`/tma/forms`),
`tma-admin.*` (`/tma/admin/*`).

### `RouterService`

`import type RouterService from '@ember/routing/router-service';` then
`@service declare router: RouterService;`

```ts
// app/controllers/admin/agencies/index.ts
view = (agency: AgencyModel) => {
  this.router.transitionTo('admin.agencies.agency', agency.id!);
};

search = (query?: string) => {
  if (!query) {
    return;
  }
  this.router.transitionTo('admin.search', {
    queryParams: { _type: ['agency'], query, page: 0 },
  });
};
```

Also: `replaceWith`, `urlFor`, `isActive`, `recognize`, `currentURL`, `currentRouteName`,
`on('routeWillChange' | 'routeDidChange', fn)` (A3 tracks page views in the
`ApplicationRoute` constructor). Full API: `ember-core` →
`reference/03-router-service-complete-api.md`.

---
name: ember-page-title-breadcrumbs
description: ember-page-title 9 and ember-breadcrumb-trail 2 in A3. Covers the {{pageTitle}} and {{breadcrumb}} helpers that nearly every GTS route template imports, the ' · ' title separator, the design-system BreadcrumbTrail rendered by the admin/authenticated/tma layouts, and the loading, error, and dynamic-model patterns
version: 0.2.0
---

# ember-page-title and ember-breadcrumb-trail in A3

Almost every route template in `app/templates/**/*.gts` starts with the same two lines: a `{{pageTitle}}` and a `{{breadcrumb}}`. Both are **template helpers imported into the GTS file**. Route classes never define titles or breadcrumbs: there is no `breadcrumb = {…}` on a route, and nothing in `app/routes/` touches either addon.

```gts
import { breadcrumb } from 'ember-breadcrumb-trail';
import { t } from 'ember-intl';
import { pageTitle } from 'ember-page-title';

<template>
  {{pageTitle (t "models.client.plural")}}
  {{breadcrumb (t "models.client.plural") route="admin.clients"}}

  {{outlet}}
</template>
```

This is the whole of `app/templates/admin/clients.gts`. Each nested template adds one more title token and one more crumb, so the trail and the tab title build up from the route hierarchy.

## pageTitle

- Import: `import { pageTitle } from 'ember-page-title';`. Strict mode has no dashed `{{page-title}}` form.
- Separator: `config/environment.js` sets `ENV.pageTitle = { separator: ' · ' };`. The default `prepend: true` puts the deepest route first, so a client page reads `Jane Doe · Clients · Admin · A3`. Root tokens come from `app/templates/application.gts` (`{{pageTitle (t "app.name")}}`) and from each layout (`routes.admin.title`, `routes.authenticated.title`, `routes.tma.title`, `routes.tma.admin.title`).
- Named options from the `.d.ts`: `prepend`, `front`, `replace`, `separator`. A3 doesn't use any of them. Don't start.

## breadcrumb

- Import: `import { breadcrumb } from 'ember-breadcrumb-trail';`. Signature: one positional title string, plus any named data.
- The DS `BreadcrumbTrail` reads only two named keys:
  - `route="<full.route.name>"`: links the crumb.
  - `model=<id>`: a **single** dynamic segment. A3 passes the record's **id**, not the record.
- The last crumb renders as the active (unlinked) item. Every crumb before it needs a `route` or it can't link.

```gts
{{! app/templates/admin/clients/client.gts }}
{{pageTitle @model.client.name}}
{{breadcrumb
  @model.client.name
  route="admin.clients.client"
  model=@model.client.id
}}
```

## Title sources: use translations

| Page kind | Title expression | Example file |
|---|---|---|
| Section / static page | `(t "routes.<route.path>.title")` | `app/templates/admin/accounting.gts`: `(t "routes.admin.accounting.title")` |
| Model list | `(t "models.<model>.plural")` | `app/templates/admin/clients.gts` |
| Single record | the record's display attr (`@model.client.name`) | `app/templates/admin/clients/client.gts` |
| New-record page | `(t "titles.create" model=(t "models.<model>.singular"))` | various `new.gts` templates |
| Error substate | `(t "notFound.title" model=(t "models.<model>.singular"))` | `app/templates/admin/clients/client-error.gts` |
| Loading substate | the literal `"…"` (no route) | `app/templates/admin/clients/loading.gts` |

Use the same string for the title and the crumb. When you add a new `routes.<path>.title` key, add it to `translations/routes/en-us.yml` (see the `ember-intl` skill for the namespace layout).

## Loading and error templates

Substate templates push a placeholder token and crumb so the trail doesn't jump while the model loads:

```gts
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

## Rendering the trail: DS `BreadcrumbTrail`, layouts only

The trail component comes from the design system barrel. `ember-breadcrumb-trail` exports only the `breadcrumb` and `breadcrumbs` helpers, no component.

```ts
import { BreadcrumbTrail } from '@trusted-american/ember';
```

It takes no args. Internally it renders `{{#each (breadcrumbs)}}` as a Bootstrap `nav > ol.breadcrumb` with `LinkTo` (`data-test-breadcrumb-trail`, `data-test-breadcrumb-trail-item`). The layouts already render it: `app/templates/admin.gts` (inside `main.topHeader`), `authenticated.gts`, `tma.gts`, and `tma-admin.gts`. **Don't render `<BreadcrumbTrail />` in a page template.** Only push crumbs with `{{breadcrumb}}`.

## Page components that own the title

Some TMA pages delegate the whole page to a component (`app/components/tma/pages/*.gts`). Those components call `{{pageTitle}}` and `{{breadcrumb}}` themselves with the same imports. That works because the helpers register while rendered, wherever they sit in the route's render tree.

## Testing

- Assert that the trail exists: `assert.dom('[data-test-breadcrumb-trail]').exists();` (`tests/acceptance/authenticated/index-test.ts`).
- For the tab title, use `import { getPageTitle } from 'ember-page-title/test-support';`. It is available, but no A3 test uses it yet.

## 17. Error Handling Patterns

A3 handles route errors with **error substate templates**, not per-route `error` actions.
The only route `error` action is in `app/routes/application.ts`, and it just reports:

```ts
@action
override error(error: Error, { to }: Transition): boolean {
  // exempt session route errors
  if (to?.name !== 'session') {
    captureException(error); // @sentry/ember
  }
  return true; // keep bubbling → render the error template
}
```

### 17.1 Permission Denied

Guards throw `new Error('ability-denied')` (see `reference/02-routing.md` §2.4). The tree's
error template turns that into `<AccessDenied />`; Sentry ignores it
(`ignoreErrors: ['ability-denied']` in `config/environment.js`).

```gts
// app/templates/admin/error.gts (same shape in authenticated/, tma/, tma-admin/)
import type { TOC } from '@ember/component/template-only';
import { MainBody } from '@trusted-american/ember';
import AccessDenied from 'a3/components/access-denied';
import Error from 'a3/components/error';
import { eq } from 'ember-truth-helpers';

interface AdminErrorSignature {
  Args: {
    model: Error;
  };
}

<template>
  <MainBody>
    {{#if (eq "ability-denied" @model.message)}}
      <AccessDenied />
    {{else}}
      <Error @error={{@model}} />
    {{/if}}
  </MainBody>
</template> satisfies TOC<AdminErrorSignature>;
```

### 17.2 Record Not Found

Detail routes add a sibling `<route>-error.gts` that distinguishes a missing document from
other failures:

```gts
// app/templates/admin/clients/client-error.gts (abridged)
import AdapterRecordNotFoundError from 'ember-cloud-firestore-adapter/utils/custom-errors';

const isNotFoundError = (error: Error) => error instanceof AdapterRecordNotFoundError;

<template>
  {{pageTitle (t "notFound.title" model=(t "models.client.singular"))}}
  {{breadcrumb (t "notFound.title" model=(t "models.client.singular"))}}

  <MainBody>
    {{#if (isNotFoundError @model)}}
      <Placeholder
        @icon={{get modelIcons "client"}}
        @title={{t "notFound.title" model=(t "models.client.singular")}}
        @subtitle={{t "notFound.subtitle" model=(t "models.client.singular")}}
      />
    {{else}}
      <Error @error={{@model}} />
    {{/if}}
  </MainBody>
</template> satisfies TOC<AdminClientsClientErrorSignature>;
```

Unknown URLs hit each tree's `not-found` wildcard route.

### 17.3 Lookup Order

For an error in `admin.clients.client`, Ember tries `admin/clients/client-error`,
`admin/clients/client/error`, `admin/clients-error`, `admin/clients/error`, `admin-error`,
`admin/error`, then `application-error`. Add the most specific template the UX needs;
the tree-level `error.gts` covers the rest.

### 17.4 Action Errors

Errors from saves and deletes are handled by the `@notify(successKey, errorKey)` decorator
(`app/utils/form-decorators.ts`), which shows the flash message and reports to Sentry — no
`try/catch` + flash boilerplate in handlers. Use `captureException` directly only for
background work that should fail quietly (e.g. `loadAccount` in `app/routes/tma.ts`).

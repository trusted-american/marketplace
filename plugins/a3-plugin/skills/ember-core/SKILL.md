---
name: ember-core
description: Ember 6.9 Octane reference for A3 — @embroider/router route map, route hooks with store.request, loading/error substates, query params via PaginatedRoute, router service, services/DI, reactivity, strict-mode templates, modifiers, runloop, destroyables, owner, and error handling
version: 0.2.0
---

# Ember.js Core Reference (Ember 6.9, as used in A3)

## How to use this skill

This file is an **index**. The detail lives in `reference/` so you load only what the
task needs. Find your topic below, read that one file, and stop. Never read the whole
`reference/` directory, and never read a reference file "for background".

| File | Covers |
|------|--------|
| `reference/02-routing.md` | Router map, route hooks, `store.request` in `model()`, ability guards, loading/error templates, query params + `PaginatedRoute`, transitions, `LinkTo` |
| `reference/03-router-service-complete-api.md` | `RouterService` API |
| `reference/04-services-dependency-injection-complete-coverage.md` | Services, `@service`, A3's services |
| `reference/05-reactivity-system-tracked-properties.md` | `@tracked`, getters, autotracking |
| `reference/07-template-syntax-gts-gjs.md` | Strict-mode template syntax |
| `reference/08-modifiers.md` | `on`, `ember-modifier` |
| `reference/09-ember-object-utilities-legacy-aware.md` | `@ember/object` (legacy-aware) |
| `reference/10-ember-runloop-complete-api.md` | `@ember/runloop` |
| `reference/11-ember-destroyable-complete-api.md` | `@ember/destroyable` |
| `reference/12-ember-owner-complete-api.md` | `@ember/owner` |
| `reference/14-component-lifecycle-glimmer.md` | Glimmer component lifecycle |
| `reference/15-ember-template-compilation-helpers.md` | Template-only components, helpers, `component`/`helper`/`modifier` currying |
| `reference/17-error-handling-patterns.md` | Route errors, `ability-denied`, not-found, Sentry |
| `reference/20-quick-reference-tables.md` | Import map and cheat sheets |

## 1. Octane in A3

- Native classes, `@tracked`, Glimmer components, strict-mode `.gts` with explicit imports.
- No classic components, mixins, observers, `computed`, or `this.get()` in new code.
- Route templates are `.gts` components — template-only (`satisfies TOC<…>`) or class-based
  when the page needs state/actions. Controllers exist mainly for query params (most extend
  `PaginatedController`).
- The router is `@embroider/router` (`app/router.ts`); `admin`, `authenticated`, `login` are
  lazy-loaded bundles.

## 2. Handlers: Arrow Fields, `@action` Only With Decorators

```ts
import { action } from '@ember/object';
import { notify } from 'a3/utils/form-decorators';
import { tKey } from 'ember-intl';

export default class ClientStatusProgress extends Component<ClientStatusProgressSignature> {
  @tracked status?: ClientModel['status'];

  // plain handler: arrow-function field, `this` is bound
  setStatus = (status: ClientModel['status']) => {
    this.status = this.args.client.status === status ? undefined : status;
  };

  // decorated method: decorators can't go on arrow fields, so @action binds it
  @action
  @notify(
    tKey('models.client.actions.save.success'),
    tKey('models.client.actions.save.error'),
  )
  async save(status: ClientModel['status']) {
    this.args.client.status = status;
    await this.args.client.save();
  }
}
```

(Abridged from `app/components/client-status-progress.gts`.) Nearly every `@action` in A3
sits on top of `@notify`, `@confirm`, `@loading`, or `@checkValidity`.

## 3. Boot Sequence in A3

1. `app/app.ts` — imports `@warp-drive/ember/install`, loads `deprecation-workflow` in dev,
   calls `setBuildURLConfig` (Cloud Functions host), inits Sentry (production) and Intercom,
   `extendResolver` from ember-can.
2. `loadInitializers(...)` runs, but A3 has **no** `app/initializers/` or
   `app/instance-initializers/` — boot work lives in `app/app.ts` and `ApplicationRoute`.
3. `app/routes/application.ts` constructor: `intl.setLocale('en-us')`, Firebase Messaging,
   `appUpdate.start()`, `routeDidChange` analytics. `beforeModel`: `session.setup()` then
   load the current user.
4. Tree gates: `authenticated` / `admin` / `tma` / `tma-admin` `beforeModel` →
   `session.requireAuthentication(transition, 'login')` + onboarding/role redirects.
5. Child `beforeModel` ability guards → `model()` (`store.request`) → template renders.

## 4. Testing Notes

Tests import setup from `a3/tests/helpers`, not `ember-qunit`, and integration tests are
`.gts` files rendering `<template>` directly:

```gts
import { module, test } from 'qunit';
import { setupRenderingTest } from 'a3/tests/helpers';
import { render } from '@ember/test-helpers';
import Empty from 'a3/components/empty';

module('Integration | Component | empty', function (hooks) {
  setupRenderingTest(hooks);

  test('it renders', async function (assert) {
    await render(<template><Empty @isCompact={{true}} @model="Users" /></template>);
    assert.dom().hasText('No Users');
  });
});
```

Stub a service with `this.owner.register('service:client-merges', ClientMergesStub)` (see
`tests/integration/components/admin/remediation-duplicate-contacts-test.gts`). Auth redirects
are covered in `tests/acceptance/login-test.ts` (`visit('/a3')` → `currentURL() === '/login'`).
Details: `qunit-testing`. Agents write tests; CI runs them.

## 5. Further Investigation

Pin lookups to Ember **6.9** — A3 is not on the latest release.

- Ember Guides: https://guides.emberjs.com/ (pick v6.9 in the version menu)
- Ember API: https://api.emberjs.com/ember/release (switch to 6.9)
- Ember Modifier: https://github.com/ember-modifier/ember-modifier

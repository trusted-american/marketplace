---
name: ember-concurrency
description: ember-concurrency 5 in A3 — async-arrow tasks as class fields (dropTask for buttons, restartableTask + timeout for debounced Algolia search, task for constructor loads), the imported perform helper, didCancel/cancelAll, test-time debounce of 0, and why form saves use the a3/utils/form-decorators decorators instead of tasks
version: 0.2.0
---

# ember-concurrency in A3

A3 runs `ember-concurrency` 5 (installed 5.2). Only a couple dozen files use it, mostly components
and a few controllers. **Form saves, deletes, and archives do not use tasks.** They are `@action`
methods wrapped in `@confirm` / `@loading` / `@notify` from `a3/utils/form-decorators.ts` (see the
`ember-cli-flash` skill), and their buttons spin on `model.isSaving`. Reach for a task only for the
cases below.

For the v5 API (options, derived state, `TaskInstance`, utilities, cancellation), see
`reference/api-v5.md`.

## Defining tasks

Tasks are **class fields holding an async arrow function**. The
`ember-concurrency/async-arrow-task-transform` Babel plugin, registered in `ember-cli-build.js`,
compiles them. `dropTask`/`restartableTask` are rewritten by that transform, not runtime exports,
so pass the async arrow directly, with no variable in between. v5 removed `@task` decorators and
generator tasks; the runtime `task()` asserts on them.

```ts
import Component from '@glimmer/component';
import { dropTask, restartableTask, task } from 'ember-concurrency';

export default class Example extends Component {
  load = task(async () => {});                     // plain: concurrent runs allowed
  runExport = dropTask(async () => {});            // ignores performs while one is running
  find = restartableTask(async (_q: string) => {}); // cancels the previous run
}
```

The concurrency policy goes in the **constructor function or an options object**, never in a chained
modifier:

```ts
// ✅
send = dropTask(async () => { /* … */ });
find = task({ restartable: true }, async (q: string) => { /* … */ });

// ❌ The async-arrow task() returns a Task, not a TaskProperty. It has no .drop()/.restartable(),
//    so this is a type error, and at runtime it throws a TypeError (".drop is not a function").
send = task(async () => { /* … */ }).drop();
```

`enqueueTask` and `keepLatestTask` exist too, but A3 doesn't use them or `maxConcurrency`. v5 has
no `taskGroup` export.

## The A3 patterns

### 1. Button that must not double-submit: `dropTask` + `perform`

Modeled on `app/components/modals/contract-export.gts`:

```gts
import { on } from '@ember/modifier';
import Component from '@glimmer/component';
import { Button } from '@trusted-american/ember';
import { dropTask } from 'ember-concurrency';
import perform from 'ember-concurrency/helpers/perform';
import { t } from 'ember-intl';

interface ExportButtonSignature {
  Args: { onExport: () => Promise<void> };
}

// Trimmed from the footer of app/components/modals/contract-export.gts
export default class ExportButton extends Component<ExportButtonSignature> {
  runExport = dropTask(async () => {
    await this.args.onExport();
  });

  <template>
    <Button
      @label={{t "buttons.export"}}
      @color="primary"
      @isLoading={{this.runExport.isRunning}}
      disabled={{this.runExport.isRunning}}
      {{on "click" (perform this.runExport)}}
    />
  </template>
}
```

- Import `perform` from `ember-concurrency/helpers/perform`. It is a default export, and the
  dashed `{{perform}}` form does not resolve in GTS. `cancel-all` is
  `ember-concurrency/helpers/cancel-all`.
- Pass arguments with `fn`: `{{on "click" (fn (perform this.pickHit) hit)}}`
  (`modals/create-membership-workbench.gts`). The event is appended last, so a
  `dropTask(async (event: Event) => { event.preventDefault(); … })` receives it
  (`tma/purl-send/contacts.gts` `selectAll`). There is no `prevent-default` helper.
- Drive the DS button's `@isLoading` from `task.isRunning`.
- Other examples: `tma/activate-membership.gts` (`email`) and `tma/membership-payment-update.gts`
  (`send`, `copy`).

### 2. Debounced search: `restartableTask` + `timeout`

A3's Algolia-backed searches debounce this way. Each keystroke restarts the task, which cancels
the pending `timeout`, so only the last query hits the `search` service:

```ts
// app/components/form/power-select-async.gts (excerpt; searchFilters handling trimmed)
import config from 'a3/config/environment';
import { restartableTask, timeout } from 'ember-concurrency';

const TIMEOUT = config.environment === 'test' ? 0 : 600;

// class body:
_search = restartableTask(
  async (query: string): Promise<FindResponseHit<T>[]> => {
    await timeout(TIMEOUT);
    const response = await this.search.find(this.args.modelName, query);
    return response.data;
  },
);
// template: <FormPowerSelect @search={{perform this._search}} />
```

- **Always zero the debounce in tests** with
  `const X = config.environment === 'test' ? 0 : <ms>;`. Two values are in use:
  - 600 ms: `TIMEOUT` in `search-wrapper.gts` and `form/power-select-async.gts`, and
    `SEARCH_DEBOUNCE` in the two controllers below.
  - 400 ms: `DEBOUNCE` in `tma/purl-send/contacts.gts`, `tma/ticket-context-fields.gts`, and
    `modals/create-membership-workbench.gts`.
- The same pattern lives in controllers that feed a `type="search"` list filter:
  `controllers/admin/reports/contracts.ts` and `controllers/tma-admin/contacts/index.ts`
  (`searchAgents`, wired as `search=(perform @controller.searchAgents)` in the filter `hash`).
- Catch errors inside the task and return an empty result (with `captureException` from
  `@sentry/ember`) so a picker never hangs. See `searchAgents` in `controllers/admin/reports/contracts.ts`.
- Show the latest result with `task.lastSuccessful.value`, which survives re-runs
  (`components/search-wrapper.gts`).

### 3. Load on render: `task` performed from the constructor

```ts
// app/components/affiliation-picker.gts (excerpt of the class body)
constructor(owner: Owner, args: AffiliationPickerSignature['Args']) {
  super(owner, args);
  void this.load.perform();
}

load = task(async () => {
  try {
    const { userId } = this.args;
    const { content: affiliations } = await this.store.request(
      _query<AffiliationModel>('affiliation', {
        buildReference: (db: Firestore) =>
          query(
            collection(db, 'affiliations'),
            where('writingAgent', '==', doc(db, 'users', userId)),
            where('status', '==', 'active'),
          ),
      }),
    );
    this.options = await Promise.all(
      affiliations.slice().filter(({ isArchived }) => !isArchived).map(async (affiliation) => {
        // … resolves agent names into an AffiliationOption
      }),
    );
  } catch (error) {
    captureException(error);
    this.hasError = true;
  }
});
// template: @isDisabled={{this.load.isRunning}}
```

- Use `void this.task.perform()` for fire-and-forget. The task is cancelled automatically when the
  component is destroyed, so it can't write to a torn-down object.
- To abandon a load when the user navigates back inside the component, call
  `void this.load.cancelAll()` (`modals/create-membership.gts` `back`,
  `tma/ticket-context-fields.gts`).
- If you `await this.task.perform()` and a restart or teardown can cancel it, guard the rejection:

```ts
// app/components/search-wrapper.gts
try {
  await this._search.perform();
} catch (error) {
  if (!didCancel(error)) {
    throw error;
  }
}
```

### Error handling inside tasks

Tasks don't get the `@notify` safety net. A3 tasks catch their own errors, call `captureException`,
and set component state (`errorMode`, `hasError`, `loadError`) that the template renders. When a
task should show a toast, call `this.flashMessages.*` with `this.intl.t(…)` inside the `catch`
(see `ember-cli-flash`).

## When *not* to use a task

| Situation | Use instead |
|---|---|
| Save, delete, archive, or bulk-save a record | `@action @confirm/@loading/@notify` method, with `@isLoading={{@model.isSaving}}` or the `ModalsEditor` |
| Small async handler with no overlap risk | A class-field arrow function (`change = async (value) => { … }`) |
| Data a route needs | The route's `model()` hook (see the `ember-data-warp-drive` skill) |

## Testing

- No test imports from `ember-concurrency`. `timeout()` schedules through `@ember/runloop`'s
  `later`, so `await click(…)`, `fillIn`, and `settled()` wait for running tasks. With the
  debounce at 0 in the test env, nothing extra is needed.
- Assert on what the task renders (results, `@isLoading` spinners, flashes), not on task state.
- Tests run in CI and are never run locally.

## Further investigation

- Installed types: `node_modules/ember-concurrency/declarations/index.d.ts`, `…/helpers/perform.d.ts`
- https://ember-concurrency.com/docs/introduction

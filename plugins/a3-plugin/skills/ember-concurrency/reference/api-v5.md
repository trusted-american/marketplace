# ember-concurrency 5 API (as installed in A3)

Checked against `node_modules/ember-concurrency` 5.2.0 (`declarations/index.d.ts`,
`dist/index.js`, `async-arrow-task-transform.js`). For how A3 uses it, see `../SKILL.md`.

## Syntax: async arrows only

- v5 supports **only** `task(async () => {})`-style class fields, compiled by
  `ember-concurrency/async-arrow-task-transform`. A3 registers the transform in
  `ember-cli-build.js` under `babel.plugins`. The runtime `task()` asserts on anything else:
  generator functions, `@task` decorators, and `task(fn).drop()` chains.
- `dropTask`, `restartableTask`, `enqueueTask`, and `keepLatestTask` are **compile-time only**. The
  transform rewrites them to `buildTask(…, 'drop' | 'restartable' | 'enqueue' | 'keepLatest')`, and
  they are not runtime exports. Pass the async arrow **directly** as the last argument. A variable
  holding the function, or any other indirection, defeats the transform.
- Tasks must live on native classes (components, controllers, services, routes).

```ts
import { dropTask, task, timeout } from 'ember-concurrency';

// options object instead of modifier chains; keys mirror the old modifiers
poll = task({ restartable: true, maxConcurrency: 1 }, async () => {
  await timeout(1000);
});
save = dropTask(async (id: string) => {
  /* … */
});
```

Option keys (from `TaskOptions`): `restartable`, `drop`, `enqueue`, `keepLatest`,
`maxConcurrency: number`, `on` / `cancelOn` / `observes` (event and property hooks, unused in A3),
`debug`, and `onState`.

| Policy | When a new `perform()` arrives while one is running |
|---|---|
| none (`task`) | runs concurrently |
| `drop` / `dropTask` | the new instance is dropped (it is cancelled, never runs) |
| `restartable` / `restartableTask` | the running instance is cancelled and the new one starts |
| `enqueue` / `enqueueTask` | the new instance waits its turn |
| `keepLatest` / `keepLatestTask` | one runs, and only the most recent queued instance is kept |

Each policy defaults `maxConcurrency` to 1.

## `Task` (the class field)

| Member | Meaning |
|---|---|
| `perform(...args)` | Starts an instance and returns a `TaskInstance`, which is a promise |
| `cancelAll({ reason?, resetState? })` | Cancels running and queued instances. `resetState: true` also clears `last*` and `performCount` |
| `isRunning` / `isQueued` / `isIdle` | Tracked booleans for templates |
| `state` | `'running' \| 'queued' \| 'idle'` |
| `last`, `lastRunning`, `lastPerformed`, `lastSuccessful`, `lastComplete`, `lastErrored`, `lastCanceled`, `lastIncomplete` | The matching `TaskInstance`, or `null` |
| `performCount` | How many times it has been performed |

Read results with `task.lastSuccessful.value`. It keeps the previous value while a restart runs,
as `search-wrapper.gts` does.

## `TaskInstance`

`value`, `error`, `isSuccessful`, `isError`, `isCanceled`, `isDropped`, `hasStarted`,
`isFinished`, `isRunning`, and `state` (`'dropped' | 'canceled' | 'finished' | 'running' |
'waiting'`). It also has `cancel()`. Awaiting an instance that is cancelled or dropped rejects with
a `TaskCancelation` (`error.name === 'TaskCancelation'`).

## Cancellation

- An instance is cancelled when its host is destroyed (component unrendered, controller torn
  down), when a `restartable` task restarts, or by `cancelAll()` / `instance.cancel()`.
- Cancellation stops the async function at its **next `await`** on a yieldable or promise. Code
  after that point doesn't run, so state set after the `await` is never written to a dead object.
- Inside the task, cancellation is not a thrown error. The transform turns the async arrow into a
  generator that is `return()`ed, so `catch` blocks don't run and `finally` blocks do. Callers that
  `await task.perform()` should either use `void task.perform()` or filter with `didCancel(error)`:

```ts
import { didCancel } from 'ember-concurrency';

try {
  await this._search.perform();
} catch (error) {
  if (!didCancel(error)) {
    throw error;
  }
}
```

## Utilities (runtime exports)

| Export | Use |
|---|---|
| `timeout(ms)` | Cancelable sleep on the Ember runloop (`later`). Test helpers wait for it. A3's debounce primitive |
| `rawTimeout(ms)` | Native `setTimeout`. Test helpers **don't** wait for it. Don't use it in A3 |
| `all`, `allSettled`, `hash`, `hashSettled`, `race` | Cancellation-aware versions of the RSVP helpers. Cancelling the parent cancels child task instances |
| `didCancel(error)` | Type guard for `TaskCancelation` |
| `waitForEvent(obj, name)`, `waitForProperty(obj, key, value \| predicate)`, `waitForQueue(name)` | Yieldables that pause until something happens |
| `animationFrame()`, `forever()` | Next frame, or never resolve |
| `registerModifier`, `getModifier`, `hasModifier` | Custom task modifiers (unused) |

A3 imports only `task`, `dropTask`, `restartableTask`, `timeout`, and `didCancel`.

## Template helpers

```gts
import perform from 'ember-concurrency/helpers/perform';
import cancelAll from 'ember-concurrency/helpers/cancel-all';
```

`(perform this.task arg1)` returns a function that performs with the bound args plus any args the
caller adds, such as the DOM event from `{{on}}` or the query from power-select `@search`.
`(cancelAll this.task)` returns a function that cancels. Both are default exports and must be
imported in GTS.

## Testing

A3 integration tests are `.gts` files that pass args through closure locals. A3 has no `hbs`
templates and no `this.set`. Changing args after render uses a local class with `@tracked` fields
plus `await rerender()`, as in `tests/integration/components/badges/client-address-type-test.gts`.

Because `timeout()` runs on the runloop, `await click(…)` / `await fillIn(…)` / `await settled()`
wait for the task. A3 sets debounces to `0` in the test env, so no fake timers are needed. Assert
on the rendered result.

```gts
// trimmed from tests/integration/components/modals/contract-export-test.gts
import { click, render } from '@ember/test-helpers';
import ModalsContractExport from 'a3/components/modals/contract-export';
import { setupRenderingTest } from 'a3/tests/helpers';
import type { ContractExportSchema } from 'a3/utils/contract-export-schemas';
import { module, test } from 'qunit';

const WINDOW = [2022, 2023, 2024, 2025, 2026, 2027];
const SCHEMAS: ContractExportSchema[] = [
  { id: 'default', layout: 'pivot', columns: ['agent', 'statesLatest'], years: WINDOW },
];
const noop = () => {};

module('Integration | Component | modals/contract-export', function (hooks) {
  setupRenderingTest(hooks);

  test('Export hands over the preset (runs the dropTask)', async function (assert) {
    let exported: ContractExportSchema | undefined;
    const onExport = async (schema: ContractExportSchema) => {
      exported = schema;
      await Promise.resolve();
    };

    await render(
      <template>
        <ModalsContractExport
          @title="Export Contracts"
          @years={{WINDOW}}
          @schemas={{SCHEMAS}}
          @onExport={{onExport}}
          @onClose={{noop}}
        />
      </template>,
    );

    await click('[data-test-contract-export-submit]'); // settles once runExport finishes

    assert.strictEqual(exported?.id, 'default');
  });
});
```

To test an arg that changes after render, such as a `@query` that drives a restartable search,
hold it on a local `@tracked` class, assign the new value, then `await rerender()`. The pattern is
in `tests/integration/components/badges/client-address-type-test.gts`.

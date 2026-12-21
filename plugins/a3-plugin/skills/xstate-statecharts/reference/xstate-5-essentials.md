# XState 5 essentials (for machines bigger than A3's current two)

Nothing in A3 uses these features yet. The two existing machines are plain `createMachine` with `initial`,
`states`, and `on`. Reach for the APIs below only when a new UI flow needs them, and keep async side effects in the
component (call `state.send`) unless the machine really has to own them.

All imports are from `'xstate'`.

## Typed machines with `setup()`

`setup()` is the v5 way to declare types and named implementations up front. `createMachine` alone works but
infers less.

```ts
import { assign, setup } from 'xstate';

interface Ctx {
  attempts: number;
  error?: string;
}

type Ev = { type: 'SUBMIT' } | { type: 'RETRY' } | { type: 'RESET' } | { type: 'FAIL'; message: string };

export const SubmitMachine = setup({
  types: {
    context: {} as Ctx,
    events: {} as Ev,
  },
  guards: {
    canRetry: ({ context }) => context.attempts < 3,
  },
  actions: {
    recordFailure: assign({
      attempts: ({ context }) => context.attempts + 1,
      error: ({ event }) => (event.type === 'FAIL' ? event.message : undefined),
    }),
  },
}).createMachine({
  id: 'submit',
  initial: 'idle',
  context: { attempts: 0 },
  states: {
    idle: { on: { SUBMIT: 'submitting' } },
    submitting: {
      on: {
        FAIL: { target: 'failed', actions: 'recordFailure' },
      },
    },
    failed: {
      on: {
        RETRY: { target: 'submitting', guard: 'canRetry' },
        RESET: { target: 'idle', actions: assign({ attempts: 0, error: undefined }) },
      },
    },
  },
});
```

Key points:

- `context` is only changed by `assign(...)` actions. Never mutate `snapshot.context`.
- Transitions are `'target'` or `{ target, guard, actions, reenter }`. An array of those is tried in order, and the
  first whose guard passes wins.
- Event payloads ride on the event object: `send({ type: 'FAIL', message })`. With ember-statechart-component, a bare
  string `send('RESET')` only works for payload-free events.
- `assertEvent(event, 'FAIL')` narrows the event type inside an action or guard.

## Guards

```ts
import { and, not, or, stateIn } from 'xstate';

on: {
  SUBMIT: [
    { target: 'submitting', guard: and(['isValid', not('isLocked')]) },
    { target: 'invalid' },
  ],
}
// inline guard: guard: ({ context, event }) => boolean
// stateIn('#submit.failed'): true when that state is active (useful in parallel states)
```

## Actions

- `entry` / `exit` on a state node run when it is entered or left. Transition `actions` run during the transition.
- Built-in action creators: `assign`, `raise` (send an event to self), `sendTo`, `emit`, `log`, `cancel`,
  `spawnChild`, `stopChild`, `enqueueActions` (choose actions conditionally at runtime).
- Implementations can be inline functions (`({ context, event }) => { … }`) or names registered in `setup({ actions })`.

## Invoking async work: `invoke` + `fromPromise`

```ts
import { assign, fromPromise, setup } from 'xstate';

const LoadMachine = setup({
  actors: {
    // fromPromise<Output, Input>
    load: fromPromise<{ name: string }, { id: string }>(async ({ input, signal }) => {
      const response = await fetch(`/example/${input.id}`, { signal });
      return (await response.json()) as { name: string };
    }),
  },
}).createMachine({
  initial: 'loading',
  context: { name: '' },
  states: {
    loading: {
      invoke: {
        src: 'load',
        input: () => ({ id: 'x' }),
        onDone: { target: 'ready', actions: assign({ name: ({ event }) => event.output.name }) },
        onError: { target: 'error' },
      },
    },
    ready: {},
    error: {},
  },
});
```

The invoked actor stops (and `signal` aborts) when its state is exited. Other actor creators include
`fromCallback`, `fromObservable`, and `fromTransition`. In A3, prefer doing the fetch or save in a component method
and calling `send`, as `address-validator.gts` does. That keeps services, `@notify`, and Sentry handling in the
usual place.

## Delays

```ts
states: {
  saved: {
    after: { 3000: 'idle' }, // or a named delay registered in setup({ delays })
  },
}
```

Under ember-statechart-component the timer runs on Ember's runloop, so tests that `await settled()` wait for it.

## State node types

```ts
states: {
  editing: {                       // compound: needs `initial`
    initial: 'name',
    states: { name: {}, address: {}, hist: { type: 'history' } },
  },
  panels: {                        // parallel: all children active at once
    type: 'parallel',
    states: {
      sidebar: { initial: 'open', states: { open: {}, closed: {} } },
      detail: { initial: 'empty', states: { empty: {}, loaded: {} } },
    },
  },
  done: { type: 'final' },
}
```

- Nested match: `state.matches("editing.address")` (dotted path) in templates. In TS, `snapshot.matches({ editing: 'address' })`.
- `always: [{ target, guard }]` gives eventless transitions, checked on entry and after every event.
- `tags: ['busy']` on several states, then `snapshot.hasTag('busy')` replaces a long `or` of `matches` calls.
- `snapshot.can({ type: 'SUBMIT' })` reports whether an event would cause a transition (handy for disabling buttons).

## Unit-testing a machine without rendering

```ts
import { module, test } from 'qunit';
import { createActor } from 'xstate';
import { SubmitMachine } from 'a3/utils/submit-machine'; // wherever the machine is exported from

module('Unit | Utility | submit-machine', function () {
  test('retries up to the limit', function (assert) {
    const actor = createActor(SubmitMachine).start();
    actor.send({ type: 'SUBMIT' });
    actor.send({ type: 'FAIL', message: 'x' });
    assert.true(actor.getSnapshot().matches('failed'));
    assert.strictEqual(actor.getSnapshot().context.attempts, 1);
    actor.stop();
  });
});
```

`a3/utils/submit-machine` is illustrative. A3's existing machines are module-private consts inside their component
files and are tested through rendering only. Export a machine only if you unit-test it. Use `waitFor(actor, predicate)`
from `xstate` to await a snapshot after async work.

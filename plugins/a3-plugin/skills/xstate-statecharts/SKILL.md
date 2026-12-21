---
name: xstate-statecharts
description: XState 5 + ember-statechart-component 7 reference for A3 — machines created with createMachine render directly as components (<Machine as |state|>), with state.matches/state.send in GTS templates. Covers A3's two real machines (address-validator, recent-records), setup, the yielded API, testing, and condensed XState 5 essentials
version: 0.2.0
---

# XState 5 + ember-statechart-component in A3

## A3 reality — read this first

- Installed: `xstate` 5.x and `ember-statechart-component` 7.1.
- There are **two** machines in A3, both small, inline, and event-only (no context, guards, actions, or invoked actors):
  - `app/components/address-validator.gts`: `AddressValidationMachine` (`idle → validating → found | foundAlternative | notFound | error`)
  - `app/components/recent-records.gts`: `VisibilityMachine` (`collapsed ⇄ expanded` on `TOGGLE`)
- **There is no `useMachine`.** ember-statechart-component 7 makes every `StateMachine` *render as a component*. You
  put the machine in the template and get a reactive `state` object as the block param.
- Async work (fetches, saves) stays in **component methods**, which call `state.send(...)` to move the machine.
  Copy that split. For a simple loading flag, use `@tracked` or ember-concurrency instead of a machine.

## Setup (already done, don't repeat)

`app/app.ts` imports the addon for its side effect, which registers a component manager on `StateMachine.prototype`:

```ts
import 'ember-statechart-component';
```

There is no initializer, service, or per-component registration.

## The pattern

Define the machine at module scope with `createMachine`, then render it. This is a complete component modeled on
`app/components/recent-records.gts`:

```gts
import type { TOC } from '@ember/component/template-only';
import { fn } from '@ember/helper';
import { on } from '@ember/modifier';
import { faAngleDown, faAngleUp } from '@fortawesome/free-solid-svg-icons';
import { Card, Icon } from '@trusted-american/ember';
import { createMachine } from 'xstate';

/* TODO: unlint */
// eslint-disable-next-line @typescript-eslint/no-unsafe-assignment
const VisibilityMachine = createMachine({
  id: 'visibility',
  initial: 'collapsed',
  states: {
    collapsed: { on: { TOGGLE: 'expanded' } },
    expanded: { on: { TOGGLE: 'collapsed' } },
  },
});

export interface CollapsibleCardSignature {
  Blocks: { default: [] };
}

<template>
  <VisibilityMachine as |state|>
    <Card as |card|>
      <card.header role="button" {{on "click" (fn state.send "TOGGLE")}}>
        <Icon
          @icon={{if (state.matches "expanded") faAngleDown faAngleUp}}
          @isFixedWidth={{true}}
          role="presentation"
        />
      </card.header>
      {{#if (state.matches "expanded")}}
        {{yield}}
      {{/if}}
    </Card>
  </VisibilityMachine>
</template> satisfies TOC<CollapsibleCardSignature>;
```

Both A3 machines carry the `/* TODO: unlint */` + `no-unsafe-assignment` suppression on the `createMachine(...)`
assignment. Keep it if ESLint flags a new machine the same way.

Component methods drive the machine by taking `send` as an argument. Excerpt from
`app/components/address-validator.gts`, with imports and response parsing omitted:

```gts
export default class AddressValidator extends Component<AddressValidatorSignature> {
  validate = async (send: (event: string) => void) => {
    send('VALIDATING');
    // POST to the address-validation API; on failure: send('ERROR'); return;
    // then parse the response into this.missingFields / hasAlternative
    send(hasAlternative ? 'FOUND_ALTERNATIVE' : 'FOUND');
  };

  <template>
    <AddressValidationMachine as |state|>
      <Button
        @label={{t "buttons.validate"}}
        @isLoading={{state.matches "validating"}}
        {{on "click" (fn this.validate state.send)}}
      />
      {{#if (state.matches "found")}}
        <Alert
          @color="success"
          @icon={{faCheck}}
          @closeButtonLabel={{t "buttons.close"}}
          @onClose={{fn state.send "RESET"}}
        >
          {{t "components.addressValidator.found"}}
        </Alert>
      {{/if}}
    </AddressValidationMachine>
  </template>
}
```

A module-level `const` machine can be declared after the class. `address-validator.gts` does this, because the
template only reads it at render time.

## Yielded `state` API (from `ember-statechart-component` public types)

| Member | What it is |
|---|---|
| `state.matches(path)` | `snapshot.matches`, e.g. `(state.matches "expanded")` or a dotted nested path |
| `state.send(event)` | A string is shorthand for `{ type: "EVENT" }`. An event object is also accepted. |
| `state.value` | Current `StateValue` (a string, or an object for nested states) |
| `state.statePath` | The value as a dot-separated string (comma-separated if parallel) |
| `state.snapshot` | The full XState snapshot (`.context`, `.hasTag()`, `.can()`, …) |
| `state.actor` | The running XState `Actor` |
| `state.onTransition(cb)` | Subscribe to snapshot changes |

Optional component args, all read once when the actor is created:

- `@input`: the machine's `input`
- `@context`: the initial context object
- `@snapshot`: a persisted snapshot to restore
- `@config`: passed to `machine.provide(...)` (actions/guards/actors/delays implementations). Its Glint type is loose.
  Prefer the A3 split (methods + `send`) over providing implementations from the template.

If args change after render, the manager sends `EXTERNAL_UPDATE` (exported as `UPDATE_EVENT_NAME`). In 7.1 that
event carries no payload. The actor stops when the block is torn down.

Other exports: `getService(context, 'service-name')` looks up a service from inside machine actions (the manager
sets the owner on the context). A3 doesn't use it.

Delayed transitions (`after`) run on Ember's runloop (`later`/`cancel`), so `settled()` in tests waits for them.

## Testing

A3 tests machines through the component that renders them, asserting on per-state `data-test-*` elements.
See `tests/integration/components/address-validator-test.gts` and `tests/integration/components/recent-records-test.gts`:

```gts
import { click, render, waitFor } from '@ember/test-helpers';
import { module, test } from 'qunit';
import { setupRenderingTest } from 'a3/tests/helpers';
import AddressValidator from 'a3/components/address-validator';

module('Integration | Component | address-validator', function (hooks) {
  setupRenderingTest(hooks);

  test('it renders', async function (assert) {
    // … create `address` via this.owner.lookup('service:store') …
    await render(<template><AddressValidator @address={{address}} /></template>);
    await click('[data-test-address-validator-validate]');
    await waitFor('[data-test-address-validator-found]');
    assert.dom('[data-test-address-validator-found]').exists();
  });
});
```

Use `waitFor` when the transition follows an un-awaited async step (like the `fetch` above). A machine with real
logic can also be unit-tested in isolation with `createActor(machine).start()`, `actor.send(...)`, and
`actor.getSnapshot().matches(...)`. See the reference file.

## Reference

| File | Covers |
|---|---|
| `reference/xstate-5-essentials.md` | XState 5 API you might need beyond A3's simple machines: `setup()` typing, context + `assign`, guards, entry/exit actions, `invoke` + `fromPromise`, `after`, nested/parallel/history/final states, tags, unit-testing an actor |

Read it only when a new machine needs one of those features. Docs: https://stately.ai/docs

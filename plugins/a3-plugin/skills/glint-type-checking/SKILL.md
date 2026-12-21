---
name: glint-type-checking
description: Glint template type-checking in A3 — @glint/ember-tsc (pnpm lint:types), strict-mode GTS signatures, TOC typing, helper/modifier signatures, WithBoundArgs, A3's types/ augmentations (global ModelFrom, glint.d.ts, addon shims), and common errors
version: 0.2.0
---

# Glint Template Type-Checking in A3

## Packages

- `@glint/ember-tsc` 1.0.7 — CLI; `pnpm lint:types` runs `ember-tsc --noEmit`
- `@glint/template` 1.7.2 — template types (`WithBoundArgs`, `AttrValue`, `ComponentLike`, …)
- `@glint/tsserver-plugin` 2.x — editor support; A3 recommends the `typed-ember.glint2-vscode`
  extension in `.vscode/extensions.json` (there is no `plugins` entry in `tsconfig.json`)

A3 is strict-mode only (`.gts`). Every component, helper, and modifier is imported, so its
type comes from the import — there is **no loose-mode registry** to augment and
`@glint/environment-ember-loose` is not installed.

**Agents do not run `ember-tsc`.** CI's Lint job runs it via `pnpm lint`; locally it runs
only as part of the plugin's opt-in `lint_command`.

## Component Signatures

```ts
export interface ListsFooSignature {
  Args: {
    model: FooModel[];                 // required: omitting @model is an error
    isAdmin?: boolean;                 // optional: type is boolean | undefined
    onView: (foo: FooModel) => void;
  };
  Blocks: {
    default: [foo: FooModel];          // {{yield foo}} must match
  };
  Element: HTMLDivElement;             // the element that has ...attributes
}

export default class ListsFoo extends Component<ListsFooSignature> { … }
```

Template-only components:

```gts
import type { TOC } from '@ember/component/template-only';

const BadgesFoo: TOC<BadgesFooSignature> = <template>…</template>;   // components
export default BadgesFoo;

<template>…</template> satisfies TOC<AdminFooSignature>;             // route templates
```

Route templates type `@model` with the global `ModelFrom<Route>` (declared in
`types/global.d.ts` as `Awaited<ReturnType<R['model']>>` — no import):

```gts
interface AdminAgenciesIndexSignature {
  Args: {
    model: ModelFrom<AdminAgenciesIndexRoute>;
    controller: AdminAgenciesIndexController;
  };
}
```

Yielding a pre-bound component: `Step: WithBoundArgs<typeof Step, 'stepManager'>` and
`(component Step stepManager=this)` — see `app/components/wizard.gts`.

## Helpers and Modifiers

Plain functions are helpers; Glint infers their types:

```ts
// app/helpers/text-highlight.ts — positional value + named args as a trailing object
export default function textHighlight(
  value: string | number | null | undefined,
  { query }: { query: string | undefined },
): TrustedHTML | string | null { … }
```

Class helpers declare a signature (`app/helpers/plan-benefits-truncated.ts`):

```ts
export default class PlanBenefitsTruncatedHelper extends Helper<{
  Args: { Positional: [MembershipType | undefined]; Named: { class?: string } };
  Return: TrustedHTML;
}> { … }
```

Function modifiers (`app/modifiers/autofocus.ts`):

```ts
import { modifier } from 'ember-modifier';

interface AutofocusSignature {
  Element: HTMLInputElement | HTMLTextAreaElement;
}

export default modifier<AutofocusSignature>(function autofocus(element) {
  element.focus();
});
```

## A3's Type Augmentations (`types/`)

| File | What |
|------|------|
| `types/global.d.ts` | global `ModelFrom<R>`; `@ember/owner` adapter registry; `flash-messages` service registry; WarpDrive query builder overload |
| `types/glint.d.ts` | extra HTML attributes Glint doesn't know (e.g. `webkitdirectory` on inputs) via `declare global` |
| `types/<package>/…` | shims for untyped addons (`ember-keyboard`, `ember-autoresize-modifier`, `ember-local-storage-decorator`, `firebase`, `warp-drive`), found through `paths: { "*": ["./types/*"] }` |

Services and controllers register themselves at the bottom of their own file:

```ts
declare module '@ember/service' {
  interface Registry {
    'chart-theme': ChartThemeService;
  }
}
```

`tsconfig.json` also sets `glint.additionalSpecialForms.globals` for `eq`, `notEq`, `and`,
`or`; A3 templates still import those from `ember-truth-helpers`.

## Escape Hatch

`{{! @glint-expect-error }}` exists in a few dozen places for known addon typing gaps. Do
not add new ones to silence your own errors — fix the signature or narrow the type. The
`/orchestrate` CI loop must never weaken a check to get green.

## Common Errors

| Error | Usual cause | Fix |
|-------|-------------|-----|
| `Property 'x' does not exist on type …Args` | arg missing from the Signature or misspelled | add it to `Args` or fix the caller |
| `Expected N arguments` on a component | required arg not passed | pass it, or make it optional with `?` |
| `… possibly 'undefined'` after indexing | `noUncheckedIndexedAccess` | narrow, default, or assert deliberately |
| `… is a type and must be imported using a type-only import` | `verbatimModuleSyntax` | `import type X` / `import { type X }` |
| block param count mismatch | `{{yield}}` args vs `Blocks` | align the two |
| attribute not allowed on element | wrong `Element` type or no `...attributes` | fix `Element` / add `...attributes` |

## Further Investigation

- Glint docs: https://typed-ember.gitbook.io/glint/
- `build-system` for `tsconfig.json` details

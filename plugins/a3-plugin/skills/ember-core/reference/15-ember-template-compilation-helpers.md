## 15. Template-only Components, Helpers, and Currying

### 15.1 Template-Only Components

```gts
import type { TOC } from '@ember/component/template-only';

export interface BadgesFooSignature {
  Args: { status: string };
}

const BadgesFoo: TOC<BadgesFooSignature> = <template>…</template>;
export default BadgesFoo;
```

Route templates use the anonymous form: `<template>…</template> satisfies TOC<XSignature>;`.
`templateOnlyComponent()` from `@ember/component/template-only` is not used in A3.

### 15.2 Helpers

A3 helpers are, in order of preference:

1. **A module-local function** used directly in the template
   (`const subtract = (a: number, b: number) => a - b;` in `app/components/star-rating.gts`,
   `const isNotFoundError = (error: Error) => …` in `app/templates/admin/clients/client-error.gts`).
2. **A default-exported function** in `app/helpers/` when shared
   (`app/helpers/text-highlight.ts`). Named args arrive as a trailing object:
   `{{textHighlight value query=this.query}}`.
3. **A class helper** extending `Helper` from `@ember/component/helper` when it needs a
   service (`app/helpers/plan-benefits-truncated.ts` injects `intl`).

The `helper()` wrapper from `@ember/component/helper` still exists in Ember 6.9 but plain
functions make it unnecessary.

### 15.3 `component`, `helper`, `modifier` Currying

Strict mode takes **references**, never string names:

```gts
{{! pre-bind args on a component and yield it }}
{{yield (hash Step=(component Step stepManager=this))}}

{{! curry a helper / modifier reference }}
{{#let (helper formatNumber) as |fmt|}} {{fmt @total}} {{/let}}
{{#let (modifier on "click") as |onClick|}}
  <Button @label={{t "buttons.save"}} {{onClick this.save}} />
{{/let}}
```

`(component "my-component")` and other string lookups don't work in `.gts`. Type a yielded,
pre-bound component with `WithBoundArgs<typeof Step, 'stepManager'>` (see
`app/components/wizard.gts`).

---

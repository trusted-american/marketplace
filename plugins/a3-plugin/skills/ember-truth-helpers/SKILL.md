---
name: ember-truth-helpers
description: ember-truth-helpers v5 reference for A3 GTS templates — imported and, or, not, eq, notEq, gt/gte/lt/lte, xor, isArray, isEmpty, isEqual helpers (used in ~280 A3 files), their exact truthiness and return-value semantics, and A3 usage conventions
version: 0.2.0
---

# ember-truth-helpers (v5) in A3

A3 templates are strict-mode `.gts` (there are no `.hbs` files in `app/`), so **every helper must be imported**.
The dashed forms (`{{not-eq}}`, `{{is-empty}}`, `{{is-array}}`, `{{is-equal}}`) do not resolve.

```ts
import { and, eq, not, notEq, or } from 'ember-truth-helpers';
```

The package root is the only entry point. v5 exports exactly:
`and`, `or`, `not`, `xor`, `eq`, `notEq`, `gt`, `gte`, `lt`, `lte`, `isArray`, `isEmpty`, `isEqual`.

Usage in A3 is mostly `eq`, then `not`, `or`, `and`, then `notEq` and `gt`. `lt`/`lte` are rare.
`gte`, `xor`, `isArray`, `isEmpty`, and `isEqual` are not imported anywhere in A3 today.

## Semantics (from the installed source)

| Helper | Returns | Notes |
|---|---|---|
| `(and a b …)` | the **first falsy** argument, else the last argument | Short-circuits, like `&&`. Return type narrows in Glint. |
| `(or a b …)` | the **first truthy** argument, else the last argument | Short-circuits, like `\|\|`. Handy for fallbacks. |
| `(not a b …)` | `true` only if **every** argument is falsy | Multiple args = "none of these". |
| `(xor a b)` | `boolean` | Exactly two args. |
| `(eq a b)` / `(notEq a b)` | `boolean` | Strict `===` / `!==`. `"5"` is not equal to `5`. |
| `(gt a b)`, `gte`, `lt`, `lte` | `boolean` | Plain `>`/`>=`/`<`/`<=`. Add `forceNumber=true` to coerce both sides with `Number()`. |
| `(isArray a b …)` | `true` if every argument is an array | Uses `isArray` from `@ember/array`. |
| `(isEmpty a)` | `boolean` | Re-export of `isEmpty` from `@ember/utils`. |
| `(isEqual a b)` | `boolean` | Re-export of `isEqual` from `@ember/utils` (calls `a.isEqual(b)` if defined, compares two `Date`s by time, otherwise `===`). |

**Truthiness used by `and`/`or`/`not`:** an object with a boolean `isTruthy` property uses that value.
Arrays are truthy only when `length !== 0`. Everything else uses JS `!!value`.

| Value | `not` | `isEmpty` |
|---|---|---|
| `false` / `null` / `undefined` | `true` | `false` / `true` / `true` |
| `0` / `NaN` | `true` | `false` |
| `""` | `true` | `true` |
| `" "` | `false` | `false` |
| `[]` | **`true`** (empty arrays are falsy here) | `true` |
| `[1]`, `{}` | `false` | `false` |

## Real A3 patterns

Enum → badge chains, the most common use (`app/components/badges/client-lost-reason.gts`):

```gts
import { Badge } from '@trusted-american/ember';
import { t } from 'ember-intl';
import { eq } from 'ember-truth-helpers';

<template>
  {{#if (eq "unqualified" @lostReason)}}
    <Badge @label={{t "models.client.attrs.lostReason.opts.unqualified"}} />
  {{else if (eq "inactive" @lostReason)}}
    <Badge @label={{t "models.client.attrs.lostReason.opts.inactive"}} />
  {{/if}}
</template>
```

Nullable boolean display (`app/components/bool.gts`):

```gts
<span
  class={{if
    (and @isStrict (eq @value null))
    "tw:text-gray-400"
    (if @value "tw:text-green-500" "tw:text-red-500")
  }}
>
```

Composed conditions (`app/components/dashboard/onboarding-alert.gts`,
`app/components/badges/stripe/invoice-status.gts`, `app/components/change-list.gts`):

```gts
{{#if (and (not @user.permission.isAdmin) (not @user.isContracted))}} … {{/if}}
{{else if (and (eq "paid" @status) (gt @charge.amountRefunded 0))}}
{{if (or value (eq false value)) value (t "blank")}}
```

Pluralization guards (`app/components/batch-editor.gts`, `app/components/csv-import.gts`): `(notEq 1 @selected.length)`.

## Conventions

- Import only the helpers the file uses, in one named import from `'ember-truth-helpers'`.
- Anything truth-helpers doesn't cover (such as "array includes") is a small plain function in the same `.gts`
  file, called as a helper. From `app/components/client-status-progress.gts`:

  ```ts
  const includes = <T,>(item: T, arr?: T[]) => arr?.includes(item);
  // template: (and @client.isSaving (includes "status" @client.changedKeys))
  ```

- When a condition nests 3+ helpers deep or appears in several places, move it to a getter on the component.
- Remember that `or` returns a value, not a boolean. `@flag={{or @a @b}}` passes whichever value won.
  Wrap it in `(not (not …))` or use a getter if the receiver requires a strict `boolean`.

## Related

- `glimmer-gts` skill: strict-mode imports, plain-function helpers.
- `ember-helpers` skill: `fn`, `hash`, `array`, `get`, `concat` from `@ember/helper`.

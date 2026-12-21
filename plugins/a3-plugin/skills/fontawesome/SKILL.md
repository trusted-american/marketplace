---
name: fontawesome
description: FontAwesome 7 reference for A3 — IconDefinition objects imported from @fortawesome/free-solid-svg-icons / free-brands-svg-icons and rendered through the design system Icon component and @icon args; no library registration, no string icon names
version: 0.2.0
---

# FontAwesome 7 in A3

A3 uses FontAwesome 7 (free solid + free brands). Every icon is an **`IconDefinition`
object** imported by name and passed to a design-system component. There is:

- **no** initializer, `library.add(...)`, or `config` setup anywhere in A3;
- **no** string icon names (`@icon="user"`) and no `@prefix`;
- **no** direct `FaIcon` / `@fortawesome/ember-fontawesome` import in app code. The DS
  `Icon` component wraps `FaIcon` internally; `@fortawesome/ember-fontawesome` is a
  dependency of `@trusted-american/ember`, not of A3.

| Package | Used for |
|---|---|
| `@fortawesome/free-solid-svg-icons` | Almost every icon (`faCheck`, `faTriangleExclamation`, …) |
| `@fortawesome/free-brands-svg-icons` | Brand logos only (`faStripeS`, `faFacebook`, `faLinkedin`) |
| `@fortawesome/fontawesome-svg-core` | **Type-only** import of `IconDefinition` when an icon is passed as an arg |

## Rendering an icon — DS `Icon`

```gts
import { faLock } from '@fortawesome/free-solid-svg-icons';
import { Icon } from '@trusted-american/ember';

<template>
  <Icon @icon={{faLock}} @color="secondary" />
</template>
```

(from `app/components/access-denied.gts`)

`Icon` args (from `@trusted-american/ember` `declarations/addon/components/icon.d.ts`):

| Arg | Type | Notes |
|---|---|---|
| `@icon` | `IconDefinition` | **Required** |
| `@color` | `Color` from `@trusted-american/core` | `'primary' \| 'secondary' \| 'success' \| 'danger' \| 'warning' \| 'info' \| 'upsell'` → adds `text-<color>` |
| `@isFixedWidth` | `boolean` | Fixed-width glyph, for aligned lists/tables |
| `@size` | FA `SizeProp` | A3 uses `"xs"`, `"lg"`, `"2x"` |
| `@transform` | `string` | FA power transform, e.g. `@transform="rotate-90"` |

`Element` is `SVGElement`, so `...attributes` (classes, `data-test-*`) land on the `<svg>`.
The rendered svg carries `data-test-icon`. There is **no `@spin`** — use the DS `Spinner`
component (or `@isLoading` on `Button`) for loading states.

## Icons on other DS components

Many DS components take an `@icon` arg of type `IconDefinition` (Button, Alert, Badge,
Link, NavItem, DropdownItem, AsideItem, StatCard, FormRadioCard, Placeholder, …):

```gts
import { faAngleDown, faEllipsis } from '@fortawesome/free-solid-svg-icons';
import { Button, dropdown } from '@trusted-american/ember';
import { t } from 'ember-intl';

<template>
  <Button
    @label={{t "buttons.actions"}}
    @icon={{faEllipsis}}
    @isIconOnly={{true}}
    @size="sm"
    {{dropdown}}
  />
  <Button
    @label={{t "buttons.actions"}}
    @icon={{faAngleDown}}
    @isIconTrailing={{true}}
    @color="primary"
    {{dropdown}}
  />
</template>
```

(from `app/components/actions-button.gts`). Icon-only buttons still pass `@label`; the DS
uses it as the accessible name.

## Passing icons through your own components

Type the arg with a **type-only** import from the SVG core:

```gts
import type { TOC } from '@ember/component/template-only';
import type { IconDefinition } from '@fortawesome/fontawesome-svg-core';
import { Icon } from '@trusted-american/ember';

interface LabeledIconSignature {
  Args: { icon: IconDefinition; label: string };
}

const LabeledIcon: TOC<LabeledIconSignature> = <template>
  <Icon @icon={{@icon}} @isFixedWidth={{true}} />
  {{@label}}
</template>;

export default LabeledIcon;
```

Real examples: `app/components/empty.gts` (passes `@icon` on to the DS `Placeholder`),
`app/components/dashboard/stat-card.gts`, `app/components/directory-card.gts`.

## Model icons — `app/utils/model-icons.ts`

A3 keeps one icon per model name in `app/utils/model-icons.ts` (a plain object of
`IconDefinition`s keyed by model name, e.g. `signature`, `carrier`, `'stripe/invoice'`).
Reuse it instead of picking a new icon for a model:

```gts
import { get } from '@ember/helper';
import Empty from 'a3/components/empty';
import modelIcons from 'a3/utils/model-icons';
import { t } from 'ember-intl';

<template>
  <Empty @model={{t "models.signature.plural"}} @icon={{get modelIcons "signature"}} />
</template>
```

(from `app/templates/authenticated/settings/signatures.gts`). When you add a model, add
its icon there.

## Icon names (FA 6/7 canonical)

A3 uses the canonical FA 6+/7 names. The old aliases (`faTimes`, `faSearch`,
`faExclamationTriangle`, `faEdit`, `faTrashAlt`, `faCog`, `faHome`) still exist in 7.x
but A3 doesn't use them. Use these names instead:

| Use | Not |
|---|---|
| `faXmark` | `faTimes` |
| `faMagnifyingGlass` | `faSearch` |
| `faTriangleExclamation` | `faExclamationTriangle` |
| `faPenToSquare` / `faPen` | `faEdit` |
| `faTrashCan` / `faTrash` | `faTrashAlt` |
| `faGear` | `faCog` |
| `faHouse` | `faHome` |
| `faUpRightFromSquare` / `faArrowUpRightFromSquare` | `faExternalLink` |

Icons A3 uses most: `faTriangleExclamation`, `faCheck`, `faCircleExclamation`,
`faCircleInfo`, `faCircleCheck`, `faArrowRight`, `faUpRightFromSquare`, `faPaperPlane`,
`faFlag`, `faDownload`, `faLock`, `faBoxArchive`, `faCopy`, `faRotateRight`/`faRotateLeft`,
`faPlus`, `faPen`. Grep A3 for the meaning you need before choosing a new glyph.

If a name isn't exported, it is probably a Pro-only icon. A3 has only the free sets.

## Accessibility

`FaIcon` renders an `aria-hidden` svg, so an icon alone has no accessible name and a
tooltip on it is invisible to screen readers. Put the label on a wrapper instead. The
pattern from `app/components/access-denied.gts`:

```gts
import type { TOC } from '@ember/component/template-only';
import { faLock } from '@fortawesome/free-solid-svg-icons';
import { Icon, tooltip } from '@trusted-american/ember';

const LockedNote: TOC<{ Args: { note: string } }> = <template>
  <span role="img" aria-label={{@note}} {{tooltip @note}}>
    <Icon @icon={{faLock}} @color="secondary" />
  </span>
</template>;

export default LockedNote;
```

`role="img"` is required: `aria-label` on a bare `span` isn't allowed. Decorative icons
next to visible text need nothing extra.

## Tree-shaking

Named imports (`import { faCheck } from '@fortawesome/free-solid-svg-icons'`) are
tree-shaken by Vite. Never import the whole set (`import * as icons` or `fas`).

---
name: tailwind-bootstrap
description: How A3 styles UI — Tailwind 4 with the tw: prefix (theme + utilities layers only, no preflight), Bootstrap 5.3 CSS loaded globally under the design system, @trusted-american/ember components for UI, and dark mode via [data-bs-theme='dark']
version: 0.2.0
---

# Styling in A3: Tailwind (`tw:`) + Bootstrap CSS + the Design System

## The Rules

1. **UI comes from `@trusted-american/ember`** — `Button`, `FormInput`, `Modal`, `Card`,
   `Badge`, `Alert`, `Table`, `Spinner`, `Placeholder`, `Nav`, … Raw Bootstrap component
   markup (`btn`, `form-control`, `modal`, `card-body`, `spinner-border`) is close to zero in
   A3 and must not be added. See `taia-design-system`.
2. **Layout and spacing use Tailwind with the `tw:` prefix** — `tw:flex tw:gap-2`, never
   `flex gap-2`. It is in ~500 `.gts` files.
3. **Bootstrap utilities only where the DS/Tailwind don't cover it**, mostly theme-aware
   colors that follow dark mode: `text-secondary`, `text-body-secondary`, `bg-body-tertiary`,
   `small`, `visually-hidden`, `text-reset`.
4. **No bare strings, no inline colors** — text through `{{t}}`; colors via DS `@color` args,
   Bootstrap theme utilities, or `tw:` palette classes.

## How the CSS Is Wired

`app/styles/app.css`:

```css
@layer theme, base, components, utilities;

@import 'tailwindcss/theme.css' layer(theme) prefix(tw);
@import 'tailwindcss/utilities.css' layer(utilities) prefix(tw);
```

- Only the **theme** and **utilities** layers are imported — **no Preflight**, so Bootstrap's
  reboot stays in charge of base styles.
- `prefix(tw)` prefixes both classes (`tw:mb-4`) and theme variables
  (`var(--tw-color-purple-800)`, used in `app.css` to build `.alert-purple`).
- Bootstrap's full CSS is imported in `ember-cli-build.js`
  (`app.import('node_modules/bootstrap/dist/css/bootstrap.css')`). Bootstrap's JS is used
  inside DS components (e.g. `Modal`, `Toast`) — app code doesn't drive it directly.
- Tailwind is compiled by `@tailwindcss/vite`; Stylelint uses `stylelint-config-tailwindcss`.

## Prefix Syntax (Tailwind 4)

The prefix comes first, then variants, then the utility:

```gts
<div class="tw:grid tw:grid-cols-1 tw:gap-4 tw:lg:grid-cols-2">
  <div class="tw:col-span-12 tw:md:col-span-6">…</div>
</div>
<div class="tw:flex tw:items-center tw:justify-between tw:mb-6">…</div>
<span class="tw:truncate tw:text-sm tw:font-semibold">…</span>
<div class="tw:hover:shadow-lg tw:w-[75vw]">…</div>
```

Most-used in A3: `tw:col-span-12`, `tw:flex`, `tw:grid`, `tw:items-center`, `tw:gap-2/3/4/6`,
`tw:mb-0/4/6`, `tw:grow`, `tw:text-sm`, `tw:text-gray-400`, `tw:flex-col`,
`tw:justify-between`, `tw:truncate`, `tw:min-w-0`.

Form editors lay fields out on a 12-column grid — copy `app/components/editors/brand.gts`:

```gts
<div class="tw:grid tw:gap-4">
  <div class="tw:col-span-12">
    <FormInput @value={{@model.name}} @label={{t "models.brand.attrs.name"}} @id="name"
      @isRequired={{true}} @requiredLabel={{t "buttons.required"}}
      @onChange={{fn (mut @model.name)}} data-test-name />
  </div>
</div>
```

## Dark Mode

The application template calls the DS `theme` helper (`{{theme this.theme}}`, with
`@localStorage theme`), which sets `data-bs-theme` on `<html>`. Dark styling therefore comes
from Bootstrap's theme variables, and custom CSS targets `[data-bs-theme='dark'] …`
(see `app/styles/app.css`). A3 has **no** Tailwind `dark:` variants — prefer theme-aware
Bootstrap color utilities or DS colors over fixed `tw:` colors where contrast matters. Charts
re-theme through the `chart-theme` service.

## Custom CSS

Global rules live in `app/styles/app.css`, sectioned by feature (e.g. `/* echarts */`).
Reach for it only when utilities and DS args can't express the style. A few components embed
a `<style>` block for component-specific CSS (e.g. `app/components/client-status-progress.gts`).

## Further Investigation

- Tailwind 4 docs (search "prefix"): https://tailwindcss.com/docs
- Bootstrap 5.3 color modes and utilities: https://getbootstrap.com/docs/5.3/customize/color-modes/
- DS component args: `taia-design-system` skill

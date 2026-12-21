## Linting (`@ember-intl/lint` 0.2)

### How it runs

```jsonc
// package.json
"lint": "concurrently \"pnpm:lint:*(!fix)\" …",
"lint:intl": "ember-intl-lint",
"lint:intl:fix": "ember-intl-lint --fix",
```

`pnpm lint` runs every `lint:*` script, including `lint:intl`. CI runs `pnpm lint` in the `lint` job of
`.github/workflows/ci.yml`, but only when the PR is not a draft. Per plugin policy, you don't run
it locally; CI verifies. Write keys so it passes.

The CLI takes only `--fix` and `--root`. There are no `--locale` or `--format` flags. In 0.2.2
`--fix` is a no-op (the source has `// TODO: Fix project`), so it never edits YAML for you.

### Rules (all on by default)

| Rule | Fails when |
|---|---|
| `no-missing-keys` | a key used in `app/**/*.{gjs,gts,hbs,js,ts}` doesn't exist in `translations/` |
| `no-unused-keys` | a key in `translations/` is never used |
| `no-inconsistent-messages` | a key is missing from one of the app's locales, or its ICU arguments differ between locales (with only `en-us`, this rarely fires) |

### What counts as "used"

The linter parses `app/` and records the **first argument** of:

- `{{t "…"}}` / `(t "…")` in templates, when `t` is imported from `ember-intl`
- `t('…')` and `tKey('…')` calls in JS/TS where `t`/`tKey` are imported from `ember-intl`
- `this.intl.t('…')` / `intl.t('…')` when an `intl` service is injected

It accepts a string literal, a template literal **without** expressions, or either branch of a
ternary. It can't see:

- `` this.intl.t(`models.ticket.attrs.category.opts.${category}`) ``
- `{{t (concat "models.ticket.attrs.category.opts." category)}}`
- keys passed around as plain strings and translated elsewhere, e.g. `@labelKey="…"` args

### Fixing "unused" for dynamic keys

Prefer making the keys literal. Wrap each one in `tKey()` inside a lookup map and translate the map
value. A3's `app/components/admin/remediation-duplicate-contact-group.gts` does this:

```ts
/** Literal keys, so `no-unused-keys` can see them. */
const REASON_LABELS: Record<DuplicateContactReason, string> = {
  phone: tKey('routes.admin.remediation.duplicateContacts.reason.phone'),
  email: tKey('routes.admin.remediation.duplicateContacts.reason.email'),
  // …
};
// template: {{t (get REASON_LABELS reason)}}
```

When that isn't practical, list the exact keys under `ignores` in `ember-intl.config.mjs`, with a
comment saying where they're used. A3's file already holds a list like this:

```js
// ember-intl.config.mjs
export default {
  buildOptions: {
    wrapTranslationsWithNamespace: true,
  },
  lintRules: {
    'no-unused-keys': {
      ignores: [
        // Looked up dynamically by `plan-benefits-truncated` / … (app/utils/plan-benefits.ts)
        'components.plans.gold.additions',
        // …
      ],
    },
  },
};
```

`buildOptions` may only contain `inputPath` and `wrapTranslationsWithNamespace`, because unknown options throw.
Every rule accepts `{ ignores: string[] }`, and `false` disables a rule. Don't disable rules.

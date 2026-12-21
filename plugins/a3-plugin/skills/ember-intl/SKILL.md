---
name: ember-intl
description: ember-intl 8 reference for A3 — namespaced en-us translations (translations/en-us.yml + components/models/routes), key conventions (routes.<path>.title, models.<model>.attrs|actions|singular|plural), imported t/tKey/formatNumber helpers, the IntlService API, ICU messages, and @ember-intl/lint (pnpm lint:intl)
version: 0.2.0
---

# ember-intl in A3

A3 runs `ember-intl` 8 with one locale, `en-us`, which `app/routes/application.ts` sets via
`this.intl.setLocale('en-us')`. Every user-facing string goes through a translation key, and it is
the most-imported package in `app/`. Templates are strict-mode GTS, so helpers are **imported**. The
dashed classic forms (`{{format-number}}`, `{{format-date}}`, `{{t-key}}`) don't resolve in GTS.

## How to use this skill

This file covers the rules you need for almost every change. For detail, open the one reference
file that matches your task:

| File | Covers |
|------|--------|
| `reference/04-translation-file-organization-in-a3.md` | The four YAML files, how namespacing works, key conventions per namespace, adding keys |
| `reference/03-template-helpers-exhaustive-reference.md` | Imported template helpers (`t`, `formatNumber`, `formatDate`, …), with their options |
| `reference/05-programmatic-api-javascript-typescript.md` | `IntlService` in TS: `t`, `exists`, `formatNumber/Date`, `setLocale`, missing-translation hook |
| `reference/02-icu-message-format-exhaustive-reference.md` | ICU syntax: arguments, `plural`, `select`, inline number/date, escaping, YAML quoting |
| `reference/07-linting-ember-intl-lint.md` | `@ember-intl/lint` rules, `ember-intl.config.mjs`, dynamic keys and `ignores` |
| `reference/08-common-a3-patterns.md` | Real A3 patterns: labels, enum `opts`, decorator keys, `tKey` maps, `htmlSafe` |
| `reference/09-advanced-patterns.md` | Testing with intl, and the build pipeline (v1-compat and the dev reload watcher) |

## The rules

1. **Put the key in the right file.** Keys are namespaced by file (`wrapTranslationsWithNamespace: true`):

   | File | Key prefix | Holds |
   |---|---|---|
   | `translations/en-us.yml` | none | shared words: `buttons.*`, `titles.*`, `notFound.*`, `errors.*`, `loading`, `areYouSure`, … |
   | `translations/models/en-us.yml` | `models.` | `<model>.singular/plural`, `attrs.<attr>` (or `attrs.<attr>.label/placeholder/help/opts.<value>`), `actions.<action>.<success|error|confirm|loading>`, `alerts.*` |
   | `translations/routes/en-us.yml` | `routes.` | per route path, e.g. `routes.admin.accounting.title`, `routes.authenticated.carriers.index.featured` |
   | `translations/components/en-us.yml` | `components.` | per component path, e.g. `components.modals.contractExport.schema` |

   Path segments are camelCased (`knowledge-hub` → `knowledgeHub`). There's no `messages.*`
   namespace and no per-feature top-level key. Don't create other locale files.

2. **Import helpers in GTS**:
   ```gts
   import { formatNumber, t } from 'ember-intl';

   <template>
     {{t "routes.admin.accounting.title"}}
     {{t "titles.create" model=(t "models.client.singular")}}
     {{formatNumber amount style="currency" currency="USD"}}
   </template>
   ```
   In app code only `t`, `tKey` and `formatNumber` are used as template helpers. Dates are usually shown
   with the DS `timestamp` helper (see `taia-design-system`). `ember-intl` also exports
   `formatDate`, `formatTime`, `formatRelativeTime`, `formatList`, `formatMessage`,
   `formatDateRange`, and `formatDisplayName`.

3. **Wrap a key that's stored rather than translated right away in `tKey()`**. That covers decorator args
   and lookup maps:
   ```ts
   import { tKey } from 'ember-intl';

   @action
   @notify(
     tKey('models.client.actions.save.success'),
     tKey('models.client.actions.save.error'),
   )
   async save() { /* … */ }
   ```
   `tKey` returns its argument unchanged. It exists so `@ember-intl/lint` sees the literal key. See the
   `ember-cli-flash` skill for the `@confirm/@loading/@notify` decorators.

4. **Translate in TS with the service**, typed as `IntlService`:
   ```ts
   import { service } from '@ember/service';
   import Component from '@glimmer/component';
   import { type IntlService as Intl } from 'ember-intl';
   import type FlashMessages from 'ember-cli-flash/services/flash-messages';

   export default class CopyLink extends Component {
     @service declare intl: Intl;
     @service declare flashMessages: FlashMessages;

     copied = () => {
       // from app/components/tma/purl-send/external.gts
       this.flashMessages.success(this.intl.t('routes.tma.purls.linkCopied'));
     };
   }
   ```

5. **Change the locale with `setLocale()`**, never by assigning `intl.locale`.

6. **Avoid computed keys.** `{{t (concat "models.ticket.attrs.category.opts." category)}}` works at
   runtime, but the linter can't see it. Prefer a `Record<Value, string>` of `tKey('…')` literals (see
   `reference/08`). If you can't avoid it, list the concrete keys under `lintRules['no-unused-keys'].ignores` in
   `ember-intl.config.mjs`.

7. **Lint, don't guess.** `pnpm lint:intl` (`ember-intl-lint`) runs inside `pnpm lint`, which CI runs on
   every non-draft PR. It fails on missing keys, unused keys, and messages whose ICU arguments differ
   between locales. Per plugin policy you don't run it locally; CI verifies.

## Quick ICU reminders

- Argument: `goTo: Go to {route}` → `{{t "goTo" route=…}}`
- Plural: `'{count, plural, one {# membership} other {# memberships}}'`. Quote any YAML value
  that starts with `{` or contains `: `.
- Inline HTML needs `htmlSafe=true` (`{{t "key" htmlSafe=true}}`). Only use it on trusted translation text.

## Further investigation

- `ember-intl.config.mjs`, `config/ember-intl.js`, `translations/**`, `app/routes/application.ts`
- Installed API: `node_modules/ember-intl/declarations/index.d.ts`, `…/services/intl.d.ts`
- https://ember-intl.github.io/ember-intl/

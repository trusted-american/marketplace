## Programmatic API (`IntlService`)

### Injection

```ts
import { service } from '@ember/service';
import { type IntlService as Intl } from 'ember-intl';

export default class Example extends Component {
  @service declare intl: Intl;
}
```

`IntlService` is a type-only named export of `ember-intl`, and most A3 files alias it as `Intl`. The
service is registered as `intl` in `@ember/service`'s `Registry` by ember-intl itself.

### Methods (installed v8 `declarations/services/intl.d.ts`)

| Method | Notes |
|---|---|
| `t(key, options?)` | Translate. `options` fills ICU args, plus `htmlSafe?` and `locale?`. |
| `exists(key, locale?)` | `true` if the key exists. `app/utils/form-decorators.ts` uses it to fall back to the raw string. |
| `formatNumber(value, opts?)` | `Intl.NumberFormat` options |
| `formatDate(value, opts?)` / `formatTime(value, opts?)` | `Intl.DateTimeFormat` options |
| `formatDateRange(from, to, opts?)` | |
| `formatRelativeTime(value, { unit, numeric?, style? })` | Takes a signed number and a unit. There's no `formatRelative`. |
| `formatList(values, opts?)` | `type: 'conjunction' \| 'disjunction' \| 'unit'` |
| `formatMessage(message, values?)` | Formats an ICU string that isn't in the translation files |
| `formatDisplayName(value, { type })` | |
| `getTranslation(key, locale)` | Raw message string, or `undefined`. There's no `lookup()`. |
| `setLocale(locale \| locale[])` | The only way to change locale. `locale` is not a public setter. |
| `primaryLocale` / `locales` | Read-only getters |
| `addTranslations(locale, json)` | Runtime additions. A3 doesn't lazy-load translations. |
| `setOnMissingTranslation(fn)` / `setOnFormatjsError(fn)` | Hooks. A3 doesn't override them. |
| `setFormats(formats)` | Named formats. A3 doesn't use them. |

Every `format*` method returns `''` for `null`/`undefined` input.

### Real call sites

```ts
// app/components/lists/stripe/commission.gts
private money(cents: number): string {
  return this.intl.formatNumber(centsToDollars(cents), {
    style: 'currency',
    currency: 'USD',
  });
}

// app/components/enrollment-log-row-contact.gts
return this.intl.formatDate(value, {
  timeZone: 'UTC',
  year: 'numeric',
  month: '2-digit',
  day: '2-digit',
});

// app/components/tma/purl-send/external.gts
this.flashMessages.success(this.intl.t('routes.tma.purls.linkCopied'));
```

Prefer `t`/`formatNumber` in the template. Use the service when the string is needed in TS, for
example for flash messages, CSV/XLSX export headers, chart labels, or `window.confirm` text.

### Locale

A3 ships only `en-us` and sets it once in the application route constructor:

```ts
// app/routes/application.ts
constructor(...args: never[]) {
  super(...args);

  // set translations locale
  this.intl.setLocale('en-us');
  // …
}
```

`tests/unit/routes/application-test.ts` asserts `route.intl.primaryLocale === 'en-us'`. There's no
locale switcher, no browser-language detection, and no fallback chain. Adding a second locale
means adding `translations/**/<locale>.yml` for all four namespaces. After that, `no-inconsistent-messages`
lint requires every key in every locale with matching ICU arguments.

### Missing translations

A missing key renders ember-intl's default `Missing translation "<key>" for locale "en-us"`
string. `pnpm lint:intl` (`no-missing-keys`) catches literal keys before that happens. For runtime
keys, guard with `this.intl.exists(key)` the way `form-decorators.ts` does.

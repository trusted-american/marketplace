## Testing and Build Pipeline

### Testing with intl

`tests/helpers/index.ts` calls `setupIntl(hooks, 'en-us')` (from `ember-intl/test-support`) inside
the A3 `setupRenderingTest` and `setupTest` wrappers. Application tests boot the app, so the
application route sets the locale. So:

- Import the setup functions from `a3/tests/helpers`, not from `ember-qunit`. Never call
  `setupIntl` again in a test module.
- The real `en-us` translations are loaded, so assert on the English text the user sees.
- Integration tests are `.gts` with `<template>` and closure locals (no `hbs`, no `this.set`):

```gts
import { module, test } from 'qunit';
import { setupRenderingTest } from 'a3/tests/helpers';
import { render } from '@ember/test-helpers';
import { formatNumber, t } from 'ember-intl';

module('Integration | Helper | intl example', function (hooks) {
  setupRenderingTest(hooks);

  test('it formats', async function (assert) {
    const amount = 1234.56;

    await render(
      <template>
        <span data-test-amount>{{formatNumber amount style="currency" currency="USD"}}</span>
        <span data-test-title>{{t "titles.create" model=(t "models.client.singular")}}</span>
      </template>,
    );

    assert.dom('[data-test-amount]').hasText('$1,234.56');
    assert.dom('[data-test-title]').hasText('Create a New Contact');
  });
});
```

- `ember-intl/test-support` also exports `t`, `setLocale`, and `addTranslations`. A3 tests don't use them.
  Don't stub translations, because tests should fail when copy changes.
- For flash toasts, assert `.flash-success` / `.flash-danger` (see `ember-cli-flash`) rather than the
  exact message, unless the message is the behavior under test.

### Build pipeline (why edits sometimes don't show up)

- `ember-intl` 8 compiles `translations/**/*.yml` during the Embroider prebuild through
  `@ember-intl/v1-compat`, which reads `config/ember-intl.js` (`wrapTranslationsWithNamespace: true`).
- The compiled module lives under `node_modules/.embroider/…`, which Vite doesn't watch.
  `vite.config.mjs` adds a dev-only plugin (`a3-watch-compiled-translations`) that polls that file and
  forces a full page reload when its content hash changes. If a translation edit still doesn't show,
  `pnpm start:clean` (`pnpm clean && pnpm start`) rebuilds from scratch.
- `ember-intl.config.mjs` is the linter's config and has nothing to do with the runtime build. Keep
  `wrapTranslationsWithNamespace` set to `true` in both files.

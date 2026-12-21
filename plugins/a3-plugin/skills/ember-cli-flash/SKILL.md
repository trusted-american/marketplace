---
name: ember-cli-flash
description: ember-cli-flash 6 reference for A3 — toast feedback via the @confirm/@loading/@notify decorators in a3/utils/form-decorators.ts with tKey('models.<model>.actions.<action>.<result>') keys, direct flashMessages calls for the rest, the Toasts renderer, and .flash-* test assertions
version: 0.2.0
---

# ember-cli-flash in A3

A3 shows every success/error/confirm/loading message as a toast from `ember-cli-flash` 6.
Most code never touches the service directly: it decorates the action with the helpers in
`app/utils/form-decorators.ts`, and the decorator looks up the translation, shows the toast,
reports errors to Sentry, and swallows the error.

## 1. Default: decorate the action (use this for saves, deletes, archives, exports)

```ts
import { action } from '@ember/object';
import { confirm, loading, notify } from 'a3/utils/form-decorators';
import { tKey } from 'ember-intl';

// app/components/contracting-form.gts
@action
@notify(
  tKey('models.license.actions.save.success'),
  tKey('models.license.actions.save.error'),
)
async saveLicense(license: LicenseModel) {
  await license.save();
  await Promise.all((await license.files).map((file) => file.save()));
  this.cancelLicense(license);
}

@action
@confirm(tKey('models.license.actions.delete.confirm'))
@notify(
  tKey('models.license.actions.delete.success'),
  tKey('models.license.actions.delete.error'),
)
async deleteLicense(license: LicenseModel) {
  await license.destroyRecord();
}

// app/templates/admin/accounting/statements/statement.gts — all three stacked
@action
@confirm(tKey('models.statement.actions.publish.confirm'))
@loading(tKey('models.statement.actions.publish.loading'))
@notify(
  tKey('models.statement.actions.publish.success'),
  tKey('models.statement.actions.publish.error'),
)
async publish(statement: StatementModel) {
  await statement.publish();
}
```

What each decorator does (read `app/utils/form-decorators.ts`, it is short):

| Decorator | Behavior |
|---|---|
| `@confirm(key)` | `window.confirm(intl.t(key))`; the method only runs if the user accepts. |
| `@loading(key)` | Shows a sticky `info` toast `"<message>…"` (it appends the ellipsis, so the YAML string has none), waits 300 ms, runs the method, then removes sticky info toasts. |
| `@notify(successKey, errorKey, { skipSuccess? })` | On success shows `flashMessages.success`. On throw: `captureException(error)` (Sentry), then `flashMessages.danger`. **The error is swallowed**, so the method resolves to `undefined` and callers can't tell it failed. |

Rules that hold across the ~190 files that use them:

- Stack order is `@action` → `@confirm` → `@loading` → `@notify` → method. `@action` stays outermost.
- Wrap every key in `tKey()` (from `ember-intl`). It returns the string unchanged, but it lets
  `pnpm lint:intl` (`no-unused-keys` / `no-missing-keys`) see the key.
- If a key doesn't exist, the decorators show the raw string (`intl.exists(key) ? intl.t(key) : key`).
  That's how a few call sites pass literal text, for example `@loading('Generating export')`. Don't copy that: add a key.
- `errorKey` can be a function `(this: Host, error) => key` that maps the error to a message.
  `app/components/multi-factor-authentication.gts` maps `FirebaseError` codes to `errors.firebase.auth.*` this way.
- Pass `''` as `successKey` together with `{ skipSuccess: true }` when the action has no success toast
  (e.g. `@notify('', tKey('components.csvImport.saveError'), { skipSuccess: true })`).
- Button spinners don't come from the decorator. Forms bind to `model.isSaving` (see
  `app/components/modals/editor.gts`). Non-save async work uses an ember-concurrency task
  (see the `ember-concurrency` skill).

### Key convention

Keys live in `translations/models/en-us.yml` under `<model>.actions.<action>.<result>` and are
referenced as `models.<model>.actions.<action>.<result>`:

```yaml
# translations/models/en-us.yml
agency:
  actions:
    save:
      success: Saved agency
      error: Could not save agency
    archive:
      confirm: Are you sure you want to archive this agency?
      success: Archived agency
      error: Could not archive agency
    unarchive:
      success: Unarchived agency
      error: Could not unarchive agency
    delete:
      confirm: Are you sure you want to delete this agency?
      success: Deleted agency
      error: Could not delete agency
```

The most common actions are `save` and `delete`, followed by `archive`, `saveSelected`, `unarchive`, `download`, and `publish`. Results are
`success`, `error`, `confirm`, and `loading`. A message that doesn't belong to a model goes in
`translations/components/en-us.yml` (`components.<component>.*`) or `translations/routes/en-us.yml`
(`routes.<route path>.*`). There is no `messages.*` namespace. See the `ember-intl` skill for the file layout.

## 2. Direct service calls (the minority, ~20 files)

Use the service directly for feedback that isn't a single decorated action, such as clipboard
copies, multi-step imports with partial-success warnings, or push notifications:

```ts
import { service } from '@ember/service';
import Component from '@glimmer/component';
import type FlashMessages from 'ember-cli-flash/services/flash-messages';
import { type IntlService as Intl } from 'ember-intl';

// app/components/tma/purl-send/external.gts (signature and template omitted)
export default class TmaPurlSendExternal extends Component {
  @service declare flashMessages: FlashMessages;
  @service declare intl: Intl;

  copied = () => {
    this.flashMessages.success(this.intl.t('routes.tma.purls.linkCopied'));
  };

  copyFailed = () => {
    this.flashMessages.danger(this.intl.t('components.copyInput.copyFailed'));
  };
}
```

- Inject with `@service declare flashMessages: FlashMessages;`. The `'flash-messages'` service is
  registered in the `@ember/service` `Registry` in `types/global.d.ts`.
- Types in use are `success`, `danger`, `warning`, and `info`. The service also has `alert`, `secondary`, `add(options)`,
  `clearMessages()`, `queue`, `findBy`, and `removeBy`.
- A titled toast with no type, as used for FCM push messages in `app/routes/application.ts` and
  `app/components/desktop-notifications.gts`, looks like this:
  `this.flashMessages.add({ type: '', title, message: body });`
- Always pass translated text (`this.intl.t(...)`), never raw English.

## 3. Rendering: `app/components/toasts.gts`

`<Toasts />` is rendered once in `app/templates/application.gts`. It loops over
`this.flashMessages.queue` and wraps each one in `FlashMessage` (from
`ember-cli-flash/components/flash-message`) with `@messageStylePrefix="flash-"`, which renders the DS
`Toast` inside a `ToastContainer` (both from `@trusted-american/ember`). The title comes from
`components.toasts.success|warning|info|error`, or from `flash.title` for untyped messages.
Sticky toasts (from `@loading`) have no close button. Don't add another renderer.

## 4. Configuration: read this before changing defaults

`config/environment.js` sets
`ENV.flashMessageDefaults = { timeout: 4000, destroyOnClick: false, extendedTimeout: 150 }`.
**ember-cli-flash 6 doesn't read `ENV`.** Defaults come from the service's
`flashMessageDefaults` getter, and A3 has no `app/services/flash-messages.ts` override, so the
library defaults apply: `timeout: 3000`, `extendedTimeout: 0`, `destroyOnClick: true`, `sticky: false`.
To really change defaults, subclass `FlashMessagesService` (from `ember-cli-flash`) in
`app/services/flash-messages.ts` and override the getter. Treat that as a separate, deliberate change.

## 5. Testing

Each toast gets the class `flash-<type>`, so tests assert on that:

```ts
// tests/acceptance/admin/accounting/statements/statement-test.ts
await click('[data-test-notes] [data-test-save]');
assert.dom('.flash-success').exists();

window.confirm = () => true; // @confirm uses window.confirm
await click('[data-test-notes] [data-test-note]');
await click('[data-test-notes] [data-test-delete]');
assert.dom('.flash-success').exists();
```

- Use `.flash-success`, `.flash-danger`, and `.flash-warning`. No `data-test-flash-*` attributes exist.
- Stub `window.confirm` before clicking anything wrapped in `@confirm`. Restore it in `afterEach`
  if the module checks both paths (see `tests/acceptance/admin/carriers/carrier/contracting/levels-test.ts`).
- Toasts stack and outlive the next click, so an earlier `.flash-success` can still be on screen.
  Assert on `.flash-danger` not existing when you need to prove the second action succeeded.
- `tests/integration/components/toasts-test.gts` covers the renderer itself.

## Further investigation

- `app/utils/form-decorators.ts`, `app/components/toasts.gts`
- Installed API: `node_modules/ember-cli-flash/declarations/services/flash-messages.d.ts`
- https://github.com/adopted-ember-addons/ember-cli-flash

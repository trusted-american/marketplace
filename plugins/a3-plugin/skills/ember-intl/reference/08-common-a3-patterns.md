## Common A3 Patterns

All excerpts are from A3. Copy the shape, but check the key exists in the YAML first.

### Route title + breadcrumb

```gts
import { breadcrumb } from 'ember-breadcrumb-trail';
import { t } from 'ember-intl';
import { pageTitle } from 'ember-page-title';

<template>
  {{pageTitle (t "routes.admin.accounting.title")}}
  {{breadcrumb (t "routes.admin.accounting.title") route="admin.accounting"}}
  {{outlet}}
</template>
```

See `ember-page-title-breadcrumbs` for both helpers.

### Form labels from model attrs

```gts
<FormInput
  @value={{@model.firstName}}
  @label={{t "models.client.attrs.firstName.label"}}
  @invalidLabel={{t "models.client.attrs.firstName.invalidLabel"}}
  @requiredLabel={{t "buttons.required"}}
  @onChange={{fn (mut @model.firstName)}}
  placeholder={{t "models.client.attrs.firstName.placeholder"}}
/>
```

### Generic titles with a model argument

```gts
{{t "titles.create" model=(t "models.client.singular")}}       {{! "Create a New Contact" }}
{{t "notFound.title" model=@modelNameTranslation}}
<aside.item @route="admin.agencies" @label={{t "models.agency.plural"}} … />  {{! app/components/admin-nav.gts }}
```

### Enum values (`opts`)

One literal key per value, so the linter can see every one:

```gts
{{! app/components/badges/client-lost-reason.gts }}
{{#if (eq "unqualified" @lostReason)}}
  <Badge @label={{t "models.client.attrs.lostReason.opts.unqualified"}} />
{{else if (eq "inactive" @lostReason)}}
  <Badge @label={{t "models.client.attrs.lostReason.opts.inactive"}} />
{{/if}}
```

For longer lists, use a `tKey` map typed by the union and translate the looked-up value:

```ts
// app/components/admin/remediation-duplicate-contact-group.gts
import { get } from '@ember/helper';
import { t, tKey } from 'ember-intl';

/** Literal keys, so `no-unused-keys` can see them. */
const REASON_LABELS: Record<DuplicateContactReason, string> = {
  'medicare-number': tKey(
    'routes.admin.remediation.duplicateContacts.reason.medicareNumber',
  ),
  phone: tKey('routes.admin.remediation.duplicateContacts.reason.phone'),
  // …
};
// <template> … {{t (get REASON_LABELS reason)}} … </template>
```

A few older templates use `{{t (concat "models.ticket.attrs.category.opts." category)}}`. Those keys
look unused to the linter, so don't add new ones like that.

### Action feedback (flash) keys

```ts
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

```yaml
# translations/models/en-us.yml → statement.actions
publish:
  confirm: Are you sure you want to publish this statement? This will make it available to the payee.
  loading: Publishing statement        # @loading appends "…" itself
  success: Published statement
  error: Could not publish statement
```

See the `ember-cli-flash` skill for decorator behavior.

### Counts (plural)

```yaml
# translations/components/en-us.yml
enrollmentLogLooseFiles:
  title: "{count, plural, one {# file} other {# files}} won't be attached to a row"
statusHistory:
  days: '{count, plural, one {# day} other {# days}}'
```

```gts
{{t "components.enrollmentLogLooseFiles.title" count=@files.length}}
```

### Currency

```gts
import { formatNumber } from 'ember-intl';

{{formatNumber amount style="currency" currency="USD"}}   {{! app/components/lists/statement.gts }}
```

### Trusted HTML in a translation

```yaml
# components.contractingForm.licenses.alert
alert: Please provide the basic license information for your resident license of <strong>{state}</strong>.<br />…
```

```gts
{{t "components.contractingForm.licenses.alert" state=@user.residentAddress.state htmlSafe=true}}
```

ember-intl escapes the interpolated arguments when `htmlSafe=true`, but still never pass
user-authored HTML. Keep markup in the translation and data in arguments.

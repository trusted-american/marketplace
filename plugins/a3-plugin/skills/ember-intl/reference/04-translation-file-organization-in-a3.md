## Translation File Organization in A3

### Files and namespacing

```
translations/
├── en-us.yml              # shared, un-prefixed keys
├── components/en-us.yml   # → components.*
├── models/en-us.yml       # → models.*
└── routes/en-us.yml       # → routes.*
```

- The only locale is `en-us`, and the extension is `.yml`.
- `wrapTranslationsWithNamespace: true` is set in **both** `config/ember-intl.js` (read by the
  `@ember-intl/v1-compat` build) and `ember-intl.config.mjs` `buildOptions` (read by `@ember-intl/lint`).
  With it on, a file's folder becomes the key prefix: `buttons.save` in `translations/models/en-us.yml`
  would be `models.buttons.save`. So **don't** repeat the namespace inside the file, because
  `translations/models/en-us.yml` starts directly with `address:`, `affiliation:`, `agency:`, ….
- If you add a subfolder, its translations get a new namespace. Don't do it without a reason. The four
  files above are the convention.

### `translations/en-us.yml`: shared, un-prefixed

Generic words reused everywhere: `buttons.*` (`buttons.save`, `buttons.cancel`, `buttons.required`,
`buttons.close`, `buttons.searchModel` …), `titles.create|update|details|overview` (take `{model}`),
`notFound.title|subtitle` (take `{model}`), `errors.generic.*`, `errors.firebase.auth.*`, plus single
words such as `loading`, `areYouSure`, `goTo`, `all`, `yes`, `no`, and `app`/`business` constants.

```gts
{{t "titles.create" model=(t "models.client.singular")}}   {{! app/components/panes/client.gts }}
{{t "notFound.title" model=@modelNameTranslation}}           {{! app/components/card/detail.gts }}
```

### `translations/models/en-us.yml`: `models.<model>.*`

One block per model, keyed by the camelCased model name (`carrierFile`, `enrollmentRider`):

```yaml
client:
  singular: Contact
  plural: Contacts
  attrs:
    user: Owned By                 # plain label
    isRead:
      label: Read
      help: Checked if contact was acknowledged by agent.
    firstName:
      label: First Name
      placeholder: Jane
      invalidLabel: Please provide a first name.
    status:
      label: Status
      opts:                        # one key per enum value, value spelled as stored
        new: New
        call-back: Call Back
  alerts:
    isArchived: This contact is archived.
  actions:
    save:
      success: Saved contact
      error: Could not save contact
    delete:
      confirm: Are you sure you want to delete this contact?
      success: Deleted contact
      error: Could not delete contact
```

(Excerpted from the real `client:` block. Check the file for exact wording before reusing a key.)

| Key | Used for |
|---|---|
| `models.<m>.singular` / `.plural` | headings, `{model}` arguments, breadcrumbs |
| `models.<m>.attrs.<attr>` | a field label when the attribute needs nothing else |
| `models.<m>.attrs.<attr>.label/placeholder/help/invalidLabel` | form inputs (`@label`, `placeholder=`, `@help`, `@invalidLabel`) |
| `models.<m>.attrs.<attr>.opts.<value>` | enum values (badges, selects) |
| `models.<m>.actions.<action>.success/error/confirm/loading` | `@notify` / `@confirm` / `@loading` decorators |
| `models.<m>.alerts.*` | banner/alert copy for that model |

Real form usage (`app/components/editors/client.gts`):

```gts
<FormInput
  @value={{@model.firstName}}
  @label={{t "models.client.attrs.firstName.label"}}
  @id="firstName"
  @isRequired={{true}}
  @invalidLabel={{t "models.client.attrs.firstName.invalidLabel"}}
  @requiredLabel={{t "buttons.required"}}
  @onChange={{fn (mut @model.firstName)}}
  placeholder={{t "models.client.attrs.firstName.placeholder"}}
  data-test-first-name
/>
```

When an attr changes from a plain string to a `{label, …}` object, every existing
`t "models.<m>.attrs.<attr>"` call must become `….label`. Check the lint output.

### `translations/routes/en-us.yml`: `routes.<route path>.*`

Nested by route name, with dashed segments camelCased:
`authenticated.knowledgeHub`, `admin.accounting`, `tma.purls`, `login`, ….

```yaml
admin:
  title: Admin
  accounting:
    title: Accounting
```

Every route template sets its title and breadcrumb from `routes.<path>.title`:

```gts
{{pageTitle (t "routes.admin.accounting.title")}}
{{breadcrumb (t "routes.admin.accounting.title") route="admin.accounting"}}
```

Copy that belongs to one route's page (headings, empty states, filter labels) goes under the same
path, e.g. `routes.tma.purls.linkCopied`, `routes.admin.remediation.duplicateContacts.reason.phone`.

### `translations/components/en-us.yml`: `components.<component path>.*`

Nested by component path, camelCased: `app/components/modals/contract-export.gts` →
`components.modals.contractExport.*`, `app/components/toasts.gts` → `components.toasts.*`.

```yaml
modals:
  contractExport:
    schema: Schema
    from: From
    to: To
```

### Adding a key

1. Pick the file by owner: model data → `models`, one route's page → `routes`, one component →
   `components`, generic and reused → root.
2. Before you add anything, search for an existing generic key (`buttons.*`, `titles.*`, `notFound.*`, `areYouSure`).
3. Keep keys camelCase and nested. Keep enum `opts` keys spelled exactly like the stored value.
4. Quote YAML values that start with `{`, `'`, `@`, or a digit-only string, or that contain `: ` or `#`.
5. Use literal keys (`t "…"`, `this.intl.t('…')`, `tKey('…')`) so `pnpm lint:intl` can match them. If you
   remove the last use of a key, remove the key too, or `no-unused-keys` fails in CI.

---
name: ember-addons
description: Index of the Ember addons installed in A3 and how A3 imports each one in strict-mode GTS — ember-can, ember-simple-auth, ember-basic-dropdown (BasicDropdownWormhole + setConfig), ember-shiki CodeBlock, ember-autoresize-modifier, ember-modifier, plus pointers to the dedicated skills for power-select, file-upload, keyboard/sortable, local-storage, page-title/breadcrumbs, flash, intl, concurrency
version: 0.2.0
---

# Ember Addons in A3

A3 runs in strict mode (`.gts`), so every component, helper, and modifier is imported. Dashed
template forms such as `{{page-title}}` or `{{on-key}}` do not resolve. Most UI goes through the
`@trusted-american/ember` barrel, which wraps several of these addons (power-select, file
dropzone, Font Awesome). Check the `taia-design-system` skill before reaching for an addon
directly.

## Index

| Addon (installed) | How A3 uses it | Skill |
|---|---|---|
| `ember-intl` 8 | `import { t, tKey } from 'ember-intl'`; `IntlService` type | `ember-intl` |
| `ember-page-title` 9 / `ember-breadcrumb-trail` 2 | `{{pageTitle (t "routes.x.title")}}` + `{{breadcrumb (t "routes.x.title") route="x"}}` in route templates | `ember-page-title-breadcrumbs` |
| `ember-truth-helpers` 5 | `import { and, eq, not, or } from 'ember-truth-helpers'` | `ember-truth-helpers` |
| `ember-can` 8 | `import can from 'ember-can/helpers/can'`, `import cannot from 'ember-can/helpers/cannot'`; `import type Abilities from 'ember-can/services/abilities'` | `auth-permissions` |
| `ember-simple-auth` 8 | `app/services/session.ts` extends `ember-simple-auth/services/session`; `app/session-stores/application.ts` extends the cookie store | `auth-permissions` |
| `ember-concurrency` 5 | `dropTask`/`restartableTask`, `timeout`; form saves mostly use the `a3/utils/form-decorators` decorators instead | `ember-concurrency` |
| `ember-cli-flash` 6 | `@notify`/`@loading` decorators; `flashMessages` service; rendered by `app/components/toasts.gts` | `ember-cli-flash` |
| `ember-local-storage-decorator` 0.3 | `import localStorage from 'ember-local-storage-decorator'` (default import) | `ember-local-storage` |
| `ember-power-select` 8 | Through DS `FormPowerSelect`/`FormPowerSelectMultiple`; app code never imports it directly, tests use `selectChoose`/`selectSearch` from `ember-power-select/test-support` | `ember-power-select` |
| `ember-file-upload` 9 | Through DS `FormFileDropzone` (DS `FormFileInput` is a plain file input); app code never imports it directly | `ember-file-upload` |
| `ember-keyboard` 9 / `ember-sortable` 5 | Keyboard shortcuts, drag-to-reorder modifiers | `ember-keyboard-sortable` |
| `ember-model-validator` 4 | Model validations | `ember-model-validator` |
| `ember-cloud-firestore-adapter` 4 | Firestore adapter/serializer | `ember-cloud-firestore` |
| `ember-statechart-component` 7 | XState machines rendered as components; registered by `import 'ember-statechart-component'` in `app/app.ts` | `xstate-statecharts` |
| `ember-test-selectors` 7 | `data-test-*` attributes, stripped from production builds | `qunit-testing` |
| `ember-basic-dropdown` 8, `ember-shiki` 0.3, `ember-autoresize-modifier` 0.8, `ember-modifier` 4 | See below | — |

Charts use plain `echarts` (see the `echarts-charts` skill). `ember-highcharts`/`highcharts`
were removed in #2424, and `ember-shepherd`/`shepherd.js` (product tours) were removed in #2423
with no replacement. `ember-power-select-with-create` comes in only as a DS dependency (behind the
DS power-select `@onCreate` arg). A3 does not depend on it directly.

## ember-basic-dropdown

Power-select and the DS dropdowns render their content into a wormhole. A3 mounts it once, at
the end of `app/templates/application.gts`:

```gts
// app/templates/application.gts (trimmed to the relevant lines)
import Component from '@glimmer/component';
import Toasts from 'a3/components/toasts';
import BasicDropdownWormhole from 'ember-basic-dropdown/components/basic-dropdown-wormhole';

export default class Application extends Component {
  <template>
    {{outlet}}

    <Toasts />

    <BasicDropdownWormhole />
  </template>
}
```

It is configured in `app/app.ts` so the wormhole resolves the right root element, including
`#ember-testing` in tests:

```ts
import { setConfig } from 'ember-basic-dropdown/config';
import config from 'a3/config/environment';

setConfig({
  rootElement: config.APP['rootElement'] as string,
});
```

Do not add a second wormhole.

## ember-shiki

Syntax-highlighted code. `app/templates/admin/events/event.gts` uses it with
`@code={{@model.eventContent}}` to show raw event JSON:

```gts
import type { TOC } from '@ember/component/template-only';
import { CodeBlock } from 'ember-shiki';

const RawJson = <template>
  <CodeBlock
    @code={{@json}}
    @language="json"
    @theme="github-light"
    @showCopyButton={{false}}
  />
</template> satisfies TOC<{ Args: { json: string } }>;

export default RawJson;
```

Other args from the 0.3 signature: `@showLineNumbers`, `@lineNumberStart`, `@lineHighlights`,
`@name`, `@isUriEncoded`, and `@onCodeHighlighted`. `app/styles/app.css` resets padding on
`.shiki code`.

## ember-autoresize-modifier

Grows a textarea to fit its content. It is used in `app/components/editors/note.gts`,
`enrollment-issue.gts`, and `notification.gts`:

```gts
// app/components/editors/note.gts (trimmed)
import { fn } from '@ember/helper';
import { FormTextarea } from '@trusted-american/ember';
import type NoteModel from 'a3/models/note';
import autoresize from 'ember-autoresize-modifier/modifiers/autoresize';
import { t } from 'ember-intl';
import Editor from './-editor';

export default class EditorsNote<T extends NoteModel> extends Editor<T> {
  <template>
    <FormTextarea
      @value={{@model.content}}
      @label={{t "models.note.attrs.content"}}
      @id="content"
      @isInputOnly={{true}}
      @onChange={{fn (mut @model.content)}}
      rows="1"
      {{autoresize}}
    />
  </template>
}
```

## ember-modifier

Custom modifiers are function-based, defined with `modifier()` (often as a class field) and
returning a teardown function:

```gts
import Component from '@glimmer/component';
import { modifier } from 'ember-modifier';

export default class Resizable extends Component<{ Element: HTMLDivElement }> {
  observe = modifier((element: HTMLDivElement) => {
    const observer = new ResizeObserver(() => {
      // react to the new size
    });
    observer.observe(element);
    return () => observer.disconnect();
  });

  <template>
    <div {{this.observe}} ...attributes></div>
  </template>
}
```

`app/components/charts/echart.gts` is a complete example of an insert-once `setup` modifier
paired with an `update` modifier that takes positional args.

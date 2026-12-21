---
name: glimmer-component
description: Template for generating Glimmer GTS components following A3 conventions — exported Signature, arrow-function handlers, design-system components, tw: classes, t for strings; class and template-only (TOC) variants
---

# Glimmer GTS Component Template

Place the file at `app/components/{{componentPath}}.gts`. Open one sibling in the same folder
first and match it; folders like `badges/`, `editors/`, `lists/`, `viewers/` have a README.

## Class Component

```gts
import { on } from '@ember/modifier';
import { action } from '@ember/object';
import { service } from '@ember/service';
import { faPen } from '@fortawesome/free-solid-svg-icons';
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { Button, Card, Icon } from '@trusted-american/ember';
import type {{ModelName}}Model from 'a3/models/{{modelName}}';
import type Store from 'a3/services/store';
import { notify } from 'a3/utils/form-decorators';
import { t, tKey } from 'ember-intl';

export interface {{ComponentName}}Signature {
  Args: {
    model: {{ModelName}}Model;
    onEdit?: (model: {{ModelName}}Model) => void;
  };
  Blocks: {
    default: [];
  };
  Element: HTMLDivElement;
}

export default class {{ComponentName}} extends Component<{{ComponentName}}Signature> {
  @service declare store: Store;

  @tracked isExpanded = false;

  get hasEdit(): boolean {
    return Boolean(this.args.onEdit);
  }

  // plain handlers: arrow-function fields
  toggle = () => {
    this.isExpanded = !this.isExpanded;
  };

  edit = () => {
    this.args.onEdit?.(this.args.model);
  };

  // @action only where another decorator is stacked
  @action
  @notify(
    tKey('models.{{modelKey}}.actions.save.success'),
    tKey('models.{{modelKey}}.actions.save.error'),
  )
  async save() {
    await this.args.model.save();
  }

  <template>
    <Card class="tw:mb-4" data-test-{{kebabName}} ...attributes as |card|>
      <card.header>
        <div class="tw:flex tw:items-center tw:justify-between tw:gap-2">
          <span class="tw:font-semibold tw:truncate">
            {{t "components.{{componentKey}}.title"}}
          </span>
          {{#if this.hasEdit}}
            <Button
              @label={{t "buttons.edit"}}
              @icon={{faPen}}
              @isIconOnly={{true}}
              @isOutline={{true}}
              {{on "click" this.edit}}
              data-test-edit
            />
          {{/if}}
        </div>
      </card.header>
      <card.body>
        {{yield}}
      </card.body>
    </Card>
  </template>
}
```

## Template-only Variant (no state, no services)

```gts
import type { TOC } from '@ember/component/template-only';
import { Badge } from '@trusted-american/ember';
import type {{ModelName}}Model from 'a3/models/{{modelName}}';
import { t } from 'ember-intl';
import { eq } from 'ember-truth-helpers';

export interface {{ComponentName}}Signature {
  Args: {
    status: {{ModelName}}Model['status'];
  };
}

const {{ComponentName}}: TOC<{{ComponentName}}Signature> = <template>
  {{#if (eq "open" @status)}}
    <Badge @label={{t "models.{{modelKey}}.attrs.status.opts.open"}} @color="success" />
  {{/if}}
</template>;

export default {{ComponentName}};
```

## Variables

- `{{componentPath}}` — kebab path under `app/components/` (e.g. `badges/ticket-status`)
- `{{ComponentName}}` — the path in PascalCase (`BadgesTicketStatus`)
- `{{kebabName}}` — kebab-case for the `data-test-*` attribute
- `{{ModelName}}` / `{{modelName}}` — model class / file name (`Ticket` / `ticket`)
- `{{modelKey}}` / `{{componentKey}}` — camelCase translation keys under `models.` /
  `components.` (add them to `translations/models/en-us.yml` /
  `translations/components/en-us.yml`)

## Checklist

- Signature exported; optional args marked `?`; `Element` matches the `...attributes` element
- No bare strings — every label goes through `t`; new keys added, none orphaned (`lint:intl`)
- DS components (`import { … } from '@trusted-american/ember'`) instead of Bootstrap markup;
  icons as `IconDefinition`s from `@fortawesome/free-solid-svg-icons`
- Layout with `tw:` utilities; `data-test-*` on interactive/asserted elements
- Delete the parts you don't need (`Blocks`, services, the `@notify` save)

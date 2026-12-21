## @ember/modifier

### `on` — DOM event listener

`import { on } from '@ember/modifier';`

Adds a listener that is removed with the element. Handlers are arrow-function fields (or
`@action` methods), so `this` is bound.

```gts
// app/components/banners/impersonation.gts (abridged)
export default class BannersImpersonation extends Component<BannersImpersonationSignature> {
  click = (event: Event) => {
    event.preventDefault();
    this.args.onClick();
  };

  <template>
    <a href="#" class="text-reset" data-test-deimpersonate {{on "click" this.click}}>
      {{t "components.banners.impersonation.message"}}
    </a>
  </template>
}
```

- On DS components, `{{on}}` goes on the component and lands on its root element:
  `<Button @label={{t "buttons.signOut"}} @color="primary" {{on "click" this.reload}} />`.
- With arguments: `{{on "click" (fn this.select client)}}`.
- Options as named args: `{{on "scroll" this.onScroll passive=true}}`, `once=true`,
  `capture=true`.
- Form submit: A3's `Form` component (`app/components/form.gts`) owns
  `{{on "submit" this.submit}}`, validation (`@checkValidity`), and calls `@onSave` — use it
  instead of a hand-rolled `<form>`.
- App-wide keyboard shortcuts use `ember-keyboard` (`on-key`) — see
  `ember-keyboard-sortable`; a plain `{{on "keydown" …}}` is fine for element-local keys.

Other modifiers come from `ember-modifier` (`app/modifiers/autofocus.ts`) or the DS
(`tooltip`, `collapse`, `dropdown` from `@trusted-american/ember`).

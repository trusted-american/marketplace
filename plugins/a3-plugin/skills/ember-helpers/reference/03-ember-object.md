## @ember/object

`import { action, get, set, notifyPropertyChange } from '@ember/object';`

### `action`

Binds a method to its instance. In A3 it is almost always stacked with another decorator —
decorators can't be applied to arrow-function fields:

```ts
// app/controllers/admin/agencies/index.ts
@action
@confirm(tKey('models.agency.actions.delete.confirm'))
@notify(
  tKey('models.agency.actions.delete.success'),
  tKey('models.agency.actions.delete.error'),
)
async delete(agency: AgencyModel) {
  // …
  await agency.destroyRecord();
  await this.model.agencies.update();
}

// plain handlers in the same class are arrow fields
cancel = (agency?: AgencyModel) => {
  agency?.rollbackAttributes();
  this.agency = undefined;
};
```

`@action` must come **first** (outermost). `@checkValidity` from
`@trusted-american/ember/utils/check-validity` is stacked the same way
(`app/components/form.gts`).

### `get`, `set`

Path access on objects, still used for dynamic keys:
`get(last, this.sortBy as string)` in `app/controllers/-paginated.ts`. Prefer plain property
access everywhere else; `this.set()` does not exist on native classes.

### `notifyPropertyChange`

Forces dependents of an untracked property to recompute. Prefer a `@tracked` field (reassigned
on change) in new code.

No `computed`, observers, or `EmberObject.extend` in new code.

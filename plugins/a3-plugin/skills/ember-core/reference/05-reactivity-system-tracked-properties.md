## 5. Reactivity System (Tracked Properties)

### 5.1 Basic Tracked State

```typescript
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';

export default class CounterComponent extends Component {
  @tracked count = 0;
  @tracked name = '';
  @tracked items: string[] = [];

  // Getters that read tracked properties are auto-tracked
  get doubleCount(): number {
    return this.count * 2;
  }

  get isEmpty(): boolean {
    return this.items.length === 0;
  }

  increment = () => {
    this.count++; // Triggers re-render of anything reading this.count or doubleCount
  };

  addItem = (item: string) => {
    // MUST create a new array reference for tracking to detect the change
    this.items = [...this.items, item];
  };

  removeItem = (index: number) => {
    this.items = this.items.filter((_, i) => i !== index);
  };
}
```

### 5.2 Collections: reassign, don't mutate

A3 does not use `tracked-built-ins` in app code (it is installed but never imported). Arrays
and objects live in `@tracked` fields and are **replaced** on every change:

```ts
// app/components/csv-import.gts
this.tags = [...this.tags, tag];

// app/components/banners/ticker.gts
this.messages = [...this.messages, message];
```

Same for removal (`this.items = this.items.filter(...)`) and objects
(`this.filters = { ...this.filters, [key]: value }`). Mutating in place (`push`, `splice`,
`obj.x = …`) does **not** re-render.

If a feature really needs deep, in-place tracking (large collections mutated often), see the
`tracked-built-ins` skill — and expect a reviewer to ask why reassignment wasn't enough.

### 5.3 Auto-tracking Rules

1. **Tracked properties** trigger re-renders when their value is set (even to the same value)
2. **Getters** that read tracked properties are automatically tracked — no decoration needed
3. **Plain arrays/objects** require a new reference (`this.arr = [...this.arr, item]`)
4. **In-place mutation** of a plain array/object is invisible to tracking (A3 reassigns instead)
5. **Services** with tracked properties trigger re-renders across the entire app
   (`@localStorage` from `ember-local-storage-decorator` is tracked too — see `chart-theme`)
6. **Args** (`this.args.foo`) are auto-tracked — changes from the parent re-render the child
7. **Two reads in one render cycle** always return the same value (consistency guarantee)

---

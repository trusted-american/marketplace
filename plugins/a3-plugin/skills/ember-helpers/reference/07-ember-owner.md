## @ember/owner

```ts
import { getOwner, setOwner } from '@ember/owner';
import type Owner from '@ember/owner';
```

### `getOwner`

Returns the DI container for an object the framework created. A3 uses it where `@service`
can't reach — inside decorators:

```ts
// app/utils/form-decorators.ts (abridged)
descriptor.value = function (...args: unknown[]): unknown {
  const intl = getOwner(this)!.lookup('service:intl');
  const message = intl.exists(messageKey) ? intl.t(messageKey) : messageKey;
  const confirmed = window.confirm(message);
  if (confirmed) {
    return method.apply(this, args);
  }
};
```

`lookup('service:intl')` is typed through the service registries, so no cast is needed.

### `Owner` type

Constructor overrides take it as the first parameter:

```ts
// app/components/star-rating.gts
constructor(owner: Owner, args: StarRatingSignature['Args']) {
  super(owner, args);
  // …
}
```

### `setOwner`

Attach an owner to an object you construct yourself so its `@service` fields resolve:
`setOwner(instance, getOwner(this)!)`. Rare in A3 — prefer a service or pass values in.

In tests, `this.owner.lookup('service:store')` / `this.owner.register('service:x', Stub)`.

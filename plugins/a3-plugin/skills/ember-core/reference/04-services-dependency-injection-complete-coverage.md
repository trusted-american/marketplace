## 4. Services (Dependency Injection) — Complete Coverage

### 4.1 What is a Service?

A service is a **singleton** object that lives for the duration of the application.
It is created lazily on first access and shared across all consumers (routes,
controllers, components, other services).

### 4.2 Declaring a Service

```ts
// app/services/chart-theme.ts
import Service from '@ember/service';
import type { Theme } from '@trusted-american/ember/helpers/theme';
import localStorage from 'ember-local-storage-decorator';

export default class ChartThemeService extends Service {
  @localStorage theme: Theme = 'light';
}

declare module '@ember/service' {
  interface Registry {
    'chart-theme': ChartThemeService;
  }
}
```

Every A3 service registers itself in the `@ember/service` `Registry` at the bottom of its
file. Methods are plain methods or arrow fields; services that call `onCall` functions wrap
`httpsCallable` in a private helper (see `app/services/tma-groups.ts`).

### 4.3 Service Lifecycle

| Phase | Details |
|---|---|
| **Creation** | Lazy — created the FIRST time any consumer accesses it via `@service` |
| **Singleton scope** | ONE instance per application. All injections resolve to the same object |
| **Persistence** | Lives for the entire application lifetime. Survives route transitions |
| **Destruction** | `willDestroy()` fires only when the application is torn down (in tests, between each test; in production, essentially never) |

**Cross-route persistence:** Because services are singletons, tracked properties
on a service are shared across every route and component. Changing a tracked
property on a service triggers re-render in EVERY template that reads it.

```ts
// open-ticket-count keeps @tracked counts that the admin and TMA admin sidebars both read;
// updating them on the service re-renders every consumer.
@service declare openTicketCount: OpenTicketCount;
```

### 4.4 Injecting a Service

```ts
import type RouterService from '@ember/routing/router-service';
import { service } from '@ember/service';
import Component from '@glimmer/component';
import type CurrentUser from 'a3/services/current-user';
import type Store from 'a3/services/store';
import type FlashMessages from 'ember-cli-flash/services/flash-messages';
import type Abilities from 'ember-can/services/abilities';
import { type IntlService as Intl } from 'ember-intl';

export default class Example extends Component {
  @service declare router: RouterService;
  @service declare store: Store;
  @service declare currentUser: CurrentUser;   // 'current-user' resolved from camelCase
  @service declare flashMessages: FlashMessages;
  @service declare intl: Intl;
  @service declare abilities: Abilities;
}
```

A3 relies on the camelCase → dasherized name mapping; an explicit name appears only when the
property is named differently (`@service('search') declare searchService: Search;`). `declare` is required so the class field doesn't shadow the
injection. Outside the DI graph (e.g. a decorator), use
`getOwner(this)!.lookup('service:intl')` as `app/utils/form-decorators.ts` does.

### 4.5 Lazy Instantiation Detail

Services are NOT created at application boot. They are created when first
accessed. This means:

1. If nothing ever accesses `@service myService`, `MyService` is never instantiated
2. The constructor runs on first access (NOT when the consumer is created)
3. If the service has side effects in its constructor (WebSocket connection, etc.), those only fire on first access

```typescript
export default class WebSocketService extends Service {
  socket: WebSocket | null = null;

  constructor(owner: Owner) {
    super(owner);
    // This only runs when some component/route first accesses @service webSocket
    this.socket = new WebSocket('wss://...');
  }

  willDestroy(): void {
    super.willDestroy();
    this.socket?.close();
  }
}
```

### 4.6 Key A3 Services

| Injection | Type import | Purpose |
|---|---|---|
| `store` | `a3/services/store` | `store.request(...)`, `createRecord`, `getCount` / `getSum` |
| `session` | `a3/services/session` | Firebase Auth session (`requireAuthentication`, `getToken`, MFA) |
| `currentUser` | `a3/services/current-user` | `currentUser.user` — the signed-in `UserModel` |
| `router` | `@ember/routing/router-service` | navigation |
| `intl` | `ember-intl` (`type IntlService as Intl`) | `this.intl.t('key')` |
| `flashMessages` | `ember-cli-flash/services/flash-messages` | toasts (usually via `@notify`) |
| `abilities` | `ember-can/services/abilities` | `this.abilities.cannot('read agency')` |
| `search` | `a3/services/search` | Algolia |
| `recentRecords`, `analytics`, `appUpdate`, `chartTheme`, `openTicketCount`, `clientMerges`, `remediationEnrollments`, `pdf`, `csv`, `xlsx`, `tma*` | `a3/services/<name>` | see `a3-architecture` |

There are no `notifications`, `permissions`, `firestore`, `algolia`, or `intercom` services.

### 4.7 Service Registration

A file at `app/services/<name>.ts` is registered as `service:<name>` automatically. A3 has no
initializers; tests swap services with `this.owner.register('service:<name>', Stub)`.

---

## @ember/service

### `service` — injection

`import { service } from '@ember/service';`

```ts
import type RouterService from '@ember/routing/router-service';
import { service } from '@ember/service';
import type CurrentUser from 'a3/services/current-user';
import type Store from 'a3/services/store';
import type Abilities from 'ember-can/services/abilities';
import type FlashMessages from 'ember-cli-flash/services/flash-messages';
import { type IntlService as Intl } from 'ember-intl';

@service declare router: RouterService;
@service declare store: Store;
@service declare currentUser: CurrentUser;     // → service:current-user
@service declare flashMessages: FlashMessages; // → service:flash-messages
@service declare intl: Intl;
@service declare abilities: Abilities;
```

- The camelCase property maps to the dasherized service name. Pass a name only when the
  property differs: `@service('search') declare searchService: Search;`.
- `declare` is required (otherwise the field shadows the injection).
- Template-only components can't inject — make the component a class or pass data as args.

### Services that exist in A3

`store`, `session`, `current-user`, `search`, `analytics`, `app-update`, `chart-theme`,
`client-merges`, `remediation-enrollments`, `open-ticket-count`, `recent-records`, `pdf`,
`csv`, `xlsx`, `tma-groups`, `tma-purl-recipients`, `tma-membership-coverage`,
`tma-workbench-request`, `tma-admin-counts` (all in `app/services/`), plus `router`, `intl`,
`abilities`, `flash-messages` from Ember and addons. There is no `firestore`, `algolia`,
`intercom`, `notifications`, or `permissions` service, and no `session.hasPermission` —
permissions are abilities (`this.abilities.can('create client')`).

### A service of your own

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

Services calling `onCall` Cloud Functions wrap `httpsCallable(getFunctions(), name)` in a
private helper — see `app/services/tma-groups.ts`.

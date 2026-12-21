## 20. Quick Reference Tables

### 20.1 Import Map

| Import | Package | Purpose |
|---|---|---|
| `EmberRouter` | `@embroider/router` | Router base class (`app/router.ts`) |
| `Route` | `@ember/routing/route` | Route class |
| `PaginatedRoute`, `buildPaginatedQuery` | `a3/routes/-paginated` (relative `../-paginated` in routes) | Cursor-paginated list routes |
| `PaginatedController` | `a3/controllers/-paginated` | Paginated list controllers |
| `findRecord`, `query` | `@warp-drive/legacy/compat/builders` | `store.request` builders (Firestore) |
| `findRecord`, `query` | `a3/builders/functions` | `store.request` builders (Cloud Functions) |
| `RouterService` | `@ember/routing/router-service` | Router service type |
| `Controller` | `@ember/controller` | Controller class |
| `Service` | `@ember/service` | Service base class |
| `{ service }` | `@ember/service` | Service injection decorator |
| `Component` | `@glimmer/component` | Glimmer component class |
| `{ tracked }` | `@glimmer/tracking` | Tracked property decorator |
| `{ action }` | `@ember/object` | Action decorator |
| `{ on }` | `@ember/modifier` | Event listener modifier |
| `{ fn }` | `@ember/helper` | Partial application helper |
| `{ hash }` | `@ember/helper` | POJO creation helper |
| `{ array }` | `@ember/helper` | Array creation helper |
| `{ get }` | `@ember/helper` | Dynamic property access helper |
| `{ concat }` | `@ember/helper` | String concatenation helper |
| `{ LinkTo }` | `@ember/routing` | Link component |
| `{ modifier }` | `ember-modifier` | Custom modifier factory |
| `Helper` | `@ember/component/helper` | Class helper (when a service is needed) |
| `{ guidFor }` | `@ember/object/internals` | Per-instance id (`id = guidFor(this)` in `editors/-editor.gts`) |
| `{ trustHTML }` | `@ember/template` | Mark trusted HTML (A3's convention) |
| `type TOC` | `@ember/component/template-only` | Template-only component type |
| `{ confirm, loading, notify }` | `a3/utils/form-decorators` | Action decorators |
| `{ getOwner, setOwner }` | `@ember/owner` | DI owner access |
| `{ registerDestructor }` | `@ember/destroyable` | Cleanup registration |
| `{ schedule, later, ... }` | `@ember/runloop` | Run loop utilities |
| `{ get, set, notifyPropertyChange }` | `@ember/object` | Object utilities (no `computed` in new code) |

### 20.2 Route Hook Cheat Sheet

| Hook | Receives | Returns | Purpose |
|---|---|---|---|
| `beforeModel` | `transition` | `void \| Promise` | Auth, redirects (no model needed) |
| `model` | `params, transition` | `any \| Promise` | Load data with `store.request` |
| `afterModel` | `model, transition` | `void \| Promise` | Post-load redirects, validation |
| `setupController` | `controller, model, transition` | `void` | Pass extra data to controller |
| `resetController` | `controller, isExiting, transition` | `void` | Clean up state on exit |
| `redirect` | `model, transition` | `void` | Legacy redirect hook |
| `serialize` | `model, params` | `object` | Model-to-URL params |
| `buildRouteInfoMetadata` | *(none)* | `any` | Attach metadata to RouteInfo |

### 20.3 Router Service Cheat Sheet

| Method/Property | Purpose |
|---|---|
| `transitionTo(route, ...models, options)` | Navigate (pushState) |
| `replaceWith(route, ...models, options)` | Navigate (replaceState) |
| `urlFor(route, ...models, options)` | Generate URL string |
| `recognize(url)` | Parse URL to RouteInfo |
| `recognizeAndLoad(url)` | Parse URL and load model |
| `isActive(route, ...models, options)` | Check if route is active |
| `currentURL` | Current full URL |
| `currentRouteName` | Current route dot-name |
| `currentRoute` | Current RouteInfo |
| `on('routeWillChange', fn)` | Before transition |
| `on('routeDidChange', fn)` | After transition |

---

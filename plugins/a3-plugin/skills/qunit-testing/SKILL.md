---
name: qunit-testing
description: A3 testing reference — QUnit app tests (acceptance .ts, integration .gts, unit .ts) built on the a3/tests/helpers setup wrappers, signIn against seeded emulator accounts, client-SDK seeding with cleanup, .flash-success, design-system data-test hooks, power-select test helpers, behavioural ability tests, CI's acceptance partitions by module name, and the mocha Cloud Functions suite (firebase-functions-test wrap, rules tests on demo-rules, Mailgun stub, index.ts registration)
version: 0.2.0
---

# Testing A3

> Full, copyable examples: `reference/app-tests.md` (acceptance, integration, unit, abilities,
> qunit-dom cheat sheet) and `reference/functions-tests.md` (mocha suite in `functions/`).

## Policy

Tests are **written, never run locally** — no `ember test`, `pnpm test*`, `firebase emulators:*`. CI runs
them on a **ready-for-review** PR: every job in `.github/workflows/ci.yml` has
`if: github.event.pull_request.draft == false`, so a draft PR runs nothing. Read results with
`gh pr checks` / `gh run view --log-failed`.

CI jobs: **Lint** (`pnpm lint`, includes `ember-tsc --noEmit`, so tests must type-check), five
**Test (…)** partitions of the app suite, each against its own emulator seeded from `emulator-data/`, and
**Test (Functions)** (`pnpm test:functions`).

## Layout and naming

| Kind | Path | Ext | Module name | Setup (from `a3/tests/helpers`) |
|---|---|---|---|---|
| Acceptance | `tests/acceptance/{admin,authenticated,tma}/…-test.ts` (+ top level: `login`, `onboarding`, …) | `.ts` | `'Acceptance \| admin/accounting/statements/statement'` — the route path with `/` | `setupApplicationTest` |
| Integration | `tests/integration/components/<same path as app/components>-test.gts` (also `helpers/`, `modifiers/`) | **`.gts`** | `'Integration \| Component \| editors/carrier-fact'` | `setupRenderingTest` |
| Unit | `tests/unit/{abilities,adapters,controllers,models,routes,serializers,services,transforms,utils}/…-test.ts` | `.ts` | `'Unit \| Ability \| carrier-fact'`, `'Unit \| Model \| tma referral'` | `setupTest` |

Extra modules in one file get a suffix: `'Acceptance | admin/accounting | access'`.

**Module names decide which CI job runs the test.** The `Test (…)` matrix in `ci.yml` passes QUnit regex
filters over `"module: test name"` (`/i` because `ember test` lowercases `--filter`):

```yaml
- name: unit + integration   # everything that is not acceptance
  filter: '!/^acceptance\s\|/i'
- name: tma (acceptance)     # Acceptance | tma/…  (and "Acceptance | tma: …")
  filter: '/^acceptance\s\|\stma(\/|:|\s)/i'
- name: admin (acceptance)   # Acceptance | admin/…, incl. tests/acceptance/admin-test.ts
  filter: '/^acceptance\s\|\sadmin(\/|:|\s)/i'
- name: agent (acceptance)   # Acceptance | authenticated/…
  filter: '/^acceptance\s\|\sauthenticated(\/|:|\s)/i'
- name: other (acceptance)   # the complement: login, reset, onboarding, client-form, …
  filter: '/^acceptance\s\|\s(?!(admin|authenticated|tma)(\/|:|\s))/i'
```

So name a module after its route tree (`Acceptance | tma/…`, `| admin/…`, `| authenticated/…`); a name
like `Acceptance | Admin Foo` silently lands in "other". If a partition is added or rebalanced, the
exclusions in "other" must stay identical to the prefixes.

## Setup wrappers — always import from `a3/tests/helpers`, never `ember-qunit`

`tests/helpers/index.ts` wraps ember-qunit:

- `setupApplicationTest` — registers a no-op `service:user-idle`; after each test
  `invalidateSession()` and signs out of Firebase Auth.
- `setupRenderingTest` / `setupTest` — `setupIntl(hooks, 'en-us')` (real English renders, e.g. a required
  label reads `"Status Required"`) and a Firebase sign-out after each test.

## Users and data

- **Acceptance sign-in**: `import signIn from 'a3/tests/helpers/sign-in'`; `await signIn(email, password)`
  signs in against the Auth emulator (answering the MFA challenge from the emulator's verification codes)
  and authenticates the ember-simple-auth session; it returns the Firebase `User` (`user.uid`).
  The seeded fixtures the suite uses:

  | Account | Role in tests |
  |---|---|
  | `cfries@taia.us` / `password` | admin — almost every `admin/*` and `tma/*` module |
  | `bar@gmail.com` / `foobar` | agent (non-admin) — the `… \| access` modules assert it is turned away (`currentURL() === '/a3'`) |
  | `foo@gmail.com` / `foobar` | the user for agent-side flows (`authenticated/settings/*`, `authenticated/contracting`, `authenticated-test.ts`) |
  | `nomfa@gmail.com` / `password` | account without MFA (`login-test.ts`) |

- **Seed** what a test needs with the Firebase client SDK in `beforeEach` and **delete it in
  `afterEach`** — emulator writes persist for the whole run and other modules read the same data:
  `setDoc(doc(db, 'statements', '1').withConverter(converter<Serialized<StatementModel>>()), {...})` with
  `converter` from `a3/utils/converter`, then `deleteDoc` (copy
  `tests/acceptance/admin/accounting/statements/statement-test.ts`).
- **Rendering/unit tests** have no session: set the current user directly —
  `currentUser['_user'] = store.push<UserModel>({ data: { id, type: 'user', attributes: { permission: { isAdmin: true } } } })`
  or `signInAs(this.owner, { isAdmin: true })` from `a3/tests/helpers/sign-in-as`.
- Records: `store.createRecord<CarrierFactModel>('carrier-fact', {})` — pass the model type whenever the test
  reads fields, or Glint rejects it.
- `@confirm` actions call `window.confirm`: stub it (`window.confirm = () => true`) and restore it.

## Selectors and assertions

- Prefer your own `data-test-<name>` (added via `...attributes`; on DS form fields it lands on the `<input>`).
- DS components carry fixed hooks: `[data-test-heading]`, `[data-test-table]`, `[data-test-placeholder]`,
  `[data-test-spinner]`, `[data-test-alert]`, `[data-test-badge]`, `[data-test-modal]`, `[data-test-nav-item]`,
  `[data-test-list-filter]`, … (list in `skills/taia-design-system/reference/component-signatures.md`).
- Flash messages: in acceptance tests assert `.flash-success` / `.flash-danger` / `.flash-warning`
  (`app/components/toasts.gts` uses `@messageStylePrefix="flash-"`). Rendering tests have no `<Toasts />`;
  read `this.owner.lookup('service:flash-messages').queue` (see `tests/integration/components/tma/purl-log-test.gts`).
- Power selects: `import { selectChoose, selectSearch } from 'ember-power-select/test-support'` —
  `await selectChoose('[data-test-carrier]', 'Another Carrier')`; for async search
  `await selectSearch('[data-test-user]', 'Fries, Charles')` then
  `await selectChoose('[data-test-user]', '.ember-power-select-option', 0)`. Native `FormSelect`: `select()`.

## Integration tests are `.gts` with closure locals

No `this.set` / `{{this.x}}` (0 uses). Declare values in the test and reference them in `<template>`; for
changing state use a local class with `@tracked` fields and `await rerender()`
(`tests/integration/components/badges/client-address-type-test.gts`). Callbacks are closures, usually
`() => assert.step('saved')` + `assert.verifySteps([...])`.

## Abilities: test behaviour, per persona

One test per persona, each pushing the current user and asserting all four `can*` getters
(`tests/unit/abilities/carrier-fact-test.ts`):

1. admin **with** the flag (`permission: { isAdmin: true, canUpdateCarrier: true }`)
2. admin **without** it (`permission: { isAdmin: true }`) — flags only count for admins
3. non-admin agent (`attributes: { isEnabled: true }`, and `isEnabled: false` for the disabled case)

## Other helpers in `tests/helpers/`

| Helper | Use |
|---|---|
| `sign-in-as.ts` | `signInAs(owner, { isAdmin })` — current user for rendering tests |
| `echart.ts` | `waitForChart`, `chartItems`, `clickChartItem`, `chartSeriesData`, `chartTexts` for ECharts SVG |
| `grant-remediation.ts` | `grantRemediation(owner)` — gives the seeded admin `canReadRemediation`; call before `visit` |
| `as-referring-agent.ts` | `asReferringAgent(owner)` + `setupReferringAgentRollback(hooks)` (TMA referring-agent view) |
| `stripe-account.ts` | `clearStripeAccount` / `restoreStripeAccount` — always as a pair |
| `enrollment-logs.ts`, `licenses.ts`, `knowledge-hub.ts` | seed/clear fixtures for those features |
| `filll-in-csv.ts` (sic), `derequire.ts` | `fillInCSV(rows)` on `[data-test-file]`; drop `required` from an input |

## Cloud Functions tests (summary)

`functions/src/tests/**` — mocha + `node:assert/strict`, compiled by `tsc` and run as `mocha "lib/tests"`
against the emulators. **A file only runs if `functions/src/tests/index.ts` imports it**
(`import './firestore/notifications/create-test.js';`). Triggers and callables: `wrap()` from
`firebase-functions-test`; rules: `rulesEnv()` / `seedUser()` / `as(uid)` from `tests/rules/setup.ts` on
project `demo-rules`; email: `stubMailgun()` from `tests/utils/mailgun-stub.ts`. Details in
`reference/functions-tests.md`.

## Checklist

- [ ] Imports from `a3/tests/helpers`; integration tests are `.gts`; no `this.set`
- [ ] Module name matches the route tree / component path (CI partition)
- [ ] `signIn` with a seeded fixture; seeded docs deleted in `afterEach`; `window.confirm` restored
- [ ] Every helper used in a `<template>` imported (`array`, `hash`, `fn` from `@ember/helper`)
- [ ] `createRecord<XModel>` / `store.push<XModel>` typed where fields are read
- [ ] Ability tests cover admin-with-flag, admin-without-flag, non-admin
- [ ] New functions test file registered in `functions/src/tests/index.ts`

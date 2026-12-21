---
name: a3-architecture
description: Architecture map of the A3 insurance platform (incl. TMA) — stack, directory layout, store.request data flow, Cloud Functions path, domain models, route trees, services, config files, and dev commands
version: 0.2.0
---

# A3 Platform Architecture Reference

A3 is Trusted American Insurance Agency's agent platform: contacts (CRM), enrollments,
contracting, commissions, marketing services, and support. **TMA** (Trusted Medicare Answers)
is a second product inside the same app — agents sell memberships through pURL forms, with its
own `tma` and `tma-admin` route trees. Treat it as a first-class domain, not an add-on.

The codebase is the source of truth. When this map and the code disagree, grep the code.

## Stack

| Layer | Technology (version in `package.json`) |
|-------|-----------|
| Frontend | Ember 6.9 (Octane, strict-mode `.gts`), TypeScript 5.9, Glint (`ember-tsc`) |
| Build | Vite 7 + Embroider (`@embroider/vite`, `@embroider/compat`) — see `build-system` |
| UI | `@trusted-american/ember` design system (barrel imports), FontAwesome 7 icons |
| Styling | Tailwind 4 with `prefix(tw)` → `tw:flex`; Bootstrap 5.3 CSS loaded globally |
| Data | WarpDrive 5.8 (`@warp-drive/legacy` models, `useLegacyStore`) + `ember-cloud-firestore-adapter` 4.3 |
| Database | Cloud Firestore; Realtime Database only for presence (`functions/src/database/status/`) |
| Auth | Firebase Auth + ember-simple-auth (`app/authenticators/firebase.ts`) |
| Permissions | ember-can abilities (`app/abilities/`) mirrored by `firestore.rules` |
| i18n | ember-intl 8, namespaced YAML in `translations/` |
| Backend | Cloud Functions v2 (`firebase-functions` 6, Node 22) in `functions/` |
| Integrations | Stripe, Algolia, Mailgun, PandaDoc, OpenAI, Intercom, Sentry, Google Maps, Vimeo |
| Charts | Apache ECharts 6 (`app/components/charts/`, `chart-theme` service) |
| State machines | XState 5 + `ember-statechart-component` |
| Hosting | Netlify (frontend); Firebase project `taia-brokers-prod` (functions, rules, indexes) |
| CI/CD | GitHub Actions `ci.yml` on non-draft PRs; `deploy.yml` on a published GitHub release (a human step) |

## Directory Structure

```
a3/
├── app/
│   ├── abilities/        ember-can abilities (~100); base classes -ability.ts, base.ts
│   ├── adapters/         application.ts (Firestore), firebase.ts (REST → Cloud Functions),
│   │                     stripe/ mailgun/ pandadoc/ ritter/ …
│   ├── authenticators/   firebase.ts (ember-simple-auth authenticator)
│   ├── builders/         functions.ts (JSON:API requests to Cloud Functions), wordpress.ts
│   ├── components/       ~500 .gts; tma/ (~65), admin/, badges/, editors/, lists/, viewers/ …
│   ├── config/           environment.ts — typed loader only (values live in config/environment.js)
│   ├── controllers/      query-param pages; -paginated.ts base class
│   ├── deprecation-workflow.ts   loaded in development only (app/app.ts)
│   ├── handlers/         WarpDrive request handlers: auth.ts (Bearer token), wordpress.ts
│   ├── helpers/ modifiers/        a few app-local ones
│   ├── models/           ~110 models; base.ts (createdAt/By, modifiedAt/By), -model.ts
│   ├── routes/           ~370; -paginated.ts base class; tma/-gated.ts
│   ├── serializers/ transforms/ session-stores/
│   ├── services/         ~20 (table below)
│   ├── styles/app.css    Tailwind layers + app CSS
│   ├── templates/        ~480 .gts route templates (template-only or class components)
│   ├── utils/            ~100; form-decorators.ts, schemas/, converter.ts …
│   ├── app.ts            boot: Sentry, Intercom, setBuildURLConfig (Cloud Functions host)
│   └── router.ts         route map
├── config/environment.js runtime config (Firebase, Algolia, Stripe prices, PandaDoc forms…)
├── functions/src/        auth/ database/ firestore/ https/ pubsub/ scripts/ tests/ utils/ models/
│                         (storage/ and analytics/ are empty) — index.ts exports every function
├── tests/                acceptance/ integration/ unit/ helpers/ (~1,300 files)
├── translations/         en-us.yml + components/ models/ routes/ (namespaced)
├── types/                global.d.ts (global ModelFrom), glint.d.ts, shims for untyped addons
├── firestore.rules  firestore.indexes.json  storage.rules  database.rules.json  firebase.json
└── algolia/  docs/  emulator-data/  public/
```

## Data Flow

**Read** — a route `model()` hook calls `this.store.request(builder(...))`; nothing uses the
legacy `store.query/findRecord/findAll`:

```ts
// app/routes/admin/agencies/agency.ts (abridged)
const { content: agency } = await this.store.request(
  findRecord<AgencyModel>('agency', agency_id), // from '@warp-drive/legacy/compat/builders'
);
const { content: templates } = await this.store.request(
  _query<MessageTemplateModel>('message-template', {
    filter: (ref: Query) => query(ref, orderBy('name')), // firebase/firestore constraints
  }),
);
```

Store → `LegacyNetworkHandler` → `app/adapters/application.ts` (CloudFirestoreModularAdapter)
→ Firestore → serializer → cache → `@model` in the `.gts` template. Lists extend
`PaginatedRoute` (`app/routes/-paginated.ts`): cursor-based, 20 per page, with
`buildPaginatedQuery(params, ref)`. Complex queries use `buildReference: (db: Firestore) => …`
(see `app/routes/authenticated/leads.ts`). Aggregates: `store.getCount` / `store.getSum`.

**Write** — `record.save()` / `destroyRecord()` in a controller or class template, wrapped in
`@notify(tKey(...))` / `@confirm` / `@loading` from `app/utils/form-decorators.ts` →
Firestore → `functions/src/firestore/<collection>/` triggers run side effects (Algolia sync,
email, `event` audit records, Stripe).

**Cloud Functions from the browser** — three paths:
1. `a3/builders/functions` (`findRecord`/`query`) → URL from `setBuildURLConfig` in
   `app/app.ts` → `app/handlers/auth.ts` adds the Firebase ID token. Example:
   `app/routes/admin/contracting/documents/index.ts`.
2. Models whose adapter extends `app/adapters/firebase.ts` (REST adapter): `stripe/*`,
   `mailgun/*`, `pandadoc/*`.
3. `httpsCallable(getFunctions(), 'https_<dir>_<name>')` for `onCall` functions (e.g.
   `app/services/tma-groups.ts`). Export names mirror paths in `functions/src/index.ts`.

## Domain Models (`app/models/`)

- **Core**: `user` (agent/admin; `permission` embedded flags), `agency`, `client` (UI says
  *contact*), `carrier`, `product`, `state`, `organization`, `brand`
- **Business**: `enrollment` (+ `-file`, `-note`, `-rider`, `-split`, `-issue`, `-merge`),
  `contract`, `license`, `affiliation`, `quote`, `client-merge`, `enrollment-log` (+ `-row`;
  PlanCompareEdge imports)
- **Financial**: `statement`, `transaction`, `sub-transaction`, `stripe/*`
- **Support & comms**: `ticket` (+ `-message`), `inquiry` (= **commissions inquiry**),
  `message`, `notification`, `event-request` (Medicare event requests)
- **Audit**: `event` — records changes to other records (`createdEvents`, `events` hasMany);
  there is no `activity` model
- **Marketing**: `marketing-event` (upcoming trainings), orders (`website-order`,
  `mailer-order`, `business-card-order`, …), `resource`, `script`, `learning-module`
- **TMA**: `client-form` (pURL "Forms"), `group` (employer groups), `tma-referral`;
  memberships are `enrollment`s of `config.membershipProductID`
- Most entities have `*-file` and `*-note` siblings. There is no `membership` model and no
  main-app groups.

## Route Map (`app/router.ts` — read it for anything not listed)

| Tree | Path | Key children |
|------|------|--------------|
| public | `/login` `/reset` `/onboarding` `/session` `/order` `/payment-update` `/membership-complete` | `client-form` `/contact-forms/:client_form_id`, `client` `/contacts/:client_id` |
| `authenticated` | `/a3` | `clients` (`/contacts`, child `client` → enrollments, quotes, health, files), `users` (`/agents`), `leads`, `enrollments`, `statements`, `agencies`, `carriers`, `contracting`, `tools/quotes`, `services/*`, `resources`, `knowledge-hub`, `support` (inquiries, tickets, `event-requests` = `/medicare-events`), `marketing-events` (`/upcoming-trainings`), `calendar`, `settings/*`, `search` |
| `admin` | `/admin` | `users` (`/agents`), `agencies`, `clients` (`/contacts`), `enrollments` (+ `enrollment-logs`), `carriers`, `contracting/*`, `accounting`, `quotes`, `inquiries` (`/commissions-inquiries`), `tickets`, `marketing/*`, `reports`, `remediation`, `products`, `states`, `messages`, `events`, `notifications`, `settings/*`, `search` |
| `tma` | `/tma` | `contacts`, `memberships`, `groups`, `purls` (`/forms`), `stripe`, `training`, `help`, `tickets`, `search` |
| `tma-admin` | `/tma/admin` | `review`, `agents`, `contracting`, `memberships`, `contacts`, `referrals`, `groups`, `purls` (`/forms`), `tickets`, `search` |

Route **names** keep old words where paths were renamed (`clients` → `/contacts`, `users` →
`/agents`, `purls` → `/forms`). `authenticated`, `admin`, `tma`, `tma-admin` each gate auth +
onboarding in `beforeModel`; `admin` also requires `permission.isAdmin`; TMA pages extend
`GatedTmaRoute` (`app/routes/tma/-gated.ts`). Per-section guards throw
`new Error('ability-denied')`, rendered as `<AccessDenied />` by that tree's `error.gts`.

## TMA

Routes `app/routes/tma{,-admin}/`, templates `app/templates/tma{,-admin}/`, components
`app/components/tma/`, services `tma-groups`, `tma-purl-recipients`,
`tma-membership-coverage`, `tma-workbench-request`, `tma-admin-counts`; backend in
`functions/src/https/{purls,tma-memberships,groups,memberships}/` and
`functions/src/firestore/tma-referrals/`. Most TMA actions are `onCall` functions invoked
through those services.

## Services (`app/services/`)

| Service | Purpose |
|---------|---------|
| `store` | `useLegacyStore` + `getCount`/`getSum` Firestore aggregates |
| `session` | ember-simple-auth session over Firebase Auth (MFA, tokens) |
| `current-user` | loaded `UserModel` (`currentUser.user`), realtime user doc |
| `search` | Algolia queries |
| `analytics` | Firebase Analytics (`trackEvent`, `trackPage`) |
| `app-update` | prompts the PWA service worker to take over on the next transition |
| `chart-theme` | light/dark theme for ECharts instances |
| `client-merges` | duplicate-contact merges via callable functions |
| `remediation-enrollments` | duplicate / out-of-sync enrollment checks (admin remediation) |
| `open-ticket-count` | sidebar ticket badges (admin + TMA admin) |
| `recent-records` | recently viewed records |
| `pdf` / `csv` / `xlsx` | pdf-lib + pdf.js processing; CSV/XLSX upload parsing; Excel export |
| `tma-*` | TMA groups, pURL recipients, membership coverage, workbench hand-off, admin counts |

Also injected: `router`, `intl` (`import { type IntlService as Intl } from 'ember-intl'`),
`abilities` (ember-can), `flash-messages` (ember-cli-flash).

## Key Configuration Files

| File | Purpose |
|------|---------|
| `config/environment.js` | Runtime config: Firebase, emulator ports, Algolia, Stripe price IDs, PandaDoc forms, Sentry |
| `app/config/environment.ts` | Typed loader for the above (`loadConfigFromMeta`); add new keys to its type |
| `firestore.rules` / `storage.rules` / `database.rules.json` | Security rules |
| `firestore.indexes.json` | Composite indexes (`pnpm indexes` regenerates) |
| `firebase.json` | Emulators: functions 5002, firestore 8080, auth 9099, storage 9199, database 9000, pubsub 8085 |
| `ember-cli-build.js` / `vite.config.mjs` / `babel.config.cjs` / `tsconfig.json` | Build — see `build-system` |
| `ember-intl.config.mjs` | Translation namespacing + `lint:intl` rule config |
| `.github/workflows/ci.yml` | Lint, unit+integration, 4 acceptance partitions, functions tests |

## Development Commands (humans only)

`pnpm start` (emulators with `emulator-data`, Vite, functions watch), `pnpm test:app`,
`pnpm test:functions`, `pnpm lint`. **Agents never run tests, builds, type-checks, or
emulators** — CI runs them on the ready-for-review PR. Lint runs only when the plugin's lint
setting is on.

## Where to go next

Components → `glimmer-gts`, `taia-design-system`; routes → `ember-core`; data →
`ember-data-warp-drive`, `ember-cloud-firestore`; permissions → `auth-permissions`,
`firestore-rules`; backend → `cloud-functions`; styling → `tailwind-bootstrap`; tests →
`qunit-testing`.

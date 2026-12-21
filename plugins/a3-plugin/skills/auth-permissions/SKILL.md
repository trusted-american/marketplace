---
name: auth-permissions
description: A3 authentication and authorization as built — Firebase Auth through ember-simple-auth (authenticator:firebase callback, phone MFA, email-verification and onboarding gate), the session and current-user services, the user.permission map (isAdmin, isSuper, canXxx flags that only count for admins), agent access via isEnabled/hasFullAccess/ownership, ember-can abilities (_Ability<T>, BaseAbility<T> with isCreator), can/cannot helpers, and ability-denied route guards
version: 0.2.0
---

# A3 Auth & Permissions

## How to use this skill

Everything for the common tasks is on this page. Read
`reference/01-ability-patterns.md` when writing or reviewing an ability. Firestore and
Storage rules — the enforcement side of every ability — are in the `firestore-rules`
skill.

## Stack

| Layer | Where |
|-------|-------|
| Identity | Firebase Auth (email/password, phone second factor, custom tokens for impersonation) |
| Session | `ember-simple-auth` 8; `app/services/session.ts` extends its `Session` service |
| Authenticator | `app/authenticators/firebase.ts` re-exports `ember-cloud-firestore-adapter/authenticators/firebase` |
| Session store | `app/session-stores/application.ts` — `CookieSessionStore`, `sameSite = 'Strict'` |
| Current user | `app/services/current-user.ts` — the `UserModel` for `request.auth.uid` |
| Authorization (UI) | `ember-can` 8 abilities in `app/abilities/` (~90 files, plus `stripe/`, `pandadoc/`, … folders) |
| Enforcement | `firestore.rules` / `storage.rules`; Cloud Functions check `request.auth` (callables) or verify the Bearer token in `functions/src/utils/create-http-app.ts` |

## Login flow (`app/templates/login.gts`)

1. `LoginRoute.beforeModel` calls `session.prohibitAuthentication('authenticated')`.
2. Submit runs a callback through the authenticator — not `(email, password)`:

   ```ts
   await this.session.authenticate('authenticator:firebase', (auth) =>
     signInWithEmailAndPassword(auth, email!, password!),
   );
   ```

3. Users with MFA get `AuthErrorCodes.MFA_REQUIRED`. The component calls
   `session.getResolver(error)`, `session.sendCode(hint, resolver.session)` (invisible
   reCAPTCHA, disabled against the emulator), then authenticates again with
   `async () => await this.session.verifyCode(resolver, verificationId, code)`.
4. On success, `Session.handleAuthentication` runs `currentUser.load()` first, then the
   default transition (`index` → `authenticated`, i.e. `/a3`). If loading fails the
   session is invalidated.
5. "Remember me" sets the cookie store's `cookieExpirationTime` to 14 days; otherwise the
   cookie is session-only.

Impersonation reuses the same authenticator with a custom token:
`session.authenticate('authenticator:firebase', (auth) => this.session.signInWithToken(auth, token))`
(`app/controllers/admin/users/index.ts`, de-impersonation in `app/templates/application.gts`).

## Boot and the onboarding gate

- `ApplicationRoute.beforeModel` awaits `session.setup()`, then `currentUser.load()`;
  any failure invalidates the session.
- Every signed-in shell route (`authenticated`, `admin`, `tma`, `tma-admin`) does:

  ```ts
  this.session.requireAuthentication(transition, 'login');
  const { user } = this.currentUser;
  const needsOnboarding =
    !this.session.isEmailVerified ||
    !this.session.isEnrolled ||
    !user.isOnboarded;
  if (needsOnboarding) {
    this.router.transitionTo('onboarding');
  }
  ```

  MFA is therefore **mandatory**: `onboarding.gts` steps through email verification
  (`session.sendEmailVerification(url)`), phone MFA enrollment
  (`session.sendEnrollCode` / `verifyEnrollCode`), then the profile fields
  `user.isOnboarded` checks (first/last name, date of birth, primary phone).
- Extra gates on top: `admin` sends non-admins to `index` (`!user.permission.isAdmin`);
  `tma` requires `user.canAccessTma`; `tma-admin` also requires
  `permission.isAdmin && permission.canReadEnrollment`; TMA child pages extend
  `app/routes/tma/-gated.ts`.
- Top-level routes with no `requireAuthentication` include `reset`, `client-form`
  (`/contact-forms/:id`), `client` (`/contacts/:id`), `order`, `payment-update`,
  `membership-complete`. `ClientAbility.canCreate` returns `true` when signed out
  because of the public intake form.
- Sign-out is `session.invalidate()` (nav components, onboarding);
  `FirebaseAdapter.handleResponse` also invalidates on any 401 from Cloud Functions.

## Services

`session` (`app/services/session.ts`, registered as `session: _Session`):
`authenticate(authenticator, fn)`, `getToken()` (ID token for direct Functions calls),
`signInWithToken`, `reauthenticate(password)`, `updatePassword`,
`sendPasswordResetEmail`/`verifyPasswordReset`/`confirmPasswordReset`, `recoverEmail`,
`sendEmailVerification(url)`/`verifyEmail(code)`, and MFA: `isEnrolled`,
`isEmailVerified`, `getResolver`, `sendCode`, `verifyCode`, `sendEnrollCode`,
`verifyEnrollCode`, `unenroll`, `clearRecaptchaVerifier`.
`session.data.authenticated.user` is the Firebase `User`.

`current-user` (`app/services/current-user.ts`):

- `user: UserModel` — a getter that asserts `load()` ran; not nullable, no `isAdmin`
  shortcut on the service.
- `load()` reads `users/{uid}` once with `reload: true`, then again with
  `adapterOptions: { isRealtime: true }` so server-side writes stay live; it also
  identifies the user to analytics/Sentry and sets Realtime Database presence.

## The permission model

Permissions are a map embedded on the user document, typed by `app/models/permission.ts`
(a plain `Model` used as an embedded shape: `@attr({ defaultValue: () => ({}) }) declare
permission: PermissionModel` on `UserModel`):

- `isAdmin` — staff. `isSuper` — super admin. `isVIP`.
- ~54 `canXxx` booleans, grouped per model: `canCreateClient`, `canReadEnrollment`,
  `canFinalizeEnrollment`, `canSendStatement`, `canImpersonateUser`, `canReadRemediation`, …
- Flags only mean something for admins: `hasPermission(key)` is
  `isAdmin && permission[key]` in both `_Ability` and the rules. There are no roles and
  no string permission arrays. Admins manage flags with `editors/permission.gts`;
  `permission-template` records hold reusable presets.

Agents (non-admins) are governed by fields on `UserModel` instead:

| Field / getter | Meaning |
|----------------|---------|
| `isEnabled` | has app access (rules: `isEnabled()`) |
| `isSuspended`, `isBanned` | revoked; `hasGoodStanding` = neither |
| `hasFullAccess` | `isEnabled && hasGoodStanding` — what abilities check for agents |
| `status` | `'active' \| 'inactive' \| 'retired'` |
| `canAccessTma` | `permission.isAdmin \|\| hasFullAccess` |
| ownership | records point at their agent (`user`, `createdBy`, agency `user`/`principal2..5`/`associate..3`, group seats) |

Adding a flag: add it to `app/models/permission.ts` **and**
`functions/src/models/permission.ts`, `app/components/editors/permission.gts`,
`app/components/panes/permission.gts`, then use it in the ability and the rules.

## Abilities (ember-can 8)

Base classes:

- `app/abilities/-ability.ts` — `_Ability<T extends Model>` (default export; files
  import it as `Ability`). Provides `model: T | undefined`, the `abilities` and
  `currentUser` services, `isAuthenticated`, `permission`, `isAdmin`, `isSuper`
  (= `isAdmin && permission.isSuper`), and `hasPermission(key: keyof PermissionModel)`.
- `app/abilities/base.ts` — `BaseAbility<T extends Model> extends Ability<T>`, adds
  `isCreator` (`model.belongsTo('createdBy').id() === user.id`). Use it for `BaseModel`
  records where the creator matters (notes, files).

The type argument is required (`extends BaseAbility` alone is TS2314):
`class KnowledgeHubCategoryAbility extends Ability<KnowledgeHubCategoryModel>`, whose
getters are `canCreate`/`canUpdate`/`canDelete` = `this.isAdmin` and `canRead` delegating to
`this.abilities.abilityFor('learning-module')`. See `reference/01-ability-patterns.md` for
more shapes.

Using abilities:

```gts
import can from 'ember-can/helpers/can';
import cannot from 'ember-can/helpers/cannot';

{{#if (can "update client" @model)}} … {{/if}}

{{! app/components/dropdowns/carrier-file.gts }}
<dropdown.item
  @label="{{t 'buttons.edit'}} {{t 'models.file.singular'}}"
  @isDisabled={{or (cannot "update carrier-file" @model) (not @onEdit)}}
/>
```

```ts
import type Abilities from 'ember-can/services/abilities';

// in a class: @service declare abilities: Abilities;
this.abilities.can('update client', client);
```

- `a3/components/access-control` renders its block only when
  `(can (concat "read " @modelName))`, else `AccessDenied`.
- Route guard (~70 routes):

  ```ts
  beforeModel() {
    if (this.abilities.cannot('read statement')) {
      throw new Error('ability-denied');
    }
  }
  ```

  The matching `*-error.gts` / `error.gts` template shows `<AccessDenied />` when
  `@model.message` is `"ability-denied"`, else `<Error @error={{@model}} />`.

Patterns (permission-or-owner, `isOwner` getters, composition with `abilityFor`, flat
`readonly` grants, admin-without-flag, signed-out cases) and the unit-test pattern:
`reference/01-ability-patterns.md`.

## Further reading

- ember-simple-auth: https://github.com/mainmatter/ember-simple-auth
- ember-can: https://github.com/minutebase/ember-can
- Firebase Auth MFA: https://firebase.google.com/docs/auth/web/multi-factor

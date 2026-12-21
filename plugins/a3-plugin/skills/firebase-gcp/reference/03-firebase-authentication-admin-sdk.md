## Firebase Authentication in A3

### The authorization model — no custom claims

A3 sets **no custom claims** (`setCustomUserClaims` / `customClaims` appear nowhere in
`functions/src` or `app/`). Who-can-do-what lives in the Firestore user document:

- `users/{uid}.permission` — a `PermissionModel` (`functions/src/models/permission.ts`) of
  booleans: `isAdmin`, `isSuper`, `isVIP`, and `canCreateX` / `canReadX` / `canUpdateX` /
  `canDeleteX` / special flags such as `canCreateUser`, `canImpersonateUser`.
- `users/{uid}.isEnabled`, `isBanned`, `agency`, … are also read by the rules.

Every enforcement point loads that document:

| Layer | How it reads the permission |
|---|---|
| `firestore.rules` / `storage.rules` | `authUser()` = `get(/databases/$(database)/documents/users/$(request.auth.uid)).data`; `isAdmin()`, `hasPermission('canX')` (= `isAdmin() && permission[canX]`) |
| `onCall` functions | `request.auth?.uid` → read `users/{uid}` with `converter(UserModel)` → check `permission` → `throw new HttpsError('permission-denied', 'Forbidden')` |
| `createHttpApp` endpoints | `utils/create-http-app.ts` verifies the Bearer token, loads `users/{uid}` into `res.locals.authUser`; handlers check `authUser.permission.isAdmin` |
| Frontend | ember-can abilities read the current user's `permission` (see `auth-permissions` skill) |

Don't add custom claims for authorization; extend `PermissionModel` (backend and frontend
models) and the rules instead.

### Admin Auth calls A3 actually makes

All from `firebase-admin/auth` (`getAuth()`), error class `FirebaseAuthError`:

| Call | Where | Purpose |
|---|---|---|
| `verifyIdToken(token)` | `utils/create-http-app.ts` | Authenticate `Authorization: Bearer <idToken>` on Express endpoints |
| `createUser({ uid, email, password })` | `https/users/register.ts` | Admin creates an account whose uid equals the pre-created `users/{id}` doc id |
| `getUser(id)` | `https/users/register.ts`, `https/firebase/users.ts` | Reconcile an existing account; admin viewer of the Auth record (`firebaseUsers` endpoint) |
| `updateUser(id, { email, password })` | `https/users/register.ts` | Re-register an orphaned Auth account |
| `updateUser(id, { email, disabled })` | `firestore/users/update.ts` (`updateAuthAccount`) | Keep Auth `email` and `disabled` (= `users.isBanned`) in sync with Firestore |
| `createCustomToken(uid)` | `https/users/impersonate.ts` | Impersonation token; frontend signs in with `signInWithCustomToken` |

Error handling pattern (from `register.ts` / `update.ts`):

```typescript
import { FirebaseAuthError, getAuth } from 'firebase-admin/auth';

try {
  await getAuth().updateUser(id, { email, disabled });
} catch (error) {
  if (!(error instanceof FirebaseAuthError) || error.code !== 'auth/user-not-found') {
    throw error;
  }
}
```

Codes A3 maps to `HttpsError`: `auth/uid-already-exists`, `auth/email-already-exists`,
`auth/invalid-email`, `auth/invalid-password`, `auth/user-not-found`.

### Account creation is admin-only

- **Blocking function** `functions/src/auth/before-user-created.ts` —
  `blockSelfSignUp = beforeUserCreated(RUNTIME_OPTS, () => { throw new HttpsError('permission-denied', …) })`.
  It fires for every client-SDK / REST sign-up but *not* for Admin SDK `createUser()`, so it
  blocks public sign-up while leaving the admin path open. Its comment says not to soften it
  into a captcha/nonce check — leave it as an unconditional throw.
- **Registration** `https_users_register` (`https/users/register.ts`, `onCall`) requires
  `permission.isAdmin && permission.canCreateUser`, lowercases the email, refuses if
  `users/{id}` already exists, then `createUser({ uid: id, email, password })`. The frontend
  calls it from `app/models/user.ts` (`register()` → `httpsCallable(getFunctions(), 'https_users_register')`).
- `https_users_check_email` checks uniqueness (admin-only when asking about another id).
- `https_users_generate_password` returns a generated password for the admin form.

### Sign-in tracking

`functions/src/auth/before-user-signed-in.ts` — `trackSession = beforeUserSignedIn(...)`
upserts a `sessions` document per (user, user-agent) with `authenticatedAt` and `ip`. It
fires the write without awaiting it (`void …`) so sign-in isn't delayed.

Both blocking functions use `BlockingOptions` `{ timeoutSeconds: 30 }` from
`firebase-functions/v2/identity` and are exported as `auth_before_user_created` /
`auth_before_user_signed_in` in `functions/src/index.ts`.

### Impersonation

`https_users_impersonate` (`https/users/impersonate.ts`): caller must have
`permission.isAdmin && permission.canImpersonateUser`; a non-super admin can't impersonate
another admin. Returns `{ token }` from `createCustomToken(targetUser.id)` — no extra claims.
Frontend: `UserModel.impersonate()` in `app/models/user.ts` returns the token; callers
(`app/templates/admin/users/user.gts`, `app/controllers/admin/users/index.ts`) sign in with
it through `session.signInWithToken(auth, token)` (wraps `signInWithCustomToken` in
`app/services/session.ts`) and then call `search.reset()` so the Algolia key is refetched
for the new user (see `algolia` skill).

### Frontend auth flow

1. `app/templates/login.gts` calls `signInWithEmailAndPassword(auth, email, password)` through
   the ember-simple-auth session (`app/services/session.ts` extends
   `ember-simple-auth/services/session`).
2. If the account has a second factor, the login catches the `MultiFactorError`, gets a
   resolver via `session.getResolver(error)`, and completes **SMS** verification
   (`PhoneAuthProvider` + `PhoneMultiFactorGenerator`). Enrollment lives
   in `app/components/multi-factor-authentication.gts` / settings → security. There is no TOTP.
3. `session.handleAuthentication` loads the current user (`app/services/current-user.ts`),
   which also starts RTDB presence.
4. Firestore / Storage requests carry the Firebase session automatically; Express endpoints
   get `Authorization: Bearer ${await session.getToken()}` from `app/adapters/firebase.ts`
   (a 401 invalidates the session); callables get `request.auth` from `httpsCallable`.
5. Password reset uses the client SDK (`sendPasswordResetEmail`, `verifyPasswordResetCode`
   in `session.ts`; `app/templates/reset.gts`), not Admin-generated links.

### Other Admin Auth APIs (not used in A3 today)

`getUserByEmail`, `getUsers([...])`, `deleteUser(s)`, `listUsers(max, pageToken)`,
`revokeRefreshTokens(uid)` + `verifyIdToken(token, true)` (check revocation),
`generatePasswordResetLink` / `generateEmailVerificationLink`, `createSessionCookie` /
`verifySessionCookie`, `setCustomUserClaims`. If you reach for one, say why in the PR —
especially `setCustomUserClaims`, which would create a second authorization source.

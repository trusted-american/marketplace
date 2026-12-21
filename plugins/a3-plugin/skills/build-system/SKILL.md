---
name: build-system
description: A3 build and lint configuration — Vite 7 + Embroider (classicEmberSupport/ember plugins), ember-cli-build route splitting and WarpDrive setConfig, Babel, tsconfig (@ember/app-tsconfig strict), ESLint strictTypeChecked, template-lint no-bare-strings, Prettier, Stylelint, PWA
version: 0.2.0
---

# A3 Build System Reference

Summaries of the real config files at the A3 repo root. Read the file itself before changing
it — these are pointers, not copies.

## Stack

| Tool | Version | Config |
|------|---------|--------|
| Vite | 7 | `vite.config.mjs` |
| Embroider | `@embroider/vite` 1.7, `@embroider/compat` 4.1 | `vite.config.mjs`, `ember-cli-build.js` |
| Babel | 7 | `babel.config.cjs` |
| TypeScript + Glint | TS 5.9, `@glint/ember-tsc` 1.0.7 | `tsconfig.json` |
| Tailwind | 4 via `@tailwindcss/vite` | `app/styles/app.css` |
| PWA | `vite-plugin-pwa` | `vite.config.mjs` |
| Lint/format | ESLint 9, ember-template-lint 7, Prettier 3, Stylelint 16, `@ember-intl/lint` | root dotfiles |

## `vite.config.mjs`

Plugins, in order: `guardDevPort()`, `killStaleServiceWorker()`,
`watchCompiledTranslations()` (three dev-only A3 plugins defined in the file),
`classicEmberSupport()`, `ember()`, `tailwindcss()`, `VitePWA({...})`,
`babel({ babelHelpers: 'runtime', extensions })` from `@rollup/plugin-babel`. Also
`optimizeDeps: optimizeDeps()` and `server.strictPort: true`.

```js
import { extensions, classicEmberSupport, ember, optimizeDeps } from '@embroider/vite';
```

There is no `embroider()` export. Notes worth knowing before touching it:

- The PWA is disabled in dev and in `--mode test`; `registerType: 'prompt'` is load-bearing —
  `app/services/app-update.ts` activates the waiting worker on the next route transition.
- `watchCompiledTranslations` reloads the page when ember-intl's compiled translations change
  (they live under `node_modules/.embroider/`, which Vite ignores).
- `guardDevPort` turns a busy port 4200 into an instruction (`pnpm restart && pnpm start`).

## `ember-cli-build.js`

```js
const app = new EmberApp(defaults, {
  babel: { plugins: [require.resolve('ember-concurrency/async-arrow-task-transform')] },
});
setConfig(app, __dirname, { compatWith: '5.5', deprecations: {} }); // @warp-drive/core/build-config
app.import('node_modules/bootstrap/dist/css/bootstrap.css');
return compatBuild(app, buildOnce, { splitAtRoutes: ['admin', 'authenticated', 'login'] });
```

- Only `admin`, `authenticated`, and `login` are split into lazy bundles. `tma` and
  `tma-admin` are **not** split — they ship in the main bundle.
- Bootstrap's CSS is imported globally here; Tailwind comes from `app/styles/app.css`.
- The EC transform is what makes `task(async () => …)` arrow syntax work.

## `babel.config.cjs`

`@babel/plugin-transform-typescript` (`allExtensions`, `onlyRemoveTypeImports`,
`allowDeclareFields`), `babel-plugin-ember-template-compilation` (with
`templateCompatSupport()` transforms), `module:decorator-transforms`,
`@babel/plugin-transform-runtime`, then `...babelCompatSupport()`.

## `tsconfig.json`

Extends `@ember/app-tsconfig`, which sets `strict`, **`noUncheckedIndexedAccess`**,
**`verbatimModuleSyntax`**, `moduleResolution: "bundler"`, `experimentalDecorators`,
`allowImportingTsExtensions`, `noEmit`. A3 adds:

- `include: ["app", "tests", "types"]`, `exclude: ["functions/**/*"]` (functions has its own)
- `paths`: `a3/tests/*` → `tests/*`, `a3/*` → `app/*`, `*` → `types/*` (shims for untyped
  addons live in `types/<package>/`)
- `types`: `ember-source/types`, `@embroider/core/virtual`, `vite/client`,
  `vite-plugin-pwa/client`, `@glint/ember-tsc/types`, the `@ember-data/*` preview types
- `glint.additionalSpecialForms.globals`: `eq`, `notEq`, `and`, `or`

Consequences when writing code: index access returns `T | undefined` (narrow it or use
`!` deliberately), and type-only imports must say `import type` / `type X`.

## ESLint — `eslint.config.mjs`

`.ts`/`.gts` files use `ts.configs.strictTypeChecked` + `stylisticTypeChecked` with
`projectService`, plus `eslint-plugin-ember` (gjs/gts). Notable settings:

- `linterOptions.reportUnusedDisableDirectives: 'error'` — a stale `eslint-disable` fails lint
- `@typescript-eslint/consistent-type-imports: 'warn'`
- warnings: `arrow-body-style`, `curly`, `eqeqeq`, `object-shorthand`, `require-await`
- turned off: `no-non-null-assertion`, `prefer-nullish-coalescing`, `dot-notation`,
  `no-deprecated`, `ember/no-runloop`, and a few others — read the file
- `eslint-plugin-qunit` for `tests/**/*-test.*`

## ember-template-lint — `.template-lintrc.mjs`

```js
extends: 'recommended',
rules: {
  'no-bare-strings': true,                    // user-visible text must go through {{t}}
  'no-forbidden-elements': [true, ['style']],
  'no-invalid-interactive': false,
  'require-presentational-children': false,
},
```

## Prettier — `.prettierrc.mjs`

`prettier-plugin-ember-template-tag`, `singleQuote: true`; `trailingComma: 'all'` for
JS/TS/GTS; `templateSingleQuote: false` in `.gts` (double quotes inside `<template>`). No
`printWidth` override (default 80).

## Stylelint — `.stylelintrc.cjs`

`stylelint-config-standard` + `stylelint-config-tailwindcss`.

## ember-intl — `ember-intl.config.mjs`

`wrapTranslationsWithNamespace: true` (so `translations/routes/en-us.yml` keys start with
`routes.`); `lintRules['no-unused-keys'].ignores` lists keys only reached dynamically.

## Scripts (`package.json`)

| Script | Runs |
|--------|------|
| `lint` | every `lint:*` in parallel: `lint:css`, `lint:format`, `lint:hbs`, `lint:intl`, `lint:js`, `lint:types` (`ember-tsc --noEmit`) |
| `lint:fix` | the `:fix` variants, then `pnpm format` |
| `build` | `vite build` |
| `start` | emulators + `vite` + functions `build:watch` |
| `test:app` / `test:functions` | emulator-backed test runs |

Agents never run build, test, type-check, or emulator commands — CI does. When the plugin's
lint setting is on, the configured `lint_command` (default `pnpm lint`, which includes
`lint:types`) is the only local check.

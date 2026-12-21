---
name: ember-helpers
description: Reference for the Ember module imports A3 uses everywhere — @ember/helper (fn, hash, array, get, concat), @ember/modifier (on), @ember/object (action, get, set), @ember/service, @ember/routing (LinkTo, RouterService), @ember/string casing utils, @ember/template trustHTML, and @ember/owner
version: 0.2.0
---

# Ember Helper & Module Imports — A3 Reference

These are the most-imported Ember modules in A3: `@ember/service` and `@ember/helper`
(~500+ files each), `@ember/modifier` and `@ember/object` (~200+ each), `@ember/owner`,
`@ember/template`, `@ember/routing`.

## How to use this skill

This file is an **index**. The detail lives in `reference/` so you load only what the
task needs. Find your topic below, read that one file, and stop. Never read the whole
`reference/` directory, and never read a reference file "for background".

| File | Covers |
|------|--------|
| `reference/01-ember-helper.md` | `fn`, `hash`, `array`, `get`, `concat`, `(fn (mut …))`, DOM ids |
| `reference/02-ember-modifier.md` | `on` |
| `reference/03-ember-object.md` | `action` (with decorators), `get`, `set`, `notifyPropertyChange` |
| `reference/04-ember-service.md` | `service` injection, A3's services |
| `reference/05-ember-routing.md` | `LinkTo`, `RouterService` |
| `reference/06-ember-string-and-template.md` | `@ember/string` casing; `trustHTML` from `@ember/template` |
| `reference/07-ember-owner.md` | `getOwner`, `setOwner`, `Owner` type |

## Quick Import Reference

```ts
import { array, concat, fn, get, hash } from '@ember/helper';
import { on } from '@ember/modifier';
import { action, get, set, notifyPropertyChange } from '@ember/object';
import { service } from '@ember/service';
import { LinkTo } from '@ember/routing';
import type RouterService from '@ember/routing/router-service';
import { camelize, capitalize, dasherize, underscore } from '@ember/string';
import { trustHTML, type TrustedHTML } from '@ember/template';
import { getOwner } from '@ember/owner';
import type Owner from '@ember/owner';
```

## A3 Rules of Thumb

- Handlers are arrow-function fields; `@action` goes only on methods that also carry
  `@notify` / `@confirm` / `@loading` / `@checkValidity`.
- `{{on "click" this.save}}` — pass references; `fn` only to pre-bind arguments.
- DS inputs take a setter: `@onChange={{fn (mut @model.name)}}`.
- `htmlSafe` from `@ember/string` does not exist (v4); A3 uses `trustHTML` from
  `@ember/template`, only on markup the app built or already escaped.
- Everything is imported — strict-mode `.gts` has no global helper lookup.

## TypeScript Notes

1. `get` in templates returns `unknown`-ish types — narrow in a getter if the result feeds
   a typed arg.
2. `hash` objects passed to typed args must match the arg's shape.
3. Services: `@service declare store: Store;` with `import type Store from 'a3/services/store';`.
4. `RouterService` and `Owner` are type-only imports (`verbatimModuleSyntax`).

## Legacy → Modern

| Legacy | A3 |
|--------|----|
| `{{action "name"}}` / `(action this.x)` | `{{on "click" this.x}}` / `(fn this.x arg)` |
| `inject as service` | `service` |
| `this.transitionToRoute()` | `this.router.transitionTo()` |
| `htmlSafe` from `@ember/string` | `trustHTML` from `@ember/template` |
| loose-mode `{{t "key"}}` with no import | `import { t } from 'ember-intl'` in the `.gts` |

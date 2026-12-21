---
description: Standalone TAIA design system specialist — use design system components, check compliance, and get advice on @trusted-american/ember usage in A3
argument-hint: <component-need-or-question>
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent
---

# /design-system Command

Standalone entry point for the design-system-writer specialist. Use this when working with TAIA design system components, checking compliance, or needing advice on which components to use.

## Authentication Gate

```bash
gh api repos/trusted-american/a3 --jq '.full_name' 2>/dev/null
```
STOP if this fails — user needs GitHub access to trusted-american/a3.

## Behavior

1. **Understand the request**: Which design system components are needed, or is this a compliance check?
2. **Check the real signatures**: the installed declarations in the A3 repo,
   `node_modules/@trusted-american/ember/declarations/addon/components/**/*.d.ts` (what Glint checks in
   CI), summarised in `skills/taia-design-system/reference/component-signatures.md`. DS source, if
   needed: `~/Desktop/TAIA/design-system/packages/ember/addon/components/`.
3. **Ask clarifying questions** if needed:
   - What UI element are you building?
   - Is this a form, data display, navigation, or layout task?
   - Are there existing A3 pages that look similar?
4. **Spawn design-system-writer agent** with full context
5. **Recommend components**: Map the UI need to a DS component — or the A3 wrapper around it
6. **Check for compliance**: If reviewing existing code, flag raw markup, wrong/missing args, string icons, bare strings, unprefixed Tailwind
7. **Deliver**: Present component usage with correct imports and args

## Quick Reference

All names are named imports from `@trusted-american/ember` unless the path says otherwise. Every label
arg is translated with `t`.

### Form Needs
| Need | Component |
|------|-----------|
| Whole form | `Form` (`a3/components/form`) + `EditorToolbar` (`a3/components/editor-toolbar`) |
| Text input | `<FormInput @label @id @requiredLabel @value @onChange>` |
| Select (primitive values) | `<FormSelect @options @selected @onChange>` |
| Pick a record | `<FormPowerSelect @selected @chooseLabel @searchLabel @onChange>` |
| Search any record (Algolia) | `FormPowerSelectAsync` (`a3/components/form/power-select-async`) |
| Multi-select | `<FormPowerSelectMultiple @selected @chooseLabel @onChange>` |
| Textarea | `<FormTextarea>` |
| Checkbox / switch | `<FormCheck @value @onChange>` (`@isSwitch`) |
| Radio group | `<FormRadio @options @selected>` · `<FormRadioButton>` · `<FormRadioCard>` |
| Date / time | `<FormDateInput>` / `<FormTimeInput>` (values are `Date \| null`) |
| Phone / number | `<FormPhoneInput>` / `<FormNumberInput>` |
| File upload | `<FormFileInput @onChange>` or `<FormFileDropzone @onCreate @titleLabel @subtitleLabel @activeTitleLabel>` |
| Rich text / Markdown | `<FormHtmlInput>` (TipTap) / `<FormMarkdownInput>` — many required labels |

### Display Needs
| Need | Component |
|------|-----------|
| Status label | `<Badge @label @color>` (no block) — or an existing `badges/*` component |
| Alert message | `<Alert @color @icon>` with `<:title>` |
| Action button | `<Button @label @color>` (`@icon @isIconOnly @isLoading`) |
| Data card | `<Card as |card|>` + `card.header` / `card.body` / `card.footer` |
| Stat/metric | `<StatCard @label @value @icon>` |
| Empty state | `Empty` (`a3/components/empty`) — wraps `<Placeholder @icon @title @subtitle>` |
| Error state | `Error` (`a3/components/error`) |
| Loading | `<Spinner @loadingLabel={{t "loading"}} />` or `<Skeleton />`, inside `<Await>`'s `<:pending>` |
| Notification | `flashMessages.success/danger(…)` (rendered as `Toast`s by `app/components/toasts.gts`) or `<Banner>` |
| Icon | `<Icon @icon={{faX}} />` with `IconDefinition` from `@fortawesome/free-solid-svg-icons` |

### Layout Needs
| Need | Component |
|------|-----------|
| Route page body | `<MainBody>` + `<Heading @title>` |
| App frame / sidebar | `<Frame>`, `<Aside @title @logo @route @isCollapsed @collapseLabel @onChange>` (already built — see `app/components/*-nav.gts`) |
| Detail view | `<PropertyList @noLabel @copyLabel @copiedLabel as |list|>` + `list.item` — or an existing `viewers/*` component |
| List of records | `<Table @data …labels>` — or an existing `lists/*` component; toolbar via `ListToolbar` |
| Tabs | `<Nav as |nav|>` + `nav.item` |
| Breadcrumbs | `{{breadcrumb …}}` in the route template; `<BreadcrumbTrail />` renders them |
| Accordion | `<Accordion as |accordion|>` → `accordion.item` → `item.button` / `item.body` |
| Modal dialog | `{{#if this.isOpen}}<Modal @title @closeButtonLabel @onClose>{{/if}}` |
| Dropdown menu | trigger with `{{dropdown}}` (e.g. `ActionsButton`) followed by `<Dropdown as |dropdown|>` |
| Flyout panel | `{{#if …}}<Flyout @title @closeButtonLabel @onClose>{{/if}}` |

## Context Discipline

- Never read a whole file to learn a convention. `grep -n` for the symbol, then `sed -n 'A,Bp'`
  for the ~40 lines around it.
- Open at most **2** reference files. If two examples agree, stop looking.
- Load a skill only when the task needs it. Never preload.
- Spawn helper agents only when the task genuinely crosses into their layer.

## Verification Policy

- Lint is opt-in. Resolve in order: `--lint`/`--no-lint` → `lint:` in
  `.claude/a3-plugin.local.md` at the A3 repo root → default **off**.
  When enabled, run the configured `lint_command` (default `pnpm lint`) once and report
  failures; otherwise skip it.
- NEVER run tests, builds, type-checks, or emulators locally — no `ember test`, `ember-tsc` (beyond the opt-in lint),
  `pnpm build`, `firebase emulators:*`, `tsc`.
- Tests are written, not run. To verify them, push a branch, open a **ready-for-review** PR (A3's CI
  skips draft PRs entirely), and read CI (`gh pr checks`, `gh run view`). Never verify locally.

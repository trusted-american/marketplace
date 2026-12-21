# A3 Plugin

Fullstack development agent for the A3 insurance platform. Orchestrates feature implementation
across Ember.js, Firebase/Firestore, and GCP Cloud Functions with deep codebase knowledge,
mandatory `/code-review` + `/review` gates whose findings are applied automatically, and a PR
that is driven until every CI check passes.

## Requirements

- Authenticated GitHub access to `trusted-american/a3` (private repo)
- Run `gh auth login` if not already authenticated
- A3 workspace available locally
- A Context7 API key — Claude Code prompts for it when the plugin is enabled. Free keys at
  https://context7.com. Skippable: without it Ember MCP and the plugin's skills still work.

## Configuration

Optional per-project settings, read from `.claude/a3-plugin.local.md` in the **A3 repo**
(not this one):

```markdown
---
lint: true
lint_command: pnpm lint
---
```

| Setting | Default | Effect |
|---------|---------|--------|
| `lint` | `false` | Whether `/review` runs the linter at all |
| `lint_command` | `pnpm lint` | Command used when lint is enabled |

Precedence, first match wins: `--lint`/`--no-lint` on the command → this file → default off.

In A3, `pnpm lint` runs every `lint:*` script — including `lint:types` (`ember-tsc --noEmit`)
and `lint:intl` — so it is the one sanctioned local type-check, and only when lint is on. For
a lighter local pass set `lint_command: pnpm lint:js && pnpm lint:hbs`; CI's Lint job runs
the full set either way.

Add `.claude/*.local.md` to the A3 repo's `.gitignore` — these settings are per-developer.

## Commands

| Command | Description |
|---------|------------|
| `/orchestrate <task> [--review-level <level>]` | Full-ticket implementation — scopes fast, delegates to the specialists the task needs, runs `/code-review` + `/review` and applies every finding, then opens a PR and fixes CI until every check passes |
| `/component <description>` | Standalone Glimmer GTS component specialist |
| `/route <description>` | Standalone route + GTS template specialist |
| `/model <description>` | Standalone Ember Data model + adapter + serializer specialist |
| `/function <description>` | Standalone Cloud Function specialist |
| `/test <description>` | Standalone QUnit test specialist |
| `/ability <description>` | Standalone permissions + Firestore rules specialist |
| `/integration <description>` | Cross-concern integration analysis and wiring |
| `/design-system <description>` | TAIA design system component specialist |
| `/example <what-to-find>` | Find real examples and conventions in the A3 codebase |
| `/review [files] [--fix] [--lint]` | Review the diff with the specialists whose domains it actually touches; `--fix` applies every finding without asking |

## Agents

| Agent | Color | Role |
|-------|-------|------|
| `orchestrator` | Blue | Master coordinator — requirements, delegation, review gates, PR, and CI |
| `component-writer` | Green | Glimmer GTS components, modifiers, helpers |
| `route-writer` | Cyan | Routes, GTS templates, controllers (when needed) |
| `model-writer` | Yellow | Ember Data models, adapters, serializers, transforms |
| `function-writer` | Magenta | Cloud Functions (triggers, HTTPS, PubSub) |
| `test-writer` | Red | QUnit acceptance, integration, and unit tests |
| `ability-writer` | Yellow | ember-can abilities + Firestore security rules |
| `integration-specialist` | Blue | Cross-concern wiring and data flow verification |
| `design-system-writer` | Green | TAIA design system compliance, component selection |
| `example-finder` | Cyan | Finds real A3 examples, verifies convention compliance with evidence |
| `code-reviewer` | Red | Final quality gate — conventions, security, performance |

## Pipeline

```
1. SCOPE           At most 3 questions, batched — skipped entirely for single-layer tasks
2. INVESTIGATE     Targeted grep + ranged reads, budget of 3 files
3. DELEGATE        Only the specialists whose layer the task touches:
                     Models → Functions + Abilities → Routes + Components + Design System → Integration → Tests
4. REVIEW          /code-review at a level matched to the change's size and risk, then /review
5. APPLY           Every finding from both, without asking — false positives listed in the PR
6. PR              Always: new branch, ready-for-review PR (A3's CI skips draft PRs)
7. CI              Read failed logs, fix, push — until every check is green
8. DELIVER         PR link, file manifest, manual steps, review + CI summary
```

### Review gates

Every `/orchestrate` run invokes the built-in `/code-review` skill with `--fix`, then this
plugin's `/review --fix`. The orchestrator picks the `/code-review` level from the change:

| Level | When |
|-------|------|
| `low` | One layer, ≤ 3 files, ≤ 150 changed lines, no sensitive path |
| `medium` | ≤ 2 layers, ≤ 10 files, ≤ 500 changed lines, no sensitive path |
| `high` | 3+ layers, or > 10 files / > 500 lines, or any sensitive path |
| `xhigh` | A sensitive path and (3+ layers or > 25 files / > 1,000 lines) |
| `max` | Only with `--review-level max` |

Sensitive paths are security rules, abilities, permissions, auth, Stripe, webhooks, and CI
workflows. `ultra` is never chosen — the user launches and pays for it.

Findings are applied without asking. The two exceptions — the reviews contradicting each
other, or a finding that prescribes a pattern A3 doesn't use — are listed in the PR body with
evidence, never dropped silently.

## Performance & Context Budget

The plugin is tuned to stay fast and cheap:

- **Skills are indexes, not dumps.** Oversized `SKILL.md` files were split into a small index
  plus `reference/` sections, so invoking a skill loads ~5KB instead of up to 69KB. Read the
  one reference file you need — never the directory.
- **Fan-out is bounded.** `/orchestrate` spawns only the layers the task touches; `/review`
  routes reviewers by changed path and caps the panel at 4; `/code-review` runs at a level
  matched to the change, so small changes get a light review.
- **Reviews read `git diff`, not whole files.** Agents use `grep -n` plus ranged `sed -n`
  reads and open at most 2 reference files per task.
- **One access check per run.** The GitHub gate lives in the command, not in every agent.

## Verification Policy

CI verifies; the plugin does not.

- Lint is **opt-in and off by default**. When enabled it is actually read, and failures
  are reported as a `LINT` tier below `CHANGES` — never as a blocker. See Configuration.
- Tests, builds, type-checks, and emulators are **never** run locally — no `ember test`,
  `ember-tsc` (beyond the opt-in lint), `pnpm build`, `firebase emulators:*`.
- Tests are written, not run locally. `/orchestrate` always opens a ready-for-review PR —
  every A3 CI job is skipped on drafts — then reads failed logs (`gh run view --log-failed`),
  fixes, and pushes until every check is green. It never merges, never force-pushes, and
  never weakens a check (skipped tests, `eslint-disable`, `@ts-expect-error`, workflow edits)
  to get there. It stops early only for a blocker no code change can clear, such as missing
  secrets or an outage.
- The PR and its checks are on GitHub: A3's GitHub Actions `ci.yml` runs Lint, Test (unit +
  integration), four acceptance partitions, and Test (Functions) on every PR. CD
  (`deploy.yml`) runs only when a GitHub release is published and deploys straight to
  production, so it is never part of the loop — the plugin never publishes a release.

## Documentation Sources (MCP)

The plugin bundles two read-only documentation servers, used **only by `code-reviewer`**
during review. Writer agents do not get them — a stale doc answer costs a review comment,
not generated code.

| Server | Transport | Auth |
|--------|-----------|------|
| `context7` | Hosted HTTP (`mcp.context7.com`) | API key — prompted on enable |
| `ember` | stdio (`npx -y ember-mcp`) | None |

**If you already run your own `ember` MCP server**, Claude Code collapses it and the
plugin's identical one into a single connection, so `a3-plugin:ember` will not appear in
`/mcp` — your own entry is serving both. `code-reviewer` whitelists the bare
`mcp__ember__*` names alongside the plugin-scoped ones so it works either way. Context7 is
unaffected: the plugin's HTTP server differs from a personal stdio one, so both coexist.

**Context7 is not anonymous.** Its hosted MCP endpoint rejects unauthenticated requests
with `-32001 Authentication required`, and because `.mcp.json` sets an `Authorization`
header, OAuth fallback is disabled — no key means an empty header and HTTP 401, not
anonymous access.

Both servers are nonetheless **optional to the review**: if either is unreachable the review
completes using the plugin's own skills and says so on its status line. Nothing prompts,
blocks, or retries. A developer without a Context7 key gets Ember MCP plus skills, and will
see `context7` listed as failed in `/mcp` — expected, not a misconfiguration.

**A3 is not on latest.** Ember MCP answers for the current Ember release (7.x) while A3
runs 6.9, so `code-reviewer` is required to pin every lookup to the version in A3's
`package.json`, and the codebase outranks upstream "best practice" on any style question.
This guard is the point of the integration — without it, live docs make review worse.

### Supplying the Context7 key

There is nothing to configure by hand and no environment variable to set. The key is
declared as a plugin `userConfig` option, so **Claude Code prompts for it in a masked
dialog when the plugin is enabled**, once per developer:

```json
"userConfig": {
  "context7_api_key": { "type": "string", "sensitive": true, ... }
}
```

`sensitive: true` keeps the value out of `settings.json` and out of the repo — it goes to
the OS keychain on macOS, or `~/.claude/.credentials.json` elsewhere — and `.mcp.json`
references it as `${user_config.context7_api_key}`. **Never paste an API key into a Claude
Code conversation**; anything typed in a chat turn is written to the session transcript,
which the config dialog is not.

Paste the **raw key**, with no `Bearer ` prefix. To change or remove it later, reconfigure
the plugin from `/plugin`.

## Skills (Deep Knowledge)

| Skill | Depth |
|-------|-------|
| `a3-architecture` | Full A3 repo map, data flow, conventions |
| `ember-core` | Ember.js Octane — routing, services, reactivity, lifecycle |
| `glimmer-gts` | Glimmer components, GTS format, signatures, patterns |
| `ember-data-warp-drive` | WarpDrive `store.request` builders, models, adapters, serializers, pagination |
| `ember-cloud-firestore` | ember-cloud-firestore-adapter — query constraints, relationships, real-time |
| `firebase-gcp` | Firestore, Auth, Storage, Realtime DB, Admin SDK |
| `cloud-functions` | Cloud Functions v2 — all trigger types, integrations |
| `firestore-rules` | Security rules syntax, A3 helper functions, patterns |
| `auth-permissions` | Firebase Auth + ember-simple-auth + ember-can flow |
| `ember-concurrency` | Async tasks, debouncing, cancellation |
| `ember-intl` | Internationalization, ICU format, translation conventions |
| `xstate-statecharts` | XState 5 state machines for complex workflows |
| `tailwind-bootstrap` | Tailwind CSS 4 (`tw:` prefix) + Bootstrap 5 styling patterns |
| `qunit-testing` | QUnit, ember-qunit, qunit-dom, test helpers |
| `ember-addons` | All Ember addons used in A3 |
| `third-party-integrations` | Stripe, Mailgun, PandaDoc, Algolia, Zoho, OpenAI, Intercom, Maps, Vimeo |
| `echarts-charts` | ECharts 6 wrapper, themes, chart components, chart test helpers |
| `ui-addons` | PDF, CSV, Excel, signatures, document preview |
| `taia-design-system` | `@trusted-american/ember` components, real signatures, tokens, helpers, modifiers |
| `build-system` | Embroider, Vite, TypeScript, PWA |

## Templates

| Template | Purpose |
|----------|---------|
| `glimmer-component` | GTS component scaffold |
| `route-template` | Route + GTS template scaffold |
| `model` | Model + file/note variants scaffold |
| `cloud-function` | Firestore trigger / HTTPS endpoint scaffold |
| `qunit-test` | Acceptance / integration / unit test scaffold |
| `ability` | Ability + Firestore rules scaffold |
| `controller` | Controller scaffold (only when truly needed) |

## Access Control

This plugin requires authenticated GitHub access to the private `trusted-american/a3` repository. Commands verify access once at entry (spawned agents do not repeat the check):

```bash
gh api repos/trusted-american/a3 --jq '.full_name'
```

If you don't have access, contact your team lead for repository permissions.

## Install

Add to your Claude Code plugin configuration:

```json
{
  "plugins": ["./plugins/a3-plugin"]
}
```

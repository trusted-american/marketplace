---
name: vimeo-player
description: Vimeo in A3 — the template-only <VimeoPlayer @src @title @onPlay @onPlaying @onEnd> component (app/components/vimeo-player.gts) wrapping @vimeo/player 2.30 on a 16x9 Ratio iframe, plus app/utils/vimeo.ts (parseVimeoURL / toVimeoEmbedURL) used by the learning-module model
version: 0.2.0
---

# Vimeo Player — A3 Reference

Installed: `@vimeo/player` 2.30.x, which ships its own types (`types/player.d.ts`,
exporting `VimeoEvent` etc.). `@types/vimeo__player` is also in `package.json`, but A3 code
imports types from `@vimeo/player` itself.

## The component (`app/components/vimeo-player.gts`)

There is exactly one Vimeo component. It is template-only (`TOC`): a local function modifier
builds a `Player` on the iframe, so you never create one yourself.

```gts
export interface VimeoPlayerSignature {
  Args: {
    src: string;
    title: string;
    onPlay?: () => void;
    onPlaying?: (progress: VimeoEvent) => void;
    onEnd?: () => void;
  };
  Element: HTMLDivElement;
}

const VimeoPlayer: TOC<VimeoPlayerSignature> = <template>
  <Ratio @ratio="16x9" ...attributes>
    <iframe
      src={{@src}}
      allow="autoplay; fullscreen; picture-in-picture"
      title={{@title}}
      data-test-player
      {{setup @onPlay @onPlaying @onEnd}}
    ></iframe>
  </Ratio>
</template>;
```

The `setup` modifier calls `new Player(element)` on the iframe and wires:

| Arg | Vimeo event | Notes |
|-----|-------------|-------|
| `@onPlay` | `play` | called with no args |
| `@onPlaying` | `progress` | receives `VimeoEvent` (`{ duration, percent, seconds }`). Vimeo's `progress` reports **buffering** progress. For watched time, the event is `timeupdate`, which the component doesn't wire |
| `@onEnd` | `ended` | called with no args. Doesn't fire when the video loops |

`...attributes` lands on the `Ratio` wrapper (from `@trusted-american/ember`), so pass layout
classes like `class="tw:mb-4"` directly. The modifier registers no teardown and doesn't call
`player.destroy()`. The iframe is removed with the component.

## Real usage

| Where | Args |
|-------|------|
| `app/components/viewers/learning-module.gts` | `@src={{@model.embedURL}} @title={{@model.title}} @onEnd={{@model.complete}}`. Finishing the video marks the module complete |
| `app/components/tma/training/lesson.gts` | `@src={{@trainingModule.media.src}} @title={{@trainingModule.media.title}}` |
| `app/templates/authenticated/tools/costs.gts` | a fixed `player.vimeo.com/video/<id>` URL and a translated `@title` |

Only `@onEnd` is used anywhere today. Completion is local: `LearningModuleModel.complete()`
appends the id to `completeLearningModules`, a `@localStorage` array on the model. A3 has no
watch-percentage tracking, no server-side progress, and no "90% watched" rule. Don't assume
one exists.

## URL handling (`app/utils/vimeo.ts`)

`@src` must be a player URL: `https://player.vimeo.com/video/{id}`, plus `?h={hash}` for an
unlisted video. The player refuses to play an unlisted video without its privacy hash.

- `parseVimeoURL(input)` → `{ id, hash? } | null`. Accepts player URLs (any extra query params),
  `vimeo.com/{id}` and `vimeo.com/{id}/{hash}` share links, `www.`/`http:`/scheme-less input.
  Returns `null` for other hosts, channel/showcase pages, and local `/assets/...` paths.
- `toVimeoEmbedURL(input)` → the canonical player URL, or `null`.

`app/models/learning-module.ts` validates `embedURL` with `parseVimeoURL` (custom
ember-model-validator rule, message "Enter a Vimeo link, e.g. https://vimeo.com/123456789"), and
its `save()` normalizes `embedURL` through `toVimeoEmbedURL` before writing. For any new model
that stores a Vimeo link, reuse both rather than storing raw pasted URLs.

## Tests

- `tests/integration/components/vimeo-player-test.gts` renders `<VimeoPlayer @src @title />`
  and asserts on `[data-test-player]`'s `src`/`title`.
- `tests/unit/utils/vimeo-test.ts` covers `parseVimeoURL` / `toVimeoEmbedURL`.

## Extending

Add new events as optional args to the existing component and wire them in its `setup`
modifier (e.g. `player.on('timeupdate', …)` for real watch time). Don't create a second
player component or call the Vimeo API directly from routes.

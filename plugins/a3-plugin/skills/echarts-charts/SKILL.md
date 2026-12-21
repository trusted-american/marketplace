---
name: echarts-charts
description: ECharts 6 reference for A3 — the ChartsEchart wrapper, tree-shaken chart registration, a3-light/a3-dark themes, chart components under app/components/charts, click handling, the .echart CSS height rule, and the tests/helpers/echart test helpers
version: 0.1.0
---

# ECharts 6 in A3

A3 draws every chart with Apache ECharts 6 (`echarts` ^6.1). It replaced Highcharts and
`ember-highcharts` in #2424, so neither is installed. There is no Ember addon; all charts go
through one wrapper component.

## Files

| File | Role |
|---|---|
| `app/components/charts/echart.gts` | `ChartsEchart` wrapper: `echarts.use([...])` registration, `ChartOption` type, SVG renderer, theme registration, resize, dispose |
| `app/components/charts/*.gts` | One component per chart (`enrollment-status`, `enrollment-state`, `enrollment-heatmap`, `carrier-parent`, `line`, …). Each builds an option and renders `<ChartsEchart>` |
| `app/utils/chart-data.ts` | `ChartDatum<TCustom>` (`name`, `value`, `custom?`, `itemStyle?`) and `ChartClickData<TCustom>` |
| `app/utils/chart-theme.ts` | `buildChartTheme(theme)`, `buildPalette(theme)`, `tailwindColor(name, shade?)`: resolve CSS tokens into colors |
| `app/services/chart-theme.ts` | `ChartThemeService`: `@localStorage theme: Theme = 'light'`, the same `theme` key the app's theme switcher writes |
| `app/styles/app.css` | `.echart { width: 100%; height: 400px; }` plus per-chart height overrides |
| `public/assets/us-states.geojson` | Vendored US states map. Feature `name` is the two-letter USPS code, `label` is the full name |
| `tests/helpers/echart.ts` | `waitForChart`, `chartItems`, `clickChartItem`, `chartSeriesData`, `chartTexts` |

Model new charts on `app/components/charts/enrollment-status.gts`, which was the reference migration.

## The wrapper

```ts
// app/components/charts/echart.gts (signature)
export interface ChartsEchartSignature {
  Args: {
    option: ChartOption;                         // complete option; caller rebuilds it on data change
    onClick?: (event: ECElementEvent) => void;   // series item click
    label?: string;                              // aria-label (the SVG is otherwise opaque)
  };
  Element: HTMLDivElement;
}
```

It renders `<div class="echart" role="img" aria-label={{@label}} ...attributes>`. Its `setup`
modifier runs once on insert: it calls `echarts.init(element, undefined, { renderer: 'svg' })`,
binds `@onClick`, attaches a `ResizeObserver`, and disposes the chart on teardown. The `update`
modifier re-runs when `@option` or the theme changes. It calls `setTheme()` in place and
`setOption(option, { notMerge: true })`, so a series missing from the new option is removed.
Animation is switched off automatically when `config.environment === 'test'`.

Do not call `echarts.init` yourself, and do not import from the full `'echarts'` bundle. Import
from `echarts/core`, `echarts/charts`, and `echarts/components` only.

## Adding a chart

1. Create `app/components/charts/<name>.gts` that builds a `ChartOption` in a getter and renders
   `ChartsEchart`. Trimmed from `enrollment-status.gts`:

```gts
import { service } from '@ember/service';
import Component from '@glimmer/component';
import ChartsEchart, { type ChartOption } from 'a3/components/charts/echart';
import type EnrollmentModel from 'a3/models/enrollment';
import type { ChartClickData, ChartDatum } from 'a3/utils/chart-data';
import { type IntlService as Intl } from 'ember-intl';
import { tailwindColor } from 'a3/utils/chart-theme';
import type { ECElementEvent } from 'echarts/core';

type Status = EnrollmentModel['status'];

export interface ChartsEnrollmentStatusSignature {
  Args: {
    data: ChartDatum<{ status: Status }>[];
    onClick: (status: Status) => void;
  };
  Element: HTMLDivElement;
}

export default class ChartsEnrollmentStatus extends Component<ChartsEnrollmentStatusSignature> {
  @service declare intl: Intl;

  get option(): ChartOption {
    return {
      color: [tailwindColor('orange')], // per-chart palette override
      legend: { show: false },
      grid: { left: 8, right: 8, top: 16, bottom: 8, containLabel: true },
      tooltip: { trigger: 'item' },
      // ECharts does not derive categories from a datum's `name`; without this the axis has no labels.
      xAxis: { type: 'category', data: this.args.data.map(({ name }) => name) },
      yAxis: { type: 'value' },
      series: [
        {
          type: 'bar',
          name: this.intl.t('models.enrollment.plural'),
          data: this.args.data,
          cursor: 'pointer',
        },
      ],
    };
  }

  handleClick = (event: ECElementEvent) => {
    const { custom } = (event.data ?? {}) as ChartClickData<{ status: Status }>;
    if (custom?.status) {
      this.args.onClick(custom.status);
    }
  };

  <template>
    <ChartsEchart
      @option={{this.option}}
      @onClick={{this.handleClick}}
      class="charts-enrollment-status"
      data-test-charts-enrollment-status
      ...attributes
    />
  </template>
}
```

2. Give the chart a `data-test-charts-<name>` attribute and a `charts-<name>` class. Tests and
   CSS height overrides both target them.
3. The route template or its loader builds the `ChartDatum[]` and passes an `@onClick` that
   transitions. For example, `app/templates/admin/index.gts` builds counts per status and
   transitions to `admin.enrollments.index` with a `status` query param.
4. Translate every visible string (series `name`, `@label`) through `intl.t` or `t`.

For a one-off chart in a route template you can render `ChartsEchart` directly with a plain
option-builder function instead of `hash`/`array` helpers. See
`app/templates/admin/users/user/reports.gts` (`buildOption(count, seriesLabel, axisLabel)`).

`ChartsLine` (`line.gts`) is the generic time-series chart. It takes
`@content: LineSeriesOption[]` with `[timestamp, value]` pairs and is used across the admin
dashboard, e.g. `@content={{array (hash type="line" data=@model.counts name=(t "models.client.plural"))}}`.

## Adding a new series or component type

The wrapper registers only `BarChart, FunnelChart, HeatmapChart, LineChart, MapChart, PieChart,
TreeChart` and `GridComponent, LegendComponent, TitleComponent, TooltipComponent,
VisualMapComponent`, plus `SVGRenderer`. To draw anything else, edit `echart.gts` in **two**
places:

For example, to add a scatter series and data zoom, add these to the existing lists:

```diff
 import {
   BarChart,
   type BarSeriesOption,
   …
+  ScatterChart,
+  type ScatterSeriesOption,
 } from 'echarts/charts';
 import {
   GridComponent,
   …
+  DataZoomComponent,
+  type DataZoomComponentOption,
 } from 'echarts/components';

 echarts.use([
   BarChart,
   …
+  ScatterChart,
+  DataZoomComponent,
   SVGRenderer,
 ]);

 export type ChartOption = ComposeOption<
   | BarSeriesOption
   …
+  | ScatterSeriesOption
+  | DataZoomComponentOption
 >;
```

If you skip the `use()` entry, that series does not draw. ECharts only logs a
"… is used but not imported" console error in development builds. If you skip the
`ChartOption` member, passing that option is a type error.

## Theming

- `echart.gts` registers two themes once, `a3-light` and `a3-dark`, each built by
  `buildChartTheme()`. The wrapper picks one from `ChartThemeService.theme` and swaps it with
  `chart.setTheme()`. Because the service is `@localStorage theme`, a theme change in settings
  re-themes every mounted chart.
- `buildPalette()` reads computed CSS custom properties: the `--tw-color-*-500` series palette
  and the Bootstrap `--bs-body-color`, `--bs-secondary-color`, `--bs-border-color`,
  `--bs-emphasis-color`, and `--bs-body-bg` tokens. Hex fallbacks are used only when the
  stylesheet has not applied.
- To override a color, call `tailwindColor('orange')` or `tailwindColor('green', 600)`, which
  read the Tailwind 4 oklch tokens at runtime. Never hardcode hex values copied from Tailwind 3.
  Per-point colors go on `ChartDatum.itemStyle.color`.

## Click handling

`@onClick` receives the raw `ECElementEvent`.

- **Categorical series (bar/pie/funnel):** ECharts passes unknown datum properties through, so
  put the domain value in `ChartDatum.custom` and read it back with
  `(event.data ?? {}) as ChartClickData<…>`.
- **Map:** use `event.name`, which is the feature name (USPS code).
- **Heatmap:** `event.value` is the raw `[x, y, value]` tuple, so recover the domain value from
  the coordinates. See `enrollment-heatmap.gts` `dateFor(x, y)`.
- **Tree:** `carrier-parent.gts` nests carriers under one synthetic root, because ECharts trees
  cannot render a forest. Its handler ignores clicks on that root.
- Set `cursor: 'pointer'` on clickable series.
- The wrapper binds `@onClick` in its insert-time `setup` modifier. Pass a stable class-field
  arrow function, as every A3 chart does, not an inline `(fn …)`.

## Sizing (CSS height gotcha)

ECharts draws into whatever box it gets. A zero-height container gives an invisible chart and
no error. Heights live in `app/styles/app.css`, not in chart options:

```css
.echart { width: 100%; height: 400px; }
.charts-carrier-parent { height: 800px; }  /* taller */
.charts-enrollment-today { height: 172px; } /* shorter */
```

For a non-default height, add a `.charts-<name>` rule there. The `ResizeObserver` in the
wrapper handles width changes such as a sidebar collapse or a flyout.

## Maps

`enrollment-state.gts` fetches `/assets/us-states.geojson` in its constructor and calls
`echarts.registerMap('us-states', geoJSON)`. It renders `ChartsEchart` only once
`isMapReady` is true. Data items use `name: state.toUpperCase()` to match feature names. The
file is GeoJSON because ECharts cannot read TopoJSON. It is listed in `.prettierignore`, and
its provenance is in `public/assets/us-states.README.md`.

## Testing

`@ember/test-helpers`' `click()` does not hit chart items. zrender hit-tests pointer
coordinates, and the live SVG has no per-item attribute. Use `a3/tests/helpers/echart`:

| Helper | Use |
|---|---|
| `waitForChart(selector)` | Wait for the SVG to render |
| `chartItems(selector)` | Filled data nodes in document order. Axes and grid lines (no fill) and legend swatches (≤ 25×14) are excluded |
| `clickChartItem(selector, index = 0)` | mousedown, mouseup, and click at the centre of item `index` |
| `chartSeriesData<T>(selector, seriesIndex = 0)` | Series data read back through `echarts.getInstanceByDom` |
| `chartTexts(selector)` | All trimmed SVG text (axis labels, legend entries) |

```gts
// tests/integration/components/charts/enrollment-status-test.gts (excerpt)
import { module, test } from 'qunit';
import { setupRenderingTest } from 'a3/tests/helpers';
import { render } from '@ember/test-helpers';
import ChartsEnrollmentStatus from 'a3/components/charts/enrollment-status';
import type EnrollmentModel from 'a3/models/enrollment';
import type { ChartDatum } from 'a3/utils/chart-data';
import { chartItems, clickChartItem, waitForChart } from 'a3/tests/helpers/echart';

const SELECTOR = '[data-test-charts-enrollment-status]';

const data: ChartDatum<{ status: EnrollmentModel['status'] }>[] = [
  { name: 'Unknown', value: 5, custom: { status: 'unknown' } },
  { name: 'Pending', value: 10, custom: { status: 'pending' } },
  { name: 'Approved', value: 2, custom: { status: 'approved' } },
];

module('Integration | Component | charts/enrollment-status', function (hooks) {
  setupRenderingTest(hooks);

  test('it renders a column per status', async function (assert) {
    const onClick = () => {};
    await render(<template><ChartsEnrollmentStatus @data={{data}} @onClick={{onClick}} /></template>);
    await waitForChart(SELECTOR);
    assert.strictEqual(chartItems(SELECTOR).length, 3, 'one filled column per datum');
  });

  test('clicking a column reports its status', async function (assert) {
    assert.expect(1);
    const onClick = (status: EnrollmentModel['status']) => {
      assert.strictEqual(status, 'unknown');
    };
    await render(<template><ChartsEnrollmentStatus @data={{data}} @onClick={{onClick}} /></template>);
    await clickChartItem(SELECTOR, 0);
  });
});
```

Acceptance tests derive expectations from the chart instead of hardcoding fixture ids. For
example, `chartSeriesData<Datum>(selector)[0]?.custom?.id` followed by
`clickChartItem(selector, 0)` in `tests/acceptance/admin/reports/enrollments-test.ts`. That
file also stubs `window.fetch` for `us-states.geojson` with a one-feature `FAKE_MAP`.

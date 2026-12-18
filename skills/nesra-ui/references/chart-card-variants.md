# Chart card: chart variants

Source: Figma Lymo `Chart card` (`15788:9299`), `Chart widget/*`, `Area chart` (`15798:12557`), `Bar chart` (`15798:15774`). Docs: `components/chart-card/#chart-variants` (one complete, copyable example per variant). Storybook: `Components/Charts/Chart widgets/Chart Widgets` (Light and Dark).

## Where each Figma chart lives

The docs sidebar (group **Charts**) and Storybook (`Components/Charts/<group>/<chart>`) follow the Figma Lymo Charts page: Chart - Published Components in canvas order, then the Chart card and its parts, then Example Chart - Published Components (`Chart widget/*`). Docs overview: `components/charts`. Slugs stay under `components/`.

**1. Chart components** (Figma "Chart - Published Components")

| Figma set | Docs page | Storybook title | Component, key props |
| --- | --- | --- | --- |
| `Line chart` `15797:11273` | `components/metrics` ("Line, Area, Bar, Pie, Combo") | `Components/Charts/Chart components/Line Chart`, `…/Line Chart Plot` | `LineChart` (`dashed`, `size`, `valueDomain`), `LineChartPlot` |
| `Area chart` `15798:12557` | `components/metrics` | `…/Chart components/Area Chart` | `AreaChart` (`stacked`, `stackedPercent`, `size`, `valueDomain`) |
| `Composed chart` `15803:17145` | `components/metrics` | `…/Chart components/Combo Chart` | `ComboChart` (`type`, `valueDomain`, `lineValueDomain`) |
| `Sparkline` `15806:16542` | `components/sparkline` | `…/Chart components/Sparkline` | `Sparkline` (`trend`, `type`, `baseline`) |
| `Bar chart` `15798:15774` | `components/metrics` | `…/Chart components/Bar Chart` | `BarChart` (`orientation`, `stacked`, `stackedPercent`, `palette` opt-in, `highlightIndex`, `valueDomain`) |
| `Radar chart` `15833:24173` | `components/radar-chart` | `…/Chart components/Radar Chart` | `RadarChart` (`variant`, `size`) |
| `Pie chart` `15805:16615` | `components/metrics` | `…/Chart components/Pie Chart` | `PieChart` (`type`, `size`, `centerValue`, `centerLabel`, `showLabels`) |
| `Radial chart` `15835:23381` | `components/radial-chart` | `…/Chart components/Radial Chart` | `RadialChart` (`type`, `size`, `showValueTag`) |
| `Scatter chart` `15889:27419` | `components/scatter-chart` | `…/Chart components/Scatter Chart` | `ScatterChart` (`size`, `showAxisLabels`, `sizeLabel`) |
| `Scatter chart` Type=Packed bubble | `components/packed-bubble-chart` | `…/Chart components/Packed Bubble Chart` | `PackedBubbleChart` |
| `Heatmap` `15887:25863` | `components/heatmap` | `…/Chart components/Heatmap` | `Heatmap` (`type`, `size`, `getLevel`) |
| `Waterfall chart` `15891:27791` | `components/waterfall-chart` | `…/Chart components/Waterfall Chart` | `WaterfallChart` (`size`, `showStartLine`) |
| `Funnel chart` `15894:27449` | `components/funnel-chart` | `…/Chart components/Funnel Chart` | `FunnelChart` (`type`, `size`) |
| `Sankey diagram` `15899:27254` | `components/sankey-chart` | `…/Chart components/Sankey Chart` | `SankeyChart` (`size`) |

**2. Chart card and parts**

| Figma | Docs page | Storybook title | Component |
| --- | --- | --- | --- |
| `Chart card` `15788:9299`, `_Chart header`, `_Chart source`, `_Chart reference line` | `components/chart-card` | `Components/Charts/Chart card and parts/Chart Card` | `ChartCard`, `ChartReferenceLine` |
| `Chart legend` `15787:8489` | `components/chart-legend` | `…/Chart card and parts/Chart Legend` | `ChartLegend` |
| Plot bands and markers | `components/metrics#overlays` | `…/Chart card and parts/Chart Overlay` | `ChartBand`, `ChartMarker` |
| `_Chart quadrant label`, `_Chart image bubble` | `components/pattern-charts` | `…/Chart card and parts/Quadrant parts` | used by `QuadrantChart` |

**3. Chart widgets** (Figma "Example Chart - Published Components")

| Figma set | Docs page | Storybook title | Charts |
| --- | --- | --- | --- |
| Change over time, Periods, Magnitude, Part to whole, Correlation, Flow | `components/chart-card#chart-widgets`, `#chart-variants` | `Components/Charts/Chart widgets/Chart Widgets` | `ChartCard` + one chart |
| Patterns | `components/pattern-charts` | `…/Chart widgets/Proportion Bar Chart`, `Timeline Band Chart`, `Range Bar Chart`, `Lollipop Chart` | `ProportionBarChart`, `TimelineBandChart`, `RangeBarChart`, `LollipopChart` |
| Correlation · Quadrant (Product Potential Map) | `components/pattern-charts#product-potential-map` | `…/Chart widgets/Quadrant Chart` › `Figma`, `Figma · Hover`, `Figma · Dark`, `Figma · Hover · Dark` (same card: Chart Widgets › `Correlation · Quadrant`) | `ChartCard` + `QuadrantChart` |

## Rules

- A Figma `Chart widget/*` is `ChartCard` + one chart. There is no `ChartWidget` export.
- A chart inside `ChartCard` drops its own surface, visible title/summary, and series legend. Still pass `title` and `summary` (screen reader name and description). Put the legend on the card: `<ChartCard legend={<ChartLegend items={...} />}>`.
- Legend marker: `square` for bar and area, `line` for line. No card legend for a single-series bar: every bar is the series `color` and the header title names it.
- Point `id` is the category key, `label` is the tick text (since design-system-nesra PR #393). Make every `id` unique and put the full date in it (`2026-12-06`). A `label` may repeat: a daily chart of more than 14 days labels most days with the day of the month (`5`, `6`, `Dec 1`, `2`), so `6` appears once per month. Before that fix, hover, keyboard focus and the active value tag resolved a repeated label to its first point, and the tooltip of Dec 6 showed Nov 6. `tooltipTitle`, `ChartCategoryNote at`, `ChartMarker` and `provisional.from` take the `id`, never the label.
- Series colors: `series-1` … `series-8`, in series order. Same `key`/`label`/`color` in the chart `series` and in `ChartLegend` `items`.
- Values inside the plot stay short (`formatValue={(v) => \`Rp ${v.toLocaleString("id-ID")}M\`}` on data in millions). The full amount goes in `ChartCard.Header` `value` (`Rp 146.000.000`).
- Header as in Figma widgets: `icon` (`ChartLine` for line/area, `ChartColumn` for bar), `title`, `info`, `subtitle`, `tabs` (the period control: on the Nesra Scale trend cards, A4 `7944:36722` and P11 `8205:67920`, a `ButtonGroup size="xs"` with Day/Week/Month/Year; see [Header layout](#header-layout-the-controls-wrap-under-the-title-chartcardheader)), `actions` (the 62 x 28px `SegmentedControl` Bar/Line chart type switch on those trend cards, or a UtilityButton tertiary `EllipsisVertical` as in Lymo), `value`, `change` (Badge `pill-color` success + `ArrowUp`), `comparison`. Then `ChartCard.Source sources={[...]} updated="..."`.
- Source row alignment (since design-system-nesra PR #330): leave `ChartCard.Source` at the default `align="start"` (Figma Lymo `_Chart source`: icon, label, and sources left, updated time right) unless the Figma frame centers it. **Nesra Scale screens center it**: the Overview, Product, and Shop trend cards (Overview A1 `7910:103408`, Product A1 `7702:34006`, Shop A1 `7914:70`) use `align="center"`, without `updated`. With `updated`, a centered Source puts the time on its own centered row (interim decision; Figma has no example). Check the frame: the label text (`Source` or `Source :`) is a prop and differs between frames. Do not center the row with `className` (`justify-center` on the footer) or by wrapping it.

## Header layout: the controls wrap under the title (`ChartCard.Header`)

Source: Figma Lymo `_Chart header` (`15769:7276`), Top row (`15769:7277`). Spacing fixed in design-system-nesra PR #351. Docs: `components/chart-card/#header-layout`. Storybook: `Components/Charts/Chart card and parts/Chart Card` › `Header Short Subtitle`, `Header Long Subtitle`, `Header Side By Side`, `Header At Figma Width` (Light and Dark).

The top row of `ChartCard.Header` is a wrapping row. The **title group** (`icon`, `title`, `info`, `subtitle`) is at the start and the **controls** (`tabs`, then `actions`, as one group) are at the end.

- **They share the title row only while they fit.** Then the controls sit at the right edge, top aligned with the title group. The title group ends with 16px of padding and the row has no column gap, so the space between the text and the controls is 16px or more.
- **When they do not fit, the controls move under the title group.** The whole controls group starts a new line, 12px below the title group, at the left edge. This is the Lymo behavior ("on a narrow card the tabs and actions move under the title"), not a bug. For a small `actions` control on a card with a long title, set `pinActions` (see [Keep the actions at the top right](#keep-the-actions-at-the-top-right-pinactions)); nothing else keeps controls on the title row.
- **They fit when** the title group width + 16px + the controls width is at most the header width. The header is the card width minus 42px (20px padding and a 1px border on each side).
- **Control sizes (Nesra Scale `Chart controls`, `7772:71517`, as A4 and P11 draw them): 271 x 28px in Figma, about 268px in the DS.** Use `ButtonGroup size="xs"` for the period (Lymo Button group Size Tiny: 26px items in a 28px container, Text xs Medium, 10px item padding; Day, Week, Month, and Year are about 198px in the DS, 201px in Figma) + 8px + the `SegmentedControl` Bar/Line switch (62 x 28px: 2px padding, two 28 x 24px segments, 14px icons) = about 268px. With a 299px subtitle (title group 315px) the header must be about 583px wide (Figma P11 is 591.5px), a card of about 625px. A 600px card puts the controls under the title.
```tsx
<ChartCard.Header
  title="Actualization trend"
  subtitle="Nov 1 - 13, 2026 vs Oct 1 - 13, 2026"
  tabs={
    <ButtonGroup aria-label="Period" size="xs" value={[period]} onValueChange={([next]) => next && setPeriod(next)}>
      <ButtonGroup.Item value="day">Day</ButtonGroup.Item>
      <ButtonGroup.Item value="week">Week</ButtonGroup.Item>
      <ButtonGroup.Item value="month">Month</ButtonGroup.Item>
      <ButtonGroup.Item value="year">Year</ButtonGroup.Item>
    </ButtonGroup>
  }
  actions={
    <SegmentedControl aria-label="Chart type" value={type} onValueChange={setType}>
      <SegmentedControl.Item aria-label="Bar chart" icon={<ChartColumn />} value="bar" />
      <SegmentedControl.Item aria-label="Line chart" icon={<ChartLine />} value="line" />
    </SegmentedControl>
  }
/>
```
- **Do not use `Tabs` for the trend card period.** `Tabs variant="minimal" size="sm"` (Lymo Horizontal tabs Button minimal, `15281:2148`) is 38px tall and about 242px wide for the same four labels, so the controls come to about 312px and the same subtitle needs a header of about 627px (a card of about 669px). The `Tabs` list matches Lymo; A4 and P11 simply do not draw it (Nesra Scale swaps the `_Chart header` Period tabs for the Button group above). The hidden Period tabs instance inside Lymo `_Chart header` points at an old "Button border" tab (253 x 44px) that is no longer in the Lymo `Horizontal tabs` set; ignore it.
- **Known difference, not decided yet:** the Nesra Scale trend card (P11 `8130:128201`) is 617.5px wide with a 591.5px header, so its inset is 13px a side (12px padding + 1px border), whereas `ChartCard` is Lymo's 20px padding + 1px border (21px a side). In a 617.5px `ChartCard` the header is 575.5px, so a 299px subtitle plus the controls above (about 583px) still wraps by about 8px, where Figma shows one row. Do not override the card padding in the app; ask for a DS decision.
- **Nothing is truncated.** Do not add `truncate`, `line-clamp`, `max-w-*`, or `whitespace-nowrap` to the title or subtitle, and do not set widths on the header parts. A subtitle longer than the row wraps inside the title group. The controls keep their width and never shrink: controls wider than the header extend past its end edge (about 268px of controls in a 300px card), so choose controls that fit your narrowest card.
- **Two cards side by side line up only when both headers take the same number of lines.** A card whose subtitle fits beside the controls has a one-line header, and a card whose subtitle does not has a two-line header, so its plot starts lower by at least the controls' height plus 12px (50px with the controls above). Figma does not align them and neither does `ChartCard`. For a Comparison view, use subtitles of the same length (the same date format in both cards) and card widths where both fit, not a width near the point where the controls wrap. Never fix the difference with a spacer, a fixed header height, or a `min-h` on the header; check the layout at the widths you ship instead.

### Keep the actions at the top right (`pinActions`)

Source: design-system-nesra PR (`fix/chart-card-header-actions-stay-right`, `@nesra/ui` minor: `ChartCard.Header` and `KpiGroup.Header` `pinActions`). Docs: `components/chart-card/#keep-the-actions-at-the-top-right`. Storybook: `Components/Charts/Chart card and parts/Chart Card` › `Header Long Title Actions Default` (before), `Header Long Title Actions Pinned`, `Header Long Title Tabs Actions Pinned`, `Header Short Title Pinned`, `Header Narrow Pinned` (Light and Dark).

Why: the default title group does not shrink, so a very long title, such as `GMV Max Product · LISTERINE Healthy Bright 250 ml Antiseptic Mouthwash - Obat Kumur Mulut Antiseptik Membersihkan Gusi`, pushes the whole controls group, a collapse chevron included, to a new line under the subtitle at the **left** edge. Figma does not draw this case: in the Nesra Scale Overview and GMV Max Product lanes (A `8491:69`, C `8500:271491`) every header title is one line and the controls (28 to 30px) stay at the top right; only the 271px period and chart type controls wrap, to the left under the title. The Lymo `_Chart header` description (`7469:3191`) says tabs and actions move under the title on a narrow card. So the default is unchanged and `pinActions` is opt-in.

```tsx
<ChartCard.Header
  title={productName}
  subtitle="Metrics data for Oct 1 - 31, 2026"
  actions={<UtilityButton hierarchy="tertiary" icon={<ChevronUp />} aria-label="Collapse section" />}
  pinActions
/>
```

- **Use it when `actions` is a small control (collapse chevron, Export button) and the title can be long** (a product, campaign, or shop name from data). Do not set it for the trend cards whose `actions` is the 62px chart type switch beside wide `tabs`; they keep the Lymo wrap.
- **The actions never wrap and never shrink.** Top right of the header, top aligned (`items-start`) with the first line of the title, at their own size, at any card width (checked at 320px). 16px (`spacing-xl`, the title group's own end padding) between the title text and the actions.
- **The title group takes the rest of the width** (`flex-auto min-w-0`). The title and subtitle wrap inside it (`overflow-wrap: anywhere`); nothing is truncated, so still no `truncate`, `line-clamp`, `max-w-*`, or `whitespace-nowrap` from the app. The info button stays 4px (`spacing-xs`) from the top, beside the first line of the title.
- **`tabs` keep the default behavior.** They sit beside the title when they fit and otherwise move under the title group, 12px (`spacing-lg`) below it, at the left edge, while the actions stay at the top right. 8px (`spacing-md`) between the tabs and the actions.
- **DOM and tab order are unchanged:** title, info, tabs, actions. A short title looks the same as the default row; the one difference is that the default row centers 28px tabs on a taller action (a 34px Button sits 3px higher than the tabs), and the pinned row top aligns them. Figma's actions are 26 to 30px, so use `UtilityButton` (28px) where the frame draws a chevron.
- **No effect without `actions`.** `KpiGroup.Header` takes the same prop. The default (no prop) is exactly the Lymo row above.

## Supported variants

| Variant | Figma | Component + key props |
| --- | --- | --- |
| Line | Change over time · Line (`15958:41546`) | `LineChart`, ≥1 series, marker `line` |
| Area (multi area) | Change over time · Area (`16350:45608`), Periods · Multi area | `AreaChart`, ≥1 series, no `stacked` |
| Stacked area | Area chart Type=Stacked (`15798:11626`) | `AreaChart stacked` |
| Stacked 100% area | Area chart Type=Stacked 100% (`15798:12183`) | `AreaChart stackedPercent` |
| Vertical bar | Magnitude · Vertical bar (`15959:42204`) | `BarChart`, 1 series, no `palette` (all bars `series-1`) |
| Horizontal bar | Magnitude · Horizontal bar (`15959:43300`) | `BarChart orientation="horizontal"`, 1 series, no `palette` |
| Grouped bar | Magnitude · Vertical grouped bar (`15959:42737`) | `BarChart`, ≥2 series, no `stacked` |
| Horizontal grouped bar | Magnitude · Horizontal grouped bar (`15959:43735`) | `BarChart orientation="horizontal"`, ≥2 series |
| Stacked bar | Periods · Stacked bar (`15960:57533`) | `BarChart stacked` (values ≥ 0) |
| Stacked horizontal bar | Bar chart Horizontal Stacked (`15798:15162`) | `BarChart orientation="horizontal" stacked` |
| Stacked 100% bar | Bar chart Vertical Stacked 100% (`15798:14056`) | `BarChart stackedPercent` |
| Stacked 100% horizontal bar | Bar chart Horizontal Stacked 100% (`15798:15518`) | `BarChart orientation="horizontal" stackedPercent` |
| Bar with average line | Periods · Bar highlight | `BarChart highlightIndex={n}` + `<ChartReferenceLine value label />` child |
| Bar and line / combos | Change over time · Bar and line | `ComboChart type="bar-line" \| "stacked-bar-line" \| "area-line" \| "bar-area"` |

`stackedPercent` draws a 0–100% axis; the tooltip and hidden table keep the real values. Bar chart Type=Stacked 100% **is** supported now (older notes said it was not).

## Short examples (inside a `ChartCard` with header and source)

```tsx
const series = [
  { key: "tiktok", label: "TikTok Shop", color: "series-1" },
  { key: "shopee", label: "Shopee", color: "series-2" },
  { key: "tokopedia", label: "Tokopedia", color: "series-3" },
] satisfies ChartSeries[];
const legend = <ChartLegend items={series.map((s) => ({ ...s, marker: "square" as const }))} />;

// Area
<ChartCard legend={legend}>…<AreaChart title="GMV by channel" summary="…" data={data} series={series} />…</ChartCard>
// Stacked area / Stacked 100% area
<AreaChart title="…" summary="…" data={data} series={series} stacked />
<AreaChart title="…" summary="…" data={data} series={series} stackedPercent />
// Horizontal bar, one series: no card legend
<BarChart title="…" summary="…" data={channels} series={[{ key: "gmv", label: "GMV", color: "series-1" }]} orientation="horizontal" />
// Grouped bar, vertical / horizontal
<BarChart title="…" summary="…" data={data} series={series} />
<BarChart title="…" summary="…" data={data} series={series} orientation="horizontal" />
// Stacked bar, vertical / horizontal / 100%
<BarChart title="…" summary="…" data={data} series={series} stacked />
<BarChart title="…" summary="…" data={data} series={series} orientation="horizontal" stacked />
<BarChart title="…" summary="…" data={data} series={series} stackedPercent />
<BarChart title="…" summary="…" data={data} series={series} orientation="horizontal" stackedPercent />
// Line: legend marker "line"
<ChartCard legend={<ChartLegend items={series.map((s) => ({ ...s, marker: "line" as const }))} />}>…<LineChart … />…</ChartCard>
```

For the full card code, copy from the docs example of the same name.

## Series toggle (hide a series from the legend)

Since design-system-nesra PR #327 (not in npm 1.0.0; use the 2.x tarball or a later 2.x release). Nesra Scale Overview A-S3 (`8109:94915`): clicking a legend item hides its series. Figma Lymo draws a hidden item as `_Chart legend item` State=Muted.

- The state is **controlled and lives in your component**. Pass the same `string[]` of hidden keys to `ChartLegend hiddenSeries` and to the chart's `hiddenSeries` (`BarChart`, `AreaChart`, `ComboChart`). Pass `onHiddenSeriesChange` to the legend: every item then becomes a `<button aria-pressed>` (true while the series shows), and click, Enter, or Space calls it with the new list.
- A hidden series draws no bar, segment, area, or line, and has no tooltip row. **The axes keep the range of every series**, including the right axis of a hidden line or second bar, so nothing moves. The hidden data table keeps every series. Unknown keys are ignored, so one list can serve a current and a comparison chart.
- A hidden item looks like `muted` (marker 40%, text `text-quaternary`). Figma draws no hover state: the toggle shows only the pointer and the focus ring. Do not add hover classes.
- The DS does not stop the last series from being hidden (every series hidden shows axes only and no tooltip). If the screen needs at least one series, guard it in `onHiddenSeriesChange`.
- A chart outside a `ChartCard` draws its own legend: pass `hiddenSeries` and `onHiddenSeriesChange` to the chart itself. A `BarChart` with `palette` names categories, so its legend never toggles.
- `LineChart` has no `hiddenSeries`.

```tsx
const [hidden, setHidden] = useState<string[]>([]);
<ChartCard
  legend={
    <ChartLegend
      items={[
        { key: "gmv", label: "Total GMV", color: "series-1" },
        { key: "cost", label: "Total Cost", color: "series-2" },
      ]}
      hiddenSeries={hidden}
      onHiddenSeriesChange={setHidden}
    />
  }
>
  <ChartCard.Header title="Actualization trend" subtitle="Trend data for Nov 1 - 13, 2026" />
  <ComboChart type="bar-bar" barSeries={gmv} lineSeries={cost} hiddenSeries={hidden} … />
</ChartCard>
```

Do not filter `series`, `barSeries`, or `data` yourself to hide a series: that rescales the axes, removes the series from the data table, and breaks `ComboChart`, which needs both `barSeries` and `lineSeries`.

## Long legend labels (`truncate`)

Since design-system-nesra PR #355 (`stag`) and #356 (`main`), not in npm 1.0.0; use the 2.x tarball built from a commit that has it. Nesra Scale C-S4 Compare products (`8500:343322`) draws the legend on one row: items 243 x 18px, a 12px marker, 6px to the label, 16px between items, the label cut with an ellipsis. A product name can be longer than 150 characters.

- Use `ChartLegend truncate` when a label can be long (product, campaign, or shop names) and the legend must stay on one line. `truncate` is a boolean and defaults to `false`: without it a long label **wraps** onto more lines, and that is still right for short series names.
- **Pass the full name as `label`.** Do not cut the string yourself and do not wrap the legend in your own Tooltip: the DS cuts with CSS, so the whole text stays in the DOM for screen readers and for the Tooltip.
- A cut label opens its full name in a DS `Tooltip` on hover. The Tooltip opens **only while the label is actually cut**; a label that fits has no Tooltip and no tab stop.
- Keyboard: with `onHiddenSeriesChange` every item is already a `button` (`aria-pressed`, one tab stop). Focusing it with the keyboard opens the Tooltip, and Enter or Space still toggles. Without `onHiddenSeriesChange`, a cut label becomes a tab stop on its own so the full name is reachable with Tab.
- **The container sets the width.** Each item is at most as wide as the legend. In the default `flex-wrap` layout, a long label takes its own row. For equal columns pass a grid in `className`; `grid` replaces `flex` and the 16px column gap and 8px row gap stay:
  - Compare pattern, four columns of at least 200px that fall to fewer columns on a narrow panel: `className="grid grid-cols-[repeat(auto-fill,minmax(max(200px,calc((100%-48px)/4)),1fr))]"`.
  - Four fixed columns: `className="grid grid-cols-4"`.
- The marker (12px) and `value` never shrink; only the label is cut.
- `muted`, `faded` (a comparison period), `tone`, `marker`, `value`, `hiddenSeries`, `direction`, and `onHiddenSeriesChange` work with `truncate`.
- Do not add `overflow-hidden`, a fixed `h-*`, or `data-slot` selectors to the legend to get this. Items are 18px tall by themselves.
- Marketing: this replaces the app's interim `product-compare-legend.tsx` and `compare-legend-label.ts` (marketing #1615 / #1616). Delete both after the tarball is re-vendored and pass the full product names to `ChartLegend`.

```tsx
<ChartLegend
  truncate
  aria-label="Compared products"
  className="grid grid-cols-[repeat(auto-fill,minmax(max(200px,calc((100%-48px)/4)),1fr))]"
  items={products.map((product, index) => ({
    key: product.id,
    label: product.name, // the full name, even above 150 characters
    color: `series-${index + 1}` as const,
    faded: comparisonPeriod, // optional
  }))}
/>
```

## Value tag on the active category

Since design-system-nesra PR #328. `BarChart` and `ComboChart` take `activeValueTag={(point) => ReactNode}`: the Figma Lymo `_Chart value tag` (`15727:5191`) on the active category, as Nesra Scale Overview A4 (`7944:36722`) shows the hovered day's Total GMV.

- **Active category:** the hovered one, the one explored with the arrow keys, or the one hovered on a chart with the same `syncId` (current and comparison charts tag the same index together). Without hover, a `BarChart` shows it on `highlightIndex` (Figma `_Chart series/Bar` State=Highlight). Escape hides it with the tooltip.
- **Placement:** one tag per category, centered on it, 6px above the category's tallest bar (a stack is one bar). Horizontal `BarChart`: 8px past the longest bar, centered on the row. `ComboChart` measures the bars of `bar-line`, `stacked-bar-line`, `bar-area`, and `bar-bar` on their own axes; lines, areas, and series hidden with `hiddenSeries` (design-system-nesra #327) are not counted, and with every bar series hidden there is no tag; `area-line` and `area-area` draw no tag.
- **Text:** whatever the callback returns, such as `rupiah(point.values.gmv)` (A4 writes the full `Rp 209.023.400`). Return `undefined` for no tag on a point (for example a `null` value). The pill is styled by the DS: 24px, `bg-primary`, 1px `border-secondary`, `shadow-overlay-md`, Text xs Semibold `text-primary`. Do not wrap the text in your own pill or `Badge`.
- The tag is `aria-hidden`; the tooltip and the hidden data table carry the value.
- Not the same as `valueLabel`, which is always-visible SVG text on every bar or point: see [Value labels](#value-labels-on-every-point-valuelabel).

```tsx
<ComboChart
  type="bar-bar"
  barSeries={{ key: "gmv", label: "Total GMV", color: "series-1" }}
  lineSeries={{ key: "cost", label: "Total Cost", color: "series-2" }}
  syncId="overview-trend"
  activeValueTag={(point) => (point.values.gmv == null ? undefined : rupiah(point.values.gmv))}
  …
/>
```

## Tooltip rows without a series (`tooltipExtraRows`)

Since design-system-nesra PR #347. `AreaChart`, `BarChart`, and `ComboChart` take `tooltipExtraRows={(point) => rows}`. It draws a plain row in the hover tooltip that is **not a series**: a label and a value with no color marker. Nesra Scale TikTok Ads D1 `8525:335933` (GMV Max Live trend, hover Oct 10) is the reference:

| Row | Marker | Comes from |
| --- | --- | --- |
| `Cost per Live View  Rp 729` | series 1 | the series |
| `Total Spend  Rp 18.000.000` | series 2 | the series |
| `Gross Revenue  Rp 147.330.195` | **none** | `tooltipExtraRows` |
| divider, then `Total ROI  8,19x` | none | `tooltipTotal` (already existed) |

- **Figma facts.** The Figma Lymo `Chart tooltip` (`15393:2668`, Rows 1 to 6) has a marker on every row and no marker-less row. D1 draws the row as a Rows row with the marker removed. So the option is opt-in; a chart without it draws the Lymo tooltip. D-T1 to D-T13 (lane `8525:220612`) draw only the `10.10` hover pill and no tooltip, so Figma shows `Gross Revenue` for D1 only (Day, Oct 1 - 31). Do not assume it shows or hides for Week, Month, or the comparison charts; follow the product decision.
- **Shape.** `(point: ChartPoint) => readonly { key?: string; label: ReactNode; value: ReactNode }[] | undefined`. The type is `ChartTooltipExtraRow`, exported from `@nesra/ui` and from `@nesra/ui/area-chart`, `@nesra/ui/bar-chart`, and `@nesra/ui/combo-chart`. Return `undefined` or `[]` for a day with no extra row.
- **Placement and style (do not restyle).** The rows come after the series rows and before the `tooltipTotal` divider, in the order you return them. The label starts where a series marker starts (not after a 12px marker and 6px gap), in Text xs Regular `text-tertiary`. The value is Text xs Semibold `text-primary`, right-aligned in the same column as the series values.
- **Values are yours to format.** `label` and `value` are `ReactNode` and are not formatted by the chart: pass the final text, as for `tooltipValue` and `tooltipTotal`. Write full Rupiah (`Rp 147.330.195`), and format with the app locale (`useNesraLocale` / `NesraI18nProvider`, id-ID by default) rather than hard-coding separators. A `0` stays `0`, so pass `Rp 0` for a zero. A `null` or `undefined` value shows "No value", as a series row does. Pass `null` for a day without data; never `"-"` or `"0"`.
- **Tooltip only.** The rows are not in the hidden data table. A value readers need without hovering belongs in the summary or a table beside the chart.
- **Long labels** widen the tooltip up to the chart width, then wrap; keep labels short.
- **Do not** fake the row with a hidden or transparent series (it changes the axes, the legend, and the data table), with a long string in `tooltipValue`, with `tooltipTotal` (that one draws the divider and the Medium label), or with a custom tooltip. Derived figures such as `Total ROI` stay in `tooltipTotal`.
- Not available on `LineChart` or the other charts yet; their tooltips are unchanged.

```tsx
<ComboChart
  type="bar-bar"
  data={days}
  barSeries={{ key: "cplv", label: "Cost per Live View", color: "series-1" }}
  lineSeries={{ key: "spend", label: "Total Spend", color: "series-2" }}
  tooltipExtraRows={(point) => [
    { label: "Gross Revenue", value: rupiah(grossRevenue[point.id]) }, // null shows "No value"
  ]}
  tooltipTotal={(point) => ({ label: "Total ROI", value: `${roi(point)}x` })}
/>
```

## Empty category note

Since design-system-nesra PR #328. `ChartCategoryNote` from `@nesra/ui/chart-overlay` (Nesra Scale Overview P6, `8127:129962`) puts a `Badge` sm Gray, such as "No 2025 data yet", centered on a category, 8px above the baseline (horizontal `BarChart`: 8px right of the baseline, centered on the row). Place it as a chart child like the other overlays; its `label` is listed with the chart data.

- It does not read the values. Give that category `null` for every series (missing, never `0`) and pass the note only for it. An unknown `at` throws.
- Tested in `BarChart` and `ComboChart`, the charts Overview uses.

```tsx
<ComboChart type="bar-bar" data={[{ id: "2025", label: "2025", values: { gmv: null, cost: null } }, …]} …>
  <ChartCategoryNote at="2025" label="No 2025 data yet" />
</ComboChart>
```

## Single-series bar color

- Default (Figma): a single, unstacked `BarChart` series paints **every bar in the series `color`**. Figma Magnitude Vertical bar, Horizontal bar, and the base `Bar chart` Type=Single are all `series-1`, in Light and Dark. Do not pass `palette`.
- `palette="series"` or `palette="heat"` is an **opt-in** for one color per category; the chart legend then lists each category. Figma has no single-series bar with a color per category, so use it only when the user asks for it.
- `highlightIndex` keeps one bar at full color and dims the others to 35% in both modes.
- Do not fake one color with `stacked` on one series.

```tsx
const gmv = [{ key: "gmv", label: "GMV", color: "series-1" }] satisfies ChartSeries[];
// Figma default: every bar series-1
<BarChart title="Daily GMV" summary="…" data={days} series={gmv} />
// Opt in: one color per category, legend names each category
<BarChart title="GMV by channel" summary="…" data={channels} series={gmv} palette="series" />
```

## Value axis (`valueDomain`)

`LineChart`, `AreaChart`, `BarChart`, and `ComboChart` take `valueDomain: "nice" | "data" | [min, max]`.

- `"nice"` (default, Figma): the axis rounds out to round ticks, four or five steps apart, whichever ends closer to the data (95 → 100 in 25s, 66 → 80, 380K → 400K, 13K → 16K, 203 → 250). Steps are 1, 2, 2.5, 4, or 5 × a power of ten. Zero stays on the axis, negatives round down, all zeros give 0–1, stacked charts round the stacked total. Leave it unset for Figma parity.
- `"data"`: the axis ends at the data extent (with zero). This was the 1.x behavior.
- `[min, max]`: a fixed axis (for example to compare several cards on one scale, or a 0–100 score). Ticks land on both ends in round steps when possible (`[0, 150]` → every 25). Values outside are clipped; `min` must be below `max`.
- `stackedPercent` ignores it and stays 0–100%. `ComboChart` adds `lineValueDomain` for the right axis (defaults to `valueDomain` when that is `"nice"`/`"data"`, else `"nice"`). With `sharedAxis` there is no right axis and `lineValueDomain` is ignored: see [Two metrics in the same unit](#two-metrics-in-the-same-unit-sharedaxis). `LineChartPlot` keeps its own rounding and has no `valueDomain`.

```tsx
<BarChart title="…" summary="…" data={data} series={series} />                        // nice (default)
<BarChart title="…" summary="…" data={data} series={series} valueDomain="data" />     // follow the data
<AreaChart title="…" summary="…" data={data} series={series} valueDomain={[0, 150]} /> // fixed range
<ComboChart title="…" summary="…" data={data} barSeries={bar} lineSeries={line} lineValueDomain="data" />
```

Other charts (`WaterfallChart`, `RangeBarChart`, `QuadrantChart`, `ScatterChart`, `LollipopChart`, …) do not take `valueDomain`.

## Two metrics in the same unit (`sharedAxis`)

`ComboChart type="bar-bar"` and `type="area-area"` draw two series, each on its own value axis: the left axis for the first series and the right axis for the second. Each axis fits its own series, so a bar of 19M next to a bar of 46.9M can look equal. When both series are in the same non-count unit, set `sharedAxis` so both use the left axis with one scale and the heights compare directly (design-system-nesra #377 on `stag`, #378 on `main`, available from the Nesra UI release that adds it).

When to use it:

- Use `sharedAxis` when both series are in the same measured unit: Total GMV and Total Cost (Rupiah), two percentages, two multiples such as ROI and POAS, two durations.
- Keep two axes when the units differ: Rupiah with a count, a count with a percentage, GMV with ROI. One axis would flatten the smaller series to a line along the bottom.
- Keep two axes for two counts, even though both are numbers: Visitors and Customers, Impressions and Clicks, Orders and Units sold, Impressions and Orders. A count is not one unit (impressions, orders and people are different things), and counts of different things differ by orders of magnitude, so one axis flattens the smaller one.
- Decide from the unit of each metric, declared as an explicit field, and not from how close the values look or from the metric id. The rule is: same unit and not a count means one axis. `sharedAxis` itself does not check units, so the app applies this rule before it sets the prop.

What it does:

- Applies only to `bar-bar` and `area-area`. Every other `type` ignores it. It defaults to `false`, and the chart then renders exactly as before.
- Draws only the left axis. The scale comes from both series, hidden ones included, so the axis keeps its range when a series is hidden from the legend, as the two-axis chart does.
- `valueDomain` and `formatBarAxis` apply to the single axis. `lineValueDomain` and `formatLineAxis` are ignored, so do not pass them.
- Bar geometry, colors, tooltip, legend, `hiddenSeries`, `activeValueTag`, `tooltipExtraRows`, and `syncId` are the same as the two-axis type.
- To compare two cards on one scale (a Comparison panel with a left and a right card), compute one `[min, max]` from the data of both metrics in both cards and pass it as `valueDomain` to each card. `"nice"` is computed per chart.

```tsx
<ComboChart
  title="Actualization trend"
  summary="Total GMV and Total Cost per day in Rupiah"
  type="bar-bar"
  sharedAxis
  data={data}
  barSeries={{ key: "gmv", label: "Total GMV", color: "series-1" }}
  lineSeries={{ key: "cost", label: "Total Cost", color: "series-2" }}
  formatBarValue={formatRupiah}
  formatLineValue={formatRupiah}
  formatBarAxis={formatRupiahCompact}
/>
```

Use `type="area-area"` the same way for the area version. The Storybook stories are `Shared Axis Bars`, `Shared Axis Areas`, and `Shared Axis Compared` under Components / Charts / Chart components / Combo Chart.

## Value labels on every point (`valueLabel`)

`BarChart` already drew a label after every bar through `valueLabel`. `AreaChart` and `ComboChart` take the same prop (design-system-nesra, available from the Nesra UI release that adds it), so a card can offer a "Show values" switch for the bar and the area chart, with one or two series. The Nesra Scale Overview "Actualization trend" card uses it for Total GMV and Total Cost.

What it does:

- `valueLabel={(point, key) => ReactNode}` is called for every point of every visible series. `key` is the series key, so one function labels both series of a two-series chart. Return `undefined` for no label on that point or series. Return `<tspan>`s to style parts.
- Bars get the label 6px past the bar end (above a vertical bar). Line and area points get it 6px above the point, centered, and a point within 24px of the plot edge grows its label inward. Labels are Text xs Regular `text-tertiary` with a 3px `bg-primary` halo, so they stay readable over a bar or a line.
- `ComboChart` labels the bars, areas and lines of every `type`, except the stacked bars of `stacked-bar-line`. `AreaChart` does not label stacked areas.
- Turning `valueLabel` on, or any re-render such as a hover, shows the labels at once and does not replay the grow-in animation: a series animates once per data, series, hidden-series, orientation, stacking and scale change.
- Bar labels carry `data-slot="chart-bar-value-label"`. Line and area labels carry `data-slot="chart-point-value-label"`. The hidden data table is unchanged, and a hidden series (`hiddenSeries`) has no labels.

What the chart does not do (the app owns it):

- It does not thin labels or keep them apart. When labels would touch, return `undefined` for some points: for example every Nth category, and, with two series, the label of the smaller value where the two values are less than a label line apart.
- It does not format the value. Format from each series' own unit through `key`: compact Rupiah (`Rp 1,2 M`, drop the prefix when the chart is dense or has two series, because the axis already says Rupiah), a ratio with two decimals (`2,84x`), and so on. With two axes (for example Rupiah and ROI), compare label heights in pixels on each series' own axis, not the raw numbers, when you thin or skip close labels.
- A label above the top of the plot needs headroom. A `"nice"` or fixed `valueDomain` that is above the highest value gives it.

Keep horizontal labels while the widest label fits its column. Only when the labels no longer fit (too many bars), `BarChart` and `ComboChart` take `valueLabelOrientation="vertical"` (design-system-nesra #392, available from the Nesra UI release that adds it). Each bar label is turned 90 degrees, starts 6px above the bar end, reads from bottom to top and stays centered on its own bar, so every bar can be labeled: both bars of each day of a 30 day `bar-bar` chart included. The chart reserves the room above the plot for the longest turned label by itself. Each bar needs about 12px from its center to the next bar's center. Below that Nesra Scale still turns the labels, and two bars of one category that have no room for two labels share one label that writes both values, each after a square in its series' color (see [Show values on charts, Shared labels](show-values.md#shared-labels-two-bars-of-one-column-that-have-no-room-for-two-labels)). Line and area labels never turn. The stories are `Value Labels Vertical Bars` under Combo Chart and `Value Labels Vertical` under Bar Chart. [Show values on charts](show-values.md#bar-charts-horizontal-labels-while-they-fit-vertical-only-when-they-no-longer-fit) says when Nesra Scale switches to it.
- With labels on, the active value tag (`activeValueTag`) would sit on the hovered bar's label, so skip `activeValueTag` while values are shown. The tooltip still shows the full value.

```tsx
const label = (point: ChartPoint, key: string) => {
  const value = point.values[key];
  return value == null || !visibleIds.has(point.id) ? undefined : compactRupiah(value);
};

<ComboChart
  title="Actualization trend"
  summary="Total GMV and Total Cost per day in Rupiah"
  type="bar-bar" // or "area-area"
  sharedAxis
  data={data}
  barSeries={{ key: "gmv", label: "Total GMV", color: "series-1" }}
  lineSeries={{ key: "cost", label: "Total Cost", color: "series-2" }}
  valueLabel={label}
/>
```

`LineChart` takes `valueLabel` too, and `BarChart` and `ComboChart` take `totalLabel` for the total above each vertical stack. For the whole Show values pattern (switch, `S` shortcut, number formats, thinning, stacks, Comparison, pitfalls) see [Show values on charts](show-values.md).

The stories are `Value Labels Bars`, `Value Labels Areas`, and `Value Labels Bar Line` under Components / Charts / Chart components / Combo Chart, and `Value Labels` and `Value Labels Two Series` under Area Chart.

## Direct labels at the line ends (`endLabels`)

Figma A-S2 (Nesra Scale Competitor ranking, tab Chart, node `9009:405475`) names each line at its right end instead of in a legend under the plot. `LineChart` takes `endLabels` for this (design-system-nesra #391, available from the Nesra UI release that adds it).

What it does:

- `endLabels` (default `false`) draws, for each series, a 4px ring on its last value, a 12px line swatch and the series `label` in Text xs Regular, all in the series color. Labels carry `data-slot="chart-end-label"`.
- The series legend under the plot is hidden. `xAxisLabel` and `yAxisLabel` still show their axis legend. The hidden data table and the hover tooltip are unchanged.
- The plot keeps room on its right for the longest label, up to 24 characters. A longer label ends in an ellipsis and keeps the full name in a `<title>`, so pass a short `label`.
- Labels that would overlap are spread apart vertically, at least 15px between centers and inside the plot, in the order of the last values. A label can sit a few pixels from its ring.
- A series with no value has no label. A series whose last category is empty is labeled at its last value.

What the chart does not do:

- It does not draw the extra emphasis Figma gives our own brand. Put the cue in `label`, for example `Listerine #3`.
- It has no `hiddenSeries` or legend toggle. Hide a series by leaving it out of `series`.
- `LineChartPlot`, `AreaChart`, `BarChart` and `ComboChart` have no end labels.

```tsx
<LineChart
  title="Rank by GMV among the top 30 shops"
  summary="#1 has the highest GMV"
  data={points}
  series={shops.map((shop, index) => ({ key: shop.id, label: shop.name, color: `series-${index + 1}` as const }))}
  size="lg"
  endLabels
  formatValue={(value) => `#${Math.round(1 - value)}`}
/>
```

The stories are `End Labels`, `End Labels Dark` and `End Labels Crowded` under Components / Charts / Chart components / Line Chart.

## Other Figma charts (Pie, Scatter, Heatmap, Radial, Radar, Sankey, Waterfall, Funnel)

Docs pages name each Figma node and show every supported type with copyable code; Storybook has Light and Dark stories for each, and Chart Widgets has the card version (Part to whole, Correlation, Flow, Magnitude · Radar) in Light and Dark.

| Chart | Figma | Types and key props | Visual rules |
| --- | --- | --- | --- |
| `PieChart` | `Pie chart` `15805:16615` | `type` `"pie"`, `"donut"` (default), `"nested-donut"` (`innerValue`, `ringLabels`); `size`; `centerValue`, `centerLabel`; `showLabels` (Figma Labels, off by default) | At most 5 slices, sorted largest first; they start at 12 o'clock clockwise. Diameter 136/216/296 in 198/278/358 plots. Donut hole 61%; nested rings 75–100% and 46–68.5%, both full color. Center: value on top (Semibold, by size), label under it (Text xs `text-tertiary`). `showLabels`: each share 14px outside its slice, Text xs Medium `text-secondary`, no leader line. In a card: `ChartLegend` square markers on the right. |
| `ScatterChart` | `Scatter chart` `15889:27419` | Single (one series), Multi series (≤ 3 series), Bubble (`size` per point + `sizeLabel`); chart `size` `"sm"`/`"md"` (default)/`"lg"` = 198/278/358px; `showAxisLabels`. Packed bubble → `PackedBubbleChart`. | 8px dots with a 2px `bg-primary` ring; bubbles 72% opacity, 2px ring, ~22–40px. Horizontal dashed grid only. Axis names hidden by default like Figma (always in the hidden table); `showAxisLabels` shows them. Set axis `domain` (`[0, 20_000_000]`) and short `formatValue` (`20M`). Card legend markers `dot`. |
| `Heatmap` | `Heatmap` `15887:25863`, `_Chart heat cell` `15883:23967` | `type` `"matrix"`, `"calendar"`; `size`; `getLevel` (0–4) | `heat-1`…`4` and `heat-empty`; the scale reverses in Dark (light = high), as in Figma. Values only in tooltip and table. |
| `RadialChart` | `Radial chart` `15835:23381` | `type` `"progress-ring"`, `"rings"` (1–3), `"gauge"`; `size`; `centerValue`, `caption`, `showValueTag`, `minLabel`/`maxLabel` | Gray track, round caps, dashed inner guide. Value tag: `gauge` shows the value through `formatValue` (`4,3x`), `progress-ring` the percent (`72%`), `rings` none. Round percents to whole numbers with ``formatPercent={(r) => `${Math.round(r * 100)}%`}`` to match Figma (`72%`). |
| `RadarChart` | `Radar chart` `15833:24173` | `variant` `"area"` (Single / Multi series by series count), `"dots"`; 5, 6, or 8 axes; `size` | Alternating ring bands, hollow vertex dots at the outer corners (Figma `Vertex`), 8px series dots. Figma axis names: Reach, Engagement, Conversion, AOV, Retention, Content, Reviews, Repeat buyers. |
| `SankeyChart` | `Sankey diagram` `15899:27254` | `nodes`, `links`, `size` | Matches Figma; ribbons at `chart-flow-opacity`, 80% on hover. |
| `WaterfallChart` | `Waterfall chart` `15891:27791` | `data` with `kind` `"total"`/`"change"`, `size`, `showStartLine` | Matches Figma; signed change labels. |
| `FunnelChart` | `Funnel chart` `15894:27449` | `type` `"bars"`, `"columns"` (`highlightedStageId`), `"flow"`; `size`. For the Nesra Scale Affiliate "Conversion path" (columns): stage `header`, `valueLabel`, `level`, `selectable`; `selectedStageIds`, `cardHeight`, `showRates`. See [Funnel chart conversion path](#funnel-chart-conversion-path-affiliate). | Matches Figma, including `48,2K` and `65,6%` with the default locale. |

```tsx
<PieChart title="GMV share by channel" summary="…" data={top5} size="md" centerValue="Rp 84M" centerLabel="Total GMV" showLabels />
<ScatterChart title="Ad spend vs GMV" summary="…" series={[tiktok]} data={campaigns} size="md" /* showAxisLabels */
  xAxis={{ label: "Ad spend", domain: [0, 20_000_000], formatValue: (v) => `${v / 1e6}M` }}
  yAxis={{ label: "GMV", domain: [0, 80_000_000], formatValue: (v) => `${v / 1e6}M` }} />
<RadialChart title="ROAS" summary="…" type="gauge" max={6} caption="of 6x target" minLabel="0x" maxLabel="6x"
  showValueTag formatPercent={(r) => `${Math.round(r * 100)}%`} data={[{ id: "roas", label: "ROAS", value: 4.3 }]} />
```

Number format: every chart formats numbers in the `NesraI18nProvider` locale, `id-ID` without a provider, as in Figma: values `1.250.000`, percents `65,6%`, compact plot labels `48,2K` (K, M, B, T). Do not add `id-ID` formatters for that; pass a format prop only to add a unit or currency (`` formatValue={(v) => `Rp ${v.toLocaleString("id-ID")}`} ``). For English numbers: `<NesraI18nProvider locale="en-US">`. `useNesraLocale()` (from `@nesra/ui/i18n`) returns the locale. Dates keep their own `locale` props.

## Funnel chart conversion path (Affiliate)

Nesra Scale Affiliate draws a "Conversion path" on five pages: Overview, Performance Review, Affiliator Performance, Video Performance (A1 `8686:416722`, Comparison `8686:417632`), and Product Performance (B2 Activation `8690:985285`). It is `FunnelChart type="columns"` with a header and a checkbox in every column (design-system-nesra #363 to `stag`, #364 to `main`, ENG-1245, design DES-377). Lymo `Funnel chart` has neither, so they are opt-in props. A chart that passes none of them renders as before.

| Figma draws | Prop |
| --- | --- |
| Text at the top of a column (`CTR 3,01%`, `Avg 9.166 / video`, `90,4% of promoting`) instead of the rate | `header` on the stage |
| A 16px checkbox, 8px from the top and right of the column (`Selector`), picking the stages a trend chart plots | `selectedStageIds` + `onSelectedStageIdsChange` (controlled) or `defaultSelectedStageIds` |
| A column with no checkbox (Product Performance B3 `8690:990130`) | `selectable: false` on the stage |
| A unit under each value (`videos`, `views`, `clicks`, `orders`, `GMV`) | `valueLabel` on the stage |
| Compact `19,0M`, `570K`, `Rp 672,1M` per column | `formatCompactValue(value, stage)` and `formatValue(value, stage)` |
| Area heights that do not follow the numbers (views 19M beside videos 2.069) | `level` (0 to 1) on every stage |
| No rate lines between columns | `showRates={false}` (also removes `Conversion` and `From previous` from the tooltip and the hidden table) |
| A 226px card (252px plot) or 311px card (337px plot) | `cardHeight={226}` or `{311}` |

```tsx
<FunnelChart
  type="columns"
  title="Video conversion path"
  summary="Videos to GMV, Nov 1 - 25, 2026."
  cardHeight={226}
  showRates={false}
  formatCompactValue={(value, stage) => compact[stage.id](value)}
  data={[
    { id: "videos", label: "Total videos", value: 2069, valueLabel: "videos", level: 0.94, header: "740 creators" },
    { id: "views", label: "Video views", value: 18_964_299, valueLabel: "views", level: 0.75, header: "Avg 9.166 / video" },
    { id: "clicks", label: "Product clicks", value: 570_000, valueLabel: "clicks", level: 0.53, header: "CTR 3,01%" },
    { id: "orders", label: "Orders", value: 17_400, valueLabel: "orders", level: 0.47, header: "CTOR 3,06%" },
    { id: "gmv", label: "Video GMV", value: 672_100_000, valueLabel: "GMV", level: 0.43, header: "AOV Rp 38.571" },
  ]}
  selectedStageIds={plotted}
  onSelectedStageIdsChange={setPlotted}
/>
```

Rules:

- The page computes every header (CTR, CTOR, AOV, averages, shares). The chart never derives them, because the stages count different things.
- The checkbox is only a control. The page draws the selected stages in its trend chart and keeps `selectedStageIds` in the state that drives it. IDs that match no stage are ignored. Next IDs come back in funnel order.
- The brand frame around "Video views" in Figma is the Lymo Hover state (2px ring, tooltip beside it), not a selected state. Do not use `highlightedStageId` for "plotted".
- A column narrower than 160px (Comparison, 101.5px) moves the header 30px from the top, below the checkbox row, and starts the area 64px down. Keep headers short there (`9,2K / video`); they truncate at about 90px.
- Checkbox name is `Plot {label} in the chart` (i18n key of `NesraI18nProvider`). Tab reaches each checkbox; arrow keys explore stages only while the plot has focus.
- Not drawn: the loading skeleton of Figma A-N1 (it would change the default loading output).
- Docs: Components › Charts › Funnel Chart › Conversion path (complete copyable example). Storybook: `Affiliate · …` stories under Funnel Chart, Light and Dark.

### Funnel chart columns: stages without a value

Figma A-N10 `8686:666924` (Performance Review, Product card conversion path, "Metrik belum tersedia") has no card impressions and no product clicks in the API. Send `value: null` on any stage after the first (design-system-nesra #367 to `stag`, #368 to `main`, ENG-1245, DES-377). Never send `0` and print `-` yourself: the tooltip, the hidden data table, and screen readers would say 0. A chart without a `null` stage renders as before.

```tsx
<FunnelChart
  type="columns"
  title="Product card conversion path"
  summary="Affiliates to GMV, Nov 1 - 25, 2026. Card impressions and product clicks are not reported yet."
  cardHeight={226}
  showRates={false}
  formatCompactValue={(value, stage) => compact[stage.id](value)}
  selectedStageIds={plotted}
  onSelectedStageIdsChange={setPlotted}
  data={[
    { id: "affiliates", label: "Affiliates", value: 1218, valueLabel: "affiliates", level: 0.94, header: "Rp 89.314 / affiliate" },
    { id: "impressions", label: "Card impressions", value: null, valueLabel: "impressions", level: 0.75, header: "Not available yet" },
    { id: "clicks", label: "Product clicks", value: null, valueLabel: "clicks", level: 0.53, header: "CTR not available" },
    { id: "orders", label: "Orders", value: 3185, valueLabel: "orders", level: 0.47, header: "CTOR not available" },
    { id: "gmv", label: "Product Card GMV", value: 108_779_652, valueLabel: "GMV", level: 0.43, header: "AOV Rp 34.155" },
  ]}
/>
```

- Measured in Figma A-N10: five 198.2px columns 8px apart, 226px cards, value frame 38px at y 178, label 18px at y 234. A column without a value has the same shape, border, fill, and text colors as the others (header and value `text-primary`, unit `text-tertiary`). Only the value text changes to `-`.
- The shape comes from `level`: set it on every stage, with or without a value (0.94, 0.75, 0.53, 0.47, 0.43 in A-N10). A stage without `level` is drawn at 0.
- The value text is `missingLabel` (default `-`). The page writes the `header` ("Not available yet", "CTR not available", "CTOR not available"). A missing stage without a `header` draws nothing at the top. The stage after a missing one has no rate from the previous stage, so write its header too ("CTOR not available").
- The checkbox stays on a column without a value. Pass `selectable: false` when the stage has no series to plot.
- The default tooltip says "No value" (or the stage `missingReason`) for the value, and "No value" for both rates. Figma A-N10 draws a tooltip only for Affiliates. The hidden data table says "No value" for the value, the conversion, and the rate from the previous stage.
- `null` works for `type="columns"` and `type="bridge"`. `bars` and `flow` and the first stage throw an error.
- Docs: Funnel Chart › Conversion path › Stages without a value. Storybook: `Affiliate · product card path · …` stories, Light and Dark.

## Product Potential Map (Quadrant)

Figma `Chart widget/Correlation`, Chart=Quadrant (Default `16851:45965`, Hover `16855:46210`, Dark preview). Docs: Pattern Charts › Quadrant › Product Potential Map (full code, anatomy). Storybook: Quadrant Chart › `Figma` (+ `· Hover`, `· Dark`, `· Hover · Dark`) at the Figma size, 1099px card and 724px plot; `Default` and `RangeSliders` are the plot only.

```tsx
<ChartCard>
  <ChartCard.Header title="Product Potential Map" info="…" subtitle="Top 20 products by GMV. Product clicks vs CTOR, bubble size = GMV, dashed lines are the average"
    actions={<>
      <DropdownMenu>
        <DropdownMenu.Trigger render={<Button variant="outline" size="xs" />}><Globe aria-hidden="true" />{channel}<ChevronDown aria-hidden="true" /></DropdownMenu.Trigger>
        <DropdownMenu.Content align="end"><DropdownMenu.RadioGroup value={channel} onValueChange={setChannel}>{/* RadioItems */}</DropdownMenu.RadioGroup></DropdownMenu.Content>
      </DropdownMenu>
      <Switch size="sm" label="Show movement" checked={on} onCheckedChange={setOn} />
    </>} />
  <QuadrantChart title="Product Potential Map" summary="…" data={top20 /* { id, label, x, y, size, image } */} sizeLabel="GMV"
    formatSize={(v) => `Rp ${v.toLocaleString("id-ID")}`}
    xAxis={{ label: "Product clicks", domain: [0, 100_000], average: 36_111, averageLabel: "Avg clicks 36.111",
      formatTick: (v) => (v === 0 ? "0" : `${(v / 1000).toLocaleString("id-ID")}K`) }}
    yAxis={{ label: "CTOR", domain: [0, 4], average: 1.52, formatValue: (v) => `${v.toLocaleString("id-ID")}%` }}
    quadrants={{ topLeft: { name: "Potential", description: "Low clicks · High CTOR", color: "blue" },
      topRight: { name: "Winning", description: "High clicks · High CTOR", color: "success" },
      bottomLeft: { name: "Need attention", description: "Low clicks · Low CTOR", color: "error" },
      bottomRight: { name: "Emerging", description: "High clicks · Low CTOR", color: "warning" } }}
    rangeSliders />
</ChartCard>
```

Rules:
- The channel control is a Figma `Button` Outline Tiny (26px), not `Select` (smallest Select is 34px). The toggle is `Switch size="sm"` with `label`.
- Pass the zone `description`s with short axis names (`Low clicks · High CTOR`); the default uses the full axis label (`Low Product clicks · …`).
- The dashed lines are catalog averages in Figma (`36.111`, `1,52%`), not the mean of the 20 points: pass `average`. The X tag needs `averageLabel` (`Avg clicks …`, shorter than the axis label); the Y tag default `Avg CTOR 1,52%` already matches.
- Ticks vs values: `formatTick` writes the axis ticks only (`25K`); `formatValue` writes the tooltip, the average tag, and the hidden table, and the ticks when `formatTick` is not set. Leave X `formatValue` empty so the tooltip uses the locale default (`51.844`); give Y a `formatValue` only for the `%` unit.
- Bubbles: `image` per point (product photo; use your own images), `size` = GMV (24–56px by area), `label` = full product name. Names show under the bubble, 104px wide, two lines, cut with `…` automatically.
- Bubble names have the Figma outline built in: a 3px stroke outside the letters in `bg-primary` (white in Light, `#0A0A0A` in Dark), no shadow or background box. Do not add a `text-shadow` or a background behind names.
- Built-in layout per Figma: plot 724px tall, legend over the Y ticks, right zone labels 16px from the edge, tooltip 12px from the bubble with a Dot marker, sliders named `{axis} minimum` / `{axis} maximum`.
- The Figma card is 1099px wide; in narrow containers the plot squeezes and labels overlap. Give it the full width (the docs preview scrolls sideways).

Not supported yet (waiting on a decision; do not build ad hoc):
- **Show movement**: Figma has the toggle (pressed) but draws no movement in any state. `QuadrantChart` has no movement layer; the switch is state only.
- **Static Hover state**: no prop to show a hovered bubble without a pointer (Storybook `· Hover` hovers it in a `play`).

## Affiliate map (Quadrant)

Nesra Scale Affiliator Performance A1 `8685:562000`, A6 `8685:567884`, A-S6 `8690:980384` (Program TAP). It is the Product Potential Map `QuadrantChart` plus three opt-in props (design-system-nesra #369 to `stag`, #370 to `main`). Docs: Pattern Charts › Quadrant › Affiliate map (complete code). Storybook: Quadrant Chart › `Affiliate · Tier rings`, `Affiliate · Show in Affiliate Map`, `Affiliate · Keyboard focus` (+ `· Dark`).

Use a prop only for the need it names. A chart without them renders as before.

| Need | Prop | Figma |
| --- | --- | --- |
| One ring color per tier | `QuadrantChartPoint.ringColor` (`series-1` to `series-8`, default `series-1`) | A1: Top 10 `chart-series-1` (`#6366f1`), Top 25 `chart-series-2` (`#f97316`). The legend dots use the same two tokens. |
| Fade the affiliates that are not checked in the table | `QuadrantChartPoint.muted` (`boolean`, default `false`) | A6 `Show in Affiliate Map`: every unchecked `Point` frame is at 15% opacity, the name included. The checked ones stay at 100%. |
| Open an affiliate from its bubble | `QuadrantChart` `onPointClick` | Not drawn in Figma yet. The Nesra Scale drawer (lane B) opens from a table row. Nesra Scale 0.9 opens it from the bubble too. |

```tsx
const points = affiliates.map((a) => ({
  id: a.id, label: a.name, x: a.videosPosted, y: a.conversionRate, size: a.gmv, image: a.avatarUrl,
  ringColor: a.tier === "Top 10" ? ("series-1" as const) : ("series-2" as const),
  muted: checkedIds.length > 0 && !checkedIds.includes(a.id), // A6: fade the unchecked
}));

<ChartCard legend={<ChartLegend items={[
  { key: "t10", label: "Top 10", color: "series-1", marker: "dot" },
  { key: "t25", label: "Top 25", color: "series-2", marker: "dot" },
]} />}>
  <ChartCard.Header title="Videos posted vs conversion rate" subtitle="…" />
  <QuadrantChart title="…" summary="…" data={points} sizeLabel="GMV" plotHeight={480}
    xAxis={{ label: "Videos posted", domain: [0, 100], average: 20.5, averageLabel: "Median videos 20,5" }}
    yAxis={{ label: "Conversion rate", domain: [0, 12], average: 4.46, averageLabel: "Median CR 4,46%", formatValue: (v) => `${v}%` }}
    onPointClick={(point) => openAffiliate(point.id)} />
</ChartCard>
```

Rules:
- Build the tier legend yourself with `ChartLegend` and the same `series-N` colors. The chart draws no legend for rings. Do not carry the tier in ring color alone: keep it in the table.
- `muted` is not `tone="muted"`. `tone="muted"` draws every bubble's photo and ring at 50% and keeps the names (comparison period map). `muted` draws one bubble and its name at 15%. Do not combine them. Derive `muted` from the table selection in your own state, never with a CSS class or a `data-slot` selector.
- A muted bubble keeps its tooltip and its click. The tooltip is never dimmed.
- `onPointClick` turns every bubble into a `<button type="button">` named by `label`. It runs on click, and on Enter or Space with focus on the bubble. Focus shows the hover tooltip and halo, and a focus ring from the design system. Enter or Space on the plot itself, after the arrow keys picked an item, also calls it.
- Every bubble is one more tab stop when `onPointClick` is set. Draw the top N affiliates (A1 draws 20) or narrow the map with `rangeSliders`. The hidden data table still lists every point.
- Figma draws the Top 10 ring at 2px (a manual override on the instance) and Top 25 at 1.5px. The library keeps the Lymo 1.5px ring (2px on hover). Do not restyle it.
- Pass the Figma averages with `average` and `averageLabel` (`Median videos 20,5`, `Median CR 4,46%`). The quadrant names in A1 carry a count (`Efficient · 4`): pass them through `quadrants.*.name`.
- Keep the table row action as well: it is the only click Figma draws.

Not supported (do not build ad hoc; open question for Irfan):
- **A selectable quadrant** that filters the Affiliates table (Nesra Scale 0.9): no Figma frame draws it, so `QuadrantChart` has no prop for it.
- **Show movement**: Lymo has the toggle at `I16851:45966;15788:8275;15769:7286;16851:46258`. Nesra Scale A1, A2, A6, and A-S6 draw it off and no arrows anywhere. The chart has no movement layer.

## Not supported yet (do not promise; waiting on a decision)

- Figma `_Chart bar` State=Muted is `bg-quaternary` (gray), and Periods Bar highlight shows gray bars with one `series-1` bar. `highlightIndex` dims the other bars to 35% of their own color instead. Figma Hover does not dim the other bars; the library dims them to 35% on hover.
- Figma `_Chart bar` State=Muted's gray bars: see above. The `_Chart value tag` of State=Active is supported since design-system-nesra #328: see [Value tag on the active category](#value-tag-on-the-active-category).

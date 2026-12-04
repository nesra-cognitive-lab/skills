# Show values on charts (2.x)

Use this reference in a 2.x project when a chart card needs a "Show values" switch that prints the value on every bar, point or stack. It describes the pattern Nesra Scale (the `marketing` repo) uses on every reporting chart. The chart props come from `@nesra/ui` 2.x (design-system-nesra); the switch, the shortcut, the number formats and the label planner are app code in `apps/client/src/features/reporting/shared`, not package exports. Confirm the props in the installed package and in the Chart docs before writing them.

Needs a build with these design-system-nesra changes (all on `stag`, in 2.x once it is published):

| Change | What it adds | Commit |
| --- | --- | --- |
| #381 | `valueLabel` on `LineChart` | `0307ffcd` |
| #382 | Labels find their point by ID, so a zero-height bar no longer shifts the labels | `391b5359` |
| #383 | `totalLabel` on `BarChart` and `ComboChart` | `bbae2bd` |
| #384 | Labels on lines and stack totals survive being switched on later | `bb1ff5ef` |
| #392 | `valueLabelOrientation="vertical"` on `BarChart` and `ComboChart`: bar labels turned 90 degrees | open, not on `stag` yet |

`valueLabel` on `BarChart`, `AreaChart` and `ComboChart` is described in [Chart card variants](chart-card-variants.md#value-labels-on-every-point-valuelabel). Read that section first.

## What the package gives you

| Prop | On | What it draws |
| --- | --- | --- |
| `valueLabel={(point, key) => ReactNode}` | `BarChart`, `AreaChart`, `LineChart`, `ComboChart` | A label on every point of every visible series, 6px past a bar end or 6px above a line or area point. `key` is the series key. `undefined` draws nothing for that point or series. Stacked bars take no `valueLabel`. |
| `valueLabelOrientation="vertical"` | `BarChart`, `ComboChart` | Turns each bar's `valueLabel` 90 degrees: the text starts 6px above the bar end, reads from bottom to top and stays centered on its own bar. Default `"horizontal"`. Keep it while every label fits over its own bar, and turn the whole chart only when the labels do not fit or would run over a neighbouring bar or label; the chart does not decide this itself. Only bar labels turn: line and area labels, `totalLabel` and the labels of `orientation="horizontal"` bars do not. A turned label carries `data-orientation="vertical"`. |
| `totalLabel={(point) => ReactNode}` | `BarChart` (`stacked`), `ComboChart` (`type="stacked-bar-line"`) | The total above each vertical stack, in the same style as `valueLabel`. Segments are not labeled. `undefined` skips a stack. Not drawn on `stackedPercent` (every stack is 100%) or on horizontal bars. |

Facts from the chart code that matter when you build on them:

- `totalLabel` sums the visible series only. A hidden series (`hiddenSeries`) is left out of the total. The app chooses the number it prints, so it can print a total that is `null` while any part is unknown.
- While a `totalLabel` returns a label, the plot gets 12px more room above the stacks, so the total of a stack that reaches the top of the axis is not cut off.
- While `valueLabelOrientation="vertical"` draws labels, the plot gets room above it for the longest label: 6px plus about 7px per character (50px for `702,5K`). The chart keeps its height, so the plot is that much shorter. The app does not add headroom for turned labels.
- Labels are Text xs Regular `text-tertiary` with a 3px `bg-primary` halo.
- The chart never thins, formats or separates labels. That is the app's job (below).
- Pass `valueLabel` and `totalLabel` only while Show values is on. Without them the chart draws no labels and keeps its own hover value tag (`activeValueTag`).

## What the app builds

All of this lives in `apps/client/src/features/reporting/shared` and is reused by every page.

| Piece | File | Job |
| --- | --- | --- |
| `ShowValuesSwitch` | `components/chart-v2/show-values-switch.tsx` | The header switch (Nesra UI `Switch` `size="sm"`, label "Show values", tooltip with the `S` shortcut). Off by default, never disabled. |
| `useShowValuesState` | `hooks/use-show-values-state.ts` | The on/off state of one card, `false` at the start. |
| `ShowValuesGroup` | `components/chart-v2/show-values-group.tsx` | One switch for a chart drawn in two Comparison columns. |
| `useValueLabels` | `hooks/use-value-labels.ts` | Measures the plot, plans the labels, returns `plotRef`, `valueLabelProps` and `step`. |
| `useStackValueLabels` | `hooks/use-stack-value-labels.ts` | The same for stacked bars: returns `totalLabel` and, for a combo line, `valueLabel`. |
| `ValueLabelsNote` | `components/chart-v2/value-labels-note.tsx` | The "Showing every Nth value" line under a thinned plot. |
| `formatValueLabel`, `planValueLabels` | `lib/value-labels.ts` | The number formats and the label planner. |

### The switch and the `S` shortcut

- The switch is off by default, so a page loads without labels.
- `S` toggles Show values. The switch owns the shortcut for its card.
- `S` is ignored when the key goes to something that takes text or a choice: an `input`, `textarea`, `select`, `contenteditable`, and the roles `textbox`, `searchbox`, `combobox`, `listbox`, `menu`, `dialog`, `alertdialog`. It is also ignored with Ctrl, Cmd or Alt held, while the key repeats, during IME composition (`event.isComposing`), and when another handler already called `preventDefault`.
- A page with one chart card toggles it. With several, `S` toggles the card that holds the keyboard focus, else the card under the pointer, else the card most on screen.

### Comparison: one switch across both columns

Comparison renders one card twice. Both must toggle together, so the state lives above the cards. Two ways, both through `useShowValuesState`:

- The page owns the state and passes `showValues` and `onShowValuesChange` (Overview, Shop, Product, Ads, Affiliate: the trend controls already shared by both columns).
- The route wraps the columns in `ShowValuesGroup`, and each card passes the same group name, for example `useShowValuesState(undefined, "compare-brands")` (Competitor Mapping and Live charts).

A card with neither keeps its own state, for example the product drawer.

### Number formats

`formatValueLabel(value, unit)` writes the label from the series' own unit, with the app's Indonesian number format (`id`, compact notation, comma decimals):

| Unit | Example | Rule |
| --- | --- | --- |
| `currency` | `Rp 1,2 M`, `Rp 850 jt` | Compact Rupiah. `short` drops `Rp ` because the axis already says Rupiah. |
| `count` | `1,2 rb`, `42` | Compact number. |
| `multiple` | `2,84x` | Two decimals and `x`. |
| `percent` | `12,5%` | One decimal. The value is already in percent. |
| `decimal` | `3,1` | One decimal. |

A page with its own number format passes `format` on that series, and the label then reads like the page's axis and tooltip. Rank charts do this: a rank plots as `1 - rank` and prints `#3`.

Never format every series in one unit on a chart with two units, such as GMV (Rupiah) and ROI (`2,84x`): give each series its own `unit`.

### Thinning and the planner

`planValueLabels` decides which labels are drawn so they do not collide. `useValueLabels` calls it with the measured plot width.

- A label is as wide as its text. When the widest label is wider than its column, only every Nth column is labeled, with one extra column left free. The note under the plot then says "Showing every 3rd value" (`ValueLabelsNote`, translated through Lingui).
- A dense chart, and any chart with two or more series, first drops the `Rp ` prefix.
- The column with the tallest point is always labeled, so the peak is never thinned away.
- When series would put labels on top of each other in one column (their points are less than one label line, 16px, apart), only the higher one is labeled there. With several series (up to four SKUs on one axis) the highest label of each cluster stays.
- Heights are compared in pixels on each series' own axis, so two axes compare fairly. Pass each series' `domainMax`. Pass `domainMin` when the axis goes below zero or is a ranking: without it the planner assumes the axis starts at 0.
- Pass `paired` for every bar chart, with one series or several. With several series the labels also sit side by side, so the planner asks for more room.
- `ValueLabelsNote` takes `reserve` so two Comparison cards keep the same height while the note is empty.

### Bar charts: horizontal labels while they fit, vertical when they do not fit or clash

Decided on 4 Dec 2026 in two steps. First, after a report that "some values do not appear" (a day chart of 30 days labeled only every 4th day, and the horizontal label of the shorter bar ran over the bar next to it), dense bar charts got a vertical label on every bar. Then the rule became tiered: keep the normal horizontal labels while they fit and do not clash, and turn vertical only when they do not fit or clash.

The planner picks one of three results for a bar chart (`paired: true`). The result is for the whole chart: one chart never mixes horizontal and vertical labels.

| Case | Result | `plan.vertical` | `step` |
| --- | --- | --- | --- |
| Horizontal labels fit on every column and none clashes (one series by Week or Month, a short Day range, several series whose labels are no wider than their bars) | Horizontal label on every bar of every series | `false` | `1` |
| Horizontal labels do not fit on every column, or at least one clashes, and each bar has at least 12px from its center to the next bar's center | Vertical label on every bar of every series. No column is skipped and no label of a pair is hidden. | `true` | `1` |
| The same, but the bars are closer than 12px | Horizontal labels on every Nth column, with the "Showing every Nth value" note. A label that would run over a taller bar is hidden, and of two labels less than one label line apart only the higher one stays. | `false` | `N` (or `1` when only a clash caused it) |

A label clashes in one of two ways:

- **It runs over a taller bar.** The label is wider than its own bar, reaches a bar next to it (in the same column or the next one), and that bar ends more than 6px higher. The planner allows 1px of overlap.
- **It runs into the label next to it.** Two bars of one column end less than one label line (16px) apart, and their two labels together are wider than the distance between the two bar centers.

The planner estimates the bars the same way the charts draw them:

| Series in the chart | Bar width | Bar center to bar center |
| --- | --- | --- |
| One (`BarChart`) | 80% of the column, at most 40px | The column width |
| Two (`ComboChart` `bar-bar`) | `(column width x 0.68 - 2) / 2`, at most 24px | Bar width + 2px |
| Three or more (`BarChart`) | `(column width x 0.8 - 4 x (series - 1)) / series`, at most 40px | Bar width + 4px |

- A label is about 6.2px per character. With two series the bars are at most 24px wide and 2px apart, so a label of five characters (`19,3M`, about 31px) next to a taller bar is already a clash. Total GMV with Total Cost therefore usually turns vertical in Week and Month too, while one series by Week or Month stays horizontal.
- Two series of 30 days fit vertical labels from a plot of about 970px.
- `useValueLabels` adds `valueLabelOrientation: "vertical"` to `valueLabelProps` when the plan is vertical. Spread `valueLabelProps` into the chart as before; there is nothing else to pass.
- `step` is `1` for a vertical plan, so `ValueLabelsNote` shows nothing.
- When every label fits and none clashes, every bar of every series is labeled, also two bars that end less than one label line apart: each label sits over its own bar.
- Line and area charts never turn their labels. They keep thinning, and of two labels less than one label line apart only the higher one stays (`paired` is `false` for them).
- The `Rp ` prefix is dropped in a vertical plan, as in every dense chart and every chart with two series.
- A `null` value and a zero-height bar still get no label.
- Stacked charts are not part of this: `totalLabel` stays horizontal and thinned.

### Stacked charts

- Use `useStackValueLabels`. The total above each stack is `totalLabel`. A combo's line keeps its own `valueLabel` (the margin line on Cost trend prints percents).
- The total is planned as one series on the bar axis (`total.domainMax`). A line gets its own axis (`domainMax`, `domainMin`).
- Segments get no labels.
- Share (100%) mode hides the switch, because every stack totals 100%. Sub-channel trend renders the switch only in Value mode and turns labels off in Share.

### Edge cases

- A bar of zero height gets no label (Recharts does not draw it). A day without data shows no bar and no label, and the other labels stay on their own bars.
- A `null` value gets no label.
- With labels on, skip `activeValueTag`; the tooltip still shows the full value.

## How to add Show values to a new chart

1. Check the page is already on 2.x inside a `NesraScope` (see [Incremental adoption](incremental-adoption.md)). A page still on 0.9 cannot get Show values until its folder migrates: the chart and the switch must be 2.x components (`@nesra/ui-v2` while both releases are installed), and the Show values pieces are 2.x code.
2. Put the card's state in `useShowValuesState`. For a chart drawn twice in Comparison, give it the page's controlled state or a group name under `ShowValuesGroup`.
3. Put `ShowValuesSwitch` in the card header next to the period or chart-type control.
4. Call `useValueLabels` (or `useStackValueLabels` for stacked bars) with `enabled`, the chart `data`, and one `series` entry per plotted series: `key`, `unit` (or `format`), `domainMax`, and `domainMin` when the axis goes below zero.
5. Attach the returned `plotRef` to the element around the chart and spread `valueLabelProps` into the chart.
6. Render `ValueLabelsNote` with the returned `step` under the plot.
7. When the chart has a Share (100%) mode, do not render the switch in it.
8. Check the highest label is not clipped, with a `valueDomain` that gives headroom (see below).
9. Add a test: off by default, labels on when switched on, `S` toggles, and Comparison toggles both columns. Update the feature map of the verification skill that covers the page.

## Pitfalls found

- **Labels drift one bar to the right after a zero bar.** Recharts gives each label an `index` that counts only the bars it drew. The chart now reads the point ID from each label's `dataKey` and falls back to the index. Use a build with design-system-nesra #382 (`391b5359` or later). Do not map labels by index in the app.
- **Line labels never appeared.** Switching `valueLabel` on after the chart had drawn left the labels off on lines and areas in about half of the runs. The chart now mounts the line or area again when its labels turn on or off. Use a build with #384 (`bb1ff5ef` or later). If labels still go missing on a line, check the vendored build before changing the app.
- **Stack totals or combo line labels lost when `totalLabel` is switched on later.** Fixed in the same #384: the hidden line that carries the total mounts with every vertical stack.
- **The top label is clipped on rank charts.** A rank plots as `1 - rank`, so #1 sits on the top edge and its label is cut off. While Show values is on, give the chart one rank of headroom: `valueDomain={[Math.floor(Math.min(0, ...plotted)), 1]}`, and print no tick text on the extra row. Any chart whose highest point touches the top of the axis needs the same (a `"nice"` or fixed `valueDomain` above the highest value).
- **Rank and growth charts thin the wrong labels.** The planner assumes the axis starts at 0. Pass `domainMin` for an axis that goes below zero or is a ranking.
- **Every bar has a horizontal label and they all overlap.** The app passes `valueLabelOrientation="vertical"` but the vendored `@nesra/ui` is older than design-system-nesra #392, so the chart ignores the prop and draws every label level. Vendor a build that has #392 before shipping the planner's vertical plan.
- **A hook after an early return.** `useValueLabels` is a hook. Call it before a card's empty or loading `return`, or the hook order changes between renders.
- **Two units on one chart.** Format each series from its own unit, and compare heights per axis.

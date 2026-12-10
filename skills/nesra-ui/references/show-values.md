# Show values on charts (2.x)

Use this reference in a 2.x project when a chart card needs a "Show values" switch that prints the value on every bar, point or stack. It describes the pattern Nesra Scale (the `marketing` repo) uses on every reporting chart. The chart props come from `@nesra/ui` 2.x (design-system-nesra); the switch, the shortcut, the number formats and the label planner are app code in `apps/client/src/features/reporting/shared`, not package exports. Confirm the props in the installed package and in the Chart docs before writing them.

Needs a build with these design-system-nesra changes (all on `stag`, in 2.x once it is published):

| Change | What it adds | Commit |
| --- | --- | --- |
| #381 | `valueLabel` on `LineChart` | `0307ffcd` |
| #382 | Labels find their point by ID, so a zero-height bar no longer shifts the labels | `391b5359` |
| #383 | `totalLabel` on `BarChart` and `ComboChart` | `bbae2bd` |
| #384 | Labels on lines and stack totals survive being switched on later | `bb1ff5ef` |
| #392 | `valueLabelOrientation="vertical"` on `BarChart` and `ComboChart`: bar labels turned 90 degrees | merged to `stag` as `21e3698c` |

`valueLabel` on `BarChart`, `AreaChart` and `ComboChart` is described in [Chart card variants](chart-card-variants.md#value-labels-on-every-point-valuelabel). Read that section first.

## What the package gives you

| Prop | On | What it draws |
| --- | --- | --- |
| `valueLabel={(point, key) => ReactNode}` | `BarChart`, `AreaChart`, `LineChart`, `ComboChart` | A label on every point of every visible series, 6px past a bar end or 6px above a line or area point. `key` is the series key. `undefined` draws nothing for that point or series. Stacked bars take no `valueLabel`. |
| `valueLabelOrientation="vertical"` | `BarChart`, `ComboChart` | Turns each bar's `valueLabel` 90 degrees: the text starts 6px above the bar end, reads from bottom to top and stays centered on its own bar. Default `"horizontal"`. Keep it while the widest label fits its column, and turn the whole chart only when the labels no longer fit; the chart does not decide this itself. Only bar labels turn: line and area labels, `totalLabel` and the labels of `orientation="horizontal"` bars do not. A turned label carries `data-orientation="vertical"`. |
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

### Bar charts: horizontal labels while they fit, vertical only when they no longer fit

Decided on 4 Dec 2026 in three steps. First, after a report that "some values do not appear" (a day chart of 30 days labeled only every 4th day), dense bar charts got a vertical label on every bar. Then the rule became tiered: horizontal first, vertical only when full. Last, a simulation of 3 to 30 days set the line: vertical only for two KPIs at 20 days (40 bars) and 30 days (60 bars); everything else in the simulation stays horizontal, one KPI over 30 days included.

The planner picks one of three results for a bar chart (`paired: true`). The result is for the whole chart: one chart never mixes horizontal and vertical labels.

| Case | Result | `plan.vertical` | `step` |
| --- | --- | --- | --- |
| The widest label fits the column | Horizontal label on every bar of every series, also when two bars of a column end close together | `false` | `1` |
| It does not fit, and each bar has at least 12px from its center to the next bar's center | Vertical label on every bar of every series. No column is skipped and no label of a pair is hidden. | `true` | `1` |
| It does not fit, and the bars are closer than 12px (a year by Week, a narrow Comparison column) | Vertical labels placed tallest first. A bar gets its own label unless it would run into a label already placed (bar centers less than 10px apart and the two texts overlapping in height). A bar without room joins the label of a bar of its own column, and that shared label writes every value it carries (see "Shared labels" below). Empty and zero columns take no room. The plan sets `fitted` only when a value still has no room at all, and `ValueLabelsNote fitted` then reads "Showing the values that fit". | `true` | `1` |

- "Fits the column" for a bar chart: the widest label (about 6.2px per character, `Rp ` dropped first) plus 2px, plus 26px when there are several series, is at most the column width. Area charts keep 8px instead of 2px.
- At a 1440px window (a plot of about 1,040px): one KPI stays horizontal through 30 days; two KPIs stay horizontal through 14 days and are vertical at 20 and 30 days. Longer labels or a narrower card move the line earlier.
- In the horizontal result a label a little wider than its 24px bar can touch the bar next to it (`19,4M` beside a taller Total GMV bar). This was seen in the simulation and accepted.
- The 12px check uses the bars as the charts draw them: one series is the column width; two series (`ComboChart` `bar-bar`) are `(column width x 0.68 - 2) / 2`, at most 24px, plus 2px; three or more are `(column width x 0.8 - 4 x (series - 1)) / series`, at most 40px, plus 4px.
- `useValueLabels` adds `valueLabelOrientation: "vertical"` to `valueLabelProps` when the plan is vertical. Spread `valueLabelProps` into the chart as before; there is nothing else to pass.
- `step` is `1` for a vertical plan, so `ValueLabelsNote` shows nothing.
- Pass both `step` and `fitted` from `useValueLabels` to `ValueLabelsNote`. Bar charts never skip columns any more (marketing #1858): before, a year by Week with values only in the last weeks labeled one bar, because every Nth column was counted over the empty weeks too. Since marketing #1866 `fitted` is rare: two bars of one column share a label instead of one losing it.
- Line and area charts never turn their labels. They keep thinning, and of two labels less than one label line apart only the higher one stays (`paired` is `false` for them).

### Shared labels: two bars of one column that have no room for two labels

Decided on 6 Dec 2026 (marketing #1866), after a report that Show values "does not appear" on a year by Week with Total GMV and Total Orders: four weeks had values, and each week showed the value of only one of its two bars. The two bars of a week sat 7px apart and a vertical label needs 10px, so the planner kept the taller bar's label and dropped the other one. A reader cannot tell a dropped label from a missing value, so a value is now dropped only as the last resort.

- When a bar has no room for its own label, it joins the label of a bar of the same column. The shared label sits on that bar (the host, usually the taller one) and writes the values in series order, each after a small square in its series' color: `■28,9M ■85` for Total GMV and Total Orders. The squares match the legend markers, so the reader knows which value belongs to which bar.
- A bar that the next column blocks can join a shorter bar of its own column that is labeled later. The values still read in series order.
- A shared label always carries two values. It takes a third or a fourth (Compare SKUs plots up to four) only while the whole text stays within 16 characters, counting one character for each square and one for each space. Longer labels would take too much of the plot, because the chart reserves room above the plot for the longest vertical label.
- The planner measures bar heights on the plot that is left under the longest label: 254px minus the reserved room (6px + 7px per character + 2px), at the card's 280px frame. Shared labels are longer, so the plot is shorter, and labels that cleared each other on the full plot may not clear on the shorter one. The planner places the labels again until the room it assumed covers the longest label it drew.
- `plan.visible(key, id)` is `true` only for the host. `plan.labelKeys(key, id)` lists the series the host's label writes, in series order; it is `[key]` for a bar with its own label.
- `plan.fitted` is `true` only when a value is in no label at all. That takes columns closer than about 10px (60 bars in a 500px plot), where even one label per column does not fit.
- Pass each series' chart color to `useValueLabels` as `color` (`"series-1"`, `"series-2"`, the same value the chart and the legend get). Without it the square is drawn in the label's own text color and no longer tells the series apart.
- `useValueLabels` builds the shared label itself. `valueLabel` returns the squares and values as `<tspan>`s inside the chart's own `<text>`, which the chart supports ("Return `<tspan>`s to style parts"), so no design-system change was needed:

```tsx
<tspan data-slot="value-label-marker" fill="var(--nesra-chart-series-1)" fontSize={8} dy={-0.5}>■</tspan>
<tspan dx={2} dy={0.5}>28,9M</tspan>
{" "}
<tspan data-slot="value-label-marker" fill="var(--nesra-chart-series-2)" fontSize={8} dy={-0.5}>■</tspan>
<tspan dx={2} dy={0.5}>85</tspan>
```

- The square is the character `■` (U+25A0) at 8px, filled with `var(--nesra-chart-<color>)`. `dy={-0.5}` on the square and `dy={0.5}` on the value keep both centered on the bar, because a smaller glyph sits a little off the 12px text's center line. `dx={2}` is the gap between the square and its value.
- The chart counts the characters of the returned text to reserve room above the plot, so keep the label as plain characters and `<tspan>`s. Do not draw the marker with an SVG shape or an image: the chart would not count it.
- Do not write the shared label by hand in a page. Call `useValueLabels` with `paired: true` and `color` on each series, and spread `valueLabelProps` into the chart.

How to check it: on Affiliate Overview pick Jan 1 to today, Week, Bar, tick Total GMV and Total Orders and switch Show values on. Every week with values has either one label per bar or one label with two `value-label-marker` squares, and no "Showing the values that fit" line.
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

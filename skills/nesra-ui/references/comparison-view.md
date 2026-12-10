# Comparison view: period columns, scroll in step, date menu note, translated chart labels

Use this reference in a 2.x project when a report page puts a current period next to a comparison period (Nesra Scale "Comparison columns"), keeps two scrolling regions in step, tells people how fresh the data is inside the date range menu, or translates the words in a proportion bar tooltip. Docs pages: `components/comparison-column`, `components/kpi`, `components/date-picker` (section "Footer note"), `components/pattern-charts`. Confirm the props in the installed package before writing them.

## Which part for which need

| Need | Use |
| --- | --- |
| One period column with a period marker, title, and date range over that period's cards | `ComparisonColumn` (`@nesra/ui/comparison-column`) |
| A scrolling row of KPIs in each column that scrolls together | `KpiGroup layout="scroll"` with `viewportRef` |
| A wide table in each column that scrolls together | `HorizontalScroll` (`@nesra/ui/metric`) with `viewportRef` |
| A note in the date range menu, such as how fresh the data is | `DatePicker mode="range"` with `footerNote` |
| The tooltip and data table words of a `ProportionBarChart` in the page language | `valueLabel`, `changeLabel`, and `shareLabel` |

## ComparisonColumn

`ComparisonColumn` is the Nesra Scale `Comparison columns` frame: a `Column header` with a period marker, the title, and the date range, over a body that stacks the period's cards. A current and a comparison column sit side by side, 16px apart.

```tsx
import { ComparisonColumn } from "@nesra/ui/comparison-column";

<div className="grid items-start gap-4 lg:grid-cols-2">
  <ComparisonColumn period="current" range="Nov 1 - 13, 2026">
    {currentCards}
  </ComparisonColumn>
  <ComparisonColumn period="comparison" range="Oct 1 - 13, 2026">
    {comparisonCards}
  </ComparisonColumn>
</div>;
```

- `period` (`"current"` or `"comparison"`) and `range` are required. `period="current"` is the spotlight look: a Spectrum border, header fill, and body wash, with the marker in the spectrum hues. `period="comparison"` is the neutral look: `border-secondary`, a `bg-secondary` header, `bg-tertiary` body, and a neutral marker with `text-tertiary` text. Do not mix the two by passing classes.
- `title` defaults to `Current period` or `Comparison period`. Pass a translated `title` on a translated screen. `range` is a `ReactNode`, shown right-aligned. Format the dates in the application.
- The title is an `h2`. `headingAs` (`h2` to `h6`) changes the element to fit the page outline. The column is a `section` named by its title and range. The marker is decorative.
- `children` are the period's cards, stacked 8px apart. Native `section` props except `title` are forwarded and `ref` reaches the `section`.
- The column does not restyle its cards. In the Figma screens a `KpiGroup` in the current column has a `border-brand_subtle` border and one in the comparison column keeps `border-secondary`. Pass that border to the card yourself (`className="border-nesra-border-brand_subtle"` for the current one).
- Colors follow Light and Dark. Do not hard-code the Spectrum fills.
- Use `items-start` on the grid so the two columns do not stretch to the taller one, unless you want equal heights.

## Keeping two regions in step: `viewportRef`

`HorizontalScroll` and `KpiGroup layout="scroll"` take an opt-in `viewportRef`: a `Ref<HTMLElement>` to the element that scrolls (the `section` that scrolls). Without it the DS keeps no reference, so an app that wants the current and comparison columns to scroll together has no way to read or set the position.

The DS does not sync the regions. It hands you the element. The application listens to `scroll` on each and copies `scrollLeft` to the other. Writing the same position again fires no scroll event, so the loop settles when both match:

```tsx
const currentRef = useRef<HTMLElement>(null);
const comparisonRef = useRef<HTMLElement>(null);

useEffect(() => {
  const current = currentRef.current;
  const comparison = comparisonRef.current;
  if (!current || !comparison) return;
  const follow = (from: HTMLElement, to: HTMLElement) => () => {
    if (to.scrollLeft !== from.scrollLeft) to.scrollLeft = from.scrollLeft;
  };
  const onCurrent = follow(current, comparison);
  const onComparison = follow(comparison, current);
  current.addEventListener("scroll", onCurrent, { passive: true });
  comparison.addEventListener("scroll", onComparison, { passive: true });
  return () => {
    current.removeEventListener("scroll", onCurrent);
    comparison.removeEventListener("scroll", onComparison);
  };
}, []);

<ComparisonColumn period="current" range={currentRange}>
  <KpiGroup layout="scroll" viewportRef={currentRef}>{currentKpis}</KpiGroup>
</ComparisonColumn>
<ComparisonColumn period="comparison" range={comparisonRange}>
  <KpiGroup layout="scroll" viewportRef={comparisonRef}>{comparisonKpis}</KpiGroup>
</ComparisonColumn>
```

- `KpiGroup` uses `viewportRef` only with `layout="scroll"`. In `HorizontalScroll`, the ref is the keyboard-focusable `section` that scrolls, not the outer frame.
- The regions must have the same scroll width for the sync to line up. Give each KPI in a `scroll` group a fixed width, and use the same column widths in both tables.
- Add `viewportRef` only when two regions must stay in step. A single scrolling region does not need it.

## DatePicker `footerNote`

`footerNote` on `DatePicker mode="range"` adds a note to the menu's bottom panel, such as `Data through Nov 22, 2026 · Settled through Nov 15` (Figma Nesra Scale TikTok Shop A3, `8130:59474`). Use it to say how fresh the data is, instead of an extra banner or a helper text outside the picker.

```tsx
<DatePicker
  mode="range"
  label="Date range"
  presentation="trigger"
  timeZone="Asia/Jakarta"
  value={range}
  onApply={(next) => next && setRange(next)}
  footerNote="Data through Nov 22, 2026 · Settled through Nov 15"
/>
```

- The note is Text xs Regular in `text-quaternary`. It is a `ReactNode`, so keep it to one short line of text.
- On the two-month menu it takes the place of the two date inputs, top-aligned and filling the space left of Cancel and Apply. With `showTime` the inputs stay and the note follows them. On the one-month menu it sits above Cancel and Apply.
- It is range mode only, and calendar presentation (no bottom panel) shows no note. Without `footerNote` the panel is unchanged.
- It is a note, not a rule. Limiting the range stays with `maxRangeDays`, and the last selectable day with `maxDate`. The note does not disable anything.
- Translate the note and format its dates in the application. For the date rules of presets, see [Component and token decisions](component-and-token-decisions.md).

## ProportionBarChart labels: `valueLabel`, `changeLabel`, `shareLabel`

`ProportionBarChart` names its three measures in the hover tooltip and in the hidden data table (the columns are `Part`, the value, the share, and the change):

| Prop | Default | Names |
| --- | --- | --- |
| `valueLabel` | `Value` | The measure, such as `GMV` |
| `shareLabel` | `Share` | Each part's share of the whole |
| `changeLabel` | `Change` | The change, such as `vs last month` |

A translated screen passes all three, because the defaults are English words that show on hover. `shareLabel` was added so the "Share" word can be translated like the other two. Charts that omit it render as before.

`shareLabel` on an `AiDriver` item (`AiExplanationPopover`, `AiDriverBreakdown`) is a different prop: it is the visible share text of one driver, defaulting to a localized `{share}% of change`. Do not confuse the two.

## Pitfalls

- A `ComparisonColumn` does not fetch or compute anything. It lays out the cards you pass.
- Do not set `viewportRef` on `KpiGroup` with a layout other than `scroll`.
- Do not mirror `scrollLeft` from a `scroll` handler that also writes to a state setter on every event: copy the position directly, as above.
- Do not put the data-freshness text in `DatePicker label` or `triggerLabel`. Those name the field and the trigger.

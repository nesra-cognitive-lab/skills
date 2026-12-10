# Table column menu, grouped rows, cell shade, and cell hover cards in 2.x

Use this reference in a 2.x project when a table needs a menu on a column header (sort, filter, group, pin, hide), rows grouped under a header row, cells shaded by value, a date range or invalid-state filter, or a hover card with a breakdown on a cell. These parts draw the Nesra Scale TikTok Products and TikTok Shop tables. Docs pages: `components/table` (section "Column menu, grouped rows, and cell shade") and `components/tooltip` (section "Chart tooltip card"). Confirm the props in the installed package before writing them.

The application owns sorting, grouping, filtering, pinning, and the heat levels. The parts only draw them. Do not rebuild a column menu with a `DropdownMenu` placed beside the header text, a group header with a `colSpan` row you style yourself, or a heat map with `bg-*` classes.

## Which part for which need

| Need | Use |
| --- | --- |
| A menu on a column header | `Table.Head` `menu={<Table.HeadMenu label="…">…</Table.HeadMenu>}` with `DropdownMenu` items as children |
| A long header label that must stay on one line while a header menu exists | `Table.Head menuPlacement="overlay"` |
| A header label that wraps to two lines | `Table.Header lines={2}`, and a `\n` in a string label to choose the break |
| A leading icon or a series dot in a header | `Table.Head icon` (16px) or `Table.Head dot` (`1` to `8`), with `dotTone="light"` for a 40% dot |
| Rows grouped under a header row | One `Table.Body` per group, each starting with `Table.GroupRow` |
| Cells shaded by value, with a legend | `Table.Cell heat` (`1` to `4`) and `Table.HeatScale` |
| One selected column (every cell of it) | `Table.Cell selected`, see [Component and token decisions](component-and-token-decisions.md) |
| A date range filter in the filter row | `Table.FilterCell type="date"` with `onDateRangeSelect` |
| A reason shown for an invalid filter | `Table.FilterCell invalid` with `invalidMessage` |
| A hover card with a per-series breakdown on a cell | `Tooltip variant="card"` with `ChartTooltipCard` |
| A table wider than its card, with pinned columns | `HorizontalScroll insetStart="auto"` around the `Table`, see [Component and token decisions](component-and-token-decisions.md) |

## Column menu

```tsx
import { DropdownMenu } from "@nesra/ui/dropdown-menu";
import { Table } from "@nesra/ui/table";

<Table density="standard" rows="2-lines">
  <caption className="sr-only">Products</caption>
  <Table.Header>
    <Table.Row>
      <Table.Head scope="col">Product</Table.Head>
      <Table.Head
        alignment="end"
        aria-sort={sort === "none" ? undefined : sort}
        menu={
          <Table.HeadMenu label="Total GMV column menu" surface="frame">
            <DropdownMenu.Item onClick={() => setSort("ascending")}>Sort ascending</DropdownMenu.Item>
            <DropdownMenu.Item onClick={() => setSort("descending")}>Sort descending</DropdownMenu.Item>
            <DropdownMenu.Separator />
            <DropdownMenu.Item>Hide column</DropdownMenu.Item>
          </Table.HeadMenu>
        }
        scope="col"
      >
        <Table.SortButton direction={sort} onClick={toggleSort}>
          Total GMV
        </Table.SortButton>
      </Table.Head>
    </Table.Row>
  </Table.Header>
</Table>;
```

- `Table.HeadMenu` renders the 20px menu button and a `DropdownMenu` of its `children`. `label` is required and names the button, such as `Total GMV column menu`. Include the column name so each button is distinct for assistive technology.
- Children are `DropdownMenu.Item`, `DropdownMenu.Separator`, and the other `DropdownMenu` parts. The menu opens 4px under the header cell, aligned to the cell's side. `align` overrides the side. `open` and `onOpenChange` control it. `contentClassName` styles the popup.
- `surface="menu"` (default) uses the library menu. `surface="frame"` draws the Products screen's Column menu frame: `radius-sm`, a 1px `border-secondary` border, and no shadow. Use `frame` only for the Nesra Scale Products screen. Everywhere else keep the default.
- The button is hidden until the header cell is hovered or the button has keyboard focus, and it always shows on touch screens. It sits at the end of a start-aligned cell and 8px before an end-aligned label. While its menu is open the button is `bg-quaternary` and the label is `text-tertiary`.
- The menu is only the control. Setting `aria-sort`, applying the sort, and keeping the `Table.SortButton` in step stay with the application, as in the example above.

### Keep long labels on one line: `menuPlacement="overlay"`

By default the hidden button and its 8px gap still take 28px of the header cell, so a label such as "REFUND & CANCEL" in a 140px column wraps. `menuPlacement="overlay"` lays the button over the cell: the label uses the full width, and on hover, focus, or open the button appears where Figma draws it. When the label leaves less room, the button moves up to 8px into the cell padding and covers the label's edge on the `bg-secondary` header. Touch screens keep the button in the row. Use `overlay` on narrow columns with long uppercase labels. Do not shrink the label with a class instead.

### Header icon, dot, and two lines

- `icon` is a decorative 16px `icon-quaternary` glyph 8px before the label.
- `dot` is `1` to `8` for `chart-series-1` to `-8`, an 8px dot 8px before the label, so a header can match a chart series. `dotTone="light"` draws it at 40%, as the TikTok Shop tables mark the Self sub-channels.
- `Table.Header lines={2}` gives header cells the 2-lines row height (56px at `standard`) and long labels wrap. A `\n` in a string label breaks where you want it (`"Affiliate\nproduct card"`), so the cell hugs its longest line.

## Grouped rows

```tsx
{segments.map((segment) => (
  <Table.Body key={segment} density="comfortable">
    <Table.GroupRow
      columns={2}
      padding="xl"
      count={`${rows.length} products`}
      name={<Badge color="gray" dot size="sm" type="pill-color">{segment.toUpperCase()}</Badge>}
    />
    {rows.map((row) => (
      <Table.Row key={row.id}>
        <Table.TextCell supportingText={`ID ${row.id}`}>{row.name}</Table.TextCell>
        <Table.NumberCell>{formatRupiah(row.gmv)}</Table.NumberCell>
      </Table.Row>
    ))}
  </Table.Body>
))}
```

- `Table.GroupRow` is a 40px `bg-secondary` row with one `<th scope="rowgroup">` spanning `columns` (required: the number of columns). It shows `icon`, `name` (required, text or a node such as a `Badge`), and `count`, like `Table.ListGroupHeader`. The name stays in view while the table scrolls sideways.
- Put each group in its own `Table.Body`, with its rows after the `GroupRow`.
- Side padding is 20px (`padding="2xl"`, default), or 16px with `padding="xl"`, which is the Products table.
- `Table.Body density` changes only that body's data rows. The Products table uses `density="comfortable"` (64px rows) in the bodies under a `standard` (40px) header. `density="standard"` on `Table` gives a 40px header and 1-line rows (56px for 2-lines rows).

## Cell shade and the legend

- `Table.Cell heat` is `1` to `4` and fills the cell with `utility-brand-50`, `-100`, `-200`, or `-300`. `0` leaves it unshaded. Every Type cell (`NumberCell`, `TextCell`, and the rest) accepts it. A `heat` level wins over `selected`.
- `Table.HeatScale` is the matching legend: "lower", four swatches, and "higher". Override the words with `lowLabel` and `highLabel`. Place it above or beside the table.
- Work out the level in the application, for example by splitting a column's range into four steps, per column. The table does not compute it.
- Heat is color only. Keep the numbers visible in the cell. Do not use heat as the only carrier of a status.

## Filter row: date range and invalid message

- A `date` filter cell shows a calendar icon. Pass `onDateSelect` for a single day, or `onDateRangeSelect` for a range: the second day calls it with `{ start, end }` (ISO days) and closes the calendar. `calendarRangeValue` is the selected range. `calendarMinDate` and `calendarMaxDate` keep the pick inside a period, in both modes. The cell does not change its own text, so build the `value` from the range, and clear the range when the text is cleared.
- `invalidMessage` on a `text`, `number`, or `date` filter explains `invalid`, such as "Use numbers only, for example > 50000000". While the cell is invalid, a one-line Tooltip shows it 6px under the cell on hover and while focus stays in the cell, and the input reads it as its description. Set `invalid` from the application's parse of the value.
- Use `layout="fixed"` with a `<colgroup>` when column widths must not change as the filter row opens.

## Cell hover card: `Tooltip variant="card"` and `ChartTooltipCard`

`ChartTooltipCard` (from `@nesra/ui/tooltip`) is the Figma Chart tooltip: a header, one row per series with a marker, label, and right-aligned value, and an optional Total row under a divider. Use it for a cell's breakdown, such as GMV by sub-channel. Charts already show it on hover, so do not rebuild it for a chart.

```tsx
import { ChartTooltipCard, Tooltip } from "@nesra/ui/tooltip";

<Tooltip
  align="start"
  content={
    <ChartTooltipCard
      header="Nov 11, 2026 | GMV by sub-channel"
      rows={[
        { label: "Affiliate · LIVE", value: "Rp 23.244.135", color: "series-2" },
        { label: "Self · LIVE", value: "Rp 7.229.747", color: "series-2", muted: true },
      ]}
      total={{ label: "Total", value: "Rp 30.473.882" }}
    />
  }
  render={<span tabIndex={0} />}
  side="bottom"
  variant="card"
>
  Rp 30.473.882
</Tooltip>;
```

- `variant="card"` drops the bubble surface, padding, and 320px width limit, so `content` draws its own surface. Without it the card is drawn inside the default bubble.
- `ChartTooltipCard` takes `header`, `rows` (required), and `total`. A row has `label` and `value` (required), `color` (a chart color such as `"series-2"`; omit for no marker), `marker` (`"dot"` default, `"square"`, `"line"`), `muted` (marker at 40% opacity, for a sub-series), and an optional React `key`.
- `sideOffset` (px, default 10) sets the distance from the trigger.
- The trigger must be focusable for keyboard users: render it as a `span tabIndex={0}` or a button, as above. A tooltip on a plain text node is not reachable by keyboard.

## Pitfalls

- Pass `Table.HeadMenu` through `Table.Head menu`. It is not a standalone menu.
- Put each group in its own `Table.Body`, as the docs do, with one `Table.GroupRow` first.
- `Table.GroupRow columns` is the number of columns the header cell spans. Set it to the table's column count.
- `heat` is set per cell, so set it on every cell of a column you shade.
- `surface="frame"` belongs to the Nesra Scale Products Column menu only.

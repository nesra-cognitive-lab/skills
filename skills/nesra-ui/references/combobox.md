# Combobox: list rows, a value at the end of the row, and custom items

Source: Figma Lymo `_Select menu item` (`7788:173736`) for the row, and Figma Nesra Scale C-S5 Product selector, open (`8510:259915`, card `8510:259607`) for the value at the end of the row. Docs: `components/combobox/`, sections "Media, search row, and empty state" and "Value at the end of the row". Storybook: `Components/Combobox`, stories `Product value trailing` (and its `Dark`), `Product value long name`, `Product value narrow 320`, `Product value narrow 390`, and `Product value without trailing text`. `trailingText` needs `@nesra/ui` with design-system-nesra PR #365 (stag) or #366 (main).

## Rules

- Lymo's list row has text after the content only: `supportingText`, 6px after the label. Nesra Scale adds a value at the **right end of the row** (a product's GMV). That is `trailingText`, opt-in. Do not build it with `supportingText`, a custom span, `ml-auto`, or `justify-between`: `supportingText` sits next to the label, and it shrinks together with the label, so a long name cuts the value ("Rp 202,4…").
- Pick by what the text is. Text that belongs to the label (a handle, "95 products") is `supportingText`. A value to compare down the list (GMV, price, a count) is `trailingText`. One row may have both: indicator, `leading`, label, `supportingText`, free space, `trailingText`.
- Put the value on the item data, like `supportingText`, and let `Combobox.List` render it:

```tsx
const products: ComboboxItem[] = [
  { value: "all", label: "All products", supportingText: "95 products", leading: <PackageIcon /> },
  {
    value: "toner",
    label: "ANUA Rice 70 Glow Milky Toner",
    trailingText: "Rp 350.967.568",
    leading: <Avatar name="ANUA Rice 70 Glow Milky Toner" size="2xs" src={photo} />,
  },
];

<Combobox items={products} defaultValue="all" label="Product Name">
  <Combobox.TriggerValue aria-label="Product Name" />
  <Combobox.Content aria-label="Products" className="w-[var(--anchor-width)]">
    <Combobox.Input aria-label="Search products" placeholder="Search product name or ID" leading />
    <Combobox.Empty>No products found</Combobox.Empty>
    <Combobox.List />
  </Combobox.Content>
</Combobox>
```

- "All products" keeps its `supportingText` beside the label (Figma C-S5), with the Package icon as `leading` and no `trailingText`. The other rows take a 20px `Avatar size="2xs"` photo as `leading`.
- `trailingText` is `text-quaternary` Text sm Regular, 8px from the row edge, never shrinks or wraps, and has no tabular figures (Figma has none). When the row is narrow, the label (and any `supportingText`) truncates with an ellipsis and the value stays whole, at least 6px away. Do not add `truncate`, `max-w-*`, `tabular-nums`, or color classes.
- **Give `Combobox.Content` the trigger's width**: `className="w-[var(--anchor-width)]"`. Without it the popup grows to fit the longest label (990px next to a 390px trigger in the check), so nothing truncates and the value drifts away from the label. Figma draws the menu as wide as the trigger.
- The option's accessible name stays the label. `supportingText` and `trailingText` both describe it (`aria-describedby`). Search matches the label only, never the value, so a search for "Rp 350" finds nothing.
- The trigger shows only the selected label (Figma C-S6 draws no value there). Put a trigger value in `Combobox.TriggerValue` `supportingText` only when Figma does, such as "95 products" for All products.

## `Combobox.Item` needs `children`

When you pass a render function to `Combobox.List` and render `Combobox.Item` yourself, **always pass `children`** (the label):

```tsx
<Combobox.List>
  {(item) => (
    <Combobox.Item key={item.value} value={item.value}>
      {item.label}
    </Combobox.Item>
  )}
</Combobox.List>
```

`children` are the row's text and the option's accessible name. An item without them renders an **empty row** with no name: the product menu showed rows with a photo and a value but no name for this reason (marketing, 30 Nov 2026). Do not rely on the item data to fill in the label. `leading`, `supportingText`, `trailingText`, and `disabled` do default from the item data, so pass them only to override. Prefer `<Combobox.List />` without children when the default row is enough.

## Not built

- A value at the end of the trigger for the selected item: use `TriggerValue` `supportingText` (it is not `trailingText`).
- Tabular figures, a right-aligned header for the value column, and a second value on one row. Report the gap.

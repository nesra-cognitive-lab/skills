# Lymo components in 2.x

Use this reference in a 2.x project when a screen needs a Figma Lymo component that is not in the main decisions table. Every name below is a public export of `@nesra/ui` 2.x. Confirm the props in the installed package and the component's docs page before writing them; this file names the choice, not the full API.

Import from the subpath named in the docs page when one exists, such as `@nesra/ui/sparkline`. Heavy engines live only in their own subpath: Shiki loads lazily inside `@nesra/ui/code-snippet`, and Tiptap ships only in `@nesra/ui/text-editor-tiptap`. An app that does not import those subpaths does not bundle them.

## Base components

| Need | Use |
| --- | --- |
| An icon in a tinted frame (messages, empty states, steps, menus) | `FeaturedIcon`: `size` `tiny`–`xl`, `type` `light`, `gradient`, `dark`, `modern`, `modern-neue`. `modern` and `modern-neue` take only `color="gray"`. Do not hand-build icon frames. |
| A status dot | `Dot` with `size` `sm`, `md`, `lg`, `outline`, and a status `color` such as `success` |
| A file type icon | `FileTypeIcon` with any Figma `type` (see `FILE_TYPE_ICON_TYPES`) and `variant` `default`, `gray`, or `solid` |
| A check or rating star | `CheckIcon` (`type` `default`, `line`, `filled`; `color` `brand`, `gray`, `success`) and `StarIcon` (`value` 0–1) from `@nesra/ui/misc-icon` |
| A help icon with a tooltip next to a label | `HelpIcon` from `@nesra/ui/help-icon`, or `help` on `Field`, `Input`, `Textarea`, `Select` |
| An optional field label | `optional` on `Field`, `Input`, `Textarea`, `Select` |
| Progress as a bar or ring | `ProgressBar` (`label` `right`, `bottom`, `top-floating`, `bottom-floating`, `none`) or `ProgressCircle` (`size` `xxs`–`lg`, `shape` `circle` or `half-circle`) |
| A compact toggle | `Switch variant="slim"` |
| A segmented control item with a status dot | `ButtonGroup.Item dot` |
| A row of badges with a lead label | `BadgeGroup` |
| A 24 or 28px toolbar icon action | `UtilityButton` |
| Avatar with a count or avatar badge, a name and email, or a large profile photo | `Avatar` `status="count"` or `"avatar"`, `Avatar.LabelGroup`, `Avatar.ProfilePhoto` (`verified`). `initials` shows at most two characters and is never truncated, so pass two letters. |
| A range or single value slider | `Slider` (`orientation="vertical"` for a Y range) |
| A selectable card list | `RadioGroup` `variant` (`radio-button`, `checkbox`, `icon-simple`, `avatar`, `payment-icon`, `icon-card`) |
| A loading spinner or dots | `LoadingIndicator` (`line-simple`, `line-spinner`, `dot-circle`) |
| A section or content divider | `Divider` (`container` for the Figma Section divider) |
| Code with copy and syntax colors | `CodeSnippet` (`language`, `CODE_SNIPPET_LANGUAGES`) |
| A video | `VideoPlayer` |
| A rich text field | `TextEditorEditor` from `@nesra/ui/text-editor-tiptap`; `TextEditor` is the frame and toolbar without an engine |
| Brand, payment, integration, and store marks | `SocialIcon`, `PaymentMethodIcon`, `IntegrationIcon`, `SocialButton`, `SocialButtonGroup`, `MobileAppStoreBadge`. `SocialButton social` is `google`, `facebook`, or `apple` (the Figma Social button group); Apple `brand` is a black button. |
| Decorative backgrounds and illustrations | `BackgroundPattern`, `BackgroundPatternDecorative`, `BackgroundOverlay`, `SuperGraphicLiftedLines`, `SuperGraphicPixelInsight`, `SuperGraphicFacet`, `Illustration`, `LymoMascot`, `LymoLoader`, `LymoProgressBar`, `LymoLoadingStatus`, `EmptyState.Illustration` |


## Select types and states

Figma `Select` (`15081:4239`) has six Types. Each maps to one component. The Select docs page shows every Type in Placeholder, Default, Focused, Open, Disabled, and Error, with code.

| Figma Select Type | Use |
| --- | --- |
| Default, Icon leading | `Select` with `items`. For an icon, pass `leading` to `Select` as a function of the value (`(value) => icons[value]`) and `leading` to each `Select.Option`. |
| Avatar leading, Dot leading | The same `leading` on `Select` and `Select.Option`, with an `Avatar` or a `Dot`. The trigger shows the selected option's avatar or dot only when `Select` `leading` is a function of the value. |
| Supporting text? | `supportingText` on each `Select.Option`, and `items={{ id: { label, supportingText } }}` so the trigger shows it too. Do not build label and supporting text spans by hand. |
| Search | `Combobox` with `label`, `help` (the Figma Help icon), and `Combobox.TriggerInput` `leading={<Search />}`, `shortcut="⌘K"`, and `showTrigger={false}`, then `Combobox.Content` with `Combobox.Empty` and `Combobox.List`. Items take `supportingText`. `⌘K` is display only: bind the key in the app and focus the input. Clear (×) replaces the Shortcut once a value is selected. A search box that only filters a page, such as the Filters bar or Page header search, stays an `InputGroup` (see the decisions table). Use `Combobox` when the field picks a value from a list. |
| Tags | `MultiSelect valueDisplay="tags"` (`maxTags`, then `+N`), with `help` for the Help icon. It differs from Figma today: the raised Select trigger without a search icon, Tags without ×, search inside the menu, checkbox items, and Reset and Select all. Do not rebuild the Figma Tags field by hand; report the gap. |

A value at the right end of a `Combobox` row (the GMV in the Nesra Scale product select) is `trailingText`, not `supportingText`: see [Combobox](combobox.md).

`Combobox` and `MultiSelect` take `help` and `optional` like `Select`, so the label row matches Figma (Label, `*`, Help icon). With `leading`, `Combobox.TriggerInput` pads 12px on both sides at every Size, as in Figma Search. Without `leading` it keeps the field padding (12/16/16px). Do not add padding classes.

Not built yet, so use the components as they are and report the gap: the Figma Tags field (× on each Tag, typing in the field, Backspace removes the last Tag) and the selected item's supporting text inside a filled Search input (the input shows and searches the label only).

In the Select docs state matrices, the Open cell is an illustration. Search and Tags render their menu in an `inert` cell, and every Open cell opens once it is on screen. The `inert`, `container`, `defaultOpen`, `modal={false}`, and `data-preview-state` in that code are for the docs only, so leave them out of an app.

Focus ring, per the audit in Chromium (Light and Dark):

- `Select`, `Combobox.TriggerValue`, and the `MultiSelect` trigger use `focus-visible`. Tab shows the ring, and so does Escape after a keyboard open. A mouse click shows no ring. That is expected, not a bug.
- `Combobox.TriggerInput` uses `focus-within`. Tab and a click both show the ring with `border-primary_hover`. While the menu is open the ring hides and `border-primary_hover` stays (Figma Search Open). After Escape the ring returns.
- Open: the `Select` and `MultiSelect` trigger turn `bg-secondary_hover`, and focus moves into the menu. Error uses `focus-ring-error`.
- Do not change how a Nesra field takes focus or add a ring class to force the Focused look. To show a static Focused state in a page or story, focus the field for real.

### Header Brand select: `size="xs"` and the square Brand avatar

The Figma Header Type=Plane (`15387:3155`, Dark `16892:2089`) has a Brand select (`16435:102365`): a `Size=sm, Type=Avatar leading` Select that Figma overrides to 28px with 8px padding, and a 20px Brand logo with a 4px radius. The package follows that override (design-system-nesra #303):

- `Select` and `Combobox` take `size="xs"`: a 28px trigger, 8px padding X, 10px radius, Text sm. The menu items, the popup search, and the label use the `sm` sizes. Only these two components have `xs`; `Input`, `Textarea`, and `MultiSelect` stay `sm`/`md`/`lg`.
- `Avatar` takes `shape="square"` (4px radius at every size; the status icon stays round) and `size="2xs"` (20px). Defaults stay `shape="circle"` and `size="xs"`.
- Use them for the header Brand switcher and other compact headers with a Brand or company logo. They are not Sizes or variants in the Figma Select and Avatar component sets yet, so do not use `xs` for ordinary form fields, and do not use `square` for people.

```tsx
<Select
  aria-label="Brand"
  items={brands}
  value={brandId}
  onValueChange={setBrandId}
  size="xs"
  leading={(value) =>
    value ? <Avatar name={brands[value]} src={logos[value]} shape="square" size="2xs" /> : null
  }
>
  {Object.entries(brands).map(([value, name]) => (
    <Select.Option
      key={value}
      value={value}
      leading={<Avatar name={name} src={logos[value]} shape="square" size="2xs" />}
    >
      {name}
    </Select.Option>
  ))}
</Select>
```

A searchable Brand switcher uses `Combobox size="xs"` with `Combobox.TriggerValue` the same way. Do not set `h-7`, padding, or `rounded-*` classes on the trigger or the Avatar to fake these sizes: older packages without `xs`/`square` need an upgrade, not overrides.

## Truncated text: always `TruncatedText`

Every value that can be cut off (conversation and report titles, Brand, Shop, and product names, Sidebar labels, table cells) uses `TruncatedText` from `@nesra/ui/truncated-text` (design-system-nesra #303). It clips to `lines` 1 (default), 2, or 3 and shows the full text in a Tooltip on hover and keyboard focus only while the text is clipped. Text that fits gets no tooltip.

```tsx
import { TruncatedText } from "@nesra/ui/truncated-text";

<TruncatedText size="small" weight="medium">{report.title}</TruncatedText>
<TruncatedText as="div" lines={2} size="small">{insight.summary}</TruncatedText>
<TruncatedText tooltip={`Renamed ${renamedAgo}`}>{name}</TruncatedText>

<Sidebar.MenuButton icon={<MessageSquare />} render={<Link to={href} aria-label={title} />}>
  <TruncatedText>{title}</TruncatedText>
</Sidebar.MenuButton>
```

- Props: `as` (default `span`; `div` for a block), `lines`, `variant`/`size`/`weight` (the `Text` roles; omit all three to inherit, as inside `Sidebar.MenuButton`), `tooltip` (custom content, always shown). Other `span` props pass through; `title` is not accepted.
- The parent must constrain the width (`min-w-0` in a flex row, or a fixed width).
- Inside a link, button, or menu item it adds no tab stop: keyboard focus on that ancestor opens the tooltip, and clicks still go to the link. Clipped text with no interactive ancestor becomes focusable.
- Do not use a `title` attribute, `Text truncate`, or a hand-built Tooltip for clipped values. `Text truncate` alone is only for text whose full value is visible elsewhere on the same screen.
- An app that still has its own `TruncatedText` (the marketing app's `@marketing/ui`, built on 0.9) keeps it for 0.9 areas and uses the 2.x one inside `NesraScope`.

## Avatar status and add button

- `size="2xs"` (20px) and `shape="square"` are for the header Brand logo, see [Header Brand select](#header-brand-select-sizexs-and-the-square-brand-avatar). At `2xs` the Status icon frame is 8px and the Online/Offline dot 5px.
- Figma Status icon (`15095:2101`) has five Types, and each is a `status` value: `offline`, `online`, `avatar` (node `15095:2092`, a second image from `statusSrc`), `verified`, and `count`. There is no other status.
- Online and Offline: a dot 4px smaller than the Status icon frame, so 6, 8, 10, 12, 14, and 16px for `xs`–`2xl`. Its 1.5px `bg-primary` ring is inside the dot, and the dot sits flush with the avatar's bottom right edge.
- Verified: the blue `badge-check` fills the Status icon frame and overhangs the avatar by 2px.
- `status="avatar"` fills the Status icon frame (10, 12, 14, 16, 18, 20px for `xs`–`2xl`) and `status="count"` sits 1px inside it (8–18px). Both draw the 1.5px `bg-primary` ring inside the circle, and the frame overhangs the avatar by 2px, as in Figma. Count digits are 10px from `md`, smaller at `sm` and `xs`. The badge is absolutely positioned and never moves layout. Do not resize it with classes.
- Border=True: the code adds an outer `bg-primary` ring (1.5px at `xs` and `sm`, 2px from `md`). Figma draws the border inside the frame (0.5–1px `border-secondary_alt`, 1–2px padding, `shadow-xs`) and keeps the size. That is known; use `border` as it is.
- Figma `_Avatar add button` (`15095:2337`) is the add button inside `Avatar.Group`: pass `onAdd` and `addLabel`. There is no standalone export.
  - Size follows the group `size`: 24, 32, or 40px, with a 16, 16, or 20px plus.
  - `bg-primary` circle with a 1px `border-primary` outline in 1px dashes 3px apart. The dashed (dotted) outline is correct.
  - Plus: `icon-tertiary`.
  - Hover: `bg-primary_hover`, an `icon-quaternary_hover` plus, and a Tooltip with `addLabel` (Figma "Add user") and the arrow above the button.
  - Focus: `focus-ring`.
  - Disabled: `addDisabled` (default `false`, only with `onAdd`). The button is natively disabled at 50% opacity, with no hover and no Tooltip. Use it when the person cannot add members, and say why nearby.
  - There is no standalone add button export; keep it inside `Avatar.Group`.
- `onAction` with `actionLabel` is a different thing: an action on one avatar with a small plus badge. Use the group add button to add a member.
- Figma `_Avatar image` (`15096:2377`) is a sheet of sample photos, not a component. Pass any photo URL to `src`. Its Source links are empty in Figma, so do not copy those photos into an app.
- The Avatar docs show sizes against photo, icon, and initials; Group sizes; Add button (xs, sm, md × Default, Hover, Focus); Status icon types; Label group; Profile photo; and Light and Dark. Check a screen against those previews.
## Application components

| Need | Use |
| --- | --- |
| Switch between products in the sidebar | `Sidebar.PlatformSwitcher` with `Sidebar.PlatformMenu` and `Sidebar.PlatformLogo` |
| A product rail or a mobile bottom bar | `AppRail`, `MobileTabBar` |
| A card at the bottom of the sidebar (usage, upgrade, onboarding, support) | `Sidebar.FeaturedCard` with `Sidebar.FeaturedCardTitle`, `Sidebar.FeaturedCardDescription`, `Sidebar.FeaturedCardActions`. Compose the Figma types from other components. |
| The application top bar (Figma Header navigation) | `HeaderNavigation` from `@nesra/ui/header-navigation` with `type` `simple`, `dual-tier`, `tabs`, `centered`, or `plane` (`HEADER_NAVIGATION_TYPES`). Compose `HeaderNavigation.Bar` with `.Logo`, `.Nav` (requires `aria-label`) and `.NavItem` (`current`), `.Actions`, `.NavButton` (`label`, `icon`, `count` for the unread counter, `current` for an icon-only destination), and `.MenuButton`. Add `.SecondaryBar` for the second row (Figma Desktop open); omit it to hide that row. Plane uses `.Brand` (`mark`), `.Workspace`, `.Tagline`, `.Title` (`parent`), and `.MobileActions`. The header switches to Mobile below 896px of its own width; do not add a breakpoint prop or duplicate the bar. Mark the current link or icon button with `current`, see [Navigation current item](navigation-current-state.md). |
| The mobile menu of the header | `HeaderNavigation.Drawer` (`label`), opened by `.MenuButton`; control it with `open`, `defaultOpen`, `onOpenChange` on the root. Fill it with Sidebar parts (`Sidebar.Content`, `Sidebar.Menu`, `Sidebar.MenuButton`, `Sidebar.Collapsible` with `Sidebar.MenuSub`, `Sidebar.Footer`, `Sidebar.AccountCard`); the drawer provides their context. |
| A KPI group with a title, an AI insight, and a source | `KpiGroup.Header`, `KpiGroup.Insight`, `KpiGroup.Source` |
| A change chip for a metric where a fall is good (ad spend, cost, CPM, churn) | `TrendChip polarity="lower-is-better"` (from `@nesra/ui/metric`): a fall is green, a rise is red, flat is gray. Nesra Scale Performance Review A2 (`8685:152602`) draws "GMV Max Live Spending" this way (KPI `8685:152779`, down arrow, green). There is no `neutral` polarity: Lymo `Trend chip` (`16011:532`) has only Higher is better and Lower is better. The 0.9 gray chip for spend is not in Nesra Scale, so do not recolor the chip in the page. |
| Rich table cells, toolbar, filter row, summary, footer | `Table.*Cell` parts with `Table.LeadAction`, `Table.StateIcon`, `Table.PriorityIcon`, `Table.Toolbar`, `Table.ToolbarButton`, `Table.FilterRow`, `Table.FilterCell`, `Table.SummaryCell`, `Table.FooterBar`, `Table.StatusBar` |
| A Filter button that opens filters | `Table.ToolbarButton` has no behavior of its own. Either toggle `Table.FilterRow` with `onClick` and set `aria-expanded` (not only `active`), or make it the trigger of a `Popover` or `DropdownMenu` with `render={<Table.ToolbarButton icon={…}>Filter</Table.ToolbarButton>}`. Show the number of active filters with `count`. Filtering and data loading stay in the app. |
| Work items as a grouped list or a Kanban board | `Table.List` with `Table.ListGroupHeader` (`name`, `count`, `icon`, `as`, `onAdd` with `addLabel`) and `Table.ListRow` (`code`, `title`, `properties`, `assignee`, `actions`); `Table.BoardCard` (`code`, `title`, `platform`, `properties`, `assignee`; with `onClick` it is one button) in your own board columns. Use the list or board for items people scan or move by status; use `Table` when they compare values across columns, sort, or select rows. |
| Table toolbar menus (Filter, Columns, Display, Export) | `Table.ToolbarButton` as the `render` of `DropdownMenu.Trigger` or `Popover.Trigger`; it is Active while its menu is open. Filter toggles `Table.FilterRow open`. Columns uses `DropdownMenu.CheckboxItem indicator="checkbox"` with `DropdownMenu.Search` and `DropdownMenu.FooterButton`; Display uses `DropdownMenu.RadioGroup` with `DropdownMenu.RadioItem`; Export uses `DropdownMenu.Item` with `DropdownMenu.Shortcut` (".csv") |
| A multi-value filter in the filter row (Figma Select filter, "3 of 4") | `Table.FilterCell type="multi-select"` |
| An editable spreadsheet grid (Figma Table with toolbar, filter row, totals, status bar) | The Data grid example, copied into the app. It is not an export: see [Data grid in 2.x](data-grid.md) |
| A read-only data grid (Figma Table `Example=Data grid`, no cell outline), rows that open a detail page, or the Table footer `Type=Load on scroll` | The same Data grid example with `mode="view"`, `onRowClick`, and `onLoadMore`: see [Data grid in 2.x](data-grid.md#edit-or-view-mode) |
| Pages, dots, or a carousel | `Pagination` (`type`, `breakpoint`), `Pagination.DotGroup`, `Carousel` |
| A tree list | `TreeView` (not `TableTree`, which is a table) |
| A Figma Dropdown menu type (Button simple or advanced, Button link, Icon, Search, Integrations, Account button, avatar, card xs/sm/md, breadcrumb) | `DropdownMenu.Trigger variant` `button`, `link`, or `icon`, or `DropdownMenu.AccountTrigger` (`status` for the avatar dot), with the Figma width in `Content className`. Every type with its parts and code, and when Sign out is an item or a footer button: [Dropdown menu](dropdown-menu.md) |
| Account, search, or integrations in a dropdown | `DropdownMenu.AccountTrigger`, `DropdownMenu.AccountItem`, `DropdownMenu.Search`, `DropdownMenu.Footer` with `DropdownMenu.FooterButton` |
| One choice, or checkboxes, in a dropdown | `DropdownMenu.RadioGroup` with `DropdownMenu.RadioItem` (`indicator="dot"` for the Figma green dot); `DropdownMenu.CheckboxItem` with `indicator="checkbox"` and `indeterminate` for a Select all; `DropdownMenu.SubTrigger checked` for a checked row that opens a submenu |
| A modal over a slide-out (Figma Ads B3b, B-N12, C3b: the video preview over Video details) | `Dialog` opened from inside the `Sheet`, with `forceBackdrop` on `Dialog.Content`. Without it the slide-out is not dimmed. Details: [Dialog opened from a Sheet](#dialog-opened-from-a-sheet-or-another-dialog) |
| A category or filter tab row drawn straight on the page, no track behind it (Nesra Scale Add product `8500:342438`) | `Tabs.Root variant="minimal" track={false}`. Details: [Tabs without the track, the square Avatar, and the Sheet footer](#tabs-without-the-track-the-square-avatar-and-the-sheet-footer) |
| Notification types | `Toast` `type` `avatar`, `image`, `progress`, `ai` |
| Page header styles | `PageHeader variant` (9 Figma styles) with `PageHeader.Banner`, `.Avatar`, `.Search`, `.Count` |
| A date and time field | `DateTimeInput` |
| A date with a Today button, or a date with time slots | `DatePicker` (single) and `availableTimes` with `onTimeChange` |
| Date Picker text format | Shown as `DD/MM/YYYY` (`21/11/2026`) for every `locale`: single input, placeholder, Selected date box, and range inputs. `locale` only names months and weekdays. Values stay ISO `YYYY-MM-DD`: `value`, `defaultValue`, `onValueChange`, `minDate`, `maxDate`, `isDateDisabled`, range `{ start, end }`, and form fields `name`, `name[start]`, `name[end]`. Never pass `DD/MM/YYYY` to a prop. DS exports no formatter, so format the value yourself when you show it on a page. The single input accepts typed `DD/MM/YYYY` (one-digit day and month are fine, `/` is inserted for you, a pasted ISO date works). Range inputs order day, month, year. Tests that type ISO into the input must type `DD/MM/YYYY` instead. |
| Date Picker width | The single field needs no width wrapper: it is 328px, or 528px with `availableTimes`, and narrows in a smaller container (below 528px the times become a Select). A bare calendar in a `Popover` needs only the Popover's own padding, so do not force a width on the Popover. |
| Date Picker calendar cells | Days are 40px with 4px row gaps (six weeks are 304px, single menu 328×496), so leave about 40px more height for an inline or popover calendar than in 1.x. This also applies to the Calendar side panel and the Table or Data grid date filter. Today is a `bg-secondary` fill with a brand dot, not an outline. |
| A dot under a date | `isDateMarked={(iso) => boolean}` (ISO `YYYY-MM-DD`, like `isDateDisabled`). Always set `markedDateLabel` to what the dot means (default `Marked`, for example `Has events`) so screen readers get it. Never use a dot without a label. |
| Range with a time | `showTime` with `startTime` and `endTime` (`"HH:mm"` 24-hour, or `null`) and `onTimeChange({ start, end })` on Apply. `value` and `onValueChange` stay `{ start, end }` ISO dates only; combine date and time in the app when you need an instant (use `timeZone`). Forms add `name[startTime]` and `name[endTime]` only with `showTime`. Same-day end before start is rejected. Date and time are typed together in the input; picking a day keeps the time. Below 700px the two fields stack. New type `RangeTime`; `DateTimeInput` is unchanged. |
| Range presets | `DatePicker mode="range"` presets are the nine Figma presets. All time reports an empty `start` (or `minDate`). |
| A range that may not pass a length (Nesra Scale Ads: one year) | `DatePicker mode="range"` with `maxRangeDays` (days, both end days counted; `366` is one year) and `maxRangeMessage` for the Apply tooltip. A longer range turns both date inputs invalid and disables Apply; the tooltip says why. Pass the limit the API enforces. Pick and type stay free so the person can shorten the range. Do not rebuild this with `error` text or an `isDateDisabled` rule for the length. |
| Steps with icons or numbers | `ProgressSteps` (`type` `icon`, `number`, `featured-icon`) |
| Section headings and footers | `SectionHeader`, `SectionLabel`, `SectionFooter` |
| An inline call to action | `InlineCta` |
| A command palette | `CommandMenu` |
| A color picker | `ColorPicker` with `ColorPicker.Gradient` and `ColorPicker.ImageFill`; `toCssGradient` turns a gradient value into CSS |
| An activity feed | `Timeline` with `Timeline.List divider` (`connector`, `line`, `none`) and `Timeline.Item size` (`sm`, `md`) |
| A file upload row | `FileUploadCard` `type` (`progress-bar`, `progress-fill`) and `iconType` (`file-type`, `simple`). Single and Multiple patterns, the Figma anatomy (icons, copy, sizes), and the built-in motion: [File upload](file-upload.md) |
| A chat transcript that follows a streamed reply, assistant replies, reasoning, sources, tool calls, a Stop button, or Markdown in a reply | `Conversation`, `Message variant="plain"`, `Message.Reasoning`, `Message.Sources`, `Message.Tool`, `MessageComposer status="streaming"`, `Markdown`. Every part and rule: [Chat and AI assistant parts](chat-and-messaging.md) |
| A panel beside a chat for generated code or a document, or a draggable graph of connected items | `ArtifactPanel` (a Sheet on mobile) and `GraphView`: [Artifact Panel and Graph View](artifact-panel-and-graph-view.md) |
| Folder, file, or link tiles with a preview and an actions menu | `FileGrid`: [File Grid](file-grid.md) |
| A column header menu, grouped rows, shaded cells, or a hover card on a table cell | `Table.HeadMenu` through `Table.Head menu`, `Table.GroupRow`, `Table.Cell heat` with `Table.HeatScale`, `Tooltip variant="card"` with `ChartTooltipCard`: [Table column menu](table-column-menu.md) |
| A current period column beside a comparison period column | `ComparisonColumn`, with `viewportRef` to keep two scrolling regions in step: [Comparison view](comparison-view.md) |
| A message composer | `MessageComposer variant` `minimal`, `textarea`, or `advanced` (with `MessageComposer.Footer` and `MessageComposer.FooterButton`) |
| A drafted AI reply or quick replies | `Message.AiSuggestion` (`type` `reply` or `quick-replies`, `loading`). The person always sends. |
| Empty state visuals for users or integrations | Compose avatars, `FeaturedIcon`, and app logos in `EmptyState.Visual` (Empty State docs) |

## Dialog opened from a Sheet or another dialog

Base UI treats a `Dialog` rendered inside a `Sheet`, a `Dialog`, or any Base UI dialog as nested and does not render its backdrop. By default the `Sheet` stays undimmed under the modal. Figma draws two `Background overlay` layers in Ads B3b (`8494:194796`), B-N12 (`8511:126371`), and C3b (`8517:134291`): one under the slide-out and one above it, under the modal. Pass `forceBackdrop` (Nesra UI 2.x `Dialog.Content`, default `false`) to draw the second one.

```tsx
<Sheet open={open} onOpenChange={setOpen}>
  <Sheet.Content style={{ width: 960 }}>
    {/* ... */}
    <Dialog.Root open={previewOpen} onOpenChange={setPreviewOpen}>
      <Dialog.Content forceBackdrop size="480">
        <Dialog.Title className="sr-only">Video preview</Dialog.Title>
        {/* player */}
      </Dialog.Content>
    </Dialog.Root>
  </Sheet.Content>
</Sheet>
```

What to expect, so you do not add code for it:

- **Backdrop.** Two backdrops are in the DOM, `data-slot="sheet-backdrop"` and `data-slot="dialog-backdrop"`. Each is `bg-overlay` at 70% with `backdrop-blur-sm`, so the page under both is darker than under the Sheet alone. This matches Figma. Do not paint your own dimming layer.
- **Layer order.** The Sheet, the dialog backdrop, and the dialog popup are all `fixed z-50`. They portal to the end of `<body>` in the order they open, so the modal paints above its backdrop, and its backdrop above the Sheet. Open the dialog from inside the Sheet's React tree, and never give the Sheet a higher `z-index`.
- **Dismissal.** A press on the dialog's backdrop closes only the dialog. A press inside the dialog is not an outside press for the Sheet, so the Sheet stays open. The first `Escape` closes only the topmost dialog; the next closes the Sheet.
- **Focus and scroll.** Focus is trapped in the dialog and returns to its trigger inside the Sheet when it closes. The page stays scroll-locked until the last overlay closes.
- **Not changed.** `Dialog.Content` keeps its panel, radius, shadow, and `size`. Set the width with `size` or `className`. `forceBackdrop` has no effect on a dialog that is not nested, and `role="alertdialog"` is covered too.
- **Without `forceBackdrop`** a nested dialog has no backdrop and the Sheet stays as it was. A dialog that is not nested always has one backdrop. Lymo Figma has no frame of a modal over another modal, and no frame of a modal over a mobile sidebar or mobile artifact panel (both render as a `Sheet`), so use `forceBackdrop` there only when the design shows the second overlay.

## Tabs without the track, the square Avatar, and the Sheet footer

Three details of the Nesra Scale Add product slide-out (Ads C4 `8500:342092`, sheet `8500:342434`) look different from the DS defaults. Lymo Design System (`y8zJxFQyQXq7Lwgzs8S0ei`) is the source of truth for the DS; Nesra Scale is the app. This section says which of the three the package now covers, and what to do about the other two.

### Tabs: `track={false}` (available from the Nesra UI release that adds it)

Figma `Horizontal tabs` (`15281:2056`) has four types: Button brand, Button gray, Underline, and Button minimal. Button minimal (`15281:2148` sm, `15281:2170` md) always draws a track: `bg-secondary_alt`, 1px `border-secondary`, 12px radius, tabs 2px apart. Nesra Scale does not use that container for the Add product category row. Its `Category` frame (`8500:342438`) is a 36px row with no fill and no border, holding `_Tab button base` Type=Button minimal pieces 4px apart. The current tab is a `bg-primary_alt` chip with 1px `border-primary`, 12px radius (`radius-xl`), and `shadow-xs`. The other tabs have no background.

`Tabs.Root` takes `track?: boolean` (default `true`, only read by `variant="minimal"`) for that row:

```tsx
<Tabs.Root variant="minimal" size="sm" track={false} value={category} onValueChange={setCategory}>
  <Tabs.MobileSelect aria-label="Product category" items={categoryLabels} />
  <Tabs.List aria-label="Product category">
    {categories.map((item) => (
      <Tabs.Trigger key={item.value} value={item.value}>
        <TruncatedText className="max-w-32">{item.label}</TruncatedText>
      </Tabs.Trigger>
    ))}
  </Tabs.List>
</Tabs.Root>
```

- **`track={false}` changes only three things.** No track (no background, border, or radius on the list), 4px between tabs (`gap-nesra-spacing-xs`) instead of 2px, and 4px of room around a horizontal or vertical list (`-m-1 p-1`, with `w-[calc(100%+8px)]` horizontally) so the scroll container does not clip the chip's `shadow-xs`. The negative margin gives the room back, so tabs sit where they would without it.
- **Everything else is the same as `minimal`.** 36px (`sm`) or 44px (`md`) tabs, 10px side padding, Text sm Regular when inactive and Medium when current, the hover that changes only the text, the two-layer focus ring drawn inside the tab, the current chip that slides, `Tabs.MobileSelect` below 640px, and the keyboard model (Tab enters the list, arrows move focus, `Home` and `End` jump, Enter or Space selects). Dark follows the same semantic roles.
- **Default stays the Figma container.** Without `track` (or with `track={true}`) a minimal list renders exactly as before. Use `track={false}` only for a row the design draws on the page without the container. `brand`, `gray`, and `line` ignore it.
- **Long labels.** Put `TruncatedText` inside the trigger with a `max-w-*` (the app uses `max-w-32`). The full label shows in its tooltip. Do not clip with your own CSS.
- **Lymo has no such type.** The Horizontal tabs set has no Track property, so `track={false}` is a Nesra Scale composition of Lymo's base pieces, not a Lymo type. Ask the designer to add the type to Lymo if more screens need it.

### Avatar `shape="square"`: still 4px, no border

`Avatar shape="square"` draws a 4px radius (`radius-xs`) with no border at every size. It exists for the 20px Brand logo of the Header Plane (see [Header Brand select](#header-brand-select-sizexs-and-the-square-brand-avatar)). Lymo has no square avatar: every Avatar variant (`15095:2300`, sizes xs 24 to 2xl 64) and Avatar profile photo (`15096:2366`) is a circle (radius 9999).

The Add product product thumbnail (`8500:342449`) is not an Avatar in Nesra Scale. It is a plain 40px frame with a `radius-md` (8px) corner and a 1px `border-secondary` stroke. The package does not draw that today. Use `Avatar shape="square" size="md"` (4px, no border) and tell the designer about the difference. Do not fake the 8px corner and the border with `data-slot` selectors or by restyling the Avatar. A DS prop for it needs a decision first (Lymo draws no square Avatar), and this note is updated when it exists.

### `Sheet.Footer`: 20px inline, 16px block, 12px gap

`Sheet.Footer` is `mt-auto`, a 1px `border-secondary` top border, `px-nesra-spacing-2xl` (20px), `py-nesra-spacing-xl` (16px), a 12px (`gap-nesra-spacing-lg`) gap, and the actions at the end. That is Lymo `Slide out menu` (`15284:6559`) Desktop: the footer `Content` has 20px side padding, 16px block padding, and 12px between actions. With `Button size="md"` (38px) the footer is 71px tall: 1px border, 16px, 38px, 16px. Lymo's own footers use the 34px `sm` button, which makes them 66px (the border is drawn inside).

Nesra Scale draws the Add product footer with 24px side padding (`spacing-3xl`), the same 16px block padding, a 12px gap, and 38px buttons, also 71px tall. The 20px against 24px difference is only in the side padding; the height is the same. The package keeps Lymo's 20px. `Sheet.Footer` takes `className`, and `cn` merges the `nesra-spacing-*` tokens, so `className="px-nesra-spacing-3xl"` replaces the 20px with 24px (checked: `cn("px-nesra-spacing-2xl", "px-nesra-spacing-3xl")` keeps only the 24px class). Use it only on a screen whose Nesra Scale frame draws 24px, and never with a `data-slot` selector. Whether the DS should offer 24px (a prop) or Lymo should change is a pending decision; this note is updated when it is made.

### `Sheet.Header` tabs: `tabs` and `tabsPlacement` (design-system-nesra #373, available from the Nesra UI release that adds it)

Use `tabs` when one record has sections inside a slide-out (Lymo `_Slide out menu header` Tabs=True `15284:6366`, Nesra Scale B1 SKU details `8690:981292`). Wrap the header and the panels in one `Tabs.Root`, and pass the list as `tabs`. Do not render a second `Tabs.Root` in `Sheet.Body`.

| Layout | Code | Figma |
| --- | --- | --- |
| Narrow panel, tabs fill the width in a track | `<Tabs.Root variant="minimal" fullWidth size="sm">` and `<Sheet.Header tabs={<Tabs.List aria-label="…">…</Tabs.List>}>` (`tabsPlacement` defaults to `inset`) | Lymo Tabs=True: padding 24 top and start, 12 end, 20 between the title row and the tabs, 16 under the tabs, bottom border |
| Wide panel, Underline tabs resting on the header edge | `<Tabs.Root variant="line" size="sm">` and `<Sheet.Header tabsPlacement="flush" tabs={…}>` | Nesra Scale B1: 24 top and start, 12 end, 20 gap, tabs 32 tall, the underline strip is the divider. The header is 127 tall |

Rules:

- Pair `inset` with `variant="minimal"` and `flush` with `variant="line"`. `flush` removes the header border and bottom padding, so a `minimal` track would sit on the panel edge with no divider.
- Name the `Tabs.List` with `aria-label`. Focus order is the close button, the tabs, then the active panel. Tabs activate with Enter.
- Without `tabs` the header is unchanged, so existing Sheets need no edit. The `HeaderWithTabs` story that overrides `className` on `Sheet.Header` is no longer the recommended way.
- An `inset` header measures 149px with a 36px tab. The 2px over the Figma 147 is the 1px border of the existing `Tabs` minimal track, not Sheet.
- Icons in stories and examples are `lucide-react`; `@untitledui/icons` is not a dependency of `@nesra/ui`.

## Charts

| Need | Use |
| --- | --- |
| A chart at a Figma height | `size` `sm` (198px), `md` (278px), `lg` (358px) on `LineChart`, `AreaChart`, `BarChart`, `ComboChart`, `PieChart` (without `size` the plot is 320px), and on `ScatterChart`, `RadarChart`, `RadialChart`, `Heatmap`, `WaterfallChart`, `FunnelChart`, `SankeyChart`, `PackedBubbleChart` (default `md`). |
| A line compared with the previous period | A series with `dashed: true`. Every other Line Chart series is solid; never dash a series only to tell lines apart. |
| Stacked or 100% stacked areas or bars | `stacked`, `stackedPercent` |
| One highlighted bar | `BarChart highlightIndex` |
| The hovered or highlighted bar value in a pill above the category (Lymo `_Chart value tag`, Overview A4) | `activeValueTag` on `BarChart` or `ComboChart` (design-system-nesra #328). See [Value tag on the active category](chart-card-variants.md#value-tag-on-the-active-category). |
| A note on a category without data, such as "No 2025 data yet" (Overview P6) | `ChartCategoryNote at label` as a chart child, with `null` values for that category (design-system-nesra #328). See [Empty category note](chart-card-variants.md#empty-category-note). |
| A plain row in the hover tooltip with no series marker, such as "Gross Revenue" (Nesra Scale TikTok Ads D1; Lymo `Chart tooltip` has none) | `tooltipExtraRows` on `AreaChart`, `BarChart`, or `ComboChart` (design-system-nesra #347). See [Tooltip rows without a series](chart-card-variants.md#tooltip-rows-without-a-series-tooltipextrarows). |
| Click a legend item to hide or show its series (Overview A-S3) | `ChartLegend hiddenSeries` + `onHiddenSeriesChange`, and the same `hiddenSeries` on `BarChart`, `AreaChart`, or `ComboChart` (design-system-nesra #327). Axes keep their range. See [Series toggle](chart-card-variants.md#series-toggle-hide-a-series-from-the-legend). |
| A legend whose labels can be very long (product names) and must stay on one line, as Compare products C-S4 | `ChartLegend truncate` with the full name as `label`; the grid for columns comes from `className` (design-system-nesra #355 / #356). The cut label shows a Tooltip only while it is cut. See [Long legend labels](chart-card-variants.md#long-legend-labels-truncate). |
| Header actions of a table panel such as Compare product performance (C-S4 `8500:343264`): an Export button and a Collapse chevron | Export is `Button variant="outline" size="xs"` (Lymo Button Outline Tiny, 26px, `Download01` icon 14px). Collapse is `UtilityButton hierarchy="tertiary" size="sm"` (Lymo `Buttons/Button utility`, 28px, 16px chevron). Not `Button size="md"` (38px) or `size="icon-sm"` (34px). Panel padding is 20px on the top and sides and 16px between the header and the table. |
| A single-series bar | `BarChart` with one series: every bar in the series `color`, as in Figma. Only set `palette="series"` or `"heat"` when the user asks for one color per category. |
| A value axis that ends on a round tick, follows the data, or is fixed | `valueDomain` on `LineChart`, `AreaChart`, `BarChart`, `ComboChart`: `"nice"` (default, Figma), `"data"`, or `[min, max]`. `ComboChart` also takes `lineValueDomain`. See [Chart card variants](chart-card-variants.md#value-axis-valuedomain). |
| Bars or an area with a line | `ComboChart type` `bar-line`, `stacked-bar-line` (several `barSeries`), `area-line`, `bar-area` |
| Two metrics in the same non-count unit on one chart, such as Total GMV and Total Cost in Rupiah (Nesra Scale trend cards) | `ComboChart type="bar-bar"` or `"area-area"` with `sharedAxis`: one left axis and one scale for both series (design-system-nesra #377 (stag) and #378 (main), available from the Nesra UI release that adds it). Without `sharedAxis` the two series have their own axes, which makes unequal values look equal. Use it only when both series share a unit that is not a count: two counts (impressions, orders, people) keep two axes. See [Chart card variants, Two metrics in the same unit](chart-card-variants.md#two-metrics-in-the-same-unit-sharedaxis). |
| A value on every bar or point (a "Show values" switch, Nesra Scale trend cards) | `valueLabel={(point, key) => ReactNode}` on `BarChart`, `AreaChart` or `ComboChart` (design-system-nesra, available from the Nesra UI release that adds it). The app picks which labels to draw, so labels do not touch. See [Chart card variants, Value labels](chart-card-variants.md#value-labels-on-every-point-valuelabel). |
| A value on every bar of a chart whose horizontal labels no longer fit (20 or 30 days, two bars a day) | `valueLabelOrientation="vertical"` on `BarChart` or `ComboChart` next to `valueLabel` (design-system-nesra #392, available from the Nesra UI release that adds it): each bar label is turned 90 degrees above its own bar. Keep horizontal labels while they fit. See [Show values on charts, Bar charts](show-values.md#bar-charts-horizontal-labels-while-they-fit-vertical-only-when-they-no-longer-fit). |
| Each line named at its right end with no legend under the plot (Nesra Scale Competitor ranking A-S2 `9009:405475`) | `LineChart endLabels` (design-system-nesra #391, available from the Nesra UI release that adds it): a ring on the last value, a line swatch and the label in the series color, spread so labels do not overlap. See [Chart card variants, Direct labels at the line ends](chart-card-variants.md#direct-labels-at-the-line-ends-endlabels). |
| Pie, donut, or two rings | `PieChart type` `pie`, `donut` (default), `nested-donut` (`innerValue`, `ringLabels`). At most 5 slices, largest first; `centerValue` on top, `centerLabel` under it; `showLabels` for Figma Labels (share outside each slice). |
| Scatter or bubble points | `ScatterChart` (Single, Multi series ≤ 3, Bubble with point `size` + `sizeLabel`); chart `size` `sm`/`md` (default)/`lg`; axis names hidden unless `showAxisLabels`; set axis `domain` and short `formatValue` like Figma. |
| Chart numbers in Indonesian or another locale | Default `id-ID` (`1.250.000`, `65,6%`, `48,2K`); `NesraI18nProvider locale="en-US"` for English. Format props still win. |
| Which docs page and story has a Figma chart | See [Where each Figma chart lives](chart-card-variants.md#where-each-figma-chart-lives). |
| Packed circles sized by value | `PackedBubbleChart` |
| A small trend without axes | `Sparkline` (`trend` `positive`, `negative`, `neutral`; `type` `line`, `area`, `bar`) |
| A sparkline with a dashed reference line, such as the first-half average behind a "second half vs first half" percent (Nesra Scale Affiliate list GMV trend) | `Sparkline baseline={value}` (design-system-nesra #410, available from the Nesra UI release that adds it): a 1px dashed `icon-quaternary` line across the full width at that value, drawn behind the series. The scale stretches to include it, so a baseline outside the values sits at the top or bottom edge. Pass a finite number in the same unit as `values`; leave it out for no line. Do not overlay a hand-drawn line on the SVG, and do not use `ChartReferenceLine`, which belongs to the axis charts. `Table.GraphCell` has no `baseline`: compose `Sparkline` in a `Table.Cell` when a table row needs it. |
| Funnel, radar, radial, heatmap, waterfall, Sankey | `FunnelChart`, `RadarChart`, `RadialChart`, `Heatmap`, `WaterfallChart`, `SankeyChart` |
| A funnel with a header and a checkbox in each column (Nesra Scale Affiliate "Conversion path") | `FunnelChart type="columns"` with stage `header`, `valueLabel`, `level`, `selectable`, and `selectedStageIds`, `onSelectedStageIdsChange`, `cardHeight`, `showRates` (design-system-nesra #363, #364). A stage the API does not report (Product card path A-N10 `8686:666924`, card impressions and product clicks) is `value: null`, never 0 (design-system-nesra #367, #368): see [Chart card variants, Stages without a value](chart-card-variants.md#funnel-chart-columns-stages-without-a-value). The page computes the header numbers. See [Chart card variants, Funnel chart conversion path](chart-card-variants.md#funnel-chart-conversion-path-affiliate). |
| A centered "Source" row under a chart, as on the Nesra Scale trend cards | `ChartCard.Source align="center"` (design-system-nesra #330). The default `start` is the Lymo layout. See [Chart card variants, Rules](chart-card-variants.md#rules). |
| Tabs and actions beside a `ChartCard.Header` title, and what happens when they do not fit | `ChartCard.Header` `tabs` and `actions`. For the Nesra Scale trend cards (A4, P11) use `ButtonGroup size="xs"` for Day/Week/Month/Year and the `SegmentedControl` Bar/Line switch (about 268px together, 28px tall), not `Tabs`. They share the title row while they fit and move under the title group (12px below, at the left edge) when they do not; the title and subtitle are never truncated. Set `pinActions` when a small `actions` control (collapse chevron, Export) must stay at the top right of a card with a long title: the actions never wrap or shrink, the title wraps beside them, and `tabs` still move under the title when they do not fit. Two cards side by side with subtitles of different length can have headers of different heights. See [Chart card variants, Header layout](chart-card-variants.md#header-layout-the-controls-wrap-under-the-title-chartcardheader) and [Keep the actions at the top right](chart-card-variants.md#keep-the-actions-at-the-top-right-pinactions). |
| A chart inside a titled card with a legend | `ChartCard` with `ChartLegend`; a chart inside it drops its own surface. `ChartReferenceLine` draws an average or target line. See [Chart card variants](chart-card-variants.md) for every supported chart type with code. |
| Widget plots | `ProportionBarChart`, `TimelineBandChart`, `RangeBarChart`, `LollipopChart`, `QuadrantChart` (`rangeSliders`, `onPointClick`, `emptyState`, point `muted` and `ringColor`; Product Potential Map and Affiliate map recipes in `chart-card-variants.md`) |

### `QuadrantChart` `emptyState`: keep the plot drawn and put an empty state over it (design-system-nesra #374, available from the Nesra UI release that adds it)

Nesra Scale A-N10 (`8686:808348`) keeps the Affiliate map plot when a filter leaves no affiliate: axes, zones with `· 0` counts, median lines, and range sliders stay, and an `Empty state` (`8686:808992`) is centered over the plot. Pass that as `emptyState` with `data={[]}`.

```tsx
<QuadrantChart
  data={[]}
  xAxis={{ label: "Videos posted", domain: [0, 100], average: 20.5, averageLabel: "Median videos 20,5" }}
  yAxis={{ label: "Conversion rate", domain: [0, 12], average: 4.46, averageLabel: "Median CR 4,46%", formatValue: (v) => `${v}%` }}
  plotHeight={680}
  rangeSliders
  emptyState={
    <EmptyState.Root size="sm">
      <EmptyState.Illustration scene="error-server" />
      <EmptyState.Content>
        <EmptyState.Title>No affiliates in Unmapped</EmptyState.Title>
        <EmptyState.Description>…</EmptyState.Description>
      </EmptyState.Content>
      <EmptyState.Actions>
        <Button variant="outline" size="sm">Show all programs</Button>
      </EmptyState.Actions>
    </EmptyState.Root>
  }
/>
```

Rules:

- Give both axes `domain` and `average`. With no points the chart cannot compute them, and the zones would collapse to the origin. Pass the zone names with the counts (`quadrants`) as A-N10 draws them.
- The overlay shows only when `data` is empty. Without `emptyState`, empty data shows "No chart data available." and no plot.
- While empty, the plot is not a keyboard stop and has no `application` role. The first control in `emptyState` is the next Tab stop. The hidden data table keeps its headers.
- The A-N10 illustration is the `error-server` scene (Rose, server slab with lightning, cloud-off badge, worried face), not `error-sync-failed`, `error-not-found`, or `empty-no-data`. Use `EmptyState size="sm"` and an Outline Small button.
- Do not use `emptyState` for loading or errors; use `loading` and `error`.

## Constants and helpers

To list the Figma options in your own UI (a picker, a filter, a test), use the exported lists instead of copying values: `PAYMENT_METHODS`, `INTEGRATION_ICON_NAMES`, `SOCIAL_ICON_PLATFORMS`, `SOCIAL_BUTTON_SOCIALS`, `HEADER_NAVIGATION_TYPES`, `MOBILE_APP_STORES`, `BACKGROUND_PATTERN_TYPES`, `BACKGROUND_PATTERN_DECORATIVE_TYPES`, `BACKGROUND_OVERLAY_TYPES`, `SUPER_GRAPHIC_LIFTED_LINES_VARIANTS`, `SUPER_GRAPHIC_PIXEL_INSIGHT_VARIANTS`, `SUPER_GRAPHIC_FACET_VARIANTS`, `ILLUSTRATION_SCENES`, `LYMO_MASCOT_POSES`, `LYMO_LOADING_STATES`, `FILE_TYPE_ICON_TYPES`, `CODE_SNIPPET_LANGUAGES`. `getPaymentMethodLabel`, `getIntegrationIconLabel`, and `getSocialIconLabel` return the accessible name of a mark. `closeButtonVariants` and `utilityButtonVariants` give the classes of those buttons for an element that must match them; prefer the components.

## Light and Dark

Every component follows the page theme through its tokens. Do not add `dark:` classes or swap colors yourself.

- `data-theme` is reserved for the Light and Dark token scope. `BadgeGroup` exposes its Figma Theme as `data-badge-theme`; select on that, never on `data-theme`, for a Badge group style.
- The Avatar fallback and `Avatar.Group` count use `bg-tertiary`, which turns dark gray in Dark.
- Received `Message.Bubble`s are `bg-secondary`, sent ones `utility-brand-50`; both turn dark in Dark.
- In Storybook, the Docs tab scopes each story's theme to the story (`data-slot="sb-theme-scope"`), so a Dark story no longer darkens the page. A Dark story whose content renders in a portal (popover, dialog, sheet, drawer, toast) sets `parameters.docs.story = { inline: false, height }`, so the portal stays dark.

## Removed in 2.x, with the replacement

- `MessageComposer variant="medium"` → `variant="textarea"`.
- `PieChart variant` → `type="donut"` (was `outline`) or `type="pie"` (was `filled`).
- The 11 old Date picker presets → the nine Figma presets.
- `FunnelStageCard` → `FunnelChart`. `StepIndicator` → `ProgressTextWithLine`.

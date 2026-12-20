# Component and token decisions

Use this reference when a requested design does not map directly to a single Nesra component. Confirm every concrete import, prop, and utility in the installed package and current docs before writing it. The 2.x sections below apply only when the installed `@nesra/ui` is 2.x. In a 1.x project, use the installed package's exports, types, and stylesheet instead.

## Component choice

| Situation | Next step |
| --- | --- |
| A public component covers the control and behavior | Use it with documented props and public parts. |
| Several controls form a larger section | Compose public components with ordinary React markup for the section's layout. Keep the components' own interaction behavior. |
| A page is marked upcoming | Treat it as unavailable. Check whether current public primitives can meet the need without reproducing the upcoming component's internals. |
| No documented public API covers a required behavior | Describe the gap and options to the user before introducing another library or a substitute component. |
| The user explicitly chooses another library or the host app has a binding constraint | Respect that choice or constraint while keeping Nesra usage coherent where it applies. |

Do not infer an API from a Figma name, a source file that is not exported, or a similar shadcn component. Do not import from `@nesra/ui/dist` or private source paths. For unfamiliar parts, check package exports, declarations, and component docs rather than guessing a compound API.

## Component decisions in 2.x

Each row names the 2.x choice. Confirm the import and props in the installed package and the current docs before using it.

| Need | Use | Not |
| --- | --- | --- |
| A dismiss or close X anywhere (dialogs, banners, tags, panels) | `CloseButton` from `@nesra/ui/close-button`. Pass `aria-label` to name what it closes. | A ghost icon `Button` with an X |
| A segmented control that switches a value in place (Day, Week, Month) | `ButtonGroup` from `@nesra/ui/button-group` | `Tabs` |
| Sections of a page or panel | `Tabs` with the `brand`, `gray`, `minimal`, or `line` variant | `border` or `pill`, which were removed |
| A removable, selectable, or input chip | `Tag` from `@nesra/ui/tag`, or `TagsInput` from `@nesra/ui/input` | `Badge` |
| A status or label | `Badge` with one of its 11 colors: `gray`, `brand`, `error`, `warning`, `success`, `slate`, `sky`, `blue`, `purple`, `pink`, `orange`, and a `type` of `badge-color`, `badge-modern`, or `pill-color` | `neutral`, `info`, `indigo` (use `brand`), or the removed `variant` (indicator, status, course, xp, level) |
| A metric with a trend | The KPI family from `@nesra/ui/metric`: `Kpi`, `KpiGroup`, `KpiDetailRow`, `KpiComposition`, `TrendChip` | `MetricTile`, `MetricChartCard`, `FunnelStageCard`, `TrendIndicator`, and the other removed Metric parts |
| A short hint on hover or focus | `Tooltip`, which is light. Pass `arrow` for the arrow. | Forcing a dark tooltip or inverse text |
| Rich or interactive floating content | `Popover` | `Tooltip` with buttons or long text |
| Transient success, error, info, or warning | `Toast` (keep the feedback rule below) | A banner or dialog |
| A persistent page or section message (Figma `Alert`, 15230:515) | `InformationBanner` `variant="floating"` (default) or `"full-width"`, `color` `default`, `gray`, `brand`, `error`, `warning`, or `success` | A new `Alert` component, a Toast, or the removed `basic`, `gradient`, `soft` variants and categorical colors |
| A decision the user must make before continuing, such as deleting | `Dialog` | A Toast or banner |
| The application top bar with logo, links, and account | `HeaderNavigation` from `@nesra/ui/header-navigation` (`type` `simple`, `dual-tier`, `tabs`, `centered`, `plane`) with its mobile `Drawer` | A hand-built `header` with `NavigationMenuItem`s and a separate mobile menu |
| A page title area with description and actions | `PageHeader` from `@nesra/ui/page-header` | Hand-built heading markup |
| Field height | `size` `"sm"`, `"md"` (default, 38px), or `"lg"` on `Input`, `InputGroup`, `TagsInput`, `Select`, `Combobox`, `MultiSelect`. Pass `label`, `description`, and `error` to the control itself: at `lg` they render in Text md (16/24), so a `lg` field with label and hint is 106px. A hand-composed `Field` always uses Text sm. | The native numeric `size` attribute, custom heights, or a text class on the label |
| A multiline field | `Textarea` `size` `"sm"` (110px minimum) or `"md"` (default, 128px minimum). Use `rows` for more lines. | A `min-h-*` class to recreate the 1.x 80px height |
| Avatar size | The Figma names `xs` 24px, `sm` 32px, `md` 40px, `lg` 48px, `xl` 56px, `2xl` 64px | The 1.x names, which shifted one step |
| Button size | `xs` 26px, `sm` 34px, `md` 38px (default), `lg` 42px, `xl` 50px. Button sizes child icons itself. | A `size` prop on the icon |
| The Nesra logo in the desktop header | `HeaderNavigation.Brand mark={<NesraLogomark />}`. Since design-system-nesra PR #307 the 24px tile is the Nesra logo gradient: `logo-gradient-start` to `logo-gradient-end` (Neutral 900 to 600, 45 degrees, the same in Light and Dark) with an `icon-white` mark. This follows the decision of 24 Nov 2026 (keep the Nesra logo black); the Figma DS header still draws the older spectrum gradient, so follow the package, not that drawing. `Sidebar.Logo` (mobile header, sidebar header) and the `AppRail` product tiles keep the Product identity gradient until a decision on them. | The spectrum gradient, `utility-neutral` colors (they turn light in Dark), or classes on `Sidebar.Logo` to fake the neutral tile |
| Loading placeholder for content that AI is generating | `Skeleton tone="ai"` (the spectrum fill) | The removed `tone="teal"` or a custom gradient |
| An avatar without an image | `Avatar` with two-letter `initials` or the default icon. Its fallback is one neutral gray in 2.x (`bg-tertiary`, dark gray in Dark). Initials show at most two characters and are never truncated. The `border-secondary` line is drawn inside the circle (0.5px `xs`, 0.75px `sm`, 1px from `md`); a photo fills the circle with a faint 0.5px edge. | Picking a color per person, truncating initials, or adding a `border` or `ring` class to `Avatar` |
| Table row height | The default, 32px (Figma Compact). For 40px rows wrap the table in `data-nesra-table-density="standard"`; `density="comfortable"` is 48px. | Custom row heights |
| A dropdown menu width | The `DropdownMenu.Content` default, 240px, for Figma Button advanced, Icon advanced, Search, Account button, avatar, and card sm/md menus and the Table menus. Otherwise pass the Figma width in `className`: `w-54` (216px) for Button simple, Icon simple, and Integrations; `w-50` (200px) for Account card xs and Submenu; `w-40` (160px) for Button link; `w-62` (248px) for Account breadcrumb. `Sidebar.PlatformMenu` already sets 224px. | Another width class, or leaving 240px on a Figma 216px menu |
| A dialog width | `Dialog.Content` `size` `"400"` (default), `"480"`, `"544"`, `"560"`, `"640"`, `"688"`, `"720"`, or `"800"`, the Figma Modal widths | `sm` or `md`, which were removed, or a custom width class when a size fits |
| A filter button for a toolbar | `Filters.Trigger` with `count` | A `Button` restyled to 36px |
| A table whose filter row opens and closes | `Table.FilterRow open` toggled by a `Table.ToolbarButton` with `aria-expanded` and `aria-controls`, and `layout="fixed"` with a `<colgroup>` so columns do not move | `hidden` toggling in `layout="auto"`, which shifts column widths |
| A selected column, such as the period inside a page's date range | `selected` on every cell of that column (`Table.Cell`, `Table.MetricCell`, `Table.NumberCell` and the other Type cells; Figma Table cell State=Selected, `bg-brand-primary_subtle`). Pinned cells take the same fill, and a `heat` level wins over it. Keep the reason in the header or caption. `Table.Row selected` is the same state for a whole row (design-system-nesra #326, not released before 2.0.0). | A `bg-*` class on the cells, or `Table.Row selected` for a column |
| A spreadsheet-style editable grid | Copy the Data grid example ([Data grid in 2.x](data-grid.md)) | Importing a `DataGrid` from `@nesra/ui`, which does not exist, or adding another grid library |
| A read-only grid with toolbar, filters, export, row click, or load on scroll | The Data grid example with `mode="view"` ([Data grid in 2.x](data-grid.md#edit-or-view-mode)) | `editable: false` on every column (it still shows the cell outline), a hand-made infinite scroll, or a Load more button Figma does not draw |
| A search field with a shortcut hint | `InputGroup.Shortcut` inside a search `InputGroup` | A hand-built `kbd` |
| The search in a Filters bar or Page header (Figma Select Type=Search) | `InputGroup size="sm"` with a `Search` icon in `InputGroup.Addon`, 280px wide; next to `size="sm"` Selects the Filters bar is 36px | A `md` `Input`, which makes the bar 38px |
| Clearing a search field (Figma Select Type=Search) | `InputGroup.Clear` after `InputGroup.Input` (and `InputGroup.Shortcut`), with an `aria-label` such as "Clear search" (the default name is the localized `Clear` message key). It is a 16px `x-close` in `icon-tertiary` that renders only while the input has a value, never in a disabled group or on a disabled or read-only input, and `InputGroup.Shortcut` hides meanwhile. It empties controlled and uncontrolled inputs through a native input event, so `onChange` and `onValueChange` receive `""`, then focuses the input; `onClick` with `preventDefault()` keeps the value. No state is needed for an uncontrolled search. `Input`, `InputGroup.Input`, `CommandMenu.Input`, and `DropdownMenu.Search` with `type="search"` hide the browser's own clear button. A search with a trailing submit button (Has Button) has no clear button. | A hand-built `CloseButton` with its own state, the browser's native × (it is not a Nesra icon), a text `×` or `x` character, or a clear button next to the shortcut |
| A phone number after a country-code addon such as 🇮🇩 `+62` | `InputGroup.Input` with `type="tel"`, `inputMode="numeric"`, `autoComplete="tel-national"`, and placeholder `812-0000-0000`, plus `onChange`, `onCompositionEnd`, and `onKeyDown` handlers copied from the InputGroup Variants docs example. They keep digits only, drop a pasted leading `+62` and any leading `0`, group the digits 3-4-rest as `812-3456-7890` (Figma), keep the caret after the same digit, and make Backspace or Delete next to a hyphen remove the digit beyond it. There is no maximum length. The submitted value keeps the hyphens; send `"+62" + value.replace(/\D/g, "")`. `InputGroup.Input` itself does not filter or format. | Letters, spaces, `+`, or a leading `0` in the value, a `maxLength`, or only `type="tel"`, which accepts any character |
| Progress through a few labelled steps | `ProgressTextWithLine` from `@nesra/ui/indicator`, or `Stepper` for numbered steps | The removed `StepIndicator` |
| A term with a definition on hover | `RichTooltip`, or `AiInlineInsight.Why` for an AI insight | The removed `TooltipTrigger` |
| Calendar event colors | `gray`, `brand`, `green`, `blue`, `purple`, `pink`, `orange`, `yellow` | `indigo`, which was removed |
| Chart colors | `series-1` to `series-8`, `heat-1` to `heat-4`, `positive`, `negative`, `neutral`, and the `series` and `heat` palettes (`PieChart` slices by default; `BarChart` only when `palette` is set, otherwise a single series is one color). `ChartBand` and `ChartMarker` take `neutral` or `ai`. | The removed categorical names (`blue`, `teal`, `violet`, …), `mono-*`, `blue-*` |
| A chart series the user can hide from the legend | Controlled `hiddenSeries` on both `ChartLegend` (with `onHiddenSeriesChange`, which makes items `aria-pressed` buttons) and the chart (design-system-nesra #327). Hidden items draw as State=Muted; axes and the data table keep every series. | Filtering `series` or `data` yourself (the axes rescale and the data table loses the series), the `muted` item prop as toggle state, a `Checkbox` per series, or hover classes on the legend items (Figma draws none) |
| The Source row under a chart card | `ChartCard.Source` with `align="start"` (default, Lymo) or `align="center"` when the Nesra Scale frame centers it (Overview, Product, Shop trend cards; design-system-nesra #330) | `className="justify-center"`, a wrapper that centers the footer, or a hand-built source row |
| A marker-less row in a chart tooltip (Gross Revenue in Nesra Scale D1) | `tooltipExtraRows` on `AreaChart`, `BarChart`, or `ComboChart` (design-system-nesra #347) | A hidden series, a string joined into `tooltipValue`, `tooltipTotal` for a non-total, or a custom tooltip |
| A longest range for a range picker (Ads: one year, Figma A-N10) | `maxRangeDays` and `maxRangeMessage` on `DatePicker mode="range"`. Both inputs turn invalid and Apply is disabled with a tooltip. | A separate error under the picker, a hidden `isDateDisabled` for the length, or enabling Apply and failing after the click |
| A wide table in a card with the Figma Scroll fade and round Scroll button | `HorizontalScroll` from `@nesra/ui/metric` around the `Table` (add `insetStart="auto"` when columns are pinned). It already exists; do not wait for a new Table prop. | A hand-made overflow wrapper with a custom button, or a request for a Table scroll prop |
| A value shown above the hovered bar, or a note on an empty category | `activeValueTag` on `BarChart` and `ComboChart`, and the `ChartCategoryNote` overlay (design-system-nesra #328) | A Recharts `LabelList` or custom SVG text, `valueLabel` (always visible on every bar), an absolutely positioned `Badge` over the chart, or `0` values for a period without data |
| A line chart with several series | Solid lines for every series, told apart by `series-*` color and the legend. Dash only a comparison series (`dashed: true`, Figma Dashed comparison). | Dashes or markers to separate ordinary series |
| A Figma Lymo component not listed here | The matching row in [Lymo components in 2.x](lymo-components.md) | Building it by hand from a Figma screenshot |
| AI insights that are still generating (Figma AI insight banner Loading) | `AiInsights state="loading"`. It renders the 24px `LymoLoader` (`processing`) and "Generating insights" in Text xs Medium `text-tertiary` in the header, with no button, and with `open` three `Skeleton tone="ai"` lines. Lymo is `aria-hidden`, its eyes loop (see the Lymo row), the label sits in an `aria-busy` wrapper, and the polite status region announces the change. To translate the label and the announcement, override the `Generating insights` message key; `Generating…` is no longer rendered. Other AI loading states (`AiInlineInsight.Loading`, `AiExplanationPopover`, `AiDriverBreakdown`, `AiRecommendationCard` `loading`) stay skeleton-only. | A disabled "Generating…" `Button` with a spinner, a `LoadingIndicator`, a second `LymoLoader` beside it, or a hand-placed Lymo in another AI component |
| A Lymo that shows work in progress (Figma Lymo loader) | `LymoLoader` with `state` `fetching`, `processing`, or `preparing`. Its eyes run the Figma `_Lymo loader eyes` loop by themselves: they look 0.9px toward the label (250 ms), blink to a 0.8px line (70 ms), and open again, every 2.42 s. `done` and `error` are still. The loop is CSS in `@nesra/ui/styles.css` and stops under `prefers-reduced-motion: reduce`, leaving the eyes open, so there is nothing to add for reduced motion. `LymoLoadingStatus`, the `LymoProgressBar` rider, and `AiInsights` `loading` use it. | Animating Lymo yourself (keyframes, a JS timer, a motion library, a GIF), a prop to turn the loop off (there is none), or a second Lymo or a `LoadingIndicator` beside it |
| A Lymo progress bar whose percentage needs a word after it (Billing `Lymo usage limits`, `50% usage`, Figma Billing `7738:105066`) | `LymoProgressBar` with `valueLabel="50% usage"` and `rider`, named with `aria-labelledby` pointing at the `Lymo usage limits` heading (design-system-nesra #409). A string `valueLabel` also becomes `aria-valuetext`. Keep the number first. Until the installed `@nesra/ui` has `valueLabel`, use `label={false}` with `aria-valuetext` and one Text sm Medium `text-secondary` span 12px after the bar, then switch to `valueLabel` after the upgrade. | `ProgressBar` with a brand fill for a Lymo meter, a second label beside the default `50%`, or a hand-drawn gradient bar |
| Secondary text in or beside AI parts (disclaimer, scope and update time, driver share, category) | Keep the component colors: every AI part draws it in `text-tertiary`, as Figma does. Custom text you place next to them uses `text-nesra-text-tertiary`. | `text-quaternary`, which Figma does not use in AI parts and which fails 4.5:1 on the AI spectrum wash in Light, or a class that overrides the component color |
| An AI result that failed to load | `AiInlineInsight.Error`, or `state="error"` with `onRetry` on `AiInsights`, `AiExplanationPopover`, and `AiDriverBreakdown` | A custom error line |

## Figma parity: values you should not compensate for

`@nesra/ui` 2.x matches these Figma Lymo values (Irfan's QA, November 2026). If a screen looks 1 or 2px off next to an older build, update the package instead of adding classes:

- Figma strokes sit inside the frame, so components subtract the 1px border from their padding: `Badge` color and modern 20/22/24px, Pill color 18/20/22px, `BadgeGroup` 26/28px (modern 28/30px), `TrendChip` `variant="badge"` 20px (QA-011), `MobileTabBar` 72px, `Table.Toolbar` 58px (QA-027), and the `FileInput` `lg` drop zone 126px (QA-025).
- `Tag` uses a 6px radius at every size (QA-012). `MultiSelect` pads `md` and `lg` 16px, while `Select` keeps 12px (QA-016).
- `Calendar` at 640px and wider uses a 20px radius and `bg-primary` for the panel, header, column headers, and cells (#0A0A0A in Dark). The compact layout below 640px keeps 12px and `bg-primary_alt` (QA-023).
- `Toast.Close` is the Figma Notification `Buttons/Button close X` sm: a bare 24px button (4px padding, 8px radius) with a 16px `icon-tertiary` X and no fill or border at rest, 8px from the top and 12px from the right of the card on Desktop and Mobile (Type=Progress indicator: 4px and 20px). The title column keeps 32px right padding, so the title stays 12px clear of the X. On Mobile, a toast with a tile or avatar runs the title to the 16px card padding; the lead sits 12px above the text for `neutral`, `success`, `warning`, and `error` and 16px for `info`, `ai`, `avatar`, and `progress` (Figma Gray/Success/Warning/Error icon vs Primary icon, AI, Avatar, Progress indicator). Hover fills `bg-primary_hover` and darkens the X to `icon-tertiary_hover`. Keyboard focus shows one `shadow-nesra-focus-ring`. Showing a toast never moves focus; F6 reaches the Notifications region and Tab reaches the X. Use the default `Toast.List` composition, or place `<Toast.Close className="absolute top-nesra-spacing-md right-nesra-spacing-lg" />` in a custom one. Do not restyle it.
- Dialog and Sheet close X are `CloseButton` sm (24px, 16px `icon-tertiary` X). `Dialog.Header` places it 12px from the top and right (Figma `_Modal header`); an icon-only `Sheet.Close` inside `Sheet.Header` sits 12px from the top and 24px from the end (Figma `_Slide out menu header`, Desktop and Mobile, with or without tabs). Use these parts instead of positioning a close button yourself.
- Figma `Alert` is `InformationBanner`; there is no `Alert` export. Map Size → `variant` (`floating`, `full-width`), Color → `color`, `Supporting text` → `InformationBanner.Description`, `Actions` → `InformationBanner.Actions` with `Button size="xs" variant="outline"` (Dismiss) then `Button size="xs"` (the action), `X close button` → `onDismiss`. Breakpoint follows the screen (Mobile below 640px), so do not rebuild the Mobile layout. The featured icon is automatic per color. Measured layout (design-system-nesra #288): Floating is a 16px-radius card, 16px padding, `shadow-xs`, X 8px from the top and 12px from the right; on Mobile the icon sits above the text and the title runs to the padding. Full-width has a 1280px container with 12px × 32px padding and a bottom border, the X 8px after the actions; on Mobile it has a top border, no icon, the X pinned 8px from the top and 20px from the right, and the actions 16px below the text, full width with the primary on top for Default, Brand, and Gray and in one row for Error, Warning, and Success. Do not add classes to reproduce any of this.
- `InformationBanner` `default` and `gray` use `border-primary` (QA-022). `AiRecommendationCard` `size="full"` pads 16px on `bg-primary` (QA-024). `FileInput` `lg` uses `border-primary` (QA-025). `Message.Author` uses `text-secondary` (QA-026).
- AI parts draw secondary text in `text-tertiary` (#525252 in Light): the `AiInsights` disclaimer and empty summary, `AiMetaLine`, driver shares and headings, no-clear-cause text, and the `AiRecommendationCard` category, impact label and unit, affected line, and Applied or Dismissed text. Older builds used the lighter `text-quaternary`.

## Feedback patterns

Prefer a toast over a block-style feedback message for transient success, error, info, and warning states. Keep actionable validation near the affected field or control, and use a blocking dialog only when the user must make a decision before continuing. Confirm the toast API in the installed package and current docs before using it.

## Date picker presets

`DatePicker` with `presentation="trigger"` takes a `presets` array of `{ id, label, range }` and an optional `customPresetLabel`. The application owns the list, so a page can offer period presets such as month to date, quarters and year to date without any change to the component.

- Order the list from the shortest period to the longest: rolling days, then month, then quarter, then year. Within one period put "to date" first, then "this", then "last". Put fixed calendar periods, such as Quarter 1 to Quarter 4, after "last" of their own period. Custom stays last.
- A "to date" range ends yesterday while the data has no hourly sync, and ends on the latest reporting date when that is earlier. Keep that rule in one named constant so the page can include today later.
- Return `range: null` for a preset that has no days yet, such as a quarter that has not started. The picker disables it.
- The menu is as tall as the calendar and footer, so a long list scrolls inside the preset column. Keep each label short enough for two lines in the 152 px column. When a label carries a date range, keep that range together with non-breaking spaces so it wraps as "Quarter 1" and "(1 Jan - 31 Mar)".
- Several presets can produce the same days, for example "Month to date" and "This month" when the data ends yesterday. The picker marks the first match, so list the "to date" preset first.

## Styling boundary

Use documented Nesra semantic tokens for application surfaces and layout where needed. Do not substitute another palette, typography scale, or visual system, and do not invent generic aliases such as `primary` or `foreground`.

Nesra tokens carry Light and Dark values. Light is the default. A `dark` class or `data-theme="dark"` on `<html>` or a container switches that subtree to Dark, and every semantic role and component follows it. Do not write `dark:` variants in application code. The application owns the theme switch and any saved preference.

In 2.x, every token is a `--nesra-*` CSS variable named after its Figma 2.0 variable, with a Tailwind utility of the same name, for example `bg-nesra-bg-primary`, `text-nesra-text-secondary`, `border-nesra-border-secondary`, `p-nesra-spacing-xl`, `rounded-nesra-xl`, and `shadow-nesra-xs`. Follow these rules:

- Text style classes (`type-nesra-*`) set no color. Add a text role next to them, usually `text-nesra-text-primary`. `Text` adds the color for you.
- `type-nesra-*` classes are plain CSS classes in the package stylesheet, not Tailwind utilities. A Tailwind variant on one (`md:type-nesra-text-lg-medium`, `group-data-[size=sm]/x:type-nesra-text-xs-medium`, `[&_h1]:type-nesra-text-lg-semibold`) or the important modifier (`type-nesra-text-sm-medium!`, `!type-nesra-text-sm-medium`) compiles to no CSS, so the text silently keeps its inherited style. Pick one complete class per state in TypeScript, or use the Tailwind font utilities (`text-nesra-text-sm`, `font-nesra-medium`) when a variant is needed. `cn` already resolves a `type-nesra-*` class against `text-*`, `font-*`, `leading-*`, and `tracking-*` overrides, so `!` is never needed.
- Nesra UI does not fetch or bundle fonts. Load Manrope (400, 500, 600, 700) and Source Code Pro (400, 500) once in the application entry point, for example with `@fontsource/manrope` and `@fontsource/source-code-pro` (`import "@fontsource/manrope/500.css"` per weight) or a Google Fonts `<link>`. Without them, text falls back to the system font stack. The Installation page has both setups.
- Put global focus styles in the app stylesheet, such as `:focus-visible { outline: … }` or `input:focus-visible`, inside `@layer base`. Nesra fields draw one focus ring on the field wrapper and set `outline-none` on the text field inside it, for example in `TagsInput`, `Combobox`, `MultiSelect`, and `DateTimeInput`. Tailwind puts `outline-none` in `@layer utilities`, and an unlayered rule beats every layered rule whatever its specificity, so an unlayered global focus rule draws a second outline inside the field's ring. Do not override the outline of the text field inside a Nesra field. The Installation page section "Keep global focus styles in a layer" has the setup and a check.
- A gray, bordered box around a Nesra close X (about 28px instead of 24px) is the browser's default `<button>` style, not a Nesra state: the application loads no Tailwind Preflight or base button reset where that button renders. Portaled parts (Toast, Dialog, Sheet) render under `<body>`, outside any reset scoped to a page section. `CloseButton` sets `border-0 bg-transparent` in `closeButtonVariants` (design-system-nesra #283), so every close X built on it (Dialog, Sheet, Toast, Tag, Filters, InputGroup Clear, InformationBanner, Sidebar featured card, Message AI suggestion) stays bare without Preflight; hover and the focus ring still win. Do not add `bg-transparent` or `border-0` where you use it. Hand-written X buttons that are not `CloseButton` (Badge remove, FileUploadCard cancel, Combobox clear) still rely on the application's reset, so keep Preflight (`@import "tailwindcss"`) or a document-wide `button { background: transparent; border: 0 solid; }` in `@layer base`. With an older package, the box on Dialog and Sheet means the same thing: update the package rather than adding classes.
- Sidebar and Tooltip behave correctly from design-system-nesra #303; do not patch them in the app: `Sidebar.Provider`'s Command/Control-B shortcut ignores keyless `keydown` events (autofill, IME), so keep `keyboardShortcut` on and do not write your own shortcut hook; `Sidebar.Separator` keeps its 1px line in a scrolling `Sidebar.Content` without an extra `shrink-0`; `Tooltip` stacks at `z-50` like the other popups, so no app CSS should set a z-index on `[data-slot="tooltip-positioner"]`. With an older 2.x package, upgrade rather than adding these patches.
- The desktop `Sidebar` opens and closes by animating its width in 150ms with `ease-out` (design-system-nesra #412, `motion-safe:` only). While the panel is expanded, each direct child of `Sidebar` keeps `min-width: var(--sidebar-width)`, so labels and the footer are clipped as the panel grows instead of truncating or wrapping mid-animation. Do not add your own width transition, a `transition-all`, or a `min-width` on `Sidebar` children, and keep any width you set on `Sidebar` at or above `--sidebar-width` while expanded; set `--sidebar-width` and `--sidebar-width-icon` on `Sidebar.Provider` instead. The page beside the panel is laid out again on every frame, so keep heavy content that measures its container, such as charts, cheap to resize. With an older 2.x package the panel animates 200ms linear and squeezes its rows, so upgrade rather than patching it in the app.
- In an app that still renders an older `@nesra/ui` release, the 2.x tokens come from `@nesra/ui-v2/styles/scoped` and exist only inside `NesraScope` (`data-nesra-ui="2"`). Import 2.x components from `@nesra/ui-v2/...`, keep `@nesra/ui/...` for the older release, and put every 2.x component of a migrated area inside `NesraScope`, which also keeps its popups in the scope. Do not pass `container={document.body}` there. See [Incremental adoption](incremental-adoption.md).
- The radius scale moved one step from 1.x: `rounded-nesra-md` is 8px and `rounded-nesra-lg` is 10px.
- Motion tokens are not from Figma: `--nesra-duration-fast` (100ms), `--nesra-duration-base` (200ms), `--nesra-duration-slow` (300ms), `--nesra-ease-out`, and `--nesra-ease-linear`, with the utilities `duration-nesra-*` and `ease-nesra-*` (design-system-nesra #295). Use them with `motion-safe:` and never animate under `prefers-reduced-motion: reduce`. See [File upload](file-upload.md#motion-tokens) for the table.
- Do not use raw palette values (`bg-blue-500`, hex colors) or arbitrary values (`p-[13px]`) when a token or the Tailwind scale expresses the intent. Use the `utility-*` ramps for categorical color.
- Do not use the `--nesra-v2-*` names from the 2.0 pre-release or the 1.x legacy tokens (`categorical-violet-*`, `categorical-teal-*`, `chart-mono-*`, `chart-blue-*`, `stroke-width-1-5`). They were removed from 2.x.

### Before you pick a color

Run this check against the Color language section of the docs Colors page (https://ui.nesra.ai/colors/#color-language). It is a checklist, not a copy of that page.

- Give each color one meaning: neutral for content and structure, indigo for active, selected, in progress, or clickable, the spectrum for an AI result or a special moment.
- Never use the spectrum for selection or focus, status, data categories, long text, form controls, or navigation icons. Keep at most one macro spectrum moment per screen.
- Never use Rose or Orange alone as an accent.
- Never replace a status color (error, warning, success) or a data color (`chart-series-*`) with a brand color.
- Prefer a component that already applies the recipe (Checkbox, Tabs, Filters, AI components) over coloring a custom element.

Find token names on the Colors, Typography, Layout, and Shape and elevation pages rather than guessing them. This skill does not copy the token catalog.

Application layout, wrappers, spacing, and responsive composition are the intended ways to assemble an interface. Use documented props and public parts for component variants and states. Do not extend Nesra components or override their internal styles, colors, typography, or visual states with custom CSS or private selectors. If composition and the public API cannot meet a requirement, explain the gap before implementing that part.

The application owns accessibility that components cannot supply from context, including meaningful labels, page structure, and end-to-end keyboard flows. Check the relevant component page for what Nesra implements and what the application must provide.

## Interface composition checks

- Keep related headings and descriptions closer to each other than to adjacent controls or sections. Use the documented Nesra spacing roles. For example, a title and supporting copy can share a small gap inside a group with a larger gap to its action.
- Align an icon with the first line when its adjacent text can wrap. Check the result at a narrow viewport and with longer copy; the icon should not drift to the middle of the entire text block.
- When nesting rounded surfaces, compare the inner radius, outer radius, and padding so the corners look concentric. Choose from Nesra's documented radius and padding tokens.
- Give sticky headers or controls a visible separation from scrolling content when the design calls for one. Use a documented Nesra border or elevation role and inspect the scrolled state in Light and Dark.
- For an animated controlled `Dialog`, keep `Dialog.Root` mounted while changing its `open` prop so the close transition can finish. Follow the current Dialog page for composition, focus behavior, and dismissal. Conditionally render the whole dialog only when no exit animation is needed.

For example, group a section title and description before spacing the action away (2.x names):

```tsx
import { Button } from "@nesra/ui/button";
import { Text } from "@nesra/ui/text";

export function AccountSection() {
  return (
    <div className="grid gap-nesra-spacing-xl">
      <div className="grid gap-nesra-spacing-xs">
        <Text as="h2" variant="heading5">
          Account details
        </Text>
        <Text size="small" className="text-nesra-text-tertiary">
          Review the information before saving.
        </Text>
      </div>
      <Button>Continue</Button>
    </div>
  );
}
```

Use the current Text, typography, layout, shape and elevation, and Dialog documentation for exact props and tokens. These checks guide composition; the installed package and Nesra design system determine the implementation.

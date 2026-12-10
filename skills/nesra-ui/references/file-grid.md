# File Grid in 2.x

Use this reference in a 2.x project when a screen lists folders, uploaded files, or saved links as tiles: a library, a knowledge base, a file picker page. Docs page: `components/file-grid`. Confirm the props in the installed package before writing them.

Lymo has no file grid design. The tile reuses the Table row states and the Card radius. Do not build the grid from `Card`, from a CSS grid of `div`s, or from `Table`. For a file being uploaded, use `FileInput` and `FileUploadCard`, see [File upload](file-upload.md). A file grid shows files that already exist.

## Choose it when

| Need | Use |
| --- | --- |
| Tiles with a preview, name, meta line, and an actions menu | `FileGrid` (`@nesra/ui/file-grid`) |
| Rows with columns, sorting, and selection | `Table` |
| One file being uploaded, with progress | `FileUploadCard` |
| The icon of a file type | `FileTypeIcon` from `@nesra/ui/file-type-icon`, inside `FileGrid.Preview` |

## Composition

```text
FileGrid
├── FileGrid.Item
│   ├── FileGrid.Preview (thumbnail, or children as the icon and fallback)
│   ├── FileGrid.Title
│   │   └── FileGrid.Link (optional, opens the item from anywhere on the tile)
│   ├── FileGrid.Meta
│   └── FileGrid.Actions (optional DropdownMenu trigger, last so the name is read first)
└── FileGrid.ItemSkeleton (loading tile)
```

```tsx
import { DropdownMenu } from "@nesra/ui/dropdown-menu";
import { FileGrid } from "@nesra/ui/file-grid";
import { FileTypeIcon } from "@nesra/ui/file-type-icon";
import { UtilityButton } from "@nesra/ui/utility-button";
import { EllipsisVertical } from "lucide-react";

<FileGrid aria-label="Reports">
  <FileGrid.Item>
    <FileGrid.Preview>
      <FileTypeIcon className="scale-150" type="pdf" />
    </FileGrid.Preview>
    <FileGrid.Title>
      <FileGrid.Link href="/files/brief.pdf" rel="noreferrer" target="_blank">
        Campaign brief.pdf
      </FileGrid.Link>
    </FileGrid.Title>
    <FileGrid.Meta>PDF • 2.3 MB</FileGrid.Meta>
    <FileGrid.Actions>
      <DropdownMenu>
        <DropdownMenu.Trigger
          render={<UtilityButton aria-label="Campaign brief.pdf actions" icon={<EllipsisVertical />} />}
        />
        <DropdownMenu.Content align="end">
          <DropdownMenu.Item>Rename</DropdownMenu.Item>
          <DropdownMenu.Item>Delete</DropdownMenu.Item>
        </DropdownMenu.Content>
      </DropdownMenu>
    </FileGrid.Actions>
  </FileGrid.Item>
</FileGrid>;
```

`FileGrid` and its prop types are also exported from the package root.

## Rules for each part

- `FileGrid` renders a `ul` and `FileGrid.Item` an `li`. Name the grid with `aria-label` or `aria-labelledby`.
- `FileGrid.Item` takes `selected`. It changes only the tile's look (`bg-brand-primary_subtle`) and sets `data-selected`. The application announces selection, for example with a checkbox in `FileGrid.Actions`.
- `FileGrid.Preview` is a 4:3 box. `src` is the thumbnail URL, loaded lazily and contained without cropping. An empty string counts as no thumbnail. `alt` defaults to `""` because the name already labels the tile. `children` are shown when there is no `src`, while the image loads, and when it fails to load, so always pass the file icon as `children`, even when you also pass `src`.
- `FileGrid.Title` takes an optional decorative `icon` (20px). A text name renders through `TruncatedText`, so a long name truncates with an ellipsis and shows in full in a Tooltip on hover and on keyboard focus. Do not add a `title` attribute.
- `FileGrid.Link` is the tile's only primary action. Its hit area covers the whole tile and its accessible name is the item name. It renders an `a` with native anchor props (`href`, `target`, `rel`).
  - For an item that opens in the app, such as a folder, pass `render` with the router link: `render={<RouterLink to="/files/q4" />}`. Classes and children are merged into it.
  - For a file or a saved link that opens in a new tab, use `href`, `target="_blank"`, and `rel="noreferrer"`.
- `FileGrid.Meta` is the supporting line, Text xs `text-tertiary`, such as `PDF • 2.3 MB` or a host name. It truncates.
- `FileGrid.Actions` sits over the preview's top-right corner, 16px from the tile corner, and outside the link, so the menu trigger is never nested in the link. Place it last in `FileGrid.Item`, after `FileGrid.Meta`, so screen readers read the name and meta first. Tab order is then the link, then the actions menu. Give the trigger an accessible name that includes the item name.
- Actions are hidden until the tile is hovered, focused, or has an open menu. On a device with a touch screen, including a touch laptop, or one that cannot hover, they always show. Do not add your own hover logic.

## Layout

Columns are at least 200px wide and fill the container, with 16px gaps. Below 416px of container width, two columns share the width, so a phone shows two tiles per row. A `className` gap wider than 18px brings back one column below 416px. Do not set your own `grid-template-columns`.

## Loading

`FileGrid.ItemSkeleton` is a loading tile. Render several in the grid while loading. It is hidden from assistive technology, so announce loading with a status element outside the grid that stays mounted and changes its text:

```tsx
<output aria-live="polite" className="sr-only">
  {isLoading ? "Loading files" : ""}
</output>
```

## Pitfalls

- Do not put the actions menu inside `FileGrid.Link` or before `FileGrid.Meta`: it breaks the tab order and the reading order.
- Do not make the whole tile a `button`. The link is the primary action.
- Do not pass `children` to `FileGrid.ItemSkeleton`: it takes none.
- Do not make a thumbnail the only content. Keep the file icon as the fallback so a failed image still shows the file type.

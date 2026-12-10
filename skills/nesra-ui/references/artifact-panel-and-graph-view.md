# Artifact Panel and Graph View in 2.x

Use this reference in a 2.x project when a screen needs a panel beside a chat for generated code or a document (`ArtifactPanel`), or a draggable graph of connected items such as knowledge files (`GraphView`). The two compose: a selected graph node opens its document in the panel. Docs pages: `components/artifact-panel`, `components/graph-view`. Confirm the props in the installed package before writing them.

Lymo has no design for either component. They use Nesra `Sheet`, `Button`, `CloseButton`, `UtilityButton`, the chart series, text, and border tokens. Do not restyle them and do not rebuild them with a resizable `div`, a custom drawer, or another graph library.

## Artifact Panel

### Choose it when

| Need | Use |
| --- | --- |
| Generated code, a document, or a preview beside a chat on desktop, with a drag handle | `ArtifactPanel` (`@nesra/ui/artifact-panel`) |
| The same content full-width on a phone | Nothing extra: below `mobileBreakpoint` the panel opens as a modal `Sheet` |
| A panel that overlays the page, not one in the layout | `Sheet`, not `ArtifactPanel`. The artifact panel sits in the layout and narrows the chat. |
| A button in the chat that opens the panel | `ArtifactPanel.Trigger`, or `useArtifactPanel().setOpen(true)` from a card inside a message |

### Composition

```text
ArtifactPanel.Provider
├─ your chat area (min-w-0 flex-1)
│  └─ ArtifactPanel.Trigger (optional)
└─ ArtifactPanel
   ├─ ArtifactPanel.ResizeHandle
   ├─ ArtifactPanel.Header
   │  ├─ ArtifactPanel.Title
   │  ├─ ArtifactPanel.Actions (optional)
   │  └─ ArtifactPanel.Close
   └─ ArtifactPanel.Body
```

```tsx
import { ArtifactPanel } from "@nesra/ui/artifact-panel";

export function ChatWithArtifact() {
  return (
    <ArtifactPanel.Provider className="h-screen">
      <main className="flex min-w-0 flex-1 flex-col">
        <ArtifactPanel.Trigger />
      </main>
      <ArtifactPanel>
        <ArtifactPanel.ResizeHandle />
        <ArtifactPanel.Header>
          <ArtifactPanel.Title>Release notes</ArtifactPanel.Title>
          <ArtifactPanel.Close />
        </ArtifactPanel.Header>
        <ArtifactPanel.Body>{content}</ArtifactPanel.Body>
      </ArtifactPanel>
    </ArtifactPanel.Provider>
  );
}
```

- `ArtifactPanel.Provider` renders the flex row that holds the chat and the panel, so give it a height (`h-screen`, a fixed height, or a flex parent). Give the chat area `min-w-0 flex-1` so it takes the width the panel leaves.
- `useArtifactPanel()` works in any descendant of the Provider and returns `open`, `setOpen`, `toggle`, `width`, `setWidth`, and `isMobile`.
- The Provider sets the CSS variable `--artifact-panel-width` to the rendered width.

### Width

- The width is clamped to `minWidth` (360), to `maxWidth` (960), and to the Provider width minus `minContentWidth` (400). When the Provider is too narrow for both, `minWidth` wins. The first width shown is already clamped.
- `defaultWidth` is 480. Enter on the resize handle and a double-click restore it.
- To persist the width, control it: pass `width` and `onWidthChange`. `onWidthChange` receives the clamped width after every keyboard step and on every pointer move. A saved value that is out of range for the current window is clamped before it renders, and the saved value is kept for a wider window.
- `localStorage` does not exist during a server render, so a `localStorage` width must be read in the browser only (render the panel client-only). A server-rendered app can store the width in a cookie and pass it to `width`, so the first paint already has it.
- Opening, closing, and keyboard resizing animate the width over 200ms. Dragging follows the pointer with no transition. The content keeps the full panel width while the width animates, so text and code do not reflow. Reduced motion makes it instant.

### Mobile and container breakpoints

- Below `mobileBreakpoint` (default 640px of viewport) the panel is a modal Sheet named by `ArtifactPanel.Title`, and `ArtifactPanel.ResizeHandle` is not rendered. `mobileBreakpoint={0}` keeps the desktop panel at every width.
- `responsiveTo="container"` on the Provider makes `mobileBreakpoint` measure the Provider's own width instead of the viewport. Use it when a sidebar or another panel already narrows the chat, so the panel turns into a Sheet when its container is narrow even on a wide screen. The default is `"viewport"`. The Provider's props table in the docs does not list `responsiveTo`; it is a real prop of the installed package.

### Content

- A preview in an `iframe` needs a `title`. While a drag is in progress a transparent layer covers the panel, so the iframe cannot take the pointer. Do not add your own overlay.
- Tabs that switch between a `CodeSnippet` and an `iframe` preview go inside `ArtifactPanel.Body`. Header actions go in `ArtifactPanel.Actions`, and each one needs an accessible name from the application.
- The panel is an `aside` named by `label` (default: the translatable `Artifact`). A closed panel is `inert`. If focus is inside when it closes, focus returns to `ArtifactPanel.Trigger` when one is rendered.

### Keyboard on the resize handle

`ArtifactPanel.ResizeHandle` is a WAI-ARIA window splitter (`role="separator"`, widths in px). `ArrowLeft` widens by 16px, `ArrowRight` narrows by 16px, `Shift` with an arrow changes it by 64px, `Home` sets `minWidth`, `End` sets the widest width that fits, and `Enter` restores `defaultWidth`. Built-in names (`Artifact`, `Close artifact`, `Resize artifact panel`, `Toggle artifact`) come from the nearest `NesraI18nProvider`.

## Graph View

### Choose it when

| Need | Use |
| --- | --- |
| Connected identities (files, notes, entities) as a draggable force graph with search emphasis | `GraphView` (`@nesra/ui/graph-view`) |
| A relationship flow with quantities | `SankeyChart`, not `GraphView` |
| A hierarchy to read as a list | `TreeView` |

`GraphView` is meant for up to a few hundred nodes. It draws on a WebGL canvas, so WebGL 2 is required. Its engine (Sigma) and worker load after mount, so importing the component is safe during server rendering. Render it client-only where the framework requires it.

### Usage

```tsx
import { GraphView } from "@nesra/ui/graph-view";

<GraphView
  aria-label="Knowledge files"
  nodes={[
    { id: "voice", label: "Brand voice", group: "brand" },
    { id: "launch", label: "Launch plan", group: "campaign" },
  ]}
  edges={[{ source: "voice", target: "launch" }]}
  groups={[
    { id: "brand", label: "Brand" },
    { id: "campaign", label: "Campaign" },
  ]}
  className="h-96"
/>;
```

- Give the container a height. Without one the canvas has no size. `aria-label` is required. Native `div` props and a `div` ref are supported.
- `nodes` are `{ id, label, group?, size? }`. Duplicate ids keep the first. `size` is a positive radius in pixels. Without it the radius is `5 + 2 × √degree`, so well-connected nodes are bigger.
- `edges` are `{ source, target }` and undirected. An unknown endpoint, a self loop, and a duplicate are ignored without an error, so check the ids when an edge does not show.
- `groups` are `{ id, label, color? }`. `color` is `1` to `8` for the chart series colors. Unspecified colors cycle by group order, and ungrouped nodes use series 1. When groups exist the graph draws a color-matched legend.

### Selection, search, and the panel

- Selection is controlled with `selectedNodeId` and `onSelectedNodeIdChange`, or uncontrolled with `defaultSelectedNodeId`. A click or tap selects and activates. `onNodeActivate(id)` reports click and Enter.
- `highlightedNodeIds` dims every node outside a search match. `null` or omitted turns filtering off. An empty array dims everything, so pass `null`, not `[]`, when the search box is empty.
- To open a selected document, control `selectedNodeId` and compose `ArtifactPanel` beside the graph. The application owns the document content, persistence, and panel visibility. Container resizing recenters the selected node, or fits the graph when nothing is selected, so the panel can resize without losing the selected node.
- Movement up to 4px stays a click or tap. Dragging pins a node without selecting it, and a pinned node stays where it was dropped. While a node is dragged, its neighbours follow and other nodes keep their place.
- Existing node ids keep their previous positions as the starting positions of the next layout, so adding data does not reshuffle the graph.

```tsx
const [selectedId, setSelectedId] = useState<string | null>(null);

<ArtifactPanel.Provider className="h-screen" open={selectedId !== null} onOpenChange={(open) => !open && setSelectedId(null)}>
  <main className="min-w-0 flex-1">
    <GraphView
      aria-label="Knowledge files"
      nodes={nodes}
      edges={edges}
      selectedNodeId={selectedId}
      onSelectedNodeIdChange={setSelectedId}
      className="h-full"
    />
  </main>
  <ArtifactPanel>
    <ArtifactPanel.ResizeHandle />
    <ArtifactPanel.Header>
      <ArtifactPanel.Title>{selectedLabel}</ArtifactPanel.Title>
      <ArtifactPanel.Close />
    </ArtifactPanel.Header>
    <ArtifactPanel.Body>{selectedDocument}</ArtifactPanel.Body>
  </ArtifactPanel>
</ArtifactPanel.Provider>;
```

### Keyboard and accessibility

Focus the graph, then Right or Down selects the next node in label order, Left or Up selects the previous one, and navigation wraps. Enter activates the selected node. Arrow keys never activate. Escape clears the selection. A polite status announces the selected label, group, and pluralised connection count. Zoom and fit controls are labelled buttons. Camera transitions respect reduced motion, and reduced motion turns off the slow drift of resting nodes. A graph is not a reading surface, so provide document content outside the canvas when people need to read or edit it.

### Motion facts to expect

The layout runs for 1.6 seconds after the data changes, and for the whole drag, then settles 1 second after release. Overlapping nodes move apart when the layout stops. At rest each node drifts within 0.5% of the graph's extent without changing stored positions, so a graph that is slightly moving is not a bug.

## Pitfalls

- Give `GraphView` and `ArtifactPanel.Provider` a height: both size themselves from their container.
- Passing `highlightedNodeIds={[]}` for "no search" dims the whole graph. Pass `null`.
- `onWidthChange` fires on every pointer move of a drag. Keep the handler cheap, for example one storage write, and do not trigger a data fetch from it.
- Do not mount the Sheet version yourself for mobile. The panel switches by itself at `mobileBreakpoint`.

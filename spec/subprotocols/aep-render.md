# Sub-Protocol `aep-render` — Rapid Render Engine & AEP Browser

**Protocol ID:** `aep-render` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-render"]`  
**Negotiable Features:** `boxLayout`, `semanticTokens`, `universalViews`, `navigation`, `liveDiff`, `svgTarget`, `textTarget`, `rasterTarget`, `hitTesting`

`aep-render` specifies AEP's deterministic **Rapid Render Engine**—a zero-HTML, zero-CSS, zero-page-script layout and rendering engine designed to power **agent-friendly AEP Browsers** and unified human/agent viewports. Any AEP tree (`ui/*`, `db/*`, `data/*`, `storage/*`, `api/*`, `term/*`, `channel`) renders directly in a single linear pass into an interactive human surface and exact-coordinate agent groundings.

Related documents: [02 — Tree Nodes & Data Model](../02-tree-nodes.md) | [UI Surfaces & Unified Rendering](./aep-ui.md) | [Virtual Terminal & Command Sessions](./aep-terminal.md) | [Objects, Directories, Prefix Trees & Substructures](./aep-storage.md) | [Databases, Schemas & Partial Views](./aep-db.md)

---

## 1. Design Philosophy: Zero HTML, Zero CSS, Zero DOM Soup

Traditional browsers parse complex HTML, cascading CSS rules, arbitrary floats/z-index stacking, and untrusted JavaScript just to draw a form or table—making UI slow for lightweight runtimes and brittle or deceptive for AI agents.

`aep-render` replaces HTML/CSS with:
1. **Single-Pass Box & Grid Layout (`O(N)`)**: Deterministic geometry computed directly from `NodeKind`, `TypeTag`, `properties.bounds`, and constrained `properties.layout`.
2. **Constrained Semantic Tokens**: Intent-based appearance hints (`primary`, `danger`, `muted`, `compact`) rendered by the browser's own theme—eliminating arbitrary stylesheets.
3. **Universal Auto-Views**: Every AEP `NodeKind`—even headless `api`, `database`, `object`, and `term/session` trees with zero `aep-ui` nodes—has a canonical visual browser presentation.
4. **One Shared Coordinate Tree**: Both the interactive human browser viewport and `data.render` agent outputs (`image/svg+xml`, `text/x-aep-layout`, cropped/resized rasters + `pathMap`) compute from the exact same layout boxes.

---

## 2. Deterministic Single-Pass Box & Grid Layout (`"boxLayout"`)

Nodes MAY attach `properties.layout` to control spatial arrangement without stylesheets:

```json
{
  "flow": "horizontal",
  "gap": 8,
  "padding": { "top": 12, "right": 12, "bottom": 12, "left": 12 },
  "width": "fill",
  "height": "hug",
  "flex": 1,
  "align": "center",
  "justify": "space-between",
  "scroll": "vertical"
}
```

| Field | Allowed Values | Semantics |
| --- | --- | --- |
| `flow` | `"vertical" \| "horizontal" \| "grid" \| "split" \| "wrap"` | Child stacking/grid direction (`grid` uses `properties.columns`/`rows`). |
| `gap` / `padding` | `NonNegNumber` or `{ top, right, bottom, left }` | Spacing in density-independent logical units (`dp`). |
| `width` / `height` | `NonNegNumber \| "fill" \| "hug"` | Explicit size, expand to parent track, or shrink-wrap intrinsic content (`minWidth`/`maxWidth`/`minHeight`/`maxHeight` optional). |
| `flex` | `NonNegNumber` | Proportional weight along parent `flow` axis. |
| `align` / `justify` | `"start" \| "center" \| "end" \| "stretch" \| "space-between"` | Cross-axis and main-axis alignment. |
| `scroll` | `"none" \| "vertical" \| "horizontal" \| "both"` | Scrollable viewport; `data/table` and `data/collection` MUST virtualize rows/items against `state.view`. |

If `properties.bounds` is supplied by a native host window, the engine anchors to `bounds` directly; otherwise it resolves boxes top-down in a single measure-and-arrange pass.

---

## 3. Constrained Semantic Tokens & Anti-Spoofing Invariants (`"semanticTokens"`)

Nodes MAY declare `properties.appearance`:
- `variant`: `"default" | "primary" | "secondary" | "muted" | "success" | "warning" | "danger"`
- `emphasis`: `"subtle" | "normal" | "strong"`
- `density`: `"compact" | "comfortable"`
- `monospace`: `boolean`, `border`: `boolean`

### Mandatory Anti-Spoofing & Anti-Injection Invariants
1. **Structural Visibility Floor**: Renderers MUST enforce minimum readable typography sizes and minimum contrast ratios from the user's browser theme. Trees MUST NOT express `0px` hidden text, zero-opacity overlays, negative off-screen coordinates, or matching foreground/background camouflage text.
2. **Secret Masking**: `input/password` values MUST always render as `"••••"`.
3. **Trusted Browser Chrome Separation**: Address bars, mount badges, `ELEVATION_REQUIRED` prompts, and `approval.request` HITL dialogs MUST render in trusted browser chrome strictly outside `Body` content so an upstream provider can never spoof an approval dialog.

---

## 4. Universal Node Auto-Views (`"universalViews"`)

When browsing any AEP endpoint—even headless backends without `aep-ui` markup—a compliant Rapid Render Engine automatically synthesizes interactive views per `NodeKind`:

| `NodeKind` / Domain | Built-In Browser Presentation |
| --- | --- |
| `ou` / `aep-mesh` | Navigation breadcrumbs, mount status badges (`healthy`/`degraded`), and split directory/tree pane. |
| `api` / `endpoint` | Interactive operation cards auto-generated from `MethodDecl.inputSchema`, `sideEffects`/`elevation` badges, Execute button, and live JSON/table result viewer. |
| `database` / `data` | Schema inspector (`db/*-def`), virtualized `data/table` / `data/keyval` grid, interactive `state.view` filter/sort/pagination toolbar (`filter`, `sort`, `query`). |
| `object` (`aep-storage`) | Directory/prefix breadcrumb explorer, metadata header (`sizeBytes`, `mediaType`, `locality`), inline text/image/media preview, and clickable `substructure/*` outline (`heading`, `segment`, `frame`, `page`). |
| `interface` (`term/session`) | Structured `term/command` timeline (command badge, `cwd`, `exitCode` pill, collapsible `stdout`/`stderr`) + live `term/screen` character grid (`monospace: true`). |
| `interface` / `element` (`aep-ui`) | Native rapid box-layout rendering of `layout/*`, `doc/*`, `view/*`, `input/*`, `control/*`, and `component`. |
| `channel` (`aep-stream`) | Live video/canvas/audio viewport or `ChannelEvent` log stream with built-in `channel.configure` sliders (`volume`, `resolution`, `frameRate`) and `record`/`snapshot` buttons. |

---

## 5. `aep://` Navigation, Live Diffs & Dual Human/Agent Outputs

- **`aep://` Addressing (`"navigation"`)**: Browsers navigate canonical URIs `aep://<connection-or-host[:port]><path>[#uid=<uid>]`, maintaining back/forward history and multi-mount workspace tabs.
- **Incremental Live Patching (`"liveDiff"`)**: `node.added`, `node.updated`, `node.moved`, `node.removed`, and `mount.*` events invalidate only the affected layout subtree.
- **Shared Target Outputs & Hit-Testing**:
  - **Human Viewport**: Native GPU/2D canvas or TUI widget tree.
  - **Agent Groundings (`data.render`)**: Produces `image/svg+xml` (with `data-aep-path`), `text/x-aep-layout` (compact ASCII box diagram), or cropped/resized `image/png`/`jpeg`/`webp` paired with `pathMap` (`#1`, `#2`, ...).
  - **Hit-Testing (`"hitTesting"`)**: `render.hitTest({ path?, x, y, coordSpace? }) -> { path: Path, uid?: string, kind: NodeKind, bounds }` maps any pointer/pixel coordinate directly back to the owning AEP node.

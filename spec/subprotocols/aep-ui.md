# Sub-Protocol `aep-ui` — UI Surfaces & Unified Rendering

**Protocol ID:** `aep-ui` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-ui"]`  
**Negotiable Features:** `renderMinimal`, `renderExpress`, `renderFull`, `crop`, `resize`, `quality`, `annotatePaths`, `clientMinimalSynth`

`aep-ui` defines visual surfaces (`Interface`), **pure spatial/prose structure (`StructureElement`)** cleanly separated from `DataContainer` datasets, composite `ComponentElement`s, rich `DocumentElement`s, read-only `ViewElement`s, stateful `EditableElement`s, stateless `ControlElement`s, and the **unified `data.render(target, settings)`** operation with `crop`, `resize`, and `quality`.

Related documents: [01 — Formal Grammar](../01-formal-grammar.md) | [02 — Tree Nodes & Data Model](../02-tree-nodes.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [Rapid Render Engine & AEP Browser](./aep-render.md) | [Virtual Terminal & Command Sessions](./aep-terminal.md) | [Streaming Channels & Media Controls](./aep-stream.md)

---

## 1. UI Node Semantics & Pure Structure Separation

1. **`Interface` (`kind = "interface"`)**:
   - Nestable visual/interactive surface (`ui/display`, `ui/window`, `ui/dialog`, `ui/page`, `ui/tray`, `ui/hud`, `ui/iframe`). Headless or PTY-based terminal sessions use `term/session` in [Virtual Terminal & Command Sessions](./aep-terminal.md).
   - Supports `locality = "physical"` (e.g., physical monitor `ui/display`) or `"logical"` (virtual workspace `ui/window`, `ui/page`).
2. **`StructureElement` (`kind = "structure"`) — Pure Layout & Flow Prose Only**:
   - Strictly represents visual/spatial arrangement (`layout/stack`, `layout/grid`, `layout/split`, `layout/section`, `layout/panel`, `layout/toolbar`, `layout/tab-bar`, `layout/tab`) and document flow prose (`doc/heading`, `doc/paragraph`, `doc/list`, `doc/list-item`, `doc/blockquote`, `doc/code-block`).
   - Datasets, tables, forms, key-value maps, and database records use `DataContainer` (`kind = "data"`), keeping visual layout cleanly decoupled from structured data.
3. **`ComponentElement` (`kind = "component"`)**:
   - Composite widgets (e.g., `media/video-player`, `ui/code-editor`, `ui/file-tree`) that encapsulate standard child primitives alongside owned `Channel`s bound via `state.channelRef`.
4. **`DocumentElement` (`kind = "document"`)**:
   - Rich flow document (`doc/rich-text`, `doc/markdown`, `doc/page-doc`). When `properties.editable = false` (default), acts as a rich viewer (with embedded `data/form` or `editable` children still interactive); when `true`, exposes `state.selection`, `state.dirty`, and `edit` / `write`.
5. **`ViewElement` (`kind = "view"`), `EditableElement` (`kind = "editable"`), `ControlElement` (`kind = "control"`)**:
   - `view/*`: Strictly read-only presentation (`view/text`, `view/image`, `view/video-surface`, `view/canvas`).
   - `input/*`: All stateful modifiable controls (`input/text`, `input/checkbox`, `input/switch`, `input/select`, `input/slider`, `input/voice`) mutated via `write` / `edit` (or alias `setValue`).
   - `control/*`: Strictly stateless triggers (`control/button`, `control/menu-item`, `control/link`) actuated via `invoke`.

---

## 2. Simplified Unified `data.render(target, settings)`

Instead of splitting rendering options across separate `data.getBinary` capture flags and fixed mode endpoints, `aep-ui` standardizes **one `data.render` RPC** (and optional node shortcut `render` via `node.invoke`) taking a target node and a uniform `settings` object:

- **Targetable Nodes**: Visual `Interface` and `Element` nodes, plus renderable `ObjectNode`s (`object/image`, `object/document`, `substructure/page`, `substructure/frame`, `substructure/region`). Non-visual nodes (`Api`, `Endpoint`, `Database`) MUST be rejected with `INVALID_PARAMS`.
- **Params**:
  - `path?`: `Path`
  - `uid?`: `string` (`followMoves?: boolean` defaults to `true`)
  - `grantId?`: `string`
  - `settings?`: `RenderSettings`:
    - `fidelity?`: `"minimal" | "express" | "full"` (defaults to `"minimal"`):
      - `"minimal"`: Schematic wireframe (boxes, labels, values, masked passwords, path callout markers). Executable client-side or server-side.
      - `"express"`: Fast native layout render (typography, colors, borders, primary icons; skips expensive shaders, blurs, and live video textures).
      - `"full"`: Pixel-exact raster capture of the composited surface or rendered object page/frame.
    - `format?`: `MimeTypeTag` (e.g., `"image/svg+xml"`, `"image/png"`, `"image/jpeg"`, `"image/webp"`, `"text/x-aep-layout"`).
    - `quality?`: `PositiveInteger` (`1..100`, used for lossy raster formats like JPEG/WebP; values outside `1..100` fail with `INVALID_PARAMS`).
    - `crop?`: `{ x: number, y: number, width: number, height: number, coordSpace?: "pixel" | "normalized" }` (renders only the specified sub-region; invalid bounds fail with `INVALID_PARAMS`).
    - `resize?`: `{ width?: PositiveInteger, height?: PositiveInteger, scale?: NonNegNumber, fit?: "contain" | "cover" | "stretch" }` (post-crop output scaling).
    - `maxDepth?`: `NonNegInteger` (bounds subtree traversal depth during `"minimal"` synthesis).
    - `annotatePaths?`: `boolean` (assigns sequential callout markers `"#1"`, `"#2"` mapped to canonical `Path`s).
- **Result**:
  - `path`: `Path`, `resolvedPath?`: `Path`
  - `fidelity`: `"minimal" | "express" | "full"`
  - `mediaType`: `MimeTypeTag`
  - `dimensions?`: `{ width: number, height: number }`
  - `reference?`: `BinaryRef`
  - `data`: `bytes | base64 | string`
  - `pathMap?`: `Record<string, Path>` (present when `annotatePaths = true`)

If the requested `fidelity`, `crop`, or `resize` is not advertised in `Head["aep.protocols"]["aep-ui"].features`, the server MUST reject with `UNSUPPORTED_CAPABILITY`.

---

## 3. Normative Client-Side `minimal` Synthesizer & Rapid Render Integration

When `clientMinimalSynth` is enabled (or server-side rendering is unavailable), an AEP client synthesizes `fidelity = "minimal"` locally with zero Data-Plane pixel transfer. Clients implementing the full zero-HTML/zero-CSS browser engine follow [Rapid Render Engine & AEP Browser](./aep-render.md), which shares the exact same coordinate model:

1. **Geometry & Crop/Resize**: Place nodes using `properties.bounds` (or deterministic auto-layout: vertical stack, horizontal flow for `layout/stack`, uniform tracks for `layout/grid` and `data/table`), then apply `settings.crop` and `settings.resize` in the requested coordinate space.
2. **Semantic Primitive Rules**:
   - `interface` / `layout/section` / `data/form` / `data/table`: Outer frame with header showing `properties.title` (or `node.id`) and `type`.
   - `view`: Textual nodes show truncated `state.value` or `properties.label`; media views show `[IMAGE: ...]`, `[VIDEO: ...]`, or `[CANVAS: ...]`.
   - `editable`: Input box with `properties.label` and `state.value` (or dimmed `properties.placeholder`). `type = "input/password"` MUST mask `state.value` as `"••••"` and MUST NOT render raw secret characters.
   - `control`: Interactive pill/button containing `properties.label` (dimmed when `properties.disabled = true`).
3. **Path Callouts**: When `annotatePaths = true`, assign `#1`, `#2`, ... to interactive/annotated descendants and return `pathMap`.

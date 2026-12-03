# 02 — Tree Nodes & Data Model

This document specifies the normative semantics of `Root`, `Head`, `Body`, uniform `NodeHeader`, the 14 `NodeKind`s, `Locality` (`physical` vs. `logical`), MIME-style `TypeTag`s (`main/subtype`), pure `structure` vs. `data` containers, the **Normative Standardized Method Vocabulary**, and Data-Plane references (`BinaryRef` & `StreamRef`).

Related documents: [00 — Overview](./00-overview.md) | [01 — Formal Grammar](./01-formal-grammar.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [04 — Transport & Security in Transit](./04-transport-and-security.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md)

---

## 1. `Root`, `Head`, and `Body`

Every AEP projection—whether an upstream provider tree or an optional downstream exported tree—is rooted at a single `Root` object containing two distinct partitions:

- **`Head` (`Meta*`)**: Session-wide metadata describing the protocol version, tree type, negotiated sub-protocols and capabilities, server identity, downstream/upstream lineage (`aep.priorNodes`), session role/concurrency state, security/authentication state, and clock metadata.
- **`Body` (`(OU | Interface | Api | Database | DataContainer | ObjectNode | Channel)*`)**: The live navigable I/O DAG composed of containers, programmatic APIs, databases, data containers, objects, UI elements, and streaming channels.

### Standard Reserved `Head` Keys

`Head` is an open `Meta` map keyed by `NamespacedIdent`. Core AEP reserves the following `aep.*` keys inside `Head`:

| Key | Value Shape | Semantics |
| --- | --- | --- |
| `aep.protocolVersion` | `string` | Active negotiated protocol version (e.g., `"0.2.0-beta.0"`). |
| `aep.treeType` | `TreeType` (`MimeTypeTag`) | Macro classification of this `Root` tree (e.g., `"env/composite"`, `"env/desktop"`, `"env/robotics"`, `"storage/prefix-tree"`, `"db/relational"`, `"api/service"`, `"hooks/downstream"`). |
| `aep.serverInfo` | `{ name, version, description? }` | Owning peer identity and build version. |
| `aep.protocols` | `Record<ProtocolId, ProtocolDescriptor>` | Negotiated suite sub-protocols (`aep-core`, `aep-mesh`, `aep-stream`, `aep-ui`, `aep-render`, `aep-terminal`, `aep-storage`, `aep-db`, `aep-script`, `aep-identity`, `aep-access`) with per-protocol `version` and granular `features` for partial-support detection. See [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md). |
| `aep.capabilities` | `CapabilitiesObject` | Fine-grained core capabilities (active `nodeKinds`, query flags, rendering modes, session/resumption parameters, security modes). |
| `aep.priorNodes` | `PriorNode[]` | Ordered lineage of downstream hops (`priorNodes[0]` = origin client, `priorNodes[last]` = immediate caller) when projected via `aep-mesh`. |
| `aep.vocabularies` | `string[]` | Optional domain vocabulary namespaces projected in `Body` (e.g., `["desktop", "web", "robotics", "cloud"]`). |
| `aep.session` | `{ sessionId, role, policy }` | Active session role (`"controller" \| "observer"`) and concurrency policy. |
| `aep.security` | `{ mode, principal?, sessionAuthenticated?, elevation?, reserved? }` | Active transport/app authentication mode, verified principal/scopes, and active elevation grant summary ([04 — Transport & Security in Transit](./04-transport-and-security.md)). |
| `aep.clock` | `{ nowMs?, monotonicMs?, epoch?, timeZone? }` | Optional server clock metadata for aligning event timestamps and `stream+seek` offsets. |

Peers MAY emit additional custom namespaced keys in `Head` (e.g., `vendor.buildId`). Updates to `Head` push via `head.updated` ([03 — Control & Data Planes](./03-control-and-data-planes.md)).

---

## 2. Canonical Path Addressing (`Path`) & DAG Identity

Every reachable node inside `Body` is addressed by a canonical **`Path`**:

- `"/"` addresses `Body` itself (the virtual root container of top-level nodes).
- `"/segment"` and `"/seg1/seg2/..."` address descendants by joining `NodeId` values with `"/"`.
- Each `NodeId` MUST match `[A-Za-z0-9._-]+`, MUST NOT equal `"."` or `".."`, and MUST be unique among its siblings within the same parent.
- **DAG Aliasing**: In a Rooted DAG ([Mesh, DAG Routing & Dynamic Mounts](./subprotocols/aep-mesh.md)), a shared upstream node MAY appear under more than one `Path`. Callers detect aliases via matching origin identity (`uid` + `meta["aep.origin"]`).

---

## 3. Uniform `NodeHeader` & The Node Object Model

Every node in `Body` acts as a uniform **object** exposing declarative `properties`, live runtime `state`, invokable `methods`, asynchronous `events`, optional auxiliary `meta`, and optional `locality`:

| Field | Grammar Symbol | Required | Description |
| --- | --- | --- | --- |
| `id` | `NodeId` | Yes | Unique identifier within the parent scope (`Segment`). |
| `uid` | `NodeUid` | No | Optional logical identifier surviving `node.moved` path relocations and mount rebalancing. |
| `kind` | `NodeKind` | Yes | Discriminant: `"ou"`, `"interface"`, `"api"`, `"endpoint"`, `"database"`, `"data"`, `"object"`, `"structure"`, `"component"`, `"document"`, `"view"`, `"editable"`, `"control"`, or `"channel"`. |
| `type` | `TypeTag` | No | MIME-style `main/subtype[+suffix]` tag (e.g., `"ui/window"`, `"db/relational"`, `"storage/prefix"`, `"object/video"`, `"input/text"`, `"control/button"`). |
| `locality` | `Locality` | No | `"physical"` (hardware/host/disk/display/limb) or `"logical"` (virtual folder/prefix/schema/layout/form). |
| `revision` | `Revision` | No | Optional monotonically increasing integer incremented on `state` or `properties` mutations (`expectedRevision`). |
| `properties` | `Property*` | No | Open `Key -> Value` map carrying declarative configuration, layout hints, schema metadata, and capability descriptors. |
| `state` | `State` | No | Live runtime state, mutable values, partial `view` descriptor (`ViewState`), and typed Data-Plane bindings (`binaryRef`, `channelRef`). |
| `methods` | `MethodDecl[]` | No | Invokable methods attached to this node (via `node.invoke`). |
| `events` | `EventDecl[]` | No | Asynchronous semantic events emitted via `node.event`. |
| `meta` | `Meta*` | No | Auxiliary vendor, origin, mount, diagnostic, or platform-handle annotations (e.g., `aep.mount`, `aep.origin`, `desktop.hwnd`, `robotics.frameId`). |
| `hasChildren` | `LazyFlag` | No | When `true` on a container or `ObjectNode`, indicates unmaterialized children loadable via `node.loadChildren`. MUST NOT be `true` on `Channel`. |

### Standard `properties` Keys

| Property Key | Value Shape | Applicability | Description |
| --- | --- | --- | --- |
| `title` | `string` | `Interface`, `Api`, `Database`, `DataContainer`, `ObjectNode`, `StructureElement`, `DocumentElement` | Human/agent-readable title or caption. |
| `label` | `string` | `Control`, `Editable`, `View`, `DataContainer` | Short label associated with a primitive control, field, or column. |
| `description` | `string` | Any node | Natural-language description of role, constraints, or semantics. |
| `altText` | `string` | `View`, `Editable`, `Control`, `ObjectNode`, `Channel` | Alternative text for visual, audio, media, or sensor nodes. |
| `treeType` | `TreeType` (`MimeTypeTag`) | Container / mount anchor | Subtree classification hint (e.g., `"storage/prefix-tree"`, `"db/relational"`). |
| `protocols` | `Record<ProtocolId, ProtocolDescriptor>` | Container / mount anchor | Sub-protocol capabilities scoped to this subtree. |
| `engine` | `string` | `Database` | Backing database engine (e.g., `"postgres"`, `"mysql"`, `"sqlite"`, `"mongodb"`, `"redis"`). |
| `layout` | `LayoutSpec` | Visual nodes (`aep-render`) | Single-pass box/grid layout (`flow`, `gap`, `padding`, `width`, `height`, `flex`, `align`, `justify`, `scroll`). |
| `appearance` | `AppearanceSpec` | Visual nodes (`aep-render`) | Constrained semantic styling (`variant`, `emphasis`, `density`, `monospace`, `border`). |
| `bounds` | `{ x, y, width, height, coordSpace? }` | Spatial nodes (`Interface`, `Element`, `substructure/region`) | Bounding rectangle (`x >= 0`, `y >= 0`, `width >= 0`, `height >= 0`); negative coordinates are not permitted, so providers with multiple displays MUST express each display in its own `coordSpace` (origin at that display's top-left) or use normalized coordinates. MUST NOT be set on `Api`, `Endpoint`, or `Database`. |
| `capture` | `{ binary: boolean, mediaType?: MediaType, refId?: string, regionSupported?: boolean, fidelities?: RenderFidelity[] }` | Visual nodes (`Interface`, `Element`, `ObjectNode`) | Opt-in discrete capture capability. MUST NOT be set on `Api`, `Endpoint`, or `Database`. |
| `version` | `string` | `Api`, `Endpoint`, `Database`, `OU` | Semantic service, engine, or schema version. |
| `rateLimit` | `{ requestsPerSecond?: number, burst?: number }` | `Api`, `Endpoint`, `Database`, `Channel` | Advisory rate limit metadata. |
| `elevation` | `ElevationSpec` | Any node | Declarative step-up elevation requirement inherited by descendants unless overridden ([04 — Transport & Security in Transit](./04-transport-and-security.md)). |
| `disabled` | `boolean` | `Element`, `Interface`, `Channel` | Node is present but currently inactive. |
| `readonly` | `boolean` | `Editable`, `Document`, `Database`, `DataContainer`, `ObjectNode` | Rejects mutating operations. |
| `required` | `boolean` | `Editable`, `data/field` | Value required before form/record submission. |
| `placeholder` | `string` | `Editable` | Placeholder hint when empty. |
| `mediaType` | `MediaType` | `View`, `Editable`, `Document`, `ObjectNode`, `Component` | MIME type of inline or referenced payload. |
| `temporalMode` | `"static" \| "dynamic"` | `View`, `ObjectNode` | `"static"` for point-in-time values; `"dynamic"` for live updates via `node.updated`. |
| `valueSchema` | `SchemaObject` | `Editable`, `DataContainer`, `Component` | JSON Schema validating `state.value`. |
| `editable` | `boolean` | `Document` | `false` (default) for read-only prose; `true` for rich-text editors. |
| `modal` | `boolean` | `Interface` (`ui/dialog`) | Whether dialog blocks interaction with parent/sibling surfaces. |
| `orientation` | `"horizontal" \| "vertical"` | `Structure` (`layout/stack`, `layout/split`), `Editable` (`input/slider`) | Primary layout or control axis. |
| `rows` / `columns` | `PositiveInteger \| Array` | `Structure` (`layout/grid`), `DataContainer` (`data/table`) | Grid track definitions or column schema hints. |
| `labels` | `Record<string, string \| number \| boolean>` or `{ key, value, description? }[]` | Any node | Auxiliary semantic labels for filtering and discovery. |

### Standard `state` Keys & `ViewState`

`state` captures live observable values, partial projection metadata (`state.view`), and Data-Plane references (`State ::= StateField* BinaryRef? ChannelRef? ViewState?`):

| State Key | Value Shape | Applicability | Description |
| --- | --- | --- | --- |
| `value` | `Value` | `View`, `Editable`, `DataContainer`, `ObjectNode`, `Component`, `Endpoint` | Current readable payload (scalar, record, document, KV entry). |
| `binaryRef` | `BinaryRef` | `View`, `ObjectNode`, `DataContainer`, `Component` | Discrete binary payload handle resolved via `data.getBinary`. |
| `channelRef` | `ChannelRef` (`Path`) | `View`, `Editable`, `Component`, `ObjectNode` | `Path` referencing a `Channel` node bound to this node. |
| `view` | `ViewState` | `DataContainer` (`data/table`, `data/collection`, `db/results`, `storage/*`) | Partial projection state: `{ isPartial, filter?, sort?, projection?, offset?, limit?, cursor?, materializedCount, totalCount? }`. |
| `focused` | `boolean` | `Interface`, `Element` | Active keyboard/input focus. |
| `pressed` | `boolean` | `Control` | Transient press state during actuation (never persistent toggles). |
| `valid` | `boolean` | `Editable`, `DataContainer` (`data/form`), `Component` | Validation status. |
| `validationMessage` | `string` | `Editable`, `DataContainer` (`data/form`) | Validation error or hint. |
| `dirty` | `boolean` | `Editable`, `Document`, `DataContainer` (`data/form`) | Uncommitted local edits. |
| `expanded` | `boolean` | `Structure`, `Editable`, `ObjectNode` | Expansion/collapse state. |
| `selected` | `boolean` | `DataContainer` (`data/row`), `Element`, `ObjectNode` | Selection state. |
| `windowState` | `"normal" \| "minimized" \| "maximized" \| "fullscreen"` | `Interface` (`ui/window`) | Window presentation state. |
| `open` | `boolean` | `Interface` (`ui/dialog`), overlays | Overlay open state. |
| `playbackState` | `"idle" \| "playing" \| "paused" \| "buffering" \| "ended" \| "error"` | `Component`, `Channel` | Media playback/stream state. |
| `positionMs` | `NonNegNumber` | `Component`, `View`, `Channel` | Current timeline position in milliseconds. |
| `selection` | `{ start, end, anchorPath?, focusPath? }` | `Editable`, `Document` | Active caret or range selection. |
| `status` | `"healthy" \| "degraded" \| "unavailable" \| "rate-limited"` | `Api`, `Endpoint`, `Database`, `OU` | Operational availability status. |

### `MethodDecl` & `EventDecl` Contracts

- **`MethodDecl`**: `{ name: Name, description?: string, inputSchema?: SchemaObject, outputSchema?: SchemaObject, mode?: "request-response" | "notification", sideEffects: "none" | "read" | "write", elevation?: ElevationSpec, meta?: MetaMap }`. Unannotated custom methods MUST default to `sideEffects: "write"`.
- **`EventDecl`**: `{ name: Name, description?: string, payloadSchema?: SchemaObject, meta?: MetaMap }`.

---

## 4. Overview of the 14 `NodeKind`s (Pure Structure vs. Data & Locality)

| `NodeKind` | Sub-Protocol | Purpose & Key Distinctions |
| --- | --- | --- |
| `ou` | `aep-core` | Organizational or physical/logical subsystem container (`env/host`, `env/os`, `env/app`, `env/workspace`, `robotics/body`). |
| `interface` | `aep-ui` / `aep-terminal` | Interactive/visual surface (`ui/display`, `ui/window`, `ui/dialog`, `ui/page`) or virtual terminal session (`term/session`). |
| `api` | `aep-core` | Headless programmatic service root (`api/service`, `api/rest`, `api/rpc`, `api/graphql`, `api/webhook`, `api/toolset`). No visual `bounds` or `capture`. |
| `endpoint` | `aep-core` | Addressable route, resource, collection, or operation (`api/resource`, `api/collection`, `api/operation`). No visual `bounds` or `capture`. |
| `database` | `aep-db` | Database engine/catalog root (`db/relational`, `db/document`, `db/keyval`). See [Databases, Schemas & Partial Views](./subprotocols/aep-db.md). |
| `data` | `aep-core` / `aep-db` | **Data Container** for schema definitions (`db/table-def`, `db/column-def`, `db/keyspace-def`), datasets (`data/table`, `data/collection`, `data/map`, `data/form`), records/KV (`data/record`, `data/document`, `data/keyval`, `data/field`), and `db/query` / `db/results` with `state.view`. |
| `object` | `aep-storage` | **Object & Storage Node** for directories (`storage/directory`), prefix trees (`storage/bucket`, `storage/prefix`), discrete files/objects (`object/file`, `object/video`, `object/document`), and optional substructures (`substructure/*`). See [Objects, Directories, Prefix Trees & Substructures](./subprotocols/aep-storage.md). |
| `structure` | `aep-ui` | **Pure Structure Container**: strictly spatial layout (`layout/stack`, `layout/grid`, `layout/split`, `layout/section`) and prose blocks (`doc/heading`, `doc/paragraph`, `doc/list`). Separated cleanly from `data` containers. |
| `component` | `aep-ui` | Composite widget encapsulating primitives and owned `Channel`s (`media/video-player`, `ui/code-editor`, `robotics/arm-module`). |
| `document` | `aep-ui` | Rich viewable/editable flow document (`doc/rich-text`, `doc/markdown`). |
| `view` | `aep-ui` | Read-only presentation primitive (`view/text`, `view/image`, `view/video-surface`, `view/canvas`). |
| `editable` | `aep-ui` | Stateful modifiable input (`input/text`, `input/checkbox`, `input/select`, `input/slider`, `input/voice`). |
| `control` | `aep-ui` | Stateless action trigger (`control/button`, `control/menu-item`, `control/link`). |
| `channel` | `aep-stream` | Strict leaf continuous/seekable binary or structured-event stream (`sense`, `act`, `duplex`). See [Streaming Channels & Media Controls](./subprotocols/aep-stream.md). |

> **Physical vs. Logical (`locality`)**: Any container or device node MAY declare `locality = "physical"` (e.g., an actual monitor `ui/display`, a physical SSD `storage/volume`, a robot limb `robotics/limb`, or a hardware microphone) or `locality = "logical"` (e.g., a virtual workspace `env/workspace`, an S3 bucket `storage/bucket`, a Postgres schema `db/schema`, or a layout `layout/grid`).

---

## 5. Normative Standardized Method Vocabulary (`node.invoke`)

To enable zero-shot autonomous operation across APIs, storage, databases, and UI nodes without ad-hoc per-provider verb invention, AEP standardizes thirteen core method names invokable via `node.invoke`:

| Method | `sideEffects` | Applicable Kinds | Standard `params` Shape | Standard `result` Shape |
| --- | --- | --- | --- | --- |
| `read` | `"read"` | `data`, `object`, `endpoint`, `view`, `editable`, `document` | `{ fields?: string[], offset?: number, length?: number, format?: MediaType }` | `{ value?: Value, binaryRef?: BinaryRef, meta?: MetaMap }` |
| `write` | `"write"` | `editable`, `data`, `object`, `endpoint`, `document` | `{ value?: Value, binaryRef?: BinaryRef, overwrite?: boolean }` | `{ written: boolean, revision?: number }` |
| `edit` | `"write"` | `data`, `object`, `editable`, `document`, `endpoint` | `{ operations: Array<{ op: "set"\|"unset"\|"replaceRange"\|"insert"\|"splice"\|"merge"\|"increment", field?: string, start?: number, end?: number, value?: Value }> }` | `{ edited: boolean, revision?: number }` |
| `create` | `"write"` | `database`, `data`, `object`, `endpoint`, `ou` | `{ id?: Segment, kind?: NodeKind, type?: TypeTag, locality?: Locality, properties?: Object, value?: Value, binaryRef?: BinaryRef }` | `{ path: Path, uid?: string, node?: Node }` |
| `list` | `"read"` | `database`, `data`, `object`, `endpoint`, `ou` | `{ prefix?: string, delimiter?: string, filter?: FilterExpr, sort?: SortSpec[], cursor?: string, limit?: number }` | `{ items: Node[], prefixes?: string[], nextCursor?: string, totalCount?: number }` |
| `query` | `"read"` | `database`, `data`, `object`, `endpoint` | `{ statement?: string, dialect?: string, params?: Value, filter?: FilterExpr, sort?: SortSpec[], projection?: string[], offset?: number, cursor?: string, limit?: number, materializeResults?: boolean }` | `{ items?: Value[], nodes?: Node[], resultsPath?: Path, view?: ViewState, totalCount?: number, nextCursor?: string }` |
| `filter` | `"write"` \| `"read"` | `data`, `object` | `{ filter: FilterExpr \| null }` | `{ view: ViewState }` |
| `sort` | `"write"` \| `"read"` | `data`, `object` | `{ sort: SortSpec[] }` | `{ view: ViewState }` |
| `remove` | `"write"` | `data`, `object`, `endpoint`, `ou` | `{ recursive?: boolean, force?: boolean }` | `{ removed: boolean, path: Path }` |
| `removeMany` | `"write"` | `database`, `data`, `object`, `endpoint` | `{ ids?: Segment[], paths?: Path[], filter?: FilterExpr, limit?: number, dryRun?: boolean }` | `{ removedCount: number, removedPaths?: Path[], dryRun?: boolean }` |
| `copy` | `"write"` | `object`, `data`, `endpoint` | `{ toPath: Path, targetRoute?: RouteTarget, overwrite?: boolean }` | `{ path: Path, uid?: string }` |
| `move` | `"write"` | `object`, `data`, `endpoint` | `{ toPath: Path, targetRoute?: RouteTarget, overwrite?: boolean }` | `{ fromPath: Path, toPath: Path, uid?: string }` |
| `invoke` | `"write"` \| `"read"` \| `"none"` | `control`, `endpoint` | `{ args?: Value }` (or domain-specific object) | `{ result?: Value }` |

*(Note: `increment` adds the numeric `value` (default `1`, MAY be negative) to the numeric `field` atomically; a missing field is treated as `0`, and a non-numeric field or `value` fails with `INVALID_PARAMS`. Nodes that cannot guarantee atomicity MUST NOT advertise support for it.)*

*(Note: `EditableElement` implementations MAY additionally expose `setValue` as a compatibility alias for `write` and convenience methods `toggle`, `clear`, or `replaceRange`. Media nodes under `aep-stream` additionally standardize `record`, `recordStart`, `recordStop`, `snapshot`, and `clip`.)*

### Standard `FilterExpr` & `SortSpec` Predicates

- **`FilterExpr`**: Structured predicate object `{ op, field?, value?, filters? }`:
  - Comparison `op`: `"eq"`, `"ne"`, `"lt"`, `"lte"`, `"gt"`, `"gte"`, `"in"`, `"contains"`, `"startsWith"`, `"exists"`, `"regex"`.
  - Logical combinator `op`: `"and"`, `"or"` (with `filters: FilterExpr[]`), `"not"` (with `filters: [FilterExpr]`).
- **`SortSpec`**: `{ field: string, dir: "asc" | "desc" }`.

---

## 6. Data-Plane References (`BinaryRef` & `StreamRef`)

Control-Plane objects embed lightweight references rather than raw bytes:

- **`BinaryRef`**:
  - `refId` (`string`): Opaque provider-scoped identifier resolved via `data.getBinary` or supplied to `data.putBinary`.
  - `mediaType` (`MimeTypeTag`): MIME payload type.
  - `sizeBytes` (`NonNegInteger`, optional): Known byte length.
  - `meta` (`MetaMap`, optional): Extended descriptor metadata (dimensions, SHA-256 digest, encoding).
- **`StreamRef`** (`aep-stream`):
  - `refId` (`string`): Opaque provider-scoped stream identifier resolved via `channel.open` / `channel.sample`.
  - `mediaType` (`MimeTypeTag`): Stream payload media type.
  - `frameRate` (`NonNegNumber`, optional), `sampleRate` (`NonNegNumber`, optional), `channelCount` (`PositiveInteger`, optional).
  - `seek` (`SeekSpec`, optional): `{ seekable, unit?, durationMs?, startOffset?, endOffset? }` where `unit` is `"ms" | "seconds" | "frames" | "bytes" | "samples" | "events"`.
  - `meta` (`MetaMap`, optional): Codec or transport hints.

---

## 7. Node & Reference Model Diagram

```mermaid
classDiagram
    class Root {
        +MetaMap head
        +BodyChild[] body
    }

    class NodeHeader {
        +string id
        +string uid
        +NodeKind kind
        +MimeTypeTag type
        +Locality locality
        +int revision
        +PropertyMap properties
        +State state
        +MethodDecl[] methods
        +EventDecl[] events
        +MetaMap meta
        +boolean hasChildren
    }

    class State {
        +Value value
        +BinaryRef binaryRef
        +Path channelRef
        +ViewState view
        +Record fields
    }

    class ViewState {
        +boolean isPartial
        +FilterExpr filter
        +SortSpec[] sort
        +string[] projection
        +int offset
        +int limit
        +string cursor
        +int materializedCount
        +int totalCount
    }

    class Database
    class DataContainer
    class ObjectNode
    class StructureElement
    class Interface
    class Api
    class Endpoint
    class Channel

    NodeHeader <|-- OU
    NodeHeader <|-- Interface
    NodeHeader <|-- Api
    NodeHeader <|-- Endpoint
    NodeHeader <|-- Database
    NodeHeader <|-- DataContainer
    NodeHeader <|-- ObjectNode
    NodeHeader <|-- StructureElement
    NodeHeader <|-- Channel
    NodeHeader "0..1" *-- "0..1" State
    State "0..1" *-- "0..1" ViewState
    State "0..1" *-- "0..1" BinaryRef
    Root "1" *-- "0..*" OU
    Root "1" *-- "0..*" Database
    Root "1" *-- "0..*" DataContainer
    Root "1" *-- "0..*" ObjectNode
    Api "1" *-- "0..*" Endpoint
```

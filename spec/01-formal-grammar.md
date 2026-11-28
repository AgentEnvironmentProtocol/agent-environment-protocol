# 01 — Formal Grammar

This document defines the normative **Extended Backus-Naur Form (EBNF)** grammar and static/semantic well-formedness invariants for the **Agent Environment Protocol (AEP)** `0.2.0-beta.0` Rooted DAG and node data model.

Related documents: [00 — Overview](./00-overview.md) | [02 — Tree Nodes & Data Model](./02-tree-nodes.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md)

---

## 1. Notation Conventions

The grammar below uses an ISO/IEC 14977-style readable EBNF notation:

- `A ::= B ;` defines non-terminal `A` as production `B`.
- `A | B` denotes alternation (`A` or `B`).
- `A B` denotes sequence (`A` followed by `B`).
- `A?` denotes optionality (zero or one `A`).
- `A*` denotes zero or more repetitions of `A`.
- `A+` denotes one or more repetitions of `A`.
- `( ... )` groups sub-expressions.
- `"literal"` denotes a literal terminal value.
- `[A-Za-z0-9._-]` denotes a single character matching the specified character class.
- `(* comment *)` denotes a non-normative grammar annotation (including which optional sub-protocol governs specialized productions).

> **Abstract Syntax vs. Wire Encoding**: This grammar defines the **abstract syntax** of an AEP projection independent of serialization format. Implementations serialize these productions into Protocol Buffers or JSON as defined in [04 — Transport & Security in Transit](./04-transport-and-security.md).

---

## 2. Normative EBNF Grammar

```ebnf
(* ============================================================================
   Agent Environment Protocol (AEP) — Core Suite Grammar (v0.2.0-beta.0)
   ============================================================================ *)

(* --- Root & Top-Level Partitions --- *)
Root             ::= Head Body ;
Head             ::= Meta* ;
Body             ::= BodyChild* ;
BodyChild        ::= OU
                   | Interface
                   | Api
                   | Database
                   | DataContainer
                   | ObjectNode
                   | Channel ;

(* --- Organizational, Visual Interface & Headless API Containers --- *)
OU               ::= NodeHeader OUChild* ;        (* NodeKind MUST be "ou" *)
OUChild          ::= OU | Interface | Api | Database | DataContainer | ObjectNode | Channel ;

Interface        ::= NodeHeader InterfaceChild* ; (* NodeKind MUST be "interface" [aep-ui / aep-terminal] *)
InterfaceChild   ::= Element | DataContainer | ObjectNode | Interface | Channel ;

Api              ::= NodeHeader ApiChild* ;       (* NodeKind MUST be "api" *)
ApiChild         ::= Endpoint | Api | DataContainer | ObjectNode | Channel ;

Endpoint         ::= NodeHeader EndpointChild* ;  (* NodeKind MUST be "endpoint" *)
EndpointChild    ::= Endpoint | DataContainer | ObjectNode | Channel ;

(* --- Database, Data Container & Object/Storage Containers --- *)
Database         ::= NodeHeader DatabaseChild* ;  (* NodeKind MUST be "database" [aep-db] *)
DatabaseChild    ::= Database | DataContainer | ObjectNode | Channel ;

DataContainer    ::= NodeHeader DataChild* ;      (* NodeKind MUST be "data" [aep-core / aep-db] *)
DataChild        ::= DataContainer | Element | ObjectNode | Interface | Channel ;

ObjectNode       ::= NodeHeader ObjectChild* ;    (* NodeKind MUST be "object" [aep-storage] *)
ObjectChild      ::= ObjectNode | DataContainer | StructureElement | ViewElement | Channel ;

(* --- Continuous / Seekable / Event-Stream I/O Leaf --- *)
Channel          ::= NodeHeader ChannelSpec ;     (* NodeKind MUST be "channel" [aep-stream] *)

(* --- Discrete UI, Pure Structure, Composite & Document Elements [aep-ui] --- *)
Element          ::= StructureElement
                   | ComponentElement
                   | DocumentElement
                   | ViewElement
                   | EditableElement
                   | ControlElement ;

StructureElement ::= NodeHeader StructureChild* ; (* NodeKind MUST be "structure"; pure layout/prose *)
StructureChild   ::= Element | DataContainer | ObjectNode | Interface ;

ComponentElement ::= NodeHeader ComponentChild* ; (* NodeKind MUST be "component" *)
ComponentChild   ::= Element | DataContainer | ObjectNode | Interface | Channel ;

DocumentElement  ::= NodeHeader DocumentChild* ;  (* NodeKind MUST be "document" *)
DocumentChild    ::= Element | DataContainer | ObjectNode | Interface ;

ViewElement      ::= NodeHeader Element* ;        (* NodeKind MUST be "view" *)
EditableElement  ::= NodeHeader Element* ;        (* NodeKind MUST be "editable" *)
ControlElement   ::= NodeHeader Element* ;        (* NodeKind MUST be "control" *)

(* --- Uniform Node Header / Object Anatomy (Shared by All Body Nodes) --- *)
NodeHeader       ::= NodeId
                     NodeUid?
                     NodeKind
                     TypeTag?
                     Locality?
                     Revision?
                     Property*
                     State?
                     MethodDecl*
                     EventDecl*
                     Meta*
                     LazyFlag? ;

NodeKind         ::= "ou"
                   | "interface"
                   | "api"
                   | "endpoint"
                   | "database"
                   | "data"
                   | "object"
                   | "structure"
                   | "component"
                   | "document"
                   | "view"
                   | "editable"
                   | "control"
                   | "channel" ;

NodeId           ::= Segment ;
NodeUid          ::= String ;
TypeTag          ::= MimeTypeTag ;
TreeType         ::= MimeTypeTag ;
Locality         ::= "physical" | "logical" ;
Revision         ::= NonNegInteger ;
Property         ::= Key Value ;
State            ::= StateField* BinaryRef? ChannelRef? ViewState? ;
StateField       ::= Key Value ;
Meta             ::= Key Value ;

(* --- Partial State Projection Descriptor (DataContainer / Results) --- *)
ViewState        ::= IsPartial
                     FilterExpr?
                     SortSpec*
                     ProjectionField*
                     Offset?
                     Limit?
                     Cursor?
                     MaterializedCount
                     TotalCount? ;
IsPartial        ::= Boolean ;
ProjectionField  ::= String ;
Offset           ::= NonNegInteger ;
Limit            ::= PositiveInteger ;
Cursor           ::= String ;
MaterializedCount ::= NonNegInteger ;
TotalCount       ::= NonNegInteger ;

(* --- Methods, Events & Neutral Step-Up Elevation --- *)
MethodDecl       ::= Name
                     Description?
                     InputSchema?
                     OutputSchema?
                     InvocationMode?
                     SideEffect
                     ElevationSpec?
                     Meta* ;

EventDecl        ::= Name
                     Description?
                     PayloadSchema?
                     Meta* ;

InvocationMode   ::= "request-response" | "notification" ;
SideEffect       ::= "none" | "read" | "write" ;
ElevationSpec    ::= ElevationLevel ScopeName* AllowedFactor* ReasonRequired? ;
ElevationLevel   ::= "none" | "confirm" | "elevated" | "admin" ;
ScopeName        ::= String ;
AllowedFactor    ::= "human-approval" | "totp" | "passkey" | "token" | "policy-attestation" | "external-hook" ;
ReasonRequired   ::= Boolean ;
LazyFlag         ::= Boolean ;                    (* Wire field: hasChildren *)

(* --- DAG Lineage & Bidirectional Peer Routing [aep-mesh] --- *)
PriorNode        ::= HopId ProviderId? SessionId? AnchorPath? PrincipalId? ;
PriorNodes       ::= PriorNode* ;
RouteTarget      ::= RouteKind HopId? SiblingId? ;
RouteKind        ::= "upstream" | "downstream" | "sibling" | "self" ;
HopId            ::= String ;
ProviderId       ::= String ;
SessionId        ::= String ;
AnchorPath       ::= Path ;
PrincipalId      ::= String ;
SiblingId        ::= Segment ;

(* --- NodeKind-Specific Descriptors --- *)
ChannelSpec      ::= MediaType Direction DeliveryMode PayloadMode? EventSchema? StreamRef? ; (* [aep-stream] *)
Direction        ::= "sense" | "act" | "duplex" ;
DeliveryMode     ::= "stream" | "stream+seek" ;
PayloadMode      ::= "binary" | "event" ;
EventSchema      ::= SchemaObject ;

(* --- Unified Rendering [aep-ui] & Data-Plane References --- *)
RenderSettings   ::= RenderFidelity? MediaType? RenderQuality? CropRegion? ResizeSpec? MaxDepth? AnnotatePaths? ;
RenderFidelity   ::= "minimal" | "express" | "full" ;
RenderQuality    ::= PositiveInteger ;            (* 1..100 *)
CropRegion       ::= Object ;                     (* { x, y, width, height, coordSpace? } *)
ResizeSpec       ::= Object ;                     (* { width?, height?, scale?, fit? } *)
MaxDepth         ::= NonNegInteger ;
AnnotatePaths    ::= Boolean ;

BinaryRef        ::= RefId MediaType SizeBytes? Meta* ;
StreamRef        ::= RefId MediaType FrameRate? SampleRate? ChannelCount? SeekSpec? Meta* ;
SeekSpec         ::= Seekable SeekUnit? DurationMs? StartOffset? EndOffset? ;
SeekUnit         ::= "ms" | "seconds" | "frames" | "bytes" | "samples" | "events" ;

(* --- Query Filter & Sort Expressions --- *)
FilterExpr       ::= Object ;                     (* Structured predicate tree: { op, field?, value?, filters? } *)
SortSpec         ::= FieldName SortDir ;
FieldName        ::= String ;
SortDir          ::= "asc" | "desc" ;

(* --- Addressing & References --- *)
Path             ::= "/" | ("/" Segment)+ ;
ChannelRef       ::= Path ;

(* --- Schema, Value & Spec Field Aliases --- *)
Description      ::= String ;
InputSchema      ::= SchemaObject ;
OutputSchema     ::= SchemaObject ;
PayloadSchema    ::= SchemaObject ;
SchemaObject     ::= Object ;
SizeBytes        ::= NonNegInteger ;
FrameRate        ::= NonNegNumber ;
SampleRate       ::= NonNegNumber ;
ChannelCount     ::= PositiveInteger ;
Seekable         ::= Boolean ;
DurationMs       ::= NonNegNumber ;
StartOffset      ::= Number ;
EndOffset        ::= Number ;

(* --- Structured Value Model --- *)
Value            ::= Null | Boolean | Number | String | Array | Object ;
Array            ::= Value* ;
Object           ::= (String Value)* ;

(* --- Lexical Primitives & MIME-Style Type Tags --- *)
Segment          ::= SegmentChar+ ;
SegmentChar      ::= [A-Za-z0-9._-] ;
MimeToken        ::= [A-Za-z0-9] [A-Za-z0-9._-]* ;
MimeTypeTag      ::= MimeToken "/" MimeToken ("+" MimeToken)? ;
TypePattern      ::= "*" | (MimeToken "/*") | MimeTypeTag ;
NamespacedIdent  ::= Segment ("." Segment)* ;
Key              ::= NamespacedIdent ;
Name             ::= NamespacedIdent ;
RefId            ::= String ;
MediaType        ::= MimeTypeTag ;
Boolean          ::= "true" | "false" ;
Null             ::= "null" ;
String           ::= (* Unicode UTF-8 string *) ;
Number           ::= (* IEEE 754 finite decimal/floating-point number *) ;
NonNegNumber     ::= (* Number >= 0 *) ;
NonNegInteger    ::= (* Integer >= 0 *) ;
PositiveInteger  ::= (* Integer >= 1 *) ;
```

---

## 3. Static & Semantic Well-Formedness Invariants

Context-free productions alone do not express uniqueness, DAG acyclicity, or cross-reference integrity. A valid AEP projection MUST additionally satisfy all eleven invariants below:

### Invariant 1 — Sibling `NodeId` Uniqueness, Canonical `Path`, `NodeUid` & `Revision`
- Every direct child of `Body` MUST carry a distinct `NodeId` within `Body`.
- Every direct child of any node MUST carry a distinct `NodeId` within that parent.
- `Segment` MUST NOT equal `"."` or `".."`, and MUST NOT contain `"/"` (preventing path-traversal or MIME-slash collisions in canonical paths).
- Every projection path to a node in `Body` is formed by joining ancestor `NodeId`s with `"/"` (`"/"` denoting `Body`).
- When present, `NodeUid` (`uid`) MUST be a non-empty string identifying the logical node across relocations (`node.moved`) and DAG aliasing. Within a single mount namespace, `uid` MUST be unique per distinct logical node; if the same upstream node is mounted along two distinct DAG paths, projections preserve origin identity via `meta["aep.origin"]` or mount-isolated handles as specified in [Mesh, DAG Routing & Dynamic Mounts](./subprotocols/aep-mesh.md).
- When present, `Revision` (`revision`) MUST increase monotonically whenever a node's `state` or `properties` mutate, supporting optimistic concurrency (`expectedRevision`).

### Invariant 2 — Rooted DAG Acyclicity (`priorNodes` Cycle Prevention)
- A composite AEP projection MUST form a **Rooted Directed Acyclic Graph (DAG)** starting at the origin downstream client.
- Shared upstream providers MAY be reached via multiple paths (diamond DAG topologies), **provided no provider or node instance ever appears as an ancestor of itself**.
- Mount hosts and relays supporting `aep-mesh` MUST propagate `priorNodes` downstream-to-upstream and MUST reject any mount or forwarded request where the target provider already appears in `priorNodes` with error code `MOUNT_CYCLE`.

### Invariant 3 — `NodeKind`–Production Alignment & Pure Structure vs. Data Split
- Every `NodeHeader` MUST match its structural production:
  - `OU` (`"ou"`): `OUChild` (`ou | interface | api | database | data | object | channel`). Never bare `Element`s or `Endpoint`s.
  - `Interface` (`"interface"`): `InterfaceChild` (`element | data | object | interface | channel`).
  - `Api` (`"api"`): `ApiChild` (`endpoint | api | data | object | channel`). MUST NOT carry visual geometry/capture (`properties.bounds`, `properties.capture`).
  - `Endpoint` (`"endpoint"`): `EndpointChild` (`endpoint | data | object | channel`). MUST NOT carry `properties.bounds` or `properties.capture`.
  - `Database` (`"database"`): `DatabaseChild` (`database | data | object | channel`). MUST NOT carry visual `properties.bounds` or `properties.capture`.
  - `DataContainer` (`"data"`): `DataChild` (`data | element | object | interface | channel`). Models structured datasets, forms, tables, schema definitions, queries, results, and generic records/KV nodes.
  - `ObjectNode` (`"object"`): `ObjectChild` (`object | data | structure | view | channel`). Models storage containers (`storage/bucket`, `storage/directory`, `storage/prefix`), discrete objects/files (`object/*`), and optional addressable object substructures (`substructure/*`).
  - `StructureElement` (`"structure"`): `StructureChild` (`element | data | object | interface`). Strictly models **pure spatial/visual layout** (`layout/*`) and **flow-prose blocks** (`doc/*`), never raw tables/forms/datasets (which belong to `DataContainer`).
  - `ComponentElement` (`"component"`): `ComponentChild` (`element | data | object | interface | channel`). MAY own direct child `Channel`s and bind them via `state.channelRef`.
  - `DocumentElement` (`"document"`): `DocumentChild` (`element | data | object | interface`).
  - `ViewElement` (`"view"`): `Element*`. Read-only presentation primitives.
  - `EditableElement` (`"editable"`): `Element*`. Stateful modifiable inputs.
  - `ControlElement` (`"control"`): `Element*`. Strictly stateless command triggers; MUST NOT hold mutable input values in `state.value`.
  - `Channel` (`"channel"`): Strict leaf node carrying `ChannelSpec`.
- All fourteen `NodeKind` values are strictly mutually exclusive per node, and peers MUST only project `NodeKind`s enabled in negotiated `Head["aep.protocols"]` / `Head["aep.capabilities"].nodeKinds`.

### Invariant 4 — `Locality` (`"physical"` vs. `"logical"`) Consistency
- `NodeHeader.locality`, when present, MUST be `"physical"` or `"logical"`.
- `"physical"` denotes real or hardware-backed physical entities (physical hosts, displays, disks/volumes, robotic limbs, hardware sensors/actuators, network interfaces).
- `"logical"` denotes virtual or organizational constructs (workspace groups, buckets, key prefixes, database schemas/views, pure UI layout containers, logical forms).

### Invariant 5 — MIME-Style `TypeTag` & `TreeType` Extensibility
- `TypeTag` (`node.type`) and `TreeType` MUST conform to `MimeTypeTag` (`main/subtype` with optional `+suffix`, e.g., `ui/window`, `db/relational`, `storage/prefix`, `object/video`, `application/vnd.acme+json`).
- Core AEP implementations MUST accept any syntactically valid `MimeTypeTag` in `node.type`, `Head["aep.treeType"]`, and `properties.treeType`, and any `Key Value` pair in `Property`, `State`, and `Meta` without rejecting unrecognized domain subtypes.
- Unrecognized `TypeTag`s and `Property` / `State` / `Meta` keys MUST be preserved transparently across passthrough relays unless an explicit security policy strips private `Meta` prefixes.

### Invariant 6 — `Channel` Leaf Constraint, Polarity & `PayloadMode`
- `Channel` nodes (`kind = "channel"`) MUST be strict leaves: they MUST NOT carry child nodes and MUST NOT advertise `hasChildren = true`.
- `ChannelSpec.direction` is interpreted relative to the **requesting/observing peer**:
  - `"sense"`: data flows from the channel-owning peer to the subscriber.
  - `"act"`: data flows from the subscriber/caller to the channel-owning peer.
  - `"duplex"`: bidirectional closed-loop flow between subscriber and channel-owning peer.
- `ChannelSpec.payloadMode` defaults to `"binary"`:
  - `"binary"` frames carry raw bytes in `data` and MUST NOT carry `event`.
  - `"event"` frames carry structured `ChannelEvent` objects in `event` and MUST NOT carry `data`. Violations MUST fail with `PAYLOAD_MODE_MISMATCH`.

### Invariant 7 — `ChannelRef` Resolution
- Whenever a node's `state.channelRef` supplies a `Path`, that `Path` MUST resolve to a `Channel` node (`kind = "channel"`) within the active projected `Body` visible to the caller (after any passthrough rewriting).

### Invariant 8 — Lazy Subtree & Object-Substructure Contract
- Any container or `ObjectNode` (`ou`, `interface`, `api`, `endpoint`, `database`, `data`, `object`, `structure`, `component`, `document`, `view`, `editable`, `control`) MAY set `hasChildren = true` while omitting children in an initial projection.
- Clients materialize omitted children via `node.loadChildren`.
- Setting `hasChildren = true` on a `Channel` node MUST be rejected with `INVALID_MESSAGE`.

### Invariant 9 — Serialization Isomorphism
- Primary binary serialization (Protocol Buffers or equivalent typed schema) and optional JSON serialization MUST map losslessly and deterministically to all grammar productions, `NodeKind`s, `MimeTypeTag`s, `Locality`, `ViewState`, `PriorNodes`, `RouteTarget`, `Value` types, and Data-Plane references.

### Invariant 10 — Tabular `data/table` Structural Integrity
- A `DataContainer` (`kind = "data"`) with `type = "data/table"` MUST only materialize direct `kind = "data"` children of `type = "data/column"` or `type = "data/row"`.
- A `DataContainer` with `type = "data/row"` MUST only materialize direct `kind = "data"` children of `type = "data/cell"`.

### Invariant 11 — Partial `ViewState` Consistency
- Whenever a `DataContainer` (or `db/results` node) sets `state.view.isPartial = true`, `state.view.materializedCount` MUST equal the count of currently materialized item children (or inline rows/items) projected on that node, and `state.view.totalCount`, if present, MUST be `>= materializedCount`.

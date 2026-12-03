# 05 — Profiles, Sub-Protocols & Vocabularies

This document defines SemVer 2.0.0 protocol version negotiation, **suite sub-protocol negotiation & partial-support detection (`Head["aep.protocols"]`)**, standard conformance profiles (`aep-minimal`, `aep-headless`, `aep-interactive`, `aep-full`), multi-user session roles and concurrency, and the normative **MIME `main/subtype` Type Registry**.

Related documents: [00 — Overview](./00-overview.md) | [01 — Formal Grammar](./01-formal-grammar.md) | [02 — Tree Nodes & Data Model](./02-tree-nodes.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [04 — Transport & Security in Transit](./04-transport-and-security.md) | [06 — Configuration & Manifests](./06-configuration.md)

---

## 1. Version Negotiation & Suite Partial-Support Detection

### 1.1 SemVer 2.0.0 Version Negotiation (`0.2.0-beta.0`)

- **Version Identifier Syntax**: Every AEP `protocolVersion` string MUST conform to Semantic Versioning 2.0.0 (`MAJOR.MINOR.PATCH` with optional `-prerelease` and `+build` identifiers). This specification defines **`"0.2.0-beta.0"`**.
- **Deterministic Selection Rules**:
  1. **Exact / Adapter Match First**: Given client `supportedVersions` (ordered by client preference) and server `supportedVersions` (ordered by server preference, including registered version adapters), the server MUST select the earliest entry in `client.supportedVersions` matching `server.supportedVersions`.
  2. **Compatible SemVer Fallback (`MAJOR >= 1`)**: When neither candidate carries a `-prerelease` tag and both share `MAJOR >= 1`, peers MAY select `MAJOR.min(MINOR_client, MINOR_server).PATCH` and gate newer minor features via `Head["aep.protocols"]` / `Head["aep.capabilities"]`.
  3. **Pre-Release Isolation (`0.x` and `-prerelease`)**: Distinct pre-release or `0.x` minor versions (such as `"0.2.0-beta.0"` vs. `"0.1.0"` or `"1.0.0-beta.0"`) MUST NOT implicitly cross-match unless an explicit version adapter is configured.
  4. **Rejection & Adaptation (`UNSUPPORTED_VERSION`)**: When no match exists, the server MUST reject `session.initialize` with `UNSUPPORTED_VERSION` (`error.data: { supportedVersions }`).

### 1.2 Suite Sub-Protocol Negotiation & Partial Support Detection (`Head["aep.protocols"]`)

Every AEP implementation implements **`aep-core`** and negotiates optional suite sub-protocols during `session.initialize`. The negotiated intersection MUST be published in **`Head["aep.protocols"]`** (and per-mounted subtree in `meta["aep.mount"].protocols` / `properties.protocols` when subtrees expose differing capabilities):

| Protocol ID | Document | `ProtocolDescriptor` Shape & Partial Support `features` |
| --- | --- | --- |
| `"aep-core"` | Core (`00`–`07`) | `{ version: "0.2.0-beta.0", features: ["treeQuery", "loadChildren", "leases", "optimisticConcurrency", "standardizedVerbs", "approvalHooks"] }` |
| `"aep-mesh"` | [Mesh, DAG Routing & Dynamic Mounts](./subprotocols/aep-mesh.md) | `{ version: "0.2.0-beta.0", features: ["dag", "priorNodes", "downstreamExport", "dynamicMount", "pushMount", "siblings", "brokeredPeer"] }` |
| `"aep-stream"` | [Streaming Channels & Media Controls](./subprotocols/aep-stream.md) | `{ version: "0.2.0-beta.0", features: ["binary", "event", "sense", "act", "duplex", "seek", "sample", "configure", "graphicsOps", "recordingShortcuts"] }` |
| `"aep-ui"` | [UI Surfaces & Unified Rendering](./subprotocols/aep-ui.md) | `{ version: "0.2.0-beta.0", features: ["renderMinimal", "renderExpress", "renderFull", "crop", "resize", "quality", "annotatePaths", "clientMinimalSynth"] }` |
| `"aep-render"` | [Rapid Render Engine & AEP Browser](./subprotocols/aep-render.md) | `{ version: "0.2.0-beta.0", features: ["boxLayout", "semanticTokens", "universalViews", "navigation", "liveDiff", "svgTarget", "textTarget", "rasterTarget", "hitTesting"] }` |
| `"aep-terminal"` | [Virtual Terminal & Command Sessions](./subprotocols/aep-terminal.md) | `{ version: "0.2.0-beta.0", features: ["commandBlocks", "charGrid", "ptyStream", "signals", "resize", "shellIntegration"] }` |
| `"aep-storage"` | [Objects, Directories, Prefix Trees & Substructures](./subprotocols/aep-storage.md) | `{ version: "0.2.0-beta.0", features: ["getBinary", "putBinary", "directories", "prefixTrees", "substructures", "bidirectionalExchange"] }` |
| `"aep-db"` | [Databases, Schemas & Partial Views](./subprotocols/aep-db.md) | `{ version: "0.2.0-beta.0", features: ["relational", "document", "keyval", "schemaDefs", "partialView", "queryNodes", "writeDml"] }` |
| `"aep-script"` | [Sandboxed WASM & JS Scripting](./subprotocols/aep-script.md) | `{ version: "0.2.0-beta.0", features: ["wasm", "js", "serverExec", "clientExec", "defineMethod", "streamBinding"] }` |
| `"aep-identity"` | [Agent Keys & Attenuated Delegation](./subprotocols/aep-identity.md) | `{ version: "0.2.0-beta.0", features: ["agentKeys", "did", "delegationChains", "attenuation", "sessionBinding", "peerAttestation"] }` |
| `"aep-access"` | [Agent ACLs & Approval Workflows](./subprotocols/aep-access.md) | `{ version: "0.2.0-beta.0", features: ["localPolicy", "remoteResolver", "batchCheck", "lineageRules", "approvalWorkflows", "policyAdmin"] }` |

#### Normative Partial-Support Detection Rules

1. **Sub-Protocol Presence Check**: Before invoking any RPC belonging to a sub-protocol (e.g., `tree.mount`, `channel.open`, `data.render`, `data.putBinary`, `script.exec`), callers inspect `Head["aep.protocols"]` (and `meta["aep.mount"].protocols` for mounted subtrees).
2. **Feature-Level Inspection**: Because sub-protocols explicitly enumerate supported `features`, a lightweight storage provider can advertise `aep-storage` with `features: ["getBinary", "directories"]` (omitting `"prefixTrees"` or `"substructures"`), or a database provider can advertise `aep-db` with `features: ["relational", "partialView"]` (omitting `"writeDml"` for read-only replicas).
3. **Strict Error Boundaries (No Silent Downgrade)**:
   - Invoking an RPC for an inactive sub-protocol MUST fail with **`UNSUPPORTED_PROTOCOL`**.
   - Invoking a disabled feature within an active sub-protocol (e.g., `channel.seek` when `"seek"` is absent, or `script.exec` with `engine: "js"` when `"js"` is absent) MUST fail with **`UNSUPPORTED_CAPABILITY`**.
   - Peers MUST NOT silently drop unsupported nodes, channels, or parameters while reporting success.

### 1.3 Core `CapabilitiesObject` (`Head["aep.capabilities"]`)

| Capability Field | Type / Values | Semantics |
| --- | --- | --- |
| `profile` | `string` (optional) | Named suite profile (`"aep-minimal"`, `"aep-headless"`, `"aep-interactive"`, `"aep-browser"`, `"aep-full"`). |
| `nodeKinds` | Subset of the 14 `NodeKind`s | Active `NodeKind`s projected in `Body`. |
| `queries` | `{ treeQuery?: boolean, loadChildren?: boolean, typeWildcards?: boolean, localityFilter?: boolean }` | Discovery and pagination support. |
| `sessions` | `{ policy?: "single-controller" \| "multi-controller" \| "isolated", allowObserverStreams?: boolean, leases?: boolean, optimisticConcurrency?: boolean }` | Multi-user role and concurrency policy. |
| `resumption` | `{ enabled: boolean, replayWindowEvents?: number, sessionTtlMs?: number }` | `session.resume` and outbound `seq` replay window. |
| `security` | `{ mode: AuthMode, supportedModes?: AuthMode[], elevation?: boolean, authorizationHook?: "none" \| "local-static" \| "external" \| "aep-access", approvalHook?: boolean, reserved?: boolean }` | Negotiated transit auth, PEP hook mode, and approval hook availability. |
| `vocabularies` | `string[]` (optional) | Domain convention namespaces (`"desktop"`, `"web"`, `"robotics"`, `"cloud"`). |

---

## 2. Standard Suite Conformance Profiles

### 2.1 `aep-minimal` (`aep-core` Only)
Targets tiny headless tools, microservice endpoints, or embedded RPC providers with zero streaming, UI, storage, database, or scripting overhead (`nodeKinds`: `["ou", "api", "endpoint", "data"]`).

### 2.2 `aep-headless` (`aep-core` + `aep-storage` + `aep-db`)
Targets data pipelines, cloud APIs, object/prefix stores, and relational/document/keyval database services without UI rendering or continuous media streaming.

### 2.3 `aep-interactive` (`aep-core` + `aep-ui` + `aep-stream` + `aep-storage`)
Targets desktop apps, browsers, terminals, and embodied robotics with visual rendering, live media/sensor channels, and binary artifact exchange.

### 2.4 `aep-browser` (`aep-core` + `aep-stream` + `aep-render` + `aep-ui` + `aep-terminal` + `aep-storage` + `aep-db`)
Targets lightweight human+agent **AEP Browsers** built on the Rapid Render Engine (`aep-render`) capable of browsing arbitrary trees, DB views, storage objects, APIs, and virtual terminals with zero HTML/CSS overhead.

### 2.5 `aep-full` (All 11 Suite Protocols)
Enables `aep-core` + `aep-mesh` + `aep-stream` + `aep-ui` + `aep-render` + `aep-terminal` + `aep-storage` + `aep-db` + `aep-script` + `aep-identity` + `aep-access`:

```json
{
  "profile": "aep-full",
  "protocols": {
    "aep-core": { "version": "0.2.0-beta.0", "features": ["treeQuery", "loadChildren", "leases", "optimisticConcurrency", "standardizedVerbs", "approvalHooks"] },
    "aep-mesh": { "version": "0.2.0-beta.0", "features": ["dag", "priorNodes", "downstreamExport", "dynamicMount", "pushMount", "siblings", "brokeredPeer"] },
    "aep-stream": { "version": "0.2.0-beta.0", "features": ["binary", "event", "sense", "act", "duplex", "seek", "sample", "configure", "graphicsOps", "recordingShortcuts"] },
    "aep-ui": { "version": "0.2.0-beta.0", "features": ["renderMinimal", "renderExpress", "renderFull", "crop", "resize", "quality", "annotatePaths", "clientMinimalSynth"] },
    "aep-render": { "version": "0.2.0-beta.0", "features": ["boxLayout", "semanticTokens", "universalViews", "navigation", "liveDiff", "svgTarget", "textTarget", "rasterTarget", "hitTesting"] },
    "aep-terminal": { "version": "0.2.0-beta.0", "features": ["commandBlocks", "charGrid", "ptyStream", "signals", "resize", "shellIntegration"] },
    "aep-storage": { "version": "0.2.0-beta.0", "features": ["getBinary", "putBinary", "directories", "prefixTrees", "substructures", "bidirectionalExchange"] },
    "aep-db": { "version": "0.2.0-beta.0", "features": ["relational", "document", "keyval", "schemaDefs", "partialView", "queryNodes", "writeDml"] },
    "aep-script": { "version": "0.2.0-beta.0", "features": ["wasm", "js", "serverExec", "clientExec", "defineMethod", "streamBinding"] },
    "aep-identity": { "version": "0.2.0-beta.0", "features": ["agentKeys", "did", "delegationChains", "attenuation", "sessionBinding", "peerAttestation"] },
    "aep-access": { "version": "0.2.0-beta.0", "features": ["localPolicy", "remoteResolver", "batchCheck", "lineageRules", "approvalWorkflows", "policyAdmin"] }
  },
  "capabilities": {
    "nodeKinds": ["ou", "interface", "api", "endpoint", "database", "data", "object", "structure", "component", "document", "view", "editable", "control", "channel"],
    "sessions": { "policy": "multi-controller", "allowObserverStreams": true, "leases": true, "optimisticConcurrency": true },
    "resumption": { "enabled": true, "replayWindowEvents": 1000, "sessionTtlMs": 300000 },
    "security": { "mode": "bearer", "supportedModes": ["mtls", "os-peer", "bearer", "api-key", "challenge-response"], "elevation": true, "authorizationHook": "external", "approvalHook": true }
  }
}
```

---

## 3. Multi-User Session Roles & Concurrency

| Session Role | Permissions & Constraints |
| --- | --- |
| `controller` | Full interactive control (subject to PEP/ACL & elevation): traverse/query, subscribe to `sense`/`duplex`, send on `act`/`duplex`, invoke `none`/`read`/`write` methods, and manage dynamic mounts/scripts if authorized. |
| `observer` | Read-only monitoring: traverse/query, invoke methods annotated `sideEffects: "none"` or `"read"`, and subscribe to `"sense"` channels only when `allowObserverStreams !== false`. Observers MUST NOT open `"act"` or `"duplex"` channels; doing so, or invoking any `"write"` method, fails with `READ_ONLY_SESSION`. Opening an `"act"` or `"duplex"` channel requires the session to be a `controller`. |

Concurrency policies in `aep.capabilities.sessions.policy`:
1. **`single-controller`**: At most one active `controller`; subsequent `controller` requests downgrade to `observer` (`allowDowngradeToObserver !== false`) or fail with `CONTROLLER_OCCUPIED`.
2. **`multi-controller`**: Multiple concurrent `controller`s coordinate via subtree leases (`session.acquireLease`) and `expectedRevision` (`REVISION_CONFLICT`).
3. **`isolated`**: Each session receives an isolated `Body` projection.

---

## 4. Normative MIME `main/subtype` Type Registry & Vocabularies

All `TypeTag` and `TreeType` values use MIME-style `main/subtype[+suffix]` syntax (`tree.query` supports `main/*` wildcard matching).

### 4.1 Core & Sub-Protocol `TypeTag` Registry

| `NodeKind` | Standard Built-In `MimeTypeTag`s |
| --- | --- |
| `ou` | `env/host`, `env/os`, `env/app`, `env/process`, `env/service`, `env/workspace`, `env/mount`, `term/mux`, `robotics/body`, `robotics/head`, `robotics/limb` |
| `interface` (`aep-ui` / `aep-terminal`) | `ui/display`, `ui/window`, `ui/dialog`, `ui/page`, `ui/tray`, `ui/hud`, `ui/iframe`, `term/session` |
| `api` | `api/service`, `api/rest`, `api/rpc`, `api/graphql`, `api/webhook`, `api/toolset`, `api/launcher`, `api/event-bus` |
| `endpoint` | `api/resource`, `api/collection`, `api/operation`, `api/stream`, `api/webhook-endpoint` |
| `database` (`aep-db`) | `db/relational`, `db/document`, `db/keyval` |
| `data` (`aep-core` / `aep-db` / `aep-terminal`) | `data/table`, `data/column`, `data/row`, `data/cell`, `data/collection`, `data/map`, `data/form`, `data/record`, `data/document`, `data/keyval`, `data/field`, `db/schema`, `db/table-def`, `db/collection-def`, `db/column-def`, `db/index-def`, `db/keyspace-def`, `db/query`, `db/results`, `term/history`, `term/command` |
| `object` (`aep-storage`) | `storage/volume`, `storage/bucket`, `storage/directory`, `storage/prefix`, `object/file`, `object/blob`, `object/archive`, `object/document`, `object/image`, `object/video`, `object/audio`, `substructure/heading`, `substructure/section`, `substructure/page`, `substructure/frame`, `substructure/segment`, `substructure/track`, `substructure/layer`, `substructure/region` |
| `structure` (`aep-ui`) | `layout/stack`, `layout/grid`, `layout/split`, `layout/section`, `layout/panel`, `layout/toolbar`, `layout/tab-bar`, `layout/tab`, `doc/heading`, `doc/paragraph`, `doc/list`, `doc/list-item`, `doc/blockquote`, `doc/code-block` |
| `component` (`aep-ui`) | `media/video-player`, `media/audio-player`, `ui/code-editor`, `ui/file-tree`, `robotics/arm-module`, `robotics/sensor-pod` |
| `document` (`aep-ui`) | `doc/rich-text`, `doc/markdown`, `doc/page-doc` |
| `view` (`aep-ui` / `aep-terminal`) | `view/text`, `view/span`, `view/label`, `view/badge`, `view/code`, `view/image`, `view/icon`, `view/video-surface`, `view/audio-output`, `view/canvas`, `view/progress`, `term/screen` |
| `editable` (`aep-ui`) | `input/text`, `input/textarea`, `input/number`, `input/password`, `input/search`, `input/checkbox`, `input/switch`, `input/toggle`, `input/radio-group`, `input/radio`, `input/select`, `input/combobox`, `input/slider`, `input/range-slider`, `input/date`, `input/color`, `input/voice` |
| `control` (`aep-ui`) | `control/button`, `control/icon-button`, `control/menu-item`, `control/link`, `control/command`, `control/toolbar-button` |
| `channel` (`aep-stream` / `aep-terminal`) | `media/video`, `media/audio`, `graphics/canvas-ops`, `term/pty`, `sensor/camera`, `sensor/depth`, `sensor/lidar`, `sensor/mic`, `sensor/imu`, `actuator/speaker`, `actuator/joint`, `actuator/gripper`, `event/stream` |

### 4.2 Standard `TreeType`s (`Head["aep.treeType"]` & `properties.treeType`)

- `env/composite`, `env/desktop`, `env/browser`, `env/robotics`, `env/cloud`
- `storage/filesystem`, `storage/prefix-tree`
- `db/relational`, `db/document`, `db/keyval`
- `api/service`, `hooks/downstream`

### 4.3 Open Domain Conventions

Implementations MAY introduce custom `main/subtype` tags (such as `cloud/ecs-cluster`, `robotics/lidar+pointcloud`, `desktop/tray-icon`) and domain `meta` keys (`desktop.hwnd`, `desktop.pid`, `web.url`, `web.origin`, `robotics.frameId`, `api.httpMethod`). Core parsers MUST accept and preserve any syntactically valid `MimeTypeTag`.

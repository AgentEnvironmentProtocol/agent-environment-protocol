# Agent Environment Protocol (AEP) Specification

**Specification Version:** `0.2.0-beta.0`

The **Agent Environment Protocol (AEP)** defines a language-agnostic, transport-agnostic **protocol suite** built around a **modular, bidirectional passthrough I/O DAG**. An AEP client connects to one or more upstream AEP environment providers to assemble a single, navigable **body of senses and actuation**—spanning desktops, browsers, terminals, headless programmatic APIs, object stores, multi-model databases, mobile devices, cloud workspaces, and robotic hardware.

Modeled after the **HTTP + WebSockets + WebRTC** layered suite, **`AEP-Core`** defines the minimal foundational Control Plane and node object model, while ten optional, independently negotiable **Sub-Protocols** (`aep-mesh`, `aep-stream`, `aep-ui`, `aep-render`, `aep-terminal`, `aep-storage`, `aep-db`, `aep-script`, `aep-identity`, `aep-access`) add specialized capabilities detected via `Head["aep.protocols"]`. AEP Core remains **strictly neutral** on identity providers and policy/ACL languages: traditional OIDC, mTLS, OS-peer, or OPA deployments plug in directly, while `aep-identity` and `aep-access` offer optional agent-optimized implementations.

---

## Core Specification (`AEP-Core`)

| Document | Scope |
| --- | --- |
| [00 — Overview & Architecture](./spec/00-overview.md) | Protocol suite scope, Rooted DAG "body of senses" model, downstream/upstream polarity, strict Identity & ACL neutrality, plane boundaries, and architecture |
| [01 — Formal Grammar](./spec/01-formal-grammar.md) | Normative EBNF grammar for `0.2.0-beta.0`, 14 `NodeKind`s, MIME-style `TypeTag`s (`main/subtype`), `Locality` (`physical` \| `logical`), `TreeType`, `priorNodes`, `RouteTarget`, `ViewState`, and static/semantic invariants |
| [02 — Tree Nodes & Data Model](./spec/02-tree-nodes.md) | Normative semantics of `Root`, `Head`, `Body`, uniform `NodeHeader`, pure `structure` vs. `data` containers, `physical` vs. `logical` locality, standardized method vocabulary (`read`, `write`, `edit`, `create`, `list`, `query`, `filter`, `sort`, `remove`, `removeMany`, `copy`, `move`, `invoke`), `BinaryRef`, and `StreamRef` |
| [03 — Control & Data Planes](./spec/03-control-and-data-planes.md) | Symmetric wire envelope (`route` selector, `seq`), session lifecycle (`initialize`, `authenticate`, `resume`, `acquireLease`, `releaseLease`, `elevate`, `dropElevation`), core `tree.*`/`node.*` RPCs, neutral `approval.*` hooks, sub-protocol RPC dispatch table, notifications, and standard error codes |
| [04 — Transport & Security in Transit](./spec/04-transport-and-security.md) | Delegated transport guarantees, QUIC+TLS 1.3 (`ALPN: "aep/1"`), WebRTC `DTLS-SRTP`, `wss://`, OS-authenticated IPC, Protobuf/JSON equivalence, transit encryption, mutual reverse-call auth, `tls-exporter` binding, signed `priorNodes` lineage, and neutral Identity/ACL/Approval hooks |
| [05 — Profiles, Sub-Protocols & Vocabularies](./spec/05-profiles-and-subspecs.md) | SemVer 2.0.0 negotiation, `Head["aep.protocols"]` partial-support detection, suite profiles (`aep-minimal`, `aep-headless`, `aep-interactive`, `aep-browser`, `aep-full`), session roles, multi-agent leases, and MIME `main/subtype` type registry |
| [06 — Configuration & Manifests](./spec/06-configuration.md) | Canonical `aep.config.json` (`schemaVersion: "0.2"`, YAML/TOML/JSONC equivalence), secret interpolation, listeners, connections, static/dynamic mounts, downstream `exports`, neutral `authorizationHook` and `approvalHook`, `scripting` limits, and Draft 2020-12 JSON Schema |
| [07 — Scenarios & Examples](./spec/07-scenarios-and-examples.md) | Six end-to-end scenarios: bidirectional desktop launcher + client mic sharing, Rooted DAG + sibling object exchange + substructures, Postgres/Mongo/Redis databases + partial `state.view`, unified `data.render` + live media controls + `record`, external ACL hook + WASM/JS custom methods, and `aep-render` browser + `aep-terminal` + `aep-identity`/`aep-access` |

## Modular Sub-Protocols (`./spec/subprotocols/`)

Sub-protocols are negotiated independently during `session.initialize` and advertised via `Head["aep.protocols"]` (and per-mount `meta["aep.mount"].protocols`) so minimal providers only implement `aep-core` while richer peers advertise exact sub-protocol and feature support:

| Protocol ID | Document | Web Analogy | Scope |
| --- | --- | --- | --- |
| `aep-mesh` | [Mesh, DAG Routing & Dynamic Mounts](./spec/subprotocols/aep-mesh.md) | Reverse Proxy / Connect | Rooted DAG composition, `priorNodes` hop lineage, downstream exported hooks/channels (`route.target = "downstream"`), dynamic `tree.mount`/`unmount` (pull & push), `tree.siblings`, and coordinator/brokered `peer.connect` node-to-node interaction |
| `aep-stream` | [Streaming Channels & Media Controls](./spec/subprotocols/aep-stream.md) | WebSockets / WebRTC | `Channel` Data-Plane streams (`channel.open`, `configure`, `send`, `seek`, `sample`, `close`, `chunk`, `closed`), graphics (`video/*`, `graphics/canvas-ops`) and audio (`audio/*`) streaming, live stream controls (`volume`, `muted`, `resolution`, `frameRate`, `bitrate`, `quality`), and `record`/`recordStart`/`recordStop`/`snapshot`/`clip` shortcuts |
| `aep-ui` | [UI Surfaces & Unified Rendering](./spec/subprotocols/aep-ui.md) | DOM Semantic Model | `Interface`, pure layout/prose `StructureElement`, `ComponentElement`, `DocumentElement`, `ViewElement`, `EditableElement`, `ControlElement`, unified `data.render(target, settings)` (`quality`, `crop`, `resize`, `fidelity`), and deterministic client-side `minimal` synthesizer |
| `aep-render` | [Rapid Render Engine & AEP Browser](./spec/subprotocols/aep-render.md) | Zero-HTML/CSS Browser Engine | Deterministic single-pass box/grid layout, constrained semantic visual tokens, anti-spoofing invariants, universal auto-views for all `NodeKind`s (`api`, `database`, `object`, `term/*`, `ui/*`), `aep://` navigation, and shared human/agent coordinate outputs |
| `aep-terminal` | [Virtual Terminal & Command Sessions](./spec/subprotocols/aep-terminal.md) | SSH / PTY / Warp Blocks | Dual-mode terminal decoupled from graphical `aep-ui`: structured `term/command` blocks (`cwd`, `stdout`/`stderr`, `exitCode`) plus virtual character grid (`term/screen`), signals, resize, and raw duplex PTY channel |
| `aep-storage` | [Objects, Directories, Prefix Trees & Substructures](./spec/subprotocols/aep-storage.md) | WebDAV / S3 | Bidirectional `data.getBinary`/`data.putBinary`, `physical` vs. `logical` storage, hierarchical directories (`storage/directory`), flat key-prefix trees (`storage/bucket`, `storage/prefix`), `object/*` nodes, and optional addressable object substructures (`substructure/heading`, `frame`, `segment`, `track`, `layer`, `region`) |
| `aep-db` | [Databases, Schemas & Partial Views](./spec/subprotocols/aep-db.md) | ODBC / GraphQL | `Database` nodes (`db/relational`, `db/document`, `db/keyval` for Postgres/Mongo/Redis/etc.), schema definitions (`db/table-def`, `db/column-def`, `db/keyspace-def`), generic `data/*` nodes, `db/query` & `db/results`, and partial `state.view` (`filter`, `sort`, `projection`, `isPartial`) |
| `aep-script` | [Sandboxed WASM & JS Scripting](./spec/subprotocols/aep-script.md) | WASM / Service Workers | Optional client-side and server-side capability-sandboxed execution (`application/wasm` + `text/javascript`), `script.exec` automations, `script.defineMethod` composite methods, fuel/memory/timeout limits, and strict ACL/HITL intersection |
| `aep-identity` | [Agent Keys & Attenuated Delegation](./spec/subprotocols/aep-identity.md) | OIDC / DIDs (Agent-Native) | Optional agent-optimized cryptographic identities (`aep-key:*`, `did:aep:*`), `tls-exporter` session binding, offline-attenuated multi-hop delegation chains aligned with `priorNodes`, and `identity.*` RPCs |
| `aep-access` | [Agent ACLs & Approval Workflows](./spec/subprotocols/aep-access.md) | OPA / Zanzibar (Agent-Native) | Optional agent-optimized local trie-indexed and remote QUIC/AEP ACL resolver (`access.check`, `resolve`, `resolveBatch`, push invalidation) plus multi-party HITL & supervisor-agent approval workflows |

---

## Core Architectural Evolution (`0.2.0-beta.0`)

- **Layered Protocol Suite (`AEP-Core` + 10 Sub-Protocols)**: Every AEP implementation speaks compact `AEP-Core` and negotiates only the sub-protocols (`aep-mesh`, `aep-stream`, `aep-ui`, `aep-render`, `aep-terminal`, `aep-storage`, `aep-db`, `aep-script`, `aep-identity`, `aep-access`) and fine-grained `features` it actually supports.
- **Strict Identity & ACL Neutrality**: AEP does not prescribe an IAM directory or policy language. It standardizes verifiable transit authentication, `priorNodes` caller-lineage forwarding, neutral PEP authorization hooks (`allow | deny | elevate`), step-up `ELEVATION_REQUIRED` challenges, and pluggable HITL / external approval hooks (`approval.request` / `approval.resolve`).
- **Bidirectional Downstream/Upstream Polarity & Rooted DAG**: **Downstream** flows toward the origin Agent Client; **upstream** extends toward mounted providers. A composite projection forms a **Rooted DAG** with `priorNodes` hop lineage, sibling discovery, dynamic session-time mounts, and symmetric downstream-exported hooks and `Channel`s invoked via standard `node.invoke` and `channel.open`.
- **MIME-Style `main/subtype` Types, `TreeType`s & `Locality`**: Uniform MIME-style `TypeTag`s (`ui/window`, `db/relational`, `storage/prefix`, `input/text`), explicit subtree `TreeType` hints, and `locality: "physical" | "logical"`.
- **Clean Pure-Structure vs. Data/Object Split & Standardized Verbs**: `StructureElement` carries pure layout and flow-prose geometry (`layout/*`, `doc/*`), while `Database`, `DataContainer`, and `ObjectNode` model databases (with `state.view` partial projections), directories, prefix trees, bidirectional objects, and addressable substructures—all operated via uniform `read`, `write`, `edit`, `create`, `list`, `query`, `filter`, `sort`, `remove`, `removeMany`, `copy`, `move`, and `invoke` verbs.

## Core Governance

See [AGENTS.md](./AGENTS.md) for repository authoring and collaboration rules.

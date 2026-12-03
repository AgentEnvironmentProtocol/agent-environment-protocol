# 00 — Overview & Architecture

## 1. Scope & Objectives

The **Agent Environment Protocol (AEP)** defines a layered, language-agnostic, transport-agnostic **protocol suite** enabling autonomous agents to observe, sense, reason over, and act within arbitrary target environments—including desktops, browsers, terminals, headless programmatic APIs, object stores, multi-model databases, mobile devices, cloud workspaces, and physical robotic systems.

AEP adheres to seven core design constraints:

- **Layered Protocol Suite (`AEP-Core` + Sub-Protocols)**: Modeled after HTTP + WebSockets + WebRTC, `AEP-Core` defines the minimal Control Plane and node object model required by every AEP peer, while ten optional negotiable sub-protocols (`aep-mesh`, `aep-stream`, `aep-ui`, `aep-render`, `aep-terminal`, `aep-storage`, `aep-db`, `aep-script`, `aep-identity`, `aep-access`) add mesh routing, streaming, UI, rapid rendering, terminals, storage, databases, scripting, agent identity, and access control.
- **Strict Identity & ACL Neutrality**: `AEP-Core` is **not** an Identity Provider (IdP) or an Access Control policy engine. It defines neutral wire carriers for authentication proofs, `priorNodes` caller lineage, Policy Enforcement Point (PEP) hooks, step-up elevation challenges, and pluggable Human-in-the-Loop (HITL) / external approval hooks—allowing OIDC, mTLS, OS-peer, OPA, or the suite's optional agent-optimized [`aep-identity`](./subprotocols/aep-identity.md) and [`aep-access`](./subprotocols/aep-access.md) protocols to plug in cleanly.
- **Language-Agnostic & Transport-Agnostic**: Protocol semantics, grammar productions, data models, and RPC contracts avoid language lock-in and delegate transport framing, encryption, and networking to QUIC, WebRTC, WebSockets, or local IPC. See [04 — Transport & Security in Transit](./04-transport-and-security.md).
- **Binary-First with Lossless JSON Equivalence**: Structured Control-Plane objects prefer compact binary serialization (Protocol Buffers) with lossless JSON representation for debugging and browser/text transports.
- **Authoritative State Projection & Capability-Sandboxed Scripting**: Nodes project authoritative state controlled by their owning peer. Servers MUST NOT push or execute unapproved scripts on a downstream client; optional **WebAssembly (`wasm`) and JavaScript (`js`)** scripting (`aep-script`) MAY run on either server or client **only** inside a deterministic, capability-sandboxed runtime explicitly enabled by the host and gated by authorization + optional HITL approval.
- **MIME-Style Open Taxonomy**: Core AEP defines 14 strict structural `NodeKind`s alongside MIME-style `TypeTag`s (`main/subtype[+suffix]`), explicit `TreeType` hints, and `locality` (`"physical" | "logical"`). Core parsers never break on unrecognized domain subtypes.
- **Declarative Configuration**: Servers, clients, listeners, connections, static/dynamic mounts, downstream exports, authorization/approval hooks, and scripting limits can be declared deterministically via `aep.config.json` ([06 — Configuration & Manifests](./06-configuration.md)).

---

## 2. Downstream/Upstream Polarity & Rooted DAG "Body of Senses"

### 2.1 Directional Terminology (Normative)

Throughout the AEP suite, directional terms are defined strictly relative to the origin Agent Client:

- **Downstream**: Toward the origin **Agent Client** (and intermediate aggregators/relays closer to the client). The origin Agent Client is the terminal downstream root.
- **Upstream**: Further away from the origin Agent Client, toward mounted target environment servers, services, databases, or hardware providers.
- **Lineage (`priorNodes`)**: Every hop traversed from the origin client toward an upstream provider is recorded in an ordered `priorNodes` array (`priorNodes[0]` = origin client; `priorNodes[last]` = immediate downstream caller).
- **Siblings**: Two or more upstream providers mounted under the same immediate downstream coordinator.

### 2.2 The Rooted DAG Model

AEP replaces fixed, one-way, OS-specific hierarchies with a **modular, bidirectional passthrough I/O Directed Acyclic Graph (DAG)** rooted at the downstream client:

- A **single AEP client** connects to one or multiple upstream AEP providers simultaneously, assembling one navigable **body of senses and actuation** (`OU`, `Interface`, `Api`, `Endpoint`, `Database`, `DataContainer`, `ObjectNode`, pure `StructureElement`, `ComponentElement`, `DocumentElement`, `ViewElement`, `EditableElement`, `ControlElement`, and `Channel`).
- **DAG Aliasing & Cycle Prevention (`aep-mesh`)**: Shared upstream resources (such as a shared database, object store, or telemetry bus) MAY be mounted at multiple anchor points across intermediate hosts, forming a **Rooted DAG** rather than a strict single-parent tree. `priorNodes` lineage prevents cyclic mounts (`MOUNT_CYCLE`), while `uid` and origin metadata allow clients to recognize aliased targets.
- **Symmetric Downstream Exports & Peer Interaction (`aep-mesh`)**: Because AEP's wire envelope is symmetric, a downstream client or intermediate host MAY project an optional **Downstream Export Tree** (such as an `api/launcher` hook on a desktop host or a client `sensor/mic` / `sensor/camera` `Channel`). Upstream servers call those hooks or open shared channels using standard **`node.invoke`** and **`channel.open`** with `route.target = "downstream"`, and authorized siblings interact via **`tree.siblings`** or brokered **`peer.connect`** sessions. See [Mesh, DAG Routing & Dynamic Mounts](./subprotocols/aep-mesh.md).
- **Dynamic Session Mounting (`aep-mesh`)**: Authorized peers MAY attach and detach subtrees mid-session via `tree.mount` / `tree.unmount` (both host-initiated pull mounts and launched-process push mounts).

### 2.3 Multi-Agent & Dual-Speed ("System 1 / System 2") Harnesses

- **System 1 (Fast Reflex / Event-Driven Loops)**: Subscribe directly to `aep-stream` `Channel`s and `node.event` notifications, or offload tight control loops via `aep-script`, reacting in real time without head-of-line blocking.
- **System 2 (Slow Planning / Request-Driven Loops)**: Query trees (`tree.query`), inspect partial database views (`state.view`), obtain cropped/resized `data.render` groundings, invoke standardized methods (`node.invoke`), and satisfy step-up elevation (`session.elevate` / `approval.request`) concurrently over the same session.
- **Safe Multi-Agent Coordination**: Concurrent agents coordinate safely via cooperative subtree leases (`session.acquireLease` / `session.releaseLease`) and optimistic concurrency (`revision` / `expectedRevision`).

---

## 3. Protocol Suite Architecture (`AEP-Core` + 10 Sub-Protocols)

Every AEP implementation supports **`aep-core`** and declares which optional sub-protocols and fine-grained `features` it supports in `Head["aep.protocols"]` during `session.initialize`:

| Protocol | Status | Core Responsibility |
| --- | --- | --- |
| **`aep-core`** | **Required** | Wire envelope (`route`, `seq`), handshake & `aep.protocols` detection, `Head`/`Body`, 14 `NodeKind`s, MIME `TypeTag`s, `Locality`, `tree.get`/`query`, `node.get`/`loadChildren`/`invoke`, standardized CRUD/collection verbs, notifications, transit crypto/auth, and neutral PEP/Elevation/Approval hooks. |
| **`aep-mesh`** | Optional | Rooted DAG passthrough, `priorNodes` lineage, downstream exported hooks/channels, dynamic `tree.mount`/`unmount`, `tree.siblings`, and brokered `peer.connect`. |
| **`aep-stream`** | Optional | Continuous/seekable `Channel` streams (`channel.open`, `configure`, `send`, `seek`, `sample`, `close`), live media controls (`volume`, `resolution`, `bitrate`), and `record`/`snapshot`/`clip` shortcuts. |
| **`aep-ui`** | Optional | Visual `Interface` & pure-layout `StructureElement`, `DocumentElement`, `ComponentElement`, `ViewElement`/`EditableElement`/`ControlElement` semantics, unified `data.render(target, settings)`, and client-side `minimal` synthesizer. |
| **`aep-render`** | Optional | Rapid Render Engine & AEP Browser: deterministic zero-HTML/CSS single-pass box/grid layout, constrained semantic tokens, anti-spoofing invariants, universal auto-views across all `NodeKind`s, and `aep://` navigation. |
| **`aep-terminal`** | Optional | Dual-mode virtual terminal decoupled from `aep-ui`: structured `term/command` blocks (`cwd`, `stdout`/`stderr`, `exitCode`) plus `term/screen` character grid, signals, resize, and duplex PTY stream. |
| **`aep-storage`** | Optional | Bidirectional `data.getBinary`/`putBinary`, `physical` vs. `logical` storage, directories (`storage/directory`), prefix trees (`storage/prefix`), `object/*`, and addressable substructures (`substructure/*`). |
| **`aep-db`** | Optional | `Database` nodes (`db/relational`, `db/document`, `db/keyval`), schema definitions, `db/query`/`db/results`, and partial `state.view` (`filter`, `sort`, `isPartial`). |
| **`aep-script`** | Optional | Client-side or server-side capability-sandboxed `WASM` + `JS` execution (`script.exec`, `script.defineMethod`) strictly intersected with session ACLs and approval hooks. |
| **`aep-identity`** | Optional | Agent-optimized cryptographic identities (`aep-key:*`, `did:aep:*`), `tls-exporter` session binding, and offline-attenuated multi-hop delegation chains. |
| **`aep-access`** | Optional | Agent-optimized local trie-indexed and remote QUIC/AEP ACL resolver (`access.check`, `resolve`, `resolveBatch`, push invalidation) plus HITL & supervisor-agent approval workflows. |

See [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md) for capability schemas and partial-support detection rules.

---

## 4. Boundary of Concerns

1. **Control Plane**: Bidirectional, reliable, ordered RPCs and notifications (`session.*`, `tree.*`, `node.*`, `approval.*`, `script.*`, `head.updated`, `mount.*`), directional `route` selection, and lightweight Data-Plane references (`BinaryRef`, `StreamRef`).
2. **Data Plane**: Bidirectional discrete binary/object transfer (`data.getBinary`, `data.putBinary`), unified rendering (`data.render(target, settings)`), and continuous/seekable binary or structured-event `Channel` I/O (`channel.*`).
3. **Transport & Networking (Delegated)**: **QUIC** (TLS 1.3, `ALPN: "aep/1"`), **WebRTC** (`DTLS-SRTP`), **`wss://`** (TLS 1.3), and OS-authenticated local IPC (`unix`, `named-pipe`, `stdio`). See [04 — Transport & Security in Transit](./04-transport-and-security.md).
4. **Identity & ACL Policy Systems (External / Neutral)**: AEP is neutral toward identity directories and ACL/policy languages. It carries verifiable credentials, `priorNodes` lineage, and PEP/Approval wire hooks so local configs, OIDC/mTLS, OPA, or dedicated companion Identity and ACL protocols plug in without modifying AEP.

---

## 5. High-Level DAG & Container Structure

Every AEP projection (both upstream provider trees and optional downstream exported trees) is rooted at a `Root` containing `Head` and `Body`:

```text
Root
 ├── Head (Meta*, aep.protocolVersion, aep.treeType, aep.protocols, aep.priorNodes, aep.security, ...)
 └── Body (OU | Interface | Api | Database | DataContainer | ObjectNode | Channel)*
      ├── OU [locality=physical|logical] ──▶ (OU | Interface | Api | Database | DataContainer | ObjectNode | Channel)*
      ├── Interface [locality=physical|logical] ──▶ (Element | DataContainer | ObjectNode | Interface | Channel)*
      │    └── Element (structure | component | document | view | editable | control)
      │         ├── StructureElement (pure layout/prose) ──▶ (Element | DataContainer | ObjectNode | Interface)*
      │         ├── ComponentElement (owns Channels)     ──▶ (Element | DataContainer | ObjectNode | Interface | Channel)*
      │         ├── DocumentElement (rich flow prose)    ──▶ (Element | DataContainer | ObjectNode | Interface)*
      │         ├── ViewElement (read-only view)         ──▶ Element*
      │         ├── EditableElement (stateful input)     ──▶ Element*
      │         └── ControlElement (stateless trigger)   ──▶ Element*
      ├── Api ──▶ (Endpoint | Api | DataContainer | ObjectNode | Channel)*
      │    └── Endpoint ──▶ (Endpoint | DataContainer | ObjectNode | Channel)*
      ├── Database [db/relational|document|keyval] ──▶ (Database | DataContainer | ObjectNode | Channel)*
      ├── DataContainer [schema defs, tables, records, KV, forms, query, results, state.view]
      │    └── (DataContainer | Element | ObjectNode | Interface | Channel)*
      ├── ObjectNode [storage/bucket|directory|prefix, object/*, substructure/*]
      │    └── (ObjectNode | DataContainer | StructureElement | ViewElement | Channel)*
      └── Channel (leaf: sense | act | duplex; binary | event)
```

See [01 — Formal Grammar](./01-formal-grammar.md) for the normative EBNF specification and [02 — Tree Nodes & Data Model](./02-tree-nodes.md) for field-level semantics.

---

## 6. Architecture Overview Diagram

```mermaid
flowchart LR
    Client["Downstream Origin Client<br/>(Unified Body of Senses + Optional Exports)"]
    Mid["Intermediate Coordinator / Host<br/>(aep-mesh: priorNodes, Dynamic Mounts)"]
    UpA["Upstream Provider A<br/>(aep-ui + aep-stream)"]
    UpB["Upstream Provider B<br/>(aep-storage + aep-db)"]
    Ext["External Identity & ACL / HITL Hooks<br/>(OIDC / mTLS / External ACL Protocol)"]

    Client <-->|"AEP Control & Data Planes<br/>(QUIC TLS 1.3 / WSS / IPC)"| Mid
    Mid <-->|"Upstream Mount + Downstream Exports"| UpA
    Mid <-->|"Upstream Mount + Downstream Exports"| UpB
    Mid -.->|"Neutral Auth / PEP / Approval Hooks"| Ext
    UpA -.->|"Brokered Sibling Peer Link<br/>(peer.connect)"| UpB
```

---

## 7. Related Documents

- **Core**: [01 — Formal Grammar](./01-formal-grammar.md) | [02 — Tree Nodes & Data Model](./02-tree-nodes.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [04 — Transport & Security in Transit](./04-transport-and-security.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md) | [06 — Configuration & Manifests](./06-configuration.md) | [07 — Scenarios & Examples](./07-scenarios-and-examples.md)
- **Sub-Protocols**: [`aep-mesh`](./subprotocols/aep-mesh.md) | [`aep-stream`](./subprotocols/aep-stream.md) | [`aep-ui`](./subprotocols/aep-ui.md) | [`aep-render`](./subprotocols/aep-render.md) | [`aep-terminal`](./subprotocols/aep-terminal.md) | [`aep-storage`](./subprotocols/aep-storage.md) | [`aep-db`](./subprotocols/aep-db.md) | [`aep-script`](./subprotocols/aep-script.md) | [`aep-identity`](./subprotocols/aep-identity.md) | [`aep-access`](./subprotocols/aep-access.md)

# 07 — Scenarios & Examples

This document walks through six end-to-end scenarios demonstrating **`AEP-Core` (`0.2.0-beta.0`)** together with the modular sub-protocols (**`aep-mesh`**, **`aep-stream`**, **`aep-ui`**, **`aep-render`**, **`aep-terminal`**, **`aep-storage`**, **`aep-db`**, **`aep-script`**, **`aep-identity`**, **`aep-access`**) and neutral external ACL / HITL approval hooks.

Related documents: [00 — Overview](./00-overview.md) | [02 — Tree Nodes & Data Model](./02-tree-nodes.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md)

---

## Scenario 1 — Bidirectional Desktop Host: Downstream App Launcher, Dynamic Push Mount & Shared Client Mic

**Sub-Protocols**: `aep-core`, `aep-mesh`, `aep-ui`, `aep-stream`.  
**Goal**: An upstream assistant service inside a desktop session invokes the downstream desktop orchestrator's exported `api/launcher` (`route.target = "downstream"`), the newly launched app dynamically push-mounts onto `/workstation/apps/notes` via `tree.mount`, and the assistant opens the downstream client's shared microphone `Channel` after HITL approval (`approval.request`).

### Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Client as Downstream Client (exports: /mic)
    participant Desktop as Desktop Host (exports: /launcher)
    participant App as Upstream Voice Assistant
    participant Notes as Newly Launched Notes App

    Client->>Desktop: session.initialize (protocols={aep-core, aep-mesh, aep-ui, aep-stream as ProtocolDescriptors}, downstreamExport={enabled:true})
    Desktop-->>Client: Result (head.aep.protocols, head.aep.priorNodes=[client])

    App->>Desktop: node.invoke (route={target:"downstream"}, path="/launcher", method="openApp", params={app:"notes"})
    Desktop->>Notes: Spawn subprocess with local IPC mount token
    Notes->>Desktop: tree.mount (mode="push", anchorPath="/workstation/apps/notes")
    Desktop-->>Client: mount.attached + node.added (parentPath="/workstation/apps", node={id:"notes", kind:"interface", type:"ui/window"})

    App->>Desktop: channel.open (route={target:"downstream", hopId:"client"}, path="/mic")
    Desktop->>Client: approval.request (approvalId="apr-1", operation="channel.open:/mic", reason="Voice dictation requested")
    Client-->>Desktop: approval.resolve (approvalId="apr-1", decision="approved")
    Desktop->>Client: channel.open (path="/mic")
    Client-->>App: channel.chunk (audio/opus sense frames)
```

---

## Scenario 2 — Rooted DAG, `priorNodes` & Brokered Sibling Object Exchange with Substructures

**Sub-Protocols**: `aep-core`, `aep-mesh`, `aep-storage`.  
**Goal**: An intermediate coordinator mounts a local physical directory (`storage/directory`, `locality = "physical"`) and a cloud S3-like prefix bucket (`storage/bucket`, `locality = "logical"`). Both providers appear in a Rooted DAG (`priorNodes` prevents cycles). The agent inspects a PDF's headings and a video's keyframe segments via addressable `substructure/*` children, then copies a clip directly between siblings via `tree.siblings` + `peer.connect`.

### Projected DAG Tree

```text
Root [aep.treeType="env/composite"]
 └── body
      ├── object#local-disk [type="storage/directory", locality="physical"]          <-- Sibling A (Storage Daemon)
      │    └── object#manual-pdf [type="object/document", hasChildren=true]
      │         ├── object#sec-1 [type="substructure/heading", state={value:"1. Safety"}]
      │         └── object#sec-2 [type="substructure/heading", state={value:"2. Torque Specs"}]
      └── object#media-bucket [type="storage/bucket", locality="logical"]           <-- Sibling B (S3 Prefix Store)
           └── object#clips-prefix [type="storage/prefix", properties={prefix:"clips/", delimiter:"/"}]
                └── object#demo-mp4 [type="object/video", hasChildren=true, state={binaryRef:{refId:"vid-9", mediaType:"video/mp4"}}]
                     ├── object#seg-intro [type="substructure/segment", properties={timeRangeMs:{start:0, end:12000}}]
                     └── object#kf-01 [type="substructure/frame", properties={offsetMs:4500}]
```

### Interaction Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent Client
    participant Coord as Coordinator (aep-mesh)
    participant Disk as Sibling A (local-disk)
    participant Bucket as Sibling B (media-bucket)

    Agent->>Coord: node.loadChildren (path="/media-bucket/clips-prefix/demo-mp4")
    Coord-->>Agent: [seg-intro (substructure/segment), kf-01 (substructure/frame)]

    Agent->>Coord: node.invoke (path="/local-disk/manual-pdf/sec-2", method="read")
    Coord-->>Agent: Result ({value: "Maximum actuator torque is 18.5 Nm..."})

    Agent->>Coord: tree.siblings (path="/local-disk")
    Coord-->>Agent: Result ({siblings:[{siblingId:"media-bucket", anchorPath:"/media-bucket", protocols:{aep-storage: ProtocolDescriptor}, peerConnectSupported:true}]})

    Agent->>Coord: node.invoke (path="/media-bucket/clips-prefix/demo-mp4/seg-intro", method="copy", params={toPath:"/clips/intro.mp4", targetRoute:{target:"sibling", siblingId:"local-disk"}})
    Coord->>Bucket: node.invoke copy (proxied, targetRoute sibling local-disk)
    Bucket->>Coord: peer.connect (targetSiblingId="local-disk", requestedProtocols=["aep-storage"])
    Coord-->>Bucket: Result ({peerSessionId, transport:"quic", uri, peerToken, expiresAt})
    Bucket->>Disk: data.putBinary (path="/clips/intro.mp4", raw QUIC stream, peerToken)
    Disk-->>Bucket: Result ({path:"/clips/intro.mp4", reference, writtenBytes})
    Coord-->>Agent: Result ({path:"/local-disk/clips/intro.mp4"})
```

---

## Scenario 3 — Multi-Model Databases (`db/relational`, `db/document`, `db/keyval`) & Partial `state.view`

**Sub-Protocols**: `aep-core`, `aep-db`.  
**Goal**: An agent inspects Postgres schema definitions (`db/table-def`, `db/column-def`) and a Redis keyspace (`db/keyspace-def`), reads partial projection state (`state.view`), narrows the active table projection using standardized `filter` and `sort`, runs a parameterized `query`, and cleans up stale cache keys with `removeMany`.

### Projected AEP Tree

```text
Root
 └── body
      ├── database#pg-prod [type="db/relational", locality="logical", properties={engine:"postgres", version:"17", transactions:true}]
      │    ├── data#public [type="db/schema"]
      │    │    ├── data#users-def [type="db/table-def", hasChildren=true]
      │    │    │    ├── data#col-id [type="db/column-def", properties={dataType:"uuid", primaryKey:true}]
      │    │    │    └── data#col-status [type="db/column-def", properties={dataType:"text", nullable:false}]
      │    │    └── data#users [type="data/table", state={view:{isPartial:true, filter:{op:"eq",field:"status",value:"active"}, sort:[{field:"created_at",dir:"desc"}], limit:25, materializedCount:25, totalCount:140210}}, methods=[query, filter, sort, create, read, edit, remove, removeMany]]
      │    └── data#audit-q [type="db/query", methods=[query]]
      └── database#redis-cache [type="db/keyval", locality="logical", properties={engine:"redis", version:"7.4"}]
           └── data#sessions-ks [type="db/keyspace-def", properties={keyPattern:"sess:*", valueType:"hash"}, methods=[list, filter, removeMany]]
                └── data#sess-42 [type="data/keyval", properties={ttlMs:180000}, state={value:{userId:"u-9", role:"editor"}}, methods=[read, write, edit, remove]]
```

---

## Scenario 4 — Unified `data.render`, Live Media Controls (`channel.configure`) & `record` Shortcut

**Sub-Protocols**: `aep-core`, `aep-ui`, `aep-stream`, `aep-storage`.  
**Goal**: An agent captures a cropped, resized, compressed express UI snapshot using unified `data.render(target, settings)`, turns down volume and switches a live camera channel from 1080p to 720p using `channel.configure`, and records a 10-second video clip directly on the server via the `record` shortcut without streaming raw video frames through the LLM harness.

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent Client
    participant Server as Media & UI Server

    Agent->>Server: data.render (path="/desktop/studio-win", settings={fidelity:"express", format:"image/jpeg", quality:80, crop:{x:0,y:0,width:1280,height:720,coordSpace:"pixel"}, resize:{width:640,fit:"contain"}, annotatePaths:true})
    Server-->>Agent: Result (640x360 JPEG + pathMap)

    Agent->>Server: channel.open (path="/desktop/studio-win/preview/cam-feed")
    Server-->>Agent: subscriptionId="sub-1"
    Agent->>Server: channel.configure (subscriptionId="sub-1", params={resolution:{width:1280,height:720}, frameRate:15, volume:0.25})
    Server-->>Agent: Result ({applied:{resolution:{width:1280,height:720}, frameRate:15, volume:0.25}})

    Agent->>Server: node.invoke (path="/desktop/studio-win/preview/cam-feed", method="record", params={durationMs:10000, format:"video/mp4", savePath:"/recordings/clip-1.mp4"})
    Server-->>Agent: Result ({objectPath:"/recordings/clip-1.mp4", binaryRef:{refId:"bin-clip-1", mediaType:"video/mp4", sizeBytes:4194304}})
```

---

## Scenario 5 — External ACL Hook + Sandboxed `WASM`/`JS` Custom Method & Client Automation

**Sub-Protocols**: `aep-core`, `aep-db`, `aep-script`.  
**Goal**: An agent attaches a reusable composite `js` method (`reconcileInvoices`) to a server subtree via `script.defineMethod`, then runs an inline `wasm` automation on its local client runtime (`script.exec`) across multiple mounts—with every host call enforced by the server's external ACL hook and fuel/memory limits.

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agent Client (aep-script)
    participant Server as Billing Server (aep-script)
    participant ACL as External ACL Hook (PDP)

    Agent->>Server: script.defineMethod (targetPath="/services/billing", methodName="reconcileInvoices", engine="js", code="export default async function(ctx) { ... }", capabilities={allowedPaths:["/services/billing"], allowedSideEffects:["read","write"]}, limits={maxFuel:500000, timeoutMs:2000})
    Server->>ACL: PEP Check (principal, priorNodes, target="/services/billing", op="script.defineMethod")
    ACL-->>Server: allow
    Server-->>Agent: Result ({targetPath:"/services/billing", methodName:"reconcileInvoices", revision:12})
    Server-->>Agent: node.updated (path="/services/billing", node={methods:[..., {name:"reconcileInvoices", meta:{"aep.scripted":true}}]})

    Agent->>Server: node.invoke (path="/services/billing", method="reconcileInvoices", params={month:"2026-11"})
    Server->>ACL: PEP Check per host ABI call (read / query / edit)
    ACL-->>Server: allow
    Server-->>Agent: Result ({reconciledCount: 42})

    Agent->>Agent: script.exec (engine="wasm", capabilities={allowedPaths:["/services/billing","/services/ledger"], allowedSideEffects:["read"]}, limits={maxFuel:200000, timeoutMs:2000})
    Agent->>Server: Host ABI calls as node.invoke / tree.query (read)
    Server->>ACL: PEP Check per call
    ACL-->>Server: allow
    Server-->>Agent: Results (consumed inside the client sandbox)
```

---

## Scenario 6 — AEP Browser (`aep-render`), Virtual Terminal (`aep-terminal`) & Attenuated Agent Delegation (`aep-identity` + `aep-access`)

**Sub-Protocols**: `aep-core`, `aep-render`, `aep-terminal`, `aep-db`, `aep-identity`, `aep-access`.  
**Goal**: A user opens `aep://sandbox.internal/workspace/shell` in a lightweight **AEP Browser** powered by `aep-render`. An orchestrator agent issues an offline-attenuated `aep-identity` delegation token for a worker sub-agent restricted to `/workspace/shell` (`exec` only) and `/db/logs` (`read` only), evaluated by `aep-access`, while the worker runs `pytest` via structured `term/command` blocks in `aep-terminal` and renders the live result cleanly in the browser without HTML or CSS.

### Interaction Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Orch as Orchestrator Agent (aep-key:root)
    participant Worker as Sub-Agent (aep-key:worker)
    participant Host as Sandbox Server (aep-terminal + aep-db)
    participant Access as Remote aep-access PDP
    participant Browser as Human AEP Browser (aep-render)

    Orch->>Orch: Sign CaveatBlock offline (subjectKey="aep-key:worker", allowedPaths=["/workspace/shell","/db/logs"], expiresAt=now+300s)
    Orch-->>Worker: Attenuated delegation chain token

    Worker->>Host: session.initialize (security={mode:"challenge-response", keyId:"aep-key:worker"}, protocols={aep-core, aep-terminal, aep-db, aep-identity, aep-access as ProtocolDescriptors})
    Host-->>Worker: Result (authRequired=true, challenge={challengeId, algorithm, nonce, expiresAt})
    Worker->>Host: session.authenticate (mode="challenge-response", challengeId, token=delegation chain, signature over chainHash+tlsExporter+sessionId)
    Host-->>Worker: Result (authenticated=true, security={principal={id:"aep-key:worker", delegatorId:"aep-key:root"}})

    Worker->>Host: node.invoke (path="/workspace/shell", method="exec", params={command:"pytest -q", wait:true})
    Host->>Access: access.resolve (principal, priorNodes, path="/workspace/shell", op="exec")
    Access-->>Host: allow
    Host-->>Browser: node.added (parentPath="/workspace/shell/history", node={id:"cmd-12", type:"term/command", state={status:"running"}})
    Host-->>Browser: node.updated (path="/workspace/shell/history/cmd-12", node={state={status:"succeeded", exitCode:0, durationMs:840}})
    Host-->>Worker: Result ({commandPath:"/workspace/shell/history/cmd-12", status:"succeeded", exitCode:0, stdout:"18 passed"})
```

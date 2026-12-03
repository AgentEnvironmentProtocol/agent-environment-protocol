# Sub-Protocol `aep-mesh` — Mesh, DAG Routing & Dynamic Mounts

**Protocol ID:** `aep-mesh` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-mesh"]`  
**Negotiable Features:** `dag`, `priorNodes`, `downstreamExport`, `dynamicMount`, `pushMount`, `siblings`, `brokeredPeer`

`aep-mesh` extends `aep-core` with **Rooted Directed Acyclic Graph (DAG)** composition, ordered **`priorNodes`** hop lineage, **downstream exported trees** (`route.target = "downstream"` for reverse `node.invoke` and shared client channels), **dynamic session-time mounting/unmounting** (both pull and push), **sibling discovery**, and **coordinator-routed or brokered peer-to-peer node interaction**.

Related documents: [00 — Overview](../00-overview.md) | [01 — Formal Grammar](../01-formal-grammar.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [04 — Transport & Security in Transit](../04-transport-and-security.md)

---

## 1. Directional Polarity & Rooted DAG Topology

- **Downstream**: Toward the origin **Agent Client** (the terminal downstream root).
- **Upstream**: Further away from the origin Agent Client, toward mounted target environment servers and providers.
- **Rooted DAG**: Unlike a strict single-parent tree, multiple intermediate anchors MAY mount the same shared upstream provider or resource (forming diamond DAGs). Every mounted node SHOULD preserve origin identity (`meta["aep.origin"] = { providerId, originUid, originPath }`) alongside mount-isolated handles (`uid`, `refId`) so clients can deduplicate or correlate aliased DAG paths.
- **Lineage (`priorNodes`) & Cycle Prevention**:
  - Every forwarded `session.initialize` and Control-Plane hop carries an ordered `priorNodes` array (`priorNodes[0]` = origin client, `priorNodes[last]` = immediate downstream caller):
    `{ hopId: string, providerId?: string, sessionId?: string, anchorPath?: Path, principalId?: string }`.
  - If a provider detects its own `providerId` already present in `priorNodes`, it MUST reject the mount or call with **`MOUNT_CYCLE`**.

---

## 2. Downstream Exported Trees & Reverse `node.invoke` / `channel.open`

Any downstream peer (origin client or intermediate coordinator) advertising `downstreamExport.enabled = true` during `session.initialize` MAY project a **Downstream Export Tree** (`Root` with `Head` + `Body`, default disabled/empty unless configured via `exports` in [06 — Configuration & Manifests](../06-configuration.md)):

- **Symmetric Method & Channel Access**: An upstream provider invokes hooks (such as a desktop `api/launcher` or `api/clipboard`), reads/writes exported `object/*` nodes, or opens exported `Channel`s (such as a client `sensor/mic` or `sensor/camera`) over the existing bidirectional session using standard **`node.invoke`**, **`tree.get`**, **`tree.query`**, **`data.getBinary`**, **`data.putBinary`**, and **`channel.open`** with `route: { target: "downstream" }`.
- **Multi-Hop Downstream Addressing**: An upstream server MAY specify `route: { target: "downstream", hopId }` to target an earlier ancestor in `priorNodes` (such as the origin client across an intermediate relay), subject to intermediate relay ACL policies.
- **Mandatory Security Gate**: Before executing any reverse call, the downstream peer MUST verify the upstream server's identity (TLS/mTLS/`os-peer`), evaluate its local/external PEP hook (`ACCESS_DENIED`), and enforce `DOWNSTREAM_EXPORT_DISABLED` if exports are not active. Sensitive downstream devices (`sensor/mic`, `sensor/camera`) SHOULD require `ELEVATION_REQUIRED` + HITL `approval.request` before opening.

---

## 3. Grammar Containment & Path / Reference Rewriting

Mounts MUST preserve the containment grammar in [01 — Formal Grammar](../01-formal-grammar.md):

Every top-level node of a mounted subtree (a remote `Body` child, or a single remote node) MUST be a valid child production of the anchor parent under [01 — Formal Grammar](../01-formal-grammar.md); `Body` (`/`) accepts only `OU`, `Interface`, `Api`, `Database`, `DataContainer`, `ObjectNode`, and `Channel`. A mount violating this MUST fail with `INVALID_MESSAGE`.

| Mounted Node Kind | Valid Anchor Parent Kinds |
| --- | --- |
| `OU` | `Body` (`/`), `OU` |
| `Api` | `Body` (`/`), `OU`, `Api` |
| `Endpoint` | `Api`, `Endpoint` |
| `Database` | `Body` (`/`), `OU`, `Database` |
| `Interface` | `Body` (`/`), `OU`, `Interface`, `DataContainer`, `StructureElement`, `ComponentElement`, `DocumentElement` |
| `DataContainer` | `Body` (`/`), `OU`, `Interface`, `Api`, `Endpoint`, `Database`, `DataContainer`, `ObjectNode`, `StructureElement`, `ComponentElement`, `DocumentElement` |
| `ObjectNode` | `Body` (`/`), `OU`, `Interface`, `Api`, `Endpoint`, `Database`, `DataContainer`, `ObjectNode`, `StructureElement`, `ComponentElement`, `DocumentElement` |
| `StructureElement`, `ComponentElement`, `DocumentElement` | `Interface`, `DataContainer`, `StructureElement`, `ComponentElement`, `DocumentElement`, `ViewElement`, `EditableElement`, `ControlElement` |
| `ViewElement` | `Interface`, `DataContainer`, `ObjectNode`, `StructureElement`, `ComponentElement`, `DocumentElement`, `ViewElement`, `EditableElement`, `ControlElement` |
| `EditableElement`, `ControlElement` | `Interface`, `DataContainer`, `StructureElement`, `ComponentElement`, `DocumentElement`, `ViewElement`, `EditableElement`, `ControlElement` |
| `Channel` | `Body` (`/`), `OU`, `Interface`, `Api`, `Endpoint`, `Database`, `DataContainer`, `ObjectNode`, `ComponentElement` |

Mount hosts MUST transparently:
1. Strip anchor prefix `A` on inbound upstream requests (`A + R -> remotePath + R`) and prepend `A` on outbound `node.added`, `node.updated`, `node.moved`, `node.removed`, `node.event`, `state.channelRef`, `tree.query` results, and `data.render` `pathMap` entries.
2. Isolate `BinaryRef.refId`, `StreamRef.refId`, and `NodeHeader.uid` handles across mounted providers.
3. Enforce upstream `session.role = "observer"` clamping locally before forwarding upstream.

---

## 4. Dynamic Session-Time Mounting (`tree.mount` / `tree.unmount` / `tree.listMounts`)

When feature `"dynamicMount"` is active, authorized controllers or spawned providers MAY mount and unmount subtrees mid-session without restarting the server:

1. **`tree.mount`**
   - **Params**: `{ mountId?: Segment, mode?: "pull" | "push", anchorPath: Path, remotePath?: Path, connection?: ConnectionConfig | string, treeType?: TreeType, replace?: boolean, lazy?: boolean, timeoutMs?: number, authPropagation?: object, allowElevation?: boolean }`
     - **`mode = "pull"`** *(default)*: Host opens an outbound connection to `connection` and mounts it at `anchorPath`.
     - **`mode = "push"`** *(requires `"pushMount"` feature)*: A newly launched subprocess or app connects inbound to the host's listener with a mount authorization token and registers its own `Root` subtree directly onto `anchorPath` over that session.
   - **Result**: `{ mountId: Segment, anchorPath: Path, status: "mounted" | "pending", protocols: Record<ProtocolId, ProtocolDescriptor> }`
   - **Errors**: `MOUNT_ALREADY_EXISTS` (if `anchorPath` occupied and `replace !== true`), `MOUNT_CYCLE`, `INVALID_MESSAGE` (containment violation), `ACCESS_DENIED`.
2. **`tree.unmount`**
   - **Params**: `{ mountId?: Segment, anchorPath?: Path, force?: boolean }`
   - **Result**: `{ unmounted: true, mountId: Segment, anchorPath: Path }` (returns `MOUNT_NOT_FOUND` if missing).
3. **`tree.listMounts`**
   - **Params**: `{ rootPath?: Path }`
   - **Result**: `{ mounts: Array<{ mountId: Segment, anchorPath: Path, remotePath: Path, mode: "pull" | "push", status: "healthy" | "degraded" | "unavailable", treeType?: TreeType, protocols?: object }> }`
4. **Mount Lifecycle Notifications**:
   - `mount.attached`: `{ mountId, anchorPath, mode, treeType?, protocols? }` (paired with `node.added` at `anchorPath`).
   - `mount.detached`: `{ mountId, anchorPath, reason? }` (paired with `node.removed`).
   - `mount.statusChanged`: `{ mountId, anchorPath, status, error? }`.

---

## 5. Sibling Detection & Node-to-Node Interaction (`tree.siblings` & `peer.connect`)

In distributed systems, upstream nodes mounted under a common coordinator frequently need to exchange objects, trigger workflows, or stream directly to siblings without hair-pinning bulk data through the origin client:

1. **`tree.siblings`** (`features` includes `"siblings"`):
   - **Params**: `{ path?: Path, types?: TypePattern[], hasProtocol?: ProtocolId }` (`path` defaults to caller's mount anchor).
   - **Result**: `{ siblings: Array<{ siblingId: Segment, anchorPath: Path, treeType?: TreeType, protocols: Record<ProtocolId, ProtocolDescriptor>, peerConnectSupported: boolean }> }`.
   - Coordinators MUST filter results by the caller's PEP/ACL visibility so unauthorized siblings remain hidden.
2. **Coordinator-Routed Sibling Calls**:
   - An upstream provider calls `node.invoke`, `data.getBinary`, or `data.putBinary` with `route: { target: "sibling", siblingId }` (failing with `SIBLING_NOT_FOUND` if absent or unauthorized). The coordinator evaluates PEP rules and proxies the call across to the sibling.
3. **Brokered Direct Peer Session (`peer.connect`)** (`features` includes `"brokeredPeer"`):
   - For high-throughput transfers (e.g., copying multi-GB objects between two storage siblings or streaming video directly between peers):
   - **Params**: `{ targetSiblingId: Segment, requestedProtocols: ProtocolId[], scopes?: string[], ttlMs?: number }`
   - **Result**: `{ peerSessionId: string, transport: "quic" | "webrtc" | "wss", uri: string, tlsPinSha256?: string[], peerToken: string, expiresAt: string }`.
   - The sibling dials the direct encrypted endpoint using `peerToken` and executes standard AEP RPCs (`data.putBinary`, `channel.open`, `node.invoke`) directly without traversing the downstream client.

---

## 6. Load-Balanced Failover & Stream Survival

Gateways operating across replica pools MUST issue cluster-routable `sessionId`, `resumeToken`, `subscriptionId`, `BinaryRef.refId`, `StreamRef.refId`, `grantId`, and `leaseId` handles so `session.resume` and `node.moved` preserve open subscriptions and leases transparently across backend shard rebalancing and gateway replica swaps.

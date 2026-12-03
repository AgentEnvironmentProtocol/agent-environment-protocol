# 03 — Control & Data Planes

AEP operates over a **continuous, event-driven, symmetric bidirectional session** split logically into a **Control Plane** (DAG discovery, state sync, standardized methods, events, neutral authorization/approval hooks, and lightweight references) and a **Data Plane** (bidirectional binary/object transfer, unified rendering, and continuous or seekable `Channel` I/O streams).

Related documents: [00 — Overview](./00-overview.md) | [01 — Formal Grammar](./01-formal-grammar.md) | [02 — Tree Nodes & Data Model](./02-tree-nodes.md) | [04 — Transport & Security in Transit](./04-transport-and-security.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md)

---

## 1. Symmetric Control-Plane Wire Envelope

All Control-Plane messages map losslessly to one of four logical envelope variants (serialized in Protocol Buffers or JSON as negotiated at the transport boundary):

| Envelope Variant | Required Fields | Optional Fields | Purpose |
| --- | --- | --- | --- |
| **Request** | `protocolVersion`, `kind: "request"`, `id`, `method` | `params`, `route` | Invokes a Control-Plane or Data-Plane control RPC against the target peer (`upstream`, `downstream`, `sibling`, or `self`). |
| **SuccessResponse** | `protocolVersion`, `kind: "response"`, `id`, `ok: true`, `result` | — | Returns the result correlated to `Request.id`. |
| **ErrorResponse** | `protocolVersion`, `kind: "response"`, `id`, `ok: false`, `error` | — | Reports structured failure `{ code, message, data? }` correlated to `Request.id`. |
| **Notification** | `protocolVersion`, `kind: "notification"`, `method` | `params`, `seq`, `route` | One-way asynchronous event or stream frame requiring no response (`seq?: NonNegInteger` provides a per-session watermark for `session.resume`). |

### Directional Routing Selector (`route?: RouteTarget`)

Because AEP is bidirectional (`aep-mesh` and downstream exports), any `Request` or `Notification` MAY carry `route`:

- `route?: { target: "upstream" | "downstream" | "sibling" | "self", hopId?: string, siblingId?: string }`
- **Default**: Requests sent by a downstream caller default to `target: "upstream"`. Requests sent by an upstream provider over an active session default to `target: "downstream"` (targeting the immediate downstream caller's exported tree).
- If `route.target = "downstream"` and the peer has no downstream exports enabled (or `aep-mesh` downstream export is disabled), the target peer MUST fail with `DOWNSTREAM_EXPORT_DISABLED`.

### Protocol Version Enforcement

Peers MUST correlate responses by `id` and preserve causal ordering of Control-Plane mutations and notifications within a session. Once `session.initialize` (or `session.resume`) selects a session `protocolVersion`, all subsequent envelopes MUST carry that exact `protocolVersion`; mismatched post-handshake envelopes MUST be rejected with `UNSUPPORTED_VERSION`.

---

## 2. `AEP-Core` Session Lifecycle

### `session.initialize`
MUST be the first Control-Plane request on a new session. Any other Control-Plane method invoked prior to completion MUST fail with `NOT_INITIALIZED`. A single `session.initialize` establishes the session for **both** directions: once it completes, either peer MAY send requests to the other (including `route.target = "downstream"` calls against exports declared via `downstreamExport`), and no separate handshake is performed per direction.

- **Params**:
  - `clientInfo`: `{ name, version }`
  - `supportedVersions`: `string[]` (descending preference order, e.g., `["0.2.0-beta.0"]`)
  - `protocols`: `Record<ProtocolId, ProtocolDescriptor>` (client-requested suite protocols and feature sets; `"aep-core"` is mandatory)
  - `capabilities`: `CapabilitiesObject` (core capabilities; see [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md))
  - `priorNodes?`: `PriorNode[]` (forwarded downstream hop lineage when connecting through `aep-mesh` relays)
  - `downstreamExport?`: `{ enabled: boolean, treeType?: TreeType, protocols?: Record<ProtocolId, ProtocolDescriptor> }` (declares whether the caller projects a downstream export tree)
  - `security?`: `{ mode: AuthMode, token?: string, apiKey?: string, keyId?: string, reserved?: boolean }`
  - `session?`: `{ role?: "controller" | "observer", allowDowngradeToObserver?: boolean }`
- **Result**:
  - `protocolVersion`: `string` (on mismatch, reject with `UNSUPPORTED_VERSION` and `error.data: { supportedVersions, requestedVersions? }`)
  - `serverInfo`: `{ name, version }`
  - `protocols`: `Record<ProtocolId, ProtocolDescriptor>` (intersected active suite protocols and features)
  - `authRequired?`: `boolean` (`true` when two-step `"challenge-response"` requires `session.authenticate`)
  - `challenge?`: `{ challengeId, algorithm, nonce, channelBinding?, expiresAt }`
  - `head?`: `HeadMetaMap` (authoritative initial `Head`; returned once authenticated)
  - `session?`: `{ sessionId, role, policy, resumeToken? }`
  - `security`: `{ mode, principal?, sessionAuthenticated?, reserved? }`

### `session.authenticate`
Completes two-step `"challenge-response"` authentication or refreshes/rotates expiring credentials (such as `"bearer"` JWTs) in-session without interrupting active `Channel` streams or releasing `controller` reservations ([04 — Transport & Security in Transit](./04-transport-and-security.md)).

- **Params**: `{ mode: AuthMode, challengeId?: string, signature?: string, token?: string, apiKey?: string }`
- **Result**: `{ authenticated: true, head?: HeadMetaMap, session?: { sessionId, role, policy, resumeToken? }, security: { mode, principal?, sessionAuthenticated: true, expiresAt? } }`

### `session.resume`
Re-attaches a client to an existing logical session after a transport disconnect, QUIC migration failure, or gateway replica failover—preserving role, active elevation grants, subtree leases, dynamic mounts, and `Channel` subscriptions.

- **Params**: `{ sessionId: string, resumeToken: string, lastControlSeq?: number, subscriptions?: Array<{ subscriptionId: string, lastSequence?: number }> }`
- **Result**: `{ resumed: true, sessionId: string, resumeToken: string, currentControlSeq: number, replayedCount: number, resyncRequired?: boolean, head?: HeadMetaMap, subscriptions: Array<{ subscriptionId: string, status: "resumed" | "resync_required" | "closed" }> }`
- **Constraints**: Expired or unknown sessions MUST fail with `SESSION_EXPIRED`.

### `session.acquireLease` & `session.releaseLease`
Claims, renews, or releases a cooperative lock/lease on a subtree `path` (or `uid`) in `multi-controller` sessions:

- `session.acquireLease`:
  - **Params**: `{ path: Path, uid?: string, leaseId?: string, mode?: "exclusive-write" | "shared-read", durationMs?: number, holderName?: string }`
  - **Result**: `{ leaseId: string, path: Path, uid?: string, mode: "exclusive-write" | "shared-read", expiresAt: string }`
- `session.releaseLease`:
  - **Params**: `{ leaseId: string }`
  - **Result**: `{ released: true, leaseId: string }`
- **Constraints**: While an `"exclusive-write"` lease is active, competing mutating calls fail with `LEASE_CONFLICT`.

### `session.elevate` & `session.dropElevation`
Requests or revokes a scoped, time-bounded, or single-use privilege elevation grant ([04 — Transport & Security in Transit](./04-transport-and-security.md)):

- `session.elevate`:
  - **Params**: `{ challengeId?: string, targetPath?: Path, scopes?: string[], level: "confirm" | "elevated" | "admin", reason: string, durationMs?: number, singleUse?: boolean, factor: { type: AllowedFactor, proof?: string | object, waitForApproval?: boolean } }`
  - **Result**: `{ grantId: string, status: "granted" | "pending" | "denied", level: ElevationLevel, targetPath?: Path, scopes: string[], singleUse: boolean, expiresAt?: string }`
- `session.dropElevation`:
  - **Params**: `{ grantId?: string }`
  - **Result**: `{ dropped: string[] }`

### `session.close`
Gracefully terminates an active session, revoking elevation grants, releasing leases, and closing subscriptions.
- **Params**: `{ reason?: string }` -> **Result**: `{ closed: true }`.

---

## 3. `AEP-Core` Tree, Node & Neutral Approval RPCs

### Root Path Handling

The root path `"/"` addresses `Body` itself, which is a virtual container and not a `Node`. It is accepted only by `tree.get`, `tree.query` (`rootPath`), `tree.listMounts` (`rootPath`), `tree.siblings`, `script.listMethods` (`rootPath`), and as `anchorPath` in `tree.mount`. All other path-addressed operations (`node.get`, `node.loadChildren`, `node.invoke`, `data.*`, `channel.*`) MUST reject `"/"` with `INVALID_PATH`.

### `tree.get`
Retrieves `Body` (or a bounded subtree) and optionally `Head`.
- **Params**: `{ path?: Path, maxDepth?: number, includeHead?: boolean }` (`path` defaults to `"/"`; `includeHead` defaults to `true`)
- **Result**: `{ head?: HeadMetaMap, node: NodeOrBodyRoot }`

### `tree.query`
Searches nodes within a subtree using composable structural, MIME-type, `locality`, and state predicates:
- **Params**:
  - `rootPath?`: `Path` (defaults to `"/"`)
  - `uids?`: `string[]`
  - `kinds?`: `NodeKind[]`
  - `types?`: `TypePattern[]` (supports `"*"`, `"db/*"`, `"storage/*"`, or exact `MimeTypeTag` such as `"db/relational"`)
  - `locality?`: `"physical" | "logical"`
  - `hasProtocol?`: `ProtocolId`
  - `properties?`: `Array<{ key: Key, value?: Value }>`
  - `state?`: `Array<{ key: Key, value?: Value }>`
  - `meta?`: `Array<{ key: Key, value?: Value }>`
  - `hasMethod?`: `Name`
  - `direction?`: `"sense" | "act" | "duplex"`
  - `payloadMode?`: `"binary" | "event"`
  - `mediaTypePrefix?`: `string`
  - `textContains?`: `string`
  - `maxDepth?`: `number`, `cursor?`: `string`, `limit?`: `number`
- **Result**: `{ matches: Array<{ path: Path, node: Node, depth: number }>, totalCount: number, nextCursor?: string }`

### `node.get`
Fetches a single node at `path` or `uid` (bounded optionally by `maxDepth`).
- **Params**: `{ path?: Path, uid?: string, followMoves?: boolean, maxDepth?: number, grantId?: string }`
- **Result**: `{ path: Path, resolvedPath?: Path, node: Node }`

### `node.loadChildren`
Materializes children of a lazy container or `ObjectNode` (`hasChildren = true`).
- **Params**: `{ path?: Path, uid?: string, followMoves?: boolean, cursor?: string, limit?: number, grantId?: string }`
- **Result**: `{ path: Path, resolvedPath?: Path, children: Node[], hasMore?: boolean, nextCursor?: string }`
- **Constraints**: Targeting a `Channel` node MUST fail with `INVALID_PARAMS`.

### `node.invoke`
Executes a declared or standardized method (`read`, `write`, `edit`, `create`, `list`, `query`, `filter`, `sort`, `remove`, `removeMany`, `copy`, `move`, `invoke`, or domain/scripted methods) against any reachable node—upstream, downstream (`route.target = "downstream"`), or sibling (`route.target = "sibling"`):
- **Params**: `{ path?: Path, uid?: string, followMoves?: boolean, method: Name, params?: unknown, expectedRevision?: number, leaseId?: string, grantId?: string }`
- **Result**: `{ path: Path, resolvedPath?: Path, method: Name, revision?: number, result: unknown }`
- **Normative Enforcement**:
  1. Unannotated methods MUST default to `sideEffects: "write"`. `observer` sessions attempting `"write"` fail with `READ_ONLY_SESSION`.
  2. Policy Enforcement Point (PEP) checks the caller principal, `priorNodes`, `path`, `method`, and `sideEffects` against local/external authorization hooks (`ACCESS_DENIED`, `AUTHORIZATION_HOOK_UNAVAILABLE`, or `ELEVATION_REQUIRED`).
  3. Checks move history (`NODE_MOVED`), `expectedRevision` (`REVISION_CONFLICT`), and leases (`LEASE_CONFLICT`).
  4. Resulting mutations propagate causally via `node.updated`, `node.added`, `node.moved`, or `node.removed`.

### Neutral Approval Hook RPCs (`approval.request` & `approval.resolve`)
Provides a policy-neutral wire contract for Human-in-the-Loop (HITL) and external approval workflows ([04 — Transport & Security in Transit](./04-transport-and-security.md#42-pluggable-hitl--external-approval-hooks-approvalrequest--approvalresolve)):
- **`approval.request`** (Server -> Downstream Client or External Hook, `Request` or `Notification`):
  `{ approvalId: string, challengeId?: string, principal?: object, priorNodes?: PriorNode[], targetPath: Path, operation: string, reason: string, riskLevel?: "low" | "medium" | "high" | "critical", preview?: { summary: string, diff?: string, params?: Value }, expiresAt: string }`
- **`approval.resolve`** (Approver -> Server):
  `{ approvalId: string, decision: "approved" | "denied", approver?: { id: string, kind: string }, comment?: string, receipt?: string }`
  - Denial resolves the pending elevation/operation with `APPROVAL_DENIED`; expiry resolves with `APPROVAL_TIMEOUT`.

---

## 4. Sub-Protocol Operation Dispatch Table

Operations outside `aep-core` require the corresponding sub-protocol to be active in `Head["aep.protocols"]`; otherwise peers MUST reject with `UNSUPPORTED_PROTOCOL` (or `UNSUPPORTED_CAPABILITY` if a specific feature flag is disabled):

| Sub-Protocol | Control / Data RPCs & Notifications | Normative Reference |
| --- | --- | --- |
| **`aep-mesh`** | `tree.mount`, `tree.unmount`, `tree.listMounts`, `tree.siblings`, `peer.connect`, `mount.attached`, `mount.detached`, `mount.statusChanged` | [Mesh, DAG Routing & Dynamic Mounts](./subprotocols/aep-mesh.md) |
| **`aep-stream`** | `channel.open`, `channel.configure`, `channel.send`, `channel.seek`, `channel.sample`, `channel.close`, `channel.chunk`, `channel.closed`, plus `record`/`recordStart`/`recordStop`/`snapshot`/`clip` | [Streaming Channels & Media Controls](./subprotocols/aep-stream.md) |
| **`aep-ui`** | `data.render(target, settings)` (`fidelity`, `format`, `quality`, `crop`, `resize`, `maxDepth`, `annotatePaths`) | [UI Surfaces & Unified Rendering](./subprotocols/aep-ui.md) |
| **`aep-render`** | `render.hitTest`, `data.render` (zero-HTML/CSS box layout, universal auto-views, `aep://` navigation) | [Rapid Render Engine & AEP Browser](./subprotocols/aep-render.md) |
| **`aep-terminal`** | Standardized `exec`, `sendInput`, `signal`, `resize`, `clear` on `term/session` (`term/command`, `term/screen`, `term/pty`) | [Virtual Terminal & Command Sessions](./subprotocols/aep-terminal.md) |
| **`aep-storage`** | `data.getBinary`, `data.putBinary` (bidirectional discrete/chunked object I/O + substructure inspection) | [Objects, Directories, Prefix Trees & Substructures](./subprotocols/aep-storage.md) |
| **`aep-db`** | Standardized `query`, `filter`, `sort`, `create`, `read`, `edit`, `remove`, `removeMany` on `Database` & `DataContainer` (`state.view`) | [Databases, Schemas & Partial Views](./subprotocols/aep-db.md) |
| **`aep-script`** | `script.exec`, `script.defineMethod`, `script.removeMethod`, `script.listMethods` (client or server `wasm`/`js` sandbox) | [Sandboxed WASM & JS Scripting](./subprotocols/aep-script.md) |
| **`aep-identity`** | `identity.whoami`, `identity.delegate`, `identity.revoke`, `identity.revoked` (agent keys & attenuated delegation chains) | [Agent Keys & Attenuated Delegation](./subprotocols/aep-identity.md) |
| **`aep-access`** | `access.check`, `access.resolve`, `access.resolveBatch`, `access.getPolicy`/`setPolicy`/`patchRules`, `access.listApprovals`, `access.invalidated` | [Agent ACLs & Approval Workflows](./subprotocols/aep-access.md) |

*(Note: `data.getBinary`, `data.putBinary`, and `data.render` may also be enabled standalone in `Head["aep.capabilities"].dataPlane` / `rendering` when only discrete reads or minimal rendering are needed without the full sub-protocol.)*

---

## 5. `AEP-Core` Control-Plane Notifications

| Notification Method | Params Shape | Semantics |
| --- | --- | --- |
| `head.updated` | `{ head: HeadMetaMap }` | Authoritative `Head` metadata updated. |
| `node.added` | `{ parentPath: Path, node: Node, index?: number }` | New child node inserted under `parentPath`. |
| `node.updated` | `{ path: Path, node: Node }` | Existing node at `path` updated in place. |
| `node.moved` | `{ fromPath: Path, toPath: Path, uid?: string, node?: Node, index?: number }` | Node or subtree relocated while preserving `uid`, subscriptions, and leases. |
| `node.removed` | `{ path: Path }` | Node and descendants removed. |
| `node.event` | `{ path: Path, event: Name, timestamp: string, data?: unknown }` | Asynchronous semantic event emitted by a node. |
| `session.authExpiring` | `{ expiresAt: string, remainingMs: number }` | Credential nearing expiry; client should call `session.authenticate`. |
| `session.elevationUpdated` | `{ grantId: string, challengeId?: string, status: "granted" \| "denied" \| "expired" \| "revoked", expiresAt?: string, reason?: string }` | Elevation status update. |
| `session.leaseUpdated` | `{ leaseId: string, path: Path, uid?: string, status: "acquired" \| "released" \| "expired", holderSessionId: string, holderName?: string, expiresAt?: string }` | Subtree lease update. |

---

## 6. Standard Error Codes

| Error Code | Category | Meaning |
| --- | --- | --- |
| `PARSE_ERROR` | Framing | Malformed binary or JSON frame could not be decoded. |
| `INVALID_MESSAGE` | Grammar / Envelope | Envelope missing required fields or tree/DAG mutation violates formal grammar. |
| `METHOD_NOT_FOUND` | Dispatch | Unknown Control-Plane RPC or unknown method name on target node. |
| `INVALID_PARAMS` | Validation | Missing or malformed arguments, invalid `crop`/`resize`, or conflicting identifiers. |
| `INTERNAL_ERROR` | Server | Unexpected peer or transport runtime error. |
| `NOT_INITIALIZED` | Lifecycle | Request sent before `session.initialize` completed. |
| `SESSION_EXPIRED` | Lifecycle | `sessionId` or `resumeToken` in `session.resume` is invalid or expired. |
| `UNSUPPORTED_VERSION` | Lifecycle | No mutually supported `protocolVersion` (`error.data: { supportedVersions }`) or post-handshake version mismatch. |
| `UNSUPPORTED_PROTOCOL` | Suite | Requested sub-protocol (`aep-mesh`, `aep-stream`, `aep-ui`, `aep-render`, `aep-terminal`, `aep-storage`, `aep-db`, `aep-script`, `aep-identity`, `aep-access`) was not negotiated in `Head["aep.protocols"]`. |
| `UNSUPPORTED_CAPABILITY` | Capability | Specific feature, `NodeKind`, `Direction`, `DeliveryMode`, `RenderFidelity`, or `seek` outside negotiated capabilities. |
| `UNSUPPORTED_AUTH_MODE` | Security | Unrecognized or disallowed `security.mode`. |
| `AUTHENTICATION_REQUIRED` | Security | Unauthenticated session attempted a protected operation or pending `"challenge-response"` auth was not completed. |
| `AUTHENTICATION_FAILED` | Security | Invalid token, API key, certificate, or cryptographic challenge signature. |
| `TOKEN_EXPIRED` | Security | Active application credential expired; refresh via `session.authenticate`. |
| `INSECURE_TRANSPORT` | Security | Secret credentials or non-loopback session attempted over unencrypted transport. |
| `ACCESS_DENIED` | Security | Principal lacks authorization scope from PEP / ACL hook for target node, route, method, or channel. |
| `AUTHORIZATION_HOOK_UNAVAILABLE` | Security | External authorization/ACL PDP hook is unreachable or failed closed. |
| `ELEVATION_REQUIRED` | Security | Operation requires step-up elevation (`error.data` returns challenge and `instructions`). |
| `ELEVATION_DENIED` | Security | Elevation rejected by policy, invalid factor, or operator denial. |
| `ELEVATION_EXPIRED` | Security | Referenced `grantId` expired, was consumed (`singleUse`), or was revoked. |
| `APPROVAL_DENIED` | Approval | HITL or external approval hook explicitly denied `approval.request`. |
| `APPROVAL_TIMEOUT` | Approval | HITL or external approval hook timed out prior to `expiresAt`. |
| `NODE_NOT_FOUND` | Addressing | Valid `Path` or `uid` does not exist in `Body`. |
| `NODE_MOVED` | Addressing | Node or subtree relocated (`error.data: { fromPath, toPath, uid? }`). |
| `INVALID_PATH` | Addressing | Syntactically invalid `Path`, or root `"/"` supplied to an operation that does not accept it (see [Root Path Handling](#root-path-handling)). |
| `INVALID_REFERENCE` | Data Plane | Malformed `BinaryRef` / `StreamRef` or invalid `state.channelRef`. |
| `BINARY_NOT_FOUND` | Data Plane | Referenced `BinaryRef.refId` does not exist or expired. |
| `CHANNEL_NOT_FOUND` | Data Plane | Referenced `Channel` `path`, `StreamRef.refId`, or `subscriptionId` does not exist. |
| `DIRECTION_MISMATCH` | Data Plane | Operation incompatible with `ChannelSpec.direction`. |
| `PAYLOAD_MODE_MISMATCH` | Data Plane | Frame payload mismatched `ChannelSpec.payloadMode`. |
| `READ_ONLY_SESSION` | Session | `observer` attempted a `sideEffects = "write"` invocation, or opened or sent on an `"act"`/`"duplex"` channel. |
| `CONTROLLER_OCCUPIED` | Session | `single-controller` session already occupied and `allowDowngradeToObserver = false`. |
| `REVISION_CONFLICT` | Concurrency | `expectedRevision` did not match current `node.revision`. |
| `LEASE_CONFLICT` | Concurrency | Mutating operation blocked by another session's `"exclusive-write"` lease. |
| `MOUNT_UNAVAILABLE` | Mesh | Mounted upstream provider is disconnected or unreachable. |
| `MOUNT_TIMEOUT` | Mesh | Mounted upstream provider failed to respond before deadline. |
| `MOUNT_CYCLE` | Mesh | Cyclic DAG mount detected across `priorNodes`. |
| `MOUNT_ALREADY_EXISTS` | Mesh | Dynamic `tree.mount` anchor path already occupied (and `replace !== true`). |
| `MOUNT_NOT_FOUND` | Mesh | Dynamic `tree.unmount` target mount ID or anchor path does not exist. |
| `DOWNSTREAM_EXPORT_DISABLED` | Mesh | Peer targeted `route.target = "downstream"` when downstream exports are disabled. |
| `SIBLING_NOT_FOUND` | Mesh | Target `siblingId` not found or not visible to caller. |
| `SCRIPT_COMPILATION_ERROR` | Scripting | Submitted WASM module or JS source failed validation/compilation. |
| `SCRIPT_SANDBOX_VIOLATION` | Scripting | Script attempted disallowed host import, capability escape, or unapproved downstream execution. |
| `SCRIPT_LIMIT_EXCEEDED` | Scripting | Script exceeded configured `maxFuel`, `maxMemoryBytes`, or `timeoutMs`. |
| `DELEGATION_INVALID` | Identity | `aep-identity` delegation chain signature, expiry, or monotonic attenuation check failed. |
| `TERMINAL_EXITED` | Terminal | `exec` or `sendInput` targeted a terminated `term/session` whose `state.status = "exited"`. |

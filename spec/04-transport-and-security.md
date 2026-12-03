# 04 — Transport & Security in Transit

AEP delegates low-level transport framing, encryption in transit, congestion control, and media packetization to external transport protocols while specifying **mandatory security-in-transit bindings**, **mutual bidirectional verification**, **channel-bound authentication**, and **neutral Policy Enforcement Point (PEP), elevation, and approval hooks**.

Related documents: [00 — Overview](./00-overview.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md) | [06 — Configuration & Manifests](./06-configuration.md) | [Mesh, DAG Routing & Dynamic Mounts](./subprotocols/aep-mesh.md)

---

## 1. Delegated Transport Requirements & Bindings

Every production transport binding carrying an AEP session MUST guarantee:
1. **Confidentiality & Integrity in Transit**: Authenticated encryption (TLS 1.3 or DTLS-SRTP) across all non-loopback network links, or kernel-isolated local IPC.
2. **Peer Identity**: Verifiable transport and/or application peer identity before exposing sensitive subtrees, permitting mutations, or accepting reverse downstream calls.
3. **Ordered Reliable Control Plane**: Reliable, ordered delivery for Control-Plane requests, responses, tree mutations, and notifications.
4. **Control-Plane Isolation from Data Plane**: High-throughput binary transfers and `aep-stream` `Channel` frames MUST NOT cause head-of-line blocking on Control-Plane RPCs. Bindings with native independent streams (QUIC, WebRTC) MUST carry Data-Plane traffic on streams separate from the Control Plane. Bindings without native stream multiplexing (`wss://`, `unix`, `named-pipe`, `stdio`) MUST chunk Data-Plane payloads and schedule frames so that pending Control-Plane messages are interleaved between chunks.
5. **Session Durability**: Connection migration or clean `session.resume` across transport drops and gateway failovers.

### Supported Transport Bindings

- **QUIC with TLS 1.3 (`ALPN: "aep/1"`) — Preferred**:
  - Unifies **TLS 1.3** (RFC 8446 / RFC 9001), optional mutual TLS (`mTLS`), **RFC 9266 `tls-exporter`** channel binding, stream multiplexing without head-of-line blocking, and connection migration.
  - Control Plane runs on reliable bidirectional QUIC streams; Data Plane (`data.getBinary`, `data.putBinary`, `data.render`, `channel.*`) opens independent unidirectional/bidirectional QUIC streams (or QUIC unreliable datagrams when a channel's `meta` declares lossy real-time telemetry).
- **WebRTC (`DTLS-SRTP`)**:
  - Control-Plane signaling binds the peer's **DTLS-SRTP** certificate fingerprint to the authenticated `sessionId`. Mismatched or unbound DTLS fingerprints MUST be rejected.
  - Real-time `audio/*` and `video/*` `Channel`s flow over RTP media tracks; low-latency non-media telemetry flows over SCTP DataChannels.
- **WebSocket over TLS (`wss://`)**:
  - Production and non-loopback endpoints MUST use **`wss://`** (TLS 1.3) and negotiate `Sec-WebSocket-Protocol: aep.v1`.
  - Servers MUST echo `aep.v1` when offered, SHOULD verify `Origin` for browser-hosted clients, and MUST support `tls-exporter` channel binding when available.
  - Plaintext `ws://` is restricted strictly to loopback unless `allowInsecureTransport = true`; non-loopback plaintext or credentials over unencrypted transports MUST be rejected with `INSECURE_TRANSPORT`.
- **Local IPC Streams (`unix`, `named-pipe`, `stdio`)**:
  - POSIX Unix Domain Sockets (`SO_PEERCRED` / `LOCAL_PEERCRED` UID/GID/PID inspection, socket mode `0600`/`0660`).
  - Windows Named Pipes (explicit DACL Security Descriptors + client token/SID inspection).
  - `stdio` subprocesses (inherits OS process isolation from spawning parent).
- **In-Process Memory Channels**: Zero-copy queues inside a single trusted runtime or test harness.

### Binary-First & Lossless JSON Serialization

- **Protocol Buffers** (or an equivalent strongly typed binary schema) is preferred for Control-Plane and Data-Plane framing.
- **JSON** MAY be negotiated on text/debugging transports. Binary and JSON representations MUST map losslessly to the [01 — Formal Grammar](./01-formal-grammar.md) AST.
- On binary-capable transports, `data.getBinary`, `data.putBinary`, binary `data.render`, and `payloadMode = "binary"` `Channel` frames MUST travel as raw bytes without base64 overhead. `payloadMode = "event"` frames serialize `ChannelEvent` directly in the negotiated format.

---

## 2. Authentication & Encryption in Transit

### 2.1 Standardized `AuthMode` Carriers

| `AuthMode` | Layer | Mechanism | Production Suitability |
| --- | --- | --- | --- |
| `"unauthenticated"` | None | `{ mode: "unauthenticated", reserved: true }` | Local dev, loopback, and in-memory tests only. |
| `"mtls"` | Transport | Verified X.509 client cert SAN/CN/fingerprint bound to principal identity. | Service-to-service, robotics, mesh, and headless backends. |
| `"os-peer"` | Transport | Kernel-verified UID/GID/SID on UDS or Windows Named Pipe. | Local desktop orchestrators and CLI tools. |
| `"bearer"` | Application | OIDC/JWT, SPIFFE SVID, or companion Agent Identity token in `security.token`. | Federated user/agent sessions and token exchange. |
| `"api-key"` | Application | Pre-shared secret in `security.apiKey` (MUST use TLS 1.3 / IPC). | Simple headless `Api` services. |
| `"challenge-response"` | Application | Asymmetric signature over `(nonce \|\| tls-exporter \|\| sessionContext)`. | Hardware-backed agent keys; prevents cross-connection replay. |

Unrecognized modes fail with `UNSUPPORTED_AUTH_MODE`. Missing credentials fail with `AUTHENTICATION_REQUIRED`; invalid credentials fail with `AUTHENTICATION_FAILED` (or `TOKEN_EXPIRED`).

### 2.2 In-Session Rotation & Pre-Expiry Warnings

- Servers SHOULD emit `session.authExpiring` (`{ expiresAt, remainingMs }`) ahead of token expiry (RECOMMENDED: >= 60s or 10% of TTL).
- Clients rotate credentials seamlessly via `session.authenticate` without dropping active `Channel` subscriptions, dynamic mounts, or `controller` locks.

### 2.3 Bidirectional & Multi-Hop DAG Security Guarantees

1. **Mutual Verification Before Reverse Calls**:
   - Transport encryption protects the full duplex link, and every downstream peer exporting hooks/channels (`exports`) MUST authenticate the upstream server's identity (via verified server X.509 certificate / `mtls`, `os-peer`, or mutual `session.authenticate`) before accepting any `route.target = "downstream"` `node.invoke` or `channel.open`.
   - If downstream exports are disabled, or the upstream server is unauthorized, the downstream peer MUST fail immediately with `DOWNSTREAM_EXPORT_DISABLED` or `ACCESS_DENIED`.
2. **Signed `priorNodes` Lineage & Token Exchange (`aep-mesh`)**:
   - A mount host MUST NOT implicitly forward upstream client bearer tokens downstream (`authPropagation.strategy = "none"` by default; `"token-exchange"` swaps for an audience-restricted token; `"attenuate"` forwards an offline-attenuated [`aep-identity`](./subprotocols/aep-identity.md) delegation chain).
   - In multi-hop DAGs (`priorNodes`), intermediate relays forwarding caller lineage SHOULD attach cryptographic hop attestations or signed `token-exchange` claims so upstream providers and authorization hooks can verify which hops mediated a request without trusting unverified self-asserted strings.
3. **Brokered Peer Link Security (`peer.connect`)**:
   - Direct sibling links brokered under `aep-mesh` MUST use encrypted transport (QUIC+TLS 1.3 or WebRTC DTLS-SRTP) and short-lived, audience-scoped peer tokens or pinned leaf certificates issued by the coordinating parent.

---

## 3. Neutral Identity, Authorization (PEP) & Approval Hooks

### 3.1 Boundary of Concerns (Strict Neutrality)

Just as HTTP delegates user directories to OIDC/mTLS and authorization policy engines to external PDPs (such as OPA or companion ACL protocols), **AEP is strictly neutral on both Identity and ACL policy representations**:

- **Identity Neutrality**: AEP carries proof of identity (`AuthMode`) and verified principal metadata (`principal: { id, kind, displayName?, scopes?, claims? }`), while backing credential verification stays with the host's local or external IdP (or the optional agent-optimized [`aep-identity`](./subprotocols/aep-identity.md) sub-protocol).
- **ACL Neutrality**: AEP does **not** mandate a specific policy language or user/group permission database inside `AEP-Core`. Instead, `AEP-Core` standardizes the **Policy Enforcement Point (PEP)** evaluation boundary and **fail-closed** enforcement semantics, which can be backed by static rules, OPA, cloud IAM, or the optional agent-optimized [`aep-access`](./subprotocols/aep-access.md) sub-protocol.

### 3.2 Policy Enforcement Point (PEP) Contract

Before executing any Control-Plane or Data-Plane operation (`tree.get`, `tree.query`, `node.get`, `node.invoke`, `data.getBinary`, `data.putBinary`, `data.render`, `channel.open`, `tree.mount`, `script.exec`, or reverse downstream calls), a compliant peer evaluates authorization using the canonical context:

```text
PEP Input:  (principal, sessionRole, priorNodes, routeTarget, targetPath, nodeKind, nodeType, operation, sideEffects, grantId?)
PEP Output: allow | deny | elevate(ElevationSpec)
```

Backing evaluation sources (configured in [06 — Configuration & Manifests](./06-configuration.md#36-neutral-authorizationhook--approvalhook-sections)):
1. **External Authorization Hook (`authorizationHook.mode = "external"` or `"aep-access"`)**: Delegates the PEP query to an external Policy Decision Point (such as an [`aep-access`](./subprotocols/aep-access.md) resolver, OPA, or gRPC/HTTPS service) with optional short-TTL decision caching. If the external hook is unreachable, peers MUST **fail closed** with `AUTHORIZATION_HOOK_UNAVAILABLE`.
2. **Minimal Static Local Rules (`authorizationHook.mode = "local-static"`)**: Optional built-in fallback for standalone/development servers specifying simple `{ effect: "allow" | "deny" | "elevate", paths, methods, sideEffects }` rules in `aep.config.json`.
3. **Subtree Redaction & Explicit Denial**: Unauthorized subtrees MAY be omitted from `tree.get` / `tree.query`; direct calls targeting unauthorized nodes MUST fail with `ACCESS_DENIED`. `observer` sessions attempting `"write"` operations MUST always fail with `READ_ONLY_SESSION` regardless of principal ACLs.

---

## 4. Privilege Elevation & Pluggable Approval Hooks

### 4.1 Step-Up `ElevationSpec` & `ELEVATION_REQUIRED`

Nodes (`properties.elevation`) and methods (`MethodDecl.elevation`)—or an authorization hook returning `elevate(ElevationSpec)`—MAY require step-up privilege elevation:

- **`ElevationSpec`**: `{ level: "none" | "confirm" | "elevated" | "admin", scopes?: string[], allowedFactors?: AllowedFactor[], requireReason?: boolean }`.
  - `AllowedFactor`: `"human-approval" | "totp" | "passkey" | "token" | "policy-attestation" | "external-hook"`.
- When triggered without a matching `grantId`, the server rejects with **`ELEVATION_REQUIRED`** and `error.data`:
  `{ challengeId, targetPath, operation, level, requiredScopes, allowedFactors, instructions, expiresAt, approvalEndpointPath? }`.
- Callers satisfy the challenge via **`session.elevate`**, attach the resulting `grantId` on retry (especially for `"elevated"` and `"admin"` calls), and call **`session.dropElevation`** immediately afterward.

### 4.2 Pluggable HITL & External Approval Hooks (`approval.request` / `approval.resolve`)

When an operation or elevation requires `"human-approval"` or `"external-hook"`, AEP routes an **`approval.request`** payload neutrally to the configured approval target—without dictating how the UI or external workflow renders or decides it:

1. **Downstream Client HITL Hook**: Server sends `approval.request` downstream over the active session to the client/UI operator, which renders the prompt (`targetPath`, `operation`, `reason`, `riskLevel`, `preview: { summary, diff?, params? }`) and replies via `approval.resolve`.
2. **Local Host Surface**: Server presents a local `ui/dialog` or OS prompt.
3. **External Approval Hook**: Server dispatches `approval.request` to a webhook, Slack/PagerDuty bot, or external **Agent ACL / Approval Protocol** endpoint and awaits `approval.resolve` (with optional cryptographic `receipt`).

- Denial returns `APPROVAL_DENIED` (or `ELEVATION_DENIED`); expiration returns `APPROVAL_TIMEOUT`.

### 4.3 Normative Agent Security Rules & Audit Logging

Autonomous AI agents acting as AEP clients MUST:
1. **Never Spoof Human/External Factors**: Never fabricate or automate `"human-approval"`, `"passkey"`, `"totp"`, or `"external-hook"` proofs.
2. **Surface Server `instructions` Faithfully**: Present `targetPath`, `operation`, `requiredScopes`, and `instructions` verbatim (or faithfully summarized without altering intent/target) to the human/approver.
3. **Request Least-Privilege Scope**: Scope `session.elevate` to the narrowest `targetPath`, `singleUse: true` when one call suffices, and shortest practical `durationMs`.
4. **Provide Truthful Audit Reasons & Prevent Retry Loops**: Populate accurate `reason` text and do not silently retry after `ELEVATION_DENIED` or `APPROVAL_DENIED`.
5. **Drop Grants Promptly**: Call `session.dropElevation` immediately once the privileged action completes.

Servers enforcing elevation or approval hooks MUST emit tamper-evident audit logs containing: `timestamp`, `sessionId`, `principal.id`, `priorNodes`, `grantId`, `challengeId`, `approvalId`, `targetPath`, `operation`, `level`, `scopes`, `factor.type`, `reason`, and `outcome`.

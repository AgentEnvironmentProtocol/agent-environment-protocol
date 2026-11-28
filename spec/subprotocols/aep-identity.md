# Sub-Protocol `aep-identity` — Agent Keys & Attenuated Delegation

**Protocol ID:** `aep-identity` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-identity"]`  
**Negotiable Features:** `agentKeys`, `did`, `delegationChains`, `attenuation`, `sessionBinding`, `peerAttestation`

`aep-identity` is an **optional, agent-optimized identity sub-protocol** that plugs cleanly into `AEP-Core`'s neutral authentication carrier (`AuthMode`). It provides zero-redirect cryptographic agent identities (`aep-key:*` and `did:aep:*`), `tls-exporter` session-bound proofs, and **offline-attenuated delegation chains** aligned with `aep-mesh` `priorNodes` hop lineage.

Related documents: [00 — Overview](../00-overview.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [04 — Transport & Security in Transit](../04-transport-and-security.md) | [Mesh, DAG Routing & Dynamic Mounts](./aep-mesh.md) | [Agent ACLs & Approval Workflows](./aep-access.md)

---

## 1. Relationship to `AEP-Core` Neutrality

`AEP-Core` remains strictly neutral toward identity systems: deployments using OIDC, SPIFFE/mTLS, API keys, or OS peer credentials require **none** of `aep-identity`. When `aep-identity` is negotiated in `Head["aep.protocols"]`, it binds directly into `AEP-Core`'s existing `AuthMode` handshake (`"bearer"` carrying `aep-id+cwt` / `aep-id+jwt` delegation tokens and `"challenge-response"` using asymmetric agent signatures).

---

## 2. Agent Principal Identifiers & Key Material

1. **Self-Certifying Agent Keys (`aep-key:<multibase-pubkey>`)** (`"agentKeys"`):
   - Zero-infrastructure cryptographic identities (RECOMMENDED: Ed25519 or ECDSA P-256) requiring no central IdP round-trip for signature verification.
2. **AEP Decentralized Identifiers (`did:aep:<namespace>:<id>`)** (`"did"`):
   - Structured identity document: `{ id: string, kind: "agent" | "human" | "service" | "device", verificationMethods: Array<{ id: string, type: string, publicKeyMultibase: string }>, controller?: string, metadata?: Record<string, Value> }`.
3. **Resolved Principal Shape (`Head["aep.security"].principal`)**:
   - `{ id: string, kind: "agent" | "human" | "service" | "device", keyId?: string, delegatorId?: string, scopes?: string[], effectiveCaveats?: object }`.

---

## 3. Attenuated Delegation Chains & `priorNodes` Provenance

When an orchestrator agent spawns a sub-agent or forwards a request through an `aep-mesh` intermediate coordinator, it MUST be able to narrow authority offline without issuing an unrestricted root credential.

### 3.1 Chain Structure & Offline Attenuation (`"delegationChains"`, `"attenuation"`)

A delegation token is an ordered cryptographic chain `[RootBlock, CaveatBlock_1, ..., CaveatBlock_n]`:
- **`RootBlock`**: Signed by the root human, organization, or root agent authority granting baseline identity and optional TTL/scope ceiling.
- **`CaveatBlock`**: Any holder of block $k$ MAY sign block $k+1$ offline naming the next delegate (`subjectKey`) and appending **strictly narrowing caveats**:
  `{ issuerId: string, subjectKey: string, hopId?: string, allowedPaths?: Path[], allowedTypes?: TypePattern[], allowedSideEffects?: SideEffect[], maxElevation?: ElevationLevel, expiresAt: string, nonce: string }`.

### 3.2 Monotonic Attenuation & Channel Binding Invariants

1. **Monotonic Narrowing**: For every block $k+1$, the resulting `allowedPaths`, `allowedTypes`, `allowedSideEffects`, `maxElevation`, and `expiresAt` MUST be a **subset / earlier timestamp** of block $k$. Any block attempting to widen permissions, extend `expiresAt`, or failing signature verification MUST be rejected with **`DELEGATION_INVALID`**.
2. **`priorNodes` Alignment**: Intermediate `aep-mesh` hops using `authPropagation.strategy = "token-exchange"` (or `"attenuate"`) MAY embed `hopId` in each `CaveatBlock`, allowing upstream servers and `aep-access` to cryptographically verify every hop in `priorNodes`.
3. **Transport Channel Binding (`"sessionBinding"`)**: When presented via `"challenge-response"` or bound `"bearer"`, the presenter signs `(delegationChainHash || tls-exporter || sessionId)` so stolen tokens cannot be replayed over another TLS/QUIC connection (`AUTHENTICATION_FAILED`).

---

## 4. Control-Plane RPCs & Notifications (`identity.*`)

| Method / Notification | Params / Payload | Result / Semantics |
| --- | --- | --- |
| `identity.whoami` | `{}` | `{ principal, delegationChain: CaveatSummary[], effectiveCaveats, channelBound: boolean }` |
| `identity.delegate` | `{ subjectKey: string, subjectId?: string, caveats: CaveatSpec, ttlMs: PositiveInteger }` | `{ token: string, delegationId: string, expiresAt: string }` (issues a strictly attenuated child chain). |
| `identity.revoke` | `{ delegationId: string, reason?: string }` | `{ revoked: true, delegationId: string }` (broadcasts `identity.revoked` to affected relays/peers). |
| `identity.revoked` *(Notification)* | `{ delegationId: string, revokedAt: string, reason?: string }` | Signals immediate cache/session revocation of a compromised or expired delegation chain. |

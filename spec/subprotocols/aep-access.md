# Sub-Protocol `aep-access` — Agent ACLs & Approval Workflows

**Protocol ID:** `aep-access` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-access"]`  
**Negotiable Features:** `localPolicy`, `remoteResolver`, `batchCheck`, `lineageRules`, `approvalWorkflows`, `policyAdmin`

`aep-access` is an **optional, agent-optimized access control and approval sub-protocol** implementing `AEP-Core`'s neutral Policy Enforcement Point (`authorizationHook`) and Approval (`approvalHook`) boundaries. It supports both **locally managed** prefix-trie policies and **remotely managed** QUIC/AEP Policy Decision Points (PDPs) with batch subtree evaluation and push cache invalidation.

Related documents: [03 — Control & Data Planes](../03-control-and-data-planes.md) | [04 — Transport & Security in Transit](../04-transport-and-security.md) | [06 — Configuration & Manifests](../06-configuration.md) | [Agent Keys & Attenuated Delegation](./aep-identity.md)

---

## 1. Relationship to `AEP-Core` Neutrality

`AEP-Core` defines only the neutral PEP enforcement boundary and `approval.request`/`approval.resolve` wire envelope—allowing OPA, Cedar, cloud IAM, or custom PDPs to operate unchanged. Deployments enabling `aep-access` gain a standardized, fast ACL rule model, proactive permission inspection (`access.check`), and multi-party HITL/supervisor-agent approval rules.

---

## 2. Normative `AccessRule` Schema & Deterministic Resolution

An `AccessRule` evaluates requests over canonical AEP fields:

```json
{
  "id": "rule-db-read",
  "priority": 100,
  "subjects": [{ "kind": "agent", "idPattern": "did:aep:org:*" }],
  "lineage": { "requireHops": ["workstation-host"], "forbidHops": ["untrusted-proxy"] },
  "paths": ["/databases/pg-prod/**"],
  "kinds": ["database", "data"],
  "types": ["db/*", "data/*"],
  "locality": "logical",
  "operations": ["read", "list", "query", "filter", "sort"],
  "sideEffects": ["none", "read"],
  "effect": "allow",
  "elevation": { "level": "confirm", "allowedFactors": ["human-approval", "external-hook"], "requireReason": true },
  "approvalPolicy": { "quorum": 1, "approverKinds": ["human", "supervisor-agent"], "requireDiffPreview": true }
}
```

### Deterministic Evaluation Order (Fail-Closed)

1. **Session Role Clamp**: `observer` sessions attempting `"write"` operations always fail with `READ_ONLY_SESSION`.
2. **Delegation Caveat Clamp**: If authenticated via `aep-identity`, effective `CaveatBlock` limits MUST be satisfied first; out-of-caveat requests fail with `ACCESS_DENIED`.
3. **Explicit `deny` Wins**: If any matching rule on the target path or any ancestor has `effect = "deny"`, evaluation returns `deny` (`ACCESS_DENIED`).
4. **Specificity & Priority Selection**: Among remaining matching `allow` and `elevate` rules, the most specific path pattern (longest prefix match, tie-broken by highest `priority`) wins:
   - `effect = "elevate"` requires a matching active `grantId`; otherwise fails with `ELEVATION_REQUIRED`.
   - `effect = "allow"` permits execution.
5. **Default Deny**: If zero rules match, evaluation returns `deny` (`ACCESS_DENIED`).

---

## 3. Locally Managed vs. Remotely Managed Permissions

1. **Locally Managed Permissions (`"localPolicy"`)**:
   - Evaluates `AccessRule[]` in-process using a path-prefix trie (typically sub-microsecond latency).
   - When feature `"policyAdmin"` is enabled and the caller holds `"admin"` elevation, policies can be inspected and updated dynamically via `access.getPolicy`, `access.setPolicy` (with `expectedRevision`), and `access.patchRules`.
2. **Remotely Managed Permissions (`"remoteResolver"`)**:
   - Delegates PEP decisions over a persistent AEP connection to a remote `aep-access` PDP using **`access.resolve`** (single check) and **`access.resolveBatch`** (`"batchCheck"`, evaluating multiple paths/operations in 1 RTT for `tree.get` / `tree.query` redaction).
   - Hosts MAY cache remote decisions for `cacheTtlMs` and MUST immediately evict cached entries upon receiving server-pushed **`access.invalidated`** (`{ paths?: Path[], principals?: string[], all?: boolean }`).
   - If the remote PDP is unreachable or times out, the host MUST fail closed with **`AUTHORIZATION_HOOK_UNAVAILABLE`**.

---

## 4. Control-Plane RPCs & Multi-Party Approval Workflows

| Method / Notification | Params / Payload | Result / Semantics |
| --- | --- | --- |
| `access.check` | `{ items: Array<{ path: Path, operation: Name, sideEffects?: SideEffect }> }` | `{ results: Array<{ path, operation, effect: "allow" \| "deny" \| "elevate", ruleId?, elevation?: ElevationSpec }> }` (read-only permission discovery for agents and `aep-render` browsers). |
| `access.resolve` | `{ principal, sessionRole, priorNodes?, routeTarget?, targetPath, nodeKind?, nodeType?, locality?, operation, sideEffects, grantId? }` | `{ effect: "allow" \| "deny" \| "elevate", ruleId?, elevation?, ttlMs? }` (PDP server RPC). |
| `access.resolveBatch` | `{ context: { principal, sessionRole, priorNodes? }, items: Array<{ targetPath, nodeKind?, nodeType?, operation, sideEffects }> }` | `{ results: Array<{ effect, ruleId?, elevation? }>, ttlMs? }`. |
| `access.getPolicy` | `{ rootPath?: Path }` | `{ revision: number, rules: AccessRule[] }` (admin-gated). |
| `access.setPolicy` | `{ rules: AccessRule[], expectedRevision?: number }` | `{ revision: number, ruleCount: number }` (admin-gated). |
| `access.patchRules` | `{ upsert?: AccessRule[], removeIds?: string[], expectedRevision?: number }` | `{ revision: number }` (admin-gated). |
| `access.listApprovals` | `{ status?: "pending" \| "approved" \| "denied" \| "expired" }` | `{ approvals: ApprovalSummary[] }` (feeds `approval.request`/`approval.resolve` workflows). |
| `access.invalidated` *(Notification)* | `{ paths?: Path[], principals?: string[], all?: boolean }` | Evicts stale PDP cache entries immediately. |

### Structured `ApprovalPolicySpec` (`"approvalWorkflows"`)
Rules triggering `approval.request` may specify:
- `quorum`: `PositiveInteger` (e.g., `1` for human HITL, `2` for dual-control agent + human).
- `approverKinds`: `Array<"human" | "supervisor-agent" | "external-webhook">`.
- `requireDiffPreview`: `boolean` (requires `preview.diff` or `preview.summary` in `approval.request`).
- `requireSignedReceipt`: `boolean` (binds `approval.resolve.receipt` cryptographically to `(approvalId || targetPath || operation || paramsHash)`).

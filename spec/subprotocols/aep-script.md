# Sub-Protocol `aep-script` — Sandboxed WASM & JS Scripting

**Protocol ID:** `aep-script` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-script"]`  
**Negotiable Features:** `wasm`, `js`, `serverExec`, `clientExec`, `defineMethod`, `streamBinding`

`aep-script` is an **optional** sub-protocol enabling **capability-sandboxed WebAssembly (`wasm`) and JavaScript (`js`)** execution on either the **server side** or **client side** so agents and hosts can perform multi-step automations in 1 RTT or attach reusable composite methods to nodes.

Related documents: [00 — Overview](../00-overview.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [04 — Transport & Security in Transit](../04-transport-and-security.md) | [06 — Configuration & Manifests](../06-configuration.md)

---

## 1. Execution Engines (`wasm` & `js`)

| Engine | Media Type | Role in AEP |
| --- | --- | --- |
| **`"wasm"`** | `application/wasm` | **Normative Portable Bytecode**: Language-agnostic WebAssembly (Core / Component Model WIT) modules compiled from Rust, C, Go, AssemblyScript, etc. Deterministic linear-memory isolation, instruction fuel metering, and zero ambient OS/network access. |
| **`"js"`** | `text/javascript` | **Ergonomic Source Profile**: Sandboxed async JavaScript (ES2023+ module syntax, no Node/browser globals like `fs`, `fetch`, `process`, or `eval` outside sandbox) executed inside an isolated JS VM (RECOMMENDED: compiled/hosted within a WASM sandbox) bound to the exact same `aep` host ABI. |

Hosts MAY advertise `"wasm"` alone, `"js"` alone, or both in `Head["aep.protocols"]["aep-script"].features`. Submitting a disabled engine fails with `UNSUPPORTED_CAPABILITY`.

---

## 2. Client-Side & Server-Side Execution Rules

1. **Server-Side Scripting (`"serverExec"`)**:
   - Agent clients send `script.exec` or `script.defineMethod` to run multi-step queries, batch edits, data transformations, or fast `Channel` processing directly next to the server's local tree and streams.
2. **Client-Side Scripting (`"clientExec"`)**:
   - Agent runtimes MAY run `script.exec` or `script.defineMethod` locally on the client's composite `Body` tree to build reusable cross-mount automations (for example, syncing an `aep-storage` object to an `aep-db` table across two mounted servers).
   - **Strict Security Guardrail**: Upstream servers MUST NOT push or trigger script execution on a downstream client unless the client explicitly sets `scripting.allowClientExecution = true`, authenticates the upstream principal, and passes its PEP authorization hook (and HITL approval when configured). Unauthorized attempts MUST fail with `SCRIPT_SANDBOX_VIOLATION` or `ACCESS_DENIED`.

---

## 3. Control-Plane RPCs (`script.*`)

1. **`script.exec`** (One-Shot Ephemeral Automation)
   - **Params**:
     - `engine`: `"wasm" | "js"`
     - `code`: `bytes | base64 | string` (WASM binary or JS ES module exporting default entrypoint)
     - `entry?`: `string` (defaults to `"default"` / `"run"`)
     - `input?`: `Value`
     - `capabilities`: `ScriptCapabilities` (`{ allowedPaths: Path[], allowedRoutes?: RouteKind[], allowedSideEffects: SideEffect[], allowChannels?: boolean, maxCalls?: number }`)
     - `limits?`: `{ maxMemoryBytes?: PositiveInteger, maxFuel?: PositiveInteger, timeoutMs?: PositiveInteger }`
     - `grantId?`: `string`
   - **Result**: `{ output: Value, stats: { fuelUsed?: number, durationMs: number, hostCallCount: number } }`
2. **`script.defineMethod`** (`features` includes `"defineMethod"`)
   - Attaches a persistent or session-scoped composite `MethodDecl` onto an existing container/node (`targetPath`) so any authorized session can invoke it via standard `node.invoke`:
   - **Params**: `{ targetPath: Path, methodName: Name, description?: string, inputSchema?: SchemaObject, outputSchema?: SchemaObject, sideEffects: SideEffect, engine: "wasm" | "js", code: bytes | base64 | string, capabilities: ScriptCapabilities, limits?: object, ttlMs?: number, scope?: "session" | "persistent" }`
   - **Result**: `{ targetPath: Path, methodName: Name, revision?: number }`
   - Emits `node.updated` adding the new `MethodDecl` with `meta["aep.scripted"] = true` and `meta["aep.scriptEngine"] = engine`.
3. **`script.removeMethod`**
   - **Params**: `{ targetPath: Path, methodName: Name }` -> **Result**: `{ removed: boolean }`.
4. **`script.listMethods`**
   - **Params**: `{ rootPath?: Path }` -> **Result**: `{ methods: Array<{ targetPath: Path, methodName: Name, engine: "wasm" | "js", scope: "session" | "persistent", expiresAt?: string }> }`.

---

## 4. Capability-Scoped Host ABI (`aep.*`) & Sandbox Limits

A running script has **zero ambient authority** (no filesystem, network sockets, environment variables, arbitrary clocks, or process spawning). Its sole interface to the environment is the injected `aep` host ABI:

- `aep.get(path)` / `aep.query(queryParams)`
- `aep.invoke(path, method, params)` (also used for `read`, `write`, `edit`, `create`, `list`, `filter`, `sort`, `remove`, `removeMany`, `copy`, `move`)
- `aep.getBinary(refOrPath, params)` / `aep.putBinary(path, bytes, opts)`
- `aep.render(path, settings)`
- `aep.channel.open(path)` / `aep.channel.sample(path, offset, unit)` / `aep.channel.send(subId, payload)` *(only when `capabilities.allowChannels = true` and `"streamBinding"` feature is enabled)*

### Mandatory Security Intersection & Metering

1. **Strict Privilege Intersection**: Every host ABI call issued by a script is checked against **the intersection** of:
   - `ScriptCapabilities` (`allowedPaths`, `allowedRoutes`, `allowedSideEffects`), **AND**
   - The caller's `session.role` (`observer` blocks `"write"`), PEP / external ACL hook, active subtree leases, and `grantId` elevation.
   - Any out-of-scope host call MUST abort immediately with **`SCRIPT_SANDBOX_VIOLATION`**.
2. **Deterministic Resource Caps**: Hosts enforce `maxMemoryBytes`, `maxFuel` (instruction budget), `timeoutMs`, and `maxCalls`. Exceeding any limit terminates the sandbox cleanly with **`SCRIPT_LIMIT_EXCEEDED`**; syntax/validation errors fail with **`SCRIPT_COMPILATION_ERROR`**.

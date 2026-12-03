# 06 — Configuration & Manifests

This document specifies the declarative **AEP Configuration File (`aep.config.json`)** for configuring AEP servers, client runtimes, enabled suite sub-protocols, transport listeners, connections, static/dynamic mounts, downstream `exports`, neutral `authorizationHook` and `approvalHook` endpoints, and `scripting` sandboxes.

Related documents: [00 — Overview](./00-overview.md) | [03 — Control & Data Planes](./03-control-and-data-planes.md) | [04 — Transport & Security in Transit](./04-transport-and-security.md) | [05 — Profiles, Sub-Protocols & Vocabularies](./05-profiles-and-subspecs.md)

---

## 1. Scope, Formats & Discovery Precedence

- **Canonical Format**: **JSON** (`aep.config.json`, UTF-8, `schemaVersion: "0.2"`, validated against Section 4).
- **Lossless Alternatives**: Tools MAY load **JSONC**, **YAML** (`aep.config.yaml` / `.yml`), or **TOML** (`aep.config.toml`) provided they deserialize losslessly into the exact same schema.
- **Discovery Precedence**:
  1. `--config <path>` CLI flag or `AEP_CONFIG` environment variable.
  2. Current working directory (`./aep.config.json`, `.yaml`, `.toml`).
  3. User config directory (`~/.config/aep/aep.config.json` on POSIX; `%APPDATA%\aep\aep.config.json` on Windows).
  4. System config directory (`/etc/aep/aep.config.json` on POSIX; `%ProgramData%\aep\aep.config.json` on Windows).

---

## 2. Secret Interpolation & Redaction

- Configuration strings inside `auth`, `tls`, `headers`, `env`, `authorizationHook`, `approvalHook`, or `authPropagation` MAY use `${ENV:VAR_NAME}` or `${FILE:/path/to/secret}` (trailing `\r`/`\n` trimmed).
- Missing environment variables or unreadable secret files MUST fail startup immediately before binding listeners.
- Resolved secrets MUST NEVER appear in `Head`, `node.properties`, `node.state`, `node.meta`, logs, or `ErrorResponse.data`.

---

## 3. Normative Configuration Sections

### 3.1 Top-Level Root (`aep.config.json`)

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `schemaVersion` | `"0.2"` | Yes | Configuration schema version. |
| `metadata` | `{ name?, environment?, description? }` | No | Deployment descriptor. |
| `server` | `ServerConfig` | No | Server / coordinator listener, sub-protocols, security, and dynamic mount policy. |
| `connections` | `Record<string, ConnectionConfig>` | No | Reusable outbound transport targets. |
| `mounts` | `MountConfig[]` | No | Static passthrough or client-composite mounts. |
| `exports` | `ExportsConfig` | No | Optional downstream exported tree/hooks/channels exposed to upstream connections (`aep-mesh`). |
| `authorizationHook` | `AuthorizationHookConfig` | No | Neutral PEP backing configuration (`"none"`, `"local-static"`, or `"external"` PDP endpoint). |
| `approvalHook` | `ApprovalHookConfig` | No | Neutral HITL / external approval routing configuration. |
| `scripting` | `ScriptingConfig` | No | Optional `aep-script` (`wasm`/`js`) engine enablement and resource caps. |
| `client` | `ClientConfig` | No | Client runtime identity, role, and rendering preferences. |

### 3.2 `server` Section
- `info`: `{ name, version, description? }`
- `profile`: `"aep-minimal" | "aep-headless" | "aep-interactive" | "aep-browser" | "aep-full" | string`
- `protocols`: `Record<ProtocolId, ProtocolDescriptor>` (enabled suite sub-protocols and feature flags)
- `capabilities`: `CapabilitiesObject`
- `listeners`: `ListenerConfig[]` (`quic`, `webrtc`, `wss`, `ws`, `unix`, `named-pipe`, `stdio`)
- `dynamicMounts`: `{ enabled?: boolean, allowPushMounts?: boolean, allowedAnchors?: Path[], maxMounts?: number }` (`aep-mesh`)
- `security`: `{ authModes, allowUnauthenticatedLoopback?, jwt?: { issuer?, audience?, jwksUri?, publicKeyFile? }, elevation?: { enabled?, maxDurationMs?, defaultAllowedFactors?, auditLogPath? } }`

### 3.3 `connections` Section
Reusable outbound connection descriptors (`transport`: `"quic" | "wss" | "ws" | "unix" | "named-pipe" | "stdio" | "memory"`, `uri` / `uris` + `loadBalancing`, `path`, `spawn`, `tls`, `auth`, `reconnect`, `allowInsecureTransport`).

### 3.4 `mounts` Section
Static mount bindings: `id`, `anchorPath`, `connection`, `remotePath` (default `"/"`), `role`, `lazy`, `required`, `timeoutMs`, `authPropagation` (`"none" | "static" | "token-exchange" | "attenuate" | "passthrough"`), `allowElevation` (default `false`), `stripMetaPrefixes`.

### 3.5 `exports` Section (Downstream Exported Tree — `aep-mesh`)
Configures what a client or intermediate node projects **downstream-to-upstream** when `route.target = "downstream"`:
- `enabled`: `boolean` (default `false`)
- `treeType`: `TreeType` (e.g., `"hooks/downstream"`)
- `allowedUpstreamPrincipals`: `string[]` (optional allowlist of verified server identities permitted to inspect/call exports)
- `nodes`: Declarative static hooks/channels (or runtime provider binding) such as `api/launcher` or `sensor/mic`.

### 3.6 Neutral `authorizationHook` & `approvalHook` Sections
- **`authorizationHook`**:
  - `mode`: `"none" | "local-static" | "external" | "aep-access"` (default `"none"` for dev, `"external"`, `"local-static"`, or `"aep-access"` in production)
  - `endpoint`: `{ transport: "aep" | "https" | "grpc", uri: string, tls?, auth?, timeoutMs? }` (required when `mode = "external"` or remote `"aep-access"`)
  - `failClosed`: `true` (MUST be `true` in every environment, defaults to `true`; always returns `AUTHORIZATION_HOOK_UNAVAILABLE` if the PDP is unreachable, per [04 — Transport & Security in Transit](./04-transport-and-security.md))
  - `cacheTtlMs`: `NonNegInteger` (optional decision cache TTL)
  - `staticRules`: `Array<{ id?, effect: "allow" | "deny" | "elevate", principals?: string[], paths?: Path[], types?: TypePattern[], methods?: Name[], sideEffects?: SideEffect[], elevation?: ElevationSpec }>` (used when `mode = "local-static"`)
- **`approvalHook`**:
  - `enabled`: `boolean`
  - `target`: `"downstream-client" | "local-ui" | "external-webhook" | "external-aep"`
  - `uri`: `string` (for `"external-webhook"` or `"external-aep"`)
  - `timeoutMs`: `PositiveInteger` (default `120000`)
  - `requireSignedReceipt`: `boolean`

### 3.7 `scripting` Section (`aep-script`)
- `enabled`: `boolean` (default `false`)
- `allowServerExecution`: `boolean` (default `false`)
- `allowClientExecution`: `boolean` (default `false`; upstream-initiated client execution MUST stay `false` unless explicitly enabled + ACL/HITL approved)
- `engines`: `Array<"wasm" | "js">`
- `limits`: `{ maxMemoryBytes?: number, maxFuel?: number, timeoutMs?: number, maxConcurrent?: number }`

### 3.8 `client` Section
- `info`, `defaultRole` (`"controller" | "observer"`), `allowDowngradeToObserver`, `rendering` (`{ preferredFidelity?: "minimal" | "express" | "full", minimalSynthesizer?: "client" | "server" | "auto", format?, quality?, annotatePaths? }`).

---

## 4. Normative JSON Schema (Draft 2020-12)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://aep.dev/schemas/aep.config.v0.2.json",
  "title": "Agent Environment Protocol (AEP) Configuration",
  "type": "object",
  "required": ["schemaVersion"],
  "additionalProperties": false,
  "properties": {
    "schemaVersion": { "type": "string", "const": "0.2" },
    "metadata": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "name": { "type": "string" },
        "environment": { "type": "string" },
        "description": { "type": "string" }
      }
    },
    "server": {
      "type": "object",
      "required": ["info", "listeners"],
      "additionalProperties": false,
      "properties": {
        "info": {
          "type": "object",
          "required": ["name", "version"],
          "additionalProperties": false,
          "properties": {
            "name": { "type": "string" },
            "version": { "type": "string" },
            "description": { "type": "string" }
          }
        },
        "profile": { "type": "string" },
        "protocols": { "type": "object" },
        "capabilities": { "type": "object" },
        "dynamicMounts": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "enabled": { "type": "boolean", "default": false },
            "allowPushMounts": { "type": "boolean", "default": false },
            "allowedAnchors": { "type": "array", "items": { "$ref": "#/$defs/path" } },
            "maxMounts": { "type": "integer", "minimum": 1 }
          }
        },
        "listeners": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "required": ["transport"],
            "additionalProperties": false,
            "properties": {
              "id": { "type": "string" },
              "transport": { "type": "string", "enum": ["quic", "webrtc", "wss", "ws", "unix", "named-pipe", "stdio"] },
              "address": { "type": "string" },
              "path": { "type": "string" },
              "alpn": { "type": "array", "items": { "type": "string" } },
              "allowInsecureTransport": { "type": "boolean", "default": false },
              "tls": { "$ref": "#/$defs/tlsServerConfig" }
            }
          }
        },
        "security": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "authModes": { "type": "array", "items": { "$ref": "#/$defs/authMode" } },
            "allowUnauthenticatedLoopback": { "type": "boolean", "default": false },
            "jwt": {
              "type": "object",
              "additionalProperties": false,
              "properties": {
                "issuer": { "type": "string" },
                "audience": { "type": "string" },
                "jwksUri": { "type": "string" },
                "publicKeyFile": { "type": "string" }
              }
            },
            "elevation": {
              "type": "object",
              "additionalProperties": false,
              "properties": {
                "enabled": { "type": "boolean", "default": true },
                "maxDurationMs": { "type": "integer", "minimum": 1000 },
                "defaultAllowedFactors": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "enum": ["human-approval", "totp", "passkey", "token", "policy-attestation", "external-hook"]
                  }
                },
                "auditLogPath": { "type": "string" }
              }
            }
          }
        }
      }
    },
    "connections": {
      "type": "object",
      "additionalProperties": { "$ref": "#/$defs/connectionConfig" }
    },
    "mounts": {
      "type": "array",
      "items": { "$ref": "#/$defs/mountConfig" }
    },
    "exports": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "enabled": { "type": "boolean", "default": false },
        "treeType": { "type": "string" },
        "allowedUpstreamPrincipals": { "type": "array", "items": { "type": "string" } },
        "nodes": { "type": "array", "items": { "type": "object" } }
      }
    },
    "authorizationHook": {
      "type": "object",
      "required": ["mode"],
      "additionalProperties": false,
      "properties": {
        "mode": { "type": "string", "enum": ["none", "local-static", "external", "aep-access"] },
        "failClosed": { "type": "boolean", "const": true, "default": true },
        "cacheTtlMs": { "type": "integer", "minimum": 0 },
        "endpoint": {
          "type": "object",
          "required": ["transport", "uri"],
          "additionalProperties": false,
          "properties": {
            "transport": { "type": "string", "enum": ["aep", "https", "grpc"] },
            "uri": { "type": "string" },
            "timeoutMs": { "type": "integer", "minimum": 10 },
            "tls": { "$ref": "#/$defs/tlsClientConfig" },
            "auth": { "$ref": "#/$defs/authConfig" }
          }
        },
        "staticRules": { "type": "array", "items": { "type": "object" } }
      }
    },
    "approvalHook": {
      "type": "object",
      "required": ["enabled", "target"],
      "additionalProperties": false,
      "properties": {
        "enabled": { "type": "boolean" },
        "target": { "type": "string", "enum": ["downstream-client", "local-ui", "external-webhook", "external-aep"] },
        "uri": { "type": "string" },
        "timeoutMs": { "type": "integer", "minimum": 1000, "default": 120000 },
        "requireSignedReceipt": { "type": "boolean", "default": false }
      }
    },
    "scripting": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "enabled": { "type": "boolean", "default": false },
        "allowServerExecution": { "type": "boolean", "default": false },
        "allowClientExecution": { "type": "boolean", "default": false },
        "engines": {
          "type": "array",
          "items": { "type": "string", "enum": ["wasm", "js"] }
        },
        "limits": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "maxMemoryBytes": { "type": "integer", "minimum": 65536 },
            "maxFuel": { "type": "integer", "minimum": 1000 },
            "timeoutMs": { "type": "integer", "minimum": 10 },
            "maxConcurrent": { "type": "integer", "minimum": 1 }
          }
        }
      }
    },
    "client": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "info": {
          "type": "object",
          "required": ["name", "version"],
          "additionalProperties": false,
          "properties": { "name": { "type": "string" }, "version": { "type": "string" } }
        },
        "defaultRole": { "type": "string", "enum": ["controller", "observer"], "default": "controller" },
        "allowDowngradeToObserver": { "type": "boolean", "default": true },
        "rendering": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "preferredFidelity": { "type": "string", "enum": ["minimal", "express", "full"], "default": "minimal" },
            "minimalSynthesizer": { "type": "string", "enum": ["client", "server", "auto"], "default": "auto" },
            "format": { "type": "string", "enum": ["image/svg+xml", "image/png", "image/jpeg", "image/webp", "text/x-aep-layout"] },
            "quality": { "type": "integer", "minimum": 1, "maximum": 100 },
            "annotatePaths": { "type": "boolean", "default": true }
          }
        }
      }
    }
  },
  "$defs": {
    "authMode": {
      "type": "string",
      "enum": ["unauthenticated", "mtls", "os-peer", "bearer", "api-key", "challenge-response"]
    },
    "path": {
      "type": "string",
      "pattern": "^(/|(/[A-Za-z0-9._-]+)+)$"
    },
    "authConfig": {
      "type": "object",
      "required": ["mode"],
      "additionalProperties": false,
      "properties": {
        "mode": { "$ref": "#/$defs/authMode" },
        "token": { "type": "string" },
        "apiKey": { "type": "string" },
        "keyId": { "type": "string" },
        "privateKeyFile": { "type": "string" }
      }
    },
    "tlsServerConfig": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "certFile": { "type": "string" },
        "keyFile": { "type": "string" },
        "clientCaFile": { "type": "string" },
        "requireClientCert": { "type": "boolean", "default": false }
      }
    },
    "tlsClientConfig": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "caFile": { "type": "string" },
        "certFile": { "type": "string" },
        "keyFile": { "type": "string" },
        "serverName": { "type": "string" },
        "pinSha256": { "type": "array", "items": { "type": "string" } },
        "insecureSkipVerify": { "type": "boolean", "default": false }
      }
    },
    "connectionConfig": {
      "type": "object",
      "required": ["transport"],
      "additionalProperties": false,
      "properties": {
        "transport": { "type": "string", "enum": ["quic", "wss", "ws", "unix", "named-pipe", "stdio", "memory"] },
        "uri": { "type": "string" },
        "uris": { "type": "array", "minItems": 1, "items": { "type": "string" } },
        "loadBalancing": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "strategy": { "type": "string", "enum": ["failover", "round-robin", "least-loaded", "consistent-hash"], "default": "failover" },
            "healthCheckIntervalMs": { "type": "integer", "minimum": 100 }
          }
        },
        "path": { "type": "string" },
        "spawn": {
          "type": "object",
          "required": ["command"],
          "additionalProperties": false,
          "properties": {
            "command": { "type": "string" },
            "args": { "type": "array", "items": { "type": "string" } },
            "cwd": { "type": "string" },
            "env": { "type": "object", "additionalProperties": { "type": "string" } }
          }
        },
        "tls": { "$ref": "#/$defs/tlsClientConfig" },
        "auth": { "$ref": "#/$defs/authConfig" },
        "allowInsecureTransport": { "type": "boolean", "default": false },
        "reconnect": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "enabled": { "type": "boolean", "default": true },
            "initialDelayMs": { "type": "integer", "minimum": 50 },
            "maxDelayMs": { "type": "integer", "minimum": 100 },
            "multiplier": { "type": "number", "minimum": 1 },
            "maxAttempts": { "type": "integer", "minimum": 0 }
          }
        }
      }
    },
    "mountConfig": {
      "type": "object",
      "required": ["id", "anchorPath", "connection"],
      "additionalProperties": false,
      "properties": {
        "id": { "type": "string", "pattern": "^[A-Za-z0-9._-]+$" },
        "anchorPath": { "$ref": "#/$defs/path" },
        "connection": { "type": "string" },
        "remotePath": { "$ref": "#/$defs/path", "default": "/" },
        "role": { "type": "string", "enum": ["controller", "observer"], "default": "controller" },
        "lazy": { "type": "boolean", "default": false },
        "required": { "type": "boolean", "default": false },
        "timeoutMs": { "type": "integer", "minimum": 1 },
        "authPropagation": {
          "type": "object",
          "required": ["strategy"],
          "additionalProperties": false,
          "properties": {
            "strategy": { "type": "string", "enum": ["none", "static", "token-exchange", "attenuate", "passthrough"], "default": "none" },
            "audience": { "type": "string" },
            "scopes": { "type": "array", "items": { "type": "string" } },
            "tokenEndpoint": { "type": "string" }
          }
        },
        "allowElevation": { "type": "boolean", "default": false },
        "stripMetaPrefixes": { "type": "array", "items": { "type": "string" } }
      }
    }
  }
}
```

---

## 5. Complete Configuration Examples

### 5.1 Workstation Coordinator (`aep-full` + External ACL Hook + Dynamic Push Mounts + Scripting)

```json
{
  "schemaVersion": "0.2",
  "metadata": { "name": "workstation-mesh-host", "environment": "production" },
  "server": {
    "info": { "name": "aep-workstation-host", "version": "0.2.0" },
    "profile": "aep-full",
    "dynamicMounts": {
      "enabled": true,
      "allowPushMounts": true,
      "allowedAnchors": ["/workstation/apps", "/services"],
      "maxMounts": 64
    },
    "listeners": [
      {
        "id": "quic-primary",
        "transport": "quic",
        "address": "0.0.0.0:7443",
        "alpn": ["aep/1"],
        "tls": { "certFile": "/etc/aep/server.crt", "keyFile": "/etc/aep/server.key", "clientCaFile": "/etc/aep/clients-ca.crt" }
      },
      { "id": "local-ipc", "transport": "unix", "path": "/run/aep/workstation.sock" }
    ],
    "security": {
      "authModes": ["mtls", "bearer", "os-peer"],
      "jwt": { "issuer": "https://auth.example.internal", "audience": "aep://workstation", "jwksUri": "https://auth.example.internal/.well-known/jwks.json" },
      "elevation": { "enabled": true, "maxDurationMs": 300000, "defaultAllowedFactors": ["human-approval", "external-hook"], "auditLogPath": "/var/log/aep/audit.jsonl" }
    }
  },
  "authorizationHook": {
    "mode": "external",
    "failClosed": true,
    "cacheTtlMs": 5000,
    "endpoint": {
      "transport": "https",
      "uri": "https://acl-pdp.example.internal/v1/evaluate",
      "timeoutMs": 500,
      "auth": { "mode": "bearer", "token": "${ENV:AEP_PDP_TOKEN}" }
    }
  },
  "approvalHook": {
    "enabled": true,
    "target": "downstream-client",
    "timeoutMs": 120000,
    "requireSignedReceipt": true
  },
  "scripting": {
    "enabled": true,
    "allowServerExecution": true,
    "allowClientExecution": false,
    "engines": ["wasm", "js"],
    "limits": { "maxMemoryBytes": 33554432, "maxFuel": 5000000, "timeoutMs": 5000, "maxConcurrent": 4 }
  }
}
```

### 5.2 Agent Client Runtime with Downstream Microphone & Launcher Exports

```json
{
  "schemaVersion": "0.2",
  "metadata": { "name": "agent-client-runtime", "environment": "production" },
  "connections": {
    "cloud-desktop": {
      "transport": "quic",
      "uri": "quic://desktop.example.internal:7443",
      "tls": { "pinSha256": ["47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU="] },
      "auth": { "mode": "bearer", "token": "${ENV:AEP_CLIENT_TOKEN}" }
    }
  },
  "mounts": [
    { "id": "desktop", "anchorPath": "/desktop", "connection": "cloud-desktop", "remotePath": "/", "role": "controller", "allowElevation": true }
  ],
  "exports": {
    "enabled": true,
    "treeType": "hooks/downstream",
    "allowedUpstreamPrincipals": ["spiffe://example.internal/desktop-host"],
    "nodes": [
      { "id": "mic", "kind": "channel", "type": "sensor/mic", "locality": "physical", "mediaType": "audio/opus", "direction": "sense", "deliveryMode": "stream" }
    ]
  },
  "scripting": {
    "enabled": true,
    "allowServerExecution": false,
    "allowClientExecution": true,
    "engines": ["wasm", "js"],
    "limits": { "maxMemoryBytes": 16777216, "maxFuel": 2000000, "timeoutMs": 3000 }
  },
  "client": {
    "info": { "name": "autonomous-agent", "version": "0.2.0" },
    "defaultRole": "controller",
    "rendering": { "preferredFidelity": "minimal", "minimalSynthesizer": "auto", "format": "image/svg+xml", "quality": 85, "annotatePaths": true }
  }
}
```

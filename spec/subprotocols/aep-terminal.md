# Sub-Protocol `aep-terminal` — Virtual Terminal & Command Sessions

**Protocol ID:** `aep-terminal` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-terminal"]`  
**Negotiable Features:** `commandBlocks`, `charGrid`, `ptyStream`, `signals`, `resize`, `shellIntegration`

`aep-terminal` defines a lightweight, dual-mode **virtual terminal** sub-protocol decoupled from graphical `aep-ui`. It enables containers, SSH shells, local OS terminals, build runners, and REPLs to project **structured command blocks** (`cwd`, `command`, separated `stdout`/`stderr`, `exitCode`) alongside a **virtual character grid** and optional **raw duplex PTY stream** for full-screen TUIs (`vim`, `htop`, `less`).

Related documents: [01 — Formal Grammar](../01-formal-grammar.md) | [02 — Tree Nodes & Data Model](../02-tree-nodes.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [Streaming Channels & Media Controls](./aep-stream.md)

---

## 1. Terminal Node Hierarchy & Locality

`aep-terminal` uses existing Core `NodeKind`s with `term/*` MIME types so no graphical `aep-ui` capabilities are required:

- **`OU` (`type = "term/mux"`, optional)**: Multiplexer/workspace grouping multiple terminal sessions (e.g., `tmux`-style panes/tabs).
- **`Interface` (`kind = "interface"`, `type = "term/session"`)**: A single shell or PTY session (`locality = "logical"` for containers/PTYs, `"physical"` for hardware UART/serial consoles).
  - Standard `properties`: `{ shell?: string, cwd?: string, cols?: PositiveInteger, rows?: PositiveInteger, encoding?: string }`.
  - Standard `state`: `{ status: "idle" | "running" | "exited", cwd: string, activeCommand?: string, exitCode?: number }`.

---

## 2. Mode 1 — Structured Command Blocks (`"commandBlocks"`)

To avoid fragile ANSI parsing and prompt-regex polling, a `term/session` projects a child `DataContainer`:

- **`DataContainer` (`kind = "data"`, `type = "term/history"`)**: Maintains `state.view` (`ViewState` partial slice of recent commands) containing child `DataContainer` (`type = "term/command"`) nodes:
  - `properties`: `{ command: string, args?: string[], cwd: string, shell?: string, startedAt: string, finishedAt?: string }`
  - `state`:
    - `status`: `"running" | "succeeded" | "failed" | "signaled"`
    - `exitCode?`: `number`, `signal?`: `string`, `durationMs?`: `NonNegNumber`
    - `value?`: `string` (clean ANSI-stripped UTF-8 combined output preview)
    - `stdout?`: `string`, `stderr?`: `string` (or `stdoutRef` / `stderrRef` `BinaryRef` for large outputs resolved via `data.getBinary`)
- Lifecycle updates emit `node.added` (start), `node.updated` (incremental output/finish), and optional `node.event` (`"term.commandCompleted"`).

---

## 3. Mode 2 — Virtual Character Grid & Raw PTY Stream (`"charGrid"`, `"ptyStream"`)

For interactive TUIs or line editors where visual screen geometry matters:

- **Virtual Character Grid (`ViewElement`, `type = "term/screen"`)**:
  - `properties`: `{ cols: PositiveInteger, rows: PositiveInteger, scrollbackLines?: NonNegInteger }`.
  - `state`:
    - `cursor`: `{ row: NonNegInteger, col: NonNegInteger, visible: boolean, shape?: "block" | "underline" | "bar" }`
    - `altScreen`: `boolean` (`true` when `vim`/`htop`/alternate buffer is active)
    - `title?`: `string`
    - `lines`: `string[]` (`rows` clean UTF-8 display lines)
    - `attrRuns?`: `Array<{ row: number, startCol: number, endCol: number, fg?: string, bg?: string, bold?: boolean, inverse?: boolean, underline?: boolean }>`
- **Raw Duplex PTY Channel (`Channel`, `type = "term/pty"`, requires `aep-stream`)**:
  - `direction = "duplex"`, `deliveryMode = "stream"`, `payloadMode = "binary"`, `mediaType = "application/x-pty"` for streaming raw VT/ANSI bytes and interactive keystrokes directly.

---

## 4. Standardized Terminal Methods (`node.invoke` on `term/session`)

| Method | `sideEffects` | `params` Shape | `result` Shape |
| --- | --- | --- | --- |
| `exec` | `"write"` | `{ command: string, args?: string[], cwd?: string, env?: Record<string, string>, wait?: boolean, timeoutMs?: PositiveInteger }` | `{ commandPath: Path, status: "running" \| "succeeded" \| "failed" \| "signaled", exitCode?: number, stdout?: string, stderr?: string, durationMs?: number }` |
| `sendInput` | `"write"` | `{ text?: string, bytesBase64?: string, eof?: boolean }` | `{ sentBytes: NonNegInteger }` |
| `signal` | `"write"` | `{ signal: "SIGINT" \| "SIGTERM" \| "SIGKILL" \| "SIGHUP" \| "SIGQUIT" \| "SIGSTOP" \| "SIGCONT" \| string }` | `{ delivered: true, signal: string }` |
| `resize` | `"write"` | `{ cols: PositiveInteger, rows: PositiveInteger }` | `{ cols: PositiveInteger, rows: PositiveInteger }` |
| `clear` | `"write"` | `{ scrollback?: boolean }` | `{ cleared: true }` |

Invoking `exec` or `sendInput` on a session whose `state.status = "exited"` MUST fail with **`TERMINAL_EXITED`**.

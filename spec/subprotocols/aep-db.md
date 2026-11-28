# Sub-Protocol `aep-db` — Databases, Schemas & Partial Views

**Protocol ID:** `aep-db` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-db"]`  
**Negotiable Features:** `relational`, `document`, `keyval`, `schemaDefs`, `partialView`, `queryNodes`, `writeDml`

`aep-db` defines uniform AEP projections for **relational**, **document**, and **key-value / Redis** databases (`Database`, `kind = "database"`), inspectable **schema/definition nodes**, generic **`data/*` containers and records**, **`db/query` & `db/results` nodes**, and **partial projection state (`state.view`)** controlled via standardized `query`, `filter`, `sort`, `read`, `create`, `edit`, `remove`, and `removeMany` verbs.

Related documents: [01 — Formal Grammar](../01-formal-grammar.md) | [02 — Tree Nodes & Data Model](../02-tree-nodes.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md)

---

## 1. Database Root Nodes (`Database`, `kind = "database"`)

| `type` | `properties.engine` Examples | `properties` Metadata | Typical Children |
| --- | --- | --- | --- |
| `db/relational` | `"postgres"`, `"mysql"`, `"sqlite"`, `"mssql"` | `engine`, `version`, `dialect` (`"postgresql"`), `readOnly`, `transactions`, `isolationLevel` | `db/schema`, `data/table`, `db/query`, `db/results`, `Channel` (CDC/WAL) |
| `db/document` | `"mongodb"`, `"firestore"`, `"couchdb"` | `engine`, `version`, `readOnly`, `transactions` | `data/collection`, `db/collection-def`, `db/query`, `db/results`, `Channel` (change stream) |
| `db/keyval` | `"redis"`, `"valkey"`, `"dynamodb"`, `"etcd"` | `engine`, `version`, `readOnly`, `clusterMode`, `evictionPolicy` | `db/keyspace-def`, `data/keyval`, `db/query`, `db/results`, `Channel` (pub/sub or stream) |

Database nodes are non-visual (`locality` is typically `"logical"`, or `"physical"` for an underlying storage shard) and MUST NOT carry `properties.bounds` or `properties.capture`.

---

## 2. Schema / Definition Nodes (`kind = "data"`)

When feature `"schemaDefs"` is enabled, databases project inspectable metadata definitions cleanly separated from live records:

- **`db/schema`**: Logical namespace (e.g., Postgres `public` schema or Mongo database).
- **`db/table-def`** / **`db/collection-def`**: Structural definition of a table or document collection (`properties`: `rowCountEstimate`, `primaryKey`, `uniqueConstraints`).
- **`db/column-def`**: Column/field definition under a `db/table-def` or `db/collection-def` (`properties`: `dataType` e.g. `"uuid"`, `"timestamptz"`, `"jsonb"`, `nullable`, `primaryKey`, `foreignKey?: { table, column }`, `defaultValue`).
- **`db/index-def`**: Index descriptor (`properties`: `columns` / `fields`, `unique`, `indexType`).
- **`db/keyspace-def`**: Key-value namespace/pattern descriptor (e.g., Redis `sess:*` with `properties`: `keyPattern`, `valueType`: `"string" | "hash" | "list" | "set" | "zset" | "stream"`, `defaultTtlMs`).

---

## 3. Generic Data Nodes & Multi-Model Record Representation (`kind = "data"`)

| `type` | Use Case | `properties` / `state` / Child Conventions |
| --- | --- | --- |
| `data/table` | Relational table or tabular dataset | `state.view` (`ViewState`); direct `data` children are `data/column` or `data/row` (each `data/row` holding `data/cell` children) or inline rows in `state.value`. |
| `data/collection` | Document collection or homogeneous record set | `state.view` (`ViewState`); children are `data/document` or `data/record`. |
| `data/map` | Generic key-value map / dictionary container | Children are `data/keyval` or `data/field`. |
| `data/record` | Generic structured row/entity | `state.value` holds `{ col: val }` or children are `data/field`. |
| `data/document` | Semi-structured JSON/BSON document | `properties.documentId`; `state.value` holds JSON object; optional nested `data/field` children. |
| `data/keyval` | Key-value / Redis entry | `properties.key`, `properties.valueType` (`"string" \| "hash" \| "list" \| "set" \| "zset" \| "stream"`), `properties.ttlMs` (null if persistent); `state.value` holds current value/entries. |
| `data/field` | Individual named field or typed attribute | `properties.label`, `properties.valueSchema`; `state.value`. |
| `data/form` | Interactive structured input group | `state`: `valid`, `dirty`, `validationMessage`; `methods`: `write`, `edit`, `invoke` (`submit`). |

---

## 4. `db/query`, `db/results` & Partial View State (`state.view`)

Large tables, collections, and keyspaces MUST NOT dump unbounded datasets into `Body`. Instead, `aep-db` uses **`state.view` (`ViewState`)** paired with `db/query` and `db/results`:

### Partial Projection State (`state.view`)

Any `data/table`, `data/collection`, `data/map`, `db/keyspace-def`, or `db/results` node projecting a slice of data exposes:

```json
{
  "isPartial": true,
  "filter": { "op": "and", "filters": [{ "op": "eq", "field": "status", "value": "active" }] },
  "sort": [{ "field": "created_at", "dir": "desc" }],
  "projection": ["id", "email", "status", "created_at"],
  "offset": 0,
  "limit": 25,
  "cursor": "cur_25",
  "materializedCount": 25,
  "totalCount": 140210
}
```

### Query & Results Nodes

- **`db/query`**: Saved, parameterized, or ad-hoc query node (`properties`: `dialect`, `statementTemplate`, `inputSchema`; `methods`: `query`).
- **`db/results`**: Ephemeral or named result-set node created when `query(..., materializeResults: true)` executes (`properties`: `queryPath`, `executedAtMs`, `executionMs`; `state.view`: `ViewState`; children: `data/row` / `data/record` / `data/document` / `data/keyval`). Supports live `filter`, `sort`, `read`, and `remove` (closing/dropping the result handle).

---

## 5. Standardized Database Methods (`node.invoke`)

| Method | Behavior Across `db/relational`, `db/document`, `db/keyval` |
| --- | --- |
| `query` | Executes `{ statement?, dialect?, params?, filter?, sort?, projection?, offset?, cursor?, limit?, materializeResults? }`. Returns inline `items`/`nodes` or materializes a `db/results` node and returns `resultsPath` + `view`. |
| `filter` | Updates the node's active `state.view.filter` (or clears when `null`), refreshing materialized slice children via `node.updated`/`added`/`removed` and returning updated `view`. |
| `sort` | Updates `state.view.sort`, re-ordering materialized children and returning updated `view`. |
| `read` | Reads record/document/keyval value (optionally narrowed by `fields`). |
| `create` | Inserts a new row/document/key (fails with `UNSUPPORTED_CAPABILITY` or `ACCESS_DENIED` if read-only). |
| `edit` | Applies partial field/path patches (`set`, `unset`, `merge`, `increment`) to a row, document, or Redis hash/value. |
| `remove` | Deletes a record/document/key (or drops a `db/results` view). |
| `removeMany` | Batch delete matching `ids`, `paths`, or `filter` (`dryRun: true` previews `removedCount` before deletion). |

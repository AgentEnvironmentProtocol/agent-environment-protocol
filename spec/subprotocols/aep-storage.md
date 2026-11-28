# Sub-Protocol `aep-storage` — Objects, Directories, Prefix Trees & Substructures

**Protocol ID:** `aep-storage` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-storage"]`  
**Negotiable Features:** `getBinary`, `putBinary`, `directories`, `prefixTrees`, `substructures`, `bidirectionalExchange`

`aep-storage` models filesystems, object/blob stores, and bidirectional artifact exchange using **`ObjectNode` (`kind = "object"`)**—supporting **physical vs. logical** containers, **hierarchical directories**, **S3-style prefix trees**, **bidirectional discrete/streaming transfer**, and **optional addressable object substructures** (document headings, video segments/frames, audio tracks, image layers/regions).

Related documents: [01 — Formal Grammar](../01-formal-grammar.md) | [02 — Tree Nodes & Data Model](../02-tree-nodes.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [Mesh, DAG Routing & Dynamic Mounts](./aep-mesh.md)

---

## 1. Storage Containers: Physical vs. Logical, Directories vs. Prefix Trees

`ObjectNode` distinguishes hardware/OS storage from virtual/object-key namespaces via `locality` and MIME `TypeTag`:

| `type` | Typical `locality` | Semantics & Traversal Model |
| --- | --- | --- |
| `storage/volume` | `"physical"` | Physical disk, partition, removable drive, or hardware storage mount (`properties`: `totalBytes`, `freeBytes`, `mountPoint`). |
| `storage/directory` | `"physical"` \| `"logical"` | Strict hierarchical filesystem directory. Children are direct sub-directories or `object/*` entries; `move` / `remove` obey directory semantics. |
| `storage/bucket` | `"logical"` | Flat or delimiter-folded object store root (`properties`: `delimiter`, `versioning`, `region`). |
| `storage/prefix` | `"logical"` | Virtual prefix node synthesized from flat object keys sharing a common prefix (e.g., `properties.prefix = "2026/11/"`, `properties.delimiter = "/"`). |
| `object/file`, `object/blob`, `object/archive`, `object/document`, `object/image`, `object/video`, `object/audio` | `"physical"` \| `"logical"` | Addressable discrete object/file holding `properties.mediaType`, `properties.sizeBytes`, `properties.etag` / `sha256`, `properties.modifiedAt`, and `state.binaryRef` (or `state.value` for small inline text/JSON). |

### Prefix Tree Projection (`storage/bucket`, `storage/prefix`)
- Invoking `list` on a `storage/bucket` or `storage/prefix` accepts `{ prefix?, delimiter?, cursor?, limit? }` and returns matching `object/*` nodes alongside folded virtual `prefixes` (or lazy `storage/prefix` child nodes with `hasChildren = true`).
- Because object keys in S3/GCS/KV stores may contain `"/"` while AEP `NodeId` segments forbid `"/"`, prefix-tree providers map each delimiter-separated key token to a valid `NodeId` segment (storing the full raw object key in `properties.objectKey` or `meta["storage.key"]`).

---

## 2. Bidirectional Object Exchange (`data.getBinary` & `data.putBinary`)

Objects move cleanly in **both directions** (upstream -> downstream and downstream -> upstream, or sibling -> sibling via `aep-mesh`):

1. **`data.getBinary` (Pull / Read Bytes)**
   - **Params**: `{ refId?: string, path?: Path, uid?: string, followMoves?: boolean, grantId?: string, params?: { offset?: NonNegInteger, length?: PositiveInteger, format?: MimeTypeTag } }` (at least one of `refId`, `path`, or `uid` MUST be provided).
   - **Result**: `{ reference: BinaryRef, data: bytes | base64 }` (streamed as raw bytes over Data-Plane transport streams without base64 overhead).
2. **`data.putBinary` (Push / Upload Bytes)** (`features` includes `"putBinary"`)
   - **Params**: `{ path: Path, refId?: string, mediaType: MimeTypeTag, overwrite?: boolean, expectedRevision?: number, offset?: NonNegInteger, totalSizeBytes?: NonNegInteger, isFinal?: boolean, data: bytes | base64, grantId?: string }`
   - **Result**: `{ path: Path, uid?: string, reference: BinaryRef, revision?: number, writtenBytes: NonNegInteger }`.
   - Allows a downstream client or sibling to write/stream large files directly onto an upstream `storage/directory`, `storage/bucket`, or `object/*` node—or an upstream provider to push an artifact into a downstream-exported directory (`route.target = "downstream"`).
3. **Standardized Object Verbs (`node.invoke`)**:
   - `read`, `write`, `edit` (e.g., byte-range splice or text patch), `create`, `list`, `query`, `filter`, `sort`, `remove`, `removeMany`, `copy`, `move` (supporting cross-route `targetRoute` between downstream, upstream, and siblings).

---

## 3. Optional Addressable Object Substructures (`substructure/*`)

When feature `"substructures"` is enabled, an `ObjectNode` (`object/document`, `object/video`, `object/audio`, `object/image`, `object/archive`, `object/file`) MAY set `hasChildren = true` and project internal structural parts as child `ObjectNode`s (`type = "substructure/*"`):

| Substructure `type` | Typical Parent Object | Standard `properties` / `state` / Capabilities |
| --- | --- | --- |
| `substructure/heading` | Markdown, HTML, DOCX, PDF | `properties.level`, `properties.byteRange` / `lineRange`; `state.value` (section text); supports `read`, `edit`. |
| `substructure/section` | Document, Code, Archive | Logical document/code block or archive folder; supports `hasChildren = true` nesting. |
| `substructure/page` | PDF, Slides, TIFF | `properties.pageNumber`, `properties.bounds`; supports `read` and `data.render`. |
| `substructure/frame` | Video, GIF | `properties.frameIndex`, `properties.offsetMs`; supports `read`, `data.render`, `data.getBinary`. |
| `substructure/segment` | Video, Audio | `properties.timeRangeMs: { start, end }`, `properties.label`; supports `read`, `copy` (clip extraction), `channel.open`. |
| `substructure/track` | Video, Audio container | `properties.trackIndex`, `properties.mediaType`, `properties.language`; supports `channel.open` or `data.getBinary`. |
| `substructure/layer` | PSD, SVG, CAD | `properties.layerIndex`, `properties.visible`, `properties.bounds`; supports `data.render`, `edit`. |
| `substructure/region` | Image, Canvas | `properties.bounds: { x, y, width, height, coordSpace }`; supports `data.render` (`crop`). |

Substructures are **optional**: clients detect support via `"substructures"` in `Head["aep.protocols"]["aep-storage"].features` and `node.hasChildren = true` on the parent `ObjectNode`.

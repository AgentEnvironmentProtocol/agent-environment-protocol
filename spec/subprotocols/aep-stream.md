# Sub-Protocol `aep-stream` — Streaming Channels & Media Controls

**Protocol ID:** `aep-stream` (`0.2.0-beta.0`)  
**Capability Key:** `Head["aep.protocols"]["aep-stream"]`  
**Negotiable Features:** `binary`, `event`, `sense`, `act`, `duplex`, `seek`, `sample`, `configure`, `graphicsOps`, `recordingShortcuts`

`aep-stream` governs continuous, seekable, and structured-event **`Channel` (`kind = "channel"`)** streams, real-time **graphics and audio streaming**, live **stream quality/volume/resolution controls (`channel.configure`)**, and server-side **recording/snapshot/clip shortcuts**.

Related documents: [01 — Formal Grammar](../01-formal-grammar.md) | [02 — Tree Nodes & Data Model](../02-tree-nodes.md) | [03 — Control & Data Planes](../03-control-and-data-planes.md) | [04 — Transport & Security in Transit](../04-transport-and-security.md) | [Objects, Directories, Prefix Trees & Substructures](./aep-storage.md)

---

## 1. `Channel` Data Model & Polarity

A `Channel` is a strict leaf node (`hasChildren` MUST NOT be `true`) declaring `ChannelSpec`:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaType` | `MimeTypeTag` | Yes | Payload MIME type (e.g., `"video/h264"`, `"video/av1"`, `"audio/opus"`, `"audio/pcm"`, `"graphics/canvas-ops"`, `"application/x-lidar"`, `"application/aep+event"`). |
| `direction` | `"sense" \| "act" \| "duplex"` | Yes | `"sense"` (owner -> subscriber), `"act"` (subscriber -> owner), `"duplex"` (bidirectional). |
| `deliveryMode` | `"stream" \| "stream+seek"` | Yes | `"stream"` for live continuous flows; `"stream+seek"` for buffered or recorded seekable streams. |
| `payloadMode` | `"binary" \| "event"` | No | Defaults to `"binary"`. `"binary"` frames carry raw bytes in `data`; `"event"` frames carry `ChannelEvent` objects in `event` (`{ name?, id?, payload, headers? }`). |
| `eventSchema` | `SchemaObject` | No | JSON Schema validating `ChannelEvent.payload` when `payloadMode = "event"`. |
| `streamRef` | `StreamRef` | No | Data-Plane descriptor (`refId`, `mediaType`, `frameRate`, `sampleRate`, `channelCount`, `seek`). |

---

## 2. Graphics & Audio Streaming Conventions

1. **Video & Raster Graphics Streams**:
   - Real-time camera, display, or video tracks use `video/h264`, `video/vp9`, `video/av1`, or frame-sequence types (`image/webp`, `image/jpeg`). Over WebRTC, they bind directly to RTP video tracks; over QUIC, they flow on dedicated Data-Plane streams.
2. **Structured Vector / Canvas Graphics Streams (`graphics/canvas-ops`)** (`features` includes `"graphicsOps"`):
   - Supports low-bandwidth interactive rendering, remote whiteboards, HUD overlays, or vector UI drawing via `payloadMode = "event"` frames carrying deterministic draw/scene-graph operations (`clear`, `rect`, `path`, `text`, `imageRef`, `transform`, `commit`) or binary command buffers (`graphics/canvas-ops+bin`).
3. **Audio Streams**:
   - Microphone capture, speech synthesis output, system audio, and voice calls use `audio/opus` (recommended over network) or `audio/pcm` (e.g., `audio/pcm` with `sampleRate` and `channelCount` in `StreamRef` and `properties`).

### Standard Media `properties` & `state` Keys on `Channel`

- **`properties`**: `resolution?: { width, height }`, `resolutionRange?: { minWidth, minHeight, maxWidth, maxHeight }`, `frameRate?: number`, `maxFrameRate?: number`, `sampleRate?: number`, `channelCount?: number`, `bitrate?: number`, `quality?: number (1..100)`, `supportedCodecs?: MimeTypeTag[]`, `cropSupported?: boolean`, `recordingSupported?: boolean`.
- **`state`**: `active?: boolean`, `subscriberCount?: number`, `volume?: number (0.0..1.0)`, `muted?: boolean`, `resolution?: { width, height }`, `frameRate?: number`, `bitrate?: number`, `quality?: number`, `crop?: CropRegion`, `recording?: { active: boolean, recordingId?: string, startedAt?: string, elapsedMs?: number }`.

---

## 3. Channel Data-Plane Operations (`channel.*`)

1. **`channel.open`**
   - **Params**: `{ path?: Path, uid?: string, followMoves?: boolean, refId?: string, leaseId?: string, grantId?: string, params?: { resolution?: { width, height }, frameRate?: number, sampleRate?: number, bitrate?: number, quality?: number, volume?: number, muted?: boolean, crop?: CropRegion, encoding?: string, startOffset?: number, unit?: SeekUnit, eventFilter?: { names?: Name[] } } }`
   - **Result**: `{ subscriptionId: string, path?: Path, resolvedPath?: Path, reference: StreamRef, direction: Direction, payloadMode: "binary" | "event" }`
   - **Enforcement**: `observer` sessions MUST NOT open `"act"` or `"duplex"` channels (`READ_ONLY_SESSION`); they MAY open only `"sense"` channels, and only when `allowObserverStreams !== false`. Active `"exclusive-write"` leases block competing `"act"`/`"duplex"` opens (`LEASE_CONFLICT`).
2. **`channel.configure`** (`features` includes `"configure"`)
   - Dynamically adjusts live stream parameters (either per-subscription or channel-wide when authorized as `controller`) without tearing down or re-opening the stream:
   - **Params**: `{ subscriptionId?: string, path?: Path, uid?: string, params: { volume?: number, muted?: boolean, resolution?: { width, height }, frameRate?: number, bitrate?: number, quality?: number, crop?: CropRegion | null, codec?: MimeTypeTag, eventFilter?: { names?: Name[] } } }`
   - **Result**: `{ applied: object, revision?: number }` (pushes `node.updated` if channel `state` changed).
   - Setting `volume` outside `[0.0, 1.0]` or `quality` outside `[1, 100]` MUST fail with `INVALID_PARAMS`.
3. **`channel.send`**
   - **Params**: `{ subscriptionId: string, leaseId?: string, sequence?: number, timestamp?: string, mediaType?: MimeTypeTag, data?: bytes | base64, event?: ChannelEvent, isFinal?: boolean }`
   - **Result**: `{ accepted: boolean, sequence?: number }`
   - **Constraints**: Fails with `DIRECTION_MISMATCH` on `"sense"`, `READ_ONLY_SESSION` for `observer`, `LEASE_CONFLICT` if leased, and `PAYLOAD_MODE_MISMATCH` if `data`/`event` mismatches `payloadMode`.
4. **`channel.seek`** (`features` includes `"seek"`)
   - **Params**: `{ subscriptionId: string, offset: number, unit?: SeekUnit }` -> **Result**: `{ subscriptionId, offset, unit? }`. Fails with `UNSUPPORTED_CAPABILITY` if `deliveryMode != "stream+seek"`.
5. **`channel.sample`** (`features` includes `"sample"`)
   - **Params**: `{ path?: Path, uid?: string, followMoves?: boolean, refId?: string, offset: number, unit?: SeekUnit, grantId?: string, params?: object }` -> **Result**: `{ reference, resolvedPath?, offset, unit?, mediaType, timestamp?, data?, event? }`.
6. **`channel.close`**
   - **Params**: `{ subscriptionId: string }` -> **Result**: `{ closed: boolean, subscriptionId: string }`.
7. **Stream Notifications**:
   - `channel.chunk`: `{ subscriptionId, refId, sequence, timestamp, mediaType, offset?, data?, event?, isFinal? }`
   - `channel.closed`: `{ subscriptionId, refId, reason? }`

---

## 4. Server-Side Media Recording & Snapshot Shortcuts

When feature `"recordingShortcuts"` is advertised, media `Channel`s, `Interface`s, and media `ComponentElement`s expose standardized shortcut methods via `node.invoke` so agents never have to pipe raw audio/video through their token/control loop just to save a clip or frame:

| Method | `sideEffects` | Standard `params` Shape | Standard `result` Shape |
| --- | --- | --- | --- |
| `record` | `"write"` | `{ durationMs: PositiveInteger, format?: MimeTypeTag, quality?: number, resolution?: { width, height }, includeAudio?: boolean, savePath?: Path }` | `{ objectPath?: Path, binaryRef: BinaryRef, durationMs: number }` |
| `recordStart` | `"write"` | `{ format?: MimeTypeTag, quality?: number, resolution?: { width, height }, maxDurationMs?: number, savePath?: Path }` | `{ recordingId: string, startedAt: string }` |
| `recordStop` | `"write"` | `{ recordingId: string }` | `{ recordingId: string, objectPath?: Path, binaryRef: BinaryRef, durationMs: number }` |
| `snapshot` | `"read"` \| `"write"` | `{ format?: MimeTypeTag, quality?: number, crop?: CropRegion, resize?: ResizeSpec, savePath?: Path }` | `{ objectPath?: Path, binaryRef: BinaryRef }` |
| `clip` | `"write"` | `{ startOffset: number, endOffset: number, unit?: SeekUnit, format?: MimeTypeTag, savePath?: Path }` *(for `stream+seek`)* | `{ objectPath?: Path, binaryRef: BinaryRef, durationMs?: number }` |

If `aep-storage` is also active and `savePath` is supplied (or default artifact storage exists), the provider materializes the recorded file as an `object/video`, `object/audio`, or `object/image` `ObjectNode` and emits `node.added`.

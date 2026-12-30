# Session recording & replay

Speculor can record **everything a pipeline produces** — compressed video, tables, scalars, records, control traffic, parameter changes, interaction events, and health events — into a self-contained *session* folder, then scrub through it on a timeline or **re-run the whole pipeline from the recording** as if the cameras were live.

The recording & replay feature set is **experimental** and requires a **Personal** licence or higher in its entirety. Below Personal the controls are disabled with an explanatory tooltip and the CLI modes refuse to start. See [licensing.md](licensing.md).

## Recording a session

- **GUI**: arm the **● Record** button on the transport bar (next to Play/Stop). Armed before Play, the recording starts with the run; toggled while running, it attaches/detaches live. Sessions land under `Documents/Speculor/recordings/<timestamp>/` by default — the folder, raw-image codec, pre-record ring, and all storage budgets are configurable under **Edit → Preferences → Recording** (see [preferences.md](preferences.md#recording)).
- **CLI**: `speculor_cli project.speculor --record[=<dir>]` — see [cli.md](cli.md#recording--replay) for every knob.

Recording is designed to never slow the pipeline down: taps copy into bounded spools and background threads do the writing. If the disk can't keep up, the newest data is dropped and the loss window is recorded as a **gap** (see below) — the pipeline itself is unaffected.

While a session is recording, **every captured node runs** — the data sources, or every node in Full mode (see below) — including a node whose only output is left unconnected (e.g. an audio or signal branch you want recorded but not processed downstream). The recorder counts as a consumer, so such nodes run and record instead of being skipped as idle. This only applies while recording; a normal run still skips nodes nobody consumes.

### Capture modes

A session is recorded in one of two explicit modes, chosen in **Preferences → Recording → Capture mode** (CLI: `--record-frames=all` selects Full):

- **Sources** (default) — only **data-source** nodes are tapped, and *all* their outputs are (frames, packets, and structured data). A data source is a plugin that ingests from *outside* the pipeline — camera, SDR, audio, GPS, file, network, synthetic generator. Derived nodes (spectrum, oscilloscope, detectors, overlays) are **not** recorded. Leanest on disk. Intended for **reinjection replay**: the recorded sources are fed back through the live pipeline so every derived view **recomputes**.
- **Full** — **every** node's outputs are tapped (one video per frame-producing node, plus all structured traffic), so the session can be **scrubbed forward/back over every view**. Much larger.

The mode decides the replay backend automatically: opening a **Sources** recording runs it as a reinjection replay (its derived views were never recorded, so faithful scrub isn't possible), while a **Full** recording scrubs faithfully. A Sources recording opened on a machine where any plugin of its pipeline is not installed, or needs a higher licence tier, plays as recorded instead, showing the sources' own outputs, since the pipeline cannot run again there.

### What lands in the session folder

| File | Content |
|------|---------|
| `session.json` | Manifest: capture mode, session span, clock anchor, channel inventory, per-part time origins, gap windows, and `streams`, the stream each node carries (see below). Written when recording starts and rewritten as each part closes, so it always lists the finished parts; `complete` turns `true` at a clean stop. |
| `node-<id>[-partN].mkv` | A recorded node's video (data sources in Sources mode; every frame-producing node in Full mode). Compressed sources (RTSP/file) are stored **without re-encoding** (bitstream passthrough, ~0 CPU); sources with no compressed stream (USB/synthetic/astro) are encoded recorder-side (HEVC or H.264 when a hardware encoder is available, lossless FFV1 otherwise, and always for 16-bit frames and frames of 128 pixels or fewer to a side). Audio is muxed alongside when the source carries it. |
| `traffic[-partN].mcap` | Structured traffic, one topic per node/port (`/nodes/3/ports/0/table`, `/nodes/5/params`, `/health`, `/gaps`, `/events`, …) — data-source ports only in Sources mode, every port in Full mode. Standard [MCAP](https://mcap.dev) — opens in Foxglove or the `mcap` CLI. Table schemas are embedded, so files are self-describing. Every datum keeps the time and sequence number it carried: a table in its header, a scalar, record or control message as `{"timestamp_ns": …, "frame_number": …, "data": <its JSON>}` on a channel marked `speculor.stamped`. |
| `events.json` | Event summary written at stop: logical count + a downsampled timeline. Lets the Recordings browser preview events without opening the mcap. |
| `poster.jpg` | A cover image for the session, shown on the Recordings card: a frame from the run, or the dashboard if it was on screen during it (absent when neither gave a picture). |
| `event_thumbs.json` | Downsampled event thumbnail crops — the Recordings card / event timeline reads these off-thread for hover previews, never the multi-GB mcap. |
| `graph.speculor` | The exact pipeline that produced the session — replay rebuilds from this. |
| `integrity.json` | The session's seal, written after the stop: the SHA-256 of every file, signed with a key this install keeps and timestamped. **Verify** on the session's card and `speculor_cli --verify` check the files against it. |

A device with no pipeline, such as a phone, names its channels for the stream they carry (`/nodes/imu/ports/0/table`) rather than a node id. `streams` in `session.json` maps node ids to those names (`{"7": "imu"}`), taken from the parameter each node's plugin marks as its stream binding, such as a DDS Subscribe node's Remote Node ID. Replay uses it to put each named channel on its node. A session without the field is matched through the DDS Subscribe nodes in `graph.speculor`.

Long recordings **segment automatically**: video parts roll (keyframe-aligned) at the video part size (default 1024 MB) and MCAP parts at the data part size (default 512 MB). A video part also ends where the frames of a source encoded by the recorder change format or size. A node that crops to another size all the time begins one only when a frame is larger than the part's; a smaller one is scaled up to it. Each recorder's memory (video, structured traffic) is bounded by the memory spool (default 64 MB). All budgets live in **Preferences → Recording**, and `speculor_cli` reads the same settings — see [cli.md](cli.md#recording-storage-budgets).

### When the recorder cannot keep up

Recording never stalls the pipeline: if the spool fills or free space falls below the floor, data is dropped rather than held. Data is lost too when a file cannot be opened or written, and when the raw-image encoder cannot take a frame because its queue is full. Recording goes on by itself once there is room again; a file that could not be opened is tried again every few seconds. What matters then is that the recording **says so**, because a session missing data is a different object from a complete one and the two must never look alike.

Loss is recorded in three places at once:

- **`session.json`** — `packets_dropped` + `gaps` for video, and a `traffic` object (`messages_written`, `messages_dropped`, `gaps`) for structured traffic. The two recorders drop independently, so they are counted separately. Each gap names the streams it cost: `nodes`, the source node ids, for video, and `topics` for structured traffic.
- **The `/gaps` topic** — an in-band record per loss window, naming its `topics`, so the gap is visible on the replay timeline rather than appearing as a stretch where nothing happened to arrive.
- **The UI** — a warning at stop naming the number of dropped messages, and a red `INCOMPLETE` line on the session's card in the Recordings browser. Headless, the CLI's stop line carries the same count.

Sessions recorded before manifest schema `/4` carry no `traffic` object. Those report loss as **unknown**, never as clean — an older recording cannot vouch for traffic it never accounted for.

If a recording does drop, the first thing to check is **Preferences → Recording → data compression**. The writer is a single thread, and a codec it cannot sustain is the usual cause; the default (zstd) is chosen for throughput first. If it is the video of a source encoded by the recorder, look whether its `node-<id>.mkv` is FFV1: without a hardware encoder, a camera of 4 MP or more at 30 frames a second can be too much for it.

Crash tolerance: a crash, kill or power loss loses at most the part that was being written. The manifest is kept current as each part closes, so an interrupted session still opens, with every finished part, and its `session.json` says `"complete": false`. A traffic part cut short is read as far as it was written, and one that cannot be opened at all is skipped with a warning rather than failing the session. Within an open MCAP part, the writer flushes every 2 s.

### Pre-record ("save the incident")

Standby mode keeps the last N seconds in a RAM ring without touching disk; firing the *incident trigger* flushes the ring and keeps recording live — you capture what led up to the event, not just what follows it.

- **GUI**: set **Preferences → Recording → Pre-record ring** (> 0). On Play a standby ring arms automatically; clicking **● Record** mid-run is the trigger. Stopping without triggering discards the session.
- **CLI**: `--record-standby=<sec>` (+ `--record-trigger-after=<s>` for headless tests).

Compressed (passthrough) sources and structured traffic ring in full; frame-encoded sources start at the trigger — raw frames don't fit a RAM ring.

## Events

Plugins (and users) flag **notable events of interest** — "active track acquired", "object entered zone", "alert" — as structured events with a graduated severity (info/notice/warning/critical), an optional frame region or geo point, and BEGIN/END pairing so an *interval* (a track active for a span of time) shows as a bar rather than a dot. Events are recorded to the `/events` stream in `traffic.mcap` and delivered live to the GUI.

- In **Session Replay** they appear as a strip above the scrubber (diamonds for instants, colored bars for intervals, click to seek, hover for details) and in an **Events** tab. Events carrying a frame region also draw their bounding box — severity-coloured, labelled — over the decoded video for as long as they're active at the scrub cursor.
- A live run shows events in the **Events** dock panel (timeline + log); **instant** events with a geo point pin on the **GPS Map Tracker** gadget (right-click the map in view mode to drop one).

An event can also carry a small **event snapshot** — a JPEG crop of the frame at the moment/region of interest (e.g. the SORT tracker attaches a crop of a track's bounding box when it's first confirmed). The engine crops the region, downscales the long side to ≤128 px, and JPEG-encodes it on a worker thread off the hot path. GPU-only frames with no CPU-readable pixels are delivered as plain events in this release. The crop shows in the event tooltip on the live timeline / log and, once recorded, on the Session Replay event strip; the live view bounds thumbnail memory with a byte-budget LRU so a long, event-heavy run can't grow without limit.

You can drop a **manual event** from the Events panel (live) or the Session Replay **Add Event at Cursor** button (stored in a `.manual_events.jsonl` sidecar), or, headless, with `speculor_cli … --record --mark=<sec>[-<sec>]:<label>`.

## Browsing recordings (Recordings view)

**Windows → Recordings** (`Ctrl+3`) is the home for captured sessions: a full-page browser that scans the recordings folder and lists every session newest-first as a card — a cover image, the project name, a type badge (SOURCES / FULL), start → end and duration, the pipeline summary (node count + names), and an event count with a preview timeline whose points reveal thumbnail crops on hover, plus **Open**, **Verify** (for a sealed session), **Reveal** and **Delete** actions.

Open (or double-click) enters Replay Mode with the right backend for the recording's mode. Cards read only the small sidecar files (`session.json`, `graph.speculor`, `events.json`, `poster.jpg`, `event_thumbs.json`), so the list builds without touching the mcap. The header's **Open Other…** button opens a session that lives outside the configured folder, **Import Bundle…** unpacks a `.spcsession` or `.zip` bundle into the folder, **Refresh** scans it again, and **Open Folder** reveals the root in your file manager.

## Device recordings (Sensor Analyzer)

A **device recording** is made by something with no pipeline — a phone running Speculor
Mobile Sensor, or an edge box. It is a camera plus a bundle of time series that share one
clock, and that is a different shape from a pipeline session: opened in the node graph it
is a row of disconnected boxes that cannot run.

The **Sensor Analyzer** reads it as an instrument instead. Video and every recorded stream
hang off a **single playhead**, so a change in one is read against the others at the
instant it happened. It shows where the device was pointing and the ground track it
followed, draws the camera's field of view from the figure the device itself recorded
(falling back to lens and sensor geometry, and drawing no cone at all when neither is
known), and overlays what the instruments held at the playhead onto the frame.

It is read-only and engine-free — it owns its own session reader, opens with the pipeline
stopped, and cannot disturb a run — and it is **not tier-gated**, because a phone records
on Community and the analyzer is what makes that recording worth looking at.

Reach it from **Tools → Sensor Analyzer…**, or from the **Analyze** button that appears on
a device recording's card in the Recordings view. Device sessions arrive either by the
phone pushing them to a paired Speculor over the LAN, or as a shared `.spcsession` bundle.

## Scrubbing a session (Session Replay)

Opening a **Full** recording from the Recordings view scrubs it faithfully in the main window under the DVR transport: decoded video with play/pause and 0.25–4× speed, plus the latest recorded values of every structured channel at the cursor.

**Tools → Session Replay…** is the standalone floating variant (also read-only, independent of the live engine) and additionally lets you **add manual events** while reviewing.

Headless check: `speculor_cli --replay-dump=<session-dir>` prints a session's channels and sampled values across the timeline.

## Re-running a session (reinjection replay)

Opening a **Sources** recording from the Recordings view (or `speculor_cli --replay=<session-dir>` on the CLI) rebuilds the pipeline from the session's embedded graph and **runs it**: the recorded source nodes are fed decoded video and recorded data at recorded pace (CLI: `--replay-speed=<x>`), and everything downstream — detectors, trackers, gadgets, panels — recomputes live. Peek into any node exactly as during a live run.

Notes:

- Source plugins never start during replay, so a session recorded against an RTSP camera replays on a machine that can't reach that camera. Every plugin in the graph must be installed, the source plugins included.
- Interoperability extensions (SAPIENT/DDS) stay disabled — a replayed incident can't publish tracks to live peers.
- Nodes that act outside the pipeline (network / DB / file recorders, streaming servers, MLAT upload, external feeds, mount and PTZ drivers) are **skipped** during reinjection replay, so replaying a recorded incident never re-broadcasts, re-uploads, or re-records it, and never moves a mount.
- Downstream nodes genuinely recompute, so results can differ in small ways run-to-run (tracker IDs etc.). For a bit-faithful view of what happened, use Session Replay; for "what would happen if", reinjection is the tool — combine `--replay-set=<n>.<p>=<v>` with `--record` to change a setting and capture the outcome.
- Recorded compressed video **and audio** are **re-emitted on the source's bitstream port** during replay (timestamps rebased to the current clock), so wired recorder nodes keep working and a record-of-replay stores a bit-exact packet copy — no generation loss.
- Recorded **signal edges** (PCM audio, IQ) are reinjected on replay too, so downstream signal consumers recompute live.

## Exporting

`speculor_cli --export=<session-dir> [--export-from=<sec> --export-to=<sec> --export-out=<dir>]` extracts a segment to standard files:

- **Video** is remuxed (no re-encode) to MP4 (H.264/HEVC) or MKV (FFV1/MJPEG), one file per camera. Where its codec changed during the recording, or the format or size of its FFV1 pictures, it goes on in a further file (`node-7.mkv`, `node-7-part1.mkv`). Without re-encoding it can only start on a keyframe, so it starts at the last keyframe at or before `--export-from`: the clip covers the whole range and may begin a little earlier.
- **Tables** go to CSV: `log_utc_ns,timestamp_ns,frame_number,record_index`, then a column per field of the recorded schema.
- **Everything else** goes to JSONL, one line per message: `log_utc_ns`, then the datum's own `timestamp_ns` and `frame_number` (absent in sessions recorded before they were kept), then `data`.

`log_utc_ns` is when the recorder logged the message; `timestamp_ns` is the datum's own time, the capture time when its source set one. Handy for sharing an incident clip or analyzing detections in a spreadsheet.

## Current limits

- The encode fallback covers RGB24/BGR24/GRAY8/RGBA and full-depth GRAY16/RGB48 (16-bit always lands in lossless FFV1 so astro data is never crushed to 8 bits); NV12/FLOAT32 frames record structured data only.
- Audio recorded only in an MKV (passthrough) comes back as packets on replay, not on signal edges.
- Replay drives *source* nodes; mid-graph replay boundaries are future work.

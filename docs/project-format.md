# Project file format — `.speculor`

Speculor projects are serialized as JSON via [nlohmann/json](https://github.com/nlohmann/json) v3.11.3. The file extension is `.speculor`. Both the GUI (`File → Save Project`) and the CLI runner ([cli.md](cli.md)) read the same format.

## Schema

```json
{
  "nodes": [
    {
      "id": 1,
      "plugin_id": "pattern_source",
      "display_name": "Pattern Source",
      "pos_x": 100.0,
      "pos_y": 200.0,
      "disabled": false,
      "custom_color": "#1e1e2e",
      "custom_text_color": "#cdd6f4",
      "overlay_button_position": "top_right",
      "parameters": { "width": { "type": "int", "value": 640 } },
      "selected_preset": "Default"
    }
  ],
  "connections": [
    {
      "id": 1,
      "source_node": 1,
      "source_port": 0,
      "sink_node": 2,
      "sink_port": 0
    }
  ],
  "next_node_id": 4,
  "next_conn_id": 2,
  "connection_waypoints": {
    "1:0-2:0": [[250.0, 180.0]]
  },
  "parameter_presets": {
    "pattern_source": { "Default": { "width": { "type": "int", "value": 640 } } }
  },
  "virtual_plugin_defs": [ { "...": "..." } ],
  "node_groups": [
    {
      "id": 1,
      "name": "My Group",
      "node_ids": [1, 2, 3],
      "locked": false
    }
  ],
  "visualizations": {
    "default_layout": "Operator",
    "layouts": [
      {
        "name": "Operator",
        "canvas": { "width": 1920, "height": 1080 },
        "gadgets": [ { "...": "..." } ],
        "stream": { "enabled": true, "port": 8080, "quality": 75, "fps": 15, "resolution_mode": 0 }
      }
    ]
  },
  "interop": {
    "dds": { "exposed_ports": [ { "node": 3, "port": 0, "name": "camera_a" } ] }
  }
}
```

## Top-level fields

| Field | Required | Description |
|-------|----------|-------------|
| `nodes` | yes | Pipeline nodes. Each entry serialises a single plugin instance with its parameters and customisation. |
| `connections` | yes | Edges between node ports. Both endpoint nodes must exist. |
| `next_node_id`, `next_conn_id` | yes | The IDs the next new node and connection get. A file without them does not load. |
| `connection_waypoints` | optional | Optional bend points for connection routing. Key format: `outNode:outPort-inNode:inPort`; value is an ordered array of `[x, y]` waypoints. Entries for connections that do not exist are ignored. |
| `parameter_presets` | optional | Saved parameter snapshots, recallable from the parameter panel: plugin ID → preset name → parameters, in the form a node's `parameters` have. |
| `virtual_plugin_defs` | optional | Definitions of the virtual plugins the project uses. |
| `node_groups` | optional | Visual groupings of nodes (lock / move / delete / copy / paste together). |
| `visualizations` | optional | Named gadget layouts for the Visualization view. `default_layout` names the one shown when the project opens. |
| `interop` | optional | Graph-level interoperability config. `interop.dds.exposed_ports` lists `{node, port}` pairs exposed on the Fast DDS domain (Personal tier). |

`connection_waypoints`, `parameter_presets`, `virtual_plugin_defs`, `node_groups`, `visualizations`, and `interop` are all optional — older project files predate them and continue to load.

`interop` is **graph-level**, not per-node: `interop.dds.exposed_ports` lists `{node, port}` pairs (node ID + output-port ordinal) exposed on the DDS domain, each with the `name` it is published under and optional per-port `encoding` / `qos` sub-objects. It is deliberately not a per-node field, so copy/paste/duplicate never silently duplicates network egress; stale entries for deleted nodes are pruned lazily. See [dds.md](dds.md).

Each Visualization layout may also carry an optional `stream` block — MJPEG streaming config (`port`, `quality`, `fps`, `resolution_mode`, `enabled`). It is omitted when at defaults, so untouched legacy projects round-trip without spurious diffs; both `speculor_app` and `speculor_cli` consume it.

## Node fields

| Field | Description |
|-------|-------------|
| `id` | Stable integer node ID. Preserved across undo and redo, so connections survive; a pasted or duplicated node gets a new one. |
| `plugin_id` | Plugin descriptor ID (e.g. `"pattern_source"`). Resolved via the discovered plugin registry. A node whose plugin is missing stays in the project, but the pipeline does not start with it; the message names the plugin. |
| `display_name` | User-editable name shown on the node header. |
| `pos_x`, `pos_y` | QtNodes scene coordinates. |
| `disabled` | When true the engine leaves the node out of the run; absent means false. In the GUI the pipeline restarts when this flag changes during execution. |
| `custom_color`, `custom_text_color` | Per-node overrides for header background and text colour. |
| `overlay_button_position` | Gear-overlay corner: `"off"`, `"top_left"`, `"top_right"`, `"bottom_left"`, `"bottom_right"`. Empty ≡ off. Round-trips through QtNodes copy/paste/undo JSON as well. |
| `parameters` | Map of `name → { "type": …, "value": … }`. `type` is `int`, `float`, `float64`, `bool`, `string`, `text`, `enum`, `color`, `list`, `trigger` or `decimal`, and `value` uses the JSON type that matches it (string, number, bool, array). An `enum` also stores the entry's `label` and `id`, which find it again when the plugin's list has changed. Decimal parameters are always serialised as **strings** (e.g. `"123.45"`) to avoid float round-trip precision loss. |
| `selected_preset` | Name of the preset last applied to the node, one of its plugin's entries in `parameter_presets`. |

## Connection fields

| Field | Description |
|-------|-------------|
| `id` | Connection identifier. Waypoints are keyed by the endpoints, not by it. |
| `source_node`, `source_port` | Source endpoint. `source_port` is the 0-based output index on the source node. |
| `sink_node`, `sink_port` | Sink endpoint. Same convention. |
| `is_control` | `true` for a control connection, which feeds a parameter and does not count towards the execution order. Written only when true. |

The editor checks schema compatibility (`SpcSchema`) while a connection is being drawn and refuses a mismatch: the line turns red and a tooltip gives the reason. The engine checks again when it builds the pipeline, and does not start one with a mismatch.

## Loading and the engine

Loading populates the pipeline graph from the JSON; the engine then builds a flattened, scheduled execution graph from it.

When the GUI loads a project it also rebuilds the Visualization layouts, restores connection waypoints into the `ConnectionWaypointStore`, and re-establishes preview subscriptions. The CLI runner skips preview state and draws only the layouts it streams.

Duplicate connections — same `(source_node, source_port, sink_node, sink_port, is_control)` tuple — are silently dropped on load. Legacy files saved before `connect_with_id` started enforcing dedup can contain them, and they would otherwise create orphan SpscQueues that stall the engine. The loader counts the drops; the GUI logs a warning, shows a status-bar nudge, and marks the project dirty so the next save persists the cleaned-up file.

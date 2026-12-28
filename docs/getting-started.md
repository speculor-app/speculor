# Getting started

A short walkthrough for building a first pipeline once Speculor is installed and running. See [features.md](features.md) for the full UI reference.

## Launch the app

```bash
./speculor_app                     # Linux (from the extracted release dir)
speculor_app.exe                   # Windows
```

The main window opens in **Pipeline Configuration** view (`Ctrl+1`), one of three top-level views — **Pipeline** (`Ctrl+1`), **Visualization** (`Ctrl+2`), and **Recordings** (`Ctrl+3`). Three docks frame the central node-graph canvas:

- **Modules** (left) — categorised list of every plugin discovered in the `plugins/` directory next to the app binary. Drag entries onto the canvas, or right-click the canvas to add nodes.
- **Node Properties** (right) — auto-generated parameter editor for the currently selected node.
- **Bottom dock area** — Preview, Data Inspector, Log, Events, and Profiler tabs (toggle via **View → Pipeline**).

If the Modules list is empty, your install is missing the plugin bundle archives. Extract the `speculor-bundle-*.zip` / `.tar.xz` files from the same release at the install root and restart the app.

## Build a minimal pipeline

The smallest useful pipeline is a synthetic source feeding a recorder:

1. From the Modules panel, drag **Pattern Source** (under *Sources / Video*) onto the canvas.
2. Drag **Video Recorder** (under *Output / Recording*) below it.
3. Click and drag from the Pattern Source's output port to the Video Recorder's **Image** input port. The line turns green over a port whose type matches.
4. Select the Video Recorder, set **Save Path** in Node Properties and turn on **Record**. While **Record** is off, nothing is written.
5. Press **F5** (or the play button on the transport bar) to start the pipeline.
6. Press **F5** again to stop, which finishes the recorded file. It is in a dated folder under **Save Path** and **Folder Name**.

To see the source visually, choose the Pattern Source in the **Node** list at the top of the Preview dock. Frames render in real time.

## Save your work

**File → Save Project** (`Ctrl+S`) writes a `.speculor` JSON file containing the graph, parameters, visualization layouts, connection waypoints, and per-node display options. **File → Open Project…** (`Ctrl+O`) restores it. See [project-format.md](project-format.md) for the schema.

Speculor also auto-restores the last open project on startup (deferred until the main window is shown so the viewport is laid out correctly).

## Build a dashboard

Switch to **Visualization** view (`Ctrl+2`). The canvas is a free-form layout for **gadgets**: video displays, plots, indicators, controls (buttons, sliders, comboboxes), and utility widgets.

1. Right-click the canvas → **Add Video**. Bind it to a node + output port via its properties panel.
2. Add a **Numeric** gadget. In its properties, bind it to a numeric parameter on any node and set its **Display Mode** to Slider — the slider drives the parameter live.
3. Drag, resize, and re-layer gadgets in edit mode. Switch to view mode (the toggle at the left end of the toolbar) to interact without accidentally moving them.
4. Manage multiple named layouts from the Visualization toolbar — useful for swapping between an "operator" view and a "diagnostic" view of the same pipeline.

**F11** enters fullscreen presentation mode (gadget handles hidden, gadgets remain interactive). The Visualization view can also broadcast over MJPEG (port / quality / FPS / resolution configurable from the toolbar settings dialog) so a browser or other consumer can pick up the canvas as a live video stream.

## Record and review a run

Switch to **Recordings** view (`Ctrl+3`) — the home for captured sessions.

1. Back in the Pipeline view, arm the **● Record** button on the transport bar and press **F5**. Speculor captures what the pipeline's sources produce, with its events and parameter changes, into a session folder; the **Full** capture mode adds every other node's output.
2. Stop the run and switch to `Ctrl+3`. The session appears as a card with a poster frame, the pipeline summary, and an event timeline.
3. **Open** it to scrub the recording on a timeline, or — for a sources-mode recording — to re-run the whole pipeline from the recording as if the cameras were live.

Recording and replay require a **Personal** licence or higher and are experimental. See [recording.md](recording.md) for session layout, pre-record ("save the incident"), events, and export.

## Edit operations

Both views share a view-aware Edit menu — undo / redo / cut / copy / paste / duplicate / delete dispatch to whichever view is active and stay disabled while they don't apply.

| Shortcut | Action |
|----------|--------|
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo (per-view stack) |
| `Ctrl+X` / `Ctrl+C` / `Ctrl+V` | Cut / Copy / Paste |
| `Ctrl+D` | Duplicate selection |
| `Del` | Delete selection |
| `Ctrl+G` | Group selected nodes (Pipeline view) |
| `F5` | Toggle pipeline play / stop |
| `Ctrl+1` / `Ctrl+2` / `Ctrl+3` | Switch between Pipeline, Visualization, and Recordings views. In 0.33.0 and earlier these do nothing: use the toolbar or the Windows menu |
| `F11` | Fullscreen Visualization view |
| `Ctrl+,` | Open Preferences |

While the pipeline is running, mutating actions (cut/paste/duplicate/delete and undo/redo) are disabled in the Pipeline view — the engine runs against a snapshot of the graph and in-place edits would desync it. Stop the pipeline to edit it.

## Where to next

- [features.md](features.md) — UI reference: panels, tools, recipes, node groups, plugin config panel, azimuth finder.
- [plugins.md](plugins.md) — the plugin catalog: what each plugin does and which bundle ships it.
- [recording.md](recording.md) — recording and replaying sessions, and the Recordings view (Personal tier).
- [preferences.md](preferences.md) — every setting the Preferences dialog touches.
- [cli.md](cli.md) — running pipelines headless from a `.speculor` file.
- [project-format.md](project-format.md) — `.speculor` JSON schema.
- [dds.md](dds.md) — connecting multiple Speculor instances over Fast DDS (Personal tier).
- [sapient.md](sapient.md) — SAPIENT sensor interoperability (Pro tier).
- [licensing.md](licensing.md) — licence tiers, signing in, and offline behaviour.
- [troubleshooting.md](troubleshooting.md) — when something doesn't work.

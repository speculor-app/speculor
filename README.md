# Speculor

**A real-time sensor and signal-processing engine.** Speculor connects any device that produces data — cameras, microphones, SDR radios, GPS receivers, ADS-B feeds, weather stations, smart-home devices, databases — and routes it through low-latency processing pipelines assembled from dynamically loaded plugin nodes. The engine runs each node on its own thread, moves typed packets between them over bounded single-producer queues, and keeps GPU work GPU-resident across multi-stage Vulkan pipelines.

The engine is headless. Frontends ride on top of it: **`speculor_app`** — the Qt6 pipeline builder you'll see in the screenshots — is one of them; **`speculor_cli`** — the headless runner for servers and CI — is another; more are on the roadmap.

![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-lightgrey)
![License](https://img.shields.io/badge/License-Proprietary-blue)

## What it is

Speculor is a modular data-processing engine. Every block in a pipeline is a **plugin** — a dynamically loaded `.dll` / `.so` / `.dylib` that crosses a stable C ABI. The engine is the schedule, transport, and lifecycle layer; plugins do the actual work. Frontends (the Qt6 pipeline builder, the headless CLI runner, and future ones) embed the engine and feed it a graph. The engine multithreads the nodes, and data moves between them through a transport picked for the data type:

- **Video frames** travel through reference-counted shared pools — no allocations on the hot path, zero-copy when the consumer doesn't mutate.
- **Tables** (detections, tracks, I/Q batches, sensor records) carry a typed schema so the engine validates port compatibility before the pipeline starts and routes whole batches without per-element overhead.
- **Signals** (audio, SDR samples, high-rate sensor streams) have no edge queue and do not drive the consumer: the engine keeps a copy of each block for every input that consumes it, and the consumer takes the blocks when it runs, so nothing of the consumer runs on the producer's thread. A lock-free SPSC ring buffer is there for a plugin that hands samples to a thread of its own.
- **GPU frames** stay GPU-resident across chains of GPU-capable plugins. The engine fuses connected GPU nodes on the same Vulkan profile into a single `vkQueueSubmit2` per frame and inserts the barriers between plugins itself — N driver round-trips collapse to 1.
- **Control & parameter feedback** flows back through a dedicated connection class, so a downstream node can drive an upstream node's parameters live (e.g. a tracker steering a PTZ camera, or a classifier retuning a radio).

The same `.speculor` project runs under any frontend — graph, parameters, dashboard layouts, and MJPEG streams all carry over. Build and tune interactively in `speculor_app`; deploy on a server with `speculor_cli`.

## Why this design

- **Heterogeneous sensors, one graph.** An ADS-B feed at 1 Hz, a camera at 30 Hz, and an SDR at 2 MHz can converge on the same fusion node. Each connection picks the transport that fits its data, so rates don't fight each other.
- **Predictable latency.** Per-node threads, SPSC queues, and pre-allocated frame / table pools mean a frame doesn't wait on a heap allocation, and a queue's lock is only ever shared by its one producer and one consumer. The graph *is* the schedule.
- **GPU when it pays off.** Vulkan compute is opt-in per plugin. When multiple GPU nodes share a profile, the engine coalesces their submits so the win compounds across the chain instead of being eaten by per-plugin driver overhead. Mid-run `DEVICE_LOST` recovers automatically.
- **Pluggable extensibility.** Drop a new `.dll` / `.so` into the plugin folder and it appears in the Modules panel at the next launch — no host recompile, no rebuild.
- **Crash-resistant.** Every `process()` and `record_gpu` runs under an SEH (Windows) / signal-handler (POSIX) guard. A misbehaving plugin gets stack-traced, restarted, and after N retries cascade-disables itself — the rest of the pipeline keeps running.

## What ships in the plugin catalog

| Domain                  | Examples                                                                                              |
|-------------------------|-------------------------------------------------------------------------------------------------------|
| **Video sources**       | FFmpeg / RTSP cameras, V4L2, QHY astronomical cameras, still images, pattern generators               |
| **Audio**               | System input/output, mixer, frequency filtering, noise reduction, oscilloscope, audio spectrum        |
| **SDR**                 | RTL-SDR, WinRadio G3x / G39, I/Q demod, radio tuner, direction finder, signal classifier              |
| **ADS-B**               | dump1090 source, SBS source, decoder, MLAT client, filter, statistics, aircraft enricher, replay      |
| **Passive radar**       | KrakenSDR source, array calibrator, range-Doppler, tracker, map                                       |
| **GPS & telemetry**     | NMEA sources, static GPS, system stats, weather feeds, Home Assistant bridge                          |
| **Motion analysis**     | MOG2 / SubSense / ViBe / WMV background subtraction, optical flow, SORT tracker                       |
| **Detection & fusion**  | YOLO / RF-DETR detectors, detection zones, object classifier, track merger, geolocation               |
| **Astronomy**           | Live stacking, field derotation, dark / bias / flat calibration, FITS and TIFF output                 |
| **Mounts**              | Celestron, Sky-Watcher and ZWO AM mounts, ONVIF and Wisenet PTZ cameras, mount HUD                    |
| **Image filters**       | GPU-accelerated colour conversion, scaling, masking, blending                                         |
| **Renderers & overlays**| HUD overlays, weather display, stats monitor                                                          |
| **Databases**           | PostgreSQL / MongoDB / SQLite — lookup, query, write                                                  |
| **Automation**          | Logic gates, control nodes, alert triggers                                                            |
| **Scripting**           | Embedded Python script node                                                                           |
| **Output**              | Video recording, MJPEG streaming over HTTP, H.264 streaming over RTSP                                 |

Full per-plugin listing and which bundle ships each one: [docs/plugins.md](docs/plugins.md).

## At a glance

- Visual node-graph editor with port-type validation, undo/redo, multi-instance plugins, node groups, reusable recipes, and per-node customisation.
- Auto-generated parameter UI for every plugin.
- Free-form visualization canvas with display, control, indicator, and utility **gadgets** — video, plots, histograms, maps, timelines, heatmaps, gauges, LEDs, sliders, XY pads. Multiple named layouts per project. F11 presentation mode.
- Built-in MJPEG broadcaster per layout — multiple layouts stream simultaneously on different ports.
- Live monitoring: preview dock, profiler, data inspector, severity-filtered log, per-node FPS / latency on the graph itself.
- Plugin health watchdog: hang detection, automatic restart with retry budget, cascade-disable on persistent failure, mid-run Vulkan device recovery.
- Tooling: Mask Editor, Zone Editor, Camera Azimuth Finder, Sensor Analyzer, Session Replay, Pipeline Validator.

## Install

Releases for Windows (x64) and Linux (x64 and ARM64) are on the [Releases page](https://github.com/speculor-app/speculor/releases). Each release ships:

- **`speculor-<version>-<platform>-full.{zip,tar.xz}`** — the app with every plugin bundle. Extract anywhere and run `speculor_app`.
- **`speculor-<version>-<platform>.{zip,tar.xz}`** — the app + UI + Qt + SDK + shared runtime DLLs, without plugins. Extract anywhere and run `speculor_app`.
- **`speculor-bundle-<name>-<version>-<platform>.{zip,tar.xz}`** (one per plugin domain) — extract at the same install root to add capability bundles (adsb, astro, sdr, audio, video-sources, image-filters, motion-analysis, detection, output, automation, scripting, …). The host app discovers them automatically. See [docs/plugins.md](docs/plugins.md) for what's in each bundle.

### Windows

Extract the `.zip`, double-click `speculor_app.exe`. SmartScreen may warn on first launch (the release isn't code-signed yet); click **More info → Run anyway**.

### Linux

```bash
tar -xJf speculor-<version>-linux-x64-full.tar.xz
cd speculor
./speculor_app
```

## Signing in

The licence comes with your Speculor account. On first launch you sign in, or create an account, which comes with a free Community licence; the machine then downloads a signed licence file. A Community file never expires, so the app keeps running offline. A paid file is refreshed whenever the app is online; offline it lasts its month plus a 14-day grace, after which the app runs as Community until it can renew.

Your licence **tier** decides what's unlocked — the headless CLI runner, MJPEG streaming, session recording & replay (Personal), DDS interoperability (Personal), and SAPIENT (Pro). See [docs/licensing.md](docs/licensing.md).

## Basic usage

Once the GUI is open in **Pipeline Configuration** view (`Ctrl+1`):

1. Drag a plugin from the **Modules** panel onto the canvas (or right-click the canvas).
2. Drag between ports to connect nodes — port type validation is live.
3. Select a node to edit its parameters in the **Node Properties** panel.
4. Press **F5** to start / stop the pipeline.
5. Switch to **Visualization** view (`Ctrl+2`) to assemble a dashboard.
6. Browse and replay captured sessions in the **Recordings** view (`Ctrl+3`).
7. **File → Save Project** writes a `.speculor` JSON file.

Replay headless from a saved project:

```bash
./speculor_cli my_pipeline.speculor ./plugins
```

See [docs/getting-started.md](docs/getting-started.md) for a longer walkthrough.

## Documentation

| Topic | Document |
|-------|----------|
| First-pipeline tutorial | [docs/getting-started.md](docs/getting-started.md) |
| Application UI reference | [docs/features.md](docs/features.md) |
| Plugin catalog and bundles | [docs/plugins.md](docs/plugins.md) |
| Passive radar | [docs/passive-radar.md](docs/passive-radar.md) |
| Mounts and cued optical tracking | [docs/mounts.md](docs/mounts.md) |
| Headless CLI runner | [docs/cli.md](docs/cli.md) |
| Preferences | [docs/preferences.md](docs/preferences.md) |
| Session recording & replay | [docs/recording.md](docs/recording.md) |
| DDS interoperability (Speculor ↔ Speculor) | [docs/dds.md](docs/dds.md) |
| SAPIENT interoperability | [docs/sapient.md](docs/sapient.md) |
| Licence tiers and activation | [docs/licensing.md](docs/licensing.md) |
| Troubleshooting | [docs/troubleshooting.md](docs/troubleshooting.md) |
| `.speculor` project file format | [docs/project-format.md](docs/project-format.md) |

## Support

Bug reports and feature requests: open an issue on this repo's [issue tracker](https://github.com/speculor-app/speculor/issues).

## License

Speculor is proprietary software. Copyright © 2026 Fabio Barros. All rights reserved. See [`LICENSE`](LICENSE) for the full End User License Agreement.

Speculor incorporates third-party software under their own license terms — attribution and license texts are reproduced in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Most bundled components are LGPL or permissive; the exceptions, among them GPL parts of the open-source plugins and vendors' device libraries, are listed there. Speculor's FFmpeg build is LGPL-only (no `--enable-gpl`, no `libx264`/`libx265`).

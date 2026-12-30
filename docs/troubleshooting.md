# Troubleshooting

Common startup and runtime issues. For a first-pipeline walkthrough see [getting-started.md](getting-started.md).

## Runtime

### The Modules panel is empty

The app discovers plugins in the `plugins/` directory next to the app binary. An empty Modules list means no plugin bundles are installed.

Extract the `speculor-bundle-*.zip` / `.tar.xz` files from the same release at the install root — they drop plugins under `plugins/<bundle-name>/` and any vendor libraries beside them, and the app picks both up automatically on the next launch. See [plugins.md](plugins.md) for which bundle carries which plugin.

If only *some* plugins are missing, check the tier on **Help → Account…**: plugins declare a minimum licence tier and any plugin above the active tier is skipped during the scan and never appears in the browser. See [licensing.md](licensing.md).

### A plugin disappeared after upgrading the app

Plugin bundles are versioned with the release they ship in. Upgrading the app without re-extracting the bundles leaves older plugin binaries under a newer app. Re-download and extract the bundles from the same release as the app.

### RTL-SDR: device list shows no devices

The RTL-SDR plugin loads the `rtlsdr` library at runtime. If it's missing, the device list shows `(no devices found)`. Install it:

- **Windows** — `rtlsdr.dll` ships in the `oss` bundle, under `plugins/oss/vendor/`. If it is gone, extract the bundle again.
- **Linux** — `apt install librtlsdr-dev` (or your distro's equivalent).

### ADS-B Display shows no airspace or airports

The airspace polygon and airport marker layers are optional reference data. Without them the plugin runs normally — aircraft, trails, filters, MLAT indicators and tooltips all work — and those two layers simply render empty.

### No GPU is found: `vulkan-1.dll` or `libvulkan.so.1` is missing

`speculor_app` and `speculor_cli` start without the Vulkan loader library, but then no GPU is used: most GPU plugins fall back to the CPU, and those that need a GPU do not run. The archives do not carry the loader. Versions up to 0.33.0 do not start without it.

- **Windows** — it comes with the graphics driver: install the current one from NVIDIA, AMD or Intel. On a machine without a GPU, such as a virtual machine, install the [Vulkan Runtime](https://vulkan.lunarg.com/sdk/home).
- **Linux** — `apt install libvulkan1` (or your distro's equivalent).

### Vulkan: GPU plugins fall back to CPU

Speculor needs **Vulkan API 1.3+** (for Vulkan Video decode). On AMD hybrid laptops, an implicit Vulkan layer registered in the system can clamp the reported API version to 1.1 and break Vulkan initialization.

**Symptoms**: log contains `Vulkan: initialization failed at startup`; GPU-capable plugins fall back to CPU; `vulkaninfo` reports `vkEnumeratePhysicalDevices failed with INCOMPLETE` and warns that an implicit layer uses an older API version than requested.

**Fix from the GUI**: **Edit → Preferences… → GPU**. Keep "Disable AMD Switchable Graphics Vulkan layer" checked (default). Optionally pick a specific GPU adapter from the dropdown. Changes apply after restart.

**Fix from the environment** (CI, headless, CLI):

| Variable | Purpose |
|----------|---------|
| `VK_LOADER_LAYERS_DISABLE=VK_LAYER_AMD_switchable_graphics,…` | Disables the offending implicit layers before `vkCreateInstance`. Comma-separated. Requires Vulkan loader 1.3.234+, which comes with the graphics driver on Windows and from the distribution on Linux. |

`speculor_app` and `speculor_cli` both set this variable themselves from `preferences/gpu/*`, replacing a value of your own, so the fix in Preferences covers the CLI on the same machine too. Set it by hand for a CLI run with `--no-preferences` — see [preferences.md](preferences.md#environment-overrides).

### `This build of Speculor needs a processor with AVX2`

The x86-64 release binaries need a processor with AVX2: Intel Haswell (2013), AMD Excavator (2015), or later. On an older one, `speculor_app` and `speculor_cli` print this message with the features the processor lacks and exit with code `4` before anything else runs, so there is no app log. On Windows the app shows it in a message box.

**Confirm**: on Linux, `grep -m1 -o -E 'avx2|avx|sse4_2' /proc/cpuinfo | sort -u` shows which SIMD levels the processor actually has; `avx2` must be among them.

### Where do logs go?

Both `speculor_app` and `speculor_cli` write to a `logs/` directory next to the executable:

- `logs/speculor.log` — the current GUI log.
- `logs/speculor_cli.log` — the current CLI log.

These two names always point at the live file, so anything that references them keeps working. Older logs sit beside them as dated archives, `speculor-2026-08-23.log`, named for the day that run was started.

The daily rotation happens **only when a run starts**. If the live file was opened on an earlier day, it is renamed to its date and a fresh one is opened; if it was opened today, the new run appends to it, marked by a `=== Log session started ... ===` banner. A run that crosses midnight therefore keeps writing to the file it opened; only the size limit below splits a live session.

Two limits keep the directory bounded:

- **Retention** — archives older than **7 days** are deleted when a run starts, and when a setting on Preferences → Logging changes. `speculor.log` itself is never a deletion candidate.
- **Size** — when the live file passes **256 MB**, it is archived as `speculor-YYYY-MM-DD.log` (or `.1.log`, `.2.log` if that name is taken) and a fresh `speculor.log` is opened, carrying a `=== continued from ... ===` line. This is what stops a long-running headless process, which may never restart to trigger the daily rotation, from filling the disk.

Repeated messages are rate-limited: after 5 identical entries from the same source within 10 seconds, further copies are suppressed and reported once the window closes as `suppressed N identical messages in 10 s: <message>`. A flapping node would otherwise crowd out everything else.

**Help → Open Log Folder** opens the directory. The GUI also surfaces live entries in the **Log** dock (View → Pipeline → Log). The CLI is quiet on stdout/stderr by default; pass `--log-stderr` to mirror entries to stderr — see [cli.md](cli.md#logs).

### Pipeline appears hung

The engine ships a watchdog that detects hung or crashed plugins and restarts them automatically. Defaults:

- Hang timeout: 10 s for processing nodes, 30 s for source / GPU nodes.
- Max restarts: 3 (then the node is disabled and downstream nodes are cascade-disabled).
- A node running on the GPU gets one more chance first: at the limit it moves to its CPU path, logs that it moved off the GPU, and gets another 3 restarts there. It stays on the CPU until the pipeline is next started.
- Restart cooldown: 5 s.

Tune all of these under **Edit → Preferences… → Reliability**. See [preferences.md → reliability](preferences.md#reliability--node-watchdog) for the keys.

A node disabled by the watchdog runs again when the pipeline is next started: press Stop, then Play.

### `crash_guard` stack traces show no function names

The engine wraps each plugin's `process()` call in an SEH (Windows) / signal-handler (POSIX) guard that catches crashes and prints up to 32 frames. The output format is `module!function+0xOFF [file:line]` on Windows and `module(function+0xOFF) [address]` on Linux.

Release builds ship without debug info, so a frame in Speculor's own code shows only its module and the offset in it, such as `speculor_core+0x1A2B3`. Capture the full log and include it with your report; the frames are resolved to `module!function [file:line]` against the matching release build's symbols.

### Shutdown hangs past a few seconds

`speculor_app` arms an exit watchdog when the Qt event loop returns: if cleanup doesn't finish within 3 s, the process force-exits. The grace period is **Exit grace period** under **Edit → Preferences… → Reliability**, from `0` to `30000` ms.

If the watchdog fires, the log records `exit watchdog fired — process did not terminate cleanly`.

### Recording controls are greyed out

Recording & replay are **experimental** and require a **Personal** licence or higher in their entirety — the transport Record button, the Recordings view, Tools → Session Replay, the Preferences → Recording page, and the CLI's `--record` / `--replay` / `--replay-dump` / `--export` modes. Check the tier on **Help → Account…**. See [recording.md](recording.md) and [licensing.md](licensing.md).

### DDS: instances don't discover each other

Instances must share the same `domain` (and `partition`, if set). Multicast-blocked networks need `initial_peers` or a `discovery_server`. DDS is **Personal**-tier gated — below that the settings page and per-port exposure are disabled. See [dds.md → troubleshooting](dds.md#troubleshooting).

### SAPIENT connection drops or no detections (Pro tier)

Open the **SAPIENT Console** (Tools → Extensions) and the **Log** dock for the connection state. The most common causes are firewalling, a mutual-TLS CA mismatch, a pipeline with no `geolocation` stage after the tracker, and running below the Pro tier. See [sapient.md → troubleshooting](sapient.md#troubleshooting).

# `speculor_cli` — headless runner

`speculor_cli` runs a saved `.speculor` project without the Qt GUI. Useful for batch processing, server deployments, regression testing, and CI. It ships in the same release archive as the GUI; the binary sits alongside `speculor_app` in the extracted install directory.

## Usage

```
speculor_cli <project.speculor> [plugin_dir] [options]
```

| Argument / option | Default | Description |
|-------------------|---------|-------------|
| `project.speculor` | required | Path to a project file. Same format as the GUI saves — see [project-format.md](project-format.md). |
| `plugin_dir`      | `<exe_dir>/plugins` | Directory scanned for `.so` / `.dll` / `.dylib` plugins: the directory itself and its direct subfolders (one per bundle), `vendor/` left out. |
| `--no-stream`     | off | Run engine only — skip binding any MJPEG ports even when layouts are flagged `stream.enabled`. |
| `--stream-only=<layout-name>` | (all enabled) | Repeatable. Restrict streaming to the named layouts. |
| `--log-stderr`    | off | Mirror log entries to stderr in addition to the log file. By default the CLI is silent on stderr (one startup banner aside) so stdout stays clean for redirection / piping. |
| `--pipeline-depth=<N>` | (preference) | GPU coalesced-subgraph frames kept in flight, `1` to `3`; anything else is a usage error (exit `64`). Overrides Preferences → Performance → "GPU pipeline depth". |
| `--pool-frames=<N>` | (preference) | Frame pool slots per producing node output, `4` to `64`; anything else is a usage error (exit `64`). Frame pools are shared per `(width, height, format)` across **all** nodes and chains, and a pool's ceiling is `N` times the outputs producing its geometry, so many same-resolution chains get room without raising this. A pool starts at 4 slots and grows only when every slot is in use, so memory follows what the chains really hold. Overrides Preferences → Performance. |
| `--pool-budget-mb=<N>` | (preference) | Cap pool RAM per geometry; the pool depth is derived from it and the frame size. `0` = unlimited. Overrides Preferences → Performance. |
| `--no-preferences` | off | Ignore the shared settings store entirely and run on built-in defaults — for reproducible CI runs that must not inherit local configuration. That covers engine, GPU, log, recording and Time Sync preferences; an interoperability extension runs only from the INI its `--<id>-config` flag names; and no phone-session ingest starts, since pairing is kept in the store. Command-line flags still apply. See [Configuration](#configuration). |
| `--run-seconds=<N>` | off | Auto-stop cleanly after `N` seconds, a whole number of 1 or more; anything else is a usage error (exit `64`). Also sets the length of each run in `--cycles` mode (default 5 s there). |
| `--stats[=<sec>]` | off | Log per-node engine counters every `<sec>` seconds (default `2`) and once more at shutdown: output FPS, process and end-to-end latency (avg/min/max), frame age, frames, drops, CPU %, GPU % and GPU memory. |
| `--cycles=<N>` | off | In-process stress loop: build → start → run → stop the engine `N` times in one process. |
| `--switch=<project>` | off | With `--cycles`: run this second project on every other cycle, so the loop alternates between the two. |
| `-h`, `--help` | — | Print the options and exit. |
| `--license-file=<path>` | (cached file) | Use a licence file from an explicit path instead of the cached one. See [licensing.md](licensing.md#cli-usage). |
| `--offline-request` | — | For a machine with no internet: write its request (to `--out=<file>`), to exchange in the portal for a licence file. See [licensing.md](licensing.md#a-machine-with-no-internet). |
| `--license-import=<file>` | — | Check a licence file brought by hand on this machine and install it. |
| `--offline-release` | — | Delete this machine's offline licence file and write the receipt (to `--out=<file>`) the portal takes to free its seat early. |
| `--sign-in` | — | Sign this machine in to your Speculor account (an address and a short code to approve in any browser), activate it with the account's licence, write the signed licence file, and exit. Optionally with `--machine-name=<name>`. See [licensing.md](licensing.md#cli-usage). |

### Recording & replay

Experimental, and gated to a **Personal** licence or higher in their entirety, `--verify` alone excepted — see [recording.md](recording.md).

| Option | Default | Description |
|--------|---------|-------------|
| `--record[=<dir>]` | off | Record the whole pipeline to a session folder under `<dir>/<timestamp>/`. Destination: `<dir>` if given, else the folder set in Preferences → Recording, else `recordings/session` relative to the working directory. Captures compressed video per source node, plus tables/scalars/records/control/signals/parameter writes/events/health as structured traffic. Long runs segment automatically; if the disk can't keep up, the loss window is recorded as a gap rather than stalling the pipeline. |
| `--record-frames=all` | (preference) | With `--record`: capture **every** node's frame outputs (intermediate stages), not just sources. Forces Preferences → Recording → Capture mode = **Full** for this run. |
| `--record-standby=<sec>` | (preference) | Pre-record standby (implies `--record`): the last `<sec>` seconds ring in RAM and nothing hits disk until the incident trigger fires — then past + live are recorded. An untriggered session is discarded on stop. Overrides the pre-roll window set in Preferences → Recording, which a headless run uses only with `--record-trigger-after`: a plain `--record` records from the start. |
| `--record-trigger-after=<s>` | — | Fire the incident trigger `<s>` seconds into the run, for `--record-standby` or the pre-roll set in Preferences → Recording. |
| `--mark=<sec>[-<sec>]:<label>[@<lat>,<lon>]` | — | With `--record`: inject a manual **event** at `<sec>` into the run (a `<start>-<end>` range makes an interval); repeatable. An optional `@<lat>,<lon>` suffix attaches a geo point. |
| `--replay=<session-dir>` | — | **Reinjection replay**: rebuild the pipeline from the session's embedded graph and *run* it, with the recorded source nodes replay-driven — their plugins never start; the engine feeds them decoded video plus recorded data at recorded pace, and everything downstream recomputes live. No project argument (an optional positional arg is the plugin dir). The run stops when the recording ends, and no layout streams unless `--stream-only` names it. Interoperability extensions (SAPIENT/DDS) are disabled so a replayed incident can't re-publish to live peers. Combine with `--record` to capture the recomputed run. |
| `--replay-speed=<x>` | `1.0` | Replay pacing multiplier for `--replay` (0.05–50; e.g. `4` replays a 20 s session in 5 s). |
| `--replay-set=<n>.<p>=<v>` | — | With `--replay`: override node `<n>`'s parameter `<p>` to `<v>` before the run starts (repeatable, applied after the session's saved params). The what-if knob — same recorded input, new settings. |
| `--replay-dump=<session-dir>` | — | Open a recorded session read-only, print its channels plus sampled values across the timeline, then exit. No project or plugins needed. |
| `--export=<session-dir>` | — | Extract a session segment to standard files and exit: video **remuxed without re-encode** to MP4 (H.264/HEVC) or MKV (other codecs), one file per camera and a further one from where its codec, or the format or size of its FFV1 pictures, changed (`node-7.mkv`, `node-7-part1.mkv`), tables to CSV, everything else to JSONL. Range: `--export-from=<sec>` / `--export-to=<sec>`; output dir: `--export-out=<dir>` (default `<session-dir>/export`). No project or plugins needed. |
| `--verify=<session>` | — | Check a sealed session, given as its folder or its `.spcsession` bundle, against the seal made when it was recorded: every file's hash, the signature, the kind of key that signed, the timestamp and the signer. Prints every finding and exits with a code of its own (see [Exit codes](#exit-codes)). No plugins or licence needed, and it takes no project path. |
| `--online` | off | With `--verify`: also ask Speculor whether the signing key is still endorsed. |

Example:

```bash
./speculor_cli my_pipeline.speculor ./plugins
```

The CLI loads plugins from the directory, builds the pipeline, starts the engine, and (unless `--no-stream`) brings up one MJPEG HTTP server per layout marked `stream.enabled` in the project. It runs until interrupted with `Ctrl+C` (`SIGINT`) or `SIGTERM`, until `--run-seconds` has passed, or until a replay reaches the end of its recording. On shutdown it stops every streamer, calls `engine.stop()`, and exits with status 0, or 5 when a recording failed or lost data (see [Exit codes](#exit-codes)).

Record a run, then re-run the recording at 4× with one parameter changed and capture the outcome:

```bash
./speculor_cli my_pipeline.speculor ./plugins --record=/data/sessions --run-seconds=60
./speculor_cli --replay=/data/sessions/20260715101500 ./plugins \
    --replay-speed=4 --replay-set=3.confidence_threshold=0.4 --record
```

## Configuration

`speculor_cli` reads the **same settings store the GUI writes**, so a machine configured once behaves the same however it is launched. Configure it in the GUI's Preferences, then run the CLI on the same box and the pipeline uses those values — no flags, no environment variables.

| Configured in | Applies headlessly |
|---------------|--------------------|
| Preferences → **Reliability** | Watchdog: hang timeouts, auto-restart, max restarts, restart cooldown, poll interval. |
| Preferences → **Performance** | Frame pool size and budget, GPU pipeline depth, GPU submit diagnostics. |
| Preferences → **GPU** | Preferred device (index / UUID), disabled Vulkan loader layers, validation layers, GPU video decoding, submit fusing. A node assigned to a named GPU profile runs on that profile's device. |
| Preferences → **Recording** | Destination folder, capture mode, pre-roll (with `--record-trigger-after`), part / spool / min-free / budget sizes, data compression, raw codec. |
| Preferences → **Logging** | Log archive retention, live-file size cap, repeat suppression. |
| Preferences → **Time Sync** | Clock source, NTP server, manual offset, estimated-error floor. |
| Preferences → **Extensions** | SAPIENT and DDS configuration. |

Precedence is **command line > preference > built-in default**. Every flag in the tables above overrides the corresponding preference for that run only; nothing is written back.

Interface settings (UI scale, zoom-fit, node stats refresh, canvas renderer and frame rate) are GUI-only — they have no headless meaning.

**Reproducible runs.** Pass `--no-preferences` to ignore the store completely and start from built-in defaults. Use it in CI, where inheriting whatever a developer last configured would make runs non-reproducible. Flags still apply, so a CI job can pin exactly the values it wants:

```bash
./speculor_cli my_pipeline.speculor ./plugins \
    --no-preferences --pool-frames=32 --run-seconds=60
```

> The store is per-machine, not per-project. Values that belong to a pipeline — node parameters, stream ports, layouts — live in the `.speculor` file and travel with it.

## Streaming

Stream config (port / JPEG quality / max FPS / output resolution / enabled) lives **per layout** inside the `.speculor` project file. Configure each layout's stream from the GUI (right-click the layout selector in the Visualization view → **Stream settings…**, plus the **Streaming enabled** toggle), save the project, then run `speculor_cli` against it — the same servers come up without the GUI.

Multiple layouts can stream simultaneously, each on its own port. If a port is already in use the streamer for that layout logs the error and the engine continues running the rest of the project.

On Linux, headless rendering uses Qt's **offscreen QPA platform** (unless `QT_QPA_PLATFORM` names another one) — no display server, no window manager, so streaming works over SSH and in containers. On Windows it uses the normal platform and shows no window. The release archive ships everything the offscreen platform needs alongside the binary, except the graphics driver's libraries, which come from the host.

## Exit codes

| Code | Meaning |
|------|---------|
| `0`  | Clean shutdown, after a signal, `--run-seconds` or the end of a replay. |
| `1`  | Project file missing, failed to parse, a required node parameter was left empty, or the engine could not build / start the pipeline. |
| `2`  | Licence check failed — `speculor_cli` needs a **Personal** licence or higher. See [licensing.md](licensing.md#cli-usage). |
| `4`  | This processor is older than the build needs; the message names the missing features. |
| `5`  | The run stopped cleanly, but its recording failed to start, or the saved session is incomplete: it dropped video packets or structured messages (`session.json` says which). When no session folder can be created, the run does not start. A standby recording that was never triggered saved nothing and is not a failure. |
| `64` | A usage error: an unknown option or a value an option does not take. This holds in every mode, so `--verify` never reports a typo as a verdict. |

`--verify` has codes of its own: `0` unchanged, `1` modified or not trusted, `2` not sealed, `3` unreadable.

## Logs

The CLI writes to `<exe_dir>/logs/speculor_cli.log`, in the format:

```
YYYY-MM-DD HH:MM:SS.mmm [LEVEL] source: message
```

`LEVEL` is one of `DEBUG`, `INFO`, `WARN`, `ERROR`. Plugin output (via `SPC_LOG_*` macros) flows through the same sink. The startup banner printed to stderr names the exact file.

`speculor_cli.log` is always the current run. When a run starts and finds a log left from an earlier day, that file is renamed to a dated archive (`speculor_cli-2026-08-23.log`) and archives older than 7 days are deleted; the live file is also archived once it passes 256 MB. Repeated messages are rate-limited. See [troubleshooting.md → Where do logs go?](troubleshooting.md#where-do-logs-go) for the full policy.

By default stdout and stderr are quiet — only a single banner is printed to stderr at startup so interactive users know the process is alive. Pass `--log-stderr` to mirror every log entry to stderr (useful when running under a process supervisor that captures stderr, or for live debugging). A pipeline run never writes to stdout, so `speculor_cli ... > some.pipe` stays clean for piping into other tools; `--replay-dump`, `--export` and `--verify` print their results there.

## Environment variables

| Variable | Purpose |
|----------|---------|
| `VK_LOADER_LAYERS_DISABLE` | Comma-separated list of layers the Vulkan loader disables. The CLI sets it from Preferences → GPU, which drops `VK_LAYER_AMD_switchable_graphics` by default, and so replaces a value of your own; yours counts with `--no-preferences`, or when Preferences disables no layer. See [troubleshooting.md → Vulkan](troubleshooting.md#vulkan-gpu-plugins-fall-back-to-cpu). |

The GUI's **Exit grace period** (Preferences → Reliability) does **not** apply to the CLI — `speculor_cli` exits cleanly via the signal handler and doesn't arm the GUI's exit watchdog.

### Recording storage budgets

Both frontends read these from **Preferences → Recording** — configure them once in the GUI and `speculor_cli` on the same machine uses the same values. See [recording.md](recording.md).

| Setting | Default | Purpose |
|---------|---------|---------|
| Video part size | `1024` MB | Recordings segment (keyframe-aligned) at this size. |
| Data part size | `512` MB | Structured-traffic part size. |
| Memory spool | `64` MB | Recorder memory. Overflow is recorded as a gap rather than stalling the pipeline. |
| Minimum free disk | `2048` MB | Recording pauses while free disk is below this. The loss is recorded as a gap. |
| Session video budget | unlimited | Video a session keeps on disk: the oldest finished video parts are deleted to stay within it. Structured data is never deleted. |
| Data compression | `zstd` | Codec for `traffic.mcap`. A throughput choice before a size one — see [recording.md](recording.md#when-the-recorder-cannot-keep-up). |

These were previously settable through `SPC_RECORD_*` environment variables. They no longer are: a recording knob reachable only through the environment is invisible to the person doing the recording, and these had no UI trace at all.

## Interoperability

The DDS and SAPIENT extensions run headless too, reading the same machine-level configuration the GUI writes:

| Option | Purpose |
|--------|---------|
| `--dds-config=<ini>` | Override the DDS extension's configuration with an ini file. See [dds.md](dds.md#configuration). |
| `--sapient-config=<ini>` | Override the SAPIENT extension's configuration with an ini file. See [sapient.md](sapient.md#configuration). The `SPC_SAPIENT_*` environment variables were removed in 0.23.0. |

Both are disabled automatically during `--replay`, so a replayed incident never re-publishes to live peers.

## GPU acceleration

The CLI supports the same Vulkan-accelerated plugins the GUI does; those whose **GPU Acceleration** parameter (`gpu_enabled`) is on, the default, route through it. When Vulkan isn't available the CLI silently falls back to CPU, same as the GUI. Use `--pipeline-depth=<N>` to set how many frames a coalesced GPU subgraph keeps in flight (default `2`, range `1`–`3`).

## Limitations

- **Preview/Data Inspector/Profiler panels** — GUI-only. The CLI doesn't bring up the bottom-dock panels; their subscriptions don't run.
- **No interactive controls** — control gadgets (button, numeric, combobox, etc.) are drawn in a stream but take no input, and parameter widgets are GUI-only. Anything that would need user input at runtime needs to be baked into the project's stored parameter values.
- **Plugin Config gadgets are skipped headlessly** — that gadget type pulls `app/`-only widget helpers and isn't compiled into the streaming runtime. It simply doesn't appear in CLI-rendered streams; the rest of the layout still streams. Use display alternatives (Label / Gauge / LED) where a value needs to be visible.
- **No mid-run parameter editing** — the CLI has no controls of its own. While it runs, parameters change only through the project's control connections, through a task a SAPIENT peer sends, or through DDS when remote parameter changes are allowed.
- **No pipeline restart on disable change** — supported in the GUI's auto-rebuild path; not wired in the CLI.

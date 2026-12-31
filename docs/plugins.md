# Plugin catalog

Every block in a Speculor pipeline is a **plugin** — a dynamically loaded library that crosses a stable C ABI. The app discovers plugins in the `plugins/` directory next to the app binary and lists them, categorised, in the **Modules** dock.

Plugins ship as **bundles**, one archive per domain. Install only the domains you need — the app picks up whatever is present.

## Installing bundles

Each bundle is a single `speculor-bundle-<name>-<version>-<platform>.zip` (or `.tar.xz`) on the [Releases page](https://github.com/speculor-app/speculor/releases). Extract it **at the Speculor install root** — the same directory as `speculor_app`. It drops plugin libraries under `plugins/<bundle-name>/` and any vendor libraries (RTL-SDR, embedded Python, ONNX Runtime, Postgres/Mongo clients, …) under `plugins/<bundle-name>/vendor/`. The app discovers both automatically; no configuration.

Bundles assume the Speculor app is already installed — it provides the shared runtime (Qt, OpenCV, FFmpeg, libcurl, …), so bundles never duplicate those.

Two notes:

- **Match the bundle version to the app version.** Upgrading the app without re-extracting the bundles leaves older plugin binaries under a newer app.
- **Plugins are licence-tier gated.** Each plugin declares the minimum tier it needs; anything above your active tier is skipped during the scan and stays out of the browser until your licence reaches its tier. See [licensing.md](licensing.md).

Several plugins are GPU-accelerated with Vulkan compute shaders and fall back to CPU when Vulkan is unavailable.

## Bundles at a glance

| Bundle | Plugins | What you get |
|--------|---------|--------------|
| [`adsb`](#adsb) | 14 | ADS-B / Mode S: sources, decode, merging, filtering, enrichment, lifecycle events, camera overlay, feeding. **The map display ships in [`oss`](#oss)** |
| [`audio`](#audio) | 8 | Audio capture/playback, mixing, filtering, noise reduction, scope + spectrum |
| [`sdr`](#sdr) | 16 | SDR receivers, spectrum/waterfall, demod, DAB/DAB+ radio, signal detection & modulation classification |
| [`passive-radar`](#passive-radar) | 5 | Coherent passive radar: KrakenSDR source, array calibration, range-Doppler correlator, tracker, map |
| [`database`](#database) | 9 | SQLite / PostgreSQL / MongoDB — lookup, query, write |
| [`video-sources`](#video-sources) | 4 | Cameras (USB/RTSP/file), stills, test patterns, simulated terrain |
| [`misc-sources`](#misc-sources) | 14 | GPS, weather, Home Assistant, system stats, scalars, DDS + SAPIENT ingest |
| [`image-filters`](#image-filters) | 18 | Resize, morphology, dewarp, homography, masking, stabilization, focus measurement, pre-detector conditioning, track cropping, super-resolution, sync |
| [`data-filters`](#data-filters) | 3 | Field extraction, ground-plane mapping, GPS smoothing |
| [`astro`](#astro) | 8 | Astrophotography: cooled QHY / ZWO cameras, field derotation, live stacking, stretching, full-precision FITS/TIFF output, master dark / bias / flat build + apply |
| [`motion-analysis`](#motion-analysis) | 4 | Background subtraction and optical flow (mostly GPU) |
| [`detection`](#detection) | 24 | Detection, classification, tracking, and multi-sensor fusion |
| [`renderers`](#renderers) | 6 | Overlays and dashboard renderers |
| [`output`](#output) | 6 | Recorders and streaming servers |
| [`automation`](#automation) | 4 | Triggers, logic, scheduling |
| [`mounts`](#mounts) | 9 | Motorised mount + PTZ control, cued optical tracking, gunsight HUD |
| [`scripting`](#scripting) | 1 | Embedded Python script node |
| [`oss`](#oss) | 5 | Open-source plugins (ViBe, SuBSENSE, RTL-SDR, NooElec NESDR, ADS-B Display) |

Counts are the plugins in each distribution bundle for this release. The Linux ARM64 `sdr` bundle lacks the two WinRadio plugins, and only the Linux ARM64 `detection` bundle has the RKNN detector.

## adsb

ADS-B plugins.

> **The map display is in a different bundle.** **ADS-B Display** moved to
> [`oss`](#oss), because its aircraft marker artwork is GPL-3.0 and cannot be
> redistributed under this bundle's licence. A working ADS-B setup therefore needs
> **both** bundles: `adsb` for the sources, decoder and enrichment, and `oss` for
> the map. Airspace and airport reference data moved with it, to
> `plugins/adsb_display/data/`.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **ADS-B Decoder** | ADS-B/Sources | Decodes Mode S / ADS-B messages from 1090 MHz I/Q signal and tracks aircraft |
| **Dump1090 Source** | ADS-B/Sources | Fetches aircraft data from a dump1090/readsb/tar1090 aircraft.json HTTP API |
| **SBS-1 BaseStation Source** | ADS-B/Sources | Receives ADS-B aircraft data from an SBS-1 Kinetic (or compatible) receiver via BaseStation TCP port 30003 format |
| **ADS-B Simulator** | ADS-B/Sources | Generates simulated ADS-B aircraft data for testing map plugins |
| **ADS-B Replay** | ADS-B/Sources | Replays recorded ADS-B data from JSON files produced by Data Recorder. Supports variable-speed playback and looping |
| **ADS-B Merge** | ADS-B/Filters | Joins up to four aircraft tables into one, keyed by ICAO address: 1090 ES plus 978 UAT, a second receiver, or a network feed. Each aircraft's record comes whole from one source, its position from the freshest one, and empty identity fields are filled from the others. Wire the feed with the highest rate to `aircraft_0`, which paces the node |
| **ADS-B Filter** | ADS-B/Filters | Filters aircraft table by altitude, distance, squawk codes, emergency status, military flag, and airborne state. Outputs matching and rejected aircraft as separate tables |
| **ADS-B Statistics** | ADS-B/Filters | Computes aggregate statistics from ADS-B aircraft data: total count, altitude band distribution, unique ICAOs, message rate, emergency/military/ground counts |
| **Aircraft Enricher** | ADS-B/Filters | Enriches aircraft data with registration, type, airline, and route information from adsbdb.com with hexdb.io fallback. Connect between any ADS-B source and display |
| **ADS-B Overlay** | ADS-B/Visualization | Projects ADS-B aircraft positions onto a camera image using bearing/elevation geometry. Click aircraft for info panel |
| **ADS-B Exchange Feeder** | ADS-B/Integration | Feeds raw Mode-S/ADS-B data to ADS-B Exchange in Beast binary format |
| **ADS-B Exchange Stats** | ADS-B/Integration | Posts aircraft statistics to ADS-B Exchange for feeder credit and the globe/anywhere map |
| **MLAT Client** | ADS-B/Integration | Connects to ADS-B Exchange MLAT server, sends timestamped Mode-S messages, receives multilateration positions |
| **ADS-B Events** | ADS-B/Integration | Emits aircraft lifecycle events — first seen, lost, emergency (squawk 7500, 7600 or 7700 among them) — from any aircraft-table source, with a full aircraft snapshot attached to each event |

## audio

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Audio Input** | Signal/Audio/Sources | Captures stereo audio from a system input device |
| **Wave Generator** | Signal/Audio/Sources | Generates audio waveform samples at real-time rate |
| **Audio Output** | Signal/Audio/Output | Plays audio signal through a system output device |
| **Audio Mixer** | Signal/Audio/Filters | Mixes two audio signals with per-channel and master gain control |
| **Frequency Filter** | Signal/Audio/Filters | Biquad cascade frequency filter with lowpass, highpass, bandpass, and notch modes |
| **Noise Reduction** | Signal/Audio/Filters | Reduces noise via noise gate or spectral subtraction |
| **Audio Spectrum** | Signal/Audio/Renderers | Audio frequency spectrum display with stereo L/R split view (20 Hz up to 20 kHz by default, up to 96 kHz where the sample rate allows) |
| **Oscilloscope** | Signal/Audio/Renderers | Renders signal input as an oscilloscope waveform with trigger and measurements |

## sdr

WinRadio receivers use the library that WiNRADiO's driver installs. For RTL-SDR see the [`oss`](#oss) bundle; for KrakenSDR and the coherent passive-radar chain see [`passive-radar`](#passive-radar).

| Plugin | Category | What it does |
|--------|----------|--------------|
| **WinRadio G3xDDC** | Signal/SDR/Sources | Streams I/Q data from WinRadio G31DDC / G33DDC / G35DDCi receivers |
| **WinRadio G39DDCi** | Signal/SDR/Sources | Streams I/Q data from WinRadio G39DDCi (Excalibur Ultra) receivers |
| **SDR Simulator** | Signal/SDR/Sources | Generates synthetic I/Q baseband samples simulating an SDR receiver |
| **SDR Control Panel** | Signal/SDR/Control | Dynamic interactive control panel for any SDR receiver — auto-discovers parameters |
| **SDR Spectrum** | Signal/SDR/Renderers | SDR waterfall display with spectrum plot, persistence, 3D waterfall, and up to five I/Q inputs overlaid as coloured traces |
| **IQ Demodulator** | Signal/SDR/Filters | Demodulates I/Q baseband signal to audio (AM, FM, USB, LSB, CW) |
| **Radio Tuner** | Signal/SDR/Filters | AM/FM broadcast radio tuner with interactive UI, stereo, scanning, and presets |
| **Signal Classifier** | Signal/SDR/Analysis | Analyzes I/Q signal and classifies modulation type (CW, AM, FM, SSB) using spectral features. Detects signals above the noise floor and outputs center frequency, bandwidth, modulation type, and confidence |
| **SDR Direction Finder** | Signal/SDR/Analysis | Estimates direction of arrival (bearing) by comparing phase between two coherent SDR receivers. Requires two SDRs with synchronized clocks (external reference) and known antenna spacing |
| **Signal Detector** | Signal/SDR/Detection | Detects signals in an I/Q stream via Welch-averaged power spectrum and CFAR thresholding. Emits center frequency, bandwidth, power and SNR per emission — a "where in the band" front end for modulation classification |
| **Burst Detector** | Signal/SDR/Detection | Time-domain pulse/burst detector for intermittent signals (ADS-B/Mode S, radar, transponders, ISM bursts) that an averaged-PSD detector misses. Correlates the Mode S preamble to label ADS-B |
| **Modulation Classifier** | Signal/SDR/Detection | Detects emissions in an I/Q stream and classifies each one's modulation (CW/AM/SSB/FM and digital PSK/QAM/FSK/OFDM) from instantaneous statistics and higher-order cumulants |
| **Deep Signal Classifier** | Signal/SDR/Detection | Detects emissions and classifies each one's modulation with a trained CNN (ONNX). High-accuracy path for digital modulations; runs on DirectML/CUDA/CoreML/CPU |
| **Signal Fusion** | Signal/SDR/Detection | Joins the outputs of the classical and deep modulation classifiers and the Burst Detector into one consolidated signal table (frequency-clustered), with both verdicts and an agreement flag per emission |
| **Signal Tracker** | Signal/SDR/Detection | Tracks fused signals across frames into stable, persistent stations: smoothed frequency, voted modulation, and hysteresis so detections stop jumping and flickering |
| **DAB Receiver** | Signal/SDR/Filters | Receives DAB and DAB+ digital radio: ensemble scan, service selection, audio out, plus the dynamic label and MOT slideshow. Favourites and tuning state persist across runs |

## passive-radar

Coherent **passive radar**: illuminate targets with an existing transmitter (an FM or DAB broadcast) and detect their echoes across a coherent multi-channel receiver. The chain is `KrakenSDR → Coherent Array Calibrator → Range-Doppler → Passive Radar Map`. The calibrator lines up the receiver's channels, which the correlator needs, and measures the phases that target *bearing* (direction finding) needs. See [passive-radar.md](passive-radar.md).

This domain is young — the KrakenSDR source is `PREVIEW`, the correlator, calibrator, tracker and map are `EXPERIMENTAL`. **KrakenSDR** is open source, developed in [speculor-plugins-oss](https://github.com/speculor-app/speculor-plugins-oss); the correlator, calibrator, tracker and map are closed source. All five ship in one passive-radar archive, which extracts into `plugins/passive-radar/`.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **KrakenSDR** | Signal/SDR/Passive Radar/Sources | Streams five frequency-coherent I/Q channels from a KrakenSDR (5× R820T2 array sharing one TCXO), one signal port per channel. This is *frequency-coherent* capture — sample and phase alignment are done downstream, by the Coherent Array Calibrator. Open source; loads `librtlsdr` at runtime |
| **Range-Doppler (Passive Radar)** | Signal/SDR/Passive Radar/Filter | The passive-radar correlator: cross-correlates a surveillance channel against a reference channel into a bistatic range-Doppler map plus target detections, with ECA direct-path/clutter cancellation. With ≥2 surveillance channels it also estimates each target's bearing and geolocation. Both inputs must come from the same coherent receiver |
| **Coherent Array Calibrator** | Signal/SDR/Passive Radar/Filter | Measures each channel's integer sample lag and complex gain against the array's injected noise source and emits aligned channels. Needed with a KrakenSDR, whose channels start out of step, and for bearing / beamforming |
| **Passive Radar Map** | Signal/SDR/Passive Radar/Renderers | A slippy OpenStreetMap view centred on the receiver: range rings, the illuminator and its baseline, and each geolocated detection drawn with its bearing-uncertainty arc (a wedge, not a dot) |
| **Passive Radar Tracker** | Signal/SDR/Passive Radar/Filter | Turns per-frame range-Doppler detections into persistent tracks, rejecting physically impossible range-rates before tracking and emitting track lifecycle events |

Both `range_doppler` and `pr_map` render to a **frame** port — bind a Video gadget (an Image Sink discards frames). KrakenSDR needs `librtlsdr` like RTL-SDR does; see the [`oss`](#oss) note.

## database

The PostgreSQL and MongoDB client libraries ship in this bundle on Windows, and with the app on Linux.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **SQLite Query** | Databases | Query a SQLite database and output results as table and/or JSON |
| **SQLite Lookup** | Databases | Query a SQLite database using values from input data as parameters |
| **SQLite Write** | Databases | Write table or JSON data to a SQLite database |
| **PostgreSQL Query** | Databases | Query a PostgreSQL database and output results as table and/or JSON |
| **PostgreSQL Lookup** | Databases | Query a PostgreSQL database using values from input data as parameters |
| **PostgreSQL Write** | Databases | Write table or JSON data to a PostgreSQL database |
| **MongoDB Query** | Databases | Query a MongoDB collection and output results as table and/or JSON |
| **MongoDB Lookup** | Databases | Query a MongoDB collection using values from input data as parameters |
| **MongoDB Write** | Databases | Write table or JSON documents to a MongoDB collection |

## video-sources

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Video Source** | Sources/Video | Reads video from USB cameras, URLs/streams, or video files |
| **Image Source** | Sources/Video | Loads a static image from disk and outputs it as a frame (color or grayscale) |
| **Pattern Source** | Sources/Video | Generates a scrolling gradient test pattern |
| **Simulated Camera** | Sources/Video | Renders terrain from a camera pose — position, orientation and lens — with the sun computed from time and location. Lets a full pipeline be exercised without hardware or daylight |

## misc-sources

| Plugin | Category | What it does |
|--------|----------|--------------|
| **GPS Source** | Sources/GPS | Reads GPS data via serial port or TCP socket (auto-detects NMEA and UBX binary) |
| **Static GPS** | Sources/GPS | Outputs a fixed GPS position with optional NTP time synchronization |
| **Weather Source** | Sources/General | Fetches weather forecast and current conditions from the Open-Meteo API |
| **System Stats** | Sources/General | Collects cross-platform system statistics: CPU, memory, disk, network, process info |
| **Scalar Source** | Sources/General | Outputs a constant scalar value |
| **Home Assistant Source** | Sources/Automation | Connects to Home Assistant and streams entity states for a selected device |
| **Track Simulator** | Sources | Emits a single synthetic track at a configurable normalized position. Test fixture for the geolocation / interoperability path |
| **DDS Subscribe (Table)** | Sources/Interop | Emits a table stream received from another Speculor instance over the Fast DDS domain — see [dds.md](dds.md). Personal tier |
| **DDS Subscribe (Scalar)** | Sources/Interop | Emits a scalar stream received from another Speculor instance. Personal tier |
| **DDS Subscribe (Record)** | Sources/Interop | Emits a record (JSON) stream received from another Speculor instance. Personal tier |
| **DDS Subscribe (Video)** | Sources/Interop | Emits a raw video-frame stream received from another Speculor instance (best-effort, latest-wins — intended for LAN deployments). Personal tier |
| **DDS Subscribe (Signal)** | Sources/Interop | Emits a signal stream — audio or SDR I/Q, with its sample rate — from another Speculor instance or a phone's microphone. Personal tier |
| **DDS Subscribe (Packet)** | Sources/Interop | Emits a compressed bitstream packet stream from another Speculor instance, for a local decoder node. Personal tier |
| **World-Track Ingest** | Sources/Interop | Emits world tracks received from other SAPIENT nodes (an HLDMM's fused output) into the pipeline — see [sapient.md](sapient.md). The SAPIENT extension that feeds it needs Pro tier |

## image-filters

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Image Resize** | Filters/Image | Scales image to a target height, preserving aspect ratio |
| **Debayer** | Filters/Image | Demosaics raw bayer frames and optionally converts bit depth |
| **Morphology** | Filters/Image | Morphological operations: erode, dilate, open, close, gradient, top hat, black hat |
| **Dual Morph** | Filters/Image | Morphological CLOSE then OPEN noise cleanup. GPU-accelerated; designed for cleaning up background-subtraction foreground masks without leaving the GPU |
| **Mask Merge** | Filters/Image | Per-pixel boolean combine of two binary masks. Inputs at different resolutions are nearest-neighbor upscaled before combining. GPU-accelerated |
| **ROI Filter** | Filters/Image | Applies a mask image to filter regions of interest. Use the Mask Editor to create masks, then load the saved PNG here |
| **Homography** | Filters/Image | Applies a perspective transform to warp frames. Define 4 source and 4 destination points in normalized coordinates |
| **Fisheye Dewarper** | Filters/Image | Reprojects equidistant fisheye images to a rectilinear perspective view. Drag to pan/tilt, scroll to zoom, arrow keys for fine control, R to reset |
| **Image Stabilizer** | Filters/Image | Electronic image stabilization using feature tracking to estimate camera motion and warp frames to cancel it. Smooth mode damps shake on a moving camera; Lock mode registers every frame onto a fixed reference so the background stays pixel-static for background subtraction |
| **Image Overlay** | Filters/Image | Composites an overlay image onto a background at a configurable position |
| **Camera Sync** | Filters/Image | Synchronizes two camera streams by timestamp. Buffers recent frames and outputs the closest-matching pair |
| **Frame Limiter** | Filters/Image | Limits frame rate by dropping frames. Target FPS mode sleeps to match output cadence; Decimation mode passes every Nth frame |
| **Image Sink** | Filters/Image | Consumes image frames and discards them. Attach to a node to keep it running without a preview or recorder wired up |
| **Image Preprocess** | Filters/Image | Live-tunable conditioning ahead of a detector — grayscale, denoise, high-pass background flattening, CLAHE, invert, brightness, contrast, gamma, up to two morphology stages. Accepts a control edge so the tuning can be driven from a HUD while the pipeline runs |
| **Track Crop** | Filters/Image | Crops the frame around a tracked object and outputs the crop, for per-object consumers such as AI Super-Resolution or a classifier. Outputs nothing while no object is selected |
| **AI Super-Resolution** | Filters/Image | Upscales a low-resolution crop with a Real-ESRGAN-class ncnn model and removes blur and compression artifacts. The added detail is inferred, not recovered: do not treat upscaled text, plates or markings as evidence |
| **Temporal Super-Resolution** | Filters/Image | Accumulates sub-pixel-shifted frames of the same subject onto a finer grid, so the added detail is measured, not inferred. Falls back to plain interpolation where the frames do not agree |
| **Focus Meter** | Filters/Focus | Measures focus and draws it on the frame with a history trace and best-so-far marker. Star mode reports half-flux diameter for point sources; Contrast mode reports edge sharpness for extended daylight subjects such as aircraft. Emits the metric as a scalar and per-star measurements as a table |

## data-filters

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Field Extractor** | Filters/Data | Extracts a named field from table or record data as a typed scalar |
| **Perspective Mapper** | Filters/Data | Transforms tracked object coordinates from pixel space to real-world ground-plane coordinates using a 4-point calibration homography. Adds world position (meters), speed (m/s), and distance fields to tracks |
| **GPS Stabilizer** | Filters/GPS | Filters and stabilizes GPS data: rejects invalid fixes, smooths position jitter, and applies dead-zone suppression |

## astro

Astrophotography, end to end: capture on a cooled camera, calibrate it, take the
field rotation out, and stack. The camera SDKs (QHYCCD, ZWO ASI) and optional
FITS support ship in this bundle, so it is self-contained — you do not also need
`video-sources` for an astronomy camera. On Linux, a QHY camera also needs
QHYCCD's own SDK installed, for its udev rules and firmware, and the plugin uses
the QHYCCD library that SDK installs.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **QHY Camera** | Astro/Sources | Captures video from QHY astronomy cameras (QHY183C, QHY5III178, …) |
| **ZWO ASI Camera** | Astro/Sources | Captures from ZWO ASI astronomy cameras (ASI183, ASI294, ASI2600, ASI678, …) |
| **Field Derotate** | Astro/Filters | Removes the field rotation an alt-azimuth mount introduces, so consecutive frames share one orientation and can be stacked. Driven by the mount's own pointing |
| **Live Stack** | Astro/Filters | Integrates frames into a running mean, registering each against the first, so faint detail rises out of the noise as the stack deepens |
| **Astro Stretch** | Astro/Filters | Makes a linear frame visible: takes the black point from the frame's own background and applies a non-linear stretch, so faint detail comes up without the stars blowing out |
| **Frame Writer** | Astro/Output | Writes frames as FITS, 32-bit TIFF or 16-bit PNG with the capture metadata in the header — full precision out, without a video codec. To save each time a live stack deepens, wire Live Stack's **Frames Stacked** to its input of the same name |
| **Master Frame Builder** | Astro/Calibration | Stacks N calibration frames into a master dark / bias / flat and writes it to disk (FITS or 32-bit TIFF). Passes frames through so it can sit inline in a capture graph |
| **Frame Calibrator** | Astro/Calibration | Applies master dark / bias / flat to each light frame, matching the master to the light's exposure / gain / offset / read-mode / binning / temperature. A master that does not match is left out, and the log says so. Operates on raw Bayer (preserves the mosaic) |

## motion-analysis

| Plugin | Category | What it does |
|--------|----------|--------------|
| **MOG2 BGS** | Analysis/Motion | Gaussian Mixture Model (MOG2) background subtraction — adaptive multi-modal per-pixel model |
| **WMV BGS** | Analysis/Motion | Weighted Moving Variance background subtraction — outputs foreground mask |
| **Optical Flow** | Analysis/Motion | Horn-Schunck dense optical flow |
| **Optical Flow (NVIDIA NVOFA)** | Analysis/Motion | Hardware optical flow via `VK_NV_optical_flow` (NVIDIA Turing/Ampere+ NVOFA engine) |

## detection

ONNX Runtime ships in this bundle: with DirectML on Windows, for the CPU on Linux. For CUDA on Linux x64, put ONNX Runtime's CUDA provider library next to `libonnxruntime.so.1` in the bundle's `vendor/`.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Blob Detect** | Analysis/Detection | Connected-component blob detection with optional merging and shape filtering |
| **Detection Zone** | Analysis/Detection | Defines polygon zones on the video frame and classifies tracked objects by zone membership. Outputs entry/exit/dwell events, per-zone occupancy counts, and an alert when any zone exceeds its maximum occupancy |
| **Dim Target Detect** | Analysis/Detection | Sensitive small/dim-target front-end: morphological top-hat + adaptive threshold + top-K candidates. Pair with Coherence Tracker to confirm faint movers (distant drones) that a BGS+blob chain erases |
| **Patch Classifier** | Analysis/Detection | Learned per-detection clutter filter: crops a temporal patch (3 frames) around each detection and runs a small ONNX CNN that scores drone-vs-clutter, passing through only above-threshold detections |
| **YOLO Detector (ONNX Runtime)** | Analysis/Detection | Object detection via YOLO ONNX model (DirectML on Windows, CoreML on macOS, CUDA on Linux). Outputs bboxes with class id + name |
| **RF-DETR Detector (ONNX Runtime)** | Analysis/Detection | Real-time detection via Roboflow's RF-DETR transformer on ONNX Runtime. Schema-compatible with the YOLO detector |
| **YOLO Detector (RKNN / RK3588 NPU)** | Analysis/Detection | Object detection via YOLO on the Rockchip RK3588 NPU using the native RKNN runtime. aarch64-Linux only |
| **ncnn Detector (Vulkan, GPU-resident)** | Analysis/Detection | YOLO detector via ncnn running on Speculor's own Vulkan device; consumes a GPU-resident frame with no CPU copy (CPU fallback otherwise) |
| **Object Classifier** | Analysis/Classification | Classifies cropped tracks via an ONNX model; smooths labels per track id |
| **Day/Night Classifier** | Analysis/Classification | Classifies frame as Day or Night based on HSV brightness |
| **Cloud Estimator** | Analysis/Classification | Estimates cloud cover percentage using a day or night algorithm |
| **SORT Tracker** | Analysis/Tracking | OC-SORT enhanced multi-object tracker — assigns stable track IDs to bounding boxes |
| **Bbox Merger** | Analysis/Fusion | Combines bbox tables from up to 4 detector sources into a single table. Overlapping boxes merge into one spanning box; output feeds directly into the SORT Tracker |
| **Track Union** | Analysis/Fusion | Combines track tables from up to 4 per-regime trackers on one camera into a single track set, preserving the full track schema. Track ids are offset per source so merged IDs stay globally unique |
| **Track Merger** | Analysis/Fusion | Merges track tables from multiple cameras into a unified table with cross-camera global track IDs. Matches tracks by proximity in world coordinates. Connect up to 4 track sources |
| **Track Class Enricher** | Analysis/Fusion | Assigns class labels to tracks by IoU-matching them to detections and smoothing the class vote per track id |
| **Geolocation** | Analysis/Fusion | Projects pixel-space tracks to geodetic lat/lon/alt + ENU covariance from camera pose, sensor GPS, and a range model. Emits the canonical world-track schema consumed by [SAPIENT](sapient.md) |
| **Geo Correlator** | Analysis/Fusion | Correlates visual tracks from cameras with ADS-B aircraft positions by projecting both to bearing/elevation space. Outputs matched pairs and unmatched visual tracks (potential unknown aircraft) |
| **Audio Analyzer** | Analysis/Audio | Computes audio metrics: RMS, peak, crest factor, spectral centroid, dominant frequency, zero-crossing rate |
| **Sky Object Detect** | Analysis/Detection | Size-agnostic detector for objects against sky, day or night. Auto polarity looks for dark and sunlit targets by day and for lit ones at night; `bbox_padding` grows boxes for downstream tracking |
| **Tracking Scorer** | Analysis/Tracking | Scores a tracker's output against ground-truth tracks — cumulative recall, precision, false-track rate and per-target ID continuity — and draws both on an overlay |
| **Drone Simulator** | Filters/Synthetic | Draws synthetic drones onto a sky image and outputs their ground-truth tracks, for exercising a detection and fusion pipeline without flying anything |
| **Track Designator** | Analysis/Tracking | Picks one track out of many and publishes it as the target, so everything downstream acts on the same object. Holds its choice against flapping and coasts it through a dropout |
| **Coherence Tracker** | Analysis/Tracking | Track-before-detect confirmation for dim point targets: per-axis constant-velocity Kalman with Mahalanobis-gated association, confirming only candidates that persist *and* move coherently. Pulls faint movers out of clutter where IoU trackers fail — pair with Dim Target Detect |

## renderers

| Plugin | Category | What it does |
|--------|----------|--------------|
| **BB Display** | Renderers/Overlays | Draws bounding boxes on an image frame |
| **Track Display** | Renderers/Overlays | Draws tracked bounding boxes, trails, and classification labels |
| **Signal Overlay** | Renderers/Overlays | Labels detected signals on an SDR spectrum/waterfall frame: a marker and modulation label at each signal's frequency column |
| **Sensor Panel** | Renderers/General | Draws a phone's sensors as one image: a lane per channel, the sound's level, spectrum and spectrogram, and a map with the track, the fix's accuracy and where the camera looks. Wire the Mobile Sensor node's streams to the inputs of the same name |
| **Stats Monitor** | Renderers/General | Renders system statistics as a dashboard monitor image |
| **Weather Display** | Renderers/General | Renders weather data from Open-Meteo as a visual dashboard |

## output

Video Recorder and Merged Recorder encode H.264 and H.265 in hardware only: NVENC, Media Foundation on a Windows PC without NVIDIA, or on Linux VAAPI, V4L2 M2M or Rockchip MPP. Without such an encoder they can still write lossless FFV1 on the CPU.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Video Recorder** | Output/Recording | Records video to file with start/stop control via parameter or scalar input |
| **Data Recorder** | Output/Recording | Records table, scalar, and record data to JSON files with pre/post buffer |
| **Merged Recorder** | Output/Recording | Records synchronized video and data to paired `.mp4` and `.json` files |
| **I/Q Recorder** | Output/Recording | Records a raw I/Q signal stream to an interleaved `.cs16`/`.cs8` file with a JSON sidecar (sample rate, center frequency) for offline analysis or ML |
| **MJPEG Server** | Output/Streaming | Streams video as MJPEG over HTTP. Connect a browser to `http://localhost:<port>/stream`. Supports multiple simultaneous clients |
| **H.264 RTSP Server** | Output/Streaming | RTSP server streaming H.264 video. Connect with VLC or ffplay at `rtsp://localhost:<port>/stream`. With **Encoder** on Auto it takes the first encoder the machine has: NVENC with an NVIDIA GPU, else Media Foundation on Windows, or Rockchip MPP, VAAPI or V4L2 on Linux |

These are terminal side-effect sinks — they're skipped during reinjection replay, so replaying an incident never re-records or re-broadcasts it. See [recording.md](recording.md).

## automation

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Alert Trigger** | Automation/Triggers | Monitors a scalar or table input and triggers alerts when conditions are met. Can log messages, output alert state, and send parameter commands to other nodes |
| **Logic Gate** | Automation/Logic | Boolean logic on up to 4 scalar inputs (AND, OR, XOR, NAND, NOR, MAJORITY, THRESHOLD). Emits a control message on rising/falling edges to automate parameters on other nodes |
| **Scheduler** | Automation/Logic | Changes parameters or applies presets on other nodes based on time-of-day schedules or day/night classification |
| **Auto Tuner** | Automation/Control | Hill-climbs one integer parameter on a downstream node to maximise a tracking objective — live, in-engine |

PTZ control moved to the [`mounts`](#mounts) bundle, alongside the motorised-mount plugins.

## mounts

Motorised mount and PTZ control, plus the cued-tracking chain that drives them. See [mounts.md](mounts.md) for how the pieces fit together. **Everything in this bundle is `EXPERIMENTAL`** — in daily use, but parameters still move between releases.

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Mount Director** | Mounts/Control | Points a mount at a geo target — fixed lat/lon/alt, fixed az/el, or a selected track — extrapolating and leading the target to cover cue latency. Closes a visual lock from the mount camera's own tracks, and enforces elevation/azimuth pointing limits |
| **Mount HUD** | Mounts/Visualization | Gunsight overlay for the mount camera: reticle, lock box, magnified target inset, target info panel, and on-image steer pad. Sends operator commands back to the director, the mount and the preprocessor over control edges |
| **Sky-Watcher Mount** | Mounts/Devices | Drives Sky-Watcher AZ-GTi and Synta-protocol mounts over WiFi (UDP/TCP) or USB serial. Persistent alignment references, auto-align on connect, velocity feed-forward while tracking |
| **ZWO AM Mount** | Mounts/Devices | Drives ZWO AM5/AM3 mounts over USB serial or WiFi TCP using LX200. Alt-az or equatorial mode; per-axis rate control or GoTo-chase fallback |
| **Celestron NexStar Mount** | Mounts/Devices | Drives Celestron GoTo mounts through their NexStar hand control, over serial or WiFi (TCP): the German equatorials (CGE Pro, CGE, CGEM/DX, CGX, Advanced GT/VX) and the alt-az forks (CPC, SE, Evolution, SLT) |
| **Seestar Mount (Alpaca)** | Mounts/Devices | Drives a ZWO Seestar S50/S30 smart telescope over its ASCOM Alpaca API on the LAN. Its video comes in through a Video Source |
| **Wisenet PTZ (SUNAPI)** | Mounts/Devices | Steers a Hanwha Wisenet PTZ camera over its SUNAPI HTTP API like a mount, plus a zoom axis the Mount Director can drive to frame the target |
| **PTZ Tracker** | Mounts/Control | Closed-loop PTZ controller: selects a track and outputs velocity or position commands. Supports centering (PID) and acquisition (wide-to-PTZ) modes |
| **ONVIF PTZ** | Mounts/Devices | Sends PTZ commands to an ONVIF-compatible camera via SOAP/HTTP. Accepts a command table with velocity or position values |

## scripting

| Plugin | Category | What it does |
|--------|----------|--------------|
| **Python Script** | Scripting | Executes a Python script for arbitrary data processing. Ships a self-contained CPython + NumPy runtime next to the plugin, so scripts see the stdlib + NumPy out of the box. To use additional installed libraries, create a venv against a matching Python version and set *Python User Prefix*. The script defines `process(inputs, outputs)`: `inputs` holds the frame (NumPy), table, scalar and record data, and the script puts its results in `outputs` in the same forms |

Nearly all of this bundle is the embedded CPython and NumPy runtime, about 65 MB unpacked.

## oss

Open-source plugins, developed in the public [speculor-plugins-oss](https://github.com/speculor-app/speculor-plugins-oss) repository. They install exactly like any other bundle.

Most are Apache-2.0. **ADS-B Display is GPL-3.0** — the only copyleft plugin Speculor ships — because its aircraft marker shapes derive from tar1090. Redistributing it carries the GPL-3.0 source-availability obligation; that source is the repository above. It needs the [`adsb`](#adsb) bundle alongside it for the sources and decoder that feed it.

| Plugin | Category | What it does | Licence notes |
|--------|----------|--------------|---------------|
| **ADS-B Display** | ADS-B/Visualization | Renders ADS-B aircraft on an OpenStreetMap tile map: type-specific silhouettes, airspace and airport layers, trails, tooltips and an aircraft list | **GPL-3.0** — marker artwork derives from [tar1090](https://github.com/wiedehopf/tar1090) |
| **RTL-SDR** | Signal/SDR/Sources | Streams I/Q data from RTL-SDR Blog V3 (R820T2) and V4 (R828D) receivers | Apache-2.0 plugin code; loads librtlsdr (GPL-2.0+) at runtime |
| **NooElec NESDR** | Signal/SDR/Sources | Streams I/Q data from NooElec NESDR receivers (Mini, Nano, SMArt, SMArTee and XTR), enabling only the controls the selected model's board has. Not yet tried with real hardware; RTL-SDR drives these receivers too | Apache-2.0 plugin code; loads librtlsdr (GPL-2.0+) at runtime |
| **ViBe BGS** | Analysis/Motion | ViBe background subtraction (CPU + Vulkan GPU) — outputs foreground mask | Apache-2.0; LITIV-derived; **ViBe is patent-encumbered** in some jurisdictions |
| **SuBSENSE BGS** | Analysis/Motion | SuBSENSE background subtraction (CPU + Vulkan GPU) — high-quality color+texture BGS whose per-pixel sensitivity adapts to the scene (quality mode, not real-time at full resolution). On the GPU a 4K colour stream takes about 4 GB of its memory | Apache-2.0; LITIV-derived |

**KrakenSDR** is also open source (developed in the same repo) but ships in the [`passive-radar`](#passive-radar) bundle, alongside the correlator it feeds.

RTL-SDR, NooElec NESDR and KrakenSDR load `librtlsdr` at runtime. It ships in the bundle on Windows; on Linux you install it. If it's absent, the device list of the first two shows `(no devices found)`, and KrakenSDR logs `rtlsdr library not available` and sends no samples. See [troubleshooting.md](troubleshooting.md#rtl-sdr-device-list-shows-no-devices).

## Hardware that needs a vendor driver

Most plugins are self-contained. These need hardware support present on the machine:

| Plugin | Requirement |
|--------|-------------|
| **QHY Camera** | QHYCCD driver (vendor library ships in `astro` on Windows; on Linux, QHYCCD's SDK install provides it) |
| **ZWO ASI Camera** | ZWO ASI SDK (vendor library ships in `astro`) |
| **WinRadio G3x / G39** | WiNRADiO driver, which installs the library the plugins load |
| **RTL-SDR** / **NooElec NESDR** / **KrakenSDR** | `librtlsdr` — see above |
| **YOLO Detector (RKNN)** | Rockchip RK3588 NPU, aarch64-Linux only |
| **Optical Flow (NVIDIA NVOFA)** | NVIDIA Turing/Ampere or newer |

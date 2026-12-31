# SAPIENT interoperability

Speculor speaks **SAPIENT** (UK Dstl, **BSI Flex 335 v2.0** — the NATO-track open standard for autonomous-sensor interoperability) as a first-class **extension**. A Speculor node can act as a SAPIENT **sensor (ASM)**, a **fusion node (HLDMM)**, or both, and fusion nodes chain — so Speculors federate by speaking the standard itself, with no bespoke inter-Speculor protocol.

SAPIENT is a **Pro-tier** feature: the extension is skipped on lower licences. See [licensing.md](licensing.md).

## Architecture

```
 per-camera pipeline:
   camera → detector → tracker → [geolocation] → world tracks
                                        │ lat/lon/alt + covariance, class, velocity
                                        ▼ engine tap
                              ┌────────────────────┐
                              │   world-track bus   │  protocol-neutral
                              └────────────────────┘
                                        │ subscribe
                              ┌────────────────────┐    TCP / mutual-TLS   ┌──────────────┐
                              │  SAPIENT extension  │◄────────────────────►│   SAPIENT    │ protobuf
                              │  role: asm | hldmm  │                      │  codec       │ (BSI 335 v2.0)
                              └────────────────────┘
```

- The **`geolocation`** plugin turns pixel tracks into the protocol-neutral **world-track** contract (geodetic lat/lon/alt + ENU covariance, spherical fallback, velocity, class). See [plugins.md](plugins.md).
- The **world-track bus** is a push pub/sub fed by an engine tap on registered world-track source ports; extensions subscribe.
- The **SAPIENT extension** maps world tracks ⇄ SAPIENT messages over TCP or mutual-TLS.
- The **`world_track_ingest`** source plugin brings an HLDMM's fused output back *into* a pipeline.

## Roles

| Role | Behaviour |
|------|-----------|
| **`asm`** (default) | Connects out to a fusion node; sends Registration → a StatusReport every 5 s (with optional `node_location`) + DetectionReports built from the world-track bus. Reconnects with exponential backoff. |
| **`hldmm`** / **`fusion`** | Listens for ASM connections; ingests their detections and **fuses** across sensors (association + bearing triangulation) into global tracks, which it republishes on the local bus. With a parent configured it also **uplinks** its fused output upward as an ASM (chaining). |

A "central" Speculor is simply `speculor_cli` (or the app) running a project on a box whose SAPIENT role is `hldmm` — not a separate binary.

## Configuration

SAPIENT config is **machine-level** — a property of this deployed box (role, endpoints, identity, position, TLS material), not the pipeline. In the GUI, edit it in **Preferences → Extensions** (`Ctrl+,`, Pro-tier gated); it persists to the app's settings and applies at the next pipeline Start. Headless (`speculor_cli`) reads the same settings, or an ini file you name with `--sapient-config=<ini>`; no environment variable configures it. The field names below are what the extension consumes; in the settings each is `extensions/sapient/<name>`, and `lat`, `lon` and `alt` count only when `has_position` is `true`.

```jsonc
{
  "extensions": {
    "modules": {
      "sapient": {
        "role": "asm",                // "asm" (default) | "hldmm" | "fusion"
        "enabled": true,
        "node_id": "",                // this node's SAPIENT identity, a UUID (both
                                      //   roles); empty -> one is made and kept

        // --- ASM role ---
        "host": "10.0.0.5",           // fusion-node host to connect to
        "port": 7000,
        "name": "Speculor Camera 1",
        "lat": 51.5074,               // fixed-install sensor position (optional):
        "lon": -0.1278,               //   reported as StatusReport node_location so
        "alt": 35.0,                  //   an HLDMM can triangulate bearing-only tracks

        // --- HLDMM role ---
        "listen_address": "0.0.0.0",  // IPv4 to listen on: every interface (default);
                                      //   "127.0.0.1" keeps it to this machine
        "listen_port": 7000,          // port to accept ASM connections on
        "parent_host": "",            // optional: uplink fused output to a parent HLDMM
        "parent_port": 0,

        // --- mutual-TLS (both roles + uplink); omit for plain TCP ---
        "tls": false,
        "tls_ca": "/etc/speculor/ca.pem",      // trust store to verify the peer
        "tls_cert": "/etc/speculor/node.pem",  // this node's certificate chain
        "tls_key": "/etc/speculor/node.key",   // this node's private key
        "tls_verify_hostname": false           // also require the peer cert's
                                               // SAN/CN to match the host (not
                                               // just chain to the CA); enable
                                               // only if node certs carry a
                                               // matching hostname
      }
    }
  }
}
```

**Node identity.** `node_id` is the node's SAPIENT identity in both roles: a sensor's reports and a fusion node's acknowledgements and uplink all carry it. Left empty (Preferences → Extensions → SAPIENT → **Node ID**), the next start makes a UUID and writes it into the setting, or into the ini named with `--sapient-config`, so that the fusion node or C2 this node reports to knows it again after a restart. A value that is not a UUID is logged and left alone, and each run then takes a new UUID.

The `SPC_SAPIENT_*` environment variables that once configured headless runs were removed in 0.23.0; use `--sapient-config=<ini>`. See [cli.md](cli.md#interoperability).

## Fusion (HLDMM)

The HLDMM fuses detections from multiple ASMs:

- **Association** — `(sensor, object)` continuity first, then a world-geometry gate (geodetic distance, ray-perpendicular distance, or ray-ray closest approach for bearing-only) → stable **global track IDs**. The same target seen by two sensors becomes one world track.
- **Estimation** —
  - ≥2 **bearing** rays from different sensors → **triangulation** (least-squares closest point of the rays → a full 3D fix with no single-sensor altitude assumption; covariance from the normal-equations inverse). Each ASM's origin comes from its StatusReport `node_location` (configure `lat`/`lon`/`alt`); the bearings of an ASM that reports none are dropped.
  - **geodetic** fixes → confidence-weighted mean.
  - a bearing with a range → placed from the position its sensor reports.
  - a lone bearing → spherical passthrough until a second ray arrives.

Bearings are read in the units the standard names, and from true north only: one from magnetic or grid north is dropped, since this node knows neither the declination nor the platform's heading.

**Registration.** The HLDMM accepts every Registration and answers it with a RegistrationACK from its own node id. Detections are never held back waiting for one. A fusion node with a parent registers upstream under that same id.

A Speculor ASM never waits for the ack, because Speculor fusion nodes older than this send none. If a fusion node rejects its registration, the ASM logs the reasons and keeps sending.

## Federation / chaining

Set `parent_host`/`parent_port` on an `hldmm` node and it presents as an ASM to a parent HLDMM, forwarding its fused output upward:

```
ASM ─┐
ASM ─┼─►  HLDMM (child)  ──►  HLDMM (parent)  ──►  external C2
ASM ─┘     (fuses)              (fuses again)
```

No bespoke protocol — every hop is SAPIENT. The uplink reuses the node's identity cert (`tls_cert`/`tls_key`) when TLS is enabled.

## Inbound tasking

A C2 (or parent HLDMM) can re-task a Speculor over SAPIENT. The extension decodes the `Task` `Command`, maps it to a neutral task, and sets the parameters of the running nodes it names, replying with a `TaskACK`:

| SAPIENT command | Effect |
|---|---|
| `look_at` (range-bearing, or one location when this ASM's position is set) | aims every Mount Director that is not Off, which goes to its **Manual Az/El** mode, and turns the view of every Fisheye Dewarper. Where a fixed camera points is left alone |
| `detection_threshold` | sets `confidence`, `confidence_threshold` or `score_threshold`, the first one a node has that is a score between 0 and 1, on every node; LOW/MEDIUM/HIGH → 0.7 / 0.5 / 0.3 |
| `classification_threshold` | the same with `classification_threshold`, `class_threshold` or `threshold` |

Everything else gets a well-formed `TaskACK(rejected)` that gives the reason: a command no node can carry out (e.g. a free-form `mode_change`), a `detection_report_rate`, since no parameter sets how often a node reports, and STOP and PAUSE, since a task is applied at once and not kept. A task is accepted if at least one node carried it out.

## Mutual-TLS

Set `tls: true` plus `tls_ca`/`tls_cert`/`tls_key` to wrap every SAPIENT connection in **mutual TLS** (each side presents *and* verifies a certificate against the CA, TLS 1.2+). Plain TCP is the default.

**An HLDMM is reachable from the network by default.** It listens on every interface (`listen_address: "0.0.0.0"`). Over plain TCP, any host that reaches its port can register and send detections, and the HLDMM logs a warning saying so. Turn on mutual TLS so that only nodes holding a certificate get in. To keep the HLDMM to this machine instead, set `listen_address` to `127.0.0.1`.

By default a peer is trusted if its certificate chains to the CA — so in a mesh where every node holds a cert from the same private CA, any node can present a valid cert for a connection to another. Set `tls_verify_hostname: true` (or tick **Verify peer hostname** in Preferences → Extensions) to additionally require the server certificate's identity (SAN/CN) to match the configured `host`, closing that gap. It is off by default because it requires your node certificates to carry a hostname that matches how peers address them.

Generate a private CA + per-node certs (example with the `openssl` CLI):

```bash
# one-time CA
openssl genrsa -out ca.key 4096
openssl req -x509 -new -key ca.key -days 3650 -subj "/CN=Speculor SAPIENT CA" -out ca.pem

# per node (repeat per Speculor / C2)
openssl genrsa -out node.key 2048
openssl req -new -key node.key -subj "/CN=speculor-node-1" -out node.csr
openssl x509 -req -in node.csr -CA ca.pem -CAkey ca.key -CAcreateserial -days 825 -out node.pem
```

Ship `ca.pem` to every node; give each node its own `node.pem`/`node.key`. Verification is against the CA chain (machine certs pinned to a private CA), not hostname — appropriate for a federated sensor mesh.

## Conformance (dstl BSI-Flex-335-v2 Test Harness)

The official **`dstl/BSI-Flex-335-v2-Test-Harness`** (Apache-2.0) is the counterpart node for validating both roles. It is an external tool. Procedure:

1. **ASM:** run the harness as an HLDMM; point a Speculor in the `asm` role at it (`host`/`port`). The harness validates Registration → Status cadence → DetectionReport, plaintext first, then under mutual-TLS. Speculor sends no Alerts.
2. **HLDMM:** run a Speculor in the `hldmm` role; point the harness's ASM simulator at its `listen_port` and confirm ingest + fused output.
3. **Tasking:** issue `Task`s from the harness and confirm `TaskACK`s (accepted for `look_at` when there is a Mount Director that is not Off or a Fisheye Dewarper, and for a threshold when a node has one; well-formed rejected for unsupported commands).

## Resilience notes

- ASM notices a closed link at once and reconnects with exponential backoff (1 s, doubling to 30 s); detections queue (up to 1000, oldest-dropped) while disconnected.
- HLDMM accepts per-client threads with a two-phase stop (shutdown-to-unblock, then join); the TLS handshake runs per client, bounded at 15 s, so a slow client can't stall `accept`.
- HLDMM serves at most 128 clients at once; it closes further connections on arrival and counts them as `clients_refused` in the SAPIENT Console's status. On Windows its port is bound for exclusive use, so another process can't bind it too and take its connections.
- Bus delivery is decoupled from the engine hot path (bounded ring + delivery thread), so a slow/blocked network peer never stalls processing.
- The HLDMM drops an ASM that has sent nothing for 60 s (heartbeat timeout); the ASM reconnects.
- Message archive/replay is a future hardening item.

## Troubleshooting

If a SAPIENT link won't establish or drops repeatedly, open the **SAPIENT Console** (Tools → Extensions) for the connection state, then check:

- **Reachability** — the fusion-node host/port (ASM) or `listen_address:listen_port` (HLDMM) is open through any firewall; the console has a built-in probe. An HLDMM with `listen_address: "127.0.0.1"` takes connections from its own machine only.
- **TLS** — if mutual-TLS is enabled, every node must trust the same CA and present its own cert/key; a CA or path mismatch leaves an ASM *not connected* in the console, and the log of either end says which file could not be used or what was wrong with the other's certificate. An HLDMM whose own CA, certificate or key does not load does not listen.
- **No detections leaving** — the pipeline only transmits world tracks, so it needs a `geolocation` stage after the tracker (a bare tracker has no geographic fix to send).
- **Tier** — the extension is Pro-gated; on a lower tier it stays idle even when configured.

More general startup and runtime issues: [troubleshooting.md](troubleshooting.md).

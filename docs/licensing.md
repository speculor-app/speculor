# Licensing

Speculor is sold under a per-user offline-capable licence, and **the licence comes with your Speculor account**: a machine gets it by signing in. A machine must sign in once before the app starts; after that the app also starts with no internet, at Community at worst. The CLI needs a valid licence file of Personal or above.

**A paid licence is bought once and kept.** It includes 12 months of updates; see [Licences you keep](#licences-you-keep).

## Licence tiers

Every licence carries a **tier** encoded in the signed file. In ascending order: **Community**, **Recorder**, **Personal**, **Pro**, **Enterprise**. The tier drives feature-gating. A valid licence with no tier field falls back to **Community** (the lowest tier).

- **Recorder** is the Speculor Sensor phone app's recording unlock. It unlocks nothing in the desktop app beyond Community, and sign-in never picks it while the account holds another licence.
- A licence that says **Indie** or **Team** reads as **Pro**. Neither is sold any more.
- A **node** licence is a Pro licence for one unattended machine: it runs `speculor_cli` only. In the desktop app it counts as Community, and the app's sign-in never picks it; `speculor_cli --sign-in` prefers it.

| Capability                       | Community | Personal and above |
|----------------------------------|-----------|-------------------------|
| Build & run pipelines (app)      | Yes       | Yes                     |
| `speculor_cli` (headless runner) | **No**    | Yes                     |
| MJPEG visualization streaming    | Configure only — **cannot enable/start** | Yes |
| Visualization watermark          | Speculor logo, bottom-right | None      |

Feature gates above the base tiers:

| Feature | Minimum tier | Notes |
|---------|--------------|-------|
| **Session recording & replay** | **Personal** | The Record button, the Recordings view (`Ctrl+3`), Tools → Session Replay, the Preferences → Recording page, and every CLI mode (`--record`, `--replay`, `--replay-dump`, `--export`). Gated in its entirety while the feature is **experimental**. Below Personal the controls are disabled with an explanatory tooltip and the CLI modes refuse to start. See [recording.md](recording.md). |
| **DDS interoperability** | **Personal** | Expose node outputs onto a Fast DDS domain, subscribe to remote Speculor streams via the DDS Console, opt-in remote parameters and DDS-Security. Below Personal the DDS settings page is disabled and the extension does not start, so exposed ports publish nothing. See [dds.md](dds.md). |
| **SAPIENT interoperability** | **Pro** | Skipped on Community, Recorder and Personal. See [sapient.md](sapient.md). |

**Plugin loading** is gated the same way. Each plugin declares the minimum tier it needs. At startup the app and `speculor_cli` load only plugins at or below the active tier — a higher-tier plugin is skipped during the plugin scan and stays out of the browser until the licence reaches its tier. See [plugins.md](plugins.md).

The account and its tier are shown on the **Help → Account…** page. **Manage account** there opens the customer portal; the machine follows the account's licence at its next launch. To move from Personal to Pro, or to add seats to a Pro licence, contact support.

## Licences you keep

Personal, Pro and node licences are **bought once and kept**. Each includes **12 months of updates**: every version of Speculor released in that time runs at the licence's tier for as long as you use it, with nothing more to pay.

- **A version released after your updates end runs as Community.** It says so once at launch, *Updates ended*, with the date your licence covers, and **Help → Account…** shows *Yours to keep — its updates ended before this version*. Every version released before that date keeps running at your tier: install one of those, or renew.
- **What counts is the day the version was released**, not your machine's clock. A licence whose updates have ended stays active on your account.
- **Renewing updates is an optional one-time purchase**: another 12 months, from the day your updates end if that has not passed yet, otherwise from the day you renew. Nothing is ever charged automatically.
- **A founder licence**, sold before 1.0, has updates until 12 months after 1.0 ships. Until then it shows no end date, and every version runs at its tier.
- A **refunded** licence is suspended. At the next sign-in the account gets a free Community licence if it holds no other licence the desktop can run on.

A subscription bought earlier, before licences were sold once, works as it always did: the licence lasts while the subscription is paid.

## How signing in works

1. First launch shows **Sign in to Speculor**. Click **Sign in** (or **Create an account** — every account comes with a free Community licence). The sign-in opens in your browser, so Speculor never sees your password.
2. Once you have signed in, the app picks the account's best active licence, binds it to this machine's fingerprint, downloads a signed licence file, and stores it under the OS user's application-data directory. The machine name defaults to the hostname.
3. After that the app works offline:
   - **A Community licence file never expires**, so a Community machine runs offline for as long as it likes.
   - **A paid licence file lasts a month.** Offline, it keeps working up to its expiry plus a grace period (default 14 days). Past that, the app runs as Community until it can reach the licensing server, and gets the paid tier back at the first launch online.

   When the app is online it renews the sign-in and refreshes the licence file in the background ~2 s after the main window appears; if the account now carries a different licence (an upgrade, a purchase, or a subscription that ended and left the free Community licence), the machine moves to it. A file that has run out is renewed at launch the same way, before the app starts.
4. **Help → Account… → Sign out** signs the machine out and gives its licence slot back, so another machine can use it.

The app keeps a sign-in token and the licence key, never your password: in DPAPI on Windows, in the desktop keyring (GNOME Keyring, KWallet, KeePassXC) on Linux, and otherwise in a file only your OS user can read.

A Community licence supports activation on 1 machine, a Personal licence on up to **2 machines** (e.g. desktop + laptop), a Pro licence on 2 machines per seat, and a node licence on 1 machine per seat. Additional machines return a `MACHINE_LIMIT_EXCEEDED` error; sign out on one machine, or remove it through the account dashboard, before signing in on another.

A machine activated with a typed key before accounts arrived keeps running on it, and asks you to sign in at each launch until you do.

## A machine with no internet

A Personal, Pro or node licence can license a machine that never reaches the internet — an
edge box, a closed site — by hand, from any device that has internet:

1. On the machine: **Sign in to Speculor → This machine has no internet… → Save the
   request** (or `speculor_cli --offline-request`). The request names the machine — its
   fingerprint, a name, the app version — and carries nothing secret.
2. On a device with internet: sign in to the portal, open **Account → Licenses**, and give
   the request to the licence under **Machines with no internet**. You get a licence file
   back.
3. On the machine: **Import licence file…** (or `speculor_cli --license-import=<file>`).
   The file is checked on the machine before it is installed.

For a licence you keep, the file lasts a year, and a new one is free at any time. For a
subscription, it lasts until the end of the period already paid for. The file is never
refreshed, so the app says when it is within 30 days of its end; **Help → Account… → New
licence file…** repeats the exchange for the same machine and seat. The file carries the
date your licence's updates end, so a version released after it runs as Community there
too. Because the machine never checks in, its clock matters: a clock more than a day
behind the last time Speculor ran on it is refused, since set back it would revive an
expired file.

**Its seat stays taken until the file expires.** A file on a machine that never reaches
the internet cannot be recalled, so the portal cannot simply free the seat. There, the
machine can be set to **retire at expiry**, giving its seat back when its file ends; or
released early, once per licence per year — with the receipt the machine writes when you
choose **Help → Account… → Release this machine…** (`speculor_cli --offline-release`),
which deletes its licence file, or without one for a machine that no longer works.
Beyond that, contact support.

## Licence file location

| OS      | Path                                                            |
|---------|-----------------------------------------------------------------|
| Windows | `%LOCALAPPDATA%\Speculor\Speculor\license.lic`                  |
| Linux   | `$XDG_DATA_HOME/Speculor/Speculor/license.lic` (fallback `~/.local/share/...`) |
| macOS   | `~/Library/Application Support/Speculor/Speculor/license.lic`   |

The file is an armored Ed25519-signed blob. The app verifies the signature on every launch with a public key compiled into the binary; tampering produces a `license file invalid or tampered` block.

## CLI usage

`speculor_cli` requires **Personal or above** (Personal, Pro, Enterprise, or a node licence). A lower licence makes the runner exit with code `2` and an "Upgrade at &lt;portal&gt;" message; with none, it exits with the same code and says how to sign in. It reads the cached licence file from the same application-data path the GUI uses. Three setup paths for a headless box:

1. **Sign in from the CLI directly** (recommended):

   ```bash
   ./speculor_cli --sign-in
   # optional: --machine-name="render-rack-01"
   # optional: --license-file=/srv/speculor/license.lic
   ```

   Prints an address and a short code. Open the address in a browser on any device, sign in and enter the code; the CLI then activates this machine with the account's licence, writes the signed file, and exits. Only approve a code you started yourself. `speculor_cli` renews this file by itself where it can reach the licensing server: once a day while it runs, and at a start that the file would refuse.

2. Sign in to the Speculor app on the same machine, as the same OS user. The CLI reads the file the app stored, and both renew it when they run online.

3. Pass `--license-file=<path>` to point the gate at a licence file shipped out-of-band:

   ```bash
   ./speculor_cli project.speculor --license-file=/srv/speculor/license.lic
   ```

Per-machine binding still applies in case (3) — the fingerprint hash in the file must match the headless machine, so the file must have been issued for that exact host. A file named this way is not renewed: replace it before it runs out (a month, plus the 14 days' grace).

See [cli.md](cli.md) for the rest of the CLI reference.

## Offline behaviour

| Situation                                          | Decision      |
|----------------------------------------------------|---------------|
| No file on disk                                    | Block         |
| Signature invalid / file tampered                  | Block         |
| Fingerprint doesn't match this machine             | Block         |
| `expiry > now`                                     | Allow         |
| No expiry (a Community file)                       | Allow, as Community, for good |
| `now > expiry`, `now < expiry + grace` (14 days)   | AllowWithWarning |
| `now > expiry + grace`                             | Block         |
| File claims issued > 24 h in the future            | Block         |
| Offline file, clock > 24 h behind the last run     | Block         |

**What Block means at launch:**

| This machine…                     | Online                                   | Offline |
|-----------------------------------|------------------------------------------|---------|
| has signed in before              | renews the file; asks to sign in only if the account or key is refused | runs as **Community**, and says so in the status bar |
| has never signed in               | asks to sign in                          | asks to sign in |

The CLI does not fall back: once it has tried to renew the file, a Block exits with code `2`, since the CLI needs Personal or above.

A file with no expiry counts only as Community, whatever tier it names: it can never be revoked, so it may carry nothing that is paid for.

The deliberate trade-off for offline tolerance: a paid licence file stays usable on its fingerprinted machine until it expires plus the grace period, even if it is revoked server-side in the meantime.

## Keep your licence file private

The account's email is embedded in the signed payload, so publishing a licence file publicly is also publishing that address. Activation is capped per licence, and a leaked licence can be revoked server-side.

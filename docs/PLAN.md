# Loop engineering plan — OpenStrap → Light Phone III

**Revision:** approved planning draft — 2026-12-22. No implementation started.
**Repository:** `gavdevs/loop`; application id `dev.loosewire.loop`; license AGPL-3.0.
**Shared SDK work:** `gavdevs/light-sdk` at a new explicit connected-device branch/SHA, not an imaginary stock-SDK feature.

## 1. Decision summary

Gav wants the data and battery behavior of OpenStrap Edge on the LP3, but not its 530k-line Flutter app. The right unit of work is a fresh Light SDK client around a **small, parity-tested WHOOP protocol engine**, not a Flutter package or a generic wearable framework. Shared Android privilege is supplied by the SDK. UI, business state, protocol compatibility and hardware observations are separate concerns.

WHOOP 5.0/MG gen5 is not dropped because of the firmware risk. It is the first object of the hardware spike. A `5.0/MG restricted` state must be designed and testable: connection alone never equals healthy data. WHOOP 4.0 gen4 then fills a second compatibility column, not the entire product.

| Area | Research conclusion | Planned response |
|---|---|---|
| Authorship | AGPL protocol+analytics at current heads; OpenStrap research is MIT. NOOP is noncommercial | Loop is AGPL; retain source/algorithm notices and fixture provenance. Do not inspect/copy NOOP implementation |
| Radio | Official SDK 0.4.7 has no BLE/connected-device permission, GATT API or service; fork lacks those too | Add app-neutral `connected-device` support in SDK with manifest, service lifecycle and API tests |
| Link | OpenStrap code explicitly bonds, contrary to inconsistent secondary platform report | Log actual bond events/reason codes. On-phone probe gates further link work |
| Protocol | ~7k lines is portable; 2,934 cases exist; 1970 clock, record version drift and interrupt/ACK data loss are known | Pure Kotlin versioned parser with licensed parity corpus; SET_CLOCK before history; atomic commit-before-ACK |
| Storage | Full ~86,400 one-Hz rows/day/device is ~7.7MB before framing; 5 days raw retention in Edge is not UI cost | Persist minimal sample+RR canonical rows then bounded daily rollups; no raw optical/IMU archive |
| Analytics | Full algorithm library is far too much for a focused LP3 client | Stage nightly RMSSD/RHR first. Sleep/recovery/strain only with exact provenance and incomplete-data/confidence states |
| Background | Edge uses FGS/CDM/WorkManager/boot/battery exemption stack; SDK only has media FGS | Start with single bounded randomized FGS sync and manual foreground; probes decide whether CDM/battery/RECEIVE_BOOT is actually necessary |
| Delivery | Stock builder strips sibling modules, checks allowlists and `com.lightos`; fork is sideload-only | Release signed source-linked sideload APK and community listing only after hardware acceptance. Upstream offer is own later milestone |

## 2. Source and compatibility ledger

Before porting each function, its source revision and copyright license will be listed in `NOTICE.md` (the research measured edge `3d0b760`, protocol `49bc653`, analytics `1c00461`, research `c6be09c` on 2026-12-21). Do not truncate protocol history or import only latest-version parsers. Test vectors and fixtures carry OpenStrap copyright and AGPL terms. Documentation/invariants can guide design; this repo does not use OpenStrap branding or copy its UI/assets.

Compatibility is a record with hardware generation, model, firmware, protocol/profile, bond outcome, restricted data command result, and last verified timestamp. Never infer firmware unlock or successful history from attached GATT alone. Avoid auto-firmware download/update and dangerous opcodes.

## 3. System architecture (implementation contracts)

```
LP3 LightActivity → :tool ViewModels → :contracts/read repository
                                    ↘ manual/sync preferences
        :connection sync state engine  ←── device persistence Room
                   │  SDK connected-device API
                   ▼
   SDK foregound session (connectedDevice) / bond observer
        ↔ scan/GATT/bond/subscriptions/command reply channels
                   ▼
 :protocol framing → generation profiles → decode → domain samples/RR
                   ▼
 :metrics deterministic derivation → day results → :tool Today/Trends
```

- **SDK** owns `BluetoothManager`, scan permissions/models, GATT callback threading, bond observer, `LightConnectedDeviceService` (`foregroundServiceType=connectedDevice`), start/stop hooks and reason-coded lifecycle. Public Kotlin types keep all Android classes out of tool src. Binding a foreground session uses the SDK's generated application bootstrap; no app-side secondary runtime.
- **`:protocol`** is JVM only. One decode boundary yields sealed typed results (`Decoded`, `UnsupportedVersion`, `Corrupt`). Generation profiles carry UUIDs/opcodes/record versions. No scanning or time acquisition inside the parser.
- **`:connection`** owns session/policy queue and persistent bridge to records. Exactly one consumer per connection. All writes/notify state go through bounded queues. Sync and live sessions are different jobs.
- **`:metrics`** computes only when inputs support it. No fake 0 sleep/HR; carries `complete/incomplete`, source range and algorithm version (+citation).
- **`:tool`** no Android API. Screens and ViewModels observe persisted/read-safe `Flow`s, never share mutable connection state.

### Shared SDK surface (to design at SDK-0 card, freeze after review)

`LightConnectedDevices` exposes bounded scan/connect profiles, observable `ConnectedDeviceState` (`unavailable/permissionRequired/notBonded/bondAwaitingSystem/bondFailed/restricted/ready/disconnected/actionRequired`) with pairing variant/reason, capability negotiation/GATT messages and session control.
The callable bond result distinguishes PIN handled by recorded app responder from system-only PASSKEY variants. It does **not** request `BLUETOOTH_PRIVILEGED`. The SDK has app-neutral receiver lifecycle, service restart and optional boot only after demonstrated need. Tools cannot declare these components themselves.

This is intentionally a scoped extension, not exposing raw Android Context. If this API cannot provide a first real phone+band probe, stop the downstream Loop milestones rather than porting 7k lines on spec.

## 4. Session protocol specification

Per supported profile (gen5 uses fd4b... service, gen4 6108...; suffixes exactly from versioned source table):

1. Preconditions: BLE on, permissions granted, band not actively connected elsewhere, no busy band job. Then bounded service-filter scan and select by explicit user choice; persist selected identity.
2. Connect transport. Validate service and command/events/data characteristics. Gen5 negotiates up to MTU 247; failure is allowed if minimum frame exchange is possible. Advertised battery service is not trusted as live battery (source observation says fixed 100% in that path).
3. Read bond state; obey measured generation-specific order. When OS dialog is needed, show a clock-limited instruction and classify failure reason, no silent auto-retry. Selecting "Open Bluetooth settings" only works if `GetVersion` proves server support; don't promise AOSP pairing on current v610.
4. Subscribe in command response → optional fault → data → events order (gen5 waits 600ms first; irrelevant timings tunable by profile evidence). HELLO/identity → **SET_CLOCK** (bounded drift) → confirm ready.
5. Start cursor-based/SEND_HISTORICAL_DATA. Sequential reassembler is length-based, never SOF-resync on corruption; verify size CRC8 and padded-inner CRC32; tolerate command interleaving.
6. On HISTORY_END token, transactionally store validated rows + cursor+generation/firmware provenance, then ACK `HISTORY_RESULT_OK` with verbatim token. On low space, timeout, disconnected, failure or duplicate marker, no success ACK. Resume from stored cursor with no successful-loss and bounded repeat duplicates.
7. Live HR is bounded to the visible screen, turn off optical/high-frequency capture when leaving unless a later mode justifies it; high-rate IMU/raw real-time never persisted.
8. Stop and release all GATT resources on disconnect/cancel. Reconnect jitter/backoff is bounded by explicit user selection. Battery/status surfaced from model reads, not from guessed ElapsedRealtime.

The first logs must show raw hex only into protected on-device diagnostics with an export switch. No permanent raw archives of UID/health payload to logcat by default.

## 5. Product surface

- **Connect/Repair** — selection, bond progress, firmware/availability and specific help (another client, permissions, restricted). Last successful sync + current attempt + failure/retry, no generic spinner.
- **Today** — band/battery only if known, live HR screen, latest complete local day plus first available metrics, explicit Sync now, relative staleness and incomplete flags.
- **Week** — daily rows of HR, nightly RMSSD/RHR, sleep and eventually recovery/strain; selected-day detail. No graphs requiring dense colored labels; wheel pointer/card and big mono number states.
- **Settings** — auto background consent/interval (only after proven), raw retention/bounded storage, clear-sync data with warning (not bond), licensed sources/about. No generic Medical Readiness claims. No nutrition/GPS/voice/alarm/wake/stress/ECG.

First useful slice ends **L3** at real gen5 bond + history + atomic recovery. Later metrics and background cannot hide this partial state as app done.

## 6. Sequencing → specifications → cards

| ID | Change/content | Preconditions/evidence to review |
|---|---|---|
| **SDK-0** | `add-connected-device` in `gavdevs/light-sdk`: preserve existing fork changes, add policy/service/observer and tests; evaluate merging upstream 0.4.7 separately, no destructive baseline rewrite | SDK tests + generated manifest + basic hardware probe scripts/readout. New SHA required |
| **L0** | `add-device-and-bond-probe`: SDK-backed LP3 scan, bond variant/log/reason capture, connect commands/HELLO/SET_CLOCK/bar drain; actual WHOOP 5.0 first, sample gen4 second if owner supplies | Owner ran phone. If restricted bond/HELLO fails, only supported state review |
| **L1** | `add-whoop-protocol`: exact protocol/generation profiles, pure JVM decoders, parity corpus/tests | All applicable 2,934 parity cases plus adversarial chunking/malformed/fallback tests; unit and license audit |
| **L2** | `add-bounded-sync-storage`: complete session, Room 1Hz/RR/cursor/days, interruption and migration; foreground service policy | Crash/failure injection and repeat sync tests; real-gen5 atomic resume + live HR, then gen4 |
| **L3** | `add-light-health-ui`: Today/Week/details/settings/repair, explicit actions, honest states, 44dp+, mode/metrics availability | Compose tests/assemble + emulator/LP3 screenshots with real local sample; release candidate not marked stable for untested device |
| **L4** | `add-metrics`: deterministic nightly RMSSD and RHR then sleep etc. Separate requirement groups: measurement known from actual source, confidence, source citation, algorithm versioning | Exact fixture from current AGPL analytics; real day comparison; no silent fallback. Can split before work if too large |
| **L5** | `add-background-lifecycle-and-release`: bounded background/alternatives after L2, device power/boot/reconnect proof, privacy/diagnostics, signed source APK, checks, community metadata | Screen-off/boot/reboot/forget reinstall/battery evidence, owner signs release. Tool Library inquiry before/parallel only, no upload without fresh authorization |

L0 is not "just UI": testing stages make unobserved SDK theory cheap. L1 can build protocol independent of phone after source entitlement checks but card remains dependency-gated in v1 as one architecture. Multiple cards may later be split once foundation exists; each card has a same-repo OpenSpec delta only, no direct edits to shared SDK pinned proposal.

## 7. Explicit out-of-scope and stop conditions

WHOOP MG ECG/Health Screener, arbitrary BLE straps, Oura/Polar/Garmin, workouts/GPS, alarms/smart wake, pairing another central, account/cloud, nutrition, AI coach, Health Connect write/export, official WHOOP tokens/bypass, unattended reboot/forget, firmware updater, a broad health platform.
Stop and ask owner if: app cannot access Android SDK radio after capability (policy); hardware only shows system-only pairing that ADB/Settings cannot resolve; gen5 all data commands fail signature; or required upstream licensing/licensing changed. Don't respond by hiding capability failures or rewriting as a plain APK without a new owner decision.

## 8. Distribution evidence

A candidate is `v0.1.0-alpha.N`, exact commit and SDK commit, debug/release signing clearly labeled, SHA256, install/uninstall paths, one-time BT grant commands (minimum required), WHOOP/firmware tested matrix, known android/policy limits, own privacy summary. Then community listing (e.g. Awesome Light) and [any] submission portal actual form values selected by owner. Light's official builder/Tool Library path is a separate validation request for upstream `connected-device` support — not something this fork can grant itself by declaring a capability.

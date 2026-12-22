# Loop — project and agent contract

Loop is a WHOOP companion for the Light Phone III. The primary device is WHOOP 5.0; WHOOP 4.0 is supported from the same versioned protocol layer. `docs/PLAN.md` is the engineering plan, `openspec/roadmap.md` sequences changes, and committed OpenSpec revisions are the only accepted implementation scope.

## Current status

**Planning only.** No application code or installable APK exists. The initial commit is a plan, not a verified build. All Kanban cards start blocked; owner movement to ready is execution authorization.

## Boundaries

- `gavdevs/loop` is **AGPL-3.0** because the protocol and selected algorithms derive from OpenStrap Edge/protocol/analytics at the versions identified in `docs/PLAN.md`. Preserve `NOTICE.md` and source attribution. Do not use `ryanbr/noop` code (PolyForm Noncommercial). OpenStrap names/assets are not product branding.
- `gavdevs/light-sdk` is the single companion SDK fork. Its app-facing primitives live in MIT SDK modules; no app-specific WHOOP code belongs there. Its uncommitted text-input/Gradle work must not be overwritten, stashed or reset.
- The app consumes `:sdk:client` through a composite, SHA-pinned checkout. `:tool` is the only Light SDK plugin module: all privileged radio work belongs in the SDK, never in tool source, hand-written manifests, reflection, or a blind separate-module workaround.
- Distribution is **dev/release-signed sideload first**. Do not claim Tool Library compatibility. Listing in a community directory is separately gated by reproducible source, signed checksums, screenshots and installation instructions. Light's hosted submission requires an upstream/merge path for the SDK additions.
- The WHOOP official app must stay disconnected; do not prompt reconnecting it or a firmware update.

## Module ownership (the first code change creates this shape)

- `:tool` — Light SDK screens, wheel/back/input, explicit sync controls, display ViewModels; no Android Bluetooth APIs, Context, receivers, services, or WHOOP knowledge.
- `:protocol` — pure Kotlin CRC/framing, generation profiles, command/control decode, and versioned record decoders. No Android IO.
- `:metrics` — pure Kotlin, deterministic nightly RMSSD/RHR then sleep/recovery/strain subset. Unknown and confidence are data, never silently zero.
- `:connection` — app-specific session policy and Room/OO storage. It drives the SDK radio/service interface through narrow contracts, not framework calls in `:tool`.
- SDK `connected-device` additions — bonding diagnostics, GATT and foreground `connectedDevice` lifecycle/boot restart support. No persistent Active/USB debug requirement in production.

## Non-negotiable behavior

1. Scan by service profile; connect → MTU/profile negotiation → diagnose/obtain bond → serial subscriptions → HELLO → SET_CLOCK → sync. Do not copy Internet claims that WHOOP needs no bonding; hardware logs settle the phone-specific path.
2. Persist decoded history plus sync cursor **atomically before sending a successful history ACK**. Never acknowledge corrupt, truncated, out-of-window or unsupported records as imported.
3. Newest-wins idempotent day/sample writes; no baseline imputation; keep algorithm version/provenance.
4. Bounded sync: no unbounded retries, battery-draining reconnect loop, or redundant raw-record retention.
5. WHOOP 5/MG firmware 50.43.1.0+ signed-token restrictions are an explicit `RESTRICTED_FIRMWARE` result, not generic "sync failed", missing data, or a fabricated metric.
6. Do not sync while another foreground connection owns the band; never claim other wearables, workout GPS, nutrition, ECG or MG-specific features in v1.
7. UI/UX targets LP3 1080×1240 e-ink: wheel reachable controls, monochrome, readable labels, no invisible gestures, 44dp minimum rows.

## Verification contract

JVM protocol parity against the licensed OpenStrap fixture corpus; storage/ACK failure tests; metric golden vectors; Compose/tool tests; `./gradlew test :tool:assembleDebug` with host JDK/SDK. Release gates additionally `assembleRelease`, copyleft NOTICE review, tested-SHA APK checksum, and emulator UI readback where possible.

Device evidence requires a human owner run with a real WHOOP 5.0 then 4.0: a recorded BLE/pairing event log, end-to-end history drain with an interrupted/resumed transfer, screen-off sync, battery/process checks, reversible reinstall/uninstall, and comparison with another OpenStrap snapshot on the same day. No such evidence exists yet.

Never merge to `main`, push, tag, dispatch or submit on behalf of the owner unless the instruction explicitly authorizes that action. `kanban_request_review` is the end of an implementation card, not owner approval/merge.

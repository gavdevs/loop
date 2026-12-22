# Loop roadmap

This starts as **5 application cards plus one shared SDK prerequisite**, all blocked. Owners move individual cards to ready. Unit tests and emulators do not complete hardware gates.

The fully reasoned plan is `docs/PLAN.md`; see AGENTS.md for safety/licensing. Each delta is frozen before its implementation card and validated independently.

## SDK-0 — `add-connected-device`

Owner: `gavdevs/light-sdk` on a new feature branch/worktree from a committed, clean parent, not the current dirty main checkout. The official upstream baseline research is `f42dc89`, fork main `e7efa62`; syncing/rebasing those must be deliberately evaluated, never stacked over uncommitted work.

Provide BLE central/radio metadata/callback and bond variant/reason observations, the generated `connectedDevice` foreground service and SDK-controlled lifecycle. Narrow public API types, no raw service/framework references to `:tool`. Include `GetVersion` fallback for `openBluetoothSettings()`. Only the essential minimum for WHOOP/Pebble probes. This is not building libpebble3 or WHOOP protocol into the SDK.

## L0 — `add-device-and-bond-probe`

Owner: `gavdevs/loop`. Create composite/pinned SDK client, application shell and hardware-intent diagnostics. Prove first WHOOP 5 scan/connection/version/bond variant/decision and explicit states. Capture only owner-controlled logs. WHOOP 4 result is recorded when available; no requirement to fabricate a second device.
Exit gate: phone/WHOOP probe report, attached log and clarified supported pairing flow, then owner review. No history app without this.

## L1 — `add-whoop-protocol`

Pure Kotlin framing/CRC, generation profiles, command/control/decoders, R24 and gen5 version strategy. Preserve AGPL provenance. Reuse the 2,934-case formal `decode_parity_cases.json` plus chunking/truncated/CRC/mixed-profile/adversarial tests. Mock binary sequences only; no radio calls.

## L2 — `add-bounded-sync-storage`

Implement session over real SDK, transactional sample+RR/cursor writes before history ACK, cancellation/ack-failure/reconnect/disconnect/backoff, bounded storage/migrations. Verify actual gen5 0.43-aware unsupported states. Then visible live-HR and displayed battery if measured properly, gen4 when hardware available.

## L3 — `add-light-health-ui`

Today, Week, day details, Watch settings/repair, screen-offs, current/stale/last-sync/partials; direct confirm permission and manual sync. No background always-on and no recovery/strain readiness claims until L4 considers metrics real. Light monochrome UI, 44dp rows/wheel/back accessible; Compose tests and screenshots.

## L4 — `add-metrics`

Only selected deterministic AGPL analytics subset: nightly RMSSD/RHR first, sleep/recovery/strain only with licensed model/output vectors and complete data, confidence, version and citation. To avoid hiding pig parag, separate per feature into further cards before implementation if needed. Never set unknown averages/hypnograms to zero.

## L5 — `add-background-lifecycle-and-release`

After L2+L3 validation: opt-in bounded automatic sync, measured screen-off/restart/app-upgrade/battery behavior. No optional CDM/BOOT/battery exceptions unless justified. Produce install/repair/privacy/LICENSE guide, signed candidate, versioned exact SDK+app SHAs, checksum and community listing material; owner alone submits/publishes.

## Not planned

All other wearable families; ECG; workouts/GPS; nutrition; social/AI; remote tokens/firmware; Health Connect exports; official Tool Library claim without upstream changes. The plan does not authorize implementation or dispatch.

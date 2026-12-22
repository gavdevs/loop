# Tasks — L5

1. [ ] After manual sync and UI acceptance, add explicit opt-in bounded auto sync. Preserve one active session, jitter/backoff, cancellation and no retry while inactive band exists. Default off. No exact-alarms or permanent scans.
2. [ ] Exercise process death, app closed/screen off, range leave/return and Bluetooth permission removed with logged outcomes. Test boot restart only if the SDK and retail phone genuinely provide permission/normal lifecycle; otherwise don't add a boot permission or promise it.
3. [ ] Exercise L0 matrix with real WHOOP 5; WHOOP4 when owner hardware available. Record disconnected/official-client contention/firmware-restricted and no-data states exactly.
4. [ ] Size/power/passive sync measurement and app transitions; remove needless perpetual FTS notification, opt-out must really stop radio worker without deleting history.
5. [ ] Update installation, third-party notices/privacy/redacted optional diagnostics, supported models/firmware, retention/migrations, dev-vs-release signing and upgrade (avoid default data deletion).
6. [ ] All module tests, OpenSpec strict, signed release from exact app+SDK pinned commits with SHA256. Report what actually ran per platform/version and do not attach empty/guessed hardware evidence.
7. [ ] Prepare community metadata/screenshots for owner rather than submit; official hosted compatibility question is a separate upstream/SDK-builder gate. No tag/release/main merge/builtin submission without explicit owner authorization.

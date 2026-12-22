# Tasks — L0

1. [ ] Create :tool with basic LightScreen/ViewModels; pin SDK-0 commit and toolchain/tool.toml records, preserve actual local WIP SDK. MVP no persistent medical data.
2. [ ] Expose bounded setup state machine with support selection by type; hide until discovered, clear username/redacted PII, identify read device compatibility.
3. [ ] Connect/read generation-appropriate HELLO and identity through SDK session; bounded set clock or literal failure status, no dummy commands/dangerous opcodes. Display attempt/category/error+reason.
4. [ ] Implement no-op/negative-state Settings handoff only if current LightOS SDK server proves support; surface timeout/hide manual OS dialog instead of claiming success.
5. [ ] Tests: state coverage including unsupported errors, :tool:assembleDebug and OpenSpec strict. Read logcat/device artifacts themselves (no scanning secrets by default).
6. [ ] Owner-assisted hardware proof on first WHOOP 5.0, recording firmware/bond/commands/firmware restriction. Repeat WHOOP 4.0 when provided; leave pending if absent, do not claim success.
7. [ ] Write docs/reports/probe-YYYY-MM-DD.md with actual evidence plus release-stage decision; request review, no merge/dispatch.

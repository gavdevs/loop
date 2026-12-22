## ADDED Requirements

### Requirement: Protocol parsing is generation-aware and deterministic
Parser SHALL use selected generation/profile, return typed valid/unsupported/corrupt outcomes without IO/environment dependencies and cover actual gen4/gen5 record versions in scope.

#### Scenario: byte Random chunk-input
- **WHEN** identical valid message history chunking boundaries range every byte
- **THEN** parser yields same successful record after length-based assembly, checks both envelopes, never SOF-resyncs inside body.

#### Scenario: Unknown firmware record version
- **WHEN** version exists beyond known table
- **THEN** do not decode using older layout or zero-placeholder, return Unsupported with recorded version and allow SYNC cursor failure policy to decide safe stop.

### Requirement: History batches preserve sample/beat values and bounded primitives
The layer SHALL identity full historical samples and RR beats with typed timestamp/counter/provenance, and SHALL exclude live high rate optical/IMU from historical persistence expected use.

#### Scenario: matcher runs official corpus
- **WHEN** consumed bytes correspond to the correctly proven applicable fixture
- **THEN** every expected field equals decoder output as exact canonical expected including unknown or confidence fields; mismatch causes test exit.

### Requirement: Command builders cannot destructive-brick accessory
Only required safe protocol operations SHALL exist. Bind generation profiles/opcodes to commands rather than accept arbitrary tool/ untrusted opcode input.

#### Scenario: destructive opcode vocabulary check
- **WHEN** the command vocabulary is inspected
- **THEN** firmware-write/reboot/erase-forget/force-trim family is unavailable from :tool or metric calls, and generation mismatch returns `WrongProfile`.

### Requirement: Licensing lineage is source-bound
All code/test fixtures derived from OpenStrap AGPL SHALL retain relevant source/version/copyright and be distributed with AGPL source-compatible notices; no source from proprietary/noop enters.

#### Scenario: source release audit
- **WHEN** packaged source is inspected at review
- **THEN** LICENSE/NOTICE/source origin list and retained fixture license link exist, no disguised OpenStrap trademark or binaries added.

## ADDED Requirements

### Requirement: Automatic synchronization is opt in and bounded
Auto sync SHALL stop on disabling flag/error limit/band not available, not duplicate manual connection, and expose its last attempt regardless UI foreground.

#### Scenario: Phone leaves band range then returns
- **WHEN** next permitted bounded attempt runs
- **THEN** reconnects safely only to selected known band, syncs cursor then re-entering sleep. No exponential-invasive endless scan, screen not woken by alert.

### Requirement: Lifecycle claims SHALL occur only when supported on target device
Loop SHALL keep manual-only mode as a complete valid state when OS foreground-service/boot restrictions prevent the promised background behavior, rather than attempt privilege escalation.

#### Scenario: impossible background-start or rebuilt process
- **WHEN** the service start is rejected or the process is rebuilt
- **THEN** render accurate interrupted/disconnected or rebuilding state, then restore from a stable persisted identifier only when the SDK supports and the retail LP3 proves resume. Do not infer headless resume from a unit test.

### Requirement: Release identifies exact source and actual tested limitations
Candidate package MUST be release-sign labeled with app+SDK source revisions, version, reproducible SHA256, installing minimum authority and unit/device evidence.

#### Scenario: candidate review
- **GIVEN** signed APK and source at same app SHA
- **WHEN** owner tests install/reinstall/candidate with privacy/licenses/known unsupported models
- **THEN** source copy can meet AGPL, install preserves compatible existing data, correct grant/disable conditions documented; submission itself separate owner decision.

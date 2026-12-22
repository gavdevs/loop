## ADDED Requirements

### Requirement: WHOOP discovery is bounded and supported-specific
Loop SHALL scan discoverable WHOOP 4 and 5/MG services using SDK given contracts and allow user selection, without silently accepting unrelated devices.

#### Scenario: Multiple peripherals available
- **WHEN** one WHOOP and other BLE devices advertise
- **THEN** show only supported matched devices, let user choose and never switch to a stronger advertise unrelated service.

#### Scenario: blocked radio or denied permission
- **WHEN** radio is blocked or permission denied
- **THEN** stop at the permission/radio state, offer retry/settings if available and explain unavailable progress otherwise with no background scan.

### Requirement: Bond and handshake state are externally truthful
Loop SHALL report actual bond variant/reason, HELLO identity/firmware, set-clock outcome and up-to-date last-attempt state, including missing OS response.

#### Scenario: WHOOP 5 cryptographically restricted with old app token
- **WHEN** real connection completes but firmware rejects data access commands
- **THEN** show RESTRICTED_COMPATIBILITY and guidance to consult known compatibility, not generic connecting/success/recovery values.
- **AND** don't obtain signed token or reconnect official app without owner decision.

#### Scenario: platform bond prompt absent or PIN variant
- **WHEN** timeout or recorded user-entry required occurs
- **THEN** show allowed app PIN form for permitted variants vs manual system-pairing instructions for OS-only/no bond, and stop bounded attempt awaiting decision.

### Requirement: Probe contains no health sync false promise
The L0 probe SHALL only establish minimum handshake/identity/drain-capability check and not expose fabricated history metrics or device general compatibility.

#### Scenario: end-to-end probe hardware report
- **WHEN** owner supplies logs for each test device generation
- **THEN** annotate SDK/server version, firmware and observed success/restriction plus reproducible commands. If other generation unverified, matrix says not tested rather than supported.

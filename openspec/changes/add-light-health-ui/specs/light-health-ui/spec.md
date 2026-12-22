## ADDED Requirements

### Requirement: Health state is distinguishable from connection state
Every rendered health value SHALL come from real stored/local computation with time/source/coverage, never infer connected=healthy and never display zero as unavailable.

#### Scenario: connected but firmware restricted
- **WHEN** connection succeeded but no legitimate historical payload is available
- **THEN** Today reports meaningful restricted/no-data state and no % scores/dose recommendation.

#### Scenario: newest sensor stream started while historic today incomplete
- **WHEN** the newest live stream begins with incomplete historic data
- **THEN** visually separate visible near-real-time HR from daily summary showing latest completed/sync portion and sync status.

### Requirement: Navigation and sync are accessible on Light Phone
Core UI SHALL monochrome simple Light design, at least 44dp rows, reachable controls, no hidden gestures only.

#### Scenario: wheel/back through stop+repair live
- **WHEN** user opens two inner screens and stops/disconnects then back navigates
- **THEN** return state remains valid with explicit signal and pending indicator not blocking wheel navigation/one-way trap.

### Requirement: User controls data and no false preference
Loop SHALL provide correct storage clearing confirmation, known device identity and available activity actions without implying unimplemented auto export or pass-through background state.

#### Scenario: clear synced data
- **WHEN** confirm specifically requested
- **THEN** clear samples/derived/cursor/selected records with outcome but don't silently disable BT bond/permissions, log event in redacted form.

### Requirement: UI remains useful and honest on error paths
UI SHALL preserve latest actual measurement through transient unavailable state and show actual reason/time.

#### Scenario: connection retry exhausted
- **WHEN** connection retry is exhausted
- **THEN** stop perpetual spinner, preserve valid previous summary with stale marker and allow Retry/settings without falsely saying synced now.

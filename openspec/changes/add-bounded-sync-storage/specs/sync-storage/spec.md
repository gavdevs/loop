## ADDED Requirements

### Requirement: Successful history ACK proves durable data
Database SHALL write samples+beats+coverage+sync token/cursor atomically before sending success acknowledgment for a given HISTORY_END marker. Failures and unsupported decoded messages SHALL NOT send success for those records.

#### Scenario: Crash after commit before ACK
- **WHEN** app process dies following transaction commit
- **THEN** resume safe cursor, tolerate redelivery idempotently and show only actual completed batch with no duplicate new records.

#### Scenario: Decode or commit fails
- **WHEN** truncated/unknown bytes or database I/O failure prevents full validated batch
- **THEN** abort/stop without success ACK, record result and state, disconnect bounded and allow resume without loss/silent 0 metrics.

### Requirement: Synchronization has one owner and bounded resources
Only one connect/session coordinator SHALL act on band, message queue and idle/autoretry at once. Every operation SHALL have cancellation/timeouts/retry limit and clean teardown.

#### Scenario: open screen requests live during historical sync
- **WHEN** the foreground opens a live request during history
- **THEN** don't collapse two command consumers; show queued/sequenced status or explicitly switch worker before job, preserving durable cursor and no message reorder.

#### Scenario: band not worn/drop/reconnect
- **WHEN** the band is removed, drops, or reconnects
- **THEN** stop live successful temporal claims, display disconnected and stop queued background radio retry at configured bound.

### Requirement: Health data includes coverage/provenance
Loop SHALL store band generation, firmware/version compatibility marker, last success/attempt and sample time, not infer unavailable records or service battery figures represent newer real status.

#### Scenario: firmware-restricted gen5 returns no packets
- **WHEN** confirmed through L0/L2 command outcome
- **THEN** status states firmware restriction and Today reports no local measurement available, without misleading reset cursor/unlocking token.

### Requirement: Schema upgrades preserve user data
The app SHALL version schema with tested paths and retain raw only necessary bounded samples/rr/aggregates, not archive unbounded optical/IMU.

#### Scenario: installing candidate upgrade
- **WHEN** prior synced sample exists then Room migration runs
- **THEN** samples/cursor migrate exactly with missing values explicit; no nuke-and-redownload required. Deleting data is separate explicit action, not unexpected side effect.

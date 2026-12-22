# Add bounded sync and device persistence (L2)

## Why

Protocol validity is not database durability. WHOOP band trims only acknowledged batches; correctness requires rows+cursor commit before ACK. Adult waveform UI claims none until durable data exists.

## What

Versioned Room entities: Band/Device/Profile/FirmwareCompatibility, SyncCursor, DecodedOneHz and RR, Coverage/attempt diagnostics, Materialized Day summary baseline when L4 later writes; migrations no all data wiped as repair. Queue-driven connect/setclock/history/drain ack/reconnect. Limited per-minute/day maintenance replaces bulky archive. Live session separate and visible-only for now.

## Out of scope

Cloud service, exports, all raw optical/IMU, arbitrary background priority/qos, body measurements. Later auto scheduling and scoring require actual L2 sync.

## Acceptance

Inject crashes before/after tx/ACK; no effectively final ACK precedes commit. Reconnect idempotency. Deleted corrupted block remains durable repairable as failed not imported zero. Memory overflow queue skills avoid duplicate/subscription reconnect. Initial v5 real gen5 data drains/repeats, L0 identifies rest restriction states.

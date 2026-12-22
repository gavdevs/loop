# Tasks — L2

1. [ ] Create :connection with exact :protocol usage and Room schema/migrations, privacy boundaries and persistence test setup. `:tool` no raw Room or command access, only Flow DTO/control contract.
2. [ ] Implement connection/state machine exact profile handshake/capabilities/serialized subscriptions from L0, clock check and supports data.
3. [ ] Implement history command lifecycle, sequential ACK token, crossing between data/events/commands, transactional bytes/decoded batch cursor+coverage+attempt/provenance before success token. Make duplicate and coming-newest insert idempotent.
4. [ ] Implement safe cancel/interruption/corrupt/partial timeout/no-space/no-retry-forever with resumable log/error, auto disconnect; unknown firmware version stops before acknowleding unknown records.
5. [ ] Live HR on open only with bounded stop/optical shutdown; nonpersistent accelerometer/raw stream.
6. [ ] Bounded retention and rollup/daily summary tests; no extensive profile or personal cloud exporter.
7. [ ] Unit+fuzz+fault injection tests before/after TX/ACK; real WHOOP 5 session/history interruption/resume evidence, then WHOOP4 matrix if available. Run module gates/compile, record current device caveat, request review.

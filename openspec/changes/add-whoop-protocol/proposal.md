# Add WHOOP protocol core (L1)

## Why and what

Port only needed current OpenStrap protocol: framing/CRC/length reassembly, gen4/gen5 GATT profiles, safe command/control, R24+version strategy/live decode/gen5 v18 etc. Reuse authoritative 2,934-case corpus with AGPL attribution; no Android dependencies. Log unknown/corrupt as unparsed not zero.

## Out of scope

Metrics, database, radio-side operation, HealthConnect/GPS, ECG/labrador and other wearables. NOOP source. Dangerous opcodes firmware/forget/power control not included.

## Acceptance

All applicable fixtures port with proven source and exact differences justified, no invalid observation silently dropped without result. Invariant/adversarial chunking, mixed responses, wrapping/unsigned parsing, wrong profile, truncated record, unknown versions CRC failure. Tests run on JVM independent of radio.

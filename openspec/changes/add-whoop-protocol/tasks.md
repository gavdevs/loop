# Tasks — L1

1. [ ] Create :protocol Kotlin/JVM and typed base model/results, retain exact source hashes/copyright/license/NOTICE and identify each adapted family. Produce not-phone required protocol golden runner.
2. [ ] Port framing envelope, both CRCs, length reassembler with chunk split and resynchronization error behavior.
3. [ ] Port gen4+gen5 profiles/opcodes/events and minimum HELLO/R24/live4/R10/compact5decode. Add dangerous-command exclusion tests.
4. [ ] Port gen5 record reader/strategy for used v18/v20/second downstream requirements. No partial-bit field valid sample if version unrecognized. `research/PROTOCOL.md` (MIT) may resolve disagreements but don't mix unverified envelope.
5. [ ] Copy licensed `decode_parity_cases.json` test corpus with documented copyright origin/current revision and execute all applicable cases, skip only version families explicitly not required with classified report not hide them.
6. [ ] Add determinism/roundtrip/adversarial negative vectors and no version promotion across hardware fixture. Document statistics passed/fails/unsupported.
7. [ ] `openspec validate --all --strict`, :protocol:test, :tool:assembleDebug. Report no device completion claims.

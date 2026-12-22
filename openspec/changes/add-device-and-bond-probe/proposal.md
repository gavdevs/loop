# Add device and bond probe (L0)

## Why

The SDK can open only what Android exposes; current WHOOP firmware can connect while delivering no data. Before protocol port, prove what the exact band/LP3 pair does.

## What Changes

Create composite build consuming SDK-0 by exact SHA, basic Light UI with setup/tag pair-start/Stop/log states, and a diagnostic card that shows generation/model/firmware/battery if responsibly known, cloud-disabled. Bond/name selection manual, no background auto-connect or long retention. Read connectivity command reply and SET_CLOCK response. No actual history feeding until L1+L2.

## Impact

`gavdevs/loop` :tool baseline/module outline, record connection version, physical probe report; SDK only via SDK-0 given. New build files are implementation not pre-created by planning commit.

## Out of scope

Protocol decode beyond HELLO/identity minimum, persistent health, official app account/services, gen5 signed-token mimicry, non WHOOP devices, boot/resume scheduling. No shell/runtime privileged hacks.

## Acceptance

Owner executes the real hardware tests: scan shows only supported service classifications, result includes state/bond/variant/reason, system response captured safely, SET_CLOCK known outcome; distinguish no peripheral, denied radio, unbondable and restricted firmware. Reports raw versioned state and failed scenarios. Hardware cannot be called passed because emulator renders.

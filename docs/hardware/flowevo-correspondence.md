# FlowEVO calculator correspondence

The sibling `evo-jailbreak` project supplies recent OS 7.1.0.4421 calculator
observations relevant to this emulator. They are owner-reported screens and
behavior, not device traces. Keep them separate from guest firmware evidence.

| Behavior | Physical report | Emulator check | Accuracy status |
| --- | --- | --- | --- |
| Long loading-screen boot | SmartPad hook and theme gone; archived `EV2CODE` and `EV2DATA` retained | `demo/flowce/validate_phase7_coldboot.py` in `evo-jailbreak`; core `power_cycle_keeps_nv_and_restarts_the_rest` | Matches visible retained flash and cleared RAM; off-time threshold unverified |
| 431,044-byte OS allocation | `NATIVE 42`, normal SmartPad, `NATIVE 91`, normal SmartPad | `demo/flowce/validate_owned_arena_callback.py` and the bounded kit | Matches one short allocation/release cycle; long-session behavior unverified |
| 2,025,399-byte module upload | `XIPCHK` returned `NATIVE 42`; SmartPad was normal | `demo/flowce/validate_xip_transfer_probe.py` checks present, missing and shifted Archive placements | Matches transfer and full-image hash readback; native execution unverified |

The [isolated long transfer GET discrepancy](usb.md) is a different USB
operation from the reported module upload. Do not adjust USB behavior based
on the module result alone.

The FlowEVO `--unmapped-out` capture after its answer-form replay contains
11 distinct addresses. Guest firmware read `0xE0000E80` 133 times.
[Arm identifies this address as ITM_TCR](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/trace-cortex-m-software-with-the-instruction-trace-macrocell-itm);
the current CPU model
returns zero and records an unimplemented PPB read. This is a concrete
modeling gap, but the real calculator's ITM configuration and read value are
not measured. Keep the diagnostic visible until a register model can be
justified by hardware or firmware evidence. The other observed misses
include the deliberate external PPB access documented in `security.md`.

When new FlowEVO calculator results arrive, compare the same guest sequence
and record exact key sequence, OS version, saved state/flash hashes, screen
result, reset count and device register trace. Change the emulator model
only for a reproducible difference, and add a core regression alongside the
FlowEVO replay.

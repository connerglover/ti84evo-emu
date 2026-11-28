# FlowEVO calculator correspondence

The sibling `evo-jailbreak` project supplies recent OS 7.1.0.4421 calculator
observations relevant to this emulator. They are owner-reported screens and
behavior, not device traces. Keep them separate from guest firmware evidence.

| Behavior | Physical report | Emulator check | Accuracy status |
| --- | --- | --- | --- |
| Long loading-screen boot | SmartPad hook and theme gone; archived `EV2CODE` and `EV2DATA` retained | `demo/flowce/validate_phase7_coldboot.py` in `evo-jailbreak`; core `power_cycle_keeps_nv_and_restarts_the_rest` | Matches visible retained flash and cleared RAM; off-time threshold unverified |
| 431,044-byte OS allocation | `NATIVE 42`, normal SmartPad, `NATIVE 91`, normal SmartPad | `demo/flowce/validate_owned_arena_callback.py` and the bounded kit | Matches one short allocation/release cycle; long-session behavior unverified |
| 2,025,399-byte module upload | Initial `XIPCHK` pass report was corrected: the module had not installed. TI Connect Evo called it invalid; WebTILP transferred it without warnings. `XIPALN` then returned `NATIVE 40`, and SmartPad was normal | `demo/flowce/validate_xip_alignment_probe.py` checks present, missing and shifted Archive placements | Physical and guest readback agree on one full-image FNV match at address mod 4 = 0; TI Connect Evo's rejection is a host-client difference |
| Full-image first key | `FLOWRUN` returned `NATIVE 42`; SmartPad showed the FlowEVO splash; pressing 5 caused a black screen, TI startup and `RAM Cleared`. An earlier cos press was recalled with the same result. SmartPad recovered and the large carrier remained listed | `demo/flowce/validate_flowevo_splash_keys.py` reached the editor after both keys with zero resets; `validate_flowevo_hardware_launcher.py` also traced native `main1` and normal Quit | Emulator misses a physical failure after splash; the failing device or CPU path is not yet known |
| Splash-exit isolation | `SKIPRUN` returned `NATIVE 42`; SmartPad showed the splash; pressing 5 again cleared RAM, then normal Home returned | `demo/flowce/validate_splash_exit_isolation.py` skipped exactly one native call, accepted 5, reached editor and normally quit; unpatched control entered the call | The removed call alone does not explain the physical reset; the emulator mismatch remains |
| Post-splash cleanup checkpoint | Not run on hardware after the two first-key RAM clears | `demo/flowce/validate_post_splash_checkpoint.py` branches from the first call after splash return to normal cleanup, releases the OS allocation, and reopens usual SmartPad with zero resets | This creates a narrower physical comparison; it does not identify or fix the emulator mismatch yet |

The [isolated long transfer GET discrepancy](usb.md) is a different USB
operation from the module upload. The large-file rejection was observed in
TI Connect Evo before the WebTILP transfer; do not attribute it to the
emulated calculator USB device without a matching client trace.

The earlier FlowEVO `--unmapped-out` capture contained 11 distinct addresses.
Guest firmware read `0xE0000E80` 133 times.
[Arm identifies this address as ITM_TCR](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/trace-cortex-m-software-with-the-instruction-trace-macrocell-itm).
The CPU model now exposes a known zero read for this register because the
emulator has no ITM trace sink. Writes remain unimplemented and logged, so
trace activation is not falsely claimed. A fresh boot of OS 7.1.0.4421 from
the same FlowEVO flash reached idle with zero resets and **10** unmapped
addresses; ITM_TCR was absent from that report. All 17 `armv8m` library tests
and the FlowEVO answer-form replay passed after the change. This improves
guest-facing PPB diagnostics without establishing the physical calculator's
ITM configuration or read value. The remaining misses include the deliberate
external PPB access documented in `security.md`.

Reproduce the bounded fresh-boot check with a provisioned flash containing
the OS image (replace the paths with your own):

```text
evo-cli run TI84Evo_Bundle_7.1.0.4421.84b2 --flash-file calc.flash \
  --max-cycles 3000000000 --unmapped-out unmapped.md
```

When new FlowEVO calculator results arrive, compare the same guest sequence
and record exact key sequence, OS version, saved state/flash hashes, screen
result, reset count and device register trace. Change the emulator model
only for a reproducible difference, and add a core regression alongside the
FlowEVO replay.

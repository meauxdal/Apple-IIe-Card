# Admitted non-keyboard dispatch over live PDS

Original CODE 5/6 now continue admitted polls 4 and 7 through event types 1,
2 and non-special 11, the original handler-mask loop and its live register
tail. Each event visits all 24 masks in descending order and calls slots
20, 7 and 0. Type 11 uses message `$0000FF41`, excluding `$00027F7F`.

| Driver | Event | Dispatch and live tail | Missing-handler control |
| --- | --- | --- | --- |
| CODE 5 | 1 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/results-5-1.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/control-5-1.json) |
| CODE 5 | 2 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/results-5-2.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/control-5-2.json) |
| CODE 5 | 11 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/results-5-11.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/control-5-11.json) |
| CODE 6 | 1 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/results-6-1.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/control-6-1.json) |
| CODE 6 | 2 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/results-6-2.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/control-6-2.json) |
| CODE 6 | 11 | [pass](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/results-6-11.json) | [detected](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/control-6-11.json) |

The original `$2846` polling call selects `$24AA`; event dispatch is not
substituted by a direct call. The modeled `$A031` source checks D0=`$FFF7`
and A0=`$2FF720`, then supplies the complete 16-byte record with fixed
time/location and zero modifiers. The fixture initializes masks, handler
pointers and context pointers after original VBL/Time Manager installation.
Callbacks remain synthetic `MOVEQ #-1,D0; MOVEQ #-1,D3; RTS` stubs, as in
the [direct dispatch fixture](../card-event-paths/REPORT.md). Checked call
registers include event type, encoded slot, loop index, pointers and stack.
The original loop preserves event type/index across callback clobbers.

Each positive checks six calls in order 20/7/0/20/7/0 and 48 mask probes.
Both completed event worlds, the original per-event counter increment,
return PC/stack/A5/A6 and unchanged callback bytes pass. Original `$2610`
BFINS reads/writes command `$88` through PDS; `$2634` BCLR changes control
`$EA->$6A`. Subsequent timer polls preserve the cleared bit 7 while toggling
bit 6, and the second event retains `$6A`. The command and control pairs
are checked against exact requests and live readback. Held PDS cycles admit
one transaction each; no keyboard side-effect pulse is permitted.

All seven installed VBL/timer pairs retain their cadence and handshakes.
Positive cases forward 105 checked transactions. Both pixel-gated card ACKs,
both RTIs, framebuffer/CODE/conversion-buffer preservation and all 256 KiB
of native memory comparison pass. Drained accounting remains 18,052 CPU
completions, 1,388 committed writes and 19,325 backend operations.

Controls skip only the first event's original `$25D8-$25DB` call at slot 7.
The unchanged driver snapshot and `$2025D8->$2025DC` PC pair are checked.
Slots 20 and 0 still execute with checked registers; slot 7 has no capture,
and the complete pre-tail world and stub bytes remain correct. The oracle
rejects the missing callback after 64 transactions, before forwarding the
first command read. Both card ACKs precede the fault. Controls do not claim
a completed event tail or drained finish; original software does not itself
reject the omitted callback.

OS event production, callback scheduling/preemption, actual handler
installation and peripheral effects remain modeled or unqualified. Type 7,
special type 11 and null-handler error dispatch remain open. The inherited
display/resource/UI fixtures and zero device countdowns retain their limits.
Production RTL, MacLC and sys are unchanged; no Quartus build was run.
Each result pins inputs and generated sources plus all run-file hashes.
Captures remain under ignored `local/experiments/card-event-paths-live/`.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-event-paths-live/run.py --driver 5 --event 1
```

Use `--driver 6`, `--event 2`, `--event 11` or `--control` for the other cases.

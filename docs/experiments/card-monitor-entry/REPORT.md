# Normal monitor entry and first service

2026-10-24. A separate candidate executes original Startup 2.2.1 monitor bytes
from reset `$FA62` through the first `$02,$01` service at `$FBDD`. The original
102-byte D1 NMI receiver saves state through `$C078-$C07C`, extracts service
ID 1 from the interrupted instruction and reports it through `$C07D`. Real PDS
read/ACK transactions release the report; the receiver restores A/X/Y, flags
and SP and executes RTI to `$FBDF`. The candidate stops at that next SYNC.

[prepare.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-entry/prepare.py) extends the deferred-reset candidate with a fixed
internal-ROM view, full D1 receiver window, saved-register latches and ordinary
display-status reads. It reuses the tested display-state component and retains
paced CPU sampling, native SDRAM, contention and reset behavior. All generated
sources remain in its own ignored directory; earlier candidates are unchanged.

## Verification

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-entry/run.py) passes four runs: normal/fast scheduling and clock phases
2/7 ns. Every run completes 1,513 CPU cycles, 1,577 backend operations and 109
physical RAM writes. The three ordered captures are reset `$FFFC`, display
switch write `$C00E` and service report `$C07D` with data 1. The instruction
trace starts with the original CLD at `$FA62`; the report occurs at cycle 1,479.
Minimum completion gaps remain 31/17 system clocks. One NMI and one RTI occur.

Checks cover saved registers, exact service operand/return PC, flags and stack
restoration, and independently specified initial monitor state: `$32=$FF`,
`$48=$00`, output vector `$36/$37=$FDF0` and input vector `$38/$39=$FD1B`.
All 256 KiB are compared for transport consistency, with a shadow updated from
completed CPU stores. This checks memory delivery and firmware preservation;
it is not an independent architectural oracle for all resulting RAM bytes.
The host/floppy private-response, refresh, physical-commit, exact-once, response
backpressure and native-rearm monitors remain active.

[check_controls.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-entry/check_controls.py) rejects common-monitor vector selection
in place of D1 vectors, and a corrupted saved-A read during receiver return.
Binding/card Verilator `-Wall` passes with the existing filename, unused-signal
and unconnected-output exclusions. Default-rate full-bench lint has only the
two existing controller width warnings. Icarus executes both rate selections.
Results JSON files record source, asset, capture and instruction-trace hashes.

## Explicit model boundaries

The snapshot preloads original Monx 2606, 2607 and 2611 bytes at candidate
physical `$20000`, `$25000` and `$27FFA`, checked against the firmware inventory.
This follows the recorded host destinations but does not execute normal Monx
upload or prove physical routing. C100-FFFF reads use a fixed internal monitor
view when language-card RAM is not selected; D1 receiver reads temporarily
override D000-D065. Full slot, D1/D2 and ROM-switch routing remain open.

Inactive game inputs and floating-data value zero are explicit model parameters.
Ordinary display switches/status use actual completed state; `$C02B` has raw
readback only, without inventing its remaining physical control effects.
Host control 3 suppresses display RAM traps for this entry test. The harness
acknowledges the captured switch and service report; no Macintosh runtime
dispatcher, rendering, sound or return-register modification is executed.
These are necessary limits on the result, not original-card compatibility.

Next: recover the original Macintosh runtime dispatch for this service and
extend beyond the first return while qualifying the required mapping and I/O.
Full Startup, normal disk service, hardware timing and CPU reuse permission
remain unresolved. MacLC/sys and original assets are unchanged; no Quartus
build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-entry/run.py --fast 0
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-entry/run.py --fast 1
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-monitor-entry/check_controls.py
```

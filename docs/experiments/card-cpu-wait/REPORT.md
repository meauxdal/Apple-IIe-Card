# CPU pin sampling through waits

2026-10-24. [card_wait_cpu_bus.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-wait/card_wait_cpu_bus.sv) reuses the unchanged
archived WDC CPU/ALU pair and frozen ordinary banking module. The CPU already
samples IRQ/NMI on `ce` through `stall`, RDY-low and WAI; its sequencer advances
only when RDY is high. The new wrapper uses that existing behavior instead of
emulating interrupt entry or changing the CPU. Prior wrappers remain frozen.

The existing fractional pacer now supplies a free-running sampling tick at the
configured 1.02/1.9 MHz rates from 65 MHz. Each tick reaches CPU `ce`, including
while memory is late, WAI or STP is active. RDY allows a bus cycle to advance
only after its backend response, or permits an internal WAI wake step. WAI
internal steps issue no backend request and no `completed` pulse. STP remains
inside the original CPU's reset-only exit gate.

`valid && ready` commits exactly one backend operation. An early response is
buffered, `valid` drops, and `completed` advances the CPU/banking on a sampling
tick. Address, direction, data and SYNC remain held until that completion.
Read completion uses the buffered byte even after live backend data changes.
A late response waits for the next tick; it never creates an extra CE or
catch-up burst. `fast` is sampled at ticks, including during waits, so a rate
change starts a fresh interval there. These are scheduling policies, not
recovered Gemini clock or speed-switch behavior.

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-wait/run.py) passes 15 directed programs at each rate using the real local
CPU sources. Tests cover masked IRQ WAI resume without vectoring; unmasked IRQ
and masked/unmasked NMI WAI entry/return; IRQ/NMI sampling during held reads
and writes; and STP remaining stopped under both pins until reset. Handler
counters, marker stores, vector fetch counts, bus stability and accepted versus
completed counts are checked. All stop points drain the response buffer.
Live read data is poisoned after acceptance to check buffered delivery.

Reset tests cancel held reads/writes and buffered CPU responses. An already
committed backend write survives reset and the restarted instruction commits
its own separate write once. Reset suppresses requests/completions immediately
and clears CPU/buffer state on a clock edge. The external backend must cancel
or drain earlier in-flight work before reset/restart; no stale-response tag or
CDC/reset barrier is added here. Keep writes committed before reset.

A one-sampling-edge NMI low pulse wakes WAI and vectors once. A low/high pulse
wholly between sampling ticks is ignored. The archived CPU pipelines NMI edge
detection and IRQ levels on CE; NMI pending is visible after a later tick, and
IRQ's mask/polling latency remains the original CPU's behavior. Callers must
provide synchronous, clock-domain-safe pins: NMI low and the intervening high
must each cover a sampling edge. IRQ is a level; the interrupt tests hold it
until vector entry, apart from the masked WAI wake test. No asynchronous pulse
stretching or electrical minimum width is established.

The deliberate control that removes WAI's independent RDY allowance times out.
Verilator `-Wall` passes with the existing frozen-source filename and empty-pin
exclusions. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-wait/results.json) records all outcomes and input hashes.
The CPU/ALU hashes match the original archive pins; their reuse permission
remains unresolved. No source redistribution, opcode-wide qualification,
silicon interrupt-latency claim, physical CDC/timing claim, card integration,
sys/MacLC changes or Quartus build is made.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-wait/run.py
```

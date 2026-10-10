# CPU completion pacing

2026-10-24. Isolated RTL now spaces CPU completions for configured 65 MHz input
and 1.02/1.9 MHz rates. This is an experimental scheduling policy, not a
recovered clock divider or guest speed-register implementation. Existing card
RTL, hardware projects, MacLC and sys are unchanged.

`card_cycle_pacer.sv` uses fractional intervals: 63/64 clocks in normal mode and
34/35 in fast mode when work completes on time. A late response completes when
available, then starts a fresh interval; missed cycles never produce catch-up
bursts. The external `fast` input is sampled at reset and completion. A mode
change starts a fresh interval after that completion. Parameters must be positive
signed integers, with both rates no greater than `CLOCK_HZ`.

`card_paced_cpu_bus.sv` wraps the frozen CPU bus. Its `valid && ready` commits
one backend access. An early response is buffered, suppressing further backend
requests until the separate `completed` pulse advances the CPU and banking.
Address, direction, write data and SYNC remain held through that pulse. Reads
use the buffered byte even if live backend data changes. Reset discards the
buffer; writes committed before reset remain committed. The external backend
must cancel or drain old in-flight work before reset/restart, as with the frozen
bus. This wrapper is not a direct replacement in `card_candidate`: trap release,
CPU counters and other side effects must use `completed`, not backend `ready`.

The short `run.py` suite passes:

- Fractional-rate counts, delayed completion, no catch-up, mode-change boundary
  and reset checks; buffered-data and response-cancellation checks.
- Eight actual-WDC diagnostic runs through `$201D`: both original Startup forks,
  both rates, immediate responses and variable/1002-clock trap delays. Every run
  retains 162 backend accesses, 29 identical semantic captures, 34 writes and
  restored SP `$FD`; all 256 KiB match the independently specified final image.
  Monitors check held CPU buses and minimum completion spacing throughout.
- Standalone pacer Verilator `-Wall` without warnings. Full-wrapper lint permits
  only existing empty-pin and filename warnings in frozen CPU sources.

Diagnostic clocks use a nominal 65 MHz period rounded to the bench's 1 ps
resolution. `results.json` records source/input hashes and all run outcomes.
CPU/ALU remain unchanged, local-only dependencies with unresolved reuse permission.
There is no SDRAM contention bound, FPGA timing or historical speed claim.
WAI/STP and interrupt sampling retain the frozen CPU wrapper's limitations;
independent pin sampling and WAI wakeup remain required work.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-cpu-pacing/run.py
```

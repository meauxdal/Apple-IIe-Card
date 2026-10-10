# Assembled diagnostic card RTL

2026-10-23. [card_candidate.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-system-harness/card_candidate.sv) combines the host registers,
archived WDC CPU, ordinary IIe banking and serialized shared-memory arbiter.
Original firmware is uploaded through the RTL host interface. The CPU executes
the diagnostic prefix to $202F, where execution stops before NOP/interrupt tests.

Six runs cover both original Startup forks and three backend delay settings.
Each checks 1325 host transactions, 2578 backend operations, 1192 committed
writes, 250 CPU bus cycles, all 39 captures against measured original-host
transactions, and every byte of final 256 KiB memory. Read replies are explicit
synthetic $A5 candidates. The CPU's actual reset SP=$FD determines its stack
addresses; the instruction-level py65 stack layout is not imposed on RTL.

The backend has request backpressure, variable completion delay and held
responses. Memory responses mean committed writes. Deliberate gaps before
diagnostic host requests let the cycle-level CPU reach captures; these gaps are
not historical bus timing. [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-system-harness/results.json) records source hashes.

Focused tests prove capture suspension survives control changes, address-release
policy follows captured mode, release commits once, and reset cancels an
uncommitted report without changing RAM. Nine unsupported/halted CPU cases are
blocked before memory issue or CPU completion. Three service-data cases check
error responses, valid captured-write data and stability under backpressure.
CPU reset commands are accepted only with quiescent memory; a reset arriving
during outstanding work sets fault rather than cancelling an issued write.
Coordinated platform quiesce/reset remains separate work.

Verilator -Wall passes with explicit empty-pin, module-filename, unused-signal
and testbench blocking-assignment exclusions; all remaining warnings are fatal.
No timing, FPGA fit, full diagnostic success or physical Gemini behavior follows
from these synthetic checks. Original guest and dependency sources stay ignored.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-system-harness/run.py
```

The [two-clock platform](../card-platform/REPORT.md) adds PDS, CDC, native-port
ownership and the actual SDRAM controller. [Live original-host RTL execution](../host-harness/RTL-BRIDGE.md)
exercises this endpoint from unmodified Macintosh Startup.

# Paced native-memory card candidate

2026-10-24. A separate generated candidate integrates the existing fractional
pacer with actual WDC CPU, PDS adapter, shared arbiter and unchanged native
SDRAM controller. It reaches the original softswitch diagnostic boundary at
SYNC `$2043`. Frozen experiments, MacLC projects and sys remain unchanged.

The CPU stays in the existing 32.5 MHz system domain; SDRAM runs nominally at
65 MHz. External parameter `PACE_FAST` selects 1.02 or 1.9 MHz completion
spacing. No guest control register or historical divider is inferred.

CPU completion and arbiter response acceptance both wait for the pacing
deadline. The arbiter retains an early response and backpressures its next
request; CPU address/data/direction and response data remain stable. Trap ACKs
can release service before that deadline, but CPU banking, counters, overlay
exit and other completion effects still advance exactly once. Opcode `$02`
NMI initiation now uses the accepted CPU completion, preventing repeated or
early triggers while its opcode response is held. Display-state shadow updates
retain the prior candidate's capture-before-release behavior.

`run.py` passes eight runs: both original Startup forks, both rates, and
system clock phases 2/7 ns. Each retains all 62 ordered captures, 1,208 physical
writes, sixteen softswitch completions, one NMI, one IRQ, two RTIs and one
opcode-service trigger. All 256 KiB match the independently specified final
image and SP returns to `$FD`.

| Configured rate | CPU completions | Backend operations | PDS transactions | Minimum completion gap | Early response hold ticks |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1.02 MHz | 518 | 2843 | 1467-1468 | 31 system clocks | 6140-6197 |
| 1.9 MHz | 539 | 2864 | 1463 | 17 system clocks | 401-427 |

Hold ticks are cumulative observations, not individual-response latency bounds.
`check_controls.py` counts original `$2032` counter loads and `$2035` branches:
normal mode executes 6/7 and fast mode 9/10 in the phase-2 case. Three additional
LDA/taken-BEQ loops account for the 21 extra fast-mode CPU cycles. Ordered
captures and final memory remain identical. Bypassing the completion gate fails
the monitor at the first unpaced completion.

The replay now permits zero status while waiting: each expected nonzero status
read may issue up to 1001 additional PDS reads before failing. Normal mode needs
four or five such polls; fast mode needs none. Unexpected nonzero status still
fails immediately. This is an explicit per-replay-read harness bound, not the
original Conf helper's discarded-first-read and timeout accounting. Guest
payloads and expected transaction values are unchanged.

Existing physical-commit, exact-once ownership, held-AS, private floppy,
contention, refresh, aliases and abandoned host-read drain checks remain active.
New monitors cover minimum CPU spacing, held CPU bundles, stable responses
under pacing backpressure and matching CPU memory request/response counts.
Binding/card Verilator `-Wall` passes with the existing filename, unused-signal
and unconnected-output exclusions. Results and controls record source hashes;
generation verifies frozen inputs and reconstructs stimulus/final-memory data
against the pinned banking inputs before use.

This finite command-model simulation does not establish worst-case service
latency, sustained hardware speed, physical timing, full Startup or historical
card semantics. Arbitrary card reset with outstanding CPU memory, WAI wakeup,
independent interrupt sampling and distributable CPU licensing remain open.
No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-paced-system/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-paced-system/check_controls.py
```

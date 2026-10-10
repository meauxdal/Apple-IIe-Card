# Independently sampled paced card

2026-10-24. The generated candidate composes the existing CPU wait policy with
paced PDS/native-SDRAM service. The unchanged WDC CPU receives free-running CE
ticks at the selected rate; RDY permits execution only on a serviced cycle or
an internal WAI wake step. Banking and card side effects retain the accepted
completion gate. WAI suppresses requests without raising the card fault flag;
STP retains the bounded candidate's fault policy.

The arbiter holds early memory responses through the next sampling tick, so
this composition needs no additional CPU response buffer. Memory ownership,
physical write commit, PDS service and completion accounting remain checked.
Generation writes only its own ignored directory and verifies the frozen
softswitch closure through the existing paced generator. CPU/ALU sources and
all earlier candidates remain unchanged.

## Verification

`run.py` passes eight original-diagnostic runs: both Startup forks, both rates
and system clock phases 2/7 ns. Each reaches SYNC `$2043`, retains the same
62 ordered captures and compares all 256 KiB. Each has 1,208 physical writes,
sixteen softswitch completions, one NMI, one IRQ and two RTIs; SP returns to
`$FD`. Existing contention, refresh, ownership, held-AS and abandoned host-read
checks remain active. Binding/card Verilator `-Wall` passes with the existing
filename, unused-signal and unconnected-output exclusions.

| Rate | CPU completions | Minimum gap | Sampling ticks during held cycles | Sampling ticks during host captures |
| --- | ---: | ---: | ---: | ---: |
| 1.02 MHz | 518 | 31 system clocks | 9,737 | 9,696-9,697 |
| 1.9 MHz | 532 | 17 system clocks | 18,560 | 18,311-18,317 |

These are observed counts, not latency bounds. Free-running sampling changes
interrupt polling and memory-completion alignment relative to the prior paced
candidate; its fast-mode loop count is not an expected invariant. Ordered
captures, interrupt counts and final memory remain identical. The monitor
checks CPU CE/RDY wiring, stable held buses/responses, spacing, and matching
CPU memory requests/responses. Normal mode needs fifteen extra empty-status
polls; fast mode needs none, within the inherited bounded replay policy.

`check_wai.py` passes four synthetic programs through actual card host commands
and the shared arbiter, using an 80-clock delayed word-memory backend. At each
rate, WAI stays idle for eight sampling ticks with no requests or completions.
A host-command IRQ wakes masked execution without vectoring; an unmasked IRQ
vectors once and returns once. Marker bytes, restored SP, reset capture and
backend request/reply counts pass. Removing WAI's independent RDY allowance
causes the expected watchdog failure.

`check_native_wai.py` now passes eight WAI runs through actual PDS strobes,
CDC mailboxes, native ownership and the unchanged SDRAM controller: masked and
unmasked IRQ at both rates and clock phases 2/7 ns. Programs and vectors are
uploaded through PDS. Host-only reset preserves WAI; a host stream write/read
completes without advancing the waiting CPU. A card restart after its accepted
work drains produces a second reset capture, preserves memory, and returns to
WAI before the host-command IRQ. Masked wake executes without vectoring;
unmasked wake vectors and returns once, with exact stack bytes and restored SP.

Each run compares all 256 KiB against an independently constructed image,
checks 73 PDS transactions, two reset captures and exact backend/CPU accounting,
and retains host, floppy, refresh and physical-commit monitors. Masked runs
perform 20 physical writes and 31 CPU completions; unmasked runs perform 24
writes and 50 completions. Minimum completion gaps remain 31/17 system clocks.
Suppressing IRQ causes the expected watchdog failure. Default-rate full-bench
lint has only the two existing controller width warnings; its lint copy omits
the redundant nested defparam unsupported by Verilator 5.032. Both rates are
executed by Icarus. These finite command-pin simulations do not qualify physical
SDRAM timing or reset while CPU memory work is outstanding.

[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-sampled-system/results.json), [wai-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-sampled-system/wai-results.json) and
[native-wai-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-sampled-system/native-wai-results.json) record outcomes and input
hashes. No asynchronous interrupt qualification, arbitrary
in-flight reset safety, worst-case speed, full Startup, physical timing or
hardware success is established. CPU reuse permission remains unresolved.
MacLC, sys and the hardware baseline are unchanged. No Quartus build was run.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-sampled-system/run.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-sampled-system/check_wai.py
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-sampled-system/check_native_wai.py
```

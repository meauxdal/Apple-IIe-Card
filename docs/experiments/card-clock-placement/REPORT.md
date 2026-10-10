# Card clock-placement latency

2026-10-23. Moving only normalized PDS requests/responses across the clock
boundary substantially reduces observed ordinary memory latency. It still
does not establish either nominal CPU speed under contention: the prototype
has one stack write above the full 1.02 MHz cycle budget and fourteen reads
plus seven writes above the full 1.9 MHz budget in this finite schedule.

## Measurements

[run.py](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-clock-placement/run.py) executes original Startup 2.2.1 uploads and all 139 measured
diagnostic transactions through $202F against unchanged MacLC SDRAM RTL and a
BL=1/CL=2 command model. Periodic Macintosh host reads, guarded floppy windows,
private floppy shared-port reads and controller refresh remain active. All
three placements preserve 39 captures and full 256 KiB final memory.

Nominal clocks are 32.5 MHz system and 65 MHz memory, with a 1.25 ns phase
offset in the two-clock benches. Simulation quantizes delays to 1 ps. CPU
cycles run whenever their memory is ready; no historical CPU-rate enable is
introduced. Full-cycle budgets are:

| CPU rate | Budget | System clocks | Memory clocks |
| --- | ---: | ---: | ---: |
| 1.02 MHz | 980.392 ns | 31.863 | 63.725 |
| 1.9 MHz | 526.316 ns | 17.105 | 34.211 |

There are 193 ordinary reads and eight stack writes in each run. Latency starts
at the edge that launches the held CPU bus cycle and ends at the edge sampling
its committed response, including arbitration and memory wait. The monitor
observes first eligibility on the following edge and accounts for that first
clock explicitly. It rejects address/direction changes before completion.
I/O cycles and every intentionally trapped access, including its release and
subsequent memory service, are excluded. Host-service waits are not charged
as ordinary CPU memory latency.

| Placement | Read median / maximum | Write median / maximum | Reads over 1.9 MHz | Writes over 1.02 / 1.9 MHz |
| --- | ---: | ---: | ---: | ---: |
| CPU/host in system clock; backend CDC | 615.399 / 953.869 ns | 1015.409 / 1169.259 ns | 132 | 6 / 8 |
| Existing native same-clock candidate | 399.985 / 799.969 ns | 815.353 / 1215.337 ns | 47 | 1 / 8 |
| CPU/host in memory clock; PDS-only CDC | 276.913 / 707.665 ns | 699.973 / 1015.345 ns | 14 | 1 / 7 |

No placement has a read above the 1.02 MHz budget in this run. The same-clock
reference uses its existing normalized-host bench and competitor schedule;
its transaction phases and host-service gaps differ. Its maxima are a separate
observation, not an isolated causal delta. The two PDS benches use the same
host and competitor policies, but placement also shifts their contention
phases. Median/max differences therefore describe these observed executions,
not a guaranteed improvement for every phase or access.

Native partial-byte writes still use read-modify-write and committed completion.
Removing per-access CDC does not remove those transactions or native admission
delays. The native port remains idle-gated and can be starved by continuous
host demand, as established in the separate native-memory experiment. There
is no finite unconditional service bound here. These measured maxima neither
prove timing closure nor establish the eventual rate-controlled CPU schedule.

## Independent prototype

[card_frontend_platform.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-clock-placement/card_frontend_platform.sv) retains the PDS adapter
in clk_sys and puts card host registers, CPU, arbiter and native adapter/mux in
clk_mem. A new [card_host_cdc.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-clock-placement/card_host_cdc.sv) transfers exactly one
24-bit `{offset,word,write,wdata}` request and one coherent 17-bit
`{error,rdata}` response. The existing floppy clock crossing is retained.
Existing frozen RTL, QIPs, the live RTL service, MacLC and sys are unchanged.

The prototype passes all 1325 original host requests, held-AS deduplication,
no-strobe waiting, unclaimed cycles, unsupported-register error without DTACK,
and accepted-read draining across host reset. Error crosses with its response
data, rather than being sampled as an unrelated signal. The final memory and
capture digest match the baseline. Concurrent private floppy reads remain
isolated and exact-once while their source addresses change after acceptance
and their ACKs are held.

[tb_card_host_cdc.sv](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-clock-placement/tb_card_host_cdc.sv) additionally tests 64 asymmetric
requests, request-acceptance delays, changing source payloads after acceptance,
delayed downstream responses, source response backpressure, and both error-bit
values. All four request/response acceptance counts equal 64 and the mailbox
drains. The prototype passes Verilator `-Wall` with explicit filename,
intentionally empty-output and unused-signal exclusions. This does not replace
CDC timing constraints or formal/metastability qualification; resets must be
coordinated while quiescent.

[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-clock-placement/results.json) records observations and source hashes. Raw timing
and capture traces remain ignored under local/experiments/card-clock-placement.
CPU reuse permission, candidate Gemini semantics, normal display behavior,
interrupt timing, full diagnostic coverage, resource fit and physical hardware
validation remain open. No cache, CPU clock selector, production policy or
Quartus build is introduced.

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-clock-placement/run.py
```

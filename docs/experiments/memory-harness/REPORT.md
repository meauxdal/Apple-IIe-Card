# Standalone memory arbitration harness

2026-10-22. Self-authored RTL and bounded testbench executed in WSL after the
user identified its installed simulators. Icarus Verilog 12.0 passed the normal
and starvation-control simulations. Verilator 5.032 (Debian 5.032-1) passed
timing-aware lint with no warnings. No synthesis or hardware run was performed.

## Files and contract

`card_memory_arbiter.sv` serializes two ready/valid masters (bit 0 host, bit 1
card) into one whole-word backend. It accepts one request globally, retains its
owner and fields, and returns one response to that owner. Round robin advances
on acceptance; both continuously requesting masters alternate. Parameter
`HOST_PRIORITY=1` is a starvation negative control, not an integration policy.

All signals use one clock. Addresses are 18-bit byte addresses; the backend
uses 17-bit word addresses. Data lanes are little-endian: even byte uses BE=01,
odd byte BE=10, aligned word BE=11. Zero enables, mismatched byte lanes and odd
word accesses return denied with no backend request. Reads return the complete
aligned word. Write responses return zero. `req_write_allowed` is an external,
sampled permission decision; this module supplies no historical protection map,
bank translation, loader protocol or Gemini register implementation.

Full-word writes use one backend transaction. Byte writes read, merge and write
while retaining exclusive ownership across both transactions. No other master
can intervene, including between read completion and write issue. This is
atomic only if every writer of this store passes through this arbiter.

Backend requirements:

- Request acceptance is `mem_valid && mem_ready`. Fields remain stable until
  acceptance. There is at most one outstanding backend transaction.
- Each accepted backend request produces exactly one `mem_rsp_valid` response,
  no earlier than the following clock edge. Response/data remain stable until
  `mem_rsp_ready`. No errors, retries or unsolicited responses are supported.
- A write response means the write has committed and a subsequent read observes
  it. An acknowledgement of merely posted acceptance does not satisfy this.
- Backend request and response progress must be bounded before claiming a
  latency bound. Fairness also requires bounded master response consumption:
  one stalled response blocks the shared slot and thus the other master.

`reset_request` is a warm reset/quiesce request. It blocks new acceptance and
allows the complete accepted request, including an RMW write and pending master
response, to finish. `drained` means no request, response or backend operation
remains in this adapter. Keep reset requested through `drained`, then reset
requester state or change mapping/permissions while stopped. A requester must
continue consuming its accepted response during drain. Warm reset does not
cancel an operation or erase backing memory. `por_n` is cold initialization and
may assert only with coordinated backend reset or verified backend quiescence;
it is not safe cancellation of an already issued physical write.

The existing MacLC controller was inspected read-only. Its spare-port writes
acknowledge at ACTIVE before CAS and always enable both bytes. Its admission
still depends on host-idle conditions. Connecting `eth_ack` directly to this
module's completion input would violate the commit contract. A real adapter
needs a proven write-drain/fence and level-handshake rearm; a real controller
also needs bounded admission. Neither is implemented or claimed here. No MacLC,
upstream `sys`, physical allocation or guest-media change was made.

## Executed synthetic tests

`tb_card_memory_arbiter.sv` supplies a 128K-word synthetic backing store, a
separate byte-aware reference store, periodic request stalls and a delayed
commit response. This is not the real SDRAM controller. Its clock is arbitrary;
results must be reported in ticks, not as historical card timing.

Directed cases cover aligned word writes/readback, both byte lanes, untouched
byte preservation, denied writes, invalid odd word access, held responses,
backend backpressure while changing the inactive source, reset in the RMW gap,
and reset after a backend write has issued. Distinct writes to each of the 17
one-hot word addresses are read back after all writes, covering every address
bit and low/high nonaliasing. The final word at byte addresses 3FFFE/3FFFF has
whole-word, lower-byte and upper-byte writes followed by word/byte readback and
a low-address read. All 128K backend/reference words are initialized and
compared at the end; bus traffic is directed, not an exhaustive memory march.
An 800-tick contention window keeps
both masters requesting byte writes to different lanes of the same word. The
normal configuration requires progress for both and grant counts differing by
at most one. The host-priority control requires host progress and zero card
acceptances during that window; teardown then releases the starved request.
The test compares final storage, acceptance/response counts, response values
and stability under backpressure. A 5000-clock watchdog bounds each run.

Observed counters:

| Configuration | Host/card grants in 800-tick window | Total accepted/completed host | Total accepted/completed card | Max acceptance-to-response ticks |
| --- | ---: | ---: | ---: | ---: |
| Round robin | 24 / 25 | 53 / 53 | 51 / 51 | 18 |
| Host priority control | 49 / 0 | 78 / 78 | 26 / 26 | 18 |

Each run issued 158 backend requests with 77 committed writes and completed at
simulation time 14190 ns (the arbitrary test clock has a 10 ns period). Both
returned `PASS`; the control also returned `EXPECTED_STARVATION`. No ownership,
data, denial, stability, completion-count or reset-drain assertion failed. This
proves the negative control detects absent card progress despite equal total
traffic. The starved card request is eventually accepted during teardown after
host demand is removed; totals include directed tests and teardown.

Run from WSL at `/mnt/c/Workspace/Git/Apple-IIe-Card`:

```sh
mkdir -p local/experiments/memory-harness
iverilog -g2012 -s tb_card_memory_arbiter -o local/experiments/memory-harness/fair.vvp ../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-harness/card_memory_arbiter.sv ../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-harness/tb_card_memory_arbiter.sv
vvp local/experiments/memory-harness/fair.vvp
iverilog -g2012 -s tb_card_memory_arbiter -Ptb_card_memory_arbiter.DUT_HOST_PRIORITY=1 -o local/experiments/memory-harness/priority.vvp ../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-harness/card_memory_arbiter.sv ../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-harness/tb_card_memory_arbiter.sv
vvp local/experiments/memory-harness/priority.vvp
verilator --lint-only --timing --top-module tb_card_memory_arbiter ../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-harness/card_memory_arbiter.sv ../MacLC_MiSTer/tests/iie/fixtures/experiments/memory-harness/tb_card_memory_arbiter.sv
```

`SOURCES.csv` records SHA256 hashes of the tested RTL and testbench. The printed maximum
latency starts at request acceptance and ends at master response consumption;
it includes response backpressure but excludes time waiting for arbitration
before acceptance. Launch-to-response latency and schedule misses are not yet
instrumented, so this number cannot be compared to the 526 ns CPU-cycle budget.
Finite test success validates only this synthetic contract; it cannot establish SDRAM service,
floppy/refresh progress, CPU sampling deadlines, FPGA fit or board safety.

Next gate: a real integration needs a commit-aware native
adapter, arbitration including mandatory host/floppy/refresh work, an audited
scratch allocation and source-matched host timing evidence. No CPU source or
third-party HDL was imported.

2026-10-23 follow-up: [native-memory-harness](../native-memory-harness/REPORT.md)
now tests the arbiter with a commit-aware adapter against the unchanged real
SDRAM controller and a command-level chip model. The idle-only admission
starvation control still fails to progress as expected; bounded controller
arbitration, shared spare-port ownership and allocation remain open.

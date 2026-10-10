# Native SDRAM completion experiment

2026-10-23. Icarus 12.0 passes the existing memory arbiter and a new adapter
against the unchanged MacLC `rtl/sdram.v` at
`07770d622facce6215dc98daa197511286817825`. MacLC was read-only. No Quartus,
hardware, allocation or guest-software change.

## Contract

`card_native_memory_adapter.sv` connects the arbiter's whole-word backend to the
controller's level-handshake `eth_*` port. All adapter signals use the SDRAM
controller clock. It freezes address, data and write direction, captures read
data at ACK, drops request, waits for ACK low, then holds its response until
consumed. One operation is outstanding. Native writes always enable both bytes;
the existing arbiter provides exclusive byte read-modify-write.

Native write ACK is posted at ACTIVE (E0). The controller emits WRITE at E2;
the chip samples it on E2.5. The adapter keeps its request asserted for eight
further ticks after observing ACK, spanning the complete E0..E7 operation,
before rearming. Its completion therefore follows the physical write command,
not merely posted acceptance. This drain is specific to the hashed controller's
fixed schedule, not a general SDRAM completion signal. Controller changes must
revalidate it; a dedicated committed-completion signal is the cleaner eventual
interface. The model verifies command/data visibility, not physical tWR or
electrical constraints.

`reset_request` blocks adapter acceptance while completing its accepted work.
Cold `por_n` requires coordinated backend reset or prior quiescence. When stacked
below the arbiter, connect adapter `reset_request` to
`reset_request && arb_drained`: a reset must not block the write half of an
already accepted byte RMW. Stop both layers before changing mapping or applying
cold reset. The native adapter has no cancellation, timeout or CDC mechanism.

`BASE_WORD=540000` is a simulation allocation only. No physical reservation is
claimed. The real spare port belongs to floppy writeback; this bench attaches
the card adapter directly and does not implement the required ownership mux.
RMW atomicity requires every writer of the card region to pass through the
arbiter. The bench's host CPU and floppy reads use separate test addresses.

## Executed checks

`tb_native_memory.sv` instantiates the actual controller using its existing
`TB_NO_TRISTATE` pin split and a stub only for the vendor DDR clock primitive.
The self-authored chip model decodes ACTIVE/READ/WRITE/REFRESH at falling clock
edges, retains each bank's row, applies DQM and returns BL=1/CL=2 read data.
It models 128K card words plus two competing read addresses. It is a command
model, not a JEDEC timing or board model. The full controller startup ladder
runs; no internal state is forced.

- Whole-word and both byte-lane writes/readback, untouched-byte preservation,
  the final word, all 17 one-hot word offsets and low/high nonaliasing.
- All 128K backing words compared with a separate byte-aware reference after
  traffic, including untouched locations. Traffic itself is directed.
- Frozen native fields and held frontend responses checked under backpressure;
  accepted/backend/completed counts agree, with no duplicate writes.
- Warm reset during a full-word posted write and during the read half of a
  byte RMW; both commit and drain before quiescence.
- Six competing Macintosh CPU reads and six guarded floppy-window reads retain
  their separate BEEF/CAFE response data. Runtime refresh occurs.
- Every native write ACK is observed before its physical CAS write: treating
  ACK as committed completion would fail at every one of these 22 points.
- A serviced Macintosh host OE held high blocks native admission for all 512
  checked ticks. No card ACK/response occurs. Removing OE permits completion.
  This confirms the idle-only controller still offers no finite card bound.

Observed results: 44 frontend acceptances/completions, 47 backend operations,
22 write ACKs and 22 physical writes, 38 chip reads, six host and six floppy
services, 13 refresh commands (eight initialization, five runtime).
Maximum observed frontend acceptance-to-response-consumption is 51 ticks in
normal traffic and 533 including the deliberate starvation. Response holding
is included, arbitration waiting before acceptance is excluded. The test clock
is arbitrary; applying 65 MHz gives 784.6 ns for 51 ticks, not a proven service
bound or historical timing result. Only one finite competing schedule is tested;
floppy windows are test-generated and do not establish live fetch deadlines.
The watchdog is 20000 ticks; completion occurs at 9921 ticks.

Standalone adapter Verilator 5.032 lint passes without warnings. Whole-bench
lint completes with two existing WIDTHEXPAND warnings at MacLC `sdram.v:361,448`;
no warnings originate in the new RTL/bench. No source warnings were suppressed
individually or repaired in the host checkout.

Run in WSL from the card repository:

```sh
sh ../MacLC_MiSTer/tests/iie/fixtures/experiments/native-memory-harness/run.sh
```

The optional first argument selects the read-only MacLC checkout. Logs and VVP
output go under ignored `local/experiments/native-memory-harness`. `SOURCES.csv`
hashes the tested inputs; `results.json` records the run.

## Remaining controller seam

The adapter closes posted-write completion and level rearm for this source
revision. It does not close admission. A dedicated or ownership-multiplexed
card port needs bounded grants while preserving Macintosh, floppy, download
and refresh progress. Native byte masks would eliminate the two-operation RMW
cost. Real integration also needs an audited allocation, clock-domain bridge,
CPU launch/sample timing and physical memory checks. Continuous host-level
starvation is an explicit failing design case, not hidden by successful finite
traffic.

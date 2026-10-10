# Whole-word memory clock crossing

2026-10-23. Eight Icarus runs pass 2056 requests and 2056 consumed responses.
Verilator `-Wall` lint passes without warnings. [Results](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-cdc/results.json) record
tool versions and source hashes. No MacLC, upstream sys or Quartus changes.

`card_memory_cdc.sv` connects a ready/valid whole-word memory backend between
two clocks. `ADDR_WIDTH` defaults to 17; 24-bit addressing is also tested.
`src_*` is the arbiter-facing interface and `dst_*` the native-adapter-facing
interface. Writes use `write`, `addr` and `wdata`; responses use `rsp_valid`,
`rsp_ready` and `rdata`. Byte enables remain the arbiter's responsibility.

One accepted source request latches a bundled payload and changes a request
toggle. Only the toggle passes through a two-register synchronizer. After
observing it, the destination latches the settled payload and holds its request
until accepted. The destination then captures the response and changes a
response toggle; the source observes that toggle through another two-register
synchronizer before latching the response. Payload bits are not independently
synchronized. Both mailboxes stay unchanged until their receivers have captured
them. Response consumption backpressure blocks all source reuse.

`drained` belongs to the source clock domain and asserts only after the round
trip has completed and the source has consumed its response. Reset both domains
only while quiescent, with each reset asserted across local clock edges. This
is a coordinated cold-reset interface; independent or in-flight reset recovery
is unsupported. Hold backend responses valid until `dst_rsp_ready` consumes
them. No combinational zero-latency response pulse is assumed.

The bench tests 17- and 24-bit address payloads at four source/destination
half-period/phase combinations: 5/7/3, 7/3/2, 2/11/1 and 11/2/5 ns. Each run
checks 257 ordered write/read requests, exact full-address/payload delivery,
asymmetric word data, altered current source inputs after acceptance, destination
request stalls, delayed backend replies, source response stalls, and a second
quiescent reset with toggle parity one. Counts and final memory agree. Stalled
destination request fields and source responses remain stable.

This is functional simulation of a practical handshake, not a metastability
proof. Hardware integration still needs clock definitions, synchronizer
recognition/placement, and timing constraints that preserve the bundled payload
settling window; neither blanket per-bit synchronization nor an unconstrained
payload path establishes that requirement.

Reproduce from the repository root:

```powershell
& 'C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe' -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-memory-cdc/run.py
```

The runner invokes existing WSL tools with 30-second command bounds. Generated
files remain under ignored `local/experiments/card-memory-cdc/`.

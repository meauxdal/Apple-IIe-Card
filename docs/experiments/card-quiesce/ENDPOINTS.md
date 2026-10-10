# Real card endpoint stop/drain

2026-10-23. Isolated variants now connect actual WDC CPU, PDS ingress and
floppy mailbox stop acknowledgments to `card_warm_reset.sv`. Frozen baseline
modules, original CPU sources, MacLC and `sys` remain unchanged. Generated RTL
lives under ignored `local/experiments/card-quiesce/endpoints/`.

`endpoints_prepare.py` and `platform_prepare.py` check baseline source hashes
before generating the candidate. CPU requests gain one setup clock to retain
the complete offered bundle. Stop suppresses new CPU work; an existing offer
must be accepted and its response advances the WDC exactly once before stop
acknowledgment. Captures, release permissions, banking and host registers
survive warm reset. This is memory reinitialization with frontend suspension,
not a selected production CPU-reset policy.

PDS stops admission before new claims. An existing claim, including AS before
data strobes, remains owned through request, response and AS release. An
accepted host word finishes both lanes. CPU stop waits for PDS stop so a
capture-dependent host ACK can complete with the CPU still running. Host PDS
abort remains separate: it suppresses bus acknowledgment while accepted work
drains. Neither stop nor abort resets the arbiter to manufacture idle.

`card_floppy_stop.sv` freezes the offered address, drains its mailbox response,
holds ACK while REQ remains high, then waits for response and mailbox tails.
New level requests wait at ingress during stop; their producer must retain
REQ/address until acceptance on resume. This covers the card-platform mailbox
endpoint, not the live track scheduler, sector committer or SD writeback engine.

Controller admission stays open until all endpoint, mailbox and native-owner
drain signals agree. This permits an accepted RMW write half and host second
lane to finish. Epoch reset affects both mailbox domains and backend ownership
only while quiescent. A synchronized controller-ready input also blocks source
admission during cold initialization. Domain `por_n` inputs still require
externally synchronized release; simulation does not prove reset constraints.

## Recorded checks

[endpoint-platform-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-quiesce/endpoint-platform-results.json) records seven
actual-controller runs, alternating both original Startup forks and system
clock half-period/phase pairs 7/1 ns and 11/3 ns against a 10 ns memory clock.
First resets trigger at PDS stream offer, posted write ACK, CPU offer, CPU
response wait, pending capture, held floppy ACK and an RMW read/write gap.
Each run then repeats reset at the drained diagnostic boundary.

All seven runs complete 1325 original PDS requests, 2580 backend operations,
1192 posted writes equal to 1192 physical CAS commits, 250 CPU cycles and 39
captures identical to the frozen trace. Each compares all 256 KiB after the
second reset. Both domains observe two epoch resets and all mailbox toggles return
to zero. Assertions reject early init, incomplete native tails, CPU/capture
changes while stopped and requests before cold memory readiness. Host abort
still drains its accepted stream read. Host replay gaps count running clocks
while reset pauses the card; this is not a historical timing measurement.

[test-endpoint-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-quiesce/test-endpoint-results.json) additionally covers
an actually stalled WDC offer, exactly one response advance, pending captures,
pre-strobe PDS claim, held REQUEST/RESPONSE/DONE and host abort. A separate
actual-WDC/PDS wrapper test completes a capture-dependent ACK in 60 clocks
while stop is pending, then stops only after AS release.
[test-floppy-stop-results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/card-quiesce/test-floppy-stop-results.json) covers two
requests with stalled offers, held responses, independent drain tails and
blocked admission/resume using a hand-driven mailbox.

Icarus simulations and focused Verilator lint pass. Full-platform lint reports
only the two existing controller width warnings. Every subprocess is bounded
to 30 seconds and each bench has a simulation watchdog. Run bundled Python
with `-B` against `test_endpoints.py`, `test_floppy_stop.py` and
`run_endpoint_platform.py` in this directory. Existing component-level
immediate-init cancellation evidence remains in [REPORT.md](REPORT.md).

## Remaining integration

Actual MacLC CPU, floppy-window, sector-loader/committer, SD writeback and HPS
download producers are idle in this bench. Their precise proposed stop points,
reset hazards and untested protocol obligations are recorded in
[MACLC-SEAMS.md](MACLC-SEAMS.md). In particular, intercept both the direct init
pulse and independent user-reset path that can clear the sector committer.
Late downloads/mounts need admission barriers while accepted work retains its
normal service opportunities. Cold PLL-loss handling, reset release, timing
constraints, IRQ-service composition, production frontend reset policy and
hardware validation remain open. No live activation or Quartus claim follows.

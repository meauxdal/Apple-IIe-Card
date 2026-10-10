# MacLC download-port drain

2026-10-23. Isolated source-pinned candidate; no live MacLC, upstream `sys`,
frozen RTL or baseline manifests changed. Reference checkout:
`07770d622facce6215dc98daa197511286817825`.

`prepare.py` extracts the real ROM ingress/arbitration from `MacLC.sv:2222-2301`
and the four download register assignments at `2448-2451`, then generates
`local/experiments/maclc-download-quiesce/maclc_download.sv`. The actual
SDRAM controller receives the existing optional quiesce/idle observation
transform. All reference sources are SHA256 checked before generation and
after testing; [results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-download-quiesce/results.json) records inputs and outcomes.

## Boundary

`rom_pending` represents a captured word; `ioctl_wait` represents backpressure.
Stop raises wait but never manufactures a memory request or masks an existing
`ioctl_write`. Captured address and byte-swapped data survive stop until the
selected controller ACK. Ownership includes ROM, loader and committer and
survives request withdrawal, the registered request tail and raw ACK low.
A late ROM session cannot replace a locked owner. Each grant freezes its
payload; download-slot generation continues during drain.

The real loader (`rtl/floppy_sd.v:259-275`) can offer its next word after only
one REQ-low clock, before ACK falls. `dl_released` masks the old owner's ACK
and request after that low clock. The next offer waits intact until the raw
ACK and request register clear, then receives a fresh grant. No producer
reset or artificial request cancellation is used to declare drain.

`local_drained` requires no captured word, current write pulse, owner lock,
loader/committer request, mux request, registered request, raw ACK or protocol
fault. This is a port-tail acknowledgment, not physical-controller idle.
`card_warm_reset.sv` synchronizes the source acknowledgment, freezes controller
admission only after drain, and waits for actual controller idle before init.

## HPS admission remains open in the live interface

The pinned, unmodified protocol proves why wait alone cannot close admission:

- `sys/hps_io.sv:191` only exports wait onto HPS_BUS[37]. The framing block
  does not test it.
- `sys/sys_top.v:254-263` consumes the next rising strobe even with wait high;
  wait delays handshake completion.
- `sys/hps_io.sv:636-640` commits a captured session start when `fp_enable`
  falls, independently of wait. `ioctl_download=0` is not a reservation.
- Data at `688-694` passes through `wr`, `ioctl_wr` at `633`, then the core
  capture. Stop must preserve that already offered pipeline word.

Consequently `stopped` additionally requires `hps_fenced`, no active session,
and whole-operation `loader_stopped`/`committer_stopped` acknowledgments.
`hps_fenced` is an explicit **unimplemented transport contract**, supplied
only by the simulation harness. It must exclude new frames and drain all
framing/write tails, and remain asserted through reinitialization and release.
There is no sound connection for this input in the current live HPS interface;
tie it low until a real producer/framing fence is implemented. The passing
coordinator tests are conditional on this contract, not proof of live admission.

A session active before reset defers coordinator entry. A late session during
drain can remain stalled under wait; existing signals provide no bounded way
to finish that session and obtain admission closure. The composed protocol
test releases stop to resume that same frame. No reset-liveness claim is made
for this race. A future fence needs retained framing state and proper host
handshake/replay or a producer acknowledgment outside `sys`; merely masking
download/write signals would lose accepted work.

The one-word capture assumes a serial host honoring both ACK phases. Actual
framing/handshake composition verifies that capacity. Invalid overlapping
write pulses latch `protocol_fault`, preserve the current word and inhibit
stop acknowledgment; they are not an additional buffered word. Unlimited or
noncompliant bursts are outside this boundary.

## Recorded checks

Run bundled Python with `-B` against `run.py`. Every subprocess has a 30-second
limit and every bench a simulation watchdog. No Quartus build was run.
Verilator lint passes with only the two existing controller width warnings.

| Check | Result |
| --- | --- |
| Exact extracted HPS framing and rack/ACK handshake | Start despite preasserted wait; two writes captured once; pipeline stop and resume |
| Actual HPS framing plus candidate ingress/register, modeled responder | Three words, three accepts, 30 held-ACK clocks; correct ROM address/byte swap; same frame resumes |
| Actual SDRAM controller, system phases 2 ns and 7 ns | Each: 12 offered = 12 posted ACK = 12 physical CAS, four warm reinits |
| Finite memory/accounting | All 768 cells across three 256-word allocations compared, including untouched sentinels; every touched word once; out-of-range writes rejected |
| Ownership and drain | Both non-ROM owners, simultaneous requests, late ROM with stop asserted, nine-clock held tails, early next offers, changed raw input after capture |
| Reset | Active-session deferral, absent-fence deferral, stop/start/write coincidence, accepted two-word operations finish during stop, repeated resume |

Each physical run observes all 12 posted ACKs before their CAS, 18 held-tail
checks and 10 normal download-slot opportunities while stopping. Init asserts
only when all accepted words have physically committed. The chip-side model
counts actual SDRAM command/data pins; it is not an electrical SDRAM model.

Five controls fail at their intended assertions: dropping the stop-coincident
HPS write; late ROM overriding a lock; using wait as an accepted request;
exposing the old ACK to the next word; and immediate init at posted ACK
(`posted=1`, `CAS=0`).

## Remaining integration

Loader/committer producers here are word-level models with whole-operation
stop contracts. Real mount admission, SD service, full-sector completion,
decoder/buffer ownership, persistence enqueue and writeback queues remain
uncomposed. The HPS composition uses a modeled responder; the physical
controller bench supplies direct word offers. No single bench yet composes
the entire HPS-to-SDRAM path or all live producers.

Preserve cold ROM-load/readiness exclusions. Explicit warm reset must still
intercept both `MacLC.sv:2470-2486` direct SDRAM init and independent
`n_reset` at `154-156`, which can clear a sector committer. Host PDS abort,
CPU RESET instruction and PLL loss remain separate. CDC/reset constraints,
fit/timing and hardware behavior are unproven; no activation follows.

# MacLC loader admission and drain

2026-10-23. Isolated source-pinned increment at reference checkout
`07770d622facce6215dc98daa197511286817825`. No live MacLC, upstream `sys`,
frozen RTL or baseline manifest changes. No Quartus build or commits.

`prepare.py` extracts the complete real `floppy_loader` from
`rtl/floppy_sd.v` (SHA256
`511ab0548c7f4f2d712bdc737b6442b006264ecaca75f01a5383ce3fa0424988`).
Only its module name and comments change. `loader_admission.sv` wraps it;
[results.json](../../../../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-loader-quiesce/results.json) records generated and original source hashes,
checked before and after testing. The existing pinned download candidate,
actual SDRAM controller and warm-reset coordinator are composed directly.

## Contract

One deferred mount/unmount retains size, readonly and base address. Stop
blocks its admission; an active image finishes every SD block and SDRAM word.
Only admitted mount pulses reach the loader's size and geometry logic. The
active base remains fixed through the load. Deferred metadata survives warm
reinit; only cold reset clears the wrapper. A second event while the slot is
occupied latches overflow, preserves the first event and inhibits stopped.
There is no upstream backpressure or unlimited-event guarantee.

Loader stopped requires no active load, done pulse, SD request/ACK or loader
write request/ACK. Pending mounts may remain deferred while stopped. The
composed download acknowledgment additionally drains locked ownership,
registered REQ and raw ACK; the coordinator then waits for actual controller
idle before init. The loader's existing done pulse alone is not proof of
physical write completion. Stop never resets the loader or cancels its word.

## Recorded checks

Bundled Python with `-B` runs `run.py`; each subprocess has a 30-second limit
and the bench has a simulation watchdog. Each clock phase (2 ns and 7 ns)
passes with 4,440 offered image words = 4,440 posted ACKs = 4,440 physical CAS,
nine warm reinits, nine image completions and 18 SD blocks. All 10,240 finite
memory cells match, including untouched sentinels; touched words commit once.
Out-of-allocation writes and masked writes fail the chip-pin scoreboard.

Reset requests cover SD request-before-ACK, active buffer delivery, S_WAIT,
a pending SDRAM word, final-word ACK, S_NEXT, S_DONE and third-block delivery.
These are request trigger points; coordinator latency can move the actual
stop edge to a subsequent loader state. Accepted operations keep running.
A late unmount is retained as stop becomes visible in each run. A separate
nonzero mount remains deferred across idle stop and warm reinit, then loads
once after release. Sixteen held-ACK-tail checks prevent premature drain.

Raw and DC42 images check byte order, header stripping, partial-file padded
block drain, readonly and published size. All 42 stored header words are
read back for each DC42 image. A third-block HFS MDB exercises single-sided
geometry detection. Unmount clears published size without corrupting the
accepted image's metadata. A second deferred event proves sticky overflow
and preservation of the first mount's metadata.

Four controls fail at intended assertions: raw mount bypass overwrites active
size; live base address writes outside the retained allocation; word-idle
stop permits premature reinit; stale ACK exposure loses loader words before
reinit. Verilator lint retains only the two existing SDRAM width warnings.

## Remaining boundary

SD service is modeled with delayed ACK rise, complete block delivery and ACK
fall. It retains the accepted image's backing bytes until that load finishes.
Capturing a mount event cannot preserve a host file handle: actual HPS remount
may replace that backing image. Live integration needs upstream mount/service
ownership acknowledgment; this wrapper alone cannot make remount safe.

DC42 partial-block padding follows the actual loader, including writes beyond
published payload size within the checked allocation. Allocation enforcement,
full-sized floppy images, upstream service cancellation, writeback queues,
decoder buffers, persistence and simultaneous real committer traffic remain
outside this increment. No single bench composes the entire real HPS path.

`hps_fenced` remains a harness-only contract. The transport fence is still
unimplemented and live activation remains blocked. Real reset routing, cold
ROM readiness exclusions, CDC/reset constraints, fit/timing and hardware
behavior remain open. This increment supplies evidence for loader operation
ownership, not live reset safety or bounded reset latency.

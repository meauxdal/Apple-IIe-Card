# Remaining MacLC warm-reset seams

Read-only inspection, 2026-10-23. Reference checkout is clean at
`07770d622facce6215dc98daa197511286817825`. Paths and line numbers below
refer to that checkout. These are proposed stop points, not tested hooks or
an activation claim. No MacLC or `sys` sources were changed.

Subsequent isolated tests cover [host bus pause](../maclc-host-quiesce/REPORT.md),
[floppy windows](../maclc-window-quiesce/REPORT.md) and
[sector committer drain](../maclc-committer-quiesce/REPORT.md). They do not
close the complete live paths below; each report states its narrower scope.
The isolated [download-port drain](../maclc-download-quiesce/REPORT.md) now
tests captured ROM words, three-owner locking, registered request/ACK tails
and physical CAS before reinit. Its required HPS admission fence has no live
implementation: exact upstream framing proves wait cannot reserve a session.

## Host CPU

- `MacLC.sv:1065` instantiates the actual TG68K wrapper. `br_n` and
  `bgack_n` are tied high at lines 1087-1089; no stop acknowledgment exists.
- `rtl/tg68k/tg68k.v:131-152` admits a bus cycle in `S_IDLE`, then runs
  `S_WAIT`, `S_TAIL1`, `S_TAIL2`, `S_ENDC`. A candidate stop must block
  admission in `S_IDLE` while allowing the existing cycle through the data
  latch, AS release and kernel completion. Gating phi enables alone does
  not stop this FSM. Internal kernel steps use `tg68_clkena` at lines 64-65;
  their pause policy and existing enable-spacing constraint need testing.
- Existing BR/BG handling at lines 211-237 is a possible alternative, but
  its interaction with busstate/internal steps is unverified. An idle AS
  alone is insufficient evidence that the wrapper has finished `S_ENDC`.
- Keep SDRAM intent and payload intact during an accepted cycle. Top-level
  DTACK selects `sdram_cpu_done` at `MacLC.sv:874`; the controller posts
  write done at ACTIVE (`rtl/sdram.v:495`) and signals read done before
  read-data capture (lines 443-450). Drain must include wrapper tails,
  the request register stage (`MacLC.sv:2436-2451`), done deassertion and
  controller sequence completion. A CPU reset cannot substitute for drain.
- Test longword transfers, cache-abandoned reads, VPA cycles and any
  multi-cycle RMW before selecting a bus-cycle stop boundary. Do not block
  a required continuation of an already accepted higher-level operation.

## Floppy windows and sector commits

- `rtl/addrController_top.v:355-368` generates repeated fetch windows and
  guard periods through `flp_ok`, even without an address change. Stop
  admission at a defined slot boundary, preserving the open window, its
  live address mux (line 372), guard and byte parity together. Do not mask
  only `sdram.flp_win`: that leaves the address mux selecting floppy data.
- Actual controller `flp_win` and `flp_addr` are combinational connections
  at `MacLC.sv:2520-2522`; `sdram_flpwin_q` is assigned at line 2446 but is
  not the connected window. `flp_guard` is registered. Test the actual
  mixed-stage path rather than assuming both window signals are registered.
- Complete the controller falling-edge `flp_cap` capture
  (`rtl/sdram.v:329,361`) and the consumer's `dskReadAckD`/data-latch tail
  (`rtl/floppy.v:371-376`) before acknowledging stopped. Preserve or
  deliberately reestablish MFM freshness/skip state (lines 465-502) on
  resume; the existing encoder expects repeated acknowledgments.
- `floppy_write_committer` accepts `sector_valid` in `IDLE`
  (`rtl/floppy_sd.v:378`). After acceptance, drain the entire 256-word
  sector through `DONE_PULSE` (lines 385-414), retaining each request until
  `wr_ack`. Export `wrCommitBusy` and `wrCommitDone` from the existing
  instance (`rtl/floppy.v:1051-1068`) and include the final ACK-low tail.
  Its current reset includes system/write-path reset (line 1054), so
  asserting the existing system reset before drain can discard a sector.
  Decoder/sector-buffer ownership also needs a stop boundary: masking
  `sector_valid` without retaining an offered sector is insufficient.

## Loader, writeback and HPS

- Loader `rtl/floppy_sd.v:214-298`: defer new mount admission, retaining a
  mount event and its metadata, and either finish an active image load or
  implement an explicit resumable boundary. `S_RD` must see both SD ACK
  edges before draining the buffered sector; `S_DRAIN` must retain each
  `wr_req` through ACK. `loading=0` alone does not prove the final posted
  write or ACK tail has drained. The existing loader has no stop input.
- Writeback `rtl/floppy_sd.v:553` exposes `busy`, including queued sectors
  and flush work. Stop new upstream sectors first, allow existing queue,
  checksum scan and both DC42 blocks to finish. Preserve `P_FILL_REQ` /
  `P_FILL_TURN` response consumption and ACK-low turnaround (647-659);
  preserve SD request/ACK completion (663-698). `mem_req=0` alone can
  occur between any two words. Drain requires `!busy`, `!mem_req`,
  `!mem_ack`, `!sd_wr`, `!sd_ack` with no new enqueue/flush producer.
  Mount currently aborts writer state (750-760); prevent that race during
  coordinated drain. External HPS service can delay this without bound.
- ROM ingress `MacLC.sv:2235-2251` captures an `ioctl_write` word, raises
  `ioctl_wait`, then lowers wait only on `sdram_dl_ack && dio_download`.
  Stop new HPS admission while preserving any captured word and its data;
  do not use one wait register as both a blocked-start flag and an accepted
  memory request. Prevent a late `dio_download` from taking the mux during
  drain. Existing HPS framing/backpressure behavior needs a protocol test
  before choosing that barrier; an idle download flag is not a reservation.
- Download arbitration holds `dl_locked` per request
  (`MacLC.sv:2267-2282`), but a ROM download overrides the grant. Drain
  loader/committer requests, the lock, `dl_req_mux`, registered
  `sdram_dlreq_q` and `sdram_dl_ack` through ACK low. Controller DL ACK is
  posted at ACTIVE (`rtl/sdram.v:493`), before physical CAS. Keep normal
  download-slot opportunities available until all accepted words finish.

The tested download candidate separates `rom_pending` from wait, locks ROM as
an owner instead of overriding a non-ROM grant, and waits for registered REQ
and raw ACK low. It also masks stale ACK while the real loader's early next
offer waits for regrant (`rtl/floppy_sd.v:259-275`). Each actual-controller
run commits 12 offered words exactly once and completes four reinits at each
of two clock phases, with all 768 checked memory cells equal. Producers are
word-level models; full loader/committer/writeback ownership remains open.

Actual `sys/hps_io.sv:636-640` starts a captured session on frame close despite
wait; `sys/sys_top.v:254-263` permits the next rising strobe under wait.
Therefore the candidate's `local_drained` is only a port-tail acknowledgment.
`stopped` additionally requires a genuine, held `hps_fenced` transport
acknowledgment, absent from current live signals, plus whole-operation producer
stops and no active session. The harness supplies this contract; live wiring
must keep it low until implemented. Late sessions can stall reset indefinitely.
No masking of an accepted write or inference from download-low closes this gap.

The isolated [real loader drain](../maclc-loader-quiesce/REPORT.md) now wraps
an otherwise unchanged loader with one retained mount slot and fixed active
base/metadata. Both phases complete 4,440 physical writes, nine warm reinits,
18 SD blocks and all 10,240 memory comparisons. Deferred unmount and nonzero
mount replay survive warm reinit; overflow fails closed. The SD service model
retains the accepted image's backing bytes. Actual HPS remount can replace
that backing file, so live mount/service ownership remains unresolved.
Writeback, decoder and real committer composition remain open.

## Reset and proof requirements

`MacLC.sv:2470-2486` currently sends an explicit user edge directly to a
15-system-tick SDRAM init pulse when ROM-loaded and download-idle. The same
user inputs independently assert `n_reset` at lines 154-156. A coordinated
candidate must intercept both paths: stop/drain first, then controller idle,
init and epoch/reset sequencing. Keep host PDS abort and CPU RESET instruction
separate. Keep cold PLL-loss handling, ROM download exclusion/readiness and
synchronized reset release explicit; no warm-drain proof covers PLL loss.

Required tests include every admission/response/tail boundary above, late
download/mount races, full-sector/DC42 completion, physical CAS accounting,
full memory comparisons and resume after repeated resets. Source-domain
acknowledgments must be synchronized into the reset coordinator; registered
request tails must drain before controller admission freezes. Clock/reset
constraints and fitted timing remain unproven.

Inspected source SHA256 values:

| File | SHA256 |
| --- | --- |
| `MacLC.sv` | `3bafa309638a9325cbff5401b06402d066b9e8ac2340aafacf14549617a7e1f0` |
| `rtl/sdram.v` | `953c6a255646ced9ce01cc5b0367bfe496e6fc24aa747d3135fc36d9315f2d04` |
| `rtl/addrController_top.v` | `b9f619a0378bce1bd057c71645814be26ae46d5222688776dd2987fc51e95f78` |
| `rtl/tg68k/tg68k.v` | `262b972c8136e0351bc44e41b8cb1a72224a37e4a8da6a444f7a97464f32f195` |
| `rtl/floppy.v` | `6d476e367e1eda093982d52c2cf57053e32819b317f4d01866978ec35bd56dbd` |
| `rtl/floppy_sd.v` | `511ab0548c7f4f2d712bdc737b6442b006264ecaca75f01a5383ce3fa0424988` |

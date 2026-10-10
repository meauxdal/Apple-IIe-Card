# Coordinated warm-reset experiment

2026-10-23. Drain-first reset preserves accepted writes through the actual
MacLC SDRAM controller. Immediate init cancels a posted write in the negative
control. This closes a component-level sequencing experiment, not live MacLC
reset integration. All changes are new experiment files or ignored scratch;
MacLC, `sys`, existing endpoints and guest assets remain unchanged.

The subsequent [real endpoint increment](ENDPOINTS.md) supplies isolated WDC,
PDS and floppy-mailbox stop hooks. It preserves this component experiment and
its manifests. [MACLC-SEAMS.md](MACLC-SEAMS.md) records the remaining live hooks.

## Implemented contract

`controller-quiesce.patch` is optional and source-pinned to controller SHA256
`953c6a255646ced9ce01cc5b0367bfe496e6fc24aa747d3135fc36d9315f2d04`.
`ENABLE_QUIESCE=0` preserves baseline behavior. When enabled, `warm_quiesce`
blocks new grants and refresh starts while allowing an existing sequence or
refresh to finish. `warm_idle` requires the sequencer/refresh pipeline and all
request levels/guards idle. `memory_ready` observes completion of initialization.
The patch does not make arbitrary direct `init` safe or cancel accepted work.

`card_warm_reset.sv` synchronizes stop, drain and epoch acknowledgments between
two clocks. A warm request remains pending during an active-download flag.
It then:

1. Stops new source work and waits for producer-stop acknowledgment, complete
   source transactions/responses, both mailboxes and native ownership to drain.
2. Freezes controller admission, waits for controller idle, pulses init and
   waits for the complete real initialization ladder to report ready.
3. Resets mailbox epochs/backend component state only after quiescence, holds
   reset until the system domain observes it, releases both domains, verifies
   drained state again and resumes.

The controller continues refresh during potentially long upstream response
holds. Admission freeze occurs only after upstream drain, so it cannot block
the write half of an accepted RMW or the second lane of an accepted host word.
There is no timeout that discards outstanding work: an uncooperative consumer
can prevent reset completion. Cold reset/PLL loss remain external events and
are not safe cancellation of issued writes.

## Actual paths and results

The bench instantiates real `card_host_registers`, the existing RMW arbiter,
17-bit card-memory CDC, native adapter/ownership mux and patched actual SDRAM
controller. A second real 24-bit CDC carries a held floppy level read. A
self-authored BL=1/CL=2 command model supplies memory; only the vendor clock
primitive is stubbed. CPU memory offers and source-stop acknowledgments are
testbench drivers, not the WDC CPU or full PDS/floppy/HPS endpoints.

Five reset triggers cover posted native ACK, RMW read-response/write gap, held
host response, held floppy response and deferral while download-active is high.
Each run completes 10/10 normalized host requests (five two-lane stream words),
five already-offered CPU byte writes and 30/30 backend operations. All 15 posted
writes reach physical CAS before init. All 128K backing words match the reference
after every reset. Five epoch resets are observed in each clock domain; both
mailbox toggles return to zero, host index resets and the next transaction works.
The controller performs 49 refresh commands, including initialization.

Additional checks freeze admission during an accepted write and during an
active refresh: both finish, and idle is withheld until the pipeline drains.
Held responses remain valid; source counters reject dropped or duplicated work.
The immediate-init control produces `posted=1, committed=0` on the same actual
controller, proving the hazard. It terminates before dependent sources could
hang waiting for the canceled operation.

Icarus 12.0 passes the positive run at 50785 memory ticks with a 150000-tick
watchdog. The composed fair-admission/byte-mask/quiesce transforms pass the
same reset tests with all three controller options enabled (this frontend still
uses whole-word RMW). The unchanged existing native-memory regression also
passes with quiesce default off and its new input unconnected. Verilator 5.032
reports only the two existing controller width warnings; no new warnings.

Run bundled Python with `-B`:

```powershell
C:/Users/Elle/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe -B ../MacLC_MiSTer/tests/iie/fixtures/experiments/card-quiesce/run.py
```

The four-run check takes about two seconds; each subprocess has a 30-second
timeout. It verifies patch application in scratch, source hashes and unchanged
MacLC. `results.json` and `patch-results.json` record tested inputs. Standalone
controller diffs share the module header; composition uses
`quiesce_support(byte_support(native_admission.patched(original)))`.

## Required live endpoint hooks

The existing card platform does not expose the required stop/drain interface.
Before activation it must supply and test these real acknowledgments:

- PDS ingress must stop only new transactions, preserving claim and any already
  offered/accepted request. An accepted two-lane host word must finish both
  lanes and its response. Do not gate each internal memory offer on stop.
- CPU stop must retain an already offered ready/valid bundle and consume its
  accepted response before acknowledging pause. Actual WDC cycle/trap suspension
  and capture-service reset policy remain untested; these drivers do not prove
  that hookup. Do not reset the CPU or arbiter merely to make drain appear true.
- Floppy ingress must stop between requests, consume accepted mailbox/native
  responses, drop request and wait for ACK low. Actual track/window scheduling
  and writeback/HPS sources need their own stop acknowledgments.
- The host CPU memory path, floppy windows/guards and download port must also
  stop before controller idle. This bench leaves those controller inputs idle.
  The download-active test verifies the sequencer policy flag, not the full
  live HPS protocol. Block new HPS starts during reset preparation and preserve
  baseline ROM-loaded/download exclusions; do not let a late download bypass
  the stop handshake.
- Wire explicit user warm reset separately from host PDS abort/soft reset and
  PLL loss. Export real drain status before resetting CDC epochs; add project
  reset/CDC timing constraints and test both cold startup and user reinit.

The proposed pulse length and test clocks are experiment choices, not selected
production reset timing. Hardware memory retention, actual endpoint stop hooks,
full original-software behavior and fitted timing remain activation gates.

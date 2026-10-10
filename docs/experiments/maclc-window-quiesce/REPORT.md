# Actual floppy-window stop candidate

`prepare.py` source-pins the actual address controller, SDRAM controller,
floppy consumer and top-level reference. Optional `ENABLE_WARM_STOP=0`
preserves baseline outputs. Generated sources stay under ignored
`local/experiments/maclc-window-quiesce/`; MacLC and `sys` are unchanged.

When enabled, synchronous stop pauses only outside the existing guard and
fetch window. An open guard/window completes before `warm_stopped` rises.
The gate affects the original `flp_ok`, keeping window ACK, address mux and
byte strobes coherent. It does not mask only the downstream SDRAM window.
Resume restores the original repeated-window schedule without resetting
slot counters. The additional reset input initializes pause state only;
it does not repair the original counters' unspecified cold-start phase.

The bench connects the actual address decoder and patched actual SDRAM
controller, reproducing the live combinational window/address, registered
guard and registered byte-parity paths. It extracts the exact two-stage
ACK/data latch statements from `floppy.v`. Source drain additionally waits
for delayed ACK and registered guard low; the coordinator then freezes
controller admission and waits for idle before initialization. The chip
model checks SDRAM commands and returns deterministic address-based words.

Two runs use 20 ns system and 10 ns memory clocks, with system phase offsets
of 2 and 7 ns. Each performs eight warm reinitializations, triggering stop
outside a window, during guard, at each of four window phases, during
falling-edge capture and during the delayed consumer-ACK tail. Results:

- 34 complete four-system-clock windows equal 34 physical READ commands in
  each run. No writes occur.
- Both byte parities reach the consumer latch correctly before and after
  reinitialization. No new read/capture occurs while the source is stopped.
- Init waits for source, consumer and controller capture tails. Repeated
  init/resume works without resetting source or consumer state.
- Default-disabled candidate outputs match the original source every
  system clock, including while stop is asserted.
- An immediate-stop negative control cuts a window to one clock and fails
  the complete-window assertion, showing why the boundary matters.

Icarus passes both positive runs; the negative control fails as expected.
Verilator reports only six inherited width warnings: two SDRAM warnings
and two address-controller warnings for each original/candidate definition.
`results.json` records source hashes and outputs. Each subprocess has a
30-second timeout; the bench has a 160000-memory-clock watchdog. Run bundled
Python with `-B ../MacLC_MiSTer/tests/iie/fixtures/experiments/maclc-window-quiesce/run.py`.

This proves a component window/consumer-tail boundary, not the full floppy
encoder or MacLC top level. The bench initializes the original unreset slot
counters to a selected phase and holds the disk address stable through each
window. GCR/MFM freshness/skip recovery, late download/loading exclusions,
concurrent host/cache traffic, producer suspension and composed reset/CDC
constraints remain untested. The read-only chip model does not establish
physical memory retention or hardware timing. No activation claim follows.
